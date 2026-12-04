# midictrl

Tiny utility service that provide some simple [MIDI](https://en.wikipedia.org/wiki/MIDI) device automation on my mac:

- Will switch from "FiiO Desk Setup" aggregate audio device running at 192kHz to "FiiO K11 R2R" USB audio device when the FaceTime app is open. FaceTime lags a terrible amount when running with high sample rate aggregate devices for some reason.
- When disconnected from the "FiiO Desk Setup" device set the volume of the "External Headphones" output to zero. When connected set it to 100%.

This fixes a random bug with FaceTime and protects my IEMs (and my ears) from the "External Headphone" being left on at 100% by accident.
