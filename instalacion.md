# Instalación

## Requisitos
- Git instalado.
- Python 3 instalado para ejecutar el prototipo.
- Un editor de código, como Visual Studio Code.
- Conexión a Internet para clonar el repositorio y descargar actualizaciones.

## 1. Clonar el repositorio
Abre una terminal y ejecuta:

```bash
git clone https://github.com/Abraham931/Ecos-del-Faro.git
```

## 2. Entrar en la carpeta
```bash
cd Ecos-del-Faro
```

## 3. Abrir el proyecto en Visual Studio Code
```bash
code .
```

También puedes abrirlo desde **Archivo → Abrir carpeta** en Visual Studio Code.

## 4. Ejecutar el prototipo
Desde la carpeta principal del proyecto, ejecuta:

```bash
python src/main.py
```

En Windows, si el comando `python` no funciona, prueba:

```bash
py src/main.py
```

La versión inicial muestra en la terminal:

```text
Ecos del Faro - versión 0.1
```

## 5. Actualizar el proyecto
Antes de empezar a trabajar, comprueba el estado y descarga los cambios del equipo:

```bash
git status
git pull origin main
```

Hazlo desde la rama `main` y guarda tus cambios pendientes mediante un commit antes de actualizar.

## Estructura del proyecto
- `config/`: configuración general del juego.
- `niveles/`: archivos de configuración de los tres niveles.
- `src/`: código del prototipo.
- `docs/`: documentación de diseño.
- `README.md`: descripción general e información del proyecto.
