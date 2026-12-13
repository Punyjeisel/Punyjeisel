<div align="center">

# Jeisel Barley

**Desarrollador Full Stack con enfoque en backend**  
C# · ASP.NET Core · PostgreSQL · React · TypeScript

<p align="center">
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/csharp/csharp-original.svg" alt="C#" title="C#" width="34" height="34">
  &nbsp;
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/dotnetcore/dotnetcore-original.svg" alt=".NET" title=".NET" width="34" height="34">
  &nbsp;
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/postgresql/postgresql-original.svg" alt="PostgreSQL" title="PostgreSQL" width="34" height="34">
  &nbsp;
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/react/react-original.svg" alt="React" title="React" width="34" height="34">
  &nbsp;
  <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/typescript/typescript-original.svg" alt="TypeScript" title="TypeScript" width="34" height="34">
</p>

[AppointmentApp](#appointmentapp) · [Artemis Banking Pro](#artemis-banking-pro) · [LinkedIn](https://www.linkedin.com/in/jeisel-barley-a892612b5)

</div>

---

Diseño, desarrollo, pruebo y despliego aplicaciones web. Me gusta resolver lo que no se ve en la interfaz: cómo se validan las reglas del negocio, cómo se guardan los datos y qué pasa cuando dos personas hacen lo mismo al mismo tiempo. Estudio Desarrollo de Software en el ITLA.

## AppointmentApp

**Reservas en línea para negocios que necesitan una agenda flexible.** Diseñé y desarrollé la aplicación completa, desde la interfaz para celular y computadora hasta la API y PostgreSQL. El negocio puede configurar sus servicios y horarios sin tocar código.

[**Ver las demos**](https://github.com/Punyjeisel/AppointmentApp#videos-de-demostración) · [Probar la demo](https://punnyserver.tailb33e70.ts.net/) · [Ver el código](https://github.com/Punyjeisel/AppointmentApp)

**Nuevo: chat web y WhatsApp en pruebas (62 s).** El chat responde preguntas de horarios y ubicación. En WhatsApp, la consulta de citas privadas exige una cuenta vinculada. El video usa un número de prueba de Meta y una simulación local.

https://github.com/user-attachments/assets/fca2d959-ace1-43ba-a164-f77a0d7cfc4d

**Demo del panel administrativo:** servicios, capacidad y horarios en 34 segundos.

https://github.com/user-attachments/assets/839d7559-1aa5-414d-b426-a516a115fee4

<table>
  <tr>
    <th width="50%">Horarios disponibles</th>
    <th width="50%">Reprogramación de una cita</th>
  </tr>
  <tr>
    <td><a href="https://github.com/Punyjeisel/AppointmentApp/blob/main/docs/portafolio/01-horarios.png"><img src="https://raw.githubusercontent.com/Punyjeisel/AppointmentApp/main/docs/portafolio/01-horarios.png" alt="AppointmentApp: selección de fecha y horarios disponibles" width="355"></a></td>
    <td><a href="https://github.com/Punyjeisel/AppointmentApp/blob/main/docs/portafolio/02-reprogramacion.png"><img src="https://raw.githubusercontent.com/Punyjeisel/AppointmentApp/main/docs/portafolio/02-reprogramacion.png" alt="AppointmentApp: selección de un horario al reprogramar" width="355"></a></td>
  </tr>
</table>

- **Agenda que se adapta al negocio:** servicios con duración propia, capacidad de atención, turnos, horarios semanales y bloqueos.
- **Disponibilidad validada en la API:** el servidor combina la configuración de la agenda con las citas existentes y vuelve a comprobar el turno al reservar.
- **Dos formas de reservar:** el visitante consulta sus citas con un código temporal; el cliente registrado usa los datos verificados de su cuenta.
- **Chat de ayuda automatizado:** responde con los horarios y la ubicación configurados por el negocio y muestra un enlace a Google Maps. El adaptador opcional de WhatsApp ofrece información pública y limita la consulta de citas a números vinculados a una cuenta activa; el recorrido de WhatsApp se validó en un entorno de pruebas.

**Otros recorridos:** [Visitante sin cuenta · 21 s](https://github.com/Punyjeisel/AppointmentApp/blob/main/docs/portafolio/01-flujo-visitante-sin-cuenta.mp4) · [Cliente registrado · 22 s](https://github.com/Punyjeisel/AppointmentApp/blob/main/docs/portafolio/02-flujo-usuario-registrado.mp4)

**Stack:** C# · ASP.NET Core Web API · React · TypeScript · PostgreSQL · EF Core.

*Si pruebas la demo, no introduzcas correos de otras personas.*

## Artemis Banking Pro

**Sistema bancario académico en .NET 10, desarrollado como proyecto final del ITLA.** Construí una aplicación web MVC y una API REST que comparten las mismas reglas de negocio para gestionar cuentas, transferencias y beneficiarios.

**[Abrir demo en Azure](https://artemisbankingpro-ftdnd9g4hxe5ame2.brazilsouth-01.azurewebsites.net) · [Ver el código](https://github.com/Punyjeisel/Artemis) · [Ver los cuatro roles](https://github.com/Punyjeisel/Artemis#videos-de-demostración)**

**Demo del cliente:** transferencias y saldos actualizados, en 47 segundos. La aplicación en Azure abre en el inicio de sesión.

https://github.com/user-attachments/assets/7573375d-dc85-46a1-a7d7-3917af8906a4

- **Consistencia de los saldos.** El servidor valida los fondos y registra los movimientos dentro de una transacción con EF Core y SQL Server. Si falla un paso, se revierten los cambios.
- **Acceso según el rol.** Separé los permisos de cliente, administrador, cajero y comercio con ASP.NET Core Identity. La web usa cookies y la API usa JWT.
- **Pruebas y despliegue.** Escribí pruebas unitarias con xUnit, pruebas de integración con SQL Server y recorridos automatizados con Playwright. Separé el despliegue en Azure de la web, la API y una Function para la actualización programada de cuotas vencidas.

**Stack:** C# · .NET 10 · arquitectura Onion · ASP.NET Core MVC y Web API · EF Core · SQL Server · xUnit · Playwright · Azure.

## Otros proyectos

| Repositorio público | Qué puedes revisar |
| --- | --- |
| [**Hostify**](https://github.com/Punyjeisel/Hostify) | Aplicación de gestión de hospedaje con C#, .NET y SQL Server. |
| [**Electium**](https://github.com/Punyjeisel/Electium) | Código y documentación de un sistema de votación en C#. |

**Otro proyecto académico:** RealEstateApp (endpoints de catálogos inmobiliarios en un proyecto en equipo).

## Con qué trabajo

- **Backend:** C#, .NET, ASP.NET Core, APIs REST, EF Core, JWT e Identity.
- **Datos e interfaz:** SQL Server, PostgreSQL, React y TypeScript.
- **Pruebas y despliegue:** xUnit, Git, GitHub y Linux.

[Conectar en LinkedIn](https://www.linkedin.com/in/jeisel-barley-a892612b5)
