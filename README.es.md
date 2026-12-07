# Torbyn

**La capa de confianza para tu espacio de trabajo de IA.**

![Última versión](https://img.shields.io/github/v/release/diegoai-dev/torbyn-releases?sort=semver&label=versi%C3%B3n)

[English](README.md) · [Web](https://torbyn.com) · [Pide acceso anticipado](https://torbyn.com/acceso-anticipado)

![Cuatro agentes en Torbyn: Claude Code intentó editar una ruta de otro agente y quedó bloqueado, y cada celda enseña su contrato](docs/capturas/app-rutas-y-contrato-es.png)

## Qué es y para quién

Torbyn es una app de escritorio para Windows que abre tus agentes de código
(Claude Code, Codex, Gemini CLI, OpenCode y Droid) en terminales reales, en
una sola ventana y con el mismo contexto de proyecto. Es para quien trabaja
con varios agentes a la vez sobre un mismo proyecto y ya usa esas
herramientas con su propia cuenta. Torbyn no incluye IA.

## Qué hace

```mermaid
flowchart LR
    P([Tú]) -- "contexto, rutas<br/>y contrato" --> T["Torbyn<br/>(app de escritorio, en tu equipo)"]
    T -- "su propio archivo de reglas" --> A1["Claude Code"]
    T -- "AGENTS.md / GEMINI.md" --> A2["Codex · Gemini CLI<br/>OpenCode · Droid"]
    A1 --> C1[("su carpeta<br/>o su worktree")]
    A2 --> C2[("su carpeta<br/>o su worktree")]
    C1 & C2 -- "git, leído en tu equipo" --> V["Cambios y contrato<br/>por agente"]
    V --> P
    A1 & A2 -. "tu cuenta" .-> S["el servicio de<br/>cada herramienta"]
    T -. "solo tu cuenta de Torbyn" .-> B["servidor de Torbyn"]
    T -. "actualizaciones firmadas" .-> R["versiones públicas de Torbyn"]
```

- **El contexto, una sola vez.** Lo escribes tú (Torbyn no lo resume ni
  captura nada por su cuenta) y lo entrega en el archivo de reglas que cada
  herramienta lee al arrancar: Claude Code en su propio archivo; Codex,
  OpenCode y Droid en `AGENTS.md`; Gemini CLI en `GEMINI.md`. Con Claude Code
  está medido que lo usa, y su celda dice **«Medido»**; con las demás se
  entrega sin medir, y la celda dice **«Entregado · sin medir»**.
- **Una carpeta por agente.** En el lanzador, cada agente elige dónde
  trabaja: la carpeta del proyecto, un worktree propio con su rama, una
  carpeta nueva o una existente. Con un repositorio que ya tiene commits, el
  primero usa la carpeta del proyecto y los demás un worktree cada uno, para
  no pisarse.
- **Rutas reservadas.** Asignas partes del proyecto a un agente o a ti, por
  ejemplo `src/pagos/` solo para el agente de pagos.
  - **En Claude Code se cumplen:** Torbyn bloquea que un agente edite lo que
    es de otro, también si la ruta se asignó después de abrirlo. Hace falta
    Git para Windows.
  - **En las demás herramientas son una instrucción:** se les indica, y
    Torbyn te avisa si un agente se sale.
- **Contrato de trabajo.** Tres listas por proyecto: rutas reservadas a un
  agente, rutas de solo lectura y, si quieres, las únicas rutas en las que un
  agente puede escribir. En Claude Code se hace cumplir; en las demás
  herramientas se entrega como instrucción. Cada celda dice **«Contrato:
  cumple»**, **«Contrato: 1 incumplimiento»** (o más) o **«Contrato: sin
  comprobar»** con el motivo, comprobado con git contra el commit que tenía
  la carpeta del agente al lanzarlo.
- **Los cambios de cada agente**, archivo por archivo. Juntar el trabajo de
  varios agentes lo haces tú, con git.
- **La cuota de Claude Code**: cuánto te queda de la de cinco horas y de la
  semanal.
- **En español y en inglés**, con el idioma de Windows o el que elijas.

### Lo que no hace

- Funciona solo en Windows 11 de 64 bits (Windows 10 aún sin comprobar).
- No incluye IA: cada herramienta usa tu propia cuenta e inicia sesión en su
  propia terminal.
- Lo que un agente cambia con comandos de terminal (Bash) no se impide.
- Para avisarte con las demás herramientas, cada agente tiene que trabajar en
  su propia carpeta con git. Si comparten carpeta, o no hay git, Torbyn no
  puede saber quién cambió qué.
- No junta el trabajo de los agentes.

### Privacidad por diseño

- **Tu código, tu contexto y tus claves no salen de tu equipo hacia ningún
  servidor de Torbyn.** La app se conecta a Torbyn solo para tu cuenta
  (entrar, crear la cuenta, ver tus sesiones, salir y borrar la cuenta) y
  para buscar actualizaciones. Cada herramienta habla con su propio servicio,
  según sus condiciones.
- **No lee tus terminales.** Lo que pasa en una terminal va de la herramienta
  a la ventana sin que Torbyn lo lea, lo guarde ni lo envíe. Hay una
  excepción: la posición del cursor (dos números, nunca el texto), para saber
  cuándo quitar el aviso «Abriendo…».
- **Sin telemetría.** La app no lleva analítica ni informes de fallos, y la
  web no carga ninguna librería de analítica.
- **No guarda tus claves de las herramientas.** De Torbyn guarda tu sesión,
  cifrada con la protección de Windows, y nunca tu contraseña.
- **Leer tu repositorio no ejecuta nada de él.** Para enseñarte los cambios y
  comprobar el contrato, Torbyn usa git en tu equipo, sin ejecutar hooks,
  filtros ni otros programas que el repositorio tenga configurados.
- **Lo que anota se queda en tu equipo, y solo lo justo.** Por ejemplo, la
  cuota de Claude Code o, cuando bloquea una edición, la hora, la herramienta,
  la ruta, su dueño y la decisión.
- **Puedes borrar tu cuenta** desde «Ajustes». Se borran tu cuenta y sus
  datos del servidor; tus proyectos no se tocan.
  - Las copias de seguridad de la base de datos pueden conservar esos datos
    durante un tiempo limitado, hasta que se renuevan.
  - Lo que Torbyn guarda en tu equipo (tu sesión, la lista de proyectos y tus
    ajustes) **no se borra al desinstalar**: se quita a mano, borrando la
    carpeta de datos de Torbyn de tu perfil de Windows.

### Capturas

Capturas de la app de escritorio con datos de ejemplo: un proyecto de prueba
(una tienda online) creado solo para estas capturas y una cuenta
`demo@example.com`. Las terminales ejecutan un programa de prueba en lugar de
las herramientas de verdad, y lo dicen en pantalla; en la app, ahí corre cada
herramienta con tu propia cuenta.

| | |
|---|---|
| ![La bienvenida: el logo de Torbyn, «La capa de confianza para tu espacio de trabajo de IA» y los botones «Iniciar sesión» y «Crear cuenta»](docs/capturas/app-bienvenida-es.png) | ![El lanzador: cuatro agentes, cada uno con su herramienta, su modelo, sus rutas reservadas y permitidas y dónde trabaja; src/pagos/ está en «Rutas reservadas» de «pagos»](docs/capturas/app-lanzador-es.png) |
| La bienvenida | El lanzador: cada agente con su herramienta, su modelo, sus rutas y dónde trabaja |
| ![Un equipo de cuatro agentes en una cuadrícula: dos Claude Code con «Medido», Codex y Gemini CLI con «Entregado · sin medir», todos con «Contrato: cumple»](docs/capturas/app-equipo-es.png) | ![El cajón del contexto: el contexto del proyecto, el interruptor «Equipo» y src/pagos/ en «Rutas asignadas» de «pagos», con qué cubre y qué no](docs/capturas/app-contexto-y-rutas-es.png) |
| Un equipo de cuatro agentes, cada uno en su terminal | El contexto del proyecto y las rutas asignadas |
| ![Los cambios del agente «web»: un archivo modificado y uno nuevo, comparados con el commit que tenía su carpeta al lanzarlo](docs/capturas/app-cambios-es.png) | ![«Ajustes», página «Terminal»: «Tamaño de letra», «Fuente», «Historial», «Estilo del cursor» y «Parpadeo del cursor»](docs/capturas/app-ajustes-es.png) |
| Lo que cambió un agente, archivo por archivo | «Ajustes» |

La captura de arriba es el mismo equipo después de que el agente «web», un
Claude Code, intentara editar `src/pagos/cobro.ts`, que es de «pagos»: Torbyn
lo bloqueó. Más capturas en
[`docs/capturas/`](docs/capturas/README.es.md).

## Instalación

**Requisitos:** Windows 11 de 64 bits (Windows 10 aún sin comprobar); las
herramientas que quieras usar, instaladas y con tu cuenta; y Git para
Windows, para los worktrees y para que las rutas reservadas se cumplan en
Claude Code.

1. **Pide acceso anticipado** en <https://torbyn.com/acceso-anticipado>. La
   descarga no es pública: te enviamos el instalador,
   `Torbyn-Setup-X.Y.Z.exe`, junto con su `SHA256SUMS.txt`.
2. **Comprueba su SHA-256** antes de abrirlo. En PowerShell, desde la carpeta
   donde lo guardaste:

   ```powershell
   Get-FileHash .\Torbyn-Setup-X.Y.Z.exe -Algorithm SHA256
   ```

   El resultado tiene que coincidir con la línea de ese archivo en el
   `SHA256SUMS.txt` que recibiste con el instalador. Si no coincide, no lo
   abras y escríbenos.
3. **Ábrelo.** El instalador todavía no lleva firma de código, así que
   Windows SmartScreen puede mostrar «Windows protegió su PC». Si el SHA-256
   coincide, pulsa «Más información» y después «Ejecutar de todas formas».
4. **La instalación es de un clic** y solo para tu usuario. Al terminar se
   abre Torbyn: entra o crea tu cuenta con tu correo y una contraseña.

## Actualizaciones

Torbyn se actualiza solo desde el repositorio de releases y comprueba la
integridad y la firma de cada actualización antes de instalarla; si alguna
falla, no la instala.

Qué cambia en cada versión: [registro de cambios](https://github.com/diegoai-dev/torbyn-releases/blob/main/CHANGELOG.es.md).

## Acceso anticipado y contacto

- **Acceso:** Torbyn está incorporando a sus primeros usuarios. Pide acceso
  anticipado en <https://torbyn.com/acceso-anticipado> y te enviamos el
  instalador.
- **Modos:** está disponible **Code**, el espacio de trabajo con los agentes;
  **Agent** y **Chat** están marcados como «Próximamente».
- **Precio:** un solo plan de 30 $ al mes, sin IA incluida. Todavía no se
  puede contratar: podrás hacerlo cuando abra la descarga.
- **Contacto:** <hello@torbyn.com> · <https://torbyn.com>

### Hoja de ruta

Es una dirección, no un compromiso de fechas.

- **Más herramientas.** En la web figuran como «Próximamente»: Cursor Agent,
  GitHub Copilot, Grok Build, Kimi Code y Amp.
- **Modo Agent:** varios agentes coordinados entre sí.
- **Modo Chat:** conversar con tu herramienta sin abrir una terminal.
- **Firma de código** del instalador.
- **La capa de confianza:** las garantías alrededor de un equipo de agentes.
  Puntos de restauración, revisión y fusión, verificación y seguir en otra
  herramienta. Hoy existen las rutas asignadas, el contrato de trabajo y una
  carpeta por agente. Resumen en
  [`docs/capa-de-confianza.es.md`](docs/capa-de-confianza.es.md).

## Seguridad

Si encuentras una vulnerabilidad, no la publiques en un issue: sigue
[SECURITY.md](SECURITY.md).

## Marcas y avisos legales

Todos los derechos reservados. Ver [LICENSE.es](LICENSE.es).

Claude Code, Codex, Gemini CLI, OpenCode, Droid, Cursor, GitHub Copilot, Grok
Build, Kimi Code y Amp son marcas de sus respectivos propietarios. Torbyn es
un producto independiente: no está afiliado, respaldado ni patrocinado por
ellos. Los nombres se usan solo para identificar las herramientas con las que
funciona.
