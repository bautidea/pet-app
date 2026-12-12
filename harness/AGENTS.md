# Mantenimiento del harness

Aplicá las [instrucciones de la raíz](../AGENTS.md). La [guía de desarrollo](README.md) define el ciclo de trabajo y cuándo actualizar la memoria del proyecto o el estado de la sesión.

Para coordinar una tarea, consultá la [distribución por agente](skills-por-agente.md). Identificá el perfil, la operación y el resultado esperado de cada etapa. Si cambia la asignación de una skill, actualizá el selector y su fila en la distribución. Comprobá que los agentes habilitados coincidan en ambos documentos.

- Si cambia **cuándo se usa una skill**, editá la condición en el [selector](.skills/using-superpowers/SKILL.md). Contrastala con el paquete local y consultá la [auditoría](auditoria-skills.md) cuando cambie su cobertura. Las guías de área pueden dar ejemplos de aplicación y remiten al selector para decidir la activación.
- Si cambia **cómo trabaja un agente**, ubicá la regla en la guía del área responsable. Para un archivo de consumo exclusivo de agentes, expresá cuándo se aplica la regla, qué acción corresponde y cómo reconocer el resultado.
- Al verificar un cambio de instrucciones, recorré los enlaces desde la raíz y ensayá un pedido representativo. Si modificaste la activación, contrastá un caso que deba seleccionar la skill con otro que deba dejarla fuera. Distinguí la revisión de las reglas de una ejecución real del harness.
