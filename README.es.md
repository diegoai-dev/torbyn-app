# Torbyn

**La capa de confianza para agentes de código.**

![Última versión](https://img.shields.io/github/v/release/diegoai-dev/torbyn-releases?sort=semver&label=versi%C3%B3n)

[English](README.md) · [Web](https://torbyn.com) · [Pedir acceso anticipado](https://torbyn.com/en/acceso-anticipado) · [Diario](diario/README.md)

> [!IMPORTANT]
> **Torbyn está en construcción.** La app de escritorio existe y está
> publicada. El bloqueo de acciones peligrosas y el recibo firmado se están
> construyendo ahora: **todavía no puedes usarlos.**

**Lo que Torbyn era antes está preservado [aquí](docs/historia/README.md).**

## Para quién es

Para quien deja que agentes de código trabajen en sus proyectos y quiere la
velocidad sin tener que creerse a ciegas lo que el agente hizo.

## El problema

Un agente de código puede borrar archivos, reescribir el historial o ejecutar
un comando que nunca habrías aprobado. Muchas veces te enteras después, y el
único relato de lo que pasó es el del propio agente.

## Lo que Torbyn está construyendo

Torbyn decide qué puede hacer un agente **antes de que lo haga**, y deja un
**recibo firmado y verificable** de cada decisión.

Cuando funcione, se verá así:

1. Dices qué pueden tocar tus agentes y qué no.
2. Un agente intenta una acción peligrosa, también si es un comando de
   terminal (Bash). Torbyn la detiene antes de que pase nada.
3. Ves qué intentó y por qué se detuvo.
4. Te queda un recibo que tú, o quien lo reciba, puede comprobar que no se ha
   alterado.

Este es el objetivo, no la descripción de la app de hoy.

## Lo que existe hoy

Una app de escritorio para Windows, en acceso anticipado, que abre tus agentes
de código en una sola ventana. La parte que ya apunta a este rumbo:

- **Claude Code:** reservas rutas y Torbyn bloquea sus ediciones en una ruta
  reservada a otro.
- **Otras herramientas:** las rutas reservadas son solo una instrucción;
  Torbyn avisa después si un agente se salió, cuando cada uno trabaja en su
  propia carpeta con git.
- **No se detiene en ninguna:** lo que un agente cambie con comandos de
  terminal (Bash).
- **Todavía no hay recibo.**

![La app de escritorio con cuatro agentes. En una celda de Claude Code, un aviso dice que se bloqueó una edición en una ruta reservada a otro agente.](docs/capturas/app-rutas-y-contrato-es.png)

*Captura de demostración de la versión 0.1.9, no es una sesión real: proyecto
de muestra y terminales simuladas con un programa de relleno. El aviso de
bloqueo lo produjo Torbyn ante una edición de prueba.*

La app queda congelada salvo arreglos y un rediseño visual en curso. El desarrollo nuevo va al bloqueo y al recibo.

## Probar la app

La app está en acceso anticipado: [pídelo en torbyn.com](https://torbyn.com/acceso-anticipado).
Los instaladores y las actualizaciones firmadas se distribuyen desde los
[Releases de diegoai-dev/torbyn-releases](https://github.com/diegoai-dev/torbyn-releases/releases/latest);
la última versión incluye `SHA256SUMS.txt`.

- Requiere Windows 11 de 64 bits (Windows 10 sin probar todavía), las
  herramientas de agentes que uses (con tu propia cuenta) y Git para Windows.
- El instalador aún no está firmado, así que Windows puede avisarte.
  Compruébalo antes de abrirlo con `Get-FileHash <archivo> -Algorithm SHA256`
  y compáralo con `SHA256SUMS.txt`. Si no coincide, no lo abras.
- Tu código y tu contexto no salen de tu equipo hacia ningún servidor de
  Torbyn, y Torbyn no incluye IA.
- Cambios de cada versión: [registro de cambios](https://github.com/diegoai-dev/torbyn-releases/blob/main/CHANGELOG.es.md).

## Seguir el trabajo

- [Diario](diario/README.md): qué se hizo y qué se decidió, día por día.
- [Historia](docs/historia/README.md): qué cambió y cuándo.

## Contacto y legal

<hello@torbyn.com> · [Política de seguridad](SECURITY.md) · Todos los derechos
reservados, ver [LICENSE.es](LICENSE.es).

Claude Code, Codex, Gemini CLI, OpenCode y Droid son marcas de sus respectivos
propietarios. Torbyn es un producto independiente: no está afiliado a ellas ni
cuenta con su respaldo o patrocinio.
