# Hub y assets

El Hub sirve para registrar, buscar y gestionar assets que usarás en otra
herramienta: checkpoints, LoRA, VAE, embeddings y otros archivos compatibles.
No contiene todos los modelos ni cambia sus licencias.

## Añadir un asset local

Selecciona un archivo local, clasifícalo si hace falta y completa nombre y
metadatos. El catálogo registra el asset para que puedas encontrarlo y
referenciarlo en la receta. Los archivos grandes se mantienen en el
almacenamiento de la instalación.

## Descargar desde una URL

1. Abre el flujo de descarga por URL.
2. Introduce una URL directa o un enlace compartido que el Hub admita.
3. Revisa el proveedor y el nombre/tipo propuesto.
4. Inicia el trabajo y observa su estado en la cola.
5. Cuando termine, verifica el asset en el catálogo.

La cola puede mostrar progreso, permitir pausa o cancelación y reanudar ciertos
trabajos. Si el proveedor requiere acceso, usa únicamente tus credenciales y
permisos autorizados.

## Buscar proveedores

El Hub integra búsquedas y descargas con algunos proveedores y APIs oficiales.
Las opciones dependen del proveedor, de sus permisos, tokens, límites y
disponibilidad. Una búsqueda no implica que el archivo se pueda descargar.

El Hub no elude captchas, paywalls, controles privados ni cuotas. Las carpetas
de Drive y otros enlaces no compatibles pueden requerir descargar el archivo
de forma autorizada y añadirlo como archivo local.

## Tokens

Los tokens se gestionan desde Ajustes. Se guardan separados de proyectos y
exportaciones; el Studio no debe mostrar el valor completo una vez guardado.
Usa solo tokens propios, revócalos en el proveedor si se exponen y no los
incluyas en capturas o prompts.

## Repositorios de modelos

El Hub puede importar archivos de repositorios compatibles cuando el usuario
proporciona una URL autorizada. Solo se buscan assets reconocibles; no se
ejecuta código descargado del repositorio.

## Checkpoints y receta

Algunos checkpoints registrados incluyen sugerencias de perfil o receta. El
editor puede mostrarlas y permitir aplicar el perfil. Son sugerencias: revisa
sampler, scheduler, pasos, CFG, tamaño y predicción antes de generar en el
backend.

## Términos y licencias

Comprueba la licencia, modelo card, restricciones de uso y requisitos de
atribución de cada asset. El catálogo del Studio no concede derechos sobre
archivos que obtienes de terceros.

Ver también [[Proyectos-y-editor|Proyectos y editor]], [[Importar-convertir-y-exportar|Importar, convertir y exportar]] y
[[Ajustes-privacidad-y-seguridad|Ajustes, privacidad y seguridad]].
