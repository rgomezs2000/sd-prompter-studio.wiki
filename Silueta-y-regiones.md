# Silueta y regiones

La silueta y las regiones sirven para planificar la composición del prompt.
No son una vista previa de la imagen final.

## Silueta y capas

En la herramienta de silueta puedes organizar zonas y capas, asociarlas a un
personaje y ajustar su posición visual. Los controles disponibles incluyen
seleccionar, mover, redimensionar, rotar, duplicar, deshacer y rehacer.

El mapa corporal incluye ajustes de complexión como **Fit**, **Curvy**, **Thin**
y **Soft**, con valores graduales. Son ayudas para traducir una intención a
controles/tags; no modifican un modelo ni garantizan una forma concreta.

## Crear una región

1. Abre la pestaña **Regiones**.
2. Dibuja una caja sobre la vista o usa **Dibujar región**.
3. Añade el prompt y, si el adaptador lo admite, el negativo de esa región.
4. Ajusta peso y personajes asociados.
5. Mueve o redimensiona la caja y revisa el orden de las regiones.
6. Elige el adaptador de destino en la receta cuando corresponda.

Las regiones también pueden aparecer como overlays sobre la silueta.

## Adaptadores regionales

La exportación puede preparar formatos para distintas extensiones de A1111/Forge,
Forge Couple, SwarmUI y Latent Couple, además de plantillas regionales nativas
de ComfyUI. No todos los adaptadores soportan negativos por región, pesos o
los mismos parámetros; el exportador lo comunica cuando detecta una limitación.

Las extensiones deben estar instaladas y configuradas en la aplicación de
destino. Los adaptadores regionales no generan imágenes por sí solos y algunos
son experimentales.

## Exportar la planificación

El ZIP puede incluir un plan neutral de regiones, una máscara y archivos
específicos del adaptador seleccionado. Revisa el manifest y abre el archivo
apropiado en el backend de destino. No cargues un archivo de una extensión en
otra esperando que lo interprete.

## Consejos

- Mantén las cajas alineadas con la composición que quieres describir.
- Evita solapamientos accidentales y comprueba el prompt global junto con los
  prompts regionales.
- Conserva el plan neutral para futuras conversiones.
- Si el backend no admite una opción, ajústala en la herramienta de destino.

Ver también [[Prompts y compilación|Prompts-y-compilacion]] y [[Importar, convertir y exportar|Importar-convertir-y-exportar]].
