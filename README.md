# App de citas para peluquerías · demo de la versión mínima

Demo navegable de una app web para que las clientas de una peluquería pidan cita solas, y el salón lleve su agenda.

**Ábrela aquí:** https://eleazarrc.github.io/cita-pelu-demo/

- Un solo archivo HTML. Se ve a pantalla completa en el móvil y dentro de un móvil dibujado en el ordenador.
- **Datos inventados · sin back · sin IA.** Ningún salón, persona ni teléfono es real. Los avisos, los permisos, las invitaciones y el QR están simulados.

## Qué enseña

- **Clienta:** elige peluquero (o «Me da igual»), servicios, día y hora libres, y reserva **sin cuenta** en unos 5 toques. Luego puede cambiar o cancelar su cita.
- **Salón:** agenda por peluquero, citas por teléfono, bloqueos, clientas, equipo con vacaciones, servicios con precio fijo o «desde», e imagen del salón (color, estilo claro u oscuro, logo).
  - **Jefe:** lo ve y lo configura todo.
  - **Peluquero:** ve la agenda de todo el equipo.
- **Comercial:** sus salones y el alta de uno nuevo.
- **Todo va sobre los mismos datos:** lo que reserva la clienta aparece al momento en la agenda del salón.

## Enlaces directos

| Enlace | Abre |
|---|---|
| `?ver=reservar` · `?ver=horas` · `?ver=reservado` · `?ver=mi-cita` | Pasos de la clienta |
| `?ver=agenda` · `?ver=nueva-cita` · `?ver=equipo` · `?ver=imagen` | Pantallas del salón |
| `?ver=peluquero` · `?ver=comercial` | Otros papeles |
| `?salon=barberia` | Barbería con estilo oscuro |

Versiones anteriores, de otra etapa: [`v1.html`](https://eleazarrc.github.io/cita-pelu-demo/v1.html) (agenda del salón) y [`v2.html`](https://eleazarrc.github.io/cita-pelu-demo/v2.html) (con extras).
