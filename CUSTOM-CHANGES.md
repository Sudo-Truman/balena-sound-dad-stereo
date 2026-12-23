# Changes in this copy (dad's JVC stereo)

This repo is a copy of [balena-labs-projects/balena-sound](https://github.com/balena-labs-projects/balena-sound) with three small changes:

1. **AirPlay, Bluetooth and Spotify always restart.** Upstream uses `restart: on-failure`, so a service that exits cleanly at boot stays stopped. Here they use `restart: always` (`docker-compose.yml`).
2. **Optional startup output volume.** If the device variable `SOUND_OUTPUT_HW_VOLUME` is set (for example `100`), the audio service sets the hardware output to that percentage once PulseAudio starts (`core/audio/start.sh`). On the Pi 3 headphone jack, 100% is +4 dB. Leave the variable unset to keep upstream behaviour.
3. This file.

To pull in upstream updates later: add the upstream remote, merge `master`, and redeploy.
