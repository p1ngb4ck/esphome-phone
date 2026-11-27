# esphome-phone

## Purpose
`sip_phone`: a SIP phone for ESPHome. Registers with a SIP server (PBX, home router, provider), makes and takes calls
with Opus, G.722, PCMA and PCMU, sends DTMF and SIP messages, has contacts, mute, do-not-disturb and auto answer.
Sound comes from a resampler microphone and goes to any ESPHome speaker.

## How it works
- `sip_phone` registers the `account` with the SIP server and runs calls in its own call task (SIP, RTP).
- The call's sound comes from a `resampler` microphone (esphome-audio; 16 kHz, ideally with echo cancellation) and
  goes to any ESPHome `speaker`; the codecs are offered in the `codecs` order.
- It follows the active network interface of `network` (esphome-network).
- Triggers, actions, API actions, text sensors and an event entity expose every state to automations, Home Assistant
  and on-device UIs.

## Quick start
Chips: ESP32, ESP32-S2, ESP32-S3
Needs: [esphome-audio](https://github.com/p1ngb4ck/esphome-audio),
[esphome-network](https://github.com/p1ngb4ck/esphome-network),
[esphome-esp32-platform](https://github.com/p1ngb4ck/esphome-esp32-platform)
```yaml
external_components:
  - source: github://p1ngb4ck/esphome-phone@main
    components: [sip_phone]
  - {source: github://p1ngb4ck/esphome-audio@main, components: [audio, resampler, speaker, i2s_audio]}
  - {source: github://p1ngb4ck/esphome-network@main, components: [network, wifi]}
  - {source: github://p1ngb4ck/esphome-esp32-platform@main, components: [esp32]}
wifi:
i2s_audio: {i2s_lrclk_pin: GPIO4, i2s_bclk_pin: GPIO5}
microphone:
  - {platform: i2s_audio, id: board_mic, i2s_din_pin: GPIO13, adc_type: external}
  - {platform: resampler, id: call_mic, sample_rate: 16000, microphone: [{microphone: board_mic}]}
speaker:
  - {platform: i2s_audio, id: board_speaker, i2s_dout_pin: GPIO14, dac_type: external}
sip_phone:
  microphone: call_mic
  speaker: board_speaker
  codecs: [g722, pcma, pcmu]
  account:
    server: pbx.local
    username: "100"
    password: change-me
```

Use your board's pins. `opus` is left out: its encoder (audio `opus_voice`) is not in esphome-audio yet. On an
ESP32-P4, WiFi needs `esp32_hosted` (esphome-network).

## Main options

| Option | What it does | Default |
|---|---|---|
| [`microphone`](CONFIGURATION.md#sip_phone) | a `resampler` microphone | required |
| [`speaker`](CONFIGURATION.md#sip_phone) | the call's sound output | required |
| [`account`](CONFIGURATION.md#account) | `server`, `username`, `password`, ...; also settable at runtime | - |
| [`codecs`](CONFIGURATION.md#sip_phone) | offered in this order | `[opus, g722, pcma, pcmu]` |
| [`sip_port` / `rtp_port`](CONFIGURATION.md#sip_phone) | local ports | `5060` / `40000` |
| [`ring_timeout`](CONFIGURATION.md#sip_phone) | an unanswered call ends (missed) | `60s` |
| [`contacts`](CONFIGURATION.md#sip_phone) | up to 24 `name` / `uri` | `[]` |
| [`on_incoming_call` ...](CONFIGURATION.md#triggers) | triggers for registration, calls, DTMF, messages | - |
| [`sip_phone.call` ...](CONFIGURATION.md#actions) | call, answer, hangup, DTMF, message, mute, DND | - |

## Catalog
- Component `sip_phone`:
  [folder](https://github.com/p1ngb4ck/esphome-phone/tree/main/esphome/components/sip_phone),
  [options](CONFIGURATION.md#sip_phone), [account](CONFIGURATION.md#account), [triggers](CONFIGURATION.md#triggers),
  [actions](CONFIGURATION.md#actions), [API actions](CONFIGURATION.md#api-actions-home-assistant),
  [entities](CONFIGURATION.md#entities).
- Branches: [main](https://github.com/p1ngb4ck/esphome-phone/tree/main),
  [pr/sip-phone](https://github.com/p1ngb4ck/esphome-phone/tree/pr/sip-phone).
- Needed repos: [esphome-audio](https://github.com/p1ngb4ck/esphome-audio) (`audio`, `resampler`, `speaker`,
  `i2s_audio`), [esphome-network](https://github.com/p1ngb4ck/esphome-network) (`network`, `wifi`),
  [esphome-esp32-platform](https://github.com/p1ngb4ck/esphome-esp32-platform) (`esp32`).
- All topics together: `github://p1ngb4ck/esphome@dev`.

---

# Detailed version

`sip_phone`: a SIP phone for ESPHome. Registers with a SIP server (a PBX, a home router, a provider), makes and takes
calls with Opus, G.722, PCMA and PCMU, sends DTMF and SIP messages, has contacts, mute, do-not-disturb and auto
answer. Sound comes from a resampler microphone (with echo cancellation, esphome-audio) and goes to any ESPHome
speaker; every state is available to automations, Home Assistant and on-device UIs.

## Examples

```yaml
external_components:
  - source: github://p1ngb4ck/esphome-phone@main
    components: [sip_phone]
  - source: github://p1ngb4ck/esphome-audio@main
    components: [audio, resampler, speaker]
  - source: github://p1ngb4ck/esphome-network@main
    components: [network, wifi]
  - source: github://p1ngb4ck/esphome-esp32-platform@main
    components: [esp32]

sip_phone:
  id: phone
  microphone: call_mic
  speaker: main_speaker
  codecs: [g722, pcma, pcmu]
  account:
    server: pbx.local
    username: !secret sip_user
    password: !secret sip_password
  on_incoming_call:
    - logger.log: incoming call

button:
  - platform: template
    name: Answer
    on_press:
      - sip_phone.answer: phone
```

`call_mic` is a `resampler` microphone (16 kHz, ideally with `echo_cancellation`), see
[esphome-audio](https://github.com/p1ngb4ck/esphome-audio/blob/main/CONFIGURATION.md).

`sip_phone` needs `network` from [esphome-network](https://github.com/p1ngb4ck/esphome-network) (the active
interface); `esp32` from [esphome-esp32-platform](https://github.com/p1ngb4ck/esphome-esp32-platform) is there for
that repo's `wifi`. On an ESP32-P4, WiFi needs `esp32_hosted` (esphome-network).

The default codecs include `opus`, whose encoder (audio `opus_voice`) is not in esphome-audio yet; until it is, set
`codecs` without `opus` as above.

`@main` of esphome-audio brings the whole audio topic; the minimum `sip_phone` needs from it is its branch
`pr/resampler-routing`.

This repository also carries copies of `audio`, `resampler`, `network`, `speaker`, `media_player` and `web_server`
that differ from their owner repos; take only `sip_phone` from here (`components: [sip_phone]`).

## More

**[CONFIGURATION.md](CONFIGURATION.md)**: every option - account, codecs and Opus settings, ports, timing, contacts,
all triggers, actions, the text sensors and the event entity.

## Branches

One branch per change; `main` contains every branch. Base: ESPHome `dev` at `a5a75738ad`.

- `pr/sip-phone` (chips: ESP32; needs `pr/resampler-routing`
  ([esphome-audio](https://github.com/p1ngb4ck/esphome-audio)), `pr/network-priority`
  ([esphome-network](https://github.com/p1ngb4ck/esphome-network))): `sip_phone`: SIP phone (account registration,
  Opus / G.722 / PCMA / PCMU, contacts, DTMF, messages), sound from a resampler microphone to a speaker.

All topics together: `github://p1ngb4ck/esphome@dev`. `external_components` replaces components only; the ESPHome
core of the build host stays as installed.

## License

- ESPHome's own files, also where this repository changes them: the [ESPHome License](LICENSE) (MIT for the Python
  code and everything else, GPLv3 for the C++ runtime files).
- New files written for this repository (new components, their code, tests and documentation): MIT,
  [LICENSE-MIT](LICENSE-MIT).

## Thanks

Everyone this project builds on: [ATTRIBUTIONS.md](https://github.com/p1ngb4ck/esphome/blob/dev/ATTRIBUTIONS.md).

## Branch structure

Each `pr/` branch holds one part of this topic on top of upstream and says in its `BRANCH.md` what it is based on.
`main` holds all of them.

| Branch | Based on |
|---|---|
| `pr/sip-phone` | `pr/resampler-routing` of p1ngb4ck/esphome-audio, `pr/network-priority` of p1ngb4ck/esphome-network |
