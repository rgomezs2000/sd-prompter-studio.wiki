# Preguntas frecuentes

## ¿El Studio genera imágenes?

No. El Studio prepara prompts, recetas y planes. El render opcional de páginas
se delega a una API externa configurada; para generar imágenes individuales
usa el prompt exportado en tu backend.

## ¿Necesito GPU?

No para crear proyectos, editar la taxonomía o compilar prompts. Algunos
analizadores locales y modelos externos tienen sus propios requisitos de
hardware y memoria.

## ¿Configurar un LLM significa que está funcionando?

No. La configuración indica dónde y qué modelo intentar usar, pero el servicio
puede estar apagado, inaccesible o sin el modelo descargado. Comprueba su
estado y revisa los avisos; el analizador local puede ser el fallback.

## ¿Por qué funciona local pero falla en Colab o en un cuaderno?

El cuaderno ejecuta el Studio dentro de otra máquina y otro runtime. Sus datos,
servicios, modelo LLM, archivos y túneles no son los de tu equipo local. Un
túnel expirado o una página de error HTML tampoco equivale a una respuesta de
LLM. Reinicia o vuelve a configurar el runtime remoto y usa el enlace generado
por esa sesión.

## ¿Por qué el actualizador dice que omitió `git pull`?

Para proteger cambios locales sin guardar. Revisa el estado del repositorio en
el runtime antes de limpiar o actualizar; exporta cualquier trabajo que quieras
conservar.

## ¿Qué diferencia hay entre el prompt y la receta?

El prompt describe el contenido visual. La receta guarda checkpoint, sampler,
pasos, dimensiones, LoRA y otros parámetros disponibles. Algunos se convierten
en tags para ciertos destinos y otros se usan como nodos o ajustes externos.

## ¿Una conversión garantiza la misma imagen?

No. Los tags y parámetros tienen distintos efectos según perfil, checkpoint,
extensiones y backend. Lee el informe de conversión y revisa manualmente los
elementos que el destino no admite.

## ¿Por qué no puedo añadir un atributo desde el banco?

Comprueba si es un rating o un tag duplicado, y si la solicitud remota falló.
Los ratings no se usan como atributos de prompt. Como alternativa, puedes
escribir un atributo libre si corresponde.

## ¿El análisis de imagen verifica edad o identidad?

No. Los analizadores son herramientas de asistencia y no verifican identidad ni
edad. La persona usuaria debe comprobar y declarar la información pertinente.

## ¿Dónde se guardan los proyectos?

En el almacenamiento local de la instalación. En un runtime de nube temporal,
descarga la exportación ZIP antes de que el entorno cierre.

## ¿Puedo abrir la aplicación públicamente?

La aplicación no incorpora login. Si la expones, coloca una capa de
autenticación y controles de acceso delante, y protege cualquier token
configurado.

## ¿Por qué la salida no contiene una opción que veo en la paleta?

Que una opción esté disponible no la selecciona automáticamente. Comprueba si
está marcada en el proyecto, si un texto libre la incluye o si el perfil la
transforma. Compila y revisa los bloques antes de exportar.

## ¿Dónde encuentro más información?

- [[Primeros-pasos|Primeros pasos]]
- [[Prompts-y-compilacion|Prompts y compilación]]
- [[Describir-con-texto-y-adjuntos|Describir con texto y adjuntos]]
- [[Importar-convertir-y-exportar|Importar, convertir y exportar]]
- [README y documentación técnica](https://github.com/rgomezs2000/sd-prompter-studio)
