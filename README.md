# Audio Sync Room

A real-time browser audio sharing prototype: one device acts as a broadcaster, and other browsers join the room to listen via PeerJS/WebRTC.

## Features in the source

- Create or join a room using its ID or shared URL.
- Broadcast microphone input, a user-selected screen/tab audio source when supported, or a selected audio file.
- Listener playback and volume control, live visualizer and listener count.
- Progressive Web App configuration for supported browsers.

## Run locally

Install a supported Node.js LTS version with npm.

```sh
git clone https://github.com/sathvikn06/audio-sync-room.git
cd audio-sync-room
npm install
npm run dev
```

Open http://localhost:3000. For a second device, serve the app over HTTPS using a trusted environment. Microphone and screen capture require a secure browser context (HTTPS or localhost).

## Try a room

1. Open the host view and choose a microphone or file containing your own test audio.
2. Grant the browser capture permission if requested.
3. Copy the generated room link and open it on another browser.
4. Join the room, allow playback if prompted, and check whether the audio arrives.
5. Stop the broadcast and disconnect both clients.

For system/tab audio, select a browser-supported source and explicitly enable audio sharing in its capture dialog. Sharing all system audio is not supported on every OS or mobile browser. Avoid microphone feedback by using headphones.

## Technical overview

- [src/App.tsx](src/App.tsx): room state, capture, PeerJS media/data calls and playback.
- [vite.config.ts](vite.config.ts): Vite, React, Tailwind and PWA manifest configuration.
- PeerJS/WebRTC provides the transport; peer discovery and connectivity depend on network conditions and signaling availability.

## Known limitations and privacy

This is not a guaranteed sample-synchronized multi-speaker system. Network latency and playback buffering can differ by device; restrictive NAT/firewall settings may block connections. It is not a replacement for Android system audio routing or a Bluetooth/AUX splitter.

Treat room links as shareable access information. Do not broadcast private calls, notifications or third-party audio without permission. Use authorized test audio. A deployment needs its own access-control and network/security review.

## Build and validate

```sh
npm run lint
npm run build
npm run preview
```

These commands come from the repository's package scripts; end-to-end browser/device performance is not independently verified here. The original export referenced `GEMINI_API_KEY` in `.env.local`; the room capture and PeerJS interface inspected here do not require Gemini.

[Original Google AI Studio project](https://ai.studio/apps/9747c3da-3af6-4d24-b60f-2f6b883f02be).

<div align="center">
<img width="1200" height="475" alt="Original AI Studio banner" src="https://ai.google.dev/static/site-assets/images/share-ais-513315318.png" />
</div>
