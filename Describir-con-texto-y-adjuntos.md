# Describir con texto y adjuntos

La página **Describir** convierte una descripción en campos estructurados y un
proyecto editable. Está pensada como punto de partida, no como una autoridad
que decide por ti.

## Describir una escena

1. Escribe una descripción visual en español o inglés.
2. Escoge perfil, interfaz y modo de contenido si están disponibles.
3. Ejecuta el análisis.
4. Revisa los campos detectados: personajes, escena, tags positivos y
   negativos, notas y avisos.
5. Edita el resultado y crea o actualiza un proyecto.
6. Compila el proyecto antes de copiar o exportar.

El resultado puede generarse con un LLM configurado o con el analizador local.
Si el servicio LLM no está configurado o falla, la página puede usar el
analizador local y mostrar un aviso. La calidad y el tiempo dependen del modelo
y del hardware.

## Comprender el resultado

- El servicio intenta mantener los tags en inglés aunque la descripción esté
  en español.
- El analizador local reconoce un vocabulario limitado y determinista; no es un
  modelo generativo.
- Si el LLM omite algunos detalles conocidos, el analizador local puede
  complementar el resultado.
- Comprueba nombres, conteos, edades, acciones y relaciones antes de aceptar.
- Los términos ambiguos se pueden omitir o aparecer en notas; edita el proyecto
  para resolverlos.

## Adjuntar archivos

La página puede extraer contexto de archivos compatibles, como texto,
documentos, imágenes y medios de voz/video cuando están instalados los
componentes opcionales. La disponibilidad de cada formato se indica en el
flujo. El texto extraído se puede revisar antes de usarlo como contexto.

Los adjuntos tienen límites de cantidad y tamaño. Si no se procesa un archivo,
lee el mensaje de la página y pega manualmente el fragmento relevante.

## Voz

Cuando está habilitada la grabación del navegador, puedes dictar una
descripción. Para transcribir archivos de voz puede ser necesario instalar un
extra y descargar un modelo local. Revisa los requisitos técnicos en
[DEPLOYMENT.md](https://github.com/rgomezs2000/sd-prompter-studio/blob/main/docs/DEPLOYMENT.md).

## LLM configurado no siempre significa disponible

Que exista un endpoint/modelo en Ajustes no confirma que el servicio esté en
línea. Si falla:

1. Comprueba que el servidor/modelo está iniciado.
2. Verifica endpoint, nombre del modelo y conectividad desde la máquina donde
   corre el Studio.
3. Vuelve a probar o usa el analizador local.
4. Lee los avisos antes de interpretar el resultado como generado por LLM.

Los endpoints de cuadernos se ejecutan dentro del runtime remoto. Un túnel
caído o una página de “no hay interface” no es una respuesta válida del modelo.

## Contenido adulto

El modo NSFW puede exigir confirmación de edad y otros controles. El Studio
bloquea contenido sexual con personajes menores, edad desconocida o presentación
infantil. Consulta [[Ajustes, privacidad y seguridad|Ajustes-privacidad-y-seguridad]].

Ver también [[Proyectos y editor|Proyectos-y-editor]] y [[Preguntas frecuentes|Preguntas-frecuentes]].
