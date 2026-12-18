> **Archivado.** Así se presentaba Torbyn hasta el 17/12/2026. [Página actual](../../../README.es.md).

# Torbyn

**La capa de confianza para tu espacio de trabajo de IA.**

![Última versión](https://img.shields.io/github/v/release/diegoai-dev/torbyn-releases?sort=semver&label=versi%C3%B3n)

[English](README.md) · [Web](https://torbyn.com) · [Pide acceso anticipado](https://torbyn.com/acceso-anticipado)

![Torbyn con cuatro agentes en una cuadrícula de terminales. En la celda del agente «web», un Claude Code, un aviso dice «web intentó editar src/pagos/cobro.ts (de pagos): bloqueado». Las cuatro celdas dicen «Contrato: cumple»; las dos de Claude Code, «Medido», y las de Codex y Gemini CLI, «Entregado · sin medir» y «Rutas: solo instrucción». Cada terminal muestra el texto de un programa de prueba.](capturas/app-rutas-y-contrato-es.png)

*Captura de demostración, no de una sesión real: un proyecto de ejemplo, una
cuenta `demo@example.com` y terminales simuladas con un programa de relleno en
lugar de las herramientas de verdad. El aviso de bloqueo sí lo produjo Torbyn,
ante una edición de prueba del agente «web» sobre `src/pagos/cobro.ts`, una
ruta reservada a «pagos».*

**Contenido:** [Qué es](#qué-es) · [Cómo funciona](#cómo-funciona) ·
[Qué hace](#qué-hace) · [Lo que no hace](#lo-que-no-hace) ·
[Privacidad](#privacidad) · [Capturas](#capturas) ·
[Instalación](#instalación) · [Actualizaciones](#actualizaciones) ·
[Preguntas frecuentes](#preguntas-frecuentes) ·
[Contacto](#acceso-anticipado-y-contacto)

## Qué es

Torbyn es una app de escritorio para Windows que abre tus agentes de código
en terminales reales, en una sola ventana y con el mismo contexto de
proyecto.

Es para quien trabaja con varios agentes a la vez sobre un mismo proyecto y
ya usa esas herramientas con su propia cuenta. Torbyn no incluye IA: cada
herramienta inicia sesión con tu cuenta, en su propia terminal.

Con terminales sueltas, le explicas el proyecto a cada agente, separas sus
carpetas a mano y vigilas lo que toca cada uno. Y si varios trabajan en la
misma carpeta, se pisan: gana el último que escribe.

## Cómo funciona

```mermaid
flowchart LR
    P([Tú])
    subgraph local["En tu equipo"]
        T["Torbyn"]
        A1["Claude Code"]
        A2["Codex · Gemini CLI<br/>OpenCode · Droid"]
        C[("Carpeta o worktree<br/>de cada agente")]
    end
    subgraph fuera["Fuera de tu equipo"]
        S["El servicio de<br/>cada herramienta"]
        B["Servidor de Torbyn"]
        R["Versiones públicas<br/>de Torbyn"]
    end
    P -- "contexto, rutas<br/>y contrato" --> T
    T -- "su propio archivo<br/>de reglas" --> A1
    T -- "AGENTS.md /<br/>GEMINI.md" --> A2
    A1 & A2 --> C
    C -- "git, leído<br/>en tu equipo" --> T
    T -- "cambios y contrato<br/>por agente" --> P
    A1 & A2 -. "tu cuenta" .-> S
    T -. "solo tu cuenta<br/>de Torbyn" .-> B
    T -. "actualizaciones" .-> R
```

1. **Creas un proyecto**, en una carpeta nueva o en una que ya existe, con
   git o sin él.
2. **Escribes el contexto** una vez: de qué va el proyecto y sus reglas.
3. **Lanzas el equipo:** qué herramientas, cuántos agentes de cada una y
   dónde trabaja cada agente.
4. **Asignas rutas** a un agente o a ti, en el lanzador o después.
5. **Revisas** lo que cambió cada agente y si cumplió su contrato.

## Qué hace

- **El contexto, una sola vez.** Lo escribes tú; Torbyn no lo resume ni
  captura nada por su cuenta. Lo entrega en el archivo de reglas que cada
  herramienta lee al arrancar, y si lo cambias, lo entregas a todos con un
  clic.
- **Una carpeta por agente.** En el lanzador, cada agente elige dónde
  trabaja: la carpeta del proyecto, un worktree propio con su rama, una
  carpeta nueva o una existente. Con un repositorio que ya tiene commits, el
  primero usa la carpeta del proyecto y los demás un worktree cada uno, para
  no pisarse.
- **Rutas reservadas.** Asignas partes del proyecto a un agente o a ti; por
  ejemplo, `src/pagos/` solo para el agente de pagos.
- **Contrato de trabajo.** Tres listas por proyecto: rutas reservadas a un
  agente, rutas de solo lectura y, si quieres, las únicas rutas en las que un
  agente puede escribir. Torbyn lo comprueba con git contra el commit que
  tenía la carpeta del agente al lanzarlo.
- **Los cambios de cada agente**, archivo por archivo.
- **La cuota de Claude Code:** cuánto te queda de la de cinco horas y de la
  semanal.
- **En español y en inglés**, con el idioma de Windows o el que elijas.

> [!IMPORTANT]
> **En Claude Code**, las rutas reservadas y el contrato se hacen cumplir:
> Torbyn bloquea la edición, también si la ruta se asignó después de abrir el
> agente. Hace falta Git para Windows.
>
> **En las demás herramientas** son una instrucción, y Torbyn te avisa si un
> agente se sale.
>
> **En ninguna** se impide lo que un agente cambia con comandos de terminal
> (Bash).

### Herramientas

| Herramienta | Dónde recibe el contexto | Contexto | Rutas y contrato |
|:---|:---|:---|:---|
| Claude Code | Su propio archivo de reglas | Medido | Se hacen cumplir |
| Codex | `AGENTS.md` | Entregado · sin medir | Instrucción |
| OpenCode | `AGENTS.md` | Entregado · sin medir | Instrucción |
| Droid | `AGENTS.md` | Entregado · sin medir | Instrucción |
| Gemini CLI | `GEMINI.md` | Entregado · sin medir | Instrucción |

«Medido» quiere decir que se midió que Claude Code usa el contexto
entregado. Con las demás, el contexto se entrega, pero no se ha medido. Cada
celda de la app lo dice con esas mismas palabras.

Solo se entrega el contexto a las herramientas cuyo archivo de reglas está
verificado en su documentación oficial. También puedes abrir una terminal
normal, que no recibe contexto.

### Estados del contrato

| En la celda | Qué significa |
|:---|:---|
| «Contrato: cumple» | Torbyn comprobó los cambios del agente y ninguno sale del contrato. |
| «Contrato: 1 incumplimiento» (o más) | Hay cambios que salen del contrato. |
| «Contrato: sin comprobar» | Torbyn no pudo comprobarlo, y dice por qué. |

## Lo que no hace

- Funciona solo en Windows 11 de 64 bits (Windows 10 aún sin comprobar).
- No incluye IA: cada herramienta usa tu propia cuenta.
- No impide lo que un agente cambia con comandos de terminal (Bash).
- Sin Git para Windows, las rutas no se hacen cumplir en Claude Code.
- Para avisarte con las demás herramientas, cada agente tiene que trabajar en
  su propia carpeta con git. Si comparten carpeta, o no hay git, Torbyn no
  puede saber quién cambió qué.
- No junta el trabajo de los agentes: eso lo haces tú, con git.

## Privacidad

- **Tu código, tu contexto y tus claves no salen de tu equipo** hacia ningún
  servidor de Torbyn.
- **No lee tus terminales**, ni las guarda ni las envía.
- **Sin telemetría:** la app no lleva analítica ni informes de fallos.

<details>
<summary>Con qué se conecta, qué guarda y cómo borrar tu cuenta</summary>

- **Con qué se conecta.** La app se conecta a Torbyn solo para tu cuenta
  (entrar, crear la cuenta, ver tus sesiones, salir y borrar la cuenta) y
  para buscar actualizaciones. Cada herramienta habla con su propio servicio,
  según sus condiciones.
- **Las terminales.** Lo que pasa en una terminal va de la herramienta a la
  ventana sin que Torbyn lo lea, lo guarde ni lo envíe. Hay una excepción: la
  posición del cursor (dos números, nunca el texto), para saber cuándo quitar
  el aviso «Abriendo…».
- **La web** no carga ninguna librería de analítica.
- **Tus claves.** Torbyn no guarda las claves de tus herramientas: cada una
  inicia sesión en su propia terminal. De Torbyn guarda tu sesión, cifrada
  con la protección de Windows, y nunca tu contraseña.
- **Tu repositorio.** Leerlo no ejecuta nada de él: para enseñarte los
  cambios y comprobar el contrato, Torbyn usa git en tu equipo, sin ejecutar
  hooks, filtros ni otros programas que el repositorio tenga configurados.
- **Lo que anota** se queda en tu equipo, y solo lo justo. Por ejemplo, la
  cuota de Claude Code o, cuando bloquea una edición, la hora, la
  herramienta, la ruta, su dueño y la decisión.
- **Borrar tu cuenta.** Desde «Ajustes». Se borran tu cuenta y sus datos del
  servidor; tus proyectos no se tocan. Las copias de seguridad de la base de
  datos pueden conservar esos datos durante un tiempo limitado, hasta que se
  renuevan.
- **Al desinstalar.** Lo que Torbyn guarda en tu equipo (tu sesión, la lista
  de proyectos y tus ajustes) no se borra: se quita a mano, borrando la
  carpeta de datos de Torbyn de tu perfil de Windows.

</details>

## Capturas

Mismas condiciones que la captura de arriba: datos de ejemplo y terminales
simuladas con un programa de relleno. En la app, ahí corre cada herramienta
con tu propia cuenta.

| | |
|:---:|:---:|
| ![La bienvenida: el logo de Torbyn, «La capa de confianza para tu espacio de trabajo de IA» y los botones «Iniciar sesión» y «Crear cuenta»](capturas/app-bienvenida-es.png) | ![El lanzador: cuatro agentes, cada uno con su herramienta, su modelo, sus rutas reservadas y permitidas y dónde trabaja; src/pagos/ está en «Rutas reservadas» de «pagos»](capturas/app-lanzador-es.png) |
| La bienvenida | El lanzador: herramienta, modelo, rutas y dónde trabaja cada agente |
| ![Un equipo de cuatro agentes en una cuadrícula: dos Claude Code con «Medido», Codex y Gemini CLI con «Entregado · sin medir», todos con «Contrato: cumple»](capturas/app-equipo-es.png) | ![El cajón del contexto: el contexto del proyecto, el interruptor «Equipo» y src/pagos/ en «Rutas asignadas» de «pagos», con qué cubre y qué no](capturas/app-contexto-y-rutas-es.png) |
| Un equipo de cuatro agentes, cada uno en su terminal | El contexto del proyecto y las rutas asignadas |
| ![Los cambios del agente «web»: un archivo modificado y uno nuevo, comparados con el commit que tenía su carpeta al lanzarlo](capturas/app-cambios-es.png) | ![«Ajustes», página «Terminal»: «Tamaño de letra», «Fuente», «Historial», «Estilo del cursor» y «Parpadeo del cursor»](capturas/app-ajustes-es.png) |
| Lo que cambió un agente, archivo por archivo | «Ajustes», página «Terminal» |

Qué muestra cada captura, y en qué condiciones se hizo, en
[`capturas/`](capturas/README.es.md).

## Instalación

> [!NOTE]
> La descarga no es pública. Torbyn está incorporando a sus primeros
> usuarios: pide acceso anticipado en <https://torbyn.com/acceso-anticipado>
> y te enviamos el instalador.

| Requisito | Para qué |
|:---|:---|
| Windows 11 de 64 bits | Windows 10 aún sin comprobar |
| Las herramientas que quieras usar | Instaladas y con tu cuenta |
| Git para Windows | Los worktrees, y que las rutas reservadas se cumplan en Claude Code |

> [!WARNING]
> El instalador todavía no lleva firma de código, así que Windows SmartScreen
> puede avisar de que el editor es desconocido. Comprueba su SHA-256 antes de
> abrirlo; si no coincide, no lo abras y escríbenos.

1. **Pide acceso anticipado.** Te enviamos el instalador,
   `Torbyn-Setup-X.Y.Z.exe`, junto con su `SHA256SUMS.txt`.
2. **Comprueba su SHA-256.** En PowerShell, desde la carpeta donde lo
   guardaste:

   ```powershell
   Get-FileHash .\Torbyn-Setup-X.Y.Z.exe -Algorithm SHA256
   ```

   El resultado tiene que coincidir con la línea de ese archivo en el
   `SHA256SUMS.txt` que recibiste con el instalador.
3. **Ábrelo.** Si SmartScreen muestra «Windows protegió su PC» y el SHA-256
   coincide, pulsa «Más información» y después «Ejecutar de todas formas».
4. **La instalación es de un clic** y solo para tu usuario. Al terminar se
   abre Torbyn: entra o crea tu cuenta con tu correo y una contraseña.

## Actualizaciones

Torbyn se actualiza solo desde el repositorio de releases y comprueba la
integridad y la firma de cada actualización antes de instalarla; si alguna
falla, no la instala.

Qué cambia en cada versión: en el
[registro de cambios](https://github.com/diegoai-dev/torbyn-releases/blob/main/CHANGELOG.es.md).

## Preguntas frecuentes

<details>
<summary>¿Torbyn incluye IA?</summary>

No. Cada herramienta usa tu propia cuenta e inicia sesión en su propia
terminal. Torbyn no guarda sus claves.

</details>

<details>
<summary>¿Torbyn ve mi código o lo que pasa en las terminales?</summary>

No. Tu código y tu contexto no salen de tu equipo hacia ningún servidor de
Torbyn, y lo que pasa en una terminal no se lee, no se guarda y no se envía.
Los detalles, en [Privacidad](#privacidad).

</details>

<details>
<summary>¿Qué pasa si dos agentes tocan el mismo archivo?</summary>

Si comparten carpeta, se pisan: gana el último que escribe. Por eso, con un
repositorio que ya tiene commits, cada agente trabaja por defecto en su
propio worktree. Con las rutas reservadas decides además qué partes puede
tocar cada uno: en Claude Code se hacen cumplir; en las demás herramientas
son una instrucción.

</details>

<details>
<summary>¿Necesito git?</summary>

Torbyn abre proyectos con git o sin él. Git para Windows hace falta para los
worktrees, para que las rutas reservadas se cumplan en Claude Code y para
que Torbyn pueda decirte qué cambió cada agente y si cumplió su contrato.

</details>

<details>
<summary>¿Por qué Windows avisa al instalarlo?</summary>

Porque el instalador todavía no lleva firma de código, y SmartScreen avisa de
que el editor es desconocido. Comprueba su SHA-256 como se explica en
[Instalación](#instalación) antes de abrirlo. La firma de código está
pendiente.

</details>

<details>
<summary>¿Funciona en macOS o en Linux?</summary>

No. Hoy funciona solo en Windows 11 de 64 bits; Windows 10 aún está sin
comprobar.

</details>

<details>
<summary>¿Cuánto cuesta?</summary>

Un solo plan de $30 al mes, sin IA incluida. Todavía no se puede contratar:
podrás hacerlo cuando abra la descarga.

</details>

## Hoja de ruta

Es una dirección, no un compromiso de fechas.

- **Más herramientas.** En la web figuran como «Próximamente»: Cursor Agent,
  GitHub Copilot, Grok Build, Kimi Code y Amp.
- **Modo Agent:** varios agentes coordinados entre sí.
- **Firma de código** del instalador.
- **La capa de confianza:** las garantías alrededor de un equipo de agentes,
  como puntos de restauración, revisión y fusión, verificación y seguir en
  otra herramienta. Hoy existen las rutas asignadas, el contrato de trabajo y
  una carpeta por agente. Resumen en
  [`capa-de-confianza.es.md`](capa-de-confianza.es.md).

## Acceso anticipado y contacto

| | |
|:---|:---|
| **Acceso** | Acceso anticipado: pídelo en <https://torbyn.com/acceso-anticipado> |
| **Modos** | **Code**, el espacio de trabajo con los agentes, está disponible. **Agent**: «Próximamente» |
| **Precio** | Un solo plan de $30 al mes, sin IA incluida. Todavía no se puede contratar: podrás hacerlo cuando abra la descarga. |
| **Contacto** | <hello@torbyn.com> · <https://torbyn.com> |

## Seguridad

Si encuentras una vulnerabilidad, no la publiques en un issue: sigue
[SECURITY.md](../../../SECURITY.md).

## Marcas y avisos legales

Todos los derechos reservados. Ver [LICENSE.es](../../../LICENSE.es).

Claude Code, Codex, Gemini CLI, OpenCode, Droid, Cursor, GitHub Copilot, Grok
Build, Kimi Code y Amp son marcas de sus respectivos propietarios. Torbyn es
un producto independiente: no está afiliado, respaldado ni patrocinado por
ellos. Los nombres se usan solo para identificar las herramientas con las que
funciona.
