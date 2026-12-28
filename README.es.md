<h1 align="center">lgpact</h1>

<p align="center"><b>lgpact bloquea la pull request que perdería una aprobación que tu agente LangGraph está esperando.</b></p>

<p align="center">
  <a href="https://github.com/andrami-pro/lgpact/actions/workflows/ci.yml"><img src="https://github.com/andrami-pro/lgpact/actions/workflows/ci.yml/badge.svg" alt="CI"></a>
  <img src="https://img.shields.io/badge/python-3.11%20%7C%203.12%20%7C%203.13%20%7C%203.14-3776ab" alt="Python 3.11 to 3.14">
  <img src="https://img.shields.io/badge/LangGraph-StateGraph%20%2B%20prebuilt%20agents-1c3c3c" alt="LangGraph StateGraph and prebuilt agents">
  <img src="https://img.shields.io/badge/runs-offline%20%C2%B7%20no%20LLM%20in%20the%20gate-2e7d32" alt="Runs offline, no LLM in the gate">
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-blue" alt="MIT license"></a>
</p>

<p align="center"><a href="README.md">English</a> · <a href="README.fr.md">Français</a> · <a href="#inicio-rápido">Inicio rápido</a> · <a href="#construir-un-agente">Construir un agente</a> · <a href="docs/rules.md">Reglas</a> · <a href="#qué-no-hace">Qué no hace</a></p>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/img/cover-dark.es.webp">
  <img src="docs/img/cover-light.es.webp" width="100%" alt="Una cadena de seis pasos. Dos están hechos, el tercero es una aprobación que sigue en espera y el siguiente es un marco vacío, con el letrero: el cambio que la perdió.">
</picture>

## El problema

Tu agente le pide a alguien que apruebe un pago y se queda esperando. La respuesta llega a la mañana siguiente. Entre medias, publicaste una versión en la que ese paso se llama de otra forma. LangGraph retoma el hilo, lo termina sin ejecutar el paso y no da ningún error. La aprobación se perdió.

Las pruebas casi nunca lo ven: arrancan hilos nuevos, no hilos que dejó en pausa la versión anterior. Es el primero de tres fallos que puedes reproducir desde [`demo/`](demo/).

**1. Se renombra un paso mientras hay un hilo en pausa en él.** Con LangGraph 1.3.3, la respuesta de la persona se pierde:

```text
$ uv run --with "langgraph==1.3.3" python demo/paused_threads.py
same graph                               answer=approved  emails_sent=2
node renamed review -> approve           answer=LOST      emails_sent=1
renamed + old name kept (lgpact migrate) answer=approved  emails_sent=2
state key 'note' removed                 answer=approved  emails_sent=2
```

**2. Hay una acción antes de la pausa.** Al retomar, LangGraph repite el nodo desde el principio y el correo sale dos veces (`emails_sent=2`, arriba). Podría ser un pago. LangGraph [lo documenta](https://docs.langchain.com/oss/python/langgraph/interrupts#side-effects-called-before-interrupt-must-be-idempotent), pero nada lo frena en la revisión.

**3. El nombre de una herramienta está mal escrito en la lista de aprobaciones.** Para esto no hace falta publicar nada. En un agente `create_agent`, la herramienta es `send_email`, la lista dice `sendEmail` y LangChain 1.7.0 no da ningún error. El agente nunca se detiene y el correo sale sin aprobación:

```text
$ uv run --with "langchain==1.7.0" --with "langgraph==1.3.3" python demo/misspelled_approval.py
approval on send_email   paused=yes  emails_sent=0
approval on sendEmail    paused=NO   emails_sent=1
```

lgpact también cierra la puerta en ese caso (regla LGA205).

## Inicio rápido

```bash
uvx --from "git+https://github.com/andrami-pro/lgpact" lgpact check ruta/del/proyecto
uvx --from "git+https://github.com/andrami-pro/lgpact" lgpact diff --base origin/main
```

Python 3.11 o posterior. Ejecuta lgpact con un Python al menos tan reciente como el de tu proyecto: un archivo con sintaxis demasiado nueva no se puede leer, y LGA003 lo dice. lgpact nunca importa tu proyecto, así que no necesita dependencias, claves ni red (salvo `pip-audit` para LGA501, que sin conexión sale como *no verificado*, nunca como un falso verde). Los mensajes salen en inglés; `--lang fr` los pasa a francés.

**En CI**, en cada pull request:

```yaml
permissions:
  contents: read
  security-events: write   # envío de SARIF a code scanning
jobs:
  lgpact:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v5
      - uses: andrami-pro/lgpact@v0
```

La Action compara la PR con su rama base, escribe el informe en Markdown en el resumen del job y envía el SARIF. Entradas: `path`, `base`, `config`, `args`, `upload-sarif`, `fail-on-gate`. Salida: `porte` (`ouverte` / `fermee`).

Aquí la puerta se cierra por un paso renombrado y se abre cuando el arreglo está puesto:

<p align="center"><img src="docs/img/gate.svg" alt="Terminal animada: lgpact diff cierra la puerta de CI por un nodo renombrado, lgpact migrate escribe el arreglo y la rama corregida vuelve a abrirla" width="900"></p>

## Qué hace lgpact

- **`lgpact diff`** compara la pull request con su base. Reconstruye los dos grafos a partir del código, sin ejecutarlo, y cierra la puerta (salida 1) ante lo que rompe los hilos en pausa: un nodo eliminado o renombrado, una clave de estado renombrada o más estrecha, un reducer cambiado, un efecto movido antes de `interrupt()`. Solo cierran la puerta los avisos **nuevos**: la deuda que ya existía se muestra, no bloquea.
- **`lgpact migrate`** escribe el arreglo sin quitar nada: conserva el nombre antiguo del nodo como alias para los hilos en pausa, con una excepción fechada para retirarlo cuando terminen. En la primera salida de [El problema](#el-problema), la tercera línea es ese arreglo.
- **`lgpact check`** audita un proyecto entero, tanto grafos `StateGraph` como agentes prefabricados (`create_agent`, `create_react_agent`, `create_deep_agent`): repeticiones, aprobaciones que nunca saltan, datos personales en los puntos de guardado y en las trazas, higiene del grafo y versiones vulnerables de `langchain*`/`langgraph*`. Son 31 reglas deterministas con código estable (`LGA201`).
- **El contrato del agente** (`[contrat]` en `lgpact.toml`) declara qué efectos puede producir el agente, cuáles exigen una aprobación humana o una clave de idempotencia, qué claves de estado guardan datos personales y durante cuánto tiempo. lgpact compara el código con el contrato, y seis skills para agentes de código lo escriben y lo mantienen al día, empezando por [construir un agente nuevo](#construir-un-agente).

## Cómo funciona

No se ejecuta nada de tu proyecto. lgpact analiza los archivos Python, reconstruye cada `StateGraph` (nodos, aristas, claves de estado, reducers, interrupciones, checkpointer), lee las herramientas, la aprobación humana y el checkpointer de los agentes prefabricados, lee la versión base con `git archive` para `diff`, aplica las reglas y devuelve un código de salida que la CI puede usar (0 puerta abierta, 1 puerta cerrada, 2 error de uso, 3 parada sin veredicto). Ningún modelo interviene en la puerta: el mismo código da el mismo resultado ([ADR 0001](docs/adr/0001-regles-deterministes-sans-modele.md)).

Informes: `terminal`, `markdown` (una parte técnica, otra para el responsable de producto y el de protección de datos, y un diagrama Mermaid de cada grafo con los nodos afectados resaltados), `json` (esquema estable) y `sarif`.

<details>
<summary><b>Diagrama: del repositorio a la puerta</b></summary>

<p align="center"><img src="docs/img/fonctionnement.en.svg" alt="Repositorio y versión base, lectura estática, modelo del grafo y contrato, 31 reglas en 8 familias, puerta con salida 0 o 1, informes" width="860"></p>

</details>

## Qué no hace

lgpact lee código. No ejecuta tu agente ni juzga si sus respuestas son buenas, y lo que no pudo verificar lo presenta como no verificado.

Es más útil para equipos que tienen en marcha agentes `StateGraph` con `interrupt()` y un checkpointer persistente, donde los hilos en espera duran más que una versión. También revisa la aprobación humana de los agentes prefabricados. Estos son sus límites hoy:

- **Los agentes prefabricados se leen en parte.** En `create_agent`, `create_react_agent` y `create_deep_agent`, lgpact revisa las herramientas, la aprobación humana (`interrupt_on`) y el checkpointer. No lee tu propio middleware, las herramientas de un servidor MCP o de otro paquete, ni los datos que guarda el agente, y `lgpact diff` no compara estos agentes.
- **No lee la API funcional** (`@entrypoint`, `@task`). En los dos casos, LGA003 dice qué no se revisó en lugar de dar un falso verde.
- **Se le escapa una doble ejecución.** Cuando una herramienta actúa y luego llama a un subagente que se detiene para pedir aprobación, al retomar se repite la herramienta desde el principio y su acción ocurre dos veces. Pon la acción después de llamar al subagente, o en otra herramienta.
- **Los efectos se reconocen por su nombre** (HTTP, correo, consultas, pagos, escrituras, en inglés, francés y español) o por la biblioteca de la que vienen (clientes HTTP, bases SQL, Stripe, Twilio, Slack, AWS, GitHub, Jira, Notion). Una llamada que no conoce se le escapa; el contrato permite declararla.
- **El primer `check` de un proyecto hace mucho ruido**: en 12 proyectos LangGraph públicos, la versión 0.2.4 dio entre 0 y 113 avisos, con una mediana de 16, casi todos advertencias (sin contar los avisos de seguridad de las dependencias). En CI usa `diff`: solo los avisos nuevos cierran la puerta.
- Análisis estático: un grafo que se arma con datos de ejecución puede quedar incompleto. Nunca se adivina un defecto a partir de lo que no se pudo resolver: LGA003 lo señala, y cierra la puerta cuando no se pudo leer un archivo del agente o cuando `diff` ya no encuentra los nodos de la base. `--import` (opcional, ejecuta tu código) puede completar los huecos.

## Construir un agente

lgpact también te ayuda a **empezar** un agente LangGraph, para que nazca con las garantías que revisa la puerta en vez de corregirlo después. De eso se encarga **`lgpact-create`**, una skill para agentes de código (Claude Code, Pi o cualquiera que lea el formato `SKILL.md`). No hay un comando `lgpact create`: el agente de código hace el trabajo y lgpact revisa el resultado.

**Instala las skills** (se copian en `~/.claude/skills/` y `~/.pi/agent/skills/`):

```bash
git clone https://github.com/andrami-pro/lgpact && cd lgpact && make install-skills
```

**Luego pídeselo a tu agente de código**, con tus palabras o con `/lgpact-create` en Claude Code:

```text
Constrúyeme un agente LangGraph que apruebe notas de gastos, con un responsable que dé el visto bueno.
```

**Lo que pasa, en orden.** No se escribe código antes de que aceptes el contrato.

| Paso | Qué hace la skill |
|---|---|
| 1. Entrevista, en cuatro rondas | **Negocio**: quién usa el agente, qué acciones tocan el mundo exterior y qué pasa si una se repite, qué datos personales pasan por él. **Control**: quién aprueba cada acción, qué ocurre si dice que no, cuánto puede estar un hilo en pausa. **Forma**: flujo fijo o bucle de herramientas, checkpointer y retención, modelo. **Prueba**: qué evaluaciones exige el contrato. Cada pregunta trae una respuesta recomendada que puedes aceptar con un «sí». |
| 2. Revisar la API | Lee la documentación actual de LangChain y los paquetes instalados antes de escribir, en los puntos donde la memoria de un modelo suele estar atrasada (reanudación, retención de los puntos de guardado, ocultar datos en las trazas). |
| 3. Escribir el contrato | `[contrat]` en `lgpact.toml`: efectos, aprobaciones, idempotencia, datos personales, retención. Las decisiones que no tienen campo en el contrato van a una sección «Decisiones» del README del proyecto. |
| 4. Escribir el esqueleto | Un nodo por responsabilidad; cada acción aprobada se ejecuta en su propio nodo, **después** del `interrupt()`; claves de idempotencia; una limpieza probada si el checkpointer no tiene TTL; `lgpact diff` en CI. |
| 5. Demostrarlo | Pruebas del camino real del grafo con un modelo falso (nada se ejecuta antes de la aprobación, una acción aprobada se ejecuta una vez al retomar), una comprobación de que los datos personales no llegan a las trazas de LangSmith, `lgpact check` abierto sin excepciones y una rotura a propósito (el efecto movido antes de `interrupt()`) que tiene que cerrar la puerta. |

La skill responde en tu idioma; sus archivos están escritos en francés. Las evaluaciones con un modelo real son un paso aparte (`lgpact-eval`, tareas de [Harbor](https://github.com/harbor-framework/harbor)) que necesita una clave de modelo y Docker; la skill avisa cuando no se han ejecutado.

**A partir de ahí, el mismo contrato vigila cada cambio.** Crear y vigilar son la misma herramienta:

```text
lgpact-create   entrevista → contrato → esqueleto → pruebas, puerta abierta
lgpact-change   primero el contrato → código → lgpact diff → lgpact migrate mientras haya hilos en pausa
CI              lgpact diff en cada pull request: un aviso bloqueante nuevo cierra la puerta
```

¿Ya tienes un agente? `lgpact-adopt` lee tu código, propone el contrato y tu equipo lo confirma línea por línea.

## Encontrado en el curso oficial de LangChain

Ejecuté lgpact sobre [`langchain-ai/agents-from-scratch`](https://github.com/langchain-ai/agents-from-scratch) (commit `603fc7a`), el curso oficial cuyo asistente de correo usa `interrupt()` para la revisión humana. En `interrupt_handler`, `tool.invoke` se ejecuta en el mismo bucle `for tool_call in ...` que `interrupt()`. Cuando el modelo propone en un mismo mensaje dos llamadas que hay que revisar, la primera herramienta (por ejemplo `write_email`) se ejecuta otra vez al retomar el nodo para la segunda revisión: **LGA201**, bloqueante. Informe completo: [demo/public/rapport-agents-from-scratch.md](demo/public/rapport-agents-from-scratch.md).

Es un hallazgo en un repositorio de enseñanza, no una crítica. Muestra el tipo de error para el que existe lgpact, en código escrito por el equipo de LangGraph.

## Referencia

<details>
<summary><b>Las 31 reglas</b></summary>

| Familia | Reglas | Bloquean por defecto |
|---|---|---|
| Compatibilidad (`diff`) | LGA101 nodo eliminado o renombrado · LGA102 clave de estado eliminada o renombrada · LGA103 tipo más estrecho o clave que pasa a ser obligatoria · LGA104 reducer cambiado · LGA105 arista retirada hacia un nodo que interrumpe | 101, 103, 104 · 102 si es un cambio de nombre |
| Repetición | LGA201 efecto antes de `interrupt()` (o en el mismo bucle) · LGA202 interrupción sin checkpointer · LGA203 efecto sin clave de idempotencia · LGA204 efecto sensible sin aprobación humana antes · LGA205 aprobación humana puesta en una herramienta que el agente no tiene | 201, 202 · 205 si el nombre es el de una herramienta mal escrita |
| Datos personales | LGA301 datos personales guardados sin limpieza · LGA302 checkpointer persistente sin retención · LGA303 trazas sin ocultar datos · LGA304 resultados en bruto en los registros · LGA305 datos personales enviados a `interrupt()` con las trazas activas | 301, 302 |
| Higiene del grafo | LGA401 ciclo sin freno · LGA402 nodo inalcanzable · LGA403 sin camino a END · LGA404 arista condicional sin `path_map` · LGA405 ciclo sin `recursion_limit` | ninguna |
| Dependencias | LGA501 versión de `langchain*`/`langgraph*` con un aviso de seguridad conocido | solo las críticas |
| Presencia | LGA601 sin conjunto de evaluación · LGA602 evaluaciones fuera de la CI · LGA603 sin telemetría · LGA604 clase de modelo escrita a mano · LGA605 efecto del contrato sin evaluación | ninguna |
| Contrato | LGA701 efecto no declarado en el contrato · LGA702 efecto declarado que no está en el código | ninguna |
| Configuración | LGA001 excepción sin justificar · LGA002 excepción que no coincide con nada · LGA003 parte del proyecto sin auditar | 001 · 003 cuando no se pudo leer un archivo del agente o un grafo comparado |

Cada regla, con su explicación y su arreglo, en inglés: [docs/rules.md](docs/rules.md), o `lgpact explain LGA201`.

</details>

<details>
<summary><b>El contrato del agente y las seis skills</b></summary>

<p align="center"><img src="docs/img/contrat.en.svg" alt="El contrato del agente en el centro: crear, adoptar y cambiar lo escriben; evaluar, la puerta de CI y explicar lo leen o lo hacen cumplir" width="860"></p>

```toml
[contrat]
agent = "gastos"
objectif = "Aprobar notas de gastos con una persona que decide."
duree_fil_jours = 30            # cuánto puede estar un hilo en pausa

[[contrat.effets]]
appel = "payments.refund"
approbation = true              # exige un interrupt() antes, en todos los caminos
idempotent = false              # exige una clave de idempotencia
sensible = true

[contrat.donnees]
cles_personnelles = ["empleado", "importe", "comentario"]
retention_jours = 30
traces_masquees = true
```

`lgpact contract` propone un contrato a partir del código que ya existe, o compara el contrato con el código. Las skills, en el formato `SKILL.md` que comparten Claude Code y Pi (`make install-skills`):

| Skill | Cuándo |
|---|---|
| `lgpact-create` | Construir un agente nuevo: te entrevista sobre efectos, aprobaciones, datos personales y duración de los hilos, y escribe el contrato y un esqueleto que pasa la puerta |
| `lgpact-adopt` | Poner bajo contrato un proyecto existente: lgpact propone y el equipo confirma línea por línea |
| `lgpact-change` | Añadir una herramienta, renombrar un nodo, cambiar el estado: primero el contrato, luego el código, luego la migración |
| `lgpact-eval` | Sacar del contrato las evaluaciones necesarias y ejecutarlas como tareas de [Harbor](https://github.com/harbor-framework/harbor), también con grafos que se detienen en `interrupt()` |
| `lgpact-audit` | Lanzar la auditoría y recorrer los avisos |
| `lgpact-explain` | Explicar un aviso a partir del código real y proponer un arreglo mínimo |

Las claves del contrato están en francés (`approbation`, `cles_personnelles`), como la configuración; ver [docs/contrat.md](docs/contrat.md).

</details>

<details>
<summary><b>Configuración, excepciones, GitLab CI y pre-commit</b></summary>

`[tool.lgpact]` en `pyproject.toml`, o `lgpact.toml`:

```toml
[tool.lgpact]
exclure = ["notebooks/**"]

[tool.lgpact.gravites]
LGA204 = "bloquant"        # bloquant | avertissement | desactivee

[[tool.lgpact.derogations]]
regle = "LGA402"
endroit = "review"          # archivo, archivo:línea, nodo, clave de estado o patrón
justification = "Nombre antiguo del nodo, guardado para los hilos en pausa; quitar después del 2027-01-31."
auteur = "equipo de agentes"
date = "2026-12-14"
```

Una excepción sin justificar es, en sí misma, un aviso bloqueante (LGA001). Las excepciones aplicadas aparecen en cada informe.

**GitLab CI**:

```yaml
lgpact:
  image: python:3.12
  script:
    - pip install "lgpact[deps] @ git+https://github.com/andrami-pro/lgpact"
    - git fetch origin "$CI_MERGE_REQUEST_TARGET_BRANCH_NAME"
    - lgpact diff --base "origin/$CI_MERGE_REQUEST_TARGET_BRANCH_NAME" --report sarif=gl-sast-lgpact.sarif --report markdown=lgpact.md
  artifacts:
    when: always
    paths: [lgpact.md, gl-sast-lgpact.sarif]
  rules:
    - if: $CI_PIPELINE_SOURCE == "merge_request_event"
```

**pre-commit**:

```yaml
- repo: https://github.com/andrami-pro/lgpact
  rev: v0.2.4
  hooks:
    - id: lgpact
```

</details>

## Desarrollo

```bash
uv sync --all-extras
make gate     # ruff, pytest y lgpact sobre su propio ejemplo
```

`demo/scenario_migration/generer.sh` reconstruye el repositorio de la animación: la rama `cassante` renombra un nodo y cierra la puerta; la rama `additive` hace el mismo cambio con la migración y la deja abierta. La animación y las capturas se generan a partir de la salida real con `docs/img/animer.py` y `docs/img/captures.py`.

Decisiones de diseño: [ADR 0001](docs/adr/0001-regles-deterministes-sans-modele.md) reglas deterministas, ningún modelo en la puerta · [ADR 0004](docs/adr/0004-creer-adopter-garder-sous-contrat.md) construir bajo contrato y vigilar, sin generador de código en la CLI · [ADR 0003](docs/adr/0003-lecture-statique-par-defaut.md) lectura estática por defecto.

## Decidir, construir, poner en marcha

lgpact es una de las tres herramientas de código abierto que uso en mi trabajo:

- **Decidir:** [product-harness](https://github.com/andrami-pro/product-harness), una decisión de producto escrita como una apuesta, con un control que falla cuando nadie mira el resultado.
- **Construir:** [harness-audit](https://github.com/andrami-pro/harness-audit), un revisor de otra familia de modelos que nunca escribió el código que lee.
- **Poner en marcha:** lgpact, este repositorio.

Soy Andrés Ramírez, AI product manager y product builder en Toulouse. Más en [andrami.pro](https://andrami.pro).

Licencia: MIT.
