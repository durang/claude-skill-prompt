# /prompt — el afilador de prompts

Convierte una petición en bruto (español informal, typos, ideas sueltas) en **un prompt
profesional y blindado**, listo para ejecutar. No ejecuta la tarea: solo devuelve el prompt.

Cada prompt cierra con un **bloque de fusión**: tu mensaje original *verbatim*, la
interpretación del agente, y una tabla punto por punto de qué quedó cubierto — para que
puedas auditar la traducción sin releer el chat.

## Instalar en un proyecto

```bash
git clone https://github.com/durang/claude-skill-prompt.git /tmp/skill-prompt
mkdir -p .claude/skills
cp -r /tmp/skill-prompt/prompt .claude/skills/
```

## Instalar global (todos los proyectos)

```bash
git clone https://github.com/durang/claude-skill-prompt.git /tmp/skill-prompt
cp -r /tmp/skill-prompt/prompt ~/.claude/skills/
```

Reinicia Claude Code y escribe `/prompt <tu idea>`.

## Actualizar

```bash
cd /tmp/skill-prompt && git pull && cp -r prompt ~/.claude/skills/
```
