# Personajes y escena

La separación entre personajes y escena es la clave para mantener un prompt
legible y reutilizable.

## Controles de escena

La escena describe lo que comparten los sujetos: lugar, entorno, clima,
iluminación, cámara, encuadre, perspectiva, estilo visual, paleta y elementos
de fondo.

1. Abre la sección **Escena** del proyecto.
2. Busca o selecciona controles relevantes.
3. Añade detalles libres si el control adecuado no existe.
4. Comprueba el prompt compilado para verificar el orden y la salida.

Seleccionar un control añade sus tags o frase al prompt. Que un concepto exista
en la paleta no significa que se agregue automáticamente: solo se compilan las
opciones seleccionadas y el texto libre introducido.

## Fichas de personaje

Usa una ficha por sujeto. Puedes describir, según el caso:

- identidad o descripción general;
- edad/presentación, cabello, ojos, piel y complexión;
- rasgos faciales, maquillaje y accesorios;
- ropa y calzado;
- pose, expresión y actividad;
- otros tags libres.

Los conteos de personajes se derivan de las fichas. No hace falta escribir
manualmente tags de conteo si el proyecto ya contiene las fichas.

## Varias personas

Añade una ficha por persona y verifica las asociaciones. Los atributos de
escena se comparten; los atributos de la ficha solo se aplican a ese personaje.
Para acciones o relaciones entre personas, expresa con claridad quién participa
y revisa el resultado compilado.

## Opciones, pesos y texto libre

Algunos controles tienen un peso sugerido y pueden ajustarse desde el editor.
Un peso modifica la intensidad del tag cuando el perfil de destino admite esa
sintaxis. Perfiles de lenguaje natural pueden interpretar el peso de forma
diferente o no emitirlo como sintaxis de tags.

El banco de tags permite agregar etiquetas que no forman parte de la taxonomía
curada. El texto libre ofrece flexibilidad, pero el Studio no puede validar que
cualquier tag funcione con todos los modelos.

## Escena y términos relacionados

Algunos lugares incluyen sus propios tags y no deben confundirse con tags
adicionales implícitos. Si quieres un concepto concreto, selecciónalo o
escríbelo expresamente y revisa el resultado.

## Modo de contenido

El proyecto distingue contenido seguro y NSFW. Algunas opciones adultas solo
se muestran cuando se cumplen las confirmaciones de acceso y configuración.
Lee [[Ajustes-privacidad-y-seguridad|Ajustes, privacidad y seguridad]] antes de trabajar con contenido adulto.

## Buenas prácticas

- Prefiere un detalle claro por control; evita repetirlo en varios campos.
- Describe la escena una vez y mantén los rasgos del sujeto en su ficha.
- Revisa los duplicados después de pegar o importar tags.
- Compila para confirmar que la salida refleja tus selecciones.

Ver también [[Banco-de-tags-y-atributos|Banco de tags y atributos]], [[Prompts-y-compilacion|Prompts y compilación]] y
[[Silueta-y-regiones|Silueta y regiones]].
