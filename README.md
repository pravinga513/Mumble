<!-- portfolio
title: Mumble | Real-Time Video Calling & Chat
category: Web application
badge: ?? Video Rooms with Live Chat
summary: A browser-based video calling and chat room app built with Agora RTC and Agora RTM, based on Mumble2 by Dennis Ivy, with room codes, a live participant list, in-room chat and screen sharing.
tags: JavaScript, Agora RTC, Agora RTM, WebRTC
link: https://github.com/pravinga513/Mumble
linktext: View on GitHub
-->
# Mumble2 — Real-Time Video Calling & Chat

A browser-based real-time video calling and chat room app built with Agora RTC and Agora RTM. Users create or join a room from a lobby, join a video stream, chat with everyone in the room, share their screen and manage their camera and microphone.

[GitHub Repository](https://github.com/pravinga513/Mumble) · [Upstream Project](https://github.com/divanov11/mumble2)

> **Attribution:** This repository is based on **Mumble2** by Dennis Ivy ([@divanov11](https://github.com/divanov11)). Original repository: [divanov11/mumble2](https://github.com/divanov11/mumble2). This is the `Mumble` copy of that project.

## Application Preview

![Mumble2 video room preview](images/preview.png)

## Overview

The app is a static front end with two pages:

- `lobby.html` collects a display name and an optional room code. If the room field is left blank, the lobby generates a random 4-digit code; the display name is saved in `sessionStorage` and the browser navigates to `room.html?room=<code>`.
- `room.html` joins the Agora RTC audio/video room and the Agora RTM messaging channel matching that room code. It displays the participant list, video tiles, a chat panel and call controls.

There is no custom backend in the repository — Agora's RTC and RTM SDKs handle media and messaging directly from the browser.

## Features

- **Create or join a room** — enter a display name and a room code; leave the code empty to get a random 4-digit room.
- **Video calling** — click **Join Stream** to publish microphone and camera tracks (camera encoder configured for 640×480 up to 1920×1080) and subscribe to remote users' video and audio.
- **Flexible video layout** — local and remote streams appear as tiles; click a tile to expand it into the main display frame and click the frame to return to the grid.
- **Live participant list** — the Participants panel shows the member count and names using Agora RTM user attributes, updating when people join or leave.
- **Real-time room chat** — send and receive messages in the room via Agora RTM channel messaging. The chat includes bot notices for room welcomes, joins and leaves.
- **Call controls** — toggle camera, toggle microphone, switch to screen sharing and back to camera, and leave the stream.
- **Session continuity** — display name and a generated user id are stored in `sessionStorage`; the room code travels in the URL query string.
- **No build step** — plain HTML, CSS and JavaScript; the Agora RTC and RTM SDK files are vendored in `js/`.

## Tech Stack

| Area | Technology |
|---|---|
| Markup | HTML5 |
| Styling | CSS3 (`styles/main.css`, `styles/lobby.css`, `styles/room.css`) |
| Logic | Vanilla JavaScript |
| Video & audio | Agora RTC SDK `4.11.0` (`js/AgoraRTC_N-4.11.0.js`) |
| Chat & presence | Agora RTM SDK `1.4.4` (`js/agora-rtm-sdk-1.4.4.js`) |
| Browser storage | `sessionStorage` for display name, uid and room flow |
| Hosting | Any static host served over HTTPS (or localhost for development) |

## How It Works

```text
Lobby (lobby.html + js/lobby.js)
  │  display name + room code (random 4-digit code if blank)
  │  sessionStorage.display_name / sessionStorage.uid
  ▼
Room (room.html?room=<code>)
  ├── Agora RTM  ──► channel = room code
  │                 member list, join/leave notices, chat messages
  └── Agora RTC  ──► join APP_ID + roomId + uid
                    publish local mic/camera (or screen)
                    subscribe to remote users' video/audio
```

1. On the lobby page, the form requires a display name; the room name is optional.
2. Submitting stores the name in `sessionStorage`, generates a 4-digit invite code if needed and loads `room.html?room=<code>`.
3. The room initialises the RTM client, joins the channel, registers the user's display name and listens for joins/leaves/messages.
4. The RTC client joins the same room code; clicking **Join Stream** creates local microphone/camera tracks, publishes them and subscribes to remote users as they appear.
5. Controls toggle local tracks, share the screen (pausing the camera track) and leave the call.
6. Leaving the page logs out of the RTM channel and client.

## Project Structure

```text
Mumble/
├── lobby.html                  # Display name and room code form
├── room.html                   # Video call, participants, chat and controls
├── styles/
│   ├── main.css                # Shared layout and navigation
│   ├── lobby.css               # Lobby screen styling
│   └── room.css                # Room, video grid and chat styling
├── js/
│   ├── lobby.js                # Lobby form submit and sessionStorage setup
│   ├── room.js                 # Participants/chat panels and video expand logic
│   ├── room_rtc.js             # Agora RTC join, publish, subscribe and call controls
│   ├── room_rtm.js             # RTM channel, member list and chat messaging
│   ├── AgoraRTC_N-4.11.0.js    # Vendored Agora RTC SDK
│   └── agora-rtm-sdk-1.4.4.js  # Vendored Agora RTM SDK
├── images/                     # Logos, icons and preview images
├── Starter Template/           # Starter HTML/CSS/JS files used for the tutorial
└── README.md
```

> The `Starter Template/` folder contains the starting template version of the lobby and room pages. The working app is in `lobby.html`, `room.html`, `styles/` and `js/`.

## Getting Started

### Prerequisites

- A modern browser with camera/microphone and WebRTC support
- A free [Agora](https://www.agora.io/) account and a project **App ID**
- A local HTTPS server or `localhost` (browsers require a secure context for camera and microphone access)

### Run locally

```bash
git clone https://github.com/pravinga513/Mumble.git
cd Mumble
```

Serve the folder over localhost/HTTPS, for example:

```bash
npx serve .
```

Then open `lobby.html` (or `lobby.html` on your local server URL) in the browser.

### Configure Agora

Open `js/room_rtc.js` and replace the bundled default App ID with your own Agora App ID:

```javascript
const APP_ID = "YOUR-AGORA-APP-ID"
```

- If your Agora project uses **temp tokens** (or app certificate) for authentication, generate a temporary token for the channel and set the `token` variable in `js/room_rtc.js` instead of leaving it `null`.
- The RTM client uses the same App ID and token variables, so both RTC and RTM features should be enabled for the Agora project.
- To test, open `lobby.html` in two browser windows or on two devices, enter the same room code, click **Join Stream** in both, allow camera/microphone access and use the chat and call buttons.

> **Security:** Replace the default App ID in the repository with your own for deployments, and never commit production certificates, long-lived tokens or secrets. Use temporary tokens with short expiry where token authentication is required.

## Notes

- This is an academic/tutorial video-calling demo. It does not include user accounts, recording, moderation, persistent chat history or a custom application server.
- Screen sharing needs browser permission and behaves best on desktop browsers.
- The upstream `mumble2.dev` link in older project notes belonged to the original author's deployment; configure your own static host to publish this copy.

## Credits & License

- **Original project:** Mumble2 by Dennis Ivy ([@divanov11](https://github.com/divanov11)) — [Original repository](https://github.com/divanov11/mumble2)
- **Media & messaging:** [Agora RTC](https://docs.agora.io/en/video-calling/overview/product-overview) and [Agora RTM](https://docs.agora.io/en/signaling/overview/product-overview)
- No license file is included with this repository copy; review the upstream repository's terms and keep attribution to the original author.

---

*Mumble2 — real-time video rooms with live chat, presence and screen sharing.*
