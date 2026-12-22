# Importar, convertir y exportar

Estas herramientas ayudan a reutilizar un prompt existente y a preparar una
salida para otra aplicación.

## Importar un prompt

1. Abre **Importar** y pega el prompt o selecciona una imagen compatible.
2. Revisa los campos detectados, los parámetros y los duplicados.
3. Escoge si quieres reemplazar el contenido actual o agregarlo.
4. Aplica el resultado a un proyecto y verifica el compilado.

La importación puede reconocer texto de prompt, infotext de A1111 y metadatos
de imágenes compatibles. Para PNG/JPEG de SwarmUI puede recuperar el prompt y
parámetros guardados en la imagen. Si los metadatos no existen, no se puede
reconstruir información que no esté incluida.

## Importar una receta

El Studio puede leer formatos de receta compatibles de SwarmUI o proyectos
exportados por el propio Studio. La importación de receta recupera prompts y
algunos parámetros, pero no necesariamente restaura personajes, regiones,
páginas y cada detalle estructurado del proyecto original.

## Convertir

1. Indica el prompt y los canales positivo/negativo.
2. Selecciona perfil e interfaz de origen, si se conocen.
3. Selecciona el perfil e interfaz de destino.
4. Ejecuta la conversión.
5. Examina el informe de elementos añadidos, eliminados, ajustados o no
   compatibles.
6. Guarda el resultado en un proyecto o copia el texto.

La conversión normaliza y adapta texto; no traduce el modelo visual ni
garantiza que dos checkpoints produzcan la misma imagen. Extensiones y
parámetros exclusivos del backend pueden requerir ajuste manual.

## Exportar

Puedes copiar prompts, descargar texto/JSON y exportar un ZIP con el proyecto,
receta, manifest y archivos auxiliares aplicables. El paquete puede incluir
formatos para A1111/Forge, workflows de ComfyUI, una receta de referencia para
SwarmUI y planes regionales o de páginas.

El contenido del paquete depende del perfil, la receta y el destino. Revisa el
manifest y los avisos; no todo archivo es ejecutable en cada aplicación.

## Preset de SwarmUI

Si el servicio está configurado, el editor puede crear o actualizar un preset
T2I de SwarmUI mediante su integración. Esta acción guarda los parámetros
compatibles; no inicia una generación de imagen.

## Solución de problemas

- **No se detectan parámetros:** la imagen puede no contener metadatos o usar
  un formato no reconocido.
- **Se pierde una opción al convertir:** revisa el informe de compatibilidad;
  puede que el destino no tenga equivalente.
- **No abre un workflow:** verifica que tu versión del backend tenga los nodos
  requeridos y que la receta corresponda a esa plantilla.
- **Prompt repetido:** revisa los duplicados del texto importado y los tags
  emitidos por varios campos.

Ver también [[Prompts y compilación|Prompts-y-compilacion]], [[Silueta y regiones|Silueta-y-regiones]] y
[[Páginas de cómic y manga|Paginas-de-comic-y-manga]].
