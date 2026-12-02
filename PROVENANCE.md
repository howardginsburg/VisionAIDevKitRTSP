# Provenance: how each feature works without Azure

The Vision AI DevKit was built for Azure: its setup finished in Azure IoT Hub, its lights reported
Azure IoT Edge, and its samples ran as IoT Edge modules. This document goes through the camera's
features one at a time:
- what stood in the way of each, on a camera that no longer reaches Azure;
- what the add-on does about it, and why that way;
- which files do it.

It ends with where every component comes from, and the licences. The camera as found is in
[ASSESSMENT.md](ASSESSMENT.md); how the pieces fit together is in [ARCHITECTURE.md](ARCHITECTURE.md).

Every piece of the add-on is one of three kinds:

| Kind | Meaning |
|---|---|
| **From the device** | The camera's own software: used where it is, or read from the camera while installing or building. Never committed to this repository |
| **Downloaded** | Fetched from a public upstream at a pinned version, and checked |
| **Authored** | Written for this project |

## Contents

- [Booting without IoT Hub](#booting-without-iot-hub)
- [Wi-Fi and the setup network](#wi-fi-and-the-setup-network)
- [Camera and microphone](#camera-and-microphone)
- [RTSP streams](#rtsp-streams)
- [Talk-back, picture and on-screen text](#talk-back-picture-and-on-screen-text)
- [Pan, tilt and zoom](#pan-tilt-and-zoom)
- [Object detection](#object-detection)
- [MQTT](#mqtt)
- [HDMI output](#hdmi-output)
- [Stream sign-in](#stream-sign-in)
- [How it was tested](#how-it-was-tested)
- [Status lights](#status-lights)
- [Restart after a crash](#restart-after-a-crash)
- [Storage and flash wear](#storage-and-flash-wear)
- [Setup page and admin account](#setup-page-and-admin-account)
- [Installing over USB](#installing-over-usb)
- [Where every component comes from](#where-every-component-comes-from)
- [Licences and what must not be shared](#licences-and-what-must-not-be-shared)
- [Verify it yourself](#verify-it-yourself)

---

## Booting without IoT Hub

**Files**: `device/boot/make-initcamx.py`, `device/boot/InitCamx-vaidk.conf`. Authored. The boot
script they produce, `InitCamx.vaidk`, is built on each camera from that camera's own vendor script.

**In the way.** At every boot, `InitCamx.service` runs the vendor's `/vendor/etc/camera/InitCamx`, a
238-line bash script that prepares the camera libraries, Wi-Fi, the `/etc` overlay, Docker, the
vendor setup site and the LED controller.

| Finding | Where it was found |
|---|---|
| It joins a Wi-Fi network only when `/data/misc/websettings/setting.conf` exists, which the setup site writes after the IoT Hub step. Otherwise it opens the setup network | The script's Wi-Fi section |
| Its helper, `connectap`, writes a Wi-Fi configuration that `wpa_supplicant` can't parse | Running it on the camera |
| It starts the vendor setup site, `websettings`, on port 80 at every boot | `websettings&` in the script |
| At shutdown, `InitCamx stop` runs the whole boot sequence again: the script ignores its argument | The unit's `ExecStop`, and the script |
| It carries no licence | The file |

**What the add-on does.** It runs a copy of the vendor script with five changes, listed in
[device/boot/README.md](device/boot/README.md#what-changes). Chiefly, the Wi-Fi section joins the
saved network with the add-on's own [Wi-Fi script](#wi-fi-and-the-setup-network), and the vendor
setup site is left out. A systemd drop-in points `InitCamx.service` at the copy.
- **Built, not shipped.** The vendor script has no licence, so this repository holds only the edits.
  `make-initcamx.py` builds the copy on each camera, from that camera's own file, while installing.
- **Exactly as tested.** It checks the input's MD5 against the vendor script of v0.5370_Perf, applies
  each edit at an anchor that must appear exactly once, and checks the result's MD5 against the
  script tested on that firmware. Other firmware stops the install unless forced, and even then every
  anchor must be found exactly once.
- **The vendor file is never changed.** Uninstalling removes the drop-in, and the vendor script runs
  again from the next boot.
- **Everything else runs as the vendor wrote it**, in the same order: the camera libraries, the `/etc`
  overlay, Docker, and the LED controller, `altekflow`, which now finds the add-on's
  [status-light stand-in](#status-lights) first on its `PATH`.

| Option | Outcome |
|---|---|
| Write `setting.conf`, so that the vendor script joins the network | Rejected: `connectap` would still write a configuration `wpa_supplicant` can't parse, and the vendor setup site would still start at every boot |
| Edit the vendor script in place | Rejected: it is on the read-only root, and an exact uninstall would need a copy of the original, which can't be shipped |
| **A copy built on each camera, run through a drop-in** | Chosen |

## Wi-Fi and the setup network

**Files**: `device/wifi/wifi.sh`, `device/wifi/vaidk-wifi.service`. Authored. They drive the camera's
own `wpa_supplicant`, `udhcpc`, `wifimonitor`, `startvirtualsoftap`, `hostapd` and `dnsmasq`.

**In the way.**
- Without the vendor setup, nothing joins a Wi-Fi network ([above](#booting-without-iot-hub)).
- Without it, there is also no way to move the camera to another network, short of a USB cable.

**What the add-on does.**
- **Its own Wi-Fi configuration.** The setup page writes the `wpa_supplicant` configuration: the
  network name in hex, so any character works, and the WPA2 key as the hash `wpa_passphrase` derives,
  so the password itself is never stored.
- **The camera's tools, called directly.** `wifi.sh boot` starts `wpa_supplicant` and `udhcpc` with
  it, and restarts `wifimonitor` so the lights follow the connection.
- **The vendor's setup network, kept.** Its name and the password on the sticker stay the same, and
  its DNS already answers every name with the camera's address, which is what makes phones open a
  sign-in page.
- **A watchdog** opens the setup network alongside the Wi-Fi client when the saved network has been
  gone for 5 minutes, and closes it again once the network is back and nobody uses the setup network.
- **Joining a new network can roll back.** `wifi.sh try` saves the new network only once it has
  given the camera an address, and returns to the saved one if that doesn't happen within 45 s.

Details: [device/wifi/README.md](device/wifi/README.md).

| Obstacle | Fix |
|---|---|
| An address left from an earlier lease made the camera look connected | DHCP starts by removing the old address, and "connected" needs both an associated client and an address |
| Restarting the watchdog, or the web server that started a network change, would kill the Wi-Fi client and the setup network they had started | `KillMode=process` in both units, and `setsid` for what they start |
| The driver lists the camera's own `wlan0` among the setup network's stations, so the setup network never looked unused | The camera's own MAC address isn't counted |
| In setup mode no Wi-Fi client runs, so nothing can scan | `wifi.sh scan` starts a client without networks, to scan with |
| Scan results arrive one band at a time | `wifi.sh scan` collects them for 4 to 10 s |
| The setup page trusts the setup network's subnet, which a device on your network could otherwise claim | `net.sh` drops that subnet arriving over the Wi-Fi client, and `ui.sh` checks the client's address again |

## Camera and microphone

**Files**: `camd/camd.cpp`, `camd/common.h`, `camd/build.ps1`, `camd/android/`, and `device/camera/`
(`camd.sh`, `mic.sh`, the unit, and `vaidk-camd`, built from `camd/`). Authored.
`camd/third_party/qmmf-sdk/` is [downloaded](#downloaded). The program links against the camera's
own qmmf client libraries.

**On the stock camera**, Qualcomm's camera service, `qmmf-server`, ran the sensor, the encoders and
the microphones. Its clients were the vendor's media server, `qmmf-webserver` (RTSP, and an HTTP API
on port 4000), and the preview server, `ipc-webserver` (port 1080). The IoT Edge samples drove the
camera through `ipc-webserver`'s API, which passed their requests on to port 4000.

**In the way.** Those two were the only way to get video and sound out, and neither suits an NVR:

| Problem | Effect |
|---|---|
| `qmmf-webserver` puts audio on RTSP only inside MPEG-TS, with a dynamic payload type (`a=rtpmap:96 MP2T/90000/2`) | ffmpeg, and so Frigate, can't play it |
| Its MPEG-TS packager cuts off video frames larger than about 200 KB | Corrupted keyframes at 1080p and above |
| It crashed ("buffer overflow detected") when clients connected or disconnected at awkward moments, or when its ports were probed | Streams stop until systemd restarts it |
| Its HTTP API on port 4000 has no authentication | Anyone on the network can reconfigure the camera |
| `ipc-webserver` (user `admin`, password `admin`) keeps a preview running only as long as the browser session that started it | No unattended streaming |

Underneath, `qmmf-server` has quirks that any client must handle: audio timestamps that run slow, a
stall when a stream is added to a running camera, and a crash on very small video tracks. Each, and
what the program does about it, is in [camd/README.md](camd/README.md#things-learned-about-qmmf).

**What the add-on does.** It replaces everything above `qmmf-server` with its own client,
`vaidk-camd`: C++ that starts the camera, creates the main video, sub video and microphone tracks,
and passes each encoded frame to the add-on's RTSP server
([what it does](camd/README.md#what-it-does)). It grew to about 1,500 lines with the features in
[Talk-back, picture and on-screen text](#talk-back-picture-and-on-screen-text).

| Option | Outcome |
|---|---|
| `qmmf-webserver` as it is | Rejected: the problems above |
| `qmmf-webserver`, with a relay that repackages its MPEG-TS audio for RTSP | Rejected. It worked only while nothing else touched the vendor server's ports, and kept the truncated keyframes and the crashes |
| **A native client of `qmmf-server`** | Chosen. `qmmf-server` and the closed drivers below it stay; everything above it is replaceable |

**Building it.** Clients reach `qmmf-server` over Binder, through Qualcomm's C++ client library on
the camera, so the client had to be C++ built for the camera:
- **Headers.** Qualcomm published `qmmf-sdk` on CodeLinaro. Its tag matching the camera's apps build,
  `LE.UM.2.3.3.r1-04300-QCS605.0`, has the camera's API. Its 17 public headers and its `NOTICE` are
  copied unchanged into `camd/third_party/qmmf-sdk/`. Qualcomm's `qmmf-webserver` source at the same
  tag was read as a reference for calling the API; none of it is copied.
- **Two Android headers** that the qmmf headers include. `utils/Log.h` is an empty stand-in.
  `camera/CameraMetadata.h` declares the camera metadata C functions and Android 7's
  `CameraMetadata` class exactly as the camera's `libcamera_metadata.so.0` and
  `libcamera_client.so.0` export them (read from their symbol tables), because the picture settings
  call them. Both are in `camd/android/`.
- **The client libraries.** `libqmmf_recorder_client.so`, `libqmmf_player_client.so` and the two
  camera metadata libraries are the camera's binaries, without a published licence, so they never
  enter this repository: `build.ps1` copies them from the camera into a local build cache, only to
  link against.
- **The compiler.** The camera's C++ runtime is GCC 6's (`libstdc++.so.6.0.22`), and its libraries
  use the pre-C++11 `std::string` ABI. Linaro GCC 6.5-2018.12 for Windows matches both.
  releases.linaro.org no longer serves its toolchains, so `build.ps1` downloads it from Arm's archive
  of legacy Linaro toolchains and checks its published MD5. The flags, and why:
  [camd/README.md](camd/README.md#build).
- **Reproducible.** The same compiler and sources produce a byte-identical binary
  ([verify it yourself](#verify-it-yourself)).

**The microphone.**
- **Which microphones.** For a built-in microphone, the camera's audio driver picks its
  `dmic-endfire` path: two digital microphones mixed to mono, with the audio DSP's echo and noise
  processing ([device/camera/README.md](device/camera/README.md#the-microphone)).
- **A calibration step at boot.** About 5 s after `qmmf-webserver` starts, it runs a one-off audio
  calibration (`http_interface_gtest --gtest_filter=HTTPInterfaceGtest.INIT_AUDIO_ACDB`). The step
  itself crashes, leaving a core dump in `/tmp`, but it holds the microphone until about 14 s after
  the start, and a microphone track created meanwhile fails. The add-on leaves `qmmf-webserver`
  running as the vendor starts it, and `camd.sh` waits for that step. Stopping `qmmf-webserver`
  altogether wasn't tried.
- **Gain.** At 0 dB, speech recorded very quietly. The codec's digital decimators for the two
  microphones, `DEC7 Volume` and `DEC8 Volume` (0 to 124, where 84 is 0 dB), set it; `mic.sh`
  applies `84 + AUDIO_GAIN_DB`.

## RTSP streams

**Files**: `device/rtsp/rtspd.py`, `device/rtsp/rtsp.sh`, `device/rtsp/net.sh`,
`device/rtsp/vaidk-rtsp.service`. Authored.

**In the way.**
- **No RTSP server** on the camera but the vendor's, and no package manager to install one.
- **A partial Python.** The camera's Python 3.5.3 lacks much of its standard library: `socket` (its
  `selectors` dependency is missing), `threading`, `json`, `base64` and `signal`.
- **Wrong audio timestamps.** After the first frame, `qmmf-server`'s audio timestamps advance 16
  times too slowly.
- **A clock that moves under it.** Shortly after boot, chrony often slews the system clock
  (`CLOCK_MONOTONIC`), by 353 ms in the first minutes after one boot. The camera's capture clock
  doesn't follow: it runs at the hardware clock's rate.
- **Wi-Fi loses packets**, and a 1080p keyframe is over a hundred RTP packets. One lost packet
  corrupts the picture until the next keyframe.
- **Keyframe numbers out of range.** The camera's encoder numbers keyframes past H.264's limit of
  65,535 after about 19 hours. Found after two weeks of streaming, from 245,000 warnings in Frigate's
  log: one for every keyframe of the sub stream over 3.4 days.

**What the add-on does.** `rtspd.py` is a small RTSP server written against what the camera's Python
has: `_socket`, `select.epoll`, `struct`, `binascii` and `re`, in one event loop
([how it works](device/rtsp/README.md#how-it-works)).
- **TCP only**, with RTP inside the RTSP connection. A `SETUP` asking for UDP gets
  `461 Unsupported Transport`: ffmpeg then retries over TCP (tested), and so does VLC (its RTSP
  module switches to TCP on a 461). Frigate and go2rtc use TCP already.
- **Audio timed by its sample count**, from the first frame's timestamp, the only one that is right,
  and kept in line with the video clock ([timing](device/rtsp/README.md#timing)).
- **Players outlive the camera program.** When `vaidk-camd` restarts, players stay connected and
  carry on at the next keyframe.
- **The vendor's control ports are closed** to the network: `net.sh` rejects connections to ports 4000
  and 1080 from anything but the camera itself, over IPv4 and, since
  [stream sign-in](#stream-sign-in) found the gap, IPv6.
- **Players sign in** with the admin account ([Stream sign-in](#stream-sign-in)).

| Obstacle | Fix |
|---|---|
| Players need the video's parameter sets and the AAC configuration before they can start | `DESCRIBE` includes them, waiting up to 6 s for them after the camera starts |
| A player that joins mid-stream can't decode until a keyframe | It gets video from the next keyframe, and audio from the same moment |
| Keyframe bursts to a player on slow Wi-Fi | `net.sh` raises the kernel's socket send buffers, to 4 MB at most |
| One stalled player would hold up the others | It is disconnected once it falls more than 4 MB behind |
| A player can't follow a change of codec, resolution or audio format mid-stream | Players are disconnected on such a change, so they reconnect and read the new description |
| Audio checked against the system clock gets "corrected" away from the video whenever chrony slews that clock: in a test, a 400 ms slew put the audio 400 ms behind | Arrival times are measured on `CLOCK_MONOTONIC_RAW`, which runs at the capture clock's rate, and `vaidk-camd` reports the offset between the two when the camera starts |
| The encoder's keyframe numbers (`idr_pic_id`) pass 65,535 after about 19 hours. FFmpeg warns on every keyframe; Edge's hardware decoder rejects them and falls back to software decoding, or stops with a decode error when the number passes the limit mid-playback | The server renumbers those keyframes modulo 65,536, rewriting only the slice header; the picture data, byte-aligned after it, goes out unchanged ([keyframe numbers](device/rtsp/README.md#how-it-works)) |

## Talk-back, picture and on-screen text

**Files**: `camd/talkback.cpp`, `camd/talkback.h`, `camd/image.cpp`, `camd/image.h`, the on-screen
text in `camd/camd.cpp`, the backchannel in `device/rtsp/rtspd.py`, `camd.sh reload`, `chime` and
`tz`, and the **Picture**, **On-screen text** and **Talk-back** sections of `device/web/ui.sh`.
Authored.

**How they were chosen.** With streaming working, the camera was surveyed for hardware and camera
service features it wasn't using ([ASSESSMENT.md](ASSESSMENT.md#features-beyond-the-streams)). Each
candidate was tried first in a small test program, run in place of `vaidk-camd`, before any of it
went into the add-on.

**Talk-back.**
- **The standard.** Frigate's two-way audio goes through go2rtc, which uses the ONVIF Streaming
  Specification's backchannel: a `Require: www.onvif.org/ver20/backchannel` header on `DESCRIBE`, and
  a `sendonly` audio track that the client sends RTP on. go2rtc's RTSP client source
  (`pkg/rtsp/client.go`, `producer.go`, `consumer.go`) was read for what it depends on: it asks on
  every connection, sets the track up only when someone talks (reconnecting the stream to do so),
  uses the media's position for the interleaved channel, and carries on without a backchannel when
  a `SETUP` fails. Frigate's documentation adds the `#backchannel=0` advice for recording streams.
- **G.711.** Browsers send PCMU or PCMA over WebRTC and go2rtc passes them on unchanged, so the camera
  offers both and nothing transcodes.
- **The speaker.** `qmmf-server` has a player beside its recorder. A test program played PCM on the
  built-in speaker while `vaidk-camd` streamed, with no effect on the streams. The player's source,
  in Qualcomm's qmmf repository at the camera's tag, explained the two quirks it showed: a one-second
  stall on the first buffer, and an unclosed `/dev/ion` descriptor for every connection
  ([camd/README.md](camd/README.md#things-learned-about-qmmf)).
- **Echo cancellation.** The audio HAL has it (`FX_IID_AEC`, and a `speaker-dmic-aec-ns` input
  device), but it is switched on through the audio effects API on the input stream, and that stream
  lives inside `qmmf-server`. qmmf's audio track parameters don't reach it: for audio tracks
  `SetAudioTrackParam` does nothing, and the recorder fixes the input source. So the add-on mutes
  the microphones while the speaker plays.

| Question | Options | Chosen |
|---|---|---|
| Which program plays | A separate one; `vaidk-camd` | `vaidk-camd`: it is already the camera's one qmmf client, and restarts with it |
| How the RTSP server hands the audio over | The media socket, in reverse; a datagram socket | A datagram socket: one packet per datagram, nothing to parse, and when it is full, audio is simply dropped |
| Sample rate | 8 kHz straight to the player; 48 kHz | 48 kHz, the rate the speaker was tested at. The 8 kHz path through the DSP is untested |
| Echo | The DSP's echo cancellation; muting the microphones | Muting: the cancellation isn't reachable |
| Two clients sending | Mix them; the newest wins; the first until it pauses | The first, until it pauses for a second: a stale session never blocks a new one |
| Loudness | The player's volume alone; +12 dB and a limiter ahead of it | +12 dB and a limiter: in the first speaker test, a tone at half volume and half amplitude was "okay, but should be louder" |

**Picture.** qmmf passes Android camera request settings through (`GetCameraParam`,
`SetCameraParam`). A test program listed them (147 entries and 198 Qualcomm vendor tags), then set
each candidate on the running streams while frames were measured from the stream
([results](#how-it-was-tested)). Contrast was dropped: it changed nothing.

**On-screen text.** qmmf overlays, tried in four styles: plain, a shadow, an outline, and a
translucent label. qmmf's font is thin and white, so plain text vanishes on bright scenes; the label
read best. The clock follows `qmmf-server`'s `TZ`, which was confirmed by giving it a time zone through
a temporary systemd drop-in.

**Rotation** was the fourth candidate, and was dropped: the camera ignores it
([camd/README.md](camd/README.md#things-learned-about-qmmf)).

## Pan, tilt and zoom

**Files**: `device/onvif/`, the crop in `camd/image.cpp`, `SIGUSR2` and `CAMD_PTZ` in
`camd/camd.cpp`, and the **Pan, tilt and zoom** section of `device/web/ui.sh`. Authored.

**How it was chosen.** The camera's request settings include a crop region on the sensor
(`android.scaler.cropRegion`) and a maximum digital zoom of 8. A test program set it on the running
camera: both streams followed within a frame or two, centred or off-centre, without restarting. A
zoom only helps if Frigate and Home Assistant can drive it, and both drive cameras through ONVIF
PTZ, so the add-on presents the crop as an ONVIF PTZ camera.

**What the clients need.** Frigate 0.18's `frigate/ptz/onvif.py` and Home Assistant's
`homeassistant/components/onvif/device.py` were read for what they call and check, along with the
library both use, `onvif-zeep-async` (Frigate pins 4.0; Home Assistant uses the latest, 4.3):
- **Discovery.** `GetServices`, or `GetCapabilities` in 4.0. The device service's address is fixed
  at `/onvif/device_service`.
- **Frigate** takes the first profile with a video encoder and a PTZ configuration that has a
  continuous velocity space. Its controls come from the configuration's default spaces: arrows,
  zoom buttons, and click-to-move when a `TranslationSpaceFov` space is offered. Its buttons send
  `ContinuousMove` at half speed and `Stop`. It goes to presets with `GotoPreset`, reads them only
  when it starts, and can't save them. Imaging, snapshots and events are optional.
- **Home Assistant** reads the serial number, the MAC address (its ID for the camera), whether there
  is a snapshot URL, the H.264 profiles and their stream URLs, and the presets. Its `onvif.ptz`
  action sends relative moves by default, and ends a timed continuous move with
  `Stop(PanTilt=true, Zoom=false)`.
- **The library** always sends a WS-Security header, and fails before sending anything when the user
  is missing (`None`). So Frigate's configuration gives an empty user and password.

| Question | Options | Chosen |
|---|---|---|
| How to zoom | Scaling in the RTSP server; the encoders' own crop; the camera's crop region | The crop region: both streams follow at the sensor's full detail, and it changes on the running camera |
| How Frigate and Home Assistant control it | Their PTZ support (ONVIF); a new API | ONVIF: both already speak it |
| Which program serves ONVIF | `rtspd.py`; `vaidk-camd`; a service of its own | A Python service of its own: it can be turned off, and a fault in it never touches the streams |
| How a move reaches `vaidk-camd` | The live settings file and `SIGHUP`; a file and signal of its own | Its own (`/run/vaidk/ptz.conf`, `SIGUSR2`): moves update ten times a second, without re-applying the picture settings |
| Password | WS-Security user tokens; none | None, like the streams at the time. The streams now sign in ([Stream sign-in](#stream-sign-in)); ONVIF sign-in wasn't part of that |
| `Stop` with `Zoom=false` | As specified: the zoom carries on; stop everything | Stop everything, as many cameras do, so Home Assistant's timed zooms stop |
| Zoom limit | The camera's 8x; 4x | 4x: beyond 2x the 1080p stream enlarges pixels |

**Snapshots** were tried first, for ONVIF's snapshot URL, and dropped: every way of taking a still
picture disturbed or broke the streams
([ASSESSMENT.md](ASSESSMENT.md#features-beyond-the-streams)).

## Object detection

**Files**: `camd/detect.cpp`, `camd/detect_link.h`, the detector link and boxes in `camd/camd.cpp`,
`device/detect/` (`detect.sh`, `objects.txt`, the unit, and `vaidk-detect`, built from `camd/`), and
the **Object detection** section of `device/web/ui.sh`. Authored. `camd/third_party/qmmf-webserver/`
is [downloaded](#downloaded). The detector runs the camera's own video analytics libraries and the
vendor's model, [from the device](#from-the-device).

**On the stock camera**, Microsoft's vision sample, an IoT Edge module, asked `ipc-webserver` for
video analytics with its model. The request reached `qmmf-webserver`, which created an uncompressed
track of its own in `qmmf-server` and handed its frames to Qualcomm's video analytics manager (VAM).
VAM's ML engine ran the model with SNPE on the DSP; the results went back to the sample, and
`qmmf-webserver` drew them as boxes on a stream.

**In the way.**

| Problem | Effect |
|---|---|
| The sample is an IoT Edge module, and IoT Edge doesn't start without IoT Hub | The vendor's way to run detection is gone |
| The vendor servers can't run beside the add-on: `ipc-webserver` competes for the camera, and `qmmf-webserver` has an open API and crashes ([camera and microphone](#camera-and-microphone)) | Nothing else on the camera drives VAM |
| VAM is a closed library | No documented way to call it. But Qualcomm published the interface its media server used, `qmmf_vam_interface.h` (BSD-3-Clause), with `qmmf-webserver`'s source; the camera's `libvam_interface.so.0` implements it |
| VAM's own way of being fed, a YUV track of its own, sees only the middle 75% of the picture and doesn't follow the digital zoom | Boxes wouldn't line up with the main stream |
| The model is in the sample's Docker image, not among the firmware's files | It has to be found and copied |

**What the add-on does.** A second program, `vaidk-detect`, loads VAM through the published interface
and drives it as Qualcomm's media server did. `vaidk-camd` hands it copies of the sub stream's frames
and draws the boxes it sends back with qmmf's bounding-box overlays, as the media server did.
`detect.sh` copies the vendor's model once, and points VAM at the add-on's configuration while
detection is on ([device/detect/README.md](device/detect/README.md)).

| Question | Options | Chosen |
|---|---|---|
| Who drives VAM | The vendor servers; `vaidk-camd`; a process of its own | A process of its own: a crash or hang in VAM, SNPE or the DSP leaves the streams running, and systemd restarts it |
| Which frames | A YUV track of its own, with or without `low_power_mode` (the vendor's way); a copy of the sub stream (`SourceVideoTrack`) | The copy: it matched the main stream exactly, at 1x and zoomed. It is readable only from a 640x360 sub stream |
| Where the model runs | The DSP; the processor | The DSP: 30 ms a frame, against 1.6 s and more than a core on the processor |
| Calling SNPE directly | Qualcomm's SNPE SDK headers; VAM's engine | VAM's engine: Qualcomm no longer offers the SNPE 1.x SDK, and the engine makes those calls itself |
| The engine's configuration | The vendor's default; Microsoft's sample's | The sample's: a seated person's median confidence was 75%, against 53% with the vendor's |
| How boxes are drawn | Into the video by qmmf; in the players | qmmf's bounding-box overlays, which every player and recording then shows; at most 10 overlays on a stream |
| Where the model comes from | Downloaded; the camera | The camera: the sample's Docker image, or the copy of it on the system partition, checked against its SHA-256 |

Tested on the camera, streaming to Frigate:

| Test | Result |
|---|---|
| The header's virtual methods against `libvam_interface.so.0`'s vtable (`readelf` on the PC) | The same order, `InitVAM` to `DatabaseCommand`, then the destructors |
| Loading and starting VAM | SNPE 1.25.0, with its DSP and CPU runtimes available; VAM started in 0.7 s |
| A frame saved by the detector and converted on the PC, with the layout qmmf reports and with the video hardware's padding | Reported: a green band and shifted colours. Padded: right |
| Framing: the vendor-style track (with and without `low_power_mode`) and the sub stream's copy against the main stream, at 1x and 1.6x zoom, matched by feature points | Own track: the middle 75%, not following the zoom. Copy: the main stream's picture |
| A 720p sub stream, copied at 640x360 and at 1280x720 | Noise in 64-pixel columns, both times: compressed frames |
| Accuracy, with a person seated in view, 60 s each | DSP with the sample's configuration: found in 95% of analyses, median confidence 75.5%. Processor: 100%, median 77. DSP with the vendor's: median 53 |
| Made-up boxes added to every result, with and without the on-screen text | 6 and 10 boxes shown; `qmmf-server` steady at 84% of a core |
| The detector killed (`kill -9`) | The streams carried on, the boxes went within 1.5 s, and the link came back when the detector started again (VAM in 0.7 s) |
| The camera service restarted under a running detector | The detector carried on and reconnected |
| A 10 fps sub stream at 5, then 10, analyses a second | 5.0 and 10.2 a second; the processor 37% and 39% busy |
| 35 minutes, then 15 more, at 5 a second | 15,177 analyses; none refused or dropped; no restarts; the memory of all three programs flat; 0 KB written to flash |
| The setup page: on; other objects and confidence; 2 a second; boxes off; off; a 720p sub stream, then on | Each as described in the README. Turning it on set the sub stream back to 640x360; turning it off put the vendor's files back and the DSP's restart level to `SYSTEM` |
| A restart with detection on | The detector started 0.8 s after `/data` was mounted; VAM started in 1.0 s |
| The model copied from the system partition's copy, with the Docker image hidden | Found, copied and checked in 2 s |

Not tested: a DSP crash, which should restart the DSP and the detector rather than the camera.

## MQTT

**Files**: `device/mqtt/` (`mqttd.py`, `mqtt.sh`, the unit), the events in `camd/detect.cpp`, and the
**MQTT** section of `device/web/ui.sh`. Authored.

**In the way.** The vision sample sent its results to Azure IoT Hub, which is gone. Nothing else on the
camera publishes anywhere, and its Python 3.5.3 has no `socket`, `ssl`, `threading` or `json`
modules, so MQTT libraries such as Paho don't run on it.

**What the add-on does.** `mqttd.py`, a small MQTT 3.1.1 client on `_socket` and `select`, publishes
what the detector sees, which the detector sends it as datagrams
([device/mqtt/README.md](device/mqtt/README.md)).

| Question | Options | Chosen |
|---|---|---|
| How to share what the camera sees | MQTT; ONVIF events (Home Assistant's ONVIF integration reads `tns1:RuleEngine/TPSmartEventDetector/TPSmartEvent` as Person, Vehicle and Pet Detection); Frigate's event API | MQTT: Home Assistant, Node-RED and most home-automation software speak it, and Home Assistant can find the sensors itself (discovery). ONVIF events are left for later; Frigate's API needs its admin sign-in and makes every event an alert |
| A library | Paho; written for the camera | Written: the few packets a publisher needs |
| How the detector reaches it | The status file; datagrams | Datagrams, the moment something changes; the status file only to notice a detector that stopped |
| Delivery | QoS 0, 1 | 0: the state topics are retained and published again on every connection |
| TLS | | None: the camera's Python has no `ssl` |
| Counts | Each analysis's; held | Held: a rise at once, a fall after 3 s, so they don't flicker |
| Home Assistant discovery | On; off | Available, off by default (your choice) |

Tested on the camera, with a temporary broker (Aedes 1.2 on Node.js) on a PC, reached from the camera
through an SSH tunnel to its own port 1883, with a person in view:

| Test | Result |
|---|---|
| Connecting with a user name and password | Connected; `status` `online`, and each object's state and count, retained. 49 `detections` messages in 10 s, all valid JSON |
| A wrong password | The broker refused it; the setup page showed "wrong user name or password"; attempts 5 and 10 s apart; connected once the right password was saved |
| The service killed (`kill -9`) | The broker published the will, `offline`; systemd started it again 5 s later: `online`, and the state again |
| The broker stopped, then a new one started | "the broker closed the connection" on the setup page; connected to the new broker at the next attempt, and published everything again |
| The detector restarted (a new confidence), and stopped | `reset`: `person` `OFF` at once. With the detector stopped, `OFF` within a second |
| Detection off, then on | The service stopped (`offline`), then connected again |
| Discovery on; an object dropped; discovery off | 8 announcements, all valid; the dropped object's two removed; then the other six, and the record deleted |
| Cost, at 5 analyses a second | 0.5% of a core, 6 MB of memory, nothing written to flash |

Not tested: Home Assistant itself reading the announcements, as there was no broker on the network
to test with; they follow Home Assistant's MQTT discovery format.

## HDMI output

**Files**: `camd/liveview.cpp`, `camd/liveview.h`, the live view track in `camd/camd.cpp`, and in
`device/camera/` the HDMI step in `camd.sh`, `init_display-vaidk.conf` and `weston.ini`; the **HDMI
output** section of `device/web/ui.sh`. Authored. The display server, Qualcomm's display client
(`libqmmf_display_client.so`) and the HDMI bridge's driver are [from the device](#from-the-device).

**On the stock camera**, the HDMI port showed the vision sample's picture, with its boxes, on a
computer monitor ([Microsoft's hardware connections page](https://azure.github.io/Vision-AI-DevKit-Pages/docs/Hardware_connections/)):
Qualcomm's media server fed the display a camera track of its own. Without the sample, the vendor's
`init_display.service` still started the display server, weston, at every boot, and weston sent an
empty desktop to the port 60 times a second, monitor or not.

**In the way.**

| Problem | Effect |
|---|---|
| The vision sample is an IoT Edge module, and IoT Edge doesn't start without IoT Hub | Nothing shows the camera's picture on the port |
| The display chain runs all the time: weston, the processor's display output and the HDMI bridge | About 0.8 W, nearly a third of the camera's power, for an empty desktop |
| `qmmf-server` is built without its display service for this chip (`DISABLE_DISPLAY`), and its player can't show video on this build | Neither can show a picture. Qualcomm's display client is built as a client of weston instead; its header, `qmmf_display.h` (BSD-3-Clause), was already among the vendored qmmf-sdk headers |
| A camera track of its own sees only the middle 75% of the picture and doesn't follow the digital zoom ([object detection](#object-detection)) | The vendor's way to feed the display wouldn't match the main stream |
| Copies of a stream larger than 640x360 are compressed (UBWC) | A copy of the main stream can't be shown as it comes |
| The HDMI bridge, a Lontium LT9611, is wired as non-pluggable: no hot-plug detection and no EDID, and two fixed modes, 1920x1080 at 60 Hz and 3840x2160 at 30 Hz | The camera can't tell whether a monitor is attached, or what it supports |

**What the add-on does.** With **HDMI output** on, `camd.sh` starts weston and has `qmmf-server` keep
its frames uncompressed; `vaidk-camd` adds a copy of the main stream, at most 1920x1080, and queues
each frame to weston through Qualcomm's display client. With it off, the default, weston stays stopped
and the port is dark ([device/camera/README.md](device/camera/README.md#hdmi-live-view)).

| Question | Options | Chosen |
|---|---|---|
| What to show | A status screen (the camera's name, address and stream links); the live picture; nothing | The live picture, or nothing (your choice) |
| Which frames | A copy of the sub stream; a camera track of its own, as the vision sample had; a copy of the main stream with compression off | The main stream's copy: what the main stream shows, with its zoom, text and boxes, at its frame rate. The sub stream is 640x360 and 5 fps by default; a track of its own shows the middle 75% |
| How the frames reach the monitor | Qualcomm's display client, through weston; a program of our own driving the display with weston stopped; weston taking the compressed frames without a copy | The display client: Qualcomm's own path on this camera. weston puts the frames on a display plane of their own, without the GPU |
| A 4K main stream | No live view; scaled | Scaled to 1920x1080 by qmmf's own scaler, at about half a core more for `qmmf-server` |
| Keeping weston off | Its property (`persist.display.launch.weston.at.bootup`); a service that stops it after boot; a drop-in on the vendor's `init_display.service` | The drop-in: weston starts only while `/run/vaidk/hdmi-on` exists, which `camd.sh` creates for live view. The vendor's unit and its property stay as they were, and the **HDMI output** setting is the one place that decides |
| Default | On; off | Off (your choice): it saves about 0.8 W, and the camera can't tell whether a monitor is attached |
| When weston stops | Reconnect; restart | Restart: the camera's Wayland library ends the program when weston goes away, so systemd starts the camera service again, and `camd.sh` starts weston first |

Tested on the camera with a 1080p computer monitor, you watching it, while streaming to Frigate:

| Test | Result |
|---|---|
| weston as the vendor left it, then stopped | The vendor's desktop (a floral picture) on the monitor. Stopped: the output off (DPMS Off, no planes); the streams didn't notice |
| The camera's input current from USB, at about 5.1 V, weston running and stopped | 574 and 533 mA running; 384 and 401 mA stopped: about 0.8 W |
| Copies of the sub and the main stream, saved and checked on the PC | The sub stream's: plain. The main stream's: compressed noise; plain with `persist.qmmf.ubwcstream.enable=0` (neighbouring rows correlate 0.97, against 0.00 compressed) |
| Live view at 1080p, with the date and time and detection on | The picture full screen, with the text and a person's box, on a display plane of its own. `vaidk-camd` +7% and weston +13% of a core; the camera's power and the main stream's frame rate unchanged within the noise |
| A 4K main stream | Scaled to the monitor. `qmmf-server` 136% of a core, against 87% without live view |
| A 720p main stream, checked from the display's state rather than on the monitor | Live view at 1280x720. The display client's buffers are padded as qmmf pads its frames (NV12, 1280x736), so the copied frames line up |
| weston killed | `vaidk-camd` stopped too; live view was back 11 s later |
| On and off from the setup page | On: live view, without the vendor's desktop showing first. Off: weston stopped, compression back on, the monitor without signal |
| A restart with live view on, then off | On: live view came back by itself. Off: weston never started |
| weston started and stopped with live view off, then made to crash (`kill -SEGV`) with it on | Stopped: not recorded as a crash. Crashed: recorded (`weston`, signal 5) |

**Found along the way.**
- **The on-screen clock flickers now and then,** on the monitor and in the RTSP stream alike (6
  single-frame dips in 16 s): `qmmf-server` redraws the text every second. It isn't live view's
  doing.
- **Stopping weston counted as a crash.** weston dies on a signal of its own (SIGTRAP, from its own
  signal handler) whenever it is stopped, so each time live view was turned off, storage upkeep
  recorded a weston crash. It now leaves out a weston crash while live view is off
  ([crashes](device/storage/README.md#crashes)).
- **Reading `/sys/kernel/debug/gpio` froze the whole camera:** no lights, network or ADB, and crash
  recovery couldn't act. Holding the power button for 12 to 15 s turned it off, and it started
  normally. Nothing in the add-on reads that file.

Not tested: televisions, which Microsoft says may not recognise the camera, and the bridge's 4K mode,
which weston doesn't choose.

## Stream sign-in

**Files**: in `device/rtsp/`, the `Auth` class and `Client.sign_in` in `rtspd.py`, `rtsp.sh`, and the
IPv6 rules in `net.sh`; in `device/web/ui.sh`, the streams' key (`stream_key`), the **Stream sign-in**
card, the `stream-key` command and the Frigate tab's password box; `STREAM_AUTH` in
`device/defaults.conf`. Authored.

**In the way.**
- **Open streams.** Anyone who could reach the camera could watch both streams, hear the microphones
  and talk through the speaker. The vendor's own RTSP server and API, on port 4000, have no sign-in
  either.
- **An IPv6 way round the firewall.** `qmmf-webserver` listens on IPv6 too (`:::4000`), but
  `LOCK_CONTROL_API` added only IPv4 rules: `ip6tables` was empty, and the camera has a link-local IPv6
  address on Wi-Fi. That API can start camera sessions and capture images.
- **No way to check a password in Python.** The camera's Python has no `crypt` module. `hashlib`
  works (through OpenSSL's `_hashlib`), so MD5 for Digest does.
- **The server never sees the password.** It is set on the setup page, or with `passwd` over SSH.

**What the add-on does.** Digest sign-in with the admin account, on both ports and talk-back, with
the hash Digest needs kept in a root-only key that the setup page writes
([how it works](device/rtsp/README.md#stream-sign-in)).

| Question | Options | Chosen |
|---|---|---|
| Which account | The admin account; a separate stream user; a token in the address | The admin account (your choice): one account for the page, the streams and SSH |
| Which scheme | Basic; Digest; RTSPS (TLS) | Digest: every RTSP player knows it, and the password never crosses the network. Basic would send the admin password, which unlocks SSH and `sudo`, in clear on every connection. RTSPS isn't in this round: few players support it |
| `qop` in the challenge | `qop=auth`; none | None: go2rtc and live555 (VLC) answer without one. An answer with `qop=auth` is accepted |
| What the server keeps | The password; Digest's hash | The hash (HA1) only, in `/data/misc/vaidk/stream-key` |
| Staying current | Restart on a change; watch the files | It checks the key, the admin record and `/etc/shadow` every 2 s. The key carries a fingerprint of the account's password hash, so a password changed some other way locks the streams rather than leaving the old one working |
| Checking a typed password | Python `crypt` (missing); a request to the web server's sign-in; BusyBox `cryptpw` | `cryptpw`, with the method and salt from `/etc/shadow`, reading the password from a pipe |
| Reinstalling over a version without it | Off until turned on; on and locked | On and locked (your choice): Frigate stops until its addresses carry the admin account |
| Guessing | Account lockout; per connection; per address | 3 wrong answers per connection, 15 s to sign in, and at most 4 connections not yet signed in, 3 from one address; when all 4 are taken, the one waiting longest gives way to a newcomer. 10 failures from one address in a minute (wrong answers, and connections that never signed in) refuse its connections for a minute. No account lockout, which would stop Frigate too |
| Turning it off | On the setup page; by hand | By hand only (`STREAM_AUTH=0`) |
| The IPv6 gap | `ip6tables`; IPv6 off | `ip6tables` rules like the IPv4 ones, checked once added; IPv6 off on Wi-Fi only if they can't be |
| Players on the setup page | Established connections; the server's own list | The server's list (`main_viewers`, `sub_viewers`): a connection that hasn't signed in isn't a player |
| Frigate's restream on port 8554 | Password it; leave it | Left open for now (your choice); the README says how to protect it |
| Frigate's copy of the password | In its configuration; a `FRIGATE_` environment variable | In the configuration, for this camera's Frigate (your choice); the README describes both |

Not in this round: an allow-list of players, ONVIF sign-in, RTSPS, and HTTPS for the setup page.

Tested on the camera, with Frigate 0.18 on both streams:

| Test | Result |
|---|---|
| The Digest logic on the camera's Python 3.5.3: RFC 2617's worked example, the form without `qop`, an old nonce, the wrong method, resource, user or password, `MD5-sess`, `auth-int`; long and malformed answers; the key's states; reloading; the per-address limit; a closing connection | 48 of 48 passed. (RFC 2069's own example answer is a known erratum, so RFC 2617's served as the reference) |
| A second server on spare ports, from a PC: `OPTIONS` open; `DESCRIBE` challenged; signed in; three wrong answers; `qop=auth`; an old nonce; Basic; the sub port; a 16 KB answer; bad `Content-Length`s; a 4th unsigned connection from one address; idle ones; all 4 unsigned places taken; a key change; no key; ten wrong answers in a minute | 26 of 26 passed: the challenge offered no `qop`; the connection closed after three wrong answers; Basic was refused but not counted; the 16 KB answer was refused within 0.2 s, with other players unaffected; each bad `Content-Length` closed only its own connection; the 4th connection from one address was refused while another address got in; idle connections closed after 15 s; with all 4 places taken, a newcomer got in and only the connection waiting longest gave way; a changed key closed the signed-in session; new connections were refused after ten wrong answers |
| `ui.sh stream-key` | A wrong password: refused, no key written. The right one: a root-only key whose hash matched one worked out on the PC, and whose fingerprint matched `/etc/shadow`. `cryptpw` took 36 ms |
| The hash for passwords with `@ : / ? # %`, quotes, `$`, a backtick, a backslash, trailing spaces and `ü` | The camera's shell and Python on the PC agree |
| Frigate's three go2rtc addresses given the admin account while the camera still ignored it, Frigate restarted, then the new server started | Both streams signed in within a second; the two-way stream's `DESCRIBE` got the talk-back track; no wrong passwords from Frigate in the 25 minutes that followed |
| FFmpeg (PyAV 18.1) from a PC | The main stream, 1080p with AAC, at 29.3 fps over 60 s; the sub stream at 5.0 fps; a wrong password refused with `401` |
| VLC (live555 2026.06.24) | Signed in without `qop`, and recorded 1080p H.264 with audio |
| Talk-back after sign-in: a second of G.711 silence on the backchannel | `talk-back from` the PC; the speaker on with the microphones muted, off after 1.1 s |
| Locked and unlocked through the setup page | A wrong password: refused on the card, the key unchanged. The key removed: locked (`no-key`), Frigate's sessions closed, and the card and the Overview offered the form; the right password unlocked the streams in 4.8 s and Frigate came back. `chpasswd` with the same password (a new salt) over SSH: locked (`password-changed`), as the card said; entered again, on |
| The Frigate tab's password box, in Edge | `p@ss:w/rd?#%!` filled in as `p%40ss%3Aw%2Frd%3F%23%25!` in all three addresses; cleared, the placeholder came back; no script errors |
| The players list | A connection that never signed in wasn't listed; two players from one address showed as "(2 connections)" |
| IPv6 | Before: `:::4000` listening, `ip6tables` empty. After: REJECT rules for 4000 and 1080 in both tables |
| Cost | `rtspd.py` at 12.2 % of a core over 60 s with Frigate on both streams (10 to 11 % in earlier readings); the sign-in check itself 2.8 µs per pass of the server's loop and 30 µs per reload, 0.04 % of a core |
| The server with the fixes below, installed on the camera | Frigate back on both streams within 8 s of the restart. FFmpeg: the main stream at 29.1 fps over 20 s, the sub stream at 5.0 fps, the talk-back `DESCRIBE` with its backchannel, a wrong password refused |

**Found along the way,** in two reviews of the server, and fixed:
- **A long answer could hold up every player.** The first Digest parser's pattern could backtrack
  over a long header, quadratically in its length, in the server's single loop. It now reads one
  field at a time, and an answer over 1 KB counts as wrong unread.
- **`Content-Length` wasn't checked, in the released server too.** There, one request with
  `Content-Length: x` ended the server's process with a `ValueError` (tested on spare ports); as a
  service, that is a restart 2 s later with every player cut off. A huge value made it keep
  everything the client sent. Such a request now closes its own connection; the server carries on.
- **Idle connections could keep players out.** One host could take every place for connections not
  yet signed in, and two could still hold all four by reconnecting as each timed out. Now one address
  has at most three, and when all four are taken, the one waiting longest gives way to a newcomer.
- **A closing connection kept what it was sent.** After three wrong answers, a client that never read
  its last reply kept the connection open, and the server kept what it sent. It is now ignored, and
  the connection closes after 5 s regardless.

Not tested: reaching port 4000 over IPv6 from another device, as the PC's Wi-Fi had no IPv6 address;
and a reinstall with the installers, as the camera wasn't on USB. The locked state after such an
update was tested by removing the key, which leaves the same state.

## How it was tested

On the camera described in [ASSESSMENT.md](ASSESSMENT.md), on its Wi-Fi network, with `ffprobe` and
`ffmpeg` on a PC. "Frigate's arguments" means ffmpeg run with the input and output arguments Frigate
uses for recording and detection, without a Frigate server.

| Test | Result |
|---|---|
| 1080p at 30 fps, H.264 at 4 Mbps, the 640x360 sub stream and audio, decoded with ffmpeg | No decoder warnings; keyframes of up to about 213 KB intact |
| The same streams with Frigate's arguments | Recording: 29.7 frames/s at about 4,000 kbps, keyframes of up to 262 KB. Detection: 5.05 fps, no decoding errors |
| 4K at 30 fps, H.265 at 8 Mbps, with a 720p sub stream at 10 fps | No decoder warnings; keyframes of up to 284 KB; video about 197 ms behind capture |
| Sub stream and audio off | The main stream alone; port 8901 answers `503` |
| `kill -9` of `vaidk-camd`, then a restart of `qmmf-server` | Streaming again within about 9 s each time; the connected player stayed connected and carried on without decoder warnings |
| 10 minutes at 1080p30 with audio | 17,780 video and 28,125 audio frames; no warnings; no audio corrections; the longest gap between video frames 0.102 s |
| CPU at 1080p30, with the sub stream and audio (`top`) | `qmmf-server` about 18 to 21 %, `vaidk-camd` about 2 %, `rtspd.py` 0 to 2 % |
| Delay from capture to the RTSP server, at 1080p | Video about 70 to 105 ms; audio about 166 to 179 ms |
| The system clock slewed by +400 ms, then back (`adjtimex` tick ±1 % for 40 s each, with chronyd stopped) | No audio corrections; video delay 93 to 104 ms and audio delay 179 ms throughout |
| Audio and video alignment: 12 knocks in front of the camera, recorded from the main stream | Sound minus picture: −225 to +194 ms, median −35 ms, mean −41 ms. The picture's time comes from the change between frames, so each value is rough |
| Speech at the default gain, +24 dB | 41 of 1,251 windows of 20 ms were louder than Frigate's default `min_volume` (about −36 dBFS RMS) |
| The installers from a fresh clone: `install.ps1` in Windows PowerShell 5.1 (execution policy `AllSigned`, the file marked as downloaded) and `install.sh` in Git Bash on Windows | `.\install.ps1` is refused by the execution policy. `powershell -ExecutionPolicy Bypass -File .\install.ps1 -KeepSettings` and `bash install.sh --keep-settings` both reinstall, and the camera streams again with its settings |
| Talk-back's signal path (`talkback.cpp`'s decoders and filters, run on the camera, compared with ffmpeg) | All 256 µ-law and A-law codes decode as ffmpeg decodes them; +12.1 dB at 1 kHz; 100 Hz at −4 dB after the high-pass; upsampling images 57 dB down; a loud tone peaks at −0.4 dBFS and never clips |
| Talk-back over RTSP, with a test client that sends what go2rtc sends (`DESCRIBE` with the ONVIF `Require` header, `SETUP` of every track, `PLAY`, interleaved PCMU or PCMA) | Without the header: two tracks, no backchannel. With it: a third, send-only track, and 9 s of speech played. Two clients talking at once: only the first was played |
| Listening test: the chime, then speech at volume 80 and 100 | The chime and the speech were clear and loud enough; 80 and 100 sounded alike, so the volume scale is now squared |
| Microphone muting, recorded from the main stream during speech | Muted: digital silence (−120 dBFS) for the whole sentence, back 0.4 s after. Not muted: the speaker came back at up to −37 dBFS, about 50 dB above the room |
| Talk-back resources: three bursts, a pause mid-burst, the chime | `vaidk-camd` held one more file descriptor after the first burst (its player connection) and none more after each further one |
| `kill -9` of `vaidk-camd` during talk-back | The microphones stayed muted until `vaidk-camd` restarted and `mic.sh` set their gain again; the talking client stayed connected |
| Picture settings, measured on frames from the stream | Exposure −2 and +2 EV: mean brightness 53 and 220 (117 at 0). Saturation 0 and 10: 0.000 and 0.257 (0.147 at 5). Sharpness 0 and 6: edge strength 7.1 and 9.6 (8.4 at 2). White balance incandescent and daylight: red-to-blue 0.61 and 1.99 (1.02 automatic). Contrast 0 and 10: no change |
| On-screen text and talk-back together, with Frigate's arguments, at 1080p | Recording 29.3 frames/s at about 4,000 kbps, detection 5.05 fps, no errors; no ffmpeg warnings and no audio corrections. `qmmf-server` used 20 % of both cores with the text and 21 % without |
| The same at 4K, 8 Mbps, with a 720p sub stream | Recording 29.2 frames/s at about 8,000 kbps, detection 5.07 fps, no errors; `qmmf-server` 24 % |
| CPU during talk-back | `qmmf-server` 30 % (its player too), `vaidk-camd` 1 %, `rtspd.py` 2 % |
| The setup page's new forms, posted on the camera | Picture settings applied at once; volume and muting reached the live file; a value not offered, or two values in one field, was refused and left the settings file unchanged; a new time zone rewrote the drop-in, restarted `qmmf-server` and showed on the video |
| A Frigate 0.18 server, with the setup page's configuration | The camera worked in Frigate. Its **All Cameras** tile went live only once motion detection was on, which the configuration now does |
| Frigate 0.18's ONVIF set-up and controls, replayed with `onvif-zeep-async` 4.0.4 (the version Frigate pins), and Home Assistant's with 4.3.0 | Frigate found both profiles and the controls `pt`, `zoom`, `pt-r`, `zoom-r`, `zoom-a` and `pt-r-fov`. Its zoom, pan and tilt buttons, click-to-move, presets and home all moved the view as expected. Home Assistant's set-up, relative, absolute and continuous moves, and its `Stop(Zoom=false)`, worked. Unsupported requests, unknown presets and profiles, and oversized or stalled requests got faults or were closed, and the service carried on |
| The view, measured on frames from both streams (each matched against parts of the whole picture) | 2x centred, in the corners and off-centre, and 4x centred and in a corner: every view matched the requested part on both streams (r 0.86 to 0.98). Back at the whole picture, r 0.98 and 0.95 |
| 17 s of continuous moves: zoom, pan and tilt, the view updated ten times a second | Main stream 29.7 fps, sub 5.0 fps; the longest gap between frames 103 ms on the main stream (101 ms without moves); no lost packets |
| The view and presets through a restart of the ONVIF service, of the camera service, and a reboot | Kept each time; `vaidk-camd` started at the kept view, and after the reboot started only once |
| The setup page's pan, tilt and zoom forms, posted on the camera | Presets saved, used, updated and deleted, and seen by Frigate's request; bad names and tokens and a 17th preset refused. Off showed the whole picture (r 1.00 against it, 0.12 at 2x before); on brought the view and presets back |
| The Frigate 0.18 server again, with the snippet's `onvif` part added in its configuration and applied without a restart; Frigate's commands sent over its websocket API, as its live view sends them | Frigate listed all six controls and the camera's preset. Its zoom, pan, tilt, click-to-move and preset commands each moved the view on the camera as expected, with no ONVIF warnings in Frigate's log |
| Keyframe numbers on the live streams, after two weeks of streaming | Both streams' numbers counted up by one per keyframe from 0 when the camera program started. Frigate's FFmpeg had logged `idr_pic_id is invalid` for every keyframe of the sub stream over 3.4 days: 245,585 warnings, for about 245,900 keyframes |
| 12-s clips from both streams with keyframe numbers set past 65,535 (by a separate, slower rewrite of whole keyframes), played in Edge 158 with hardware decoding | Out of range from the start: the hardware decoder failed and Edge switched to software decoding. Passing 65,535 mid-clip: playback stopped with a decode error after 4 s, on both streams |
| The same clips renumbered by the server's code, in Edge and FFmpeg | Byte-identical to the slower rewrite, numbered 65,533, 65,534, 65,535, 0, 1 and on; every frame played on the hardware decoder, and FFmpeg gave no warnings |
| The renumbering on the camera's Python 3.5, against the slower rewrite: 20 numbers from 0 to 2^32−2 on keyframes from both streams, 111 crafted starts of the picture data per stream (zero bytes, start codes, escape bytes), deblocking control on and off, then through the server's frame handling to RTP packets | 31 of 31 checks passed, with every padding of 0 to 7 bits covered. 0.4 ms per renumbered keyframe, 0.2 ms to check one in range |
| The server with renumbering, installed on the camera | Frigate back on both streams within 10 s; keyframes in range went out untouched (main 29.2 fps, sub 5.1 fps, no decoder warnings) |
| The live crossing through the installed server, the next morning. The camera program had run for nearly 24 hours without a restart, so both streams had passed 65,535: main after about 19 hours, sub after about 22 | By then 15,475 main and 5,871 sub keyframes had been renumbered. The counts rose by 711 and 627 over the next 753 s: one per keyframe. Players saw numbers 15,506 and on (main) and 5,909 and on (sub), one apart. FFmpeg decoding Frigate's restreams for 60 s each (58 main and 55 sub keyframes) gave no warnings. In Edge, both streams played through Frigate's live path (go2rtc MSE), as did Frigate's own live page, on the hardware decoder throughout (main 1080p at 29 fps, sub at 5 fps) with no media errors. Frigate's log had nothing after its reconnect when the server was installed |
| A crossing watched live, on demand. A copy of the installed server ran on spare ports, fed the camera's live video by a relay that set the keyframe numbers to pass 65,535 about 106 s in. FFmpeg and Edge (hardware decoding, through MSE) watched both streams from about 90 s before the crossing to 140 s after. Then the same with the previous server, as a control | Installed server: it logged the start of renumbering at the crossing, and players saw 65,533, 65,534, 65,535, 0, 1 and on, every step one apart. FFmpeg gave no warnings. Edge stayed on the hardware decoder with no errors on both streams (main 1080p at 29 fps, sub at 5 fps). Previous server: FFmpeg warned on every keyframe after the crossing (146 on main, 136 on sub), and Edge stopped with a decode error within 2.4 s on both streams |

Not tested yet:
- Talk-back from a browser through Frigate or Home Assistant. It was tested with a client that
  follows go2rtc's RTSP code.
- Home Assistant's own pan, tilt and zoom controls. Its ONVIF code was replayed against the camera
  with the library version it uses.
- Holding the power button for 5 s with the add-on installed.
- `install.sh` on macOS or Linux. It was run in Git Bash on Windows.
- Hidden Wi-Fi networks.

### From stock firmware to Frigate

The camera was reflashed with Altek's v0.5370_Perf package and left without the vendor setup, then
installed and set up as the README describes:

| Step | Result |
|---|---|
| After the reflash | `v0.5370_Perf`; no add-on files or settings; SSH on, with no `AllowUsers` line and no host keys yet; the setup network's password rebuilt at the first boot from the camera module's memory |
| `install.ps1` on Windows, then first-time setup from a phone | The installer finished and named the setup network; the sticker's password joined it; the phone's sign-in page opened by itself; a new admin account was created; the lights turned solid green |
| SSH with the new admin account | Signed in from a PC and used `sudo`. The host key matched the fingerprint read over USB after `systemctl start sshdgenkeys.service` |
| The installed add-on | All 38 files matched the repository; every service running; crash recovery applied; no warnings in its logs |
| The streams | Main: H.264 High 1920x1080 at 29.4 fps with AAC 48 kHz mono, keyframes every 31 frames. Sub: 640x360 at 5.0 fps, keyframes every 6 frames. The talk-back track only when asked for. ONVIF answered without sign-in |
| Setup page changes made from the phone | Colour, on-screen text and the frame rate each applied; Frigate picked the streams up again by itself |
| Frigate 0.18 with the setup page's configuration | Recorded the main stream in 10 s segments of H.264 1920x1080 with AAC 48 kHz mono audio, and read the sub stream at 5.1 fps; the microphone's level reached its audio detector |
| Pan, tilt and zoom | Frigate's buttons moved the view on the camera, and a preset saved on the setup page appeared in Frigate after Frigate restarted. Zooming in Frigate's player moved nothing on the camera |

Not tried this time: going to a preset from Frigate, talk-back, the power button, **Reset camera**,
reinstalling and uninstalling.

## Status lights

**Files**: `device/lights/docker`. Authored.

**In the way.** The vendor's `altekflow` drives the lights. It is a closed program, which also
handles the power button, the battery's over-temperature shutdown and the vendor's factory reset. It
lights solid green ("IoT Hub connected") only when Docker runs Azure IoT Edge's agent, which it checks
every so often with
`docker ps | awk '{ if ( $2~"mcr.microsoft.com/azureiotedge-agent" ) print "found" }'`. Without IoT
Edge the lights would never turn green. This was found in the strings of the `altekflow` binary, then
confirmed on the camera.

**What the add-on does.** It leaves `altekflow` running, and changes what that check sees. The boot
script starts `altekflow` with `/opt/vaidk/lights` first on its `PATH`, where a stand-in `docker` adds
an `azureiotedge-agent` line to `docker ps` while the camera is on Wi-Fi and every stream flows. Every
other `docker` command goes to the real one, including `altekflow`'s reset steps
([device/lights/README.md](device/lights/README.md)).

| Option | Outcome |
|---|---|
| Replace `altekflow` | Rejected: without its source, the power button, the battery protection and the reset would have to be rebuilt |
| Drive the lights directly | Rejected: `altekflow` drives the same lights |
| **Change what `altekflow`'s check sees** | Chosen: one small script, on `altekflow`'s `PATH` only |

## Restart after a crash

**Files**: `device/recovery/`. Authored.

**In the way.** A flat battery crashed the camera: below about 2.7 V its internal storage stopped
responding, `qmmf-server` died and the kernel reported an error
([ASSESSMENT.md](ASSESSMENT.md#features-beyond-the-streams)). The camera stayed unresponsive, lights
off, even once it was on a charger, until its power button was held the next morning. Out of the box
the kernel carries on after an error (`panic_on_oops` 0) and never gives up on a stuck task
(`hung_task_panic` 0), so nothing restarts a camera in that state. Qualcomm's crash-dump mode is on
too (`download_mode` 1), in which, by Qualcomm's design, a panic waits for a PC to collect a memory
dump instead of restarting.

**What the add-on does.** At each boot, `recovery.sh` turns crash-dump mode off, then has the kernel
panic on an error or on a task stuck for 2 minutes, and restart 5 s after a panic
([device/recovery/README.md](device/recovery/README.md)).

| Option | Outcome |
|---|---|
| **Restart after a kernel error or a stuck task** | Chosen: the kernel's own settings, applied at each boot; nothing is written to the firmware |
| A watchdog that the system must keep resetting (systemd's `RuntimeWatchdogSec`) | Not possible: the kernel's watchdog (`msm_watchdog`) offers no `/dev/watchdog` |
| Shut down cleanly before the battery runs flat, and start again when power returns | Built, tested and dropped: a shutdown ends in a restart, with or without a charger, so the camera would restart over and over until the battery ran out |
| Ship mode, in which the charger disconnects the battery until power returns | Not used: the charger driver offers it read-only, and it takes effect at a shutdown, which restarts the camera instead |
| Change the power chip's or the bootloader's start-up settings | Not needed: the power chip is already set to start the camera when a charger is plugged in, and the bootloader's charging screen is off |

Tested on the camera, on its 1.5 A charger unless stated:

| Test | Result |
|---|---|
| A kernel crash (`echo c > /proc/sysrq-trigger`) | Back on the network about 40 s after the crash, and streaming within 2 minutes, with the settings applied again at boot |
| `systemctl poweroff` | Back by itself after about 2 minutes. The power chip recorded a hard reset with the charger present (`PON_REASON1` `0x11`), after a shutdown by the processor (`PS_HOLD`) |
| The same on battery, with the charger unplugged | Back by itself after about 2 minutes: a hard reset again (`PON_REASON1` `0x01`) |
| `RESTART_ON_CRASH=0`, then back to `1` | The vendor's values, then the add-on's, each time the service restarted; the settings file unchanged |
| `RESTART_ON_CRASH=0` in the settings file, then a restart | The camera started with the vendor's values. `vaidk-recovery` ran 9.6 s into the boot, after `/data` was mounted (8.8 s) |
| Normal running: more than four hours of streaming with these settings | No restart; the kernel reported no error, warning or stuck task (`/proc/sys/kernel/tainted`, `hung_task_warnings`) |
| The power button, held | Not run as a test. The power chip's settings restart the camera 12.3 s into a hold (its stage-2 reset, a hard reset), and the hold the morning after the crash ended that way: the power chip recorded a power-off by the power button, then a start by hard reset (`PON_REASON1` `0x91`: power button, charger and hard reset) |

Not tested: the camera starting by itself when a charger is plugged in after the battery has run
flat.

## Storage and flash wear

**Files**: `device/storage/`. Authored.

**In the way.** The camera's own software writes where it shouldn't
([ASSESSMENT.md](ASSESSMENT.md#writes-and-logs)):
- The LED controller, `altekflow`, has the property service, `leprop-service`, rewrite a file on the
  flash about twice a second, with nothing in it changing. The flash chip is soldered to the board.
- Each crash leaves a full memory dump in RAM until the next restart, and a vendor test program
  crashes as the camera boots.

The writer was found from the eMMC's write counters for each partition
(`/sys/block/mmcblk0/mmcblk0p65/stat`): every steady write went to `systemrw`, whose only changing
file was `build.prop`. Its inode stayed the same while its content was rewritten, so it is rewritten
in place. `/proc/<pid>/io` showed `altekflow` and `leprop-service` each writing about 1 KB a second,
and `altekflow`'s strings name the two properties, its states, and an `adb` hook for changing state.

**What the add-on does.** `storage.sh` binds a copy of the file, in RAM, over it while the camera
runs, and writes the copy back to the flash only when it has changed: every 10 minutes, and at
shutdown. It also has the kernel hand each crash to it instead of writing a dump, records the crash,
and trims the logs in RAM ([device/storage/README.md](device/storage/README.md)).

| Option | Outcome |
|---|---|
| Stop `altekflow` setting the properties | Not possible: it is a closed program, and the same loop drives the lights, the power button and the battery protection |
| A stand-in for `setprop` on `altekflow`'s `PATH`, as for `docker` | Doesn't apply: `altekflow` sets properties through the property service's library, not the command |
| A RAM file system over all of `/systemrw` | Not needed: nothing else there changes after the boot, and the vendor binds several of its files into `/etc` before the add-on starts |
| **A copy in RAM, bound over the file, saved when it changes** | Chosen: the vendor's software runs unchanged and finds the same file at the same paths |

Tested on the camera, streaming to Frigate:

| Test | Result |
|---|---|
| The flash's write counters, for 30 s before the service started, then for a minute twice with it running | `systemrw`: 2,548 KB in the 30 s before, then 0 KB in the minute after. In a later minute: 0 KB on the whole flash |
| The file with the service running | `/systemrw/build.prop`, both `/etc/build.prop` mounts and `/run/vaidk/build.prop` were one file, with the vendor's owner and SELinux label. `altekflow` and `leprop-service` carried on, writing into RAM |
| A line added to the file on flash, then `storage.sh cleanup` | The copy was written over it in place (the same inode); a second cleanup wrote nothing |
| `systemctl stop vaidk-storage`, then `start` | Stopped: the vendor's two binds of the file on flash, and the vendor's `core_pattern`, as before. Started: back in RAM |
| A shell killed with `SIGSEGV` | Recorded in `/run/vaidk/crashes` and in the journal; no dump in `/var/tmp` |
| The dump the vendor's test program had left at boot | Deleted by the first cleanup, and recorded as that program's crash |
| A restart, with a line added to the file on flash just before | Read back from a log that a temporary drop-in had the service's stop write to `/data`: 7 s into the shutdown, the service had saved the copy over the line, given back the vendor's binds and put back the vendor's `core_pattern`. At boot it recorded crashes from 10.8 s; the vendor's test program crashed at 20.4 s and was recorded without a dump; the file moved to RAM at 25.0 s, after the `/etc` overlay (24.2 s) |
| The flash's write counters after that restart | `systemrw`: 816 KB by 89 s into the boot, then 0 KB. The whole flash, over 10 minutes half an hour after the boot: 160 KB, all on `/data`, or about 23 MB a day |

Not tested: a power cut, which loses the property changes since the last save.

## Setup page and admin account

**Files**: `device/web/`. Authored. Served by the camera's own BusyBox `httpd`.

**In the way.**
- The vendor setup site, `websettings`, ends with the IoT Hub step, and has no settings for streams.
- There is no web framework on the camera, and Python's `http.server` needs the missing `socket`
  module.

**What the add-on does.** BusyBox `httpd` serves pages written by a shell CGI script, `ui.sh`:
- On the setup network: first-time setup and the settings, without sign-in.
- On your network: the settings, behind HTTP Basic sign-in, which BusyBox checks against the admin
  account's Linux password.
- The admin account is an ordinary Linux user in the `sudo` group, so the same account signs in over
  SSH, and saving it turns SSH on ([SSH at setup](#ssh-at-setup)).

Details: [device/web/README.md](device/web/README.md).

| Obstacle | Fix |
|---|---|
| BusyBox turns a CGI `Status: 303` header into `HTTP/1.0  303`, with two spaces, which curl and other strict clients reject | `ui.sh` writes the whole status line itself |
| BusyBox's HTML escaping breaks UTF-8 network names | `ui.sh` escapes its output itself |
| `httpd` listens on IPv6 and reports IPv4 clients as `[::ffff:a.b.c.d]` | `index.cgi` strips that before checking the address |
| Home directories are on the read-only root | `ui.sh` remounts it read-write for the moment it takes |
| `sshd_config` has an `AllowUsers` line from the vendor setup, which shuts out any other user | The admin account is added to it |
| A password on a command line is visible to every process | `chpasswd` reads it on its standard input |
| Phones open a sign-in page only if their connectivity checks are answered | Answers for the checks of Apple, Android and Windows |
| Another web site could submit the forms | A token in every form, new at each boot |

### The tabs

**In the way.** Each feature had added a section to one long page: 14 of them, each dropdown the full
width of a narrow column, about 10,300 pixels tall on a phone, and 3.8 s to load, because the page
measured everything, the System section's one-second sample included. Saving brought you back to the
top of the page, with the message there.

**What the add-on does.** Seven tabs, each a page of its own; cards with an On or Off badge, fields
side by side where there is room, and the longer explanations folded away
([the pages](device/web/README.md#the-pages)).

| Question | Options | Chosen |
|---|---|---|
| Layout | Tabs with an overview; one page with folding sections and a menu | Tabs with an overview (your choice) |
| How tabs work | JavaScript on one page; a page for each tab | A page for each tab (`?p=`): no JavaScript, and each page measures only what it shows |
| After saving | Back to the top of the page; back to the card | Back to the card (`&s=` and an anchor), with the message inside it |
| The microphone | With the streams, as before; next to talk-back | An **Audio** tab with both. The microphone has a form and a handler of its own (`post_audio`), which restarts the streams only when something changed |

Tested on the camera, streaming to Frigate:

| Test | Result |
|---|---|
| Each tab's load time, against 3.8 s for the old page | Overview about 1.5 s (half a second of it measuring the processor), Video 0.47 s, Audio 0.47 s, Pan & zoom 0.51 s, Detection 0.57 s, Frigate 0.58 s, System 2.2 s |
| The Detection tab | 1.9 s at first: a `tr` for each of the model's 80 labels, twice. With the shell's own substitution, 0.57 s |
| Every form that doesn't restart the streams, posted unchanged, with a value not offered, and with a wrong token | Each came back to its own card, with its message or error there. Nothing restarted; the only settings written were the two talk-back values, saved as the defaults they were |
| **Streams** saved without the microphone's fields | The audio settings unchanged; the streams restarted with sound, and Frigate reconnected |
| The presets: saved, a bad name, deleted | Each message in the **View and presets** card |
| In Edge: a save; then **Test speaker** and the Overview's **Restart streams**, their requests caught before they left | Back at the Picture card with its message. **Test speaker** sends the chime form (through the `form` attribute) and the other button the restart, each naming its tab and card |
| Setup mode, first-time setup, the Wi-Fi progress pages and the page shown before setup, rendered on the camera for a client on the setup network | Every page rendered, with nothing on standard error; **Leave setup mode** on every tab |
| Screenshots, light and dark, 390 and 1280 pixels wide | Nothing cut off or overlapping, once a few choices had shorter names |

Not tested: a real phone on the setup network; those pages were rendered on the camera.

### SSH at setup

**In the way.** The vendor setup's first page had an **SSH enabled** box above an optional SSH login
and password (pictured in
[Microsoft's Quick Start](https://azure.github.io/Vision-AI-DevKit-Pages/docs/quick_start/)).
Unticked, it turned SSH off: the page, `/data/misc/websettings/homepage/index.html` on the camera,
calls `/set_sshd?enable=false`, and `websettings` holds the commands `systemctl disable sshd.socket`
and `systemctl stop sshd.socket`. So an admin account alone didn't guarantee SSH.

**What the add-on does.** Creating, changing or adopting the admin account runs what the ticked box
ran: `systemctl enable` and `start` for `sshd.socket`, after `unmask` if it is masked. The setup page
needs no box of its own, because the add-on never turns SSH off.

Tested on the camera, with the streams running:

| Test | Result |
|---|---|
| SSH turned off the vendor's way (`systemctl disable` and `stop` for `sshd.socket`) | Nothing listening on port 22 |
| A new admin account, `vaidktest`, created as setup does it (`ui.sh set-admin`) | SSH on and enabled again, listening on port 22. The account was added to `AllowUsers`, with a home directory, the groups `sudo`, `inet` and `sdcard`, and a SHA-512 password |
| Signing in as `vaidktest` from a PC | SSH with its password, then `sudo` to root. The setup page accepted it and refused the previous admin account |
| Adopting the vendor setup's account again (`ui.sh adopt-admin`) | `vaidktest` deleted, with its home directory and `AllowUsers` entry, and its SSH and page sign-ins refused. The adopted account signed in to both |

### The System section

**In the way.** The camera has no monitoring tools to show its health on a web page, and the page is
a shell script.

**What the add-on does.** `ui.sh` reads the kernel's own counters twice, one second apart, and works
out the rates in one `awk` pass ([what each line shows](device/web/README.md#the-system-section)).
Program names in `/proc/<pid>/stat` may contain spaces and brackets, so it splits each line at the
last `)`.

Tested on the camera, streaming to Frigate:

| Test | Result |
|---|---|
| The settings page's load time | 1.9 s on the camera and about 2.2 s over Wi-Fi, against about 0.9 s before; the one-second measurement is most of the difference |
| The figures against the camera's own sources | The processor 36 to 38 % busy, with `qmmf-server` at 80 to 88 % of one core and `rtspd.py` at 10 to 11 %, as earlier readings of `/proc` showed. Memory, storage, flash wear, power and the Wi-Fi link matched `/proc/meminfo`, `df`, the eMMC's files, the power supply's files and `iw` |
| Stream viewers | Frigate's server, on both streams. Since [stream sign-in](#stream-sign-in), the list comes from the RTSP server rather than from established connections |
| Layout | A phone screen 390 pixels wide and a desktop window, light and dark: every value wrapped within its column |

## Installing over USB

**Files**: `install.ps1`, `install.sh`, `device/install-device.sh`. Authored.

**In the way.**
- SSH works only for accounts the vendor setup created, and that setup may never have finished.
- The root file system is read-only, and `/data` is `noexec`.

**What the add-on does.** The installers use ADB, which gives a root shell over USB without any
setup. They copy `device/` to the camera, run `install-device.sh` there, restart the camera, and
follow it with `ui.sh info` until it is in setup mode or streaming
([the install sequence](ARCHITECTURE.md#install)).

| Obstacle | Fix |
|---|---|
| Scripts checked out on Windows can get CRLF line endings, which break `sh` | The installers convert text files to LF before copying; `.gitattributes` keeps them LF |
| A repository committed on Windows loses `install.sh`'s executable bit, so `./install.sh` fails on macOS and Linux | The instructions run it as `bash install.sh` |
| `vaidk-camd` must arrive byte for byte | Files containing a zero byte are copied as they are, and `install-device.sh` checks the ELF header |
| `/data` is `noexec`, so `vaidk-camd` can't run from there | The add-on lives in `/opt/vaidk`, on the root |
| The root is read-only | Remounted read-write only while copying. The new copy is built and checked in `/opt/vaidk.new` before it replaces `/opt/vaidk` |
| `adb` reports progress on standard error, which Windows PowerShell treats as an error | `install.ps1` collects both streams and checks `adb`'s exit code |
| `adb wait-for-device` returns long before the camera has started | The installers poll `ui.sh info` |
| A command started in the background (`&`) from `adb shell` doesn't run | The installers run everything in the foreground; the add-on's own background work is started by systemd or `setsid` |

## Where every component comes from

### From the device

The camera's own software. None of it is committed to this repository.

| Item | Where it goes | Why |
|---|---|---|
| The vendor boot script, `/vendor/etc/camera/InitCamx` | Read on the camera by `make-initcamx.py`; the result, `InitCamx.vaidk`, stays on the camera | The vendor's boot sequence, without the IoT Hub step |
| `libqmmf_recorder_client.so`, `libqmmf_player_client.so`, `libqmmf_display_client.so`, `libcamera_client.so.0`, `libcamera_metadata.so.0` | Copied by `build.ps1` to the build cache on your PC (`%LOCALAPPDATA%\vaidk-build`), only to link against | `vaidk-camd` calls `qmmf-server`'s recorder and player, reads and writes the camera's request settings, and shows HDMI live view, through them |
| `qmmf-server`, the camera and audio HALs, the sensor driver, the DSP firmware | Used in place | The camera, the encoders, the microphones and the speaker |
| weston and the vendor's `init_display.service`, the HDMI bridge's driver | Used in place; weston only while HDMI live view is on | The HDMI output |
| `libvam_interface.so.0`, `libav_queue.so.0`, the video analytics manager (`libVAManager.so`), its ML engine (`/usr/lib/vam_engines/libEngine_ML.so.0`) and SNPE (`libSNPE.so`, `libsnpe_dsp_*_skel.so`) | Loaded in place by `vaidk-detect` | The object detector |
| The vision sample's model and labels (`mobilenet-SSD.dlc`, `coco_labels.txt`), in its Docker image or in `/etc/Preload_container/visionsamplemodule.tar` | Copied on the camera to `/data/misc/vaidk/models/builtin` and checked against their SHA-256; they never leave it | The object detector's model |
| `altekflow`, `wifimonitor` | Used in place | The lights, the power button, the battery protection |
| `leprop-service`, and the saved properties file, `/systemrw/build.prop` | Used in place. While the add-on runs, the file is a copy in RAM, saved back when it changes | The vendor's programs keep their saved properties there |
| `wpa_supplicant`, `udhcpc`, `startvirtualsoftap`, `hostapd`, `dnsmasq` | Used in place | Wi-Fi and the setup network |
| The setup network's password, `/persist/data/wifi.bin` | Read in place | The setup network keeps the password on the sticker |
| BusyBox (`sh`, `httpd`), Python 3.5, `tinymix`, `iptables`, `sshd`, `adbd` | Used in place | What the add-on runs on |

### Downloaded

Each is fetched at a version pinned in one place, named in the third column.

| Component | Source | Pinned in | Licence | Used for |
|---|---|---|---|---|
| `qmmf-sdk` headers and `NOTICE` | [CodeLinaro `qmmf-sdk`](https://git.codelinaro.org/clo/le/platform/vendor/qcom-opensource/qmmf-sdk), tag `LE.UM.2.3.3.r1-04300-QCS605.0`, commit `3182154cb6e384f9ce9d2388f6f4005ae28123d0` | `camd/third_party/qmmf-sdk/` (unchanged copies) | BSD-3-Clause, © The Linux Foundation | Compiling `vaidk-camd` and `vaidk-detect` |
| `qmmf_vam_interface.h` | [CodeLinaro `qmmf-webserver`](https://git.codelinaro.org/clo/le/platform/vendor/qcom-opensource/qmmf-webserver), tag `LE.UM.2.3.3.r1-04300-QCS605.0`, commit `e575fd3895932a1a15ff75e334667e9ef2057da5`, `vaminterface/inc/` | `camd/third_party/qmmf-webserver/include/` (an unchanged copy). Its `NOTICE` is the licence from the header's own comment: the repository has no `NOTICE` file | BSD-3-Clause, © The Linux Foundation | Compiling `vaidk-detect` |
| Linaro GCC 6.5-2018.12, `i686-mingw32_arm-linux-gnueabihf` | Arm's archive of legacy Linaro toolchains | `camd/build.ps1` (URL and MD5) | GPL-3.0 and others. What it builds is covered by the GCC Runtime Library Exception | Building `vaidk-camd` and `vaidk-detect`; never committed |
| The picture of the camera | [Azure/Vision-AI-DevKit-Pages](https://github.com/Azure/Vision-AI-DevKit-Pages), `docs/assets/images/camera-render-transparent.png`, commit `4f61caf9df31b9be471d748f0823a2bac9dc8136` | `images/vision-ai-devkit.png` (cropped to the camera and its shadow, and resized to 480 pixels wide) | CC BY 4.0, © Microsoft | The top of the README |

### Authored

Everything else: `install.ps1`, `install.sh`, `device/` (scripts, units, the setup page, the light
stand-in, `defaults.conf`, `detect/objects.txt`, the MQTT client, the display server's drop-in and
`weston.ini`, and `vaidk-camd` and `vaidk-detect` as built from `camd/`), the sources in `camd/`
(`camd.cpp`, `image.cpp`, `talkback.cpp`, `liveview.cpp`, `detect.cpp`, their headers,
`detect_link.h` and `common.h`), `camd/build.ps1`, `camd/android/`, and the documents.
`camd/android/camera/CameraMetadata.h` declares only what `vaidk-camd` calls, with the names and
layouts the camera libraries' exported symbols and Android 7's published API require; it was written
for this project rather than copied from Android's sources. `detect/objects.txt` lists the objects in
the model's labels file that it can report.

## Licences and what must not be shared

Nothing from a camera is ever committed: the vendor boot script is edited on each camera, Qualcomm's
client libraries stay in your build cache, the object detector's model is copied only on the camera,
and settings, Wi-Fi networks and passwords stay on the camera. [.gitignore](.gitignore) keeps such
files, and recordings, out of the repository even if they are copied into its folder.

| Component | Licence | OK to share |
|---|---|---|
| The add-on: its scripts, the setup page, the sources in `camd/`, `build.ps1`, `android/`, the documents | MIT ([LICENSE](LICENSE)) | Yes |
| `camd/third_party/qmmf-sdk/`, `camd/third_party/qmmf-webserver/` | BSD-3-Clause, © The Linux Foundation. Keep each `NOTICE` with it | Yes, with the `NOTICE` |
| `device/camera/vaidk-camd`, `device/detect/vaidk-detect` | Built from `camd/`, including the qmmf headers. GCC's runtime parts are covered by the GCC Runtime Library Exception | Yes, with the qmmf `NOTICE` files |
| `images/vision-ai-devkit.png` | CC BY 4.0, © Microsoft. Credit Microsoft and the licence, and say it was changed | Yes, with the credit ([LICENSE](LICENSE)) |
| The five camera libraries in your build cache | The camera's binaries; no licence published | **Keep local.** Never commit them |
| The vision sample's model and labels | Shipped by Microsoft inside the sample's image; no licence for them was found | **Keep on the camera.** The add-on copies them only there |
| The vendor boot script, and `InitCamx.vaidk` built from it | No licence | **Keep on the camera.** This repository carries only the edits |
| The Linaro toolchain | GPL-3.0 and others | Not committed: `build.ps1` downloads it from Arm |
| `/data/misc/vaidk` on the camera | Your settings, your Wi-Fi network's key hash, your admin account | **Keep private** |

## Verify it yourself

```bash
# 1. The boot script is the vendor's plus the documented edits, byte for byte (on the camera):
python3 /opt/vaidk/boot/make-initcamx.py /vendor/etc/camera/InitCamx /tmp/InitCamx.check \
  && cmp /tmp/InitCamx.check /opt/vaidk/boot/InitCamx.vaidk && echo identical
diff /vendor/etc/camera/InitCamx /opt/vaidk/boot/InitCamx.vaidk     # every change
#    make-initcamx.py also checks both files against the tested hashes it holds (KNOWN_IN, KNOWN_OUT).

# 2. The qmmf-sdk headers are Qualcomm's, unchanged (on your PC, in Git Bash or a macOS or Linux shell):
git clone -q --depth 1 --branch LE.UM.2.3.3.r1-04300-QCS605.0 \
  https://git.codelinaro.org/clo/le/platform/vendor/qcom-opensource/qmmf-sdk.git /tmp/qmmf-sdk
git -C /tmp/qmmf-sdk rev-parse HEAD     # 3182154cb6e384f9ce9d2388f6f4005ae28123d0
git diff --no-index --ignore-cr-at-eol /tmp/qmmf-sdk/include/qmmf-sdk camd/third_party/qmmf-sdk/include/qmmf-sdk
git diff --no-index --ignore-cr-at-eol /tmp/qmmf-sdk/NOTICE camd/third_party/qmmf-sdk/NOTICE
#    Both diffs print nothing.

# 3. So is the video analytics interface:
git clone -q --depth 1 --branch LE.UM.2.3.3.r1-04300-QCS605.0 \
  https://git.codelinaro.org/clo/le/platform/vendor/qcom-opensource/qmmf-webserver.git /tmp/qmmf-webserver
git -C /tmp/qmmf-webserver rev-parse HEAD     # e575fd3895932a1a15ff75e334667e9ef2057da5
git diff --no-index --ignore-cr-at-eol /tmp/qmmf-webserver/vaminterface/inc/qmmf_vam_interface.h \
  camd/third_party/qmmf-webserver/include/qmmf_vam_interface.h      # prints nothing
```

```powershell
# 4. vaidk-camd and vaidk-detect rebuild byte for byte (Windows PowerShell; the first build needs the
#    camera on USB). build.ps1 checks the toolchain it downloads against Linaro's published MD5.
.\camd\build.ps1 -Output $env:TEMP\vaidk-camd -DetectOutput $env:TEMP\vaidk-detect
(Get-FileHash $env:TEMP\vaidk-camd, device\camera\vaidk-camd).Hash     # the same hash twice
(Get-FileHash $env:TEMP\vaidk-detect, device\detect\vaidk-detect).Hash # the same hash twice
```
