# Proyectos y editor

Un proyecto agrupa las decisiones que forman un prompt: perfil, escena,
personajes, atributos, receta, instrucciones positivas y negativas, y planes
opcionales de regiones o páginas.

## Crear y mantener un proyecto

- Crea un proyecto desde el inicio y asigna un título reconocible.
- Abre un proyecto para continuar editándolo.
- Guarda después de modificar campos, opciones o receta.
- Usa la exportación ZIP como copia portable, especialmente antes de cerrar un
  runtime en la nube.
- Elimina solo proyectos que ya no necesites; una exportación previa permite
  conservar el estado fuera del Studio.

## Estructura de trabajo

### Perfil

El perfil adapta la forma del prompt a la familia de modelo. Selecciona el que
corresponda al checkpoint de destino. Si cambias checkpoint, vuelve a revisar
el perfil, la receta y los avisos.

### Escena

La escena contiene el entorno, el momento, la iluminación, la cámara, la
composición y el estilo compartidos por todos los personajes.

### Personajes

Cada personaje tiene sus propios rasgos, identidad, apariencia, ropa, pose y
otros detalles. Separarlos evita que un atributo personal se aplique
accidentalmente a toda la escena.

### Atributos

Los atributos permiten añadir tags del banco o texto libre fuera de las
categorías habituales. Se conservan con el proyecto y se incluyen en el prompt
compilado evitando duplicar tags ya presentes en otros bloques.

### Receta

La receta reúne los datos que ayudan a reproducir o exportar el trabajo:
checkpoint, VAE, LoRA/embeddings y parámetros de generación disponibles. La
receta no es lo mismo que el prompt y no todos los destinos interpretan todos
sus campos.

## Trabajar con los campos

- Usa controles de taxonomía para opciones frecuentes.
- Usa texto libre cuando un tag no exista como control.
- Mantén los tags de escena en la escena y los rasgos propios en su personaje.
- Conserva por separado los elementos no deseados en el prompt negativo.
- Compila con frecuencia para revisar cómo se combinan los bloques.

## Cambios sin guardar

Si la interfaz indica que hay cambios pendientes, guarda antes de salir o
cambiar de proyecto. En cuadernos, recuerda que el estado pertenece al runtime
remoto y puede desaparecer al reiniciarlo.

## Flujo sugerido

1. Elige el perfil.
2. Describe la escena.
3. Añade cada personaje por separado.
4. Añade atributos y ajustes de receta necesarios.
5. Compila, revisa y guarda.

Ver también [[Personajes-y-escena|Personajes y escena]], [[Silueta-y-regiones|Silueta y regiones]],
[[Prompts-y-compilacion|Prompts y compilación]] y [[Importar-convertir-y-exportar|Importar, convertir y exportar]].
