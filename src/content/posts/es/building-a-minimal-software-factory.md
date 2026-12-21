---
title: "Software factory: solo puedes automatizar lo que ya sabes hacer"
description: "Qué hay detrás del término de moda, por qué exige ser experto en el proceso que automatizas y una pequeña factoría con Claude Agent SDK que convierte tickets de Linear en pull requests."
pubDatetime: 2026-12-21T12:00:00+01:00
tags: [AI-Engineering, Agents, Python]
level: intro
readingTime: 5
---

Últimamente es difícil leer algo sobre desarrollo con IA sin toparse con el término _software factory_. Newsletters, equipos que cuentan cómo sus agentes entregan código a producción y fabricantes que ya venden la suya. Me picó la curiosidad: ¿es algo realmente nuevo o un nombre nuevo para algo que ya conocemos?

Hoy me gustaría contar qué he entendido, a qué conclusión he llegado y el pequeño experimento que he montado para comprobarlo.

## ¿Qué es una software factory?

El término no es nuevo. Bob Bemer lo propuso en 1968 y, en los años setenta, empresas como Hitachi o SDC montaron sus propias "fábricas de software". Curiosamente, aquellas fábricas se apoyaban más en prácticas estandarizadas y en la formación de los equipos que en la automatización.

En su versión actual, una software factory es una cadena de montaje para cambios de software: entra un ticket por un lado y sale un _pull request_ revisado por el otro. Por el camino, agentes de IA analizan la petición, escriben una especificación, implementan el cambio y lo comprueban. Las personas deciden en los puntos que importan: qué se construye y qué llega a producción.

Se suele distinguir entre dos variantes:

- **Factoría "light"**: las personas siguen en el bucle, aprobando el trabajo y revisando el código.
- **Factoría "dark"**: el código llega a producción sin que nadie lo lea, y la confianza se deposita en las pruebas y en la validación automática.

## Hay que ser experto en lo que quieres automatizar

Tras leer bastante sobre el tema, mi conclusión es sencilla: **una software factory solo automatiza un proceso que ya dominas**.

El agente no sabe qué es un buen ticket, qué debe incluir una especificación, qué convenciones sigue tu proyecto o cuándo un cambio está realmente terminado. Todo eso hay que escribirlo: en un `AGENTS.md`, en criterios de aceptación comprobables, en los tests y en un CI que valide cada cambio. La factoría no aporta ese conocimiento; lo ejecuta más rápido.

Si no sabes hacer bien el trabajo a mano, la factoría solo producirá código mediocre a más velocidad. En el fondo, es la misma lección que dejaron las fábricas de los setenta: funcionaban gracias a las prácticas de ingeniería, no a la cadena de montaje.

## Mi pequeña factoría

Para entenderlo de verdad, he creado [Custom Software Factory](https://github.com/juanmorschrott/custom-software-factory): una factoría mínima, pensada como prueba de concepto, pero funcional. Está hecha en Python con [Claude Agent SDK](https://code.claude.com/docs/en/agent-sdk/overview), se arranca con Docker Compose y trabaja con tickets de Linear (o Jira) sobre cualquier repositorio de GitHub.

<pre class="mermaid" aria-label="Un ticket con la etiqueta factory pasa por el agente de triage; una persona lo aprueba; el agente implementador cambia el código; la factoría abre un pull request que una persona revisa y mergea.">
flowchart TD
    Ticket["Ticket en Linear con la etiqueta factory"] --> Triage["Agente de triage: lee el repositorio y escribe la spec"]
    Triage --> Aprobar{"¿Lo aprueba una persona?"}
    Aprobar -- "No" --> Descartar["Se descarta o se pide más información"]
    Aprobar -- "Sí" --> Implementar["Agente implementador: cambia el código y pasa las comprobaciones"]
    Implementar --> PR["La factoría hace commit, push y abre el pull request"]
    PR --> Revisar{"¿Revisión humana?"}
    Revisar -- "Merge" --> Hecho["Ticket terminado"]
    Revisar -- "Cerrado sin merge" --> Aprobar
</pre>

Repasemos el recorrido de un ticket:

1. **Entrada:** un orquestador consulta Linear periódicamente y recoge los tickets con la etiqueta `factory`.
2. **Triage:** un agente con permisos de solo lectura estudia el repositorio (su `AGENTS.md`, el README y el código afectado) y deja en el ticket una especificación con criterios de aceptación, o las preguntas que necesita resolver.
3. **Aprobación:** una persona decide si se implementa cambiando una etiqueta. Sin esa decisión, la factoría no hace nada.
4. **Implementación:** otro agente trabaja en una copia limpia del repositorio, sigue sus convenciones y ejecuta sus comprobaciones.
5. **Entrega:** el código de la factoría, no el agente, hace el commit, el push y abre el _pull request_. Cuando una persona lo mergea, el ticket se cierra.

Algunas decisiones que me parecen clave:

- **El orquestador es determinista:** los agentes proponen y devuelven resultados estructurados (JSON validado), pero solo el código mueve tickets y publica cambios.
- **Mínimos privilegios:** cada agente tiene únicamente las herramientas que necesita y no puede salir de su copia del repositorio.
- **Independiente del stack:** la factoría no sabe nada de Java ni de Python. Aprende cada proyecto leyendo su propio repositorio.

Para probarla elegí [api-rest](https://github.com/juanmorschrott/api-rest), un proyecto de microservicios con Spring Boot y React. Sus dos primeros tickets fueron, precisamente, los que preparan el terreno: añadir un CI y añadir un `AGENTS.md`. El agente de triage detectó por sí solo detalles como que uno de los servicios no tenía Maven Wrapper, y cada análisis costó apenas unos céntimos.

## Seguridad: tratar al agente como potencialmente hostil

El implementador lee tickets, código y logs en los que no se puede confiar, y cualquiera de ellos puede esconder instrucciones maliciosas. Por eso la seguridad no depende del prompt, sino del código y del sistema operativo, por capas:

- **Burbuja por comando:** cada comando del agente se ejecuta en un sandbox de [bubblewrap](https://github.com/containers/bubblewrap), integrado en Claude Agent SDK, sin secretos, con red solo hacia los registros de paquetes (nunca GitHub) y escritura solo en su copia del repositorio. Si la burbuja no arranca, el agente no se ejecuta.
- **Herramientas confinadas:** un _hook_ impide leer o escribir fuera de la copia del repositorio.
- **`.git` intocable:** es de solo lectura para el agente, y la factoría ejecuta git con los _hooks_ desactivados, así que nada de lo que deje el agente se ejecuta después con los permisos de la factoría.
- **Secretos fuera de alcance:** el entorno del agente no tiene credenciales, y el token de GitHub se pasa en cada comando de git sin escribirse nunca en disco.
- **Mínimos privilegios:** el triage solo lee, y solo el orquestador escribe en Linear y en GitHub.
- **Contenedor acotado:** el perfil seccomp de Docker más lo justo para crear las burbujas, en lugar de correr sin restricciones.

La lección: **ni el prompt ni una expresión regular son una barrera de seguridad**. El detalle está en el [README del proyecto](https://github.com/juanmorschrott/custom-software-factory#security-model).

## Qué me llevo

Montar la factoría ha sido la parte sencilla. Lo difícil, y lo valioso, es todo lo que la rodea: describir bien el proyecto, definir cuándo un cambio está terminado y tener comprobaciones fiables. Esa es, precisamente, la experiencia que no se puede automatizar.

El código y las instrucciones para probarla están en [GitHub](https://github.com/juanmorschrott/custom-software-factory).

## Referencias

- [What's a "software factory" anyway?](https://newsletter.pragmaticengineer.com/p/what-is-a-software-factory), de Gergely Orosz: la historia del término, de 1968 a los agentes actuales.
- [Software Factories, Light and Dark](https://addyosmani.com/blog/software-factories/), de Addy Osmani: factorías con y sin personas en el bucle, y el riesgo de dejar de entender el código.
- [How StrongDM's AI team build serious software without even looking at the code](https://simonw.substack.com/p/how-strongdms-ai-team-build-serious), de Simon Willison: un ejemplo real de factoría "dark".
- [Factory concepts and practices in software development: an historical overview](https://dspace.mit.edu/handle/1721.1/47992), de Michael A. Cusumano (MIT): las fábricas de software originales.
- [Claude Agent SDK](https://code.claude.com/docs/en/agent-sdk/overview): la base de los agentes de la factoría.
