# Requisitos e instalación

Esta guía cubre la instalación y el primer arranque de SD Prompter Studio
v0.1.0. El Studio prepara prompts y recetas; **no incluye ni instala modelos
de difusión automáticamente y no genera imágenes por sí mismo**.

## Requisitos

### Instalación local

- **Sistema operativo:** Windows, macOS o Linux de 64 bits.
- **Python:** Python 3.12 o posterior, disponible para el instalador. En
  Windows, habilita la opción para añadir Python al `PATH` durante la
  instalación.
- **Memoria:** 4 GB de RAM como mínimo recomendado para núcleo e interfaz en
  CPU; 8 GB o más recomendado para analizadores opcionales de imagen. Los LLM,
  VLM y modelos grandes pueden requerir bastante más.
- **Almacenamiento:** espacio para la aplicación, su entorno virtual, proyectos
  y modelos opcionales. Cada modelo/checkpoint puede ocupar desde cientos de
  MB hasta varios GB; comprueba el tamaño antes de descargarlo.
- **Internet:** necesario para descargar dependencias, abrir recursos externos
  y usar proveedores/API. El uso local básico no requiere que el servicio de
  generación esté conectado.
- **Mercurial:** se instala como dependencia requerida para las funciones de
  importación de repositorios compatibles.
- **Subversion (SVN):** opcional; instala el cliente `svn` aparte si vas a
  importar repositorios Subversion.
- **GPU:** no es necesaria para el editor ni para compilar prompts. Los
  analizadores acelerados requieren hardware, controladores y runtimes
  compatibles.

La aplicación no necesita una base de datos. Guarda los datos bajo el
directorio `data/`, que debes respaldar si quieres conservar proyectos,
configuración y catálogo.

### Cuadernos en la nube

Para Colab, Kaggle o Lightning.ai necesitas una cuenta y un runtime habilitado
en la plataforma. Los recursos gratuitos y aceleradores no están garantizados.
El almacenamiento puede ser temporal: descarga los proyectos exportados antes
de cerrar la sesión.

El LLM es opcional. Para usarlo localmente, reserva al menos unos 5 GB para el
modelo predeterminado y más espacio para Ollama, caché y otros modelos. El
modelo `qwen2.5:7b` ocupa aproximadamente 4,7 GB descargado. La RAM y la VRAM
necesarias dependen del modelo y de su cuantización; 16 GB de RAM es una
referencia más cómoda para usar un 7B en CPU, aunque el Studio intenta permitir
cargas con poca RAM. En CPU puede tardar varios minutos por descripción. Una
GPU no es obligatoria y solo se usa si Ollama, sus controladores y el modelo la
admiten.

## Instalación en Windows

1. Instala Python 3.12 o posterior desde el sitio oficial y asegúrate de que
   `python` esté disponible en la terminal.
2. Clona el repositorio y abre una terminal en su carpeta:

   ```powershell
   git clone https://github.com/rgomezs2000/sd-prompter-studio.git
   cd sd-prompter-studio
   ```

3. Ejecuta:

   ```powershell
   .\install-sd-prompter.bat
   ```

4. Cuando termine la instalación, inicia el Studio:

   ```powershell
   .\start-sd-prompter.bat
   ```

El lanzador instala/verifica el entorno local y abre la interfaz en el
navegador. Si tienes errores de permisos o una distribución de Python distinta,
consulta [[Solución de problemas de instalación|Preguntas-frecuentes]] y la
[guía técnica de despliegue](https://github.com/rgomezs2000/sd-prompter-studio/blob/main/docs/DEPLOYMENT.md).

## Instalación en macOS

1. Instala Python 3.12 o posterior. Si usas Homebrew, el comando indicado por
   el proyecto es:

   ```bash
   brew install python@3.12
   ```

2. Clona el repositorio y abre Terminal en su carpeta:

   ```bash
   git clone https://github.com/rgomezs2000/sd-prompter-studio.git
   cd sd-prompter-studio
   ```

3. Ejecuta:

   ```bash
   ./install-sd-prompter.command
   ./start-sd-prompter.command
   ```

Si macOS bloquea la apertura del archivo, ejecútalo desde Terminal. La
aceleración MPS/Apple solo se aplica a paquetes y analizadores compatibles; el
editor y compilador funcionan en CPU.

## Instalación en Linux

1. Instala Python 3.12 o posterior, `venv` y Git si aún no están disponibles en
   tu distribución.
2. Clona el repositorio y entra en su directorio:

   ```bash
   git clone https://github.com/rgomezs2000/sd-prompter-studio.git
   cd sd-prompter-studio
   ```

3. Ejecuta:

   ```bash
   chmod +x install-sd-prompter.sh start-sd-prompter.sh
   ./install-sd-prompter.sh
   ./start-sd-prompter.sh
   ```

En algunas distribuciones el ejecutable `python3.12` está separado del paquete
`python3`; confirma que el instalador pueda encontrar la versión requerida.

## Preparar el LLM para convertir descripciones en tags

El Studio no incluye los pesos de un LLM. La función **Describir** puede usar
un modelo local mediante Ollama o un endpoint compatible con OpenAI; sin
configurarlo, el analizador local determinista sigue disponible y no necesita
descargar un modelo. El proveedor/modelo debe aceptar solicitudes de chat y
devolver la respuesta estructurada en JSON que solicita el Studio. El LLM ayuda
a convertir texto libre en campos y tags, pero sus resultados deben revisarse.

### Requisitos del LLM local

- Conexión a Internet para descargar Ollama y el modelo la primera vez.
- Espacio libre para el runtime y el modelo; `qwen2.5:7b` requiere cerca de
  **4,7 GB** solo para los pesos.
- Memoria suficiente para el modelo elegido. Un 7B puede funcionar en CPU,
  pero será lento; más RAM mejora la comodidad y la velocidad. Aceleración por
  GPU es opcional y depende del hardware/runtime de Ollama.
- Para un proveedor remoto, una cuenta, endpoint compatible y, si el proveedor
  la exige, una clave API. La descripción se envía al proveedor al solicitar
  generar con LLM; revisa su política de privacidad. Configura la URL completa
  `/v1/chat/completions`, el nombre exacto del modelo y la clave en **Ajustes →
  Motor descripción → prompt**.

### Windows y macOS con Ollama

1. Instala Ollama desde [ollama.com](https://ollama.com/) y deja su aplicación
   o servicio iniciado.
2. Descarga el modelo desde una terminal:

   ```bash
   ollama pull qwen2.5:7b
   ```

3. En SD Prompter Studio abre **Ajustes → Motor descripción → prompt** y
   configura:
   - **Endpoint:** `http://127.0.0.1:11434/api/chat`
   - **Modelo:** `qwen2.5:7b`
4. Guarda los ajustes y prueba **Describir**. Si ya tienes Ollama ejecutándose
   como aplicación/servicio, no inicies una segunda instancia con `ollama serve`.

Puedes elegir otro modelo de chat compatible con Ollama; cambia el nombre en
los ajustes y descarga ese modelo con `ollama pull nombre-del-modelo`.

### Linux

Con el Studio instalado, el comando siguiente prepara Ollama portable, inicia
el servicio, descarga el modelo y configura el endpoint:

```bash
.venv/bin/python manage.py studio_llm --prepare --model qwen2.5:7b
```

La instalación portable está disponible en Linux y se guarda dentro de
`DATA_DIR`; no requiere `sudo`, `apt-get` ni `systemd`. Para revisar el estado:

```bash
.venv/bin/python manage.py studio_llm --status
```

El servidor local escucha en `127.0.0.1:11434`; no lo expongas a Internet. Para
otros modelos, usa `--model nombre-del-modelo`.

### Cuadernos en Colab, Kaggle y Lightning.ai

Ejecuta la celda/formulario **LLM local en la nube** después de instalar el
Studio. De forma predeterminada prepara Ollama y `qwen2.5:7b`, y guarda los
ajustes del endpoint automáticamente. Esta instalación del runtime se realiza
en Linux dentro de `DATA_DIR`; consume varios GB y necesita Internet. El modelo
puede tener que descargarse otra vez cuando el almacenamiento de Colab o
Kaggle se reinicie. Una GPU asignada al cuaderno no garantiza aceleración del
LLM; depende de Ollama y del runtime de esa sesión.

Si omites la celda, puedes configurar un endpoint remoto o usar el analizador
local. El servicio Ollama local se mantiene en `127.0.0.1:11434` y no se
publica por los túneles del cuaderno.

## Actualizar

Usa el lanzador de actualización de tu sistema:

```powershell
.\update-sd-prompter.bat
```

```bash
./update-sd-prompter.command
./update-sd-prompter.sh
```

El actualizador evita sobrescribir cambios locales sin guardar. Si indica que
omitió la actualización de Git, revisa el repositorio, respalda los cambios
que quieras conservar y resuelve el estado antes de intentarlo de nuevo. No
borres el directorio de datos para resolver un aviso sin antes guardar tus
proyectos.

## Extras opcionales

Las dependencias base permiten usar el núcleo. Funciones como lectura y
transcripción de audio/video, tagger local, mapas de pose/profundidad y
diagnósticos especializados pueden requerir instalar `requirements-extra.txt`,
modelos y runtimes adicionales.

En las instalaciones locales, solicita extras al instalador según la interfaz
que tengas:

```powershell
.\install-sd-prompter.bat -Extras
```

```bash
./install-sd-prompter.sh --extras
./install-sd-prompter.command --extras
```

No instales al azar varios paquetes que proporcionan `onnxruntime`; elige el
runtime correspondiente al dispositivo y sistema operativo. Los requisitos
detallados están en
[`requirements-extra.txt`](https://github.com/rgomezs2000/sd-prompter-studio/blob/main/requirements-extra.txt).

## Abrir en Colab, Kaggle o Lightning.ai

Abre el cuaderno para tu plataforma y ejecuta sus celdas en orden:

[![Abrir cuaderno de Google Colab](https://img.shields.io/badge/Google_Colab-Abrir_cuaderno-F9AB00?logo=googlecolab&logoColor=white)](https://github.com/rgomezs2000/sd-prompter-studio/blob/main/notebooks/colab.ipynb)
[![Abrir cuaderno de Kaggle](https://img.shields.io/badge/Kaggle-Abrir_cuaderno-20BEFF?logo=kaggle&logoColor=white)](https://github.com/rgomezs2000/sd-prompter-studio/blob/main/notebooks/kaggle.ipynb)
[![Abrir cuaderno de Lightning.ai](https://img.shields.io/badge/Lightning.ai-Abrir_cuaderno-792EE5?logo=lightning&logoColor=white)](https://github.com/rgomezs2000/sd-prompter-studio/blob/main/notebooks/lightning.ipynb)

Las celdas de instalación y configuración muestran formularios. En general:

1. Clona el repositorio en el runtime.
2. Ejecuta la celda **Instalar**; decide si necesitas extras.
3. Configura el directorio de datos y los recursos.
4. Opcionalmente ejecuta el actualizador o prepara un LLM local.
5. Inicia los túneles y el servidor desde la celda de arranque.
6. Usa la URL que imprime esa sesión.

Cada runtime tiene su propio disco, proyectos, servicios y configuración. La
URL de túnel puede caducar cuando se detiene el runtime. La aplicación no tiene
login: un túnel público puede permitir acceso a quien posea el enlace. Cierra
la sesión al terminar y no dejes una instancia abierta con datos privados.

## Comprobar la instalación

Si el servidor está iniciado, abre la URL local indicada por el lanzador. Para
una comprobación técnica desde la terminal:

```bash
python manage.py check
python manage.py studio_doctor
```

El diagnóstico muestra componentes disponibles y opcionales. Que una función
opcional aparezca como no disponible no significa necesariamente que falló la
instalación base.

## Qué hacer si algo falla

- **Python no encontrado:** confirma la versión y que la terminal reconozca
  `python` o `python3.12`; vuelve a abrir la terminal tras instalar Python.
- **Fallo instalando paquetes:** lee el primer error de pip, verifica conexión,
  espacio en disco y permisos de escritura del entorno virtual.
- **Página sin estilos o controles inactivos:** actualiza el navegador y
  verifica que el servidor haya recopilado/servido archivos estáticos.
- **El notebook indica cambios locales:** no borres nada sin revisar
  `git status --short`; exporta el trabajo que quieras guardar.
- **No funciona el LLM:** comprueba que el servicio está iniciado y que el
  endpoint y modelo son correctos. La configuración no confirma disponibilidad.
- **No abre la URL del cuaderno:** usa la URL vigente de la última sesión y
  confirma que la celda de servidor/túnel siga ejecutándose.

Consulta [[Preguntas frecuentes|Preguntas-frecuentes]] y la
[documentación técnica](https://github.com/rgomezs2000/sd-prompter-studio/tree/main/docs).
