# Real-Time Chat Application (Django Channels & WebSockets)

A Django-based real-time chat application developed to understand and implement WebSockets and asynchronous communication using Django Channels and Daphne. This project focuses on establishing persistent bidirectional connections between the client and server, broadcasting messages across channel groups, and building a responsive chat interface.

The primary goal of this project was to gain hands-on experience with transitioning from traditional HTTP request-response cycles (WSGI) to real-time, event-driven communication (ASGI) within a Django environment.

---

# Project Overview

This application demonstrates a live group chat room (`test`) where multiple connected clients can send and receive messages instantaneously without page reloads:

* **Real-Time Messaging:** Instant message delivery across all connected browser sessions using WebSockets (`ws://`).
* **Client Differentiation:** Each browser session generates a unique client identifier (`crypto.randomUUID()`) to distinguish between sent messages (right-aligned) and received messages (left-aligned).
* **Channel Layer Broadcasting:** Utilizes Django Channels' `InMemoryChannelLayer` to group active WebSocket connections and broadcast incoming messages to every participant in the room.

---

# Screenshots

## Chat Lobby

![Chat Lobby](screenshots/chat-lobby.png)

## Real-Time Messaging (Multi-Client View)

![Real-Time Messaging](screenshots/multi-client-chat.png)

---

# Features

## WebSockets & Real-Time Communication

* Persistent full-duplex WebSocket connection (`ws/socket-server/`)
* Automatic connection acceptance and group registration via `ChatConsumer`
* Real-time message broadcasting using `channel_layer.group_send`
* JSON payload serialization and deserialization between client and server

## Frontend & User Experience

* Dark-mode chat interface built with Bootstrap 5 and Bootstrap Icons
* Dynamic message alignment (`my-message` vs. `other-message`) using client-side UUIDs
* XSS-safe message rendering via `textContent` DOM manipulation
* Auto-scrolling message container on new message arrival
* Micro-responsive design optimized for screens down to 170px width

---

## Project Structure

```text
webSockets/
│
├── chat/                          # Real-time chat application
│   ├── migrations/
│   ├── templates/
│   │   └── chat/
│   │       └── lobby.html         # Chat UI and WebSocket client script
│   ├── admin.py
│   ├── apps.py
│   ├── consumers.py               # WebSocketConsumer handling connections & events
│   ├── models.py
│   ├── routing.py                 # WebSocket URL routing
│   ├── tests.py
│   ├── urls.py                    # HTTP URL routing
│   └── views.py                   # Renders the chat lobby view
│
├── webSockets/                    # Project configuration
│   ├── asgi.py                    # ASGI config with ProtocolTypeRouter & AuthMiddlewareStack
│   ├── settings.py                # Installed apps (daphne, channels) & CHANNEL_LAYERS
│   ├── urls.py                    # Root HTTP URL configuration
│   └── wsgi.py
│
├── manage.py                      # Django management script
└── db.sqlite3                     # SQLite database (development)
```

# Applications

## Chat

The `chat` application handles both the HTTP view rendering the chat lobby and the WebSocket consumer managing real-time messaging.

Responsibilities include:

* Rendering the chat lobby interface (`views.py` & `lobby.html`)
* Routing WebSocket handshake requests (`routing.py`)
* Managing WebSocket lifecycle events (`connect`, `receive`) and group broadcasts (`consumers.py`)

---

# Architecture & WebSocket Flow

## ASGI Protocol Routing

Unlike standard Django projects that rely solely on WSGI for HTTP requests, this project configures `ProtocolTypeRouter` in `asgi.py` to inspect incoming connection types and route them appropriately:

```text
Incoming Connection
        │
        ├── HTTP Request ──────► Django ASGI Application (views.py)
        │
        └── WebSocket Request ─► AuthMiddlewareStack ─► URLRouter ─► ChatConsumer
```

## Real-Time Message Flow

```text
Client Browser (lobby.html)
      │  1. Sends JSON { message, sender_id } via WebSocket
      ▼
ChatConsumer.receive()
      │  2. Triggers group_send() to 'test' room group
      ▼
InMemoryChannelLayer
      │  3. Dispatches 'chat_message' event to all group channels
      ▼
ChatConsumer.chat_message()
      │  4. Sends JSON { type: 'chat', message, sender_id } to each client
      ▼
All Connected Browsers
         5. Parses JSON, checks sender_id === clientId, renders bubble
```

---

# Django & Channels Concepts Implemented

This project was built as a learning exercise to understand several core real-time web development concepts, including:

* ASGI vs. WSGI server architecture (`daphne` & `channels`)
* `ProtocolTypeRouter`, `URLRouter`, and `AuthMiddlewareStack`
* Synchronous WebSocket Consumers (`WebsocketConsumer`)
* Bridging async channel layer methods inside sync consumers using `asgiref.sync.async_to_sync`
* Channel Layers and Group Broadcasting (`group_add`, `group_send`)
* Browser WebSocket API (`new WebSocket()`, `onmessage`, `send()`)
* Client-side UUID generation and XSS prevention

---

# Technologies Used

* Python
* Django (5.2)
* Django Channels
* Daphne (ASGI Server)
* HTML5 & CSS3
* Bootstrap 5 & Bootstrap Icons
* JavaScript (WebSocket API)
* SQLite

---

# Installation

## Clone the repository

```bash
git clone https://github.com/GayathriG5787/webSockets.git
```

## Navigate to the project directory

```bash
cd webSockets
```

## Create a virtual environment

```bash
python -m venv .venv
```

## Activate the virtual environment

### Windows

```bash
.venv\Scripts\activate
```

### Linux/macOS

```bash
source .venv/bin/activate
```

## Install dependencies

```bash
pip install -r requirements.txt 
```

## Apply migrations

```bash
python manage.py migrate
```

## Run the ASGI development server

```bash
python manage.py runserver
```

*(With `daphne` configured at the top of `INSTALLED_APPS`, `runserver` automatically starts the ASGI server capable of handling both HTTP and WebSocket connections.)*

Open the application in two or more browser tabs to test real-time messaging:

```text
http://127.0.0.1:8000/
```

---

# Learning Outcomes

Through this project, I gained practical experience with:

* Configuring Django to support asynchronous protocols using ASGI and Daphne
* Setting up WebSocket URL routing separately from standard HTTP URL routing
* Writing `WebsocketConsumer` classes to accept connections and handle incoming frames
* Using Django Channels' `InMemoryChannelLayer` to broadcast messages across multiple clients in a group
* Converting asynchronous channel layer calls for use in synchronous consumers with `async_to_sync`
* Managing WebSocket events on the frontend with vanilla JavaScript
* Preventing Cross-Site Scripting (XSS) vulnerabilities when dynamically rendering user-submitted chat messages

---

# Author

**Gayathri G**

Full Stack Developer

GitHub: https://github.com/GayathriG5787

LinkedIn: https://www.linkedin.com/in/gayathri-g-146442252