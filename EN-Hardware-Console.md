[Deutsch](DE-Hardware-Konsole) · [English](EN-Hardware-Console) · [Wiki / Home](Home)

# Building a dedicated PY16 hardware console

PY16 is software, not a fixed hardware design. This proposal is a modular build without custom mains wiring. A Raspberry Pi or compatible Linux SBC is one possible platform, not a verified minimum requirement.

| Component | Purpose |
| --- | --- |
| SBC with matching power supply | Run Linux and PY16 |
| Boot media | OS, Python, cartridges and backups |
| HDMI display or TV | Output, preferably integer pixel scaling |
| USB/Bluetooth gamepad and keyboard | Play, function keys, maintenance |
| Enclosure and suitable cooling | Mechanical protection and thermal management |
| Audio output | HDMI or compatible audio device |

```mermaid
flowchart LR
    A[Gamepad and keyboard] --> B[SBC with Linux and PY16]
    C[Boot media] --> B
    D[Matching power supply] --> B
    B --> E[HDMI display]
    B --> F[Audio]
```

## Assembly and acceptance

1. Mount the board in a suitable enclosure, connect display and input devices, and connect the appropriate power supply last. Follow manufacturer guidance for power, cooling and connectors.
2. Follow the [Raspberry Pi installation](EN-Raspberry-Pi); play in the desktop session first. Test BIOS and F12.
3. Select a trusted boot cart. Check F11/fullscreen, controller mapping, audio and Mode 7 performance. Aim for stable 60 FPS without assuming it.
4. Configure autostart only after these tests. Back up boot media or configuration and games; test recovery and orderly shutdown. Do not remove power while the system is writing.

For a handheld, battery, charging, display, thermal and mechanical safety are separate engineering tasks. This guide specifies neither battery wiring nor a tested enclosure. For the first prototype, use certified standard components, not exposed mains or improvised lithium circuits.

[Official Pi setup](https://www.raspberrypi.com/documentation/computers/getting-started.html) · [Performance](EN-Debugging).
