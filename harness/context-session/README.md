# Memoria de conversación

Usa un archivo por conversación que requiera continuidad. El nombre tiene formato `AAAA-MM-DD-tema-id.md`. Usa un identificador estable de la conversación si está disponible y puede representarse con letras, números y guiones. Si necesitas generar uno, usa un UUID y conserva el nombre completo como referencia para retomar el trabajo. Cada archivo debe partir de la [plantilla](TEMPLATE.md).

1. **Abrir o retomar.** Reutiliza el archivo que ya esté asociado a esta conversación. Si el usuario pide retomar desde otra conversación, carga la sesión que identifique. Un tema parecido por sí solo no establece continuidad.
2. **Actualizar.** Después de un avance significativo, registra el objetivo vigente, decisiones y restricciones, archivos con rutas relativas, verificaciones, pendientes y el próximo paso. Mantén un resumen condensado de lo que cambió en la conversación. Si corrigieron algo, registra la decisión vigente. Guarda enlaces o rutas al material cuando haga falta volver a consultarlo.
3. **Cerrar.** Marca la sesión como completada cuando se cumpla el objetivo y registra lo que se entregó y verificó. Si el trabajo se interrumpe, deja el estado y el próximo paso. Un acuerdo que también aplique a otros trabajos puede incorporarse a [la memoria de largo plazo](../memory/proyecto.md) con su alcance y procedencia.

Git ignora los resúmenes de sesión por defecto. Los archivos se conservan en este checkout y una nueva conversación en el mismo espacio puede retomarlos por su nombre. Guarda solo la información del trabajo necesaria para continuarlo y omite credenciales, datos personales innecesarios y transcripciones completas. El resumen se actualiza mediante las acciones del agente durante la sesión.

El [estado general](actual.md) es compartido y se versiona. Reservá los detalles de conversación para los resúmenes privados.
