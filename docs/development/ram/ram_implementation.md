
!!! info "Repositorio del Proyecto"
    El código fuente del SoC, el macro generado con OpenRAM y el entorno de verificación en Cocotb están disponibles temporalmente en este repositorio:

    * **Repositorio completo:** [github.com/exteruz/asic-openRam](https://github.com/exteruz/asic-openRam)
    * **Macro OpenRAM (`.lef`, `.lib`, `.gds`, `.v`):** [`femto_UN/macros/`](https://github.com/exteruz/asic-openRam/tree/main/femto_UN/macros)
    * **Testbench Cocotb y `Makefile`:** [`tinytapeout/`](https://github.com/exteruz/asic-openRam/tree/main/tinytapeout)

# Creacion de la memoria usando OpenRam

Este apartado describe el proceso de creación del macro de memoria RAM estática síncrona de **dos puertos** (**OpenRAM 32×32 2RW**, 32 palabras de 32 bits = 128 bytes) a través de **OpenRAM** sobre la tecnología SkyWater 130nm (Sky130A), dimensionado para reemplazar el banco de registros (*registerFile*) del procesador **FemtoRV32 Quark** dentro del presupuesto de área de **4×2 tiles** de Tiny Tapeout.


## 1 Análisis de Área en `4x2` Tiles

El bloque asignado de **`4x2` tiles** en Tiny Tapeout ofrece un área total de aproximadamente **$144,288\ \mu\text{m}^2$** ($\approx 668\ \mu\text{m} \times 216\ \mu\text{m}$, equivalente a 8 *tiles*).

Al reemplazar los 32 registros de 32 bits implementados con *flip-flops* (1,024 *flip-flops* + lógica de multiplexación) por un macro físico **OpenRAM de 2 puertos (`2RW`)**, se logra:

* **Lectura simultánea de dos operandos (`rs1` y `rs2`)** en un mismo ciclo de reloj.
* **Reducción significativa de área de celdas estándar** y congestión de enrutamiento, manteniendo holgura suficiente en los `4x2` tiles para la lógica de control, periféricos y síntesis de árbol de reloj (*CTS*).


## 2. Generación del Macro OpenRAM (`sky130_sram_32x32_2rw`)

El macro se compila con el generador de memorias OpenRAM configurado para la tecnología SkyWater 130nm con **2 puertos síncronos de lectura/escritura (`num_rw_ports = 2`)**.

### 2.1 Archivo de Configuración (`sram_32x32_2rw_config.py`)

```python
# Capacidad: 32 palabras x 32 bits (128 bytes) - 2 Puertos RW
word_size = 32              # Ancho de palabra: 32 bits
num_words = 32              # Profundidad: 32 palabras (5 bits de dirección)

num_rw_ports = 2            # 2 puertos síncronos de lectura/escritura (2RW)
num_r_ports = 0
num_w_ports = 0
words_per_row = 1

# Requerido en Sky130 para simetría par en columnas de sensado
num_spare_cols = 1

tech_name = "sky130A"

# Opciones de compilación física
nominal_corner_only = True
analytical_delay = True
route_supplies = "ring"
check_lvsdrc = True

output_name = "sky130_sram_32x32"
output_path = "macro_32x32_2rw"
```

??? note "Por qué se incluye `num_spare_cols = 1` y `num_rw_ports = 2`"
    1. **Doble Puerto (`num_rw_ports = 2`):** Un procesador RISC-V necesita leer dos registros fuente (`rs1` y `rs2`) al mismo tiempo durante la decodificación/lectura de operandos. Al habilitar 2 puertos RW independientes, el **Puerto 0** lee `rs1` y escribe `rd`, mientras que el **Puerto 1** lee `rs2` en paralelo.
    2. **Bus de 33 bits y Columna de Reserva (`num_spare_cols = 1`):** En SkyWater 130nm, la celda SRAM de 6 transistores (`sky130_fd_bd_sram__sram_sp_cell_opt1`) requiere restricciones de simetría física y paridad en los amplificadores de sentido (*sense amplifiers*). OpenRAM exige `num_spare_cols = 1`, generando buses de 33 bits (`din0[32:0]`, `dout0[32:0]`, `din1[32:0]`, `dout1[32:0]`) y señales `spare_wen0` / `spare_wen1`. En el hardware, los 32 bits útiles se conectan al procesador y el bit 32 se fija a `0` con `spare_wen0 = 1'b0` y `spare_wen1 = 1'b0`.

### 2.2 Archivos del Macro Producidos

Los archivos resultantes se alojan en el directorio `src/macros/`:
* `sky130_sram_32x32.gds`: Layout físico GDSII.
![Descripción de la imagen](../../img/development/ram/ram.png/)
* `sky130_sram_32x32.lef`: Información abstracta de geometría y pines para Place & Route (PnR).
* `sky130_sram_32x32.lib`: Modelo de tiempos y potencia Liberty (*timing corner* típico 1.8V, 25°C).
* `sky130_sram_32x32.v` / `sky130_sram_32x32_2rw.v`: Modelo funcional de simulación Verilog con ambos puertos.

---

??? info "Datasheet OpenRAM: sky130_sram_32x32 (Clic para expandir)"
    <iframe src="../../../assets/openram/sky130_sram_32x32.html" width="100%" height="700px" style="border: none;"></iframe>
* [Descargar archivo LEF (sky130_sram_32x32.lef)](../../assets/openram/sky130_sram_32x32.lef)




## 3. Modelo Blackbox Verilog (`sky130_sram_32x32_2rw`)

Para que Yosys reconozca el macro de dos puertos como un bloque pre-sintetizado durante la síntesis lógica sin inferir compuertas internas, se define el módulo respetando la totalidad de pines de ambos puertos:

```verilog
/* verilator lint_off UNUSED */
module sky130_sram_32x32_2rw (
`ifdef USE_POWER_PINS
    inout  wire        vccd1,
    inout  wire        vssd1,
`endif
    // Puerto 0: RW
    input  wire        clk0,
    input  wire        csb0,
    input  wire        web0,
    input  wire        spare_wen0,
    input  wire [4:0]  addr0,
    input  wire [32:0] din0,
    output wire [32:0] dout0,
    // Puerto 1: RW
    input  wire        clk1,
    input  wire        csb1,
    input  wire        web1,
    input  wire        spare_wen1,
    input  wire [4:0]  addr1,
    input  wire [32:0] din1,
    output wire [32:0] dout1
);
endmodule
/* verilator lint_on UNUSED */
```

---



## 4. Resumen de Archivos Generados

| Archivo | Ruta | Descripción |
| :--- | :--- | :--- |
| `sky130_sram_32x32.gds` | `src/macros/` | Layout físico GDSII del macro de 2 puertos. |
| `sky130_sram_32x32.lef` | `src/macros/` | Definición abstracta LEF (geometría y pines para PnR). |
| `sky130_sram_32x32.lib` | `src/macros/` | Modelo de tiempos y potencia Liberty (`1.8 V`, `25 °C`). |
| `sky130_sram_32x32.v` / `sky130_sram_32x32_2rw.v` | `src/macros/` y `src/` | Modelo funcional Verilog para simulación síncrona de 2 puertos. |
