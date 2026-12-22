# Glosario completo

Este glosario explica los términos que aparecen en SD Prompter Studio, sus
integraciones y los flujos habituales de generación de imágenes. Las
integraciones y formatos externos pueden cambiar según el modelo, la extensión
y la versión de la aplicación de destino. Que un término aparezca aquí no
significa que todas las funciones relacionadas estén instaladas o activas.

## Ideas básicas del Studio

| Término | Significado |
| --- | --- |
| **Atributo** | Tag o texto adicional guardado en un proyecto y normalmente emitido en el prompt positivo. Sirve para detalles que no encajan en una categoría estructurada. |
| **Backend** | Aplicación o servicio que realiza una tarea concreta. En generación, es el sistema externo que ejecuta el modelo; el Studio no es ese backend. |
| **Bloque** | Grupo lógico de elementos que el compilador mantiene junto, por ejemplo calidad, artistas, personaje, escena o atributos. |
| **Catálogo de assets** | Índice local de archivos que el usuario ha registrado o descargado. Los metadatos del catálogo ayudan a encontrar y asociar los archivos, pero no garantizan su compatibilidad. |
| **Compilar / compilación** | Reunir los datos del proyecto y transformarlos en prompt positivo y negativo con el formato del perfil elegido. Compilar no genera una imagen. |
| **Conversión** | Analizar un prompt de origen y adaptarlo a otro perfil o interfaz. El informe indica cambios o pérdidas; no garantiza que el resultado visual sea idéntico. |
| **Diagnóstico** | Revisión de una imagen o del entorno para mostrar medidas, advertencias o resultados de analizadores. Sus resultados son indicios, no veredictos. |
| **Escena** | Elementos que comparten los sujetos: lugar, ambiente, iluminación, cámara, composición y estilo. |
| **Exportación** | Copia del prompt, proyecto, receta o archivos auxiliares para llevarlos a otra herramienta o conservarlos fuera de la instalación. |
| **Hub** | Área del Studio para registrar, buscar y gestionar assets y descargas autorizadas. |
| **Interfaz / destino** | Aplicación o formato al que se prepara un prompt o receta, por ejemplo A1111/Forge, SwarmUI o ComfyUI. |
| **Perfil** | Conjunto de reglas que describe cómo formatear el prompt para una familia o variante de modelo: dialecto, tags de calidad, negativos, pesos y otros ajustes. |
| **Proyecto** | Unidad de trabajo editable que reúne título, perfil, escena, personajes, atributos, prompts, receta y, cuando se usan, regiones o páginas. |
| **Receta** | Parámetros de generación y referencias de assets asociados al proyecto. Se guarda separada del contenido descriptivo del prompt. |
| **Taxonomía** | Catálogo de categorías y opciones seleccionables del editor, como entornos, iluminación, ropa o poses. Que una opción exista no significa que esté seleccionada. |
| **UI** | *User Interface* o interfaz de usuario: las páginas, controles, formularios y mensajes con los que se usa el Studio. |

## Prompts y lenguaje de modelos

| Término | Significado |
| --- | --- |
| **Prompt** | Instrucción textual que se entrega a un modelo o backend para describir el contenido deseado. Su efecto depende del modelo y del sistema de generación. |
| **Prompt positivo** | Texto que indica los elementos que se quieren incluir: sujetos, escena, composición, estilo y detalles. |
| **Prompt negativo** | Texto separado que indica elementos que se quieren evitar o reducir. No todos los modelos o destinos admiten este canal. |
| **Prompt libre** | Texto escrito directamente por el usuario, fuera de las opciones estructuradas de la taxonomía. |
| **Tag** | Etiqueta breve que representa un concepto visual, por ejemplo `blue eyes` o `forest`. El vocabulario y la interpretación dependen del checkpoint. |
| **Tags tipo booru** | Estilo de etiquetas concisas usado por ciertos modelos y sitios de imágenes. Suelen escribirse en inglés; no todos los modelos lo prefieren. |
| **Lenguaje natural (NL)** | Frases descriptivas, como “una escena iluminada por luz suave”, en vez de una lista de tags cortos. Algunos perfiles se compilan en este formato. |
| **Dialecto** | Forma de escribir y estructurar un prompt que espera un perfil: tags, lenguaje natural o una combinación híbrida. |
| **Perfil híbrido** | Perfil que combina características de tags y lenguaje natural. Su comportamiento concreto depende de la configuración del perfil. |
| **Normalización de tags** | Proceso que unifica variantes de escritura para comparar y deduplicar etiquetas, por ejemplo mayúsculas, espacios, guiones bajos o escapes. |
| **Clave canónica** | Identificador normalizado que el Tag Core usa para reconocer un tag aunque sus fuentes lo escriban de manera distinta. |
| **Deduplicación** | Eliminación de entradas repetidas conservando una sola aparición del mismo concepto. El compilador y las herramientas de tags la usan para evitar repeticiones. |
| **Conteo de personajes** | Tag que expresa cuántos sujetos hay, si el perfil lo necesita. El Studio puede derivarlo de las fichas para evitar conteos contradictorios escritos a mano. |
| **Identidad** | Nombre o concepto que identifica a un personaje dentro del prompt. No es una comprobación de identidad real de una persona. |
| **Artista / prefijo de artista** | Campo o tag relacionado con un estilo artístico. El prefijo o la frase cambia según el perfil; no implica que el sistema conozca ni valide la identidad del artista. |
| **Peso / weight** | Valor de énfasis aplicado a un tag en perfiles que admiten sintaxis ponderada. Los rangos y la interpretación varían; aumentar el peso no garantiza un efecto proporcional. |
| **Paréntesis de peso** | Convención textual común para indicar énfasis, como `(tag:1.2)`. Su significado depende del parser del backend. |
| **`BREAK`** | Marcador de separación de segmentos en interfaces/perfiles compatibles. Puede ignorarse, unirse o comportarse de forma distinta en otros destinos. |
| **Segmento** | Parte ordenada de un prompt separada de otras partes para organizar o priorizar instrucciones cuando el backend lo permite. |
| **Presupuesto de tokens** | Estimación de cuánto texto puede procesar un perfil o encoder. La estimación del Studio es orientativa; el encoder/backend impone el límite real. |
| **Token (en modelos)** | Unidad de texto que procesa un modelo. No equivale necesariamente a una palabra ni a un carácter. |
| **Palabra de activación / trigger word** | Tag que puede activar o reforzar un concepto aprendido por un LoRA u otro recurso. Debe consultarse la documentación del asset. |
| **Kaomoji** | Emoticono escrito con caracteres, como `>_<`. Algunas normalizaciones conservan sus guiones bajos y signos para no alterar su forma. |

## Modelos y archivos de generación

| Término | Significado |
| --- | --- |
| **Modelo** | Conjunto de parámetros entrenados que procesa una entrada y produce una salida. En este proyecto puede referirse a modelos de difusión, lenguaje, visión o análisis. |
| **Checkpoint** | Archivo de pesos del modelo principal de generación, normalmente asociado a una arquitectura y un formato concretos. Hay que respetar su model card y licencia. |
| **Fine-tune** | Modelo ajustado a partir de otro modelo para cambiar o especializar su comportamiento. Puede necesitar un perfil distinto aunque comparta arquitectura base. |
| **VAE** | *Variational Autoencoder* (autocodificador variacional). En difusión suele convertir imágenes entre píxeles y una representación latente, y viceversa. Un VAE incompatible puede afectar el color o el resultado; el Studio solo lo registra en la receta cuando corresponde. |
| **Latente** | Representación comprimida de una imagen que un modelo de difusión procesa durante la generación. No es directamente una imagen visible. |
| **LoRA** | *Low-Rank Adaptation*. Archivo adicional que adapta ciertos pesos del modelo para incorporar un estilo, sujeto o concepto. Requiere un modelo y backend compatibles. |
| **LyCORIS** | Familia de métodos y formatos de adaptación de bajo rango relacionados con LoRA, con variantes como LoHa o LoKr. Su compatibilidad y sintaxis dependen del backend. |
| **Embedding** | Vector o archivo aprendido que representa un concepto y que un backend compatible puede cargar mediante un nombre o referencia. No es intercambiable automáticamente entre modelos. |
| **Textual Inversion** | Técnica de aprendizaje que representa un concepto mediante un embedding asociado a una o varias palabras. Algunos usuarios llaman “embedding” al archivo resultante. |
| **ControlNet** | Familia de modelos/adaptadores que condicionan la generación con una señal espacial, como bordes, pose o profundidad. Requiere imagen/control, pesos compatibles y soporte en el backend. |
| **Upscaler** | Modelo o algoritmo que aumenta la resolución de una imagen. Puede ser una operación sobre píxeles o una segunda generación; no es lo mismo que ampliar el latente. |
| **Upscaling** | Proceso de aumentar dimensiones o detalle de una imagen. El resultado depende del método, modelo, escala y configuración. |
| **Hires / high-resolution pass** | Segunda etapa de generación a mayor resolución, normalmente partiendo de una imagen o latente previo. Los nombres y pasos exactos dependen del workflow. |
| **Sampler / muestreador** | Algoritmo que transforma progresivamente ruido en una muestra durante la difusión. Distintos samplers pueden cambiar velocidad y apariencia. |
| **Scheduler** | Regla que distribuye los niveles de ruido o pasos durante el muestreo. Aunque el nombre pueda coincidir con un sampler en una interfaz, son parámetros conceptualmente distintos. |
| **Steps / pasos** | Número de iteraciones de muestreo solicitadas. Más pasos no siempre mejoran la imagen y aumentan el tiempo. |
| **CFG / guidance scale** | Escala que controla cuánto sigue el modelo el condicionamiento del prompt en ciertos sistemas de difusión. Valores altos pueden producir resultados distintos o artefactos; la interpretación depende del modelo. |
| **Seed / semilla** | Valor que inicializa el ruido aleatorio. Ayuda a reproducir una generación si se mantienen modelo, prompt, sampler, parámetros y entorno; no garantiza igualdad entre versiones. |
| **Denoise / fuerza de cambio** | Nivel con que una operación img2img/inpaint puede apartarse de la imagen de origen. Valores mayores suelen permitir cambios más amplios, según backend. |
| **Resolución** | Ancho y alto de salida, normalmente expresados en píxeles. La compatibilidad y dimensiones recomendadas dependen del checkpoint. |
| **Relación de aspecto** | Proporción entre ancho y alto, por ejemplo 1:1, 3:2 o 9:16. |
| **Safetensors** | Formato de archivo para almacenar tensores y metadatos. El formato no certifica que un archivo sea seguro, auténtico o compatible. |
| **Metadatos** | Información guardada junto a un archivo o imagen, como prompt, modelo, semilla o parámetros. Puede faltar, estar incompleta o haber sido modificada. |
| **Model card** | Documento del autor/proveedor de un modelo que explica su propósito, requisitos, limitaciones, licencia y uso recomendado. |

## Operaciones de imagen y composición

| Término | Significado |
| --- | --- |
| **txt2img / text to image** | Generación de imagen condicionada principalmente por texto. |
| **img2img / image to image** | Generación que usa una imagen existente como punto de partida o condicionamiento. |
| **Inpainting** | Regeneración localizada de una imagen, normalmente dentro de una máscara. Necesita un backend que admita ese flujo. |
| **Outpainting** | Extensión de una imagen más allá de sus bordes originales mediante generación. No es una capacidad implícita de un prompt. |
| **Máscara / mask** | Imagen o mapa que identifica zonas de interés, protección o edición. El significado de colores y valores depende del backend. |
| **Región** | Caja o zona de una composición con prompt, peso u otros ajustes propios. Requiere un adaptador o extensión compatible. |
| **Prompting regional** | Técnica para asociar instrucciones a partes distintas de la imagen. Cada extensión puede usar una sintaxis, máscara o limitación diferente. |
| **Silueta** | Representación esquemática de sujeto o composición usada para planificar atributos y posiciones; no es una imagen generada. |
| **Capa / layer** | Elemento visual independiente de una silueta o composición que se puede ordenar o transformar en el editor. |
| **Wireframe** | Dibujo esquemático de la distribución de una página o panel. No contiene el render final de la ilustración. |
| **Panel / viñeta** | Área individual de una página de cómic o manga, con su propio encuadre, prompt y contenido. |
| **Layout** | Distribución espacial de paneles u objetos en una página o composición. |
| **Orden de lectura LTR / RTL** | LTR (*left to right*) indica lectura de izquierda a derecha; RTL (*right to left*), de derecha a izquierda. |
| **Render / renderizado** | Proceso de producir una salida visual. En el planificador de páginas, el render IA se envía al backend externo solo cuando se solicita. |
| **Render local de layout** | Wireframe o composición esquemática que el Studio puede dibujar sin ejecutar un modelo de difusión. |

## Servicios, formatos e interfaces

| Término | Significado |
| --- | --- |
| **A1111 / AUTOMATIC1111** | Interfaz web de Stable Diffusion conocida por sus endpoints y extensiones. Sus extensiones no forman parte automáticamente del Studio. |
| **Forge** | Interfaz de generación derivada del ecosistema WebUI de Stable Diffusion. Puede tener diferencias de API y extensiones respecto a A1111. |
| **ComfyUI** | Interfaz basada en grafos de nodos. Un workflow describe nodos conectados; un prompt de texto no equivale por sí solo a un workflow completo. |
| **SwarmUI** | Interfaz de generación que puede coordinar backends y añade formatos/sintaxis propios. La compatibilidad depende de su API y versión. |
| **Workflow** | Grafo o secuencia de operaciones que define cómo cargar modelos, condicionar, muestrear y guardar una imagen. |
| **Nodo** | Componente de un workflow, por ejemplo cargar checkpoint, aplicar LoRA, codificar texto o muestrear. Los nodos de terceros pueden no estar instalados. |
| **Extensión / plugin** | Código añadido a una aplicación externa para introducir funciones. Un archivo exportado para una extensión necesita que esa extensión esté instalada y sea compatible. |
| **Adaptador** | Componente que traduce los datos neutrales del proyecto a un formato o API de destino. Puede no representar todos los campos. |
| **API** | *Application Programming Interface*: interfaz de software que permite que dos programas intercambien solicitudes y respuestas. |
| **Endpoint** | Dirección específica de un servicio o API, con una ruta y protocolo determinados. Un endpoint configurado no garantiza que el servicio esté disponible. |
| **Token de API / API key** | Credencial secreta que autoriza solicitudes a un proveedor. Debe mantenerse privada y guardarse solo donde el servicio espera recibirla. |
| **OpenAI-compatible** | API que imita, total o parcialmente, el formato de solicitudes/respuestas de OpenAI. Compatibilidad de formato no significa que sea el servicio de OpenAI. |
| **Infotext** | Texto de metadatos de generación que algunas interfaces guardan con un prompt y parámetros, por ejemplo en imágenes PNG. |
| **JSON** | Formato de texto estructurado para guardar objetos, listas y valores. Se usa para proyectos, configuración y recetas. |
| **ZIP** | Archivo contenedor que agrupa el proyecto y sus archivos exportados. No instala automáticamente esos contenidos en la aplicación destino. |
| **Manifest** | Archivo del paquete exportado que lista archivos incluidos y datos de formato o compatibilidad. |
| **Diff** | Comparación que muestra diferencias entre dos prompts, proyectos, taxonomías o versiones. |
| **Importar** | Leer texto, metadatos, receta o proyecto y convertir los datos reconocidos en una estructura editable. |
| **Exportar** | Escribir un proyecto o sus datos en un formato que se puede copiar, descargar o abrir en otra herramienta. |

## Modelos de lenguaje, visión y análisis

| Término | Significado |
| --- | --- |
| **IA / modelo de inteligencia artificial** | Nombre general para sistemas entrenados que realizan tareas como generar, describir, clasificar o transformar datos. No todos los analizadores son generativos. |
| **LLM** | *Large Language Model* (modelo grande de lenguaje). Procesa texto y puede convertir descripciones en datos estructurados. En el Studio es opcional; configuración no equivale a disponibilidad o exactitud. |
| **VLM** | *Vision Language Model* (modelo de visión y lenguaje). Procesa imágenes y texto para describir o responder preguntas visuales. Si es externo, la imagen se transmite al servicio cuando se invoca esa acción. |
| **LLM local** | Modelo de lenguaje ejecutado en el mismo runtime o equipo que el servicio que lo consulta. “Local” en un cuaderno significa local al runtime remoto, no necesariamente a la computadora del usuario. |
| **Ollama** | Aplicación/servicio para descargar y ejecutar ciertos LLMs. El Studio puede conectarse a su API; Ollama y el modelo no forman parte del compilador. |
| **Fallback / respaldo** | Alternativa que se utiliza cuando el servicio principal no está configurado o falla. El Studio puede recurrir a un analizador local y debería mostrarlo como aviso. |
| **Analizador determinista** | Reglas fijas que extraen etiquetas de un vocabulario conocido. Con la misma entrada y reglas suele producir el mismo resultado; no tiene la comprensión abierta de un LLM. |
| **Tagger** | Clasificador de imágenes que asigna etiquetas según su vocabulario. Sus resultados son predicciones con umbrales, no una descripción infalible. |
| **WD14** | Familia de modelos de etiquetado de imágenes asociada a vocabularios estilo Danbooru. Los modelos y archivos de etiquetas se obtienen por separado y mantienen sus términos. |
| **PixAI Tagger** | Familia de modelos de etiquetado visual con vocabulario y preprocesado propios. Solo es utilizable si su modelo, etiquetas y runtime son compatibles. |
| **Tag Core** | Capa del Studio que reúne y normaliza tags de varias fuentes, elimina duplicados y los presenta en un formato adecuado al perfil. |
| **Label set** | Conjunto ordenado de etiquetas asociado a un modelo de clasificación. Dos modelos con el mismo vocabulario pueden compartir una representación de ese conjunto. |
| **Umbral / threshold** | Puntuación mínima que una predicción debe alcanzar para mostrarse como etiqueta. Un umbral más alto suele ser más selectivo, pero no asegura corrección. |
| **OCR** | *Optical Character Recognition* (reconocimiento óptico de caracteres): extracción de texto visible en una imagen. Solo aplica cuando hay un OCR instalado o configurado. |
| **Transcripción / speech to text** | Conversión de voz a texto mediante un modelo de audio. Puede requerir paquetes, archivos de modelo y recursos adicionales. |
| **Whisper** | Familia de modelos de reconocimiento y transcripción de voz. Cuando se usa localmente, requiere instalar el runtime y descargar un modelo compatible. |
| **MediaPipe** | Conjunto de herramientas de percepción que puede detectar landmarks, manos o pose. Sus resultados dependen del modelo, versión, imagen y condiciones. |
| **Landmark / punto de referencia** | Coordenada detectada para una parte del cuerpo u objeto, como articulaciones de una mano. No es una medición clínica ni una garantía de anatomía correcta. |
| **Mapa de bordes** | Imagen derivada que resalta contornos y cambios visuales. Puede ayudar a estudiar la estructura, pero no representa profundidad real. |
| **Mapa de profundidad** | Estimación de qué zonas parecen cercanas o lejanas. Es relativa y puede fallar; no equivale necesariamente a distancia física. |
| **Mapa de pose / esqueleto** | Estimación de puntos corporales y sus conexiones para visualizar una pose. No es una captura exacta del esqueleto real. |
| **Falso positivo** | Resultado marcado por el analizador que no corresponde a un defecto o rasgo real. |
| **Falso negativo** | Rasgo o defecto presente que el analizador no detecta. |
| **Plan de corrección** | Sugerencias agrupadas que puede producir el diagnóstico, por ejemplo tags negativos o áreas a revisar. No edita ni regenera la imagen automáticamente. |

## Hardware y ejecución

| Término | Significado |
| --- | --- |
| **CPU** | *Central Processing Unit*: procesador general del equipo. El servidor web y la compilación del Studio funcionan en CPU. |
| **GPU** | *Graphics Processing Unit*: procesador paralelo, usado para gráficos y, con el runtime correcto, ciertas inferencias. Tener GPU no significa que todas las tareas la usen. |
| **NPU** | *Neural Processing Unit*: acelerador especializado para cargas de IA, disponible solo con hardware, drivers y proveedor de runtime compatibles. |
| **TPU** | *Tensor Processing Unit*: acelerador de Google para operaciones tensoriales, normalmente en entornos de nube compatibles. No se activa por tener una GPU. |
| **Acelerador** | Hardware especializado que puede ejecutar algunas operaciones con más rapidez. Requiere soporte coordinado de modelo, runtime, controlador y aplicación. |
| **Runtime** | Entorno de ejecución, local o remoto, con sistema operativo, intérprete, bibliotecas y recursos disponibles. En notebooks suele ser una máquina virtual temporal. |
| **RAM** | Memoria principal del sistema. Los modelos opcionales pueden consumir mucha RAM al cargarse o procesar archivos. |
| **VRAM** | Memoria dedicada de una GPU. Es independiente de la RAM del sistema y limita el tamaño de algunos modelos/cargas. |
| **ONNX** | Formato abierto para representar modelos de aprendizaje automático y ejecutarlos en distintos runtimes. Convertir a ONNX no garantiza soporte de todos los operadores. |
| **ONNX Runtime** | Motor para ejecutar modelos ONNX en CPU o en proveedores acelerados disponibles. La aceleración depende del paquete, controlador y dispositivo. |
| **Proveedor de ejecución** | Implementación de ONNX Runtime que ejecuta operaciones en CPU, GPU u otro acelerador. Un proveedor instalado puede no ser utilizable en el equipo actual. |
| **Optimización de recursos** | Ajustes del Studio para limitar hilos, concurrencia o consumo de ciertos workers. No convierte el hardware ni acelera tareas que no admiten ese dispositivo. |
| **Modo de bajo consumo** | Configuración conservadora de memoria, hilos o concurrencia para reducir la presión sobre el sistema. Puede reducir el rendimiento. |
| **Worker** | Proceso o tarea separada que realiza trabajo en segundo plano, como analizar imágenes o procesar descargas. |
| **Cola de trabajos** | Lista persistente de trabajos pendientes o activos, como descargas. No debe confundirse con un sampler o cola interna de un modelo. |
| **Concurrencia** | Cantidad de tareas que se ejecutan al mismo tiempo. Más concurrencia puede consumir más memoria, conexiones y CPU. |
| **Colab** | Entorno de notebooks alojado por Google. Su almacenamiento y runtime pueden ser temporales y sus aceleradores están sujetos a disponibilidad. |
| **Kaggle Notebooks** | Entorno de notebooks de Kaggle. Los límites, red, almacenamiento y aceleradores dependen de la sesión y la cuenta. |
| **Lightning.ai** | Plataforma de cómputo en nube que ofrece entornos de desarrollo/notebooks. Persistencia y recursos dependen de la configuración del usuario. |
| **Túnel** | Servicio que crea una URL de acceso a un servidor que corre en otra máquina. Un túnel público no añade login a la aplicación. |
| **URL pública** | Dirección accesible desde Internet. Protege cualquier servidor expuesto con controles de acceso adecuados. |
| **Disco efímero** | Almacenamiento que puede borrarse al terminar o reiniciar una sesión de nube. Exporta proyectos antes de perder el runtime. |

## Descargas, datos y seguridad

| Término | Significado |
| --- | --- |
| **Asset** | Archivo usado o catalogado por el usuario, como checkpoint, LoRA, embedding, VAE o imagen de referencia. |
| **Descarga reanudable** | Descarga que puede continuar desde un archivo parcial si el servidor y los validadores HTTP lo permiten. No todos los proveedores la soportan. |
| **aria2c** | Programa externo de descarga con soporte de conexiones y continuación. Solo se usa cuando está instalado y la URL es compatible. |
| **wget** | Herramienta de línea de comandos para descargar archivos HTTP(S). Su disponibilidad depende de la instalación del sistema. |
| **gdown** | Herramienta de terceros para descargar ciertos archivos compartidos de Google Drive. No elude permisos, captchas ni controles de acceso. |
| **Proveedor** | Servicio externo que aloja modelos, archivos, APIs o modelos de lenguaje/visión. Cada proveedor define sus propios permisos, límites y términos. |
| **Credencial / secreto** | Token, contraseña o clave que permite acceso a un servicio. Debe mantenerse confidencial y nunca incluirse en un prompt público. |
| **DATA_DIR** | Directorio de datos configurable donde la instalación conserva proyectos, preferencias, catálogo, descargas y otros archivos del usuario. |
| **Persistencia** | Conservación de datos después de cerrar una página o proceso. Un runtime temporal puede perder sus datos aunque la aplicación guarde correctamente. |
| **JSON atómico** | Forma de guardar JSON escribiendo primero un archivo temporal y sustituyendo el anterior al finalizar, para reducir el riesgo de dejar datos truncados. |
| **SSRF** | *Server-Side Request Forgery*: riesgo de que el servidor sea inducido a solicitar direcciones internas no autorizadas. El Hub restringe URLs para reducir este riesgo. |
| **CSRF** | *Cross-Site Request Forgery*: ataque que intenta hacer que el navegador envíe acciones no deseadas. Django usa tokens/orígenes confiables para proteger solicitudes. |
| **Login / autenticación** | Proceso para comprobar quién accede al sistema. La aplicación no incorpora cuentas/login; por eso una instalación expuesta necesita protección externa. |
| **Puerta de edad** | Confirmación para acceder a funciones o contenido NSFW. No es una verificación legal de identidad o edad. |
| **NSFW** | *Not Safe For Work*: etiqueta general para contenido adulto o no adecuado en todos los contextos. La definición y obligaciones dependen del contexto y la ley. |
| **Consentimiento extremo** | Confirmación adicional que puede requerirse para opciones señaladas como contenido extremo. No sustituye la puerta de edad ni las reglas de seguridad. |
| **Regla dura de seguridad** | Validación obligatoria del servidor que impide compilar/exportar contenido sexual con personajes menores, de edad desconocida o con presentación infantil. |
| **Aviso de riesgos / disclaimer** | Texto que explica riesgos y responsabilidades antes de habilitar determinadas opciones. Leerlo no cambia las licencias de terceros ni la legislación. |
| **Terceros** | Personas, proyectos, modelos, servicios o dependencias que no son parte del material original del Studio y conservan sus propios términos. |
| **Licencia** | Condiciones legales que determinan cómo puede usarse, modificarse o redistribuirse una obra. Cada modelo o asset puede tener una licencia distinta. |
| **Unlicense** | Licencia/dedicación de dominio público usada para el material original cubierto por el repositorio. No cubre automáticamente modelos, dependencias o contenido de terceros. |

## Rutas para aprender más

- [[Prompts y compilación|Prompts-y-compilacion]]
- [[Silueta y regiones|Silueta-y-regiones]]
- [[Hub y assets|Hub-y-assets]]
- [[Describir con texto y adjuntos|Describir-con-texto-y-adjuntos]]
- [[Importar, convertir y exportar|Importar-convertir-y-exportar]]
- [[Referencia y diagnóstico|Referencia-y-diagnostico]]
- [[Ajustes, privacidad y seguridad|Ajustes-privacidad-y-seguridad]]
- [README técnico del proyecto](https://github.com/rgomezs2000/sd-prompter-studio)
