# Prompts y compilación

La compilación reúne las selecciones del proyecto y las convierte en texto
positivo y negativo para el perfil elegido.

## Prompt positivo y negativo

- **Positivo:** lo que quieres que aparezca: sujetos, escena, composición,
  estilo y detalles.
- **Negativo:** lo que quieres evitar o reducir. Se mantiene separado del
  positivo durante la compilación y exportación.

El prompt puede mezclar controles estructurados con texto libre. Puedes copiar
los campos compilados o copiar positivo y negativo juntos desde el editor.

## Compilar

1. Escoge el perfil del modelo.
2. Revisa escena, personajes y atributos.
3. Pulsa **Compilar** o usa `Ctrl+Enter`.
4. Lee el texto final, los diagnósticos y el conteo estimado de tokens.
5. Corrige lo necesario y vuelve a compilar.

La compilación no genera una imagen. Tampoco trunca silenciosamente el prompt
si supera el presupuesto estimado: muestra un aviso y deja que decidas cómo
reducirlo o dividirlo.

## Perfiles de tags y lenguaje natural

Algunas familias esperan tags concisos; otras se expresan mejor con frases en
lenguaje natural. El perfil determina el formato. No supongas que la misma
cadena tendrá el mismo efecto en dos modelos distintos.

## Pesos

Los pesos ajustan la fuerza de ciertos elementos en destinos que admiten esa
sintaxis. El compilador limita los valores según el perfil efectivo y puede
mostrar advertencias cuando el destino no soporta el rango solicitado.

## Segmentos `BREAK`

Los segmentos dividen el prompt en bloques cuando el perfil y la interfaz
elegidos lo permiten. Si no son compatibles, el Studio puede unir los bloques y
mostrar un aviso. Revisa el archivo final y no asumas que todos los generadores
interpretan `BREAK` igual.

## Receta y assets

La receta mantiene aparte checkpoint, VAE, parámetros y referencias de LoRA o
embeddings. Algunos destinos transforman estos elementos en nodos; otros
requieren que los configures manualmente.

## Diagnósticos frecuentes

| Aviso | Qué revisar |
| --- | --- |
| Perfil desconocido | Escoge un perfil disponible. |
| Elemento no soportado | Comprueba si el destino puede representarlo; puede requerir configuración manual. |
| Presupuesto estimado excedido | Reduce repeticiones o divide el prompt. No se elimina texto en silencio. |
| Elemento adulto o restricción de seguridad | Revisa la ficha, el modo de contenido y las confirmaciones requeridas. |
| Tag desconocido | Comprueba la escritura y si el modelo de destino reconoce ese tag. |

## Convertir entre destinos

La herramienta **Convertir** analiza el prompt de origen y lo adapta al perfil
y destino seleccionados. Lee el diff: etiquetas que se agregaron, quitaron,
normalizaron o no pudieron conservarse. La conversión facilita el traslado,
pero no garantiza equivalencia visual.

Ver también [[Importar, convertir y exportar|Importar-convertir-y-exportar]] y [[Preguntas frecuentes|Preguntas-frecuentes]].
