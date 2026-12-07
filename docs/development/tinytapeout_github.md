# Subida a GitHub y Flujo Automatizado en Tiny Tapeout (OpenLane, Pruebas, 2D y 3D)

Esta guía explica paso a paso cómo subir el proyecto a **GitHub** utilizando la plantilla oficial de **Tiny Tapeout**, para que **GitHub Actions** ejecute automáticamente las pruebas, la síntesis y el *Place & Route* con **OpenLane** (LibreLane), y genere las vistas **2D**, **3D**, el archivo **GDSII** y la documentación del chip.

---

## 1. Requisitos Previos en el Repositorio

Antes de subir el proyecto a GitHub, verifica que tu repositorio cumpla con la estructura esperada por Tiny Tapeout:

* **Archivo `info.yaml`:** Debe tener configurados correctamente.
* **Archivo `src/config.json`:** Debe declarar los macros externos.
* **Carpeta `macros/`:** Debe contener los archivos físicos y lógicos del macro OpenRAM (`.gds`, `.lef`, `.lib`, `.v`, `_bb.v`).
* **Carpeta `test/`:** Debe contener el *testbench* de verificación (`tb.v`, `test.py` y `Makefile`) si deseas que el flujo ejecute las pruebas RTL/Gate-level en la nube.

!!! tip "Activar GitHub Pages"
    En la configuración de tu repositorio en GitHub (**Settings → Pages**), selecciona como fuente (**Source**) la opción **GitHub Actions**. Esto permitirá que se publique automáticamente la página web con el visor 2D, el modelo 3D y el *datasheet* de tu proyecto.

---

## 2. Subir el Proyecto a GitHub

Una vez que hayas verificado los archivos localmente, sube los cambios a la rama principal (`main`) de tu repositorio en GitHub:

```bash
git status
git add .
git commit -m ""
git push origin main
```

Al momento de ir a la pestaña de actions en el github correspondiente se vera la ejecucion de openlane.

![Espacio para imagen: sección Artifacts en GitHub Actions](../img/openlane/actions.png)



## 3. Inspección de Resultados: GDS, Vistas 2D y 3D

Cuando todos los *workflows* terminen con estado exitoso (marca verde), podrás revisar los resultados desde dos lugares:

### 3.1 Descarga de Artefactos (*Artifacts*)

Dentro de la ejecución del *workflow* en **Actions**, al final de la página encontrarás la sección **Artifacts**, donde puedes descargar:

![Espacio para imagen: sección Artifacts en GitHub Actions](../img/openlane/archivos_generados.png)

*Artefactos y archivos generados tras completar el flujo automatizado en GitHub Actions (GDSII, reportes y resultados de pruebas).*

### 3.2 Visor 2D y 3D en GitHub Pages


* **Vista 2D:** Mapa completo del *die* mostrando la ubicación exacta del macro OpenRAM, las celdas estándar y el enrutamiento de metales.

![Vista 2D del layout generado](../img/openlane/Vista2d.png)

*Distribución física en 2D del diseño en `4x2` tiles, donde se observa el bloque macro de la SRAM integrado junto a la lógica estándar y el enrutamiento.*

* **Vista 3D:** Renderizado tridimensional interactivo de las capas de silicio, polisilicio, contactos y metales del ASIC.

![Vista 3D del chip generado](../img/openlane/vista3d.png)

*Modelo 3D interactivo de las capas metálicas y estructura física final del chip generada por OpenLane.*

---

## 5. Solución de Problemas Frecuentes en el Flujo

??? warning "Error en OpenLane: Macro fuera de los límites o solapamiento"
    Si OpenLane falla indicando que el macro excede el área de `4x2` tiles o choca con los pines de I/O, ajusta las coordenadas `"location": [X, Y]` en `src/config.json` dentro de la sección `MACROS`.

??? warning "Error en LVS o DRC con el macro OpenRAM"
    Asegúrate de que `PDN_MACRO_CONNECTIONS` en `src/config.json` conecte correctamente los rieles de alimentación (`vccd1` y `vssd1`) y que `sky130_sram_32x32_bb.v` esté incluido en `source_files` dentro de `info.yaml`.

??? warning "Fallo en las pruebas `test` (Gate-Level Simulation)"
    Verifica que el *testbench* en `test/` no dependa de jerarquías internas que desaparecen tras la síntesis, o utiliza condicionales `` `ifdef GL_TEST `` cuando sea necesario.
