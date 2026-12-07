# Implementación de la Pila (Stack) con OpenRAM de 2 Puertos

Este apartado describe paso a paso la instanciación e integración de la memoria **OpenRAM de 2 puertos (`sky130_sram_1kbyte_1rw1r_32x256_8`)** como memoria de **pila (*stack*)** y datos dentro del SoC **femto_UN** (`RAM2P/femto_UN/src/femto.v`).

---

## 1. Análisis del Macro y Tamaño Físico

El macro disponible en `RAM2P/macros/` corresponde a una SRAM síncrona de **1 KB** con arquitectura **1RW1R** (1 puerto de lectura/escritura y 1 puerto de solo lectura):

| Parámetro | Valor |
| :--- | :--- |
| **Módulo** | `sky130_sram_1kbyte_1rw1r_32x256_8` |
| **Capacidad** | **1,024 bytes (1 KB)** — 256 palabras de 32 bits |
| **Ancho de dirección (`addr0`, `addr1`)** | 8 bits (`[7:0]`, $2^8 = 256$ palabras) |
| **Máscara de escritura (`wmask0`)** | 4 bits (`[3:0]`, granularidad de 8 bits / 1 byte) |
| **Dimensiones físicas (LEF)** | **$479.78\ \mu\text{m} \times 397.50\ \mu\text{m}$** |
| **Área total del macro** | **$190,712.55\ \mu\text{m}^2$** |

!!! warning "Presupuesto de Área en Tiny Tapeout (`4x2` Tiles)"
    Un bloque estándar de **`4x2` tiles** en Tiny Tapeout tiene un área aproximada de **$144,288\ \mu\text{m}^2$** ($\approx 668\ \mu\text{m} \times 216\ \mu\text{m}$).
    Dado que este macro de 1 KB mide **$397.50\ \mu\text{m}$ de alto**, **excede la altura máxima** de `4x2` tiles ($216\ \mu\text{m}$). Para su fabricación física en Tiny Tapeout se requerirá un bloque de mayor altura (por ejemplo **`4x4` tiles**) o un macro de menor profundidad.

---

## 2. Mapa de Memoria de la Pila

Se asigna la memoria de pila en el rango base **`0x00410000`** (selección `cs[4]` = `7'b0010000`), cubriendo **1 KB contiguo**:

* **Dirección base:** `0x00410000`
* **Dirección final:** `0x004103FF`
* **Puntero de pila inicial (`sp` / `x2`):** `0x00410400` (la pila crece hacia abajo en RISC-V mediante `addi sp, sp, -N`).

---

## 3. Instanciación Paso a Paso en `femto.v`

### Paso 1: Señales de Control y Selección (`sram_cs`, `sram_csb`, `sram_web`)

En `femto_UN/src/femto.v`, se decodifican los 16 bits superiores de `mem_address` para habilitar la SRAM únicamente cuando la CPU accede al rango `0x0041xxxx`:

```verilog
  wire [31:0] sram_dout;
  wire sram_cs  = (mem_address[31:16] == 16'h0041);
  wire sram_csb = ~(sram_cs & (mem_rstrb | wr));
  wire sram_web = ~(sram_cs & wr);
```

* `sram_csb`: Activo en bajo (`0`) cuando hay lectura (`mem_rstrb`) o escritura (`wr`) en el rango de la pila.
* `sram_web`: Activo en bajo (`0`) únicamente durante ciclos de escritura (`wr = |mem_wmask`).

### Paso 2: Instanciación del Macro de 2 Puertos (`u_stack_sram`)

Se instancia `sky130_sram_1kbyte_1rw1r_32x256_8` conectando el **Puerto 0 (`RW`)** al bus principal de FemtoRV32 y dejando el **Puerto 1 (`R`)** deshabilitado en reposo (`csb1 = 1'b1`) para futuras lecturas paralelas:

```verilog
  sky130_sram_1kbyte_1rw1r_32x256_8 u_stack_sram (
`ifdef USE_POWER_PINS
      .vccd1(1'b1),
      .vssd1(1'b0),
`endif
      // Puerto 0 (RW): Bus principal de pila/datos del procesador
      .clk0(clk),
      .csb0(sram_csb),
      .web0(sram_web),
      .wmask0(mem_wmask),
      .addr0(mem_address[9:2]),
      .din0(mem_wdata),
      .dout0(sram_dout),
      // Puerto 1 (R): Puerto de lectura auxiliar (deshabilitado por defecto)
      .clk1(clk),
      .csb1(1'b1),
      .addr1(8'd0),
      .dout1()
  );
```

* **`addr0(mem_address[9:2])`:** Toma 8 bits para indexar las 256 palabras alineadas a 4 bytes (`mem_address[1:0]` selecciona el byte dentro de la palabra mediante `wmask0`).
* **`wmask0(mem_wmask)`:** Permite operaciones nativas de pila de 32 bits (`sw`), 16 bits (`sh`) y 8 bits (`sb`).

### Paso 3: Decodificador de Direcciones (`cs`) y Multiplexor (`mem_rdata`)

Finalmente, se habilita la línea `16'h0041` en el decodificador `cs` y se conecta `sram_dout` al multiplexor de lectura `mem_rdata`:

```verilog
  always @*
  begin
      case (mem_address[31:16])
        16'h0000: cs= 7'b0000001;   // Flash SPI (Programa)
        16'h0040: cs= 7'b0100000;   // UART
        16'h0041: cs= 7'b0010000;   // OpenRAM Pila (1KB: 0x00410000 - 0x004103FF)
        16'h0001: cs= 7'b1000000;   // dpRAM
        default:  cs= 7'b0000001;
      endcase
  end

  always @*
  begin
      case (cs)
        7'b1000000: mem_rdata = dpram_dout;
        7'b0100000: mem_rdata = uart_dout;
        7'b0010000: mem_rdata = sram_dout;
        7'b0000001: mem_rdata = RAM_rdata;
        default:    mem_rdata = 32'h00000000;
      endcase
  end
```

---

## 4. Guía Paso a Paso para Estudiantes: Cómo Probar la Pila con Cocotb y GTKWave

Para comprobar que la memoria de pila (`u_stack_sram`) funciona correctamente, realizaremos una prueba sencilla de **escritura (*push*) y lectura (*pop*)** usando **Cocotb** (para simular en Python) y **GTKWave** (para ver las señales eléctricas en el tiempo).

### Paso 1: Entender el Programa de Prueba (RISC-V)

El procesador ejecutará estas 5 instrucciones básicas para probar la pila en `0x00410000`–`0x004103FF`:

```asm
_start:
    lui  sp, 0x00410        # sp = 0x00410000
    addi sp, sp, 0x400      # sp = 0x00410400 (tope de la pila de 1 KB)
    addi sp, sp, -4         # Reservar 4 bytes en la pila (sp = 0x004103FC)
    li   t0, 0x12345678     # Dato de prueba en t0 (x5)
    sw   t0, 0(sp)          # PUSH: escribir 0x12345678 en la pila
    lw   t1, 0(sp)          # POP: leer el dato desde la pila hacia t1 (x6)
loop:
    j    loop               # Detener ejecución
```

### Paso 2: Crear el Testbench en Cocotb (`test_stack.py`)

En Python con Cocotb, el testbench realiza 3 tareas:
1. Genera el reloj (`clk`) y libera el reset (`rst_n = 1`).
2. Entrega las instrucciones anteriores al procesador cuando las pide por SPI Flash.
3. Verifica automáticamente que `csb0`, `web0`, `addr0`, `din0` y `dout0` realicen la escritura y lectura:

```python
import cocotb
from cocotb.clock import Clock
from cocotb.triggers import ClockCycles, RisingEdge

@cocotb.test()
async def test_pila_basica(dut):
    """Prueba sencilla de escritura (sw) y lectura (lw) en la pila."""
    # 1. Iniciar reloj (~27 MHz) y aplicar reset
    cocotb.start_soon(Clock(dut.clk, 37038, units="ps").start())
    dut.rst_n.value = 0
    await ClockCycles(dut.clk, 10)
    dut.rst_n.value = 1

    # 2. Esperar ciclos suficientes para que la CPU ejecute sw y lw
    await ClockCycles(dut.clk, 2000)

    # 3. Comprobar que el registro t1 (x6) recibió el dato desde la pila
    valor_leido = int(dut.femto0.CPU.registerFile[6].value)
    assert valor_leido == 0x12345678, f"Error: se esperaba 0x12345678, llegó {hex(valor_leido)}"
    dut._log.info("¡Prueba exitosa! La pila guardó y devolvió 0x12345678.")
```

### Paso 3: Ejecutar la Simulación y Generar Ondas (`.vcd`)

Desde la carpeta `tinytapeout/` o `test/`, ejecuta la simulación con **Icarus Verilog** y **Cocotb**:

```bash
# Activar el entorno virtual de Cocotb
source ~/Desktop/TEMAS_AVANZADOS/cocotb/venv/bin/activate

# Compilar y simular (genera el archivo .vcd para GTKWave)
make cocotb
```

Si todo está bien conectado, verás en la terminal el mensaje **`PASS`** en verde.

### Paso 4: Verificar las Señales en GTKWave

Abre el archivo VCD clásico generado con GTKWave:

```bash
gtkwave tt_um_femto_cocotb.vcd &
```

Dentro de GTKWave, en el panel izquierdo (**SST**), despliega `tt_um_femto_cocotb` y arrastra las siguientes señales según lo que quieras verificar:

#### 1. Señales globales y de depuración (`tt_um_femto_cocotb`)
* **`clk`** y **`rst_n`**: Verifica que el reloj oscile (~27 MHz) y que `rst_n` pase de `0` a `1` tras los ciclos iniciales.
* **`debug_pc[23:0]`**: Muestra el contador de programa avanzando desde `000000` hacia `000004`, `000008`, etc.
* **`debug_x6[31:0]`**: Debe cambiar de `xxxxxxxx` a **`00400000`** justo después de ejecutarse `lui x6, 0x00400`.

#### 2. Banco de registros en OpenRAM (`dut.femto0.CPU.u_regfile`)
* **`csb0`** = `0` (habilitado) y **`web0`** = `0` (escritura).
* **`wmask0[3:0]`** = `F` (`1111`, escritura de palabra completa).
* **`addr0[7:0]`** = `06` (registro `x6`).
* **`din0[31:0]`** = `00400000` (dato escrito alrededor de `14.779 ns`).

#### 3. Memoria de Pila (`dut.femto0.u_stack_sram`)
Al ejecutar instrucciones `sw` y `lw` sobre el rango de la pila (`0x00410000`–`0x004103FF`):
* **`clk0`**: Reloj del sistema.
* **`csb0`**: Baja a **`0`** únicamente cuando la CPU accede a `0x0041xxxx`.
* **`web0`**: **`0`** en escritura (`sw`) y **`1`** en lectura (`lw`).
* **`wmask0[3:0]`**: **`F`** (`1111`) para `sw`, o la máscara de byte/halfword correspondiente para `sb`/`sh`.
* **`addr0[7:0]`**: Dirección de palabra dentro de la pila (ej. `FF` para `0x004103FC`).
* **`din0[31:0]`**: Dato enviado hacia la pila durante `web0 = 0`.
* **`dout0[31:0]`**: Dato devuelto por la pila justo después del flanco de subida cuando `web0 = 1`.
