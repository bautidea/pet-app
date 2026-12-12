# Mantenimiento del harness

Aplicá las [instrucciones de la raíz](../AGENTS.md). Mantené una sola fuente para cada regla.

- Si cambia el orden de ejecución, el criterio de cierre o la continuidad entre sesiones, actualizá el [flujo](workflow.md).
- Si cambia **cuándo** se aplica una skill, editá la fila correspondiente en [skills por tarea](skills-por-tarea.md). Si cambia **cómo** se combinan o cargan las skills, ajustá el [selector](.skills/using-superpowers/SKILL.md). Consultá la [auditoría](auditoria-skills.md) al evaluar un paquete nuevo.
- Para una convención específica de frontend, backend o documentación, actualizá la guía del directorio correspondiente. En las instrucciones internas, indicá cuándo actuar, qué hacer y qué resultado comprobar.

Al cambiar la selección, comprobá que cada paquete local figure una sola vez en la tabla y que su nombre coincida con el directorio y el campo `name`. Verificá los enlaces desde la raíz. Ensayá un caso que active la regla, otro que la deje fuera y un cambio de operación dentro de la misma tarea. Distinguí las comprobaciones documentales de las pruebas de la aplicación.
