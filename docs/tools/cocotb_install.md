# Instalación de Cocotb (Guía desde Cero)

Esta guía está dirigida a estudiantes que están dando sus primeros pasos y **no cuentan con experiencia previa** en el uso de la terminal o herramientas de programación. A continuación se explica qué es cada componente y cómo instalar **Cocotb** paso a paso en **Linux** o **Windows**.

---

## ¿Qué se va a instalar y para qué sirve?

Antes de comenzar, conviene entender la función de cada herramienta:

1. **Terminal (Consola):** Es la ventana donde se escriben comandos de texto para dar instrucciones directas al sistema operativo.
2. **Python:** El lenguaje de programación en el que se escribirán las pruebas.
3. **Entorno Virtual (`venv`):** Es una carpeta aislada para Python. Permite instalar Cocotb sin interferir con otros programas del equipo.
4. **Cocotb:** Es la herramienta basada en Python que permite escribir y ejecutar pruebas automáticas para circuitos digitales.

---

## Opción 1: Instalación en Linux (Ubuntu / Debian)

### Paso 1: Abrir la Terminal
Presionar las teclas `Ctrl + Alt + T` al mismo tiempo (o buscar **Terminal** en el menú de aplicaciones).

![Espacio para imagen: Abrir la terminal en Linux](../img/tools/linux_terminal.png)

### Paso 2: Actualizar el sistema e instalar Python y herramientas base
Copiar y pegar el siguiente comando en la terminal y presionar **Enter** (el sistema solicitará la contraseña de usuario; al escribirla no se mostrarán puntos ni asteriscos, lo cual es normal):

!!! tip "Ejecutar en Terminal"
    ```bash
    sudo apt update
    sudo apt install -y python3 python3-pip python3-venv make git
    ```

![Espacio para imagen: Instalación de paquetes base en Linux](../img/tools/linux_apt_install.png)

### Paso 3: Crear una carpeta y un entorno virtual para Cocotb

??? note "¿Por qué usar un entorno virtual (`venv`)?"
    Crea una carpeta aislada para Python, evitando conflictos con otros programas del sistema. Al ejecutar `source venv/bin/activate`, la terminal utiliza temporalmente ese entorno; al cerrarla, todo vuelve a la normalidad.

Crear una carpeta llamada `cocotb_env` en el directorio personal y activar el entorno virtual:

!!! tip "Ejecutar en Terminal"
    ```bash
    mkdir -p ~/cocotb_env
    cd ~/cocotb_env
    python3 -m venv venv
    source venv/bin/activate
    ```

Al inicio de la línea en la terminal aparecerá `(venv)`, lo que indica que el entorno virtual se encuentra activo.

![Espacio para imagen: Entorno virtual activado con (venv)](../img/tools/linux_venv_active.png)

### Paso 4: Instalar Cocotb
Con `(venv)` activo, ejecutar:

!!! tip "Ejecutar en Terminal"
    ```bash
    pip install cocotb
    ```

### Paso 5: Verificar la instalación
Ejecutar el siguiente comando para comprobar que Cocotb responde correctamente:

!!! tip "Ejecutar en Terminal"
    ```bash
    cocotb-config --version
    ```

![Espacio para imagen: Verificación de versión de Cocotb](../img/tools/linux_verify.png)

---

## Opción 2: Instalación en Windows

En Windows, la forma más sencilla y compatible de utilizar Cocotb consiste en activar **WSL (Subsistema de Windows para Linux)**, lo cual permite disponer de una terminal de Ubuntu dentro de Windows sin modificar el sistema principal.

### Paso 1: Instalar WSL (Ubuntu) en Windows
1. Abrir el menú **Inicio**, escribir **PowerShell**, hacer clic derecho sobre **Windows PowerShell** y seleccionar **Ejecutar como administrador**.
2. Escribir el siguiente comando y presionar **Enter**:

!!! tip "Ejecutar en PowerShell (Administrador)"
    ```powershell
    wsl --install
    ```

3. Al finalizar, **reiniciar el equipo**.
4. Al iniciar nuevamente, se abrirá una ventana solicitando crear un **nombre de usuario** y una **contraseña** para Ubuntu (es importante recordar esa contraseña).

![Espacio para imagen: Instalación de WSL en PowerShell](../img/tools/windows_wsl_install.png)

![Espacio para imagen: Configuración inicial de usuario en Ubuntu WSL](../img/tools/windows_ubuntu_setup.png)

### Paso 2: Instalar Python y Cocotb dentro de Ubuntu (WSL)
Una vez dentro de la ventana de Ubuntu en Windows, los pasos son idénticos a los de Linux:

!!! tip "Ejecutar en Terminal"
    ```bash
    sudo apt update
    sudo apt install -y python3 python3-pip python3-venv make git
    ```

Luego, crear y activar el entorno virtual e instalar Cocotb:

!!! tip "Ejecutar en Ubuntu (WSL)"
    ```bash
    mkdir -p ~/cocotb_env
    cd ~/cocotb_env
    python3 -m venv venv
    source venv/bin/activate
    pip install cocotb
    ```

![Espacio para imagen: Cocotb instalado en Ubuntu WSL](../img/tools/windows_cocotb_installed.png)

### Paso 3: Verificar la instalación
Comprobar que la instalación fue exitosa ejecutando:

!!! tip "Ejecutar en Terminal"
    ```bash
    cocotb-config --version
    ```

---

## Recordatorio importante para futuras sesiones

Cada vez que se cierre la terminal y se vuelva a abrir para trabajar con Cocotb, únicamente será necesario activar nuevamente el entorno virtual ejecutando:

!!! tip "Ejecutar en Terminal"
    ```bash
    source ~/cocotb_env/venv/bin/activate
    ```

Si aparece `(venv)` al inicio de la línea, el entorno está listo para utilizar Cocotb.
