# Yuki

<p align="center">
  <img src="https://yukii-ai.vercel.app/og.png" alt="Yuki AI Companion preview" width="100%">
</p>

<p align="center">
  <strong>A character. A conversation. A little more presence.</strong>
</p>

<p align="center">
  An interactive AI companion with a real-time 3D avatar, voice conversations, and browser-based memory.
  All inside your browser.
</p>

<p align="center">
  <a href="https://yukii-ai.vercel.app/"><strong>Meet Yuki ↗</strong></a>
</p>

<p align="center">
  No installation. No account. No signup.
</p>

---

## About

Yuki is an AI companion built around a simple idea: conversations can feel more expressive when there's a character behind them.

Instead of presenting everything through a conventional chat window, Yuki combines conversational AI with a live 3D character. You can type messages, speak through voice mode, hear spoken responses, and see her express herself through an animated avatar.

She has her own visual presence, with natural breathing, expressions, and character movements.

Yuki also includes a browser-based memory system that keeps selected conversational context available between sessions.

The entire experience runs through a website. There is no desktop application to install and no account creation required.

**[Open Yuki](https://yukii-ai.vercel.app/)**

## Explore Yuki

The project has dedicated pages covering its features, implementation, and limitations.

| Page | What you'll find |
|---|---|
| [Home](https://yukii-ai.vercel.app/) | Meet Yuki and enter the application. |
| [Free](https://yukii-ai.vercel.app/free/) | What's included, application requirements, and what free access actually means. |
| [Memory](https://yukii-ai.vercel.app/memory/) | How conversation history and browser-based memory work. |
| [Voice](https://yukii-ai.vercel.app/voice/) | Speech recognition, Whisper fallback, voice generation, and microphone behavior. |
| [Avatar](https://yukii-ai.vercel.app/avatar/) | The VRM character, rendering technology, moods, and performance options. |
| [Privacy](https://yukii-ai.vercel.app/privacy/) | Data handling and the third-party services used by the application. |
| [Safety](https://yukii-ai.vercel.app/safety/) | What Yuki is, what she isn't, and the boundaries of an AI companion. |

---

## The Experience

### 01. An actual 3D character

Yuki is represented by a VRM character rendered in real time using Three.js and WebGL.

Rather than relying on a static portrait, the avatar gives the conversation a visual dimension.

The character includes:

- Natural breathing animations.
- Head and gaze movement.
- Facial expressions.
- Twelve distinct moods.
- Two character body options.
- A dedicated low-end performance profile.

The result is a character that can visually respond during a conversation instead of simply displaying messages.

Learn more: [Avatar Documentation](https://yukii-ai.vercel.app/avatar/)

### 02. Conversations through text

Text is the simplest way to interact with Yuki.

Open the application, type a message, and receive an AI-generated response. You can continue the conversation without needing to enable your microphone.

Yuki is designed as a conversational companion, not a search engine or a replacement for professional services.

### 03. Voice interaction

Yuki supports both incoming speech and spoken responses.

**Speech input**

- Browser speech recognition.
- An on-device Whisper fallback.
- Microphone access limited to voice mode.

**Speech output**

- Spoken responses through Fish Audio.
- Microphone behavior coordinated with speech playback.

The microphone closes while Yuki speaks, according to the supplied voice documentation.

Voice is an alternative to typing, not a requirement for using the application.

Learn more: [Voice Documentation](https://yukii-ai.vercel.app/voice/)

### 04. Memory that stays in your browser

Yuki includes a local memory system designed to preserve useful context across conversations.

The documented memory structure includes:

| Memory component | Behavior |
|---|---|
| Recent conversations | The latest 32 turns are retained word for word. |
| Older conversations | Condensed into notes. |
| Memory notes | Up to 2,200 characters. |
| Storage | Stored in your browser. |
| User access | Notes can be read and edited manually. |

This gives you visibility into the notes used for conversational continuity rather than treating memory as an entirely hidden feature.

**Important:** Browser-based memory does not automatically mean the entire application operates offline or that every conversation and voice request is processed locally. Check the [Privacy page](https://yukii-ai.vercel.app/privacy/) for the services involved in the experience.

Learn more: [Memory Documentation](https://yukii-ai.vercel.app/memory/)

---

## Feature Overview

| Feature | Details |
|---|---|
| Platform | Browser-based web application |
| Character | VRM 3D avatar |
| 3D engine | Three.js |
| Rendering | WebGL |
| Character moods | 12 |
| Character bodies | 2 |
| Performance | Dedicated low-end profile |
| Text conversations | Supported |
| Speech recognition | Browser speech recognition |
| Speech fallback | On-device Whisper |
| Voice generation | Fish Audio |
| Conversation memory | Browser-based |
| Recent history | 32 turns |
| Older context | Condensed editable notes |
| Installation | Not required |
| Account | Not required |

---

## Memory & Data

Memory and privacy are separate parts of the experience.

Yuki's documented memory system stores conversational notes in the user's browser. The notes can be inspected and edited manually.

The application also uses external services for parts of its functionality. The Privacy page documents those services and explains the associated data handling.

For a clearer understanding of how information is handled, read both pages:

- [Privacy & Data Handling](https://yukii-ai.vercel.app/privacy/)
- [How Memory Works](https://yukii-ai.vercel.app/memory/)

Do not assume that local memory means all application data, AI processing, or voice processing stays on the device.

---

## Designed for Different Devices

Yuki includes a low-end performance profile for devices with fewer resources.

The avatar is rendered through WebGL, with Three.js handling the 3D scene.

The experience is intended to run in a browser, without requiring a separate desktop installation.

Performance can still vary depending on the browser, graphics hardware, and device capabilities.

---

## Getting Started

Getting started doesn't require an installer or an account.

**1. Open the website**

Go to:

**[https://yukii-ai.vercel.app/](https://yukii-ai.vercel.app/)**

**2. Enter the experience**

Open Yuki in your browser.

**3. Start a conversation**

Type a message to begin. Voice mode is also available.

**4. Explore**

Take a look at the avatar, voice settings, character expressions, and memory system.

**5. Review your memory and privacy settings**

Read the [Memory](https://yukii-ai.vercel.app/memory/) and [Privacy](https://yukii-ai.vercel.app/privacy/) pages to understand how those features work.

---

## Important Boundaries

Yuki is an AI-generated character. She is not a real person.

Her responses are generated by AI and can be inaccurate, incomplete, or misleading.

Yuki is not:

- A real human being.
- A licensed therapist.
- A doctor or medical professional.
- A lawyer.
- An emergency service.

She can provide a conversational experience, but her responses should not replace qualified professional advice or real-world support.

Read the full [Safety Guidelines](https://yukii-ai.vercel.app/safety/).

---

## Frequently Asked Questions

### Do I need to install anything?

No. Yuki runs through your web browser.

### Do I need an account?

No account or signup is required according to the project description.

### Can I talk to Yuki instead of typing?

Yes. The application supports voice input and spoken responses.

### Does Yuki have a 3D avatar?

Yes. Her VRM character is rendered in real time using Three.js and WebGL.

### Does Yuki remember previous conversations?

Yuki has browser-based memory. The documented system retains the latest 32 turns word for word and summarizes older conversations into editable notes.

### Can I edit her memory?

Yes. The memory notes can be read and edited manually in the browser.

### Is everything processed locally?

No such conclusion should be drawn from local memory alone. The application also documents external services used for features such as voice. See the [Privacy page](https://yukii-ai.vercel.app/privacy/).

### Is Yuki a real person?

No. Yuki is an AI-generated character, not a human being.

---

## Transparency

Yuki is built around an AI character, but the distinction between an AI system and a real person matters.

The project has dedicated documentation for privacy, memory, voice, the avatar, and safety. These pages explain the experience in more detail than a feature list alone can.

| Topic | Documentation |
|---|---|
| Data handling | [Privacy](https://yukii-ai.vercel.app/privacy/) |
| Conversation memory | [Memory](https://yukii-ai.vercel.app/memory/) |
| Microphone and speech | [Voice](https://yukii-ai.vercel.app/voice/) |
| 3D character | [Avatar](https://yukii-ai.vercel.app/avatar/) |
| AI limitations | [Safety](https://yukii-ai.vercel.app/safety/) |
| Free access | [Free](https://yukii-ai.vercel.app/free/) |

---

## Repository Information

This repository serves as a public introduction and documentation hub for Yuki.

It contains information about the project and links to the live application and its documentation.

**The application source code is not publicly available in this repository.**

The live application is hosted separately:

<p align="center">
  <a href="https://yukii-ai.vercel.app/"><strong>yukii-ai.vercel.app ↗</strong></a>
</p>

---

<p align="center">
  <strong>Yuki</strong>
  <br>
  A little presence, right inside your browser.
  <br><br>
  <a href="https://yukii-ai.vercel.app/">Website</a>
  &nbsp; · &nbsp;
  <a href="https://yukii-ai.vercel.app/privacy/">Privacy</a>
  &nbsp; · &nbsp;
  <a href="https://yukii-ai.vercel.app/memory/">Memory</a>
  &nbsp; · &nbsp;
  <a href="https://yukii-ai.vercel.app/safety/">Safety</a>
</p>
