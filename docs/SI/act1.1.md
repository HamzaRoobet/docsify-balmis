# SI - Actividad 1.1

**Ejercicios A22** — Oriol Luis Reyes

## 1.1. Creación e instalación de SI-UT2-Linux

![Nombre y sistema operativo de SI-UT2-Linux](img/act1.1/01_lubuntu_vm_nombre.png)

![Configuración del disco duro virtual de SI-UT2-Linux](img/act1.1/02_lubuntu_disco_duro.png)

![Configuración de hardware virtual de SI-UT2-Linux](img/act1.1/03_lubuntu_hardware.png)

![Configuración de audio deshabilitada](img/act1.1/04_lubuntu_audio.png)

![Menú GNU GRUB de Lubuntu](img/act1.1/05_lubuntu_grub.png)

![Modo de instalación mínima en Lubuntu](img/act1.1/06_lubuntu_modo_instalacion.png)

![Configuración de usuario en Lubuntu](img/act1.1/07_lubuntu_usuarios.png)

![Escritorio de Lubuntu instalado](img/act1.1/08_lubuntu_escritorio.png)

## 1.2. Actualización en Lubuntu

![Ejecución de sudo apt update en Lubuntu](img/act1.1/09_lubuntu_apt_update.png)

![Ejecución de sudo apt upgrade en Lubuntu](img/act1.1/10_lubuntu_apt_upgrade.png)

## 1.3. Caso práctico: EndeavourOS

```bash
sudo pacman -Syu
```

## 2.1. Creación e instalación de SI-UT2-Windows

![Nombre y sistema operativo de SI-UT2-Windows](img/act1.1/11_windows_vm_nombre.png)

![Configuración de hardware virtual de SI-UT2-Windows](img/act1.1/12_windows_hardware.png)

![Configuración del disco duro virtual de SI-UT2-Windows](img/act1.1/13_windows_disco_duro.png)

![Configuración de instalación desatendida en Windows 11](img/act1.1/14_windows_unattended.png)

![Inicio e instalación de Windows 11 en VirtualBox](img/act1.1/15_windows_preparando.png)

## Tarea 3. Controladores

**Identificación del hardware:** explica qué utilidades usas para identificar la placa base (`MSI PRO B850-S EVO`) y la tarjeta de red:

- En Windows: Información del sistema (`msinfo32` -> *Modelo de placa base* y *Fabricante de placa base*), Administrador de dispositivos (`devmgmt.msc` -> *Adaptadores de red*), o herramientas de diagnóstico/fabricante como CPU-Z (pestaña *Mainboard*) o HWiNFO.

### Desinstalación previa

1. Abre el Administrador de dispositivos.
2. Despliega *Adaptadores de red*, haz clic derecho sobre tu adaptador de red y selecciona *Desinstalar el dispositivo*.

### Actualización paso a paso

1. Descarga previamente el controlador de red oficial desde la web de soporte de MSI para la `MSI PRO B850-S EVO` (o tenlo preparado).
2. En el Administrador de dispositivos, haz clic derecho en el adaptador de red.
3. Selecciona *Buscar controladores en mi equipo*.
4. Sigue el asistente, reinicia el equipo si lo solicita y comprueba en *Adaptadores de red* y probando la conexión que la señal es estable.
5. Incluye capturas de pantalla de la identificación del hardware, la desinstalación y los pasos de actualización.

## Tarea 5. Línea de comandos Windows: winget

### Nivel básico

1. Buscar aplicaciones y anotar IDs:

```powershell
winget search VLC
winget search 7-Zip
winget search Notepad++
```

2. *(Anota los IDs exactos que aparezcan en la columna Id, por ejemplo `VideoLAN.VLC`, `7zip.7zip`, `Notepad++.Notepad++`.)*

```powershell
winget install --id 7zip.7zip -e
```

3. Mostrar información del paquete VLC:

```powershell
winget show --id VideoLAN.VLC -e
```

### Nivel intermedio

1. Listar actualizaciones y actualizar solo Notepad++:

```powershell
winget upgrade
winget upgrade --id Notepad++.Notepad++ -e
```

2. Desinstalar 7-Zip:

```powershell
winget uninstall --id 7zip.7zip -e
```

3. Exportar programas instalados a `apps.json`:

```powershell
winget export -o apps.json
```

4. Importar la lista en otra máquina:

```powershell
winget import -i apps.json
```

### Nivel avanzado

1. Ver versiones de Node.js e instalar una versión concreta:

```powershell
winget show --id OpenJS.NodeJS.LTS -e --versions
```

2. Instalar Google Chrome en modo silencioso aceptando acuerdos:

```powershell
winget install --id Google.Chrome -e --silent --accept-package-agreements --accept-source-agreements
```

3. Gestionar orígenes (`msstore`):

```powershell
winget source list
winget source disable --name msstore
winget source enable --name msstore
```
