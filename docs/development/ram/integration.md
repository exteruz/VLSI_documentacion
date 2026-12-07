## 4. Integración en el Procesador (`femtorv32_quark_un_irq_2p.v`)

En esta arquitectura, la memoria **OpenRAM de 2 puertos (`sky130_sram_32x32_2rw`)** reemplaza directamente al banco de registros basado en *flip-flops* (`registerFile` de 32 palabras × 32 bits) dentro del núcleo `FemtoRV32 Quark`. De este modo se reduce drásticamente el consumo de área y registros secuenciales, manteniendo la lectura simultánea de dos operandos (`rs1` y `rs2`).

### 4.1 Arquitectura de Dos Puertos (2RW)

La memoria se instancia como `regfile_sram` dentro del procesador:

* **Puerto 0 (`RW` — Lectura de `rs1` y Escritura de `rd`):** En el estado `WAIT_INSTR` lee el registro fuente `rs1` (`mem_rdata[19:15]`). En los estados `EXECUTE` o `WAIT_ALU_OR_MEM`, escribe el resultado `writeBackData` en el registro destino `rdId` (si `writeBack` está activo y `rdId != 0`).
* **Puerto 1 (`RW` usado como `R` — Lectura de `rs2`):** En el estado `WAIT_INSTR` lee en paralelo el segundo registro fuente `rs2` (`mem_rdata[24:20]`), manteniendo `web1 = 1'b1` y `din1 = 33'd0`.

### 4.2 Instanciación del Macro y Control Combinacional

```verilog
   assign rf_din0 = writeBackData;

   sky130_sram_32x32_2rw regfile_sram (
`ifdef USE_POWER_PINS
      .vccd1      (vccd1),
      .vssd1      (vssd1),
`endif
      // Puerto 0 (RW): lee rs1 en WAIT_INSTR y escribe rd en EXECUTE/WAIT_ALU_OR_MEM
      .clk0       (clk),
      .csb0       (rf_csb0),
      .web0       (rf_web0),
      .spare_wen0 (1'b0),
      .addr0      (rf_addr0),
      .din0       ({1'b0, rf_din0}),
      .dout0      (rf_dout0_w),
      // Puerto 1 (RW usado como R): lee rs2 en paralelo en WAIT_INSTR
      .clk1       (clk),
      .csb1       (rf_csb1),
      .web1       (1'b1),
      .spare_wen1 (1'b0),
      .addr1      (rf_addr1),
      .din1       (33'd0),
      .dout1      (rf_dout1_w)
   );
```

### 4.3 Máquina de Control de Puertos

```verilog
   always @(*) begin
      rf_csb0  = 1'b1;
      rf_web0  = 1'b1;
      rf_addr0 = 5'd0;
      rf_csb1  = 1'b1;
      rf_addr1 = 5'd0;
      if (reset) begin
         case (state)
            WAIT_INSTR: begin
               if (!mem_rbusy && !rf_ready) begin
                  rf_csb0  = 1'b0;
                  rf_web0  = 1'b1;             // lectura simultánea rs1
                  rf_addr0 = mem_rdata[19:15];
                  rf_csb1  = 1'b0;             // lectura simultánea rs2
                  rf_addr1 = mem_rdata[24:20];
               end
            end
            EXECUTE: begin
               if (!needToWait && writeBack && (rdId != 5'd0)) begin
                  rf_csb0  = 1'b0;
                  rf_web0  = 1'b0;             // escritura rápida en rd
                  rf_addr0 = rdId;
               end
            end
         endcase
      end
   end
```

??? note "Análisis de Señales de Control y Puertos"
    * **`addr0[4:0]` y `addr1[4:0]`:** Seleccionan simultáneamente los 32 registros de propósito general (`x0`–`x31`) de la arquitectura RV32I.
    * **`din0` (`{1'b0, rf_din0}`) y `din1` (`33'd0`):** El bus físico es de 33 bits por la columna de reserva de Sky130; el bit 32 se fija en `0` y `spare_wen0` / `spare_wen1` permanecen en `1'b0`.
    * **`csb0`, `web0`, `csb1`, `web1`:** Activos en bajo (*active-low*). El Puerto 1 se fija en modo lectura (`web1 = 1'b1`), mientras que el Puerto 0 alterna entre lectura (`web0 = 1'b1`) y escritura (`web0 = 1'b0`).

---

## 5. Configuración de OpenLane (`src/config.json` y `macro_placement.cfg`)

En `src/config.json`, se declaran las rutas del macro en `src/macros/`, las restricciones de capas para Tiny Tapeout (`met4`) y la conexión de los rieles de alimentación `VPWR` / `VGND` hacia `femto0.CPU.regfile_sram`:

```json
  "PDN_MACRO_CONNECTIONS": [
    "femto0.CPU.regfile_sram VPWR VGND vccd1 vssd1"
  ],
  "EXTRA_LEFS": [
    "dir::macros/sky130_sram_32x32.lef"
  ],
  "EXTRA_LIBS": [
    "dir::macros/sky130_sram_32x32.lib"
  ],
  "EXTRA_GDS": [
    "dir::macros/sky130_sram_32x32.gds"
  ],
  "EXTRA_VERILOG_MODELS": [
    "dir::macros/sky130_sram_32x32.v"
  ],
  "MACRO_PLACEMENT_CFG": "dir::macro_placement.cfg"
```

---
- <a href="../../../assets/openram/config.json" target="_blank" rel="noopener">Abrir archivo JSON en pestaña nueva</a>


### 5.1 Ubicación Física (Floorplan)

La ubicación del macro se define en `src/macro_placement.cfg`:

```text
femto0.CPU.regfile_sram 30 30 N
```

* **Posición:** `[30, 30]` $\mu\text{m}$
* **Orientación:** `N` (Normal)

Esta colocación ubica el macro de dos puertos dentro del área de `4x2` tiles dejando margen suficiente para los anillos de alimentación y el enrutamiento de las celdas estándar del procesador.

---

## 6. Configuración de Tiny Tapeout (`info.yaml`)

En `info.yaml` se configuran los `4x2` tiles, el módulo top `tt_um_femto` y la lista de archivos fuente:

```yaml
  tiles: "4x2"
  top_module: "tt_um_femto"
  source_files:
    - "femto.v"
    - "femtorv32_quark_un_irq.v"
    - "perip_uart.v"
    - "uart.v"
    - "perip_mult.v"
    - "mult.v"
    - "bram.v"
    - "MappedSPIFlash.v"
    - "MappedSPIRAM.v"
```

---

## 7 Cambio del Makefile en la carpeta tinytapeout.
Para que tanto la simulación RTL estándar (`make sim` con Icarus Verilog + GTKWave) como la verificación funcional (`make cocotb`) integren el modelo de la memoria interna **OpenRAM (`sky130_sram_32x32`)**, se realizaron los siguientes cambios sobre `tinytapeout/Makefile` (conservando respaldo previo en `Makefile.bak`):

- **Inclusión del modelo Verilog de la SRAM:** Se añadió la ruta al archivo fuente `sky130_sram_32x32.v` dentro de la variable de fuentes (`VERILOG_SOURCES`).

![Descripción de la imagen](../../img/development/ram/Makefile1.png/)

- **Definición de macros de simulación:** Se incorporaron las directivas necesarias (como `-Dfunctional` o `-DUSE_POWER_PINS` según la celda) para evitar errores de puertos de alimentación (`vccd1` / `vssd1`) durante la simulación lógica.
![Descripción de la imagen](../../img/development/ram/Makefile2.png)

- **Unificación de dependencias:** Tanto el target `sim` como `cocotb` apuntan ahora a la misma lista de fuentes y rutas.

![Descripción de la imagen](../../img/development/ram/Makefile4.png)
![Descripción de la imagen](../../img/development/ram/Makefile3.png)

### 7.1 Integracion del cocotb
Para integrar la verificación funcional mediante **Cocotb**, se añadieron en `tinytapeout/Makefile` las rutas de configuración del entorno (`COCOTB_MAKEFILES`), la lista unificada de fuentes con el *wrapper* y el modelo funcional de la memoria (`COCOTB_SOURCES`), y los objetivos de simulación (`cocotb` y `cocotb_openram`) configurados con **Icarus Verilog**:

```makefile
COCOTB_MAKEFILES := $(shell cocotb-config --makefiles)
COCOTB_SOURCES   := $(abspath tt_um_femto_cocotb.v $(OBJS) ../femto_UN/macros/sky130_sram_32x32.v)

cocotb:
	$(MAKE) -f$(COCOTB_MAKEFILES)/Makefile.sim \
		SIM=icarus \
		TOPLEVEL_LANG=verilog \
		VERILOG_SOURCES="$(COCOTB_SOURCES)" \
		COMPILE_ARGS="-g2012 -DBENCH" \
		TOPLEVEL=tt_um_femto_cocotb \
		COCOTB_TEST_MODULES=test_tt_um_femto \
		COCOTB_RESULTS_FILE=build/cocotb/results.xml \
		SIM_BUILD=build/cocotb

cocotb_openram:
	$(MAKE) -f$(COCOTB_MAKEFILES)/Makefile.sim \
		SIM=icarus \
		TOPLEVEL_LANG=verilog \
		VERILOG_SOURCES="$(COCOTB_SOURCES)" \
		COMPILE_ARGS="-g2012 -DBENCH" \
		TOPLEVEL=tt_um_femto_cocotb \
		MODULE=test_tt_um_femto_openram \
		COCOTB_TEST_MODULES=test_tt_um_femto_openram \
		COCOTB_RESULTS_FILE=build/cocotb_openram/results.xml \
		SIM_BUILD=build/cocotb_openram
```

??? example "Ver `tinytapeout/Makefile` completo (Clic para expandir)"
    ```makefile linenums="1"
    --8<-- "assets/tinytapeout/Makefile"
    ```
