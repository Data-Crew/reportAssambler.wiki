Este instructivo te guía paso a paso para instalar Docker, descargar el proyecto y ejecutarlo en tu computadora con Windows 10/11 Pro o Home con WSL2 habilitado.

---

✅ **1. Confirmar tipo de procesador**

- Abrí el menú Inicio y escribí: `Acerca de tu PC`
- Hacé clic en la opción correspondiente.
- Buscá el campo que dice: **"Tipo de sistema"**

  *Vas a ver algo como:*

  - `Sistema operativo de 64 bits, procesador basado en x64` → Usá la versión **AMD64**
  - `Sistema operativo de 64 bits, procesador basado en ARM64` → Usá la versión **ARM64**

---

🐳 **2. Instalar Docker Desktop**

- Entrá a:  
  👉 https://www.docker.com/products/docker-desktop/

- Descargá la versión de Docker Desktop que coincida con tu procesador (ver paso 1).

- Durante la instalación:

  - Aceptá todos los pasos.  
  - Activá **WSL2** si te lo ofrece.  
  - Reiniciá la PC si lo solicita.


Si luego de instalar Docker y reiniciar la máquina te encontrás con este error:

```
Docker Desktop - WSL update failed

An error occurred while updating WSL.

You can manually update using wsl --update.
```

... te sugiero que:

* Presiones `Inicio`
* Escribas `Powershell`, hagas click derecho y selecciones **Ejecutar como administrador**
* Actualizá WSL manualmente ejecutando `wsl --update` desde ese terminal
---

📦 **3. Descargar el proyecto**

- Accedé a este enlace:  
  👉 https://github.com/Data-Crew/reportAssambler

- Hacé clic en el botón verde **Code**, y luego en **Download ZIP**.

  ![image](https://github.com/user-attachments/assets/a97a894b-6ab4-4d41-9f5d-aef43246f05a)

- Descomprimí el archivo `.zip`. Se creará una carpeta llamada `reportAssambler-main`.

---

🗂 **4. Descargar los datos necesarios**

- Bajá el siguiente contenido desde Google Drive:  
  👉 https://drive.google.com/file/d/1_DKfqH2AprSKPT0ar38rYBNk80fm79ZC/view?usp=drive_link

- El archivo descargado contiene una carpeta llamada `20-05-2025`.

- Colocá esa carpeta dentro de:  
  `reportAssambler-main\DATA\`

---

🚀 **5. Ejecutar el proyecto**

- Entrá a la carpeta `reportAssambler-main`.

- Hacé doble clic sobre el archivo `start.bat` (si la imagen ya esta buildeada en su lugar usa `restart.bat` para reiniciarla ).

Esto iniciará Docker, construirá el entorno y abrirá el sistema del proyecto.

Una vez adentro, se puede acceder a la interfaz gráfica haciendo:

```bash

streamlit run app/streamlit_launcher.py
```


