---
title: "Agentic engineering: mis notas rápidas"
description: "Una chuleta ligera de las piezas que rodean a un agente de IA: specs, AGENTS.md, skills y el harness."
pubDatetime: 2026-11-14T23:00:00+01:00
tags: [AI-Engineering]
level: intro
readingTime: 2
# linkedin: https://www.linkedin.com/posts/...
---

## Descripción

Tras experimentar con varios proyectos hechos con IA, he recopilado algunas piezas útiles para el _agentic engineering_: desarrollar software con ayuda de agentes. Una parte de ese trabajo es el _harness engineering_, que consiste en diseñar el entorno que ayuda a los agentes a trabajar de forma más fiable, con instrucciones, herramientas, límites y formas de comprobar el resultado. Esto no garantiza que siempre actúen igual ni sustituye la revisión humana.

Desde instrucciones que no quieres repetir en cada prompt, como "Actúa como un
desarrollador sénior Java", hasta especificaciones por implementar (_specs_), aquí desgrano los elementos básicos.

Mi objetivo es doble: practicar y asimilar los conceptos, y dejar una
instantánea fechada para ver cómo evoluciona una tecnología que cambia constantemente.

## Dónde vive cada cosa

Una posible organización de los archivos relacionados con el trabajo con agentes sería:

```text
<raíz-del-proyecto>/
├── AGENTS.md                 # instrucciones para agentes compatibles
├── docs/
│   └── specs/
│       └── funcionalidad.md  # qué se quiere construir y cómo comprobarlo
├── skills/
│   └── nombre-de-la-skill/
│       ├── SKILL.md          # instrucciones de la skill
│       └── scripts/          # scripts opcionales
└── commands/
    └── revisar.md            # ejemplo de instrucciones reutilizables
```

Es un esquema ilustrativo, no una estructura estándar ni la de este blog. `AGENTS.md` es una convención compatible con varios agentes y `SKILL.md` forma parte del formato abierto de Agent Skills. En cambio, las ubicaciones de las specs, skills y comandos dependen del proyecto y de la herramienta: las carpetas `skills/` y `commands/` del ejemplo no garantizan que un agente las descubra automáticamente.

Por ejemplo, Copilot en VS Code admite `.github/skills/` para skills del proyecto y `~/.copilot/skills/` para skills personales. Consulta la documentación de tu herramienta para saber dónde colocar las skills y cómo definir sus comandos.

Los datos de sesión, resúmenes y checkpoints también dependen de cada herramienta: no hay una estructura de carpetas universal.

## Qué es cada pieza

- **Spec**: documento que describe qué se quiere construir y sus requisitos. Puede orientar el trabajo del agente; aquí la escribí después.
- **`AGENTS.md`**: un README para agentes compatibles. Les explica cómo trabajar en el repositorio: comandos, convenciones y documentación.
- **Skills**: instrucciones reutilizables para tareas concretas, que también pueden incluir scripts y referencias. El agente puede cargarlas cuando resultan relevantes.
- **Commands**: atajos de algunas herramientas, como `/nombre`, que lanzan instrucciones o acciones predefinidas. Su funcionamiento depende de la herramienta.
- **Harness**: el entorno que rodea al modelo: herramientas, permisos, gestión del contexto y mecanismos de comprobación, entre otros.
- **Checkpoints**: puntos guardados por algunas herramientas para recuperar el estado de una sesión o restaurar cambios, según su implementación. No hay un formato o ubicación universal.
- **MCP**: protocolo abierto para conectar aplicaciones de IA con herramientas, datos y flujos de trabajo externos.

## Referencias

- [Agentic engineering patterns](https://simonwillison.net/guides/agentic-engineering-patterns/)
- [Harness engineering: leveraging Codex in an agent-first world](https://openai.com/index/harness-engineering/)
- [AGENTS.md](https://agents.md)
- [Agent Skills](https://agentskills.io)
- [Ubicaciones de skills en VS Code](https://code.visualstudio.com/docs/agents/reference/agent-skills-reference#_skill-locations)
- [Checkpoints en Claude Code](https://code.claude.com/docs/en/checkpointing)
- [Model Context Protocol](https://modelcontextprotocol.io)
