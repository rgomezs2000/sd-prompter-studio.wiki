# Referencia y diagnóstico

Referencia ayuda a estudiar una imagen de inspiración; Diagnóstico ayuda a
revisar una imagen ya generada. Ninguna de las dos herramientas modifica ni
regenera la imagen.

## Referencia

Puedes cargar una imagen, recortar una zona y analizar localmente rasgos
técnicos como color, iluminación y contraste. El Studio puede sugerir controles
de paleta o iluminación, que puedes aceptar, rechazar o editar antes de
aplicarlos a un proyecto.

Las capas opcionales de borde, profundidad y pose pueden requerir modelos
locales adicionales. La disponibilidad se indica en la herramienta.

### VLM externo

Si se configura un modelo visual externo, úsalo únicamente mediante la acción
explícita de análisis externo. Esa acción envía la imagen al servicio
configurado. El análisis local no la envía. Revisa el proveedor y su política
de datos antes de compartir imágenes.

## Diagnóstico de imagen

El diagnóstico técnico puede revisar propiedades de archivo y calidad visual,
como dimensiones, exposición, enfoque, ruido o compresión. Los analizadores
opcionales pueden buscar indicios sobre manos o anatomía y generar sugerencias
de corrección.

- Un detector de manos puede indicar manos y puntos de referencia.
- Un clasificador de anomalías puede señalar etiquetas asociadas a posibles
  defectos.
- Un análisis semántico externo puede describir áreas visuales si lo solicitas.
- El plan de corrección puede sugerir negativos, refuerzos positivos o zonas
  para revisar.

Estos resultados son aproximaciones; pueden producir falsos positivos y
negativos. No son veredictos sobre la calidad, identidad o edad de las personas
representadas.

## Aplicar sugerencias

Puedes copiar sugerencias o aplicar ciertos negativos a un proyecto. Revisa
cada elemento antes de incorporarlo: una etiqueta adicional puede alterar el
resultado de maneras inesperadas.

El Studio no hace inpainting ni vuelve a generar la imagen. Para ello, lleva el
prompt corregido a tu aplicación de generación.

## Rendimiento

El análisis básico no requiere los modelos opcionales. Tagger, profundidad,
pose, manos, anatomía, VLM y transcripción pueden requerir memoria, descargas,
acelerador o credenciales. Comprueba el estado mostrado y los requisitos de
[despliegue](https://github.com/rgomezs2000/sd-prompter-studio/blob/main/docs/DEPLOYMENT.md).

Ver también [[Describir-con-texto-y-adjuntos|Describir con texto y adjuntos]] y
[[Ajustes-privacidad-y-seguridad|Ajustes, privacidad y seguridad]].
