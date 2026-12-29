<p align="center">
  <img src="assets/logo.png" alt="ConnectYourGPT logo" width="96" height="96">
</p>

<h1 align="center">ConnectYourGPT: hosted WhatsApp MCP server for Claude and ChatGPT, nothing to install</h1>

<p align="center">
  Your AI sends and schedules WhatsApp messages from <b>your own number</b>, to people and groups, posts statuses and keeps your follow-ups.<br>
  With Claude, turn on the chat archive and it reads, searches and sums up your chats too.<br>
  <b>Remote MCP server with your own number: no Node, no Docker, no API key.</b>
</p>

<p align="center">
  <a href="https://connectyourgpt.com/en?utm_source=github&utm_medium=readme">Website</a> ·
  <a href="https://connectyourgpt.com/registro?utm_source=github&utm_medium=readme">Try it free for 3 days</a> ·
  <a href="https://connectyourgpt.com/en/connector?utm_source=github&utm_medium=readme">Connector docs</a> ·
  <a href="#en-español">Español</a>
</p>

---

```
https://api.connectyourgpt.com/mcp
```

| | |
|---|---|
| **Transport** | Streamable HTTP (remote, hosted) |
| **Auth** | OAuth with dynamic client registration |
| **Works with** | Claude (Free, Pro, Max, Ultra, Team, Enterprise; web, desktop and, once connected, mobile and Claude Code) and ChatGPT Plus and Pro (web) |
| **Tools** | 24, plus 4 chat-archive tools for Claude |
| **WhatsApp connection** | Your own number, linked as a device (like WhatsApp Web) |
| **Registry** | [`com.connectyourgpt/whatsapp`](https://registry.modelcontextprotocol.io/v0.1/servers?search=com.connectyourgpt/whatsapp&version=latest) in the official MCP Registry ([`server.json`](server.json)) |
| **Price** | 249 MXN/month for the first number, 179 MXN for each additional one; free trial, no card |

## What your AI can do on WhatsApp

- **Send and schedule** from your own number: text, a photo or a PDF, a location or a contact card, to a person or to a group you are in; schedule messages to a person up to 30 days ahead. It shows you the recipient, the text and the number it goes out from, and waits for your yes before sending.
- **Track delivery**: each message to a person shows whether it was sent, delivered or read.
- **Fix what it sent**: correct a text message or delete it for everyone; cancel a queued or scheduled one.
- **Post WhatsApp statuses** and remove them.
- **Manage your groups**: create, add or remove people, admins, name, description, settings, photo and invite link.
- **Keep your follow-ups**: contacts, dated notes, a stage for each client and when to write to them again — "Who should I write to today?" — with a morning reminder on your own WhatsApp.
- **Block, mute and pin**; up to 5 WhatsApp numbers on one account.
- **Read your chats (Claude, optional)**: turn on the chat archive for a number and Claude lists, searches and reads its chats when you ask, catches you up and tells you what voice notes in Spanish say.

Examples you can paste:

> Text Ana that the appointment is tomorrow at 10.
>
> Tomorrow at 9, remind Ana that I'm expecting her at the clinic.
>
> Tell the North Site group that we start at 8 tomorrow.
>
> Summarize what people wrote to me today and tell me who to answer first. *(Claude, with the chat archive on)*

## Get started (about 5 minutes)

1. **Create your account and link your WhatsApp** at [connectyourgpt.com](https://connectyourgpt.com/registro?utm_source=github&utm_medium=readme): scan the dashboard's QR code from WhatsApp → *Linked devices* → *Link a device*, or type an 8-character code on the same phone.
2. **Add the connector to your AI** with the address `https://api.connectyourgpt.com/mcp`:
   - **Claude** — [open the form already filled in](https://claude.ai/customize/connectors?modal=add-custom-connector&connectorName=ConnectYourGPT&connectorUrl=https%3A%2F%2Fapi.connectyourgpt.com%2Fmcp), or go to *Customize → Connectors → + Add → Add custom connector*. On Team and Enterprise, an organization admin adds it first. The free plan allows one custom connector. [Step-by-step guide](https://connectyourgpt.com/en/claude?utm_source=github&utm_medium=readme).
   - **ChatGPT Plus or Pro** (web) — add it as a custom MCP server with OAuth. [Step-by-step guide](https://connectyourgpt.com/en/chatgpt?utm_source=github&utm_medium=readme).
3. **Sign in, review the permissions and click Allow.** Then ask for your first message.

**Watch it in 2 minutes:** [How to connect Claude to WhatsApp](https://www.youtube.com/watch?v=4U4DWP9il2M) · [How to connect ChatGPT to WhatsApp](https://www.youtube.com/watch?v=4egpG2JlSsk) (send and schedule from your own number).

**More short videos (a minute and a half each):** [Can ChatGPT or Claude send WhatsApp messages?](https://www.youtube.com/watch?v=cx_P2jl6UsI) · [How to schedule WhatsApp messages with ChatGPT or Claude](https://www.youtube.com/watch?v=QGsV6LcRHHM).

Tested end to end on Claude and on ChatGPT Plus and Pro (last time on ChatGPT: Pro, December 29, 2026); not yet from the ChatGPT mobile app. OpenAI's help page only documents custom MCP servers for its business plans, so that could change. In Claude Code, the connector you added on claude.ai shows up on its own when you sign in with your Claude subscription. Other MCP clients (Cursor, your own agent) can't connect: the server only accepts sign-ins from Claude and ChatGPT.

## Guides

- [Hosted WhatsApp MCP server: what it needs, and how it compares with a self-hosted server and Meta's official API](https://connectyourgpt.com/en/whatsapp-mcp-server?utm_source=github&utm_medium=readme)
- [Can ChatGPT or Claude send WhatsApp messages?](https://connectyourgpt.com/en/can-chatgpt-send-whatsapp-messages?utm_source=github&utm_medium=readme)
- [How to schedule WhatsApp messages with ChatGPT or Claude](https://connectyourgpt.com/en/schedule-whatsapp-messages-with-chatgpt?utm_source=github&utm_medium=readme)

## Tools

Anything that goes out to other people (a message, a status, a change in a group) is always two steps: **prepare**, then **confirm** after your yes.

| Tool | What it does |
|---|---|
| `get_status` | Account status: the sending number, whether it is linked, subscription, limits and today's usage |
| `list_lines` | The WhatsApp numbers on the account and which one is the default |
| `search_contacts` | Find contacts by name or by part of the number |
| `get_contact` | A contact's card: tags, notes, stage, follow-up date and the last messages sent to them |
| `create_contact` | Add a contact |
| `update_contact` | Edit name, tags, notes, stage and follow-up |
| `add_contact_note` | Add a short dated note to a contact |
| `delete_contact_note` | Delete a dated note |
| `list_follow_ups` | "Who should I write to?" from stages and follow-up dates |
| `set_contact_stages` | Rename, add or remove the account's stages |
| `search_groups` | Find the groups you are in and how many people a message reaches |
| `prepare_message` | Step 1: draft a message (text, photo, PDF, location or contact card), now or scheduled |
| `send_message` | Step 2: send or schedule the prepared message |
| `list_sent_messages` | What was sent, with its status (sent, delivered, read…) |
| `cancel_message` | Cancel a queued or scheduled message |
| `prepare_change` | Step 1: correct or delete for everyone, block or unblock, manage groups |
| `confirm_change` | Step 2: apply the prepared change |
| `mute_or_pin` | Mute or pin a contact or a group |
| `get_group_link` | A group's invite link (groups you admin) |
| `list_blocked` | The numbers you blocked |
| `prepare_status` | Step 1: draft a WhatsApp status (text or photo) |
| `publish_status` | Step 2: post the prepared status |
| `list_statuses` | Statuses posted and their state |
| `delete_status` | Remove a posted status for everyone |
| `list_chats` | *Chat archive, Claude only:* archived chats |
| `search_chats` | *Chat archive, Claude only:* search archived chats |
| `read_chat` | *Chat archive, Claude only:* read an archived chat |
| `get_media` | *Chat archive, Claude only:* get an archived photo, voice note or file |

Every tool carries its title and `readOnlyHint` / `destructiveHint` annotations. Full details, permissions (`whatsapp.send`, `whatsapp.status`, `contacts.read`, `contacts.write`) and what is stored: [connector documentation](https://connectyourgpt.com/en/connector?utm_source=github&utm_medium=readme).

## Built to protect your number

WhatsApp blocks numbers that send in bulk, so ConnectYourGPT is for writing to people who already know you — clients, patients, colleagues — not for campaigns. Limits apply to every account and cannot be bypassed: 40 messages an hour and up to 400 a day (50 in the first 72 hours), 15 new people a day (5 in the first 72 hours), the same text to at most 5 people or groups in 24 hours, and 8–20 seconds between sends.

## Pricing

- **249 MXN a month** for the first WhatsApp number, **179 MXN** for each additional one (up to 5), in Mexican pesos, with Mercado Pago — card or Mercado Pago balance. From outside Mexico, your bank converts it.
- **Free trial:** 3 days or 20 messages, whichever comes first, no card needed.
- Cancel anytime from the dashboard. [Pricing details](https://connectyourgpt.com/en/pricing?utm_source=github&utm_medium=readme).

## Good to know

- **Unofficial connection.** Your WhatsApp is linked as a device on your own account, like WhatsApp Web. It is **not** the official WhatsApp Business API, and ConnectYourGPT is independent: not affiliated with Meta, WhatsApp, OpenAI or Anthropic.
- **The chat archive is optional** and off by default. It links one more device to your number, which may make a block by WhatsApp more likely; the dashboard explains this before you turn it on, and you can turn it off or delete it anytime. Only Claude reads archived chats; ChatGPT sends but does not see them.
- **Privacy:** what is stored and for how long, in the [connector documentation](https://connectyourgpt.com/en/connector?utm_source=github&utm_medium=readme) and the [privacy notice](https://connectyourgpt.com/en/privacy?utm_source=github&utm_medium=readme).
- **This repository** holds the public listing (this README and the registry [`server.json`](server.json)). The server is hosted by ConnectYourGPT; there is no code to run.
- **Support:** [soporte@connectyourgpt.com](mailto:soporte@connectyourgpt.com) · [FAQ](https://connectyourgpt.com/en/faq?utm_source=github&utm_medium=readme)

---

## En español

**ConnectYourGPT es un servidor MCP de WhatsApp sin instalar nada: conecta Claude o ChatGPT (Plus o Pro) a tu WhatsApp.** Tu IA envía y programa mensajes desde **tu propio número**, a personas y a tus grupos, publica estados y lleva tus seguimientos, siempre con tu sí. Con Claude, si enciendes el archivo de chats, también lee, busca y resume tus chats y te dice qué dicen las notas de voz en español. Está alojado: pegas una dirección en tu IA y entras con tu cuenta.

**Cómo se conecta**

1. Crea tu cuenta en [connectyourgpt.com](https://connectyourgpt.com/registro?utm_source=github&utm_medium=readme) y vincula tu WhatsApp como en WhatsApp Web (con el código QR o con un código de 8 caracteres en el mismo celular).
2. Añade el conector a tu IA con la dirección `https://api.connectyourgpt.com/mcp`:
   - **Claude:** *Personalización → Conectores → + Añadir → Añadir conector personalizado* ([guía paso a paso](https://connectyourgpt.com/claude?utm_source=github&utm_medium=readme)). Funciona en todos los planes, también el gratuito (admite un conector personalizado).
   - **ChatGPT Plus o Pro**, en la web: como servidor MCP personalizado ([guía paso a paso](https://connectyourgpt.com/chatgpt?utm_source=github&utm_medium=readme)).
3. Entra con tu cuenta, revisa los permisos y pulsa *Permitir*. Después pídele, por ejemplo: «Escríbele a Ana que la cita es mañana a las 10».

**Míralo en 2 minutos:** [Cómo conectar ChatGPT a tu WhatsApp](https://www.youtube.com/watch?v=MRwgRYBsbBE) · [Cómo conectar Claude a tu WhatsApp](https://www.youtube.com/watch?v=eMuxq3qf__o) (enviar y programar mensajes desde tu número).

**Más vídeos cortos (minuto y medio cada uno):** [¿Puede ChatGPT o Claude mandar mensajes de WhatsApp?](https://www.youtube.com/watch?v=nR7dotM8aPE) · [Cómo programar mensajes de WhatsApp con ChatGPT o Claude](https://www.youtube.com/watch?v=6LY4Cwrve5s).

**Qué hace:** envía texto, fotos, PDF, ubicaciones y tarjetas de contacto, y programa mensajes a una persona hasta 30 días antes; escribe en tus grupos y los gestiona; publica y quita estados; corrige o borra para todos lo que envió; lleva tus contactos con notas con fecha, etapas y a quién escribir hoy, con un recordatorio en tu WhatsApp la mañana de los días en que toca; bloquea, silencia y fija; hasta 5 números en una cuenta. Con Claude y el archivo de chats encendido, lee tus chats y te pone al día.

**Guías:** [servidor MCP de WhatsApp sin instalar nada](https://connectyourgpt.com/servidor-mcp-whatsapp?utm_source=github&utm_medium=readme) · [¿puede ChatGPT o Claude mandar mensajes de WhatsApp?](https://connectyourgpt.com/puede-chatgpt-mandar-whatsapp?utm_source=github&utm_medium=readme) · [cómo programar mensajes con ChatGPT o Claude](https://connectyourgpt.com/programar-mensajes-whatsapp-con-chatgpt?utm_source=github&utm_medium=readme)

**Precio:** 249 MXN al mes el primer número y 179 MXN cada uno más, con Mercado Pago. **Prueba gratis de 3 días o 20 mensajes, sin tarjeta.** Cancelas cuando quieras. [Precio](https://connectyourgpt.com/precio?utm_source=github&utm_medium=readme).

**Qué debes saber:** es una conexión no oficial (un dispositivo vinculado a tu propia cuenta, no la API oficial de WhatsApp Business), sin relación con Meta, WhatsApp, OpenAI ni Anthropic. No sirve para campañas ni envíos masivos: tiene topes que protegen tu número y no se pueden saltar. Lo que se guarda y cuánto tiempo, en la [documentación del conector](https://connectyourgpt.com/conector?utm_source=github&utm_medium=readme) y el [aviso de privacidad](https://connectyourgpt.com/privacidad?utm_source=github&utm_medium=readme).

**Soporte:** [soporte@connectyourgpt.com](mailto:soporte@connectyourgpt.com) · [Preguntas frecuentes](https://connectyourgpt.com/preguntas?utm_source=github&utm_medium=readme)

---

<p align="center">ConnectYourGPT is a product of Nqual5 (Mexico).</p>
