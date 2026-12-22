# Páginas de cómic y manga

El planificador ayuda a organizar páginas y paneles con prompts independientes.
La salida inicial es un plan y un layout; el render final IA es opcional.

## Crear una página

1. Abre el planificador desde el proyecto.
2. Añade una página y elige un layout de uno a cuatro paneles.
3. Define el orden de lectura, LTR o RTL.
4. Para cada panel, ajusta encuadre, prompt positivo, negativo y personajes.
5. Añade entorno, diálogo o cartela si corresponde.
6. Comprueba las cajas y el orden visual en el wireframe.
7. Guarda el proyecto y exporta las páginas cuando quieras continuar fuera del
   Studio.

Las coordenadas de panel describen el layout. Un wireframe local permite
revisarlo sin utilizar un modelo de imagen.

## Render final opcional

Si configuras un backend compatible, puedes solicitar el render final de una
página. El Studio envía los prompts de panel al servicio externo al pulsar la
acción de render y confirmar. El servicio, el hardware y sus límites controlan
el tiempo y el resultado.

El render compuesto puede incluir bordes, título, diálogos y cartelas. La
imagen final se conserva aparte del proyecto y puede descargarse desde la
interfaz.

## Antes de renderizar

- Confirma el backend y su dirección.
- Revisa el prompt compilado de cada panel.
- Asegúrate de que el backend tenga el checkpoint y los assets seleccionados.
- Considera que una página hace varias solicitudes, una por panel, y puede
  tardar.
- No renderices contenido bloqueado por las reglas de seguridad.

## Exportación

El paquete puede incluir el plan de páginas, prompts de panel y wireframes.
Comprueba el manifest: la presencia del plan o un wireframe no significa que se
haya generado una imagen final.

Ver también [[Prompts y compilación|Prompts-y-compilacion]], [[Silueta y regiones|Silueta-y-regiones]] y
[[Importar, convertir y exportar|Importar-convertir-y-exportar]].
