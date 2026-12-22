# Ajustes, privacidad y seguridad

Los ajustes controlan la experiencia del Studio y los servicios opcionales
conectados a él.

## Preferencias

Según la instalación puedes ajustar idioma, tema, estilo por defecto, perfil,
rutas, rendimiento, concurrencia de descargas, servicios y taxonomía. Cambiar
una preferencia global no necesariamente modifica proyectos ya creados.

## Taxonomía

La taxonomía permite revisar categorías y opciones de escena/personaje,
etiquetas, frases para perfiles de lenguaje natural y metadatos visuales. Se
puede editar desde la vista estructurada o importar un JSON compatible.

Antes de guardar:

1. Comprueba las etiquetas y traducciones.
2. Revisa el diff de una importación.
3. Guarda una copia de la versión anterior.
4. Verifica el resultado en un proyecto de prueba.

Los identificadores importantes para reglas de seguridad están protegidos.
Modificar una taxonomía no garantiza que las etiquetas sean compatibles con
cualquier modelo.

## Credenciales

Los tokens de servicios se guardan separados de los proyectos y de sus
exportaciones. Configura únicamente las credenciales necesarias. Si compartes
una instancia, protege el archivo y el equipo que almacena esas claves.

## Privacidad de imágenes y texto

- Las funciones locales procesan los archivos en el runtime del Studio.
- Un servicio LLM/VLM externo recibe datos solo al usar esa integración; lee la
  configuración y los términos del proveedor.
- La app remota en un cuaderno procesa datos dentro del runtime remoto.
- Los túneles públicos dan acceso a la app a quienes posean el enlace; la app
  no tiene login propio.

Evita subir material privado o confidencial a servicios cuya política no hayas
revisado.

## NSFW y reglas de seguridad

El modo NSFW puede requerir una puerta de edad, confirmación y aceptación de
avisos. Algunos controles adultos o extremos solo se muestran cuando se
habilitan los permisos correspondientes.

El Studio aplica una regla no desactivable: no compila ni exporta contenido
sexual con personajes menores, de edad desconocida o con presentación
infantil. Si el proyecto se bloquea, revisa edades, apariencia, tags,
atributos, prompt libre y contenido de los paneles.

Los controles de desenfoque y visibilidad son preferencias de interfaz; no
eliminan la responsabilidad de cumplir las leyes y reglas de las plataformas.

## Assets y contenido de terceros

El usuario es responsable de respetar licencias, privacidad, derechos de autor
y términos de uso de los modelos, imágenes, prompts y archivos que incorpora.
La licencia del Studio no se extiende automáticamente a esos materiales.

Ver también [[Hub-y-assets|Hub y assets]], [[Referencia-y-diagnostico|Referencia y diagnóstico]] y la
[licencia del proyecto](https://github.com/rgomezs2000/sd-prompter-studio/blob/main/NOTICE.md).
