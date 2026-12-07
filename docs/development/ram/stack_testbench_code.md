# Código de Testbench (`test_stack.py`)

Esta página explica bloque por bloque el testbench en cocotb (`test_stack.py`) utilizado para verificar la escritura (`sw`) y lectura (`lw`) en la SRAM de pila (`u_stack_sram`).

## 1. Importaciones y programa en máquina (`STACK_PROGRAM`)

```python
import cocotb
from cocotb.clock import Clock
from cocotb.triggers import ClockCycles, FallingEdge, First, RisingEdge
```

- `Clock`: genera la señal de reloj para el DUT.
- `RisingEdge`, `FallingEdge`, `ClockCycles`, `First`: triggers que pausan la corrutina `async` hasta que ocurra el evento correspondiente en la simulación.

```python
STACK_PROGRAM = bytes([
    0x13, 0x00, 0x00, 0x00,  # 0x00: nop
    0x37, 0x01, 0x41, 0x00,  # 0x04: lui  sp, 0x00410
    0x13, 0x01, 0x01, 0x40,  # 0x08: addi sp, sp, 0x400
    0x13, 0x01, 0xC1, 0xFF,  # 0x0C: addi sp, sp, -4
    0xB7, 0x52, 0x34, 0x12,  # 0x10: lui  t0, 0x12345
    0x93, 0x82, 0x82, 0x67,  # 0x14: addi t0, t0, 0x678
    0x23, 0x20, 0x51, 0x00,  # 0x18: sw   t0, 0(sp)
    0x03, 0x23, 0x01, 0x00,  # 0x1C: lw   t1, 0(sp)
    0x6F, 0x00, 0x00, 0x00,  # 0x20: j    0x20
])
```

Define el firmware en formato little-endian (4 bytes por instrucción) que la Flash SPI emulada entrega al procesador:
- Inicializa `sp` (`x2`) en `0x004103FC` (tope de `u_stack_sram`).
- Carga `0x12345678` en `t0` (`x5`).
- Ejecuta `sw t0, 0(sp)` y luego `lw t1, 0(sp)` para comprobar que el dato se escribió y se leyó correctamente.

## 2. Emulador de la Flash SPI (`class SpiFlash`)

```python
class SpiFlash:
    def __init__(self, dut, contents):
        self.dut = dut
        self.contents = contents

    def read_byte(self, address):
        if address < len(self.contents):
            return self.contents[address]
        return 0
```

Guarda la referencia al `dut` y al arreglo de bytes `contents`. `read_byte(address)` devuelve el byte solicitado o `0` si está fuera de rango.

```python
    async def run(self):
        self.dut.flash_miso.value = 0

        while True:
            await FallingEdge(self.dut.flash_cs_n)
            request = 0

            for _ in range(32):
                await RisingEdge(self.dut.flash_clk)
                bit_mosi = int(self.dut.flash_mosi.value) if self.dut.flash_mosi.value.is_resolvable else 0
                request = (request << 1) | bit_mosi

            command = (request >> 24) & 0xFF
            address = request & 0xFFFFFF
            assert command == 0x03, f"Comando SPI inesperado: 0x{command:02x}"
```

- Espera a que el controlador baje `flash_cs_n` (inicio de transacción SPI).
- Captura 32 bits desde `flash_mosi` en cada flanco de subida de `flash_clk`.
- Extrae el comando (`0x03` = lectura) en los 8 bits altos y la dirección inicial en los 24 bits bajos.

```python
            while not int(self.dut.flash_cs_n.value):
                value = self.read_byte(address)
                address += 1

                for bit in range(7, -1, -1):
                    await First(
                        FallingEdge(self.dut.flash_clk),
                        RisingEdge(self.dut.flash_cs_n),
                    )
                    if int(self.dut.flash_cs_n.value):
                        self.dut.flash_miso.value = 0
                        break
                    self.dut.flash_miso.value = (value >> bit) & 1
                else:
                    continue
                break
```

Mientras `flash_cs_n` permanezca en `0`, envía byte a byte por `flash_miso` (del bit 7 al 0) en cada flanco de bajada de `flash_clk`. `First(...)` permite detectar inmediatamente si el procesador sube `flash_cs_n` para finalizar la lectura.

## 3. Test principal (`test_pila_basica`)

```python
@cocotb.test()
async def test_pila_basica(dut):
    dut.rst_n.value = 0
    dut.uart_rx.value = 1
    dut.ram_miso.value = 0
    dut.flash_miso.value = 0

    try:
        clock = Clock(dut.clk, 37038, units="ps")
    except TypeError:
        clock = Clock(dut.clk, 37038, unit="ps")
    cocotb.start_soon(clock.start())

    flash = SpiFlash(dut, STACK_PROGRAM)
    cocotb.start_soon(flash.run())

    await ClockCycles(dut.clk, 8)
    dut.rst_n.value = 1
```

- Inicializa las entradas con `rst_n = 0`.
- Crea el reloj de `37038 ps` (~27 MHz) y lanza en paralelo el reloj y `flash.run()` con `cocotb.start_soon(...)`.
- Mantiene el reset 8 ciclos y luego lo libera (`rst_n = 1`).

```python
    for _ in range(5000):
        await RisingEdge(dut.clk)
        if dut.debug_x6.value.is_resolvable and int(dut.debug_x6.value) == 0x12345678:
            break
    else:
        raise AssertionError(
            f"t1 (x6) no recibió 0x12345678 desde la pila; valor={dut.debug_x6.value}, PC={dut.debug_pc.value}"
        )

    await ClockCycles(dut.clk, 50)
    dut._log.info("Prueba de pila exitosa: t1 (x6) = 0x12345678.")
```

- Vigila `dut.debug_x6` (`u_regfile.mem[6]`, registro `t1`) durante hasta 5000 ciclos.
- `.is_resolvable` asegura que no haya `x` o `z` antes de convertir a `int`.
- Si `t1` alcanza `0x12345678`, simula 50 ciclos extra para facilitar la inspección en GTKWave y registra el éxito; de lo contrario, falla con `AssertionError`.
