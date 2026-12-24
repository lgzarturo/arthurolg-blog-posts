---
title: 'Pequeños binarios en Rust y Go con MCP: productividad local y control total de tus datos'
image: 'https://raw.githubusercontent.com/lgzarturo/arthurolg-blog-posts/refs/heads/main/articles/images/pequenos-binarios-rust-go-mcp-productividad-local.webp'
description: 'Por qué crear pequeños binarios Rust y Go con MCP para productividad local te ayuda a automatizar tareas y mantener el control real de tus datos.'
author: 'Arturo López'
date: '2026-12-23'
label: 'Tecnología'
---

¿Vale la pena pagar otra suscripción mensual solo para registrar en qué aplicaciones trabajas cada día, o conviene compilar tu propia herramienta y guardar esos registros en tu disco? Cada vez que una aplicación promete automatizar mi rutina a cambio de subir mi historial a un servidor ajeno, quiero comodidad, pero sin perder la propiedad de lo que genero.

Crear pequeños binarios Rust y Go con MCP para productividad local resuelve esa tensión: automatiza tareas repetitivas con ejecutables ligeros, expone funciones puntuales a tus agentes de IA mediante un estándar abierto y mantiene tus archivos fuera de servicios externos.

## Por qué los binarios Rust y Go con MCP para productividad local cobran sentido hoy

Hace apenas unas semanas publiqué un análisis sobre por qué [no conviene reescribir cualquier backend empresarial en Rust o Go](https://www.arthurolg.com/article/technology_por-que-todo-rust-o-go-eficiencia-ingenieria-agentes-ia) solo por perseguir métricas de rendimiento. En una empresa pesan el equipo disponible, la curva de aprendizaje y el costo de mantenimiento. Cuando el objetivo cambia y el foco pasa a utilidades personales que corren en tu propia computadora, la ecuación se invierte por completo.

Como ya exploré al contrastar [proyectos personales frente a la operación empresarial en Rust y Go](https://www.arthurolg.com/article/technology_rust-go-desarrollo-agentico-side-projects-industria), un ejecutable compilado para una tarea puntual elimina una fricción diaria que rara vez se valora hasta que desaparece. No tienes que activar entornos virtuales de Python, pelear con versiones de Node.js ni esperar a que un *runtime* (el motor en memoria que interpreta o ejecuta un lenguaje) arranque cada vez que invocas un comando. Compilas una vez, colocas el binario en tu ruta del sistema y funciona al instante.

La asistencia de agentes de código también cambió el costo de oportunidad. Antes, escribir un pequeño programa compilado para resolver un fastidio de cinco minutos exigía demasiado tiempo frente a armar un guion rápido en Bash. Hoy puedo iterar con un agente, validar tipos estrictos y obtener en una tarde una herramienta hecha exactamente para mi flujo, con la claridad estructural de un lenguaje compilado.

> Una buena herramienta personal no impresiona a un comité de arquitectura: resuelve una fricción repetitiva hoy y sigue funcionando el año próximo.

Sirve compararlo con un taller doméstico. Rentar un almacén lejano para guardar tus herramientas resulta absurdo cuando las usas diez veces al día; además, el dueño puede subir la tarifa o registrar qué armas. Tener tus piezas a mano te devuelve agilidad y privacidad. El reto pendiente era conectarlas con un asistente inteligente sin escribir integraciones frágiles.

## MCP como puente limpio entre tus herramientas y los agentes de IA

Esa fricción de integración es exactamente el hueco que llena el **Model Context Protocol (MCP)**, un protocolo abierto diseñado para que aplicaciones de inteligencia artificial se conecten a datos y herramientas locales o remotas de forma uniforme. Según la [especificación oficial de MCP versión 2026-07-28](https://modelcontextprotocol.io/specification/2026-07-28), la comunicación se apoya en **JSON-RPC 2.0** (un formato estándar de llamadas a procedimientos escrito en JSON) codificado en UTF-8.

Para proyectos personales, la pieza decisiva es el transporte **`stdio`** (los flujos estándar de entrada y salida de un subproceso en el sistema operativo). En la [documentación del transporte `stdio` de MCP](https://modelcontextprotocol.io/specification/2026-07-28/basic/transports/stdio), el cliente de IA lanza tu binario como proceso hijo, envía mensajes delimitados por saltos de línea a `stdin` y lee respuestas en `stdout`. Hay una regla estricta de higiene: en `stdout` no puede colarse ni un solo mensaje de depuración, porque corrompería el flujo JSON-RPC. Los registros van a `stderr`, y para cerrar con limpieza basta con que el binario termine en cuanto detecta el cierre de `stdin`.

Un giro arquitectónico interesante llegó con el [registro de cambios de la revisión `2026-07-28`](https://modelcontextprotocol.io/specification/2026-07-28/changelog). Mediante la propuesta `SEP-2575`, MCP pasó a un modelo *stateless* (sin estado persistente entre saludo inicial y llamadas), eliminó la ceremonia de `initialize` y añadió el descubrimiento con `server/discover` enviando metadatos en `_meta`. Además, la [lista de funciones obsoletas de MCP](https://modelcontextprotocol.io/specification/2026-07-28/deprecated) (`SEP-2577`) dejó atrás su propio subsistema de `Logging` para recomendar algo tan clásico como escribir registros en `stderr`. Un binario minimalista de consola encaja como anillo al dedo en ese diseño.

Tanto Rust como Go cuentan con SDK oficiales maduros para exponer herramientas así sin reinventar el protocolo:

- **En Rust**, [`rmcp` 3.17.0](https://github.com/modelcontextprotocol/rust-sdk/releases/tag/rmcp-v3.17.0) trabaja sobre Tokio (concurrencia asíncrona) y ofrece macros como `#[tool]` y `#[tool_router]` en [`rust-sdk`](https://github.com/modelcontextprotocol/rust-sdk) para generar esquemas JSON Schema automáticamente. Ojo con un detalle práctico: `transport-io` no viene activa por defecto y conviene revisar `default-features` al compilar (el README advierte sobre desactivar `chrono` frente al aviso `RUSTSEC-2026-0543`). También conviene fijar un tiempo límite con `serve_with_ct()`, porque leer de `stdin` en Tokio puede bloquearse si el cliente no cierra el canal.
- **En Go**, [`go-sdk` v1.9.1](https://github.com/modelcontextprotocol/go-sdk/releases/tag/v1.9.1), mantenido en colaboración con Google, apuesta por la sencillez. La función genérica `mcp.AddTool` de la [guía de servidor de `go-sdk`](https://github.com/modelcontextprotocol/go-sdk/blob/main/docs/server.md) infiere y valida esquemas JSON desde tipos Go y etiquetas `jsonschema`, mientras [`StdioTransport`](https://github.com/modelcontextprotocol/go-sdk/blob/main/docs/protocol.md) enlaza `os.Stdin` y `os.Stdout` en pocas líneas.

En lugar de exponer decenas de operaciones que inflan el contexto del modelo, un binario enfocado ofrece tres o cuatro herramientas exactas con salidas acotadas. El agente recibe solo el dato que necesita y gasta menos tokens.

## Mi caja de herramientas local: productividad construida a la medida

Entender el protocolo está muy bien, pero el verdadero cambio aparece cuando lo bajas a tu escritorio real. Mi punto de partida fue dejar de acumular suscripciones para resolver necesidades pequeñas que ocurren todos los días frente a la pantalla.

El ejemplo más claro es el auditor de mis actividades en la computadora. En vez de instalar un servicio comercial que monitorea ventanas abiertas y envía resúmenes a la nube de un tercero, un binario local registra lo necesario en archivos que solo viven en mi disco. Si además le agrego una capa MCP, puedo preguntarle a mi agente de trabajo cuánto tiempo invertí hoy en un repositorio o qué sesiones se fragmentaron más, sin subir una sola línea de mi historial a una plataforma ajena.

A su alrededor fui armando un ecosistema sobrio y enfocado:

- **Un editor de notas local**, en texto plano y sin formatos propietarios.
- **Un reproductor de MP3 sencillo**, sin anuncios, recomendaciones ni consumo excesivo de memoria.
- **Scripts de automatización** para organizar carpetas y limpiar cachés que acumulan decenas de gigabytes en disco.
- **Mis *dotfiles*** (configuraciones de terminal, editor y shell versionadas) para reconstruir mi entorno en minutos.
- **Mis *skills*** (instrucciones reutilizables para agentes de IA) con mis criterios de revisión y redacción diaria.

Es la misma filosofía de [Presión Clara, una aplicación offline y sin telemetría](https://www.arthurolg.com/article/technology_presion-clara-pwa-offline-herramientas-personales): no toda necesidad personal amerita cuenta, nube ni rastreadores. Cuando tus utilidades responden rápido, hablan por `stdio` con tus agentes y guardan datos legibles en tu equipo, ahorrar tiempo se vuelve un hábito diario.

## Soberanía de datos, seguridad local y cuándo no conviene construir

Llevar esa caja de herramientas al plano local conecta de lleno con los principios del software *local-first* (local primero), acuñados en el ensayo [«Local-first software: You own your data, in spite of the cloud»](https://www.inkandswitch.com/essay/local-first/) publicado en 2019 por Martin Kleppmann, Adam Wiggins, Peter van Hardenberg y Mark McGranaghan en Ink & Switch. Entre sus siete ideales destacan la respuesta inmediata sin esperas de red, el trabajo sin conexión, la longevidad de tus archivos incluso si desaparece un proveedor y la soberanía real sobre tus datos. Al mismo tiempo, los autores reconocen una contrapartida honesta: asumir el control implica también asumir la responsabilidad de tus respaldos, actualizaciones y mantenimiento.

Ese mismo principio de responsabilidad aplica a la seguridad de MCP. Existe un mito cómodo que conviene desmontar pronto: correr un binario propio sin nube no lo convierte automáticamente en un entorno seguro. La [guía de seguridad para servidores locales de MCP](https://modelcontextprotocol.io/docs/2026-07-28/tutorials/security/local-server-security) es contundente al señalar que un servidor `stdio` no vive dentro de una caja de arena o *sandbox* (un entorno aislado con permisos restringidos) provista por el protocolo. Es un proceso normal del sistema operativo que hereda tus variables de entorno, puede leer cualquier archivo a tu alcance —incluidas llaves SSH o credenciales de nube— y puede abrir conexiones salientes.

En este punto, compilar tu propio binario ofrece una ventaja concreta frente a lanzadores dinámicos como `npx` o `uvx`: la misma guía advierte que fijar una versión superior ahí no congela sus dependencias transitivas, que suelen resolverse de nuevo en cada ejecución. Aun así, la [especificación de herramientas de MCP](https://modelcontextprotocol.io/specification/2026-07-28/server/tools) recuerda que el protocolo no impone por sí solo validación de entradas, control de acceso ni supervisión humana. Un servidor honesto todavía puede ser manipulado mediante *prompt injection* (instrucciones maliciosas escondidas dentro de datos que el agente lee), un riesgo cercano al que ya revisé cuando expliqué por qué [un agente de código puede exponer secretos en texto plano](https://www.arthurolg.com/article/technology_agente-codigo-secretos-texto-plano-settings-local-json). Por eso aplico tres frenos simples: exponer los permisos mínimos necesarios, evitar pasarle variables con secretos que la herramienta no usa y revisar cualquier acción destructiva antes de ejecutarla.

Tampoco se trata de compilarlo todo por orgullo artesanal. Si necesitas colaboración en tiempo real con un equipo, cumplimiento normativo estricto, sincronización móvil compleja o una herramienta ya auditada en código abierto que resuelve el problema sin telemetría, inventar la rueda solo te roba horas valiosas. Construye cuando la suscripción exige ceder datos sensibles, cuando la fricción diaria se repite cada semana o cuando una interfaz MCP pequeña multiplica lo que ya logras con tus agentes.

## Conclusión

Volviendo al dilema inicial, no se trata de rechazar toda nube ni de llenar el disco de experimentos abandonados. Se trata de elegir con criterio dónde te conviene un proveedor y dónde te da más calma compilar un binario pequeño en Rust o Go, exponerlo con higiene por `stdio` mediante MCP y conservar el control de tus registros. Cada archivo legible en tu máquina y cada tarea repetitiva que deja de depender de una cuota mensual es autonomía real ganada a largo plazo.

Si revisaras hoy las tres herramientas que más fricción te generan, ¿cuál reemplazarías primero por un binario propio con un par de comandos MCP?

Si quieres comentar o compartir tu experiencia, escríbeme en [X (@algforge)](https://x.com/algforge) o abre un issue en el [repositorio](https://github.com/lgzarturo/arthurolg-blog-posts/issues). Una estrella en [GitHub](https://github.com/lgzarturo) también ayuda.

## Referencias

- [Specification 2026-07-28, Model Context Protocol](https://modelcontextprotocol.io/specification/2026-07-28)
- [Key Changes (`changelog` 2026-07-28), Model Context Protocol](https://modelcontextprotocol.io/specification/2026-07-28/changelog)
- [Transports — `stdio` (2026-07-28), Model Context Protocol](https://modelcontextprotocol.io/specification/2026-07-28/basic/transports/stdio)
- [Deprecated Features (2026-07-28), Model Context Protocol](https://modelcontextprotocol.io/specification/2026-07-28/deprecated)
- [Local Server Security (2026-07-28), Model Context Protocol](https://modelcontextprotocol.io/docs/2026-07-28/tutorials/security/local-server-security)
- [Specification — Tools (2026-07-28), Model Context Protocol](https://modelcontextprotocol.io/specification/2026-07-28/server/tools)
- [Repositorio `modelcontextprotocol/rust-sdk` (`rmcp`), Model Context Protocol](https://github.com/modelcontextprotocol/rust-sdk)
- [Release `rmcp-v3.17.0`, Model Context Protocol](https://github.com/modelcontextprotocol/rust-sdk/releases/tag/rmcp-v3.17.0)
- [Release `v1.9.1` de `modelcontextprotocol/go-sdk`, Model Context Protocol / Google](https://github.com/modelcontextprotocol/go-sdk/releases/tag/v1.9.1)
- [Server guide (`docs/server.md`), `modelcontextprotocol/go-sdk`](https://github.com/modelcontextprotocol/go-sdk/blob/main/docs/server.md)
- [Protocol guide (`docs/protocol.md`), `modelcontextprotocol/go-sdk`](https://github.com/modelcontextprotocol/go-sdk/blob/main/docs/protocol.md)
- [Local-first software: You own your data, in spite of the cloud, Ink & Switch](https://www.inkandswitch.com/essay/local-first/)
