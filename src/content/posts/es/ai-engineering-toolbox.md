---
title: "Harness engineering: mis notas rápidas"
description: "Una chuleta ligera de las piezas que rodean a un agente de IA: specs, AGENTS.md, skills y el harness."
pubDatetime: 2026-11-14T23:00:00+01:00
tags: [AI-Engineering]
level: intro
readingTime: 2
# linkedin: https://www.linkedin.com/posts/...
---

## Descripción

Tras experimentar con varios proyectos hechos con IA, he recopilado los elementos clave de lo que se
conoce como _harness engineering_: diseñar el entorno que ayuda a los agentes de IA a trabajar de forma más fiable, con instrucciones, herramientas, límites y formas de comprobar el resultado. Esto no garantiza que siempre actúen igual ni sustituye la revisión humana.

Desde instrucciones que no quieres repetir en cada prompt, como "Actúa como un
desarrollador sénior Java", hasta especificaciones por implementar (_specs_), aquí desgrano los elementos básicos.

Mi objetivo es doble: practicar y asimilar los conceptos, y dejar una
instantánea fechada para ver cómo evoluciona una tecnología que cambia constantemente.

## Dónde vive cada cosa

Este es un ejemplo orientativo: las rutas y los archivos dependen del agente y del proyecto.

```text
<project-root-folder>/        # el proyecto
├── AGENTS.md                 # instrucciones para agentes compatibles
└── docs/specs/blog.md        # la spec: qué se quiere construir y por qué

~/.agents/skills/             # skills reutilizables, compartidas entre proyectos
├── find-skills/
└── show-me/

~/.<agent-folder>/            # ejemplo de datos locales de una herramienta
├── checkpoints/              # resúmenes de lo hecho y decidido
├── files/                    # posibles artefactos de la sesión
└── research/                 # notas de investigación
```

## Qué es cada pieza

- **Spec**: documento que describe qué se quiere construir y sus requisitos. Puede orientar el trabajo del agente; aquí la escribí después.
- **`AGENTS.md`**: un README para agentes compatibles. Les explica cómo trabajar en el repositorio: comandos, convenciones y documentación.
- **Skills**: instrucciones reutilizables para tareas concretas, que también pueden incluir scripts y referencias. El agente puede cargarlas cuando resultan relevantes.
- **Commands**: atajos de algunas herramientas, como `/nombre`, que lanzan instrucciones o acciones predefinidas. Su funcionamiento depende de la herramienta.
- **Harness**: el entorno que rodea al modelo: herramientas, permisos, gestión del contexto y mecanismos de comprobación, entre otros.
- **Checkpoints**: resúmenes que algunas herramientas guardan para recuperar contexto durante una sesión larga. No hay un formato o ubicación universal.
- **MCP**: protocolo abierto para conectar aplicaciones de IA con herramientas, datos y flujos de trabajo externos.

## Referencias

- [Harness engineering: leveraging Codex in an agent-first world](https://openai.com/index/harness-engineering/)
- [AGENTS.md](https://agents.md)
- [Agent Skills](https://agentskills.io)
- [Model Context Protocol](https://modelcontextprotocol.io)
