# Agenda para estéticas: backend

![Studio Élégance, landing de la agenda](https://raw.githubusercontent.com/ItzelOrtix/Portfolio/main/Estetica.png)

API para un sistema de citas de estéticas y salones de belleza. Las clientas agendan por WhatsApp con un bot, reciben un recordatorio el día anterior y el salón ve su agenda actualizada en tiempo real.

Frontend: [EsteticaAgendaFront](https://github.com/ItzelOrtix/EsteticaAgendaFront)

## Qué hace

- **Bot de WhatsApp (Twilio):** conversa con la clienta, le pide su nombre, le muestra el menú de servicios, toma su teléfono y le manda un link personal para elegir fecha y hora. Al agendar, le confirma la cita por WhatsApp.
- **Recordatorios automáticos:** un job programado con `node-cron` corre todos los días, busca las citas del día siguiente y manda un recordatorio por WhatsApp. Si la clienta responde "sí", la cita queda confirmada; si responde "no", se cancela.
- **Agenda en tiempo real:** con Socket.IO, el panel del salón recibe al momento las citas nuevas y las cancelaciones.
- **Disponibilidad:** calcula los horarios libres según el horario del negocio, las citas existentes y los bloqueos de agenda (descansos, días cerrados).
- **Panel administrativo:** inicio de sesión con JWT, catálogo de servicios, cambio de estado de citas y aviso manual a la clienta.
- Zona horaria del negocio configurable.

## Stack

- Node.js y Express
- PostgreSQL (`pg`)
- Socket.IO
- Twilio WhatsApp API
- JWT y bcrypt para autenticación
- node-cron y date-fns-tz
- Docker, desplegado en Railway

## API

| Método | Ruta | Descripción |
|---|---|---|
| POST | `/auth/register`, `/auth/login` | Registro e inicio de sesión del panel |
| GET | `/auth/me` | Usuario autenticado |
| GET / POST / PATCH / DELETE | `/services` | Catálogo de servicios |
| GET | `/availability` | Horarios disponibles |
| POST / GET | `/appointments` | Crear y listar citas |
| GET | `/appointments/:id`, `/appointments/client/:client_id` | Detalle de una cita y citas de una clienta |
| PATCH | `/appointments/:id/status` | Cambiar el estado de una cita |
| POST | `/appointments/:id/notify-client` | Avisar a la clienta por WhatsApp |
| GET / POST / DELETE | `/blocks` | Bloqueos de agenda |
| POST | `/webhook` | Webhook de mensajes entrantes de WhatsApp |

## Base de datos

Tablas: `users`, `services`, `clients`, `appointments`, `schedule_blocks` y `business_hours`. El esquema está en `db/schema.sql`.

## Cómo correrlo

```bash
git clone https://github.com/ItzelOrtix/EsteticaAgendaBack.git
cd EsteticaAgendaBack
npm install
cp .env.example .env   # llena DATABASE_URL, JWT_SECRET y las credenciales de Twilio
npm run migrate
npm run dev
```

Variables principales: `DATABASE_URL`, `JWT_SECRET`, `TWILIO_ACCOUNT_SID`, `TWILIO_AUTH_TOKEN`, `TWILIO_WHATSAPP_NUMBER`, `FRONTEND_URL`, `BUSINESS_TIMEZONE` y `BUSINESS_NAME`.

## Autora

Itzel Ortiz ([@ItzelOrtix](https://github.com/ItzelOrtix)) · [LinkedIn](https://www.linkedin.com/in/itzel-ortiz-dev)

## Derechos de autor

© 2026 Itzel Ortiz. Todos los derechos reservados. El código está publicado para que puedas revisarlo como parte de mi portafolio. No está permitido copiarlo, redistribuirlo ni usarlo, total o parcialmente, sin mi autorización por escrito.
