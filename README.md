# TomodachiLive-Ryujinx

Rio-owned emulator integration fork/repository for TomodachiLive.

## Purpose

This repository is the dedicated emulator-side workspace for TomodachiLive remote-control experiments. It exists so TomodachiLive can keep product/server/client code separate from emulator patches while still tracking the integration as a first-class project component.

## Policy

- Prefer clean, purpose-built integration for TomodachiLive over accidental OS-level input hacks.
- Use lawful, license-compatible source only.
- Do not import code from repositories that are unavailable because of DMCA restrictions unless Rio provides a lawful source and license basis.
- Keep all TomodachiLive-specific changes isolated behind explicit bridge/input provider boundaries.

## Target integration shape

```txt
TomodachiLive clients
  -> Auth.js + Convex durable state
  -> Cloudflare Tunnel HTTPS/WSS
  -> TomodachiLive local gateway
  -> C# Windows host bridge
  -> localhost/named-pipe IPC
  -> emulator-side BridgeGamepadDriver / BridgeTouchProvider
```

## Planned patches

1. Add an IPC-backed gamepad input provider.
2. Add an IPC-backed touch input path if Tomodachi Life requires touch for day-one play.
3. Keep normal local controller support intact.
4. Add build documentation for the exact pinned upstream source.
5. Add minimal tests or harnesses for bridge protocol parsing where the emulator codebase allows it.

## Linked project

Main app repository: https://github.com/AnganSamadder/TomodachiLive
