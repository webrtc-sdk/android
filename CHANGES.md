# Changelog

--------------------------------------------
[150.7871.10] - 2026.12.04

* Upgrade to WebRTC-SDK M150.7871.10

Corresponds to https://github.com/webrtc-sdk/webrtc/commit/45da21b2e48019b9b7c4ef158e73aad7cfb7793e

[150.7871.09] - 2026.11.26

* Upgrade to WebRTC-SDK M150.7871.09

Corresponds to https://github.com/webrtc-sdk/webrtc/commit/bcc1cac333ec91dde4fbc7ae5bc92008ed76c85e

[150.7871.08] - 2026.11.19

* Upgrade to WebRTC-SDK M150.7871.08

Corresponds to https://github.com/webrtc-sdk/webrtc/commit/7c1a802ab4e0d74f28ee997678346b3e753ef42a

[150.7871.06] - 2026.11.12

* Upgrade to WebRTC-SDK M150.7871.06
* Drop encrypted frames that are too short to decrypt (webrtc-sdk/webrtc#324)
* Keep the H.264 PPS id readable in E2EE keyframes without a wire change (webrtc-sdk/webrtc#327)
* Copy `discard_frame_when_cryptor_not_ready` in `KeyProviderOptions` (webrtc-sdk/webrtc#328)
* Fire `OnTrack` when a receiving transceiver gains a remote stream (webrtc-sdk/webrtc#321)
* Add `RtpParameters::fec_protection` to control FEC per sender at runtime (webrtc-sdk/webrtc#329)

Corresponds to https://github.com/webrtc-sdk/webrtc/commit/83af826464a3212bf452fcb3a8d0619e7d77a368

[150.7871.04] - 2026.08.31

* Upgrade to WebRTC-SDK M150.7871.04
* Addressing compromised eMudhra certs in libwebrtc."

[144.7559.15] - 2026.09.05

* Upgrade to WebRTC-SDK M144.7559.15

Corresponds to https://github.com/webrtc-sdk/webrtc/commit/30d5e63ae91da483e06577b5c35ee91cc5e5c3db

[150.7871.01] - 2026.08.31

* Upgrade to WebRTC-SDK M150.7871.01

Corresponds to https://github.com/webrtc-sdk/webrtc/commit/73cb8180f7258ee292878d6edd05177f41883962

[144.7559.14] - 2026.08.24

* Upgrade to WebRTC-SDK M144.7559.14

Corresponds to https://github.com/webrtc-sdk/webrtc/commit/df1011beabae993c555f7c11a7a4b8e8fa62480d

--------------------------------------------
[144.7559.12] - 2026.08.12

* Upgrade to WebRTC-SDK M144.7559.12

Corresponds to https://github.com/webrtc-sdk/webrtc/commit/0bbf3dd72c44824f20b06f22b3e0fca133556e12

--------------------------------------------
[144.7559.09] - 2026.06.11

* Upgrade to WebRTC-SDK M144.7559.09

Corresponds to https://github.com/webrtc-sdk/webrtc/commit/b1800a61db8320af5c14456c13622d8b85b1ed39

--------------------------------------------
[144.7559.08] - 2026.06.09

* Upgrade to WebRTC-SDK M144.7559.08

Corresponds to https://github.com/webrtc-sdk/webrtc/commit/e4fcc85673a772cad32c232b46efc8f7acdfe007

--------------------------------------------
[144.7559.05] - 2026.04.30

* Upgrade to WebRTC-SDK M144.7559.05

Corresponds to https://github.com/webrtc-sdk/webrtc/commit/6c1aa903241e69eb2eca64caad16779351bb1ab2

--------------------------------------------
[144.7559.04] - 2026.04.21

* Upgrade to WebRTC-SDK M144.7559.04

Corresponds to https://github.com/webrtc-sdk/webrtc/commit/597a7f4fb2c252c8d3c1d8d8144bfb730fbacaf2

--------------------------------------------
[144.7559.01] - 2026.3.13

* Upgrade to WebRTC-SDK M144.7559.01

Corresponds to https://github.com/webrtc-sdk/webrtc/commit/ec20be4f944f94f21940007561f9127e303da4c2

--------------------------------------------
[137.7151.05] - 2025.11.25

* Upgrade to WebRTC-SDK M137.7151.05
* Fixes noise suppression and echo cancelling not working.
* Fixes microphone not turning off when muted.

Corresponds to https://github.com/webrtc-sdk/webrtc/commit/624fa1dce239af785fc5fa9ca3b21b9250d3f835

--------------------------------------------
[137.7151.04] - 2025.09.09

* Upgrade to WebRTC-SDK M137.7151.04
* feat: Data packet cryptor.

--------------------------------------------
[137.7151.03] - 2025.07.17

* Upgrade to WebRTC-SDK M137.7151.03
* Add H265 (HEVC) encoder/decoder support

--------------------------------------------
[137.7151.01] - 2025.07.17

* Upgrade to WebRTC-SDK M137.7151.01

--------------------------------------------
[125.6422.07] - 2024.03.18

* Upgrade to WebRTC-SDK M125.6422.07
* Android audio prewarm support

--------------------------------------------
[125.6422.06.1] - 2024.10.31

* Upgrade to WebRTC-SDK M125.6422.06.1
* Re-release of 125.6422.06 due to upload errors

--------------------------------------------
[125.6422.06] - 2024.10.31

* Upgrade to WebRTC-SDK M125.6422.06
* Support for custom audio input
* Support for audio tracks without using microphone

--------------------------------------------
[125.6422.05] - 2024.09.02

* Upgrade to WebRTC-SDK M125.6422.05
* Add isDisposed method to MediaStreamTrack

--------------------------------------------
[125.6422.04] - 2024.07.28

* Upgrade to WebRTC-SDK M125.6422.04
* Fix NetworkMonitor race condition when dispatching native observers

--------------------------------------------
[125.6422.03] - 2024.07.09

* Upgrade to WebRTC-SDK M125.6422.03
* Fix mic indicator not disappearing when muted.
* Allow skipping AudioTrack playstate check through reflection.

--------------------------------------------
[125.6422.02] - 2024.06.15

* Upgrade to WebRTC-SDK M125.6422.02

--------------------------------------------
[114.5735.11] - 2024.05.22

* Upgrade to WebRTC-SDK M114.5735.11
* Feat: Make audio output attributes modifiable.

[114.5735.10] - 2024.04.08

* Upgrade to WebRTC-SDK M114.5735.10
* Feat: Add keyRingSize/discardFrameWhenCryptorNotReady to KeyProviderOptions.

[114.5735.09] - 2024.04.03

* Upgrade to WebRTC-SDK M114.5735.09
* Fix external audio processor sample rate calculation
* Allow ice gathering on any address ports

[114.5735.08.1] - 2024.02.05

* Upgrade to WebRTC-SDK M114.5735.08.1

[114.5735.08] - 2024.01.03

* Upgrade to WebRTC-SDK M114.5735.08
* Feat: add external audio processor for android.

[114.5735.07] - 2023.12.26

* Upgrade to WebRTC-SDK M114.5735.07
* Add a separate prefixed version of the WebRTC-SDK to avoid name collision

[114.5735.05] - 2023.09.21

* Upgrade to WebRTC-SDK M114.5735.05
* Use independent threads to process frame encryption/decryption
* Correct handle SIF frame
* Fix a fault tolerance judgment failure

[114.5735.04] - 2023.09.20

* Upgrade to WebRTC-SDK M114.5735.04
* fix h264 freeze on E2EE.
* Send frame cryptor events from signaling-thread.

[114.5735.03] - 2023.09.14

* Upgrade to WebRTC-SDK M114.5735.03
* Improve e2ee, add setSharedKey to KeyProvider.
* Expose audio sample buffers for Android.
* Add scalabilityMode support for AV1/VP9.
* add failure tolerance for framecryptor.

Corresponds to https://github.com/webrtc-sdk/webrtc/commit/2ab452f5c9427dc97eb8ec2db2023cefef816e18

[114.5735.02] - 2023.07.13

* Upgrade to WebRTC-SDK M114.5735.02
* fix: skip decryption when key invalid.
* Exposing Adapter types in PeerConnectionFactory.

[114.5735.01] - 2023.06.27

* Upgrade to WebRTC-SDK M114.5735.01

[104.5112.10] - 2023.06.08

* Upgrade to WebRTC-SDK M104.5112.10
* fix frame drops for HW AndroidVideoDecoder,
  please use WrappedVideoDecoderFactory instead of DefaultVideoDecoderFactory.

[104.5112.09] - 2023.04.25

* Upgrade to WebRTC-SDK M104.5112.09
* rename KeyManager to KeyProvider.
  
[104.5112.08] - 2023.03.30

* Upgrade to WebRTC-SDK M104.5112.08
* feat: Add key ratchet for FrameCryptor.

[104.5112.07] - 2023.02.02

* Upgrade to WebRTC-SDK M104.5112.07
* feat: Frame encryption for android.

[104.5112.06] - 2023.01.31

* Upgrade to WebRTC-SDK M104.5112.06
* feat: Expose setCodecPreferences/getCapabilities for android.

[104.5112.05] - 2022.11.23

* Upgrade to WebRTC-SDK M104.5112.05
* Fix simulcast when using hardware encoder on Android

Corresponds to https://github.com/webrtc-sdk/webrtc/commit/baa0294c5e48e89887ad09a0fe6785c3aa9cc705

[104.5112.03] - 2022.10.11

* Upgrade to WebRTC-SDK M104.5112.03
* feat: Add getStats for RtpSender/RtpReceiver.
* Added "stopped" RtpTransceiverDirection value

Corresponds to https://github.com/webrtc-sdk/webrtc/commit/9dab54fd76cb5d0a1a10fe6168cb356f392c502f

[104.5112.01] - 2022.07.12

* Upgrade to WebRTC-SDK M104.5112.01

Corresponds to https://github.com/webrtc-sdk/webrtc/commit/a828846eb98e404bf3b00c1abf3787f93171a39c

--------------------------------------------
[97.4692.04] - 2022.05.18

* Fix broken build.
* Built from https://github.com/webrtc-sdk/webrtc/commit/59fde2a30cf5c409a1b5ef193f6e37392a02e1df

[97.4692.03] - 2022.05.14

* **Do not use, build is broken.**
* Fix crash related to VideoRTPReceiver
* Built from https://github.com/webrtc-sdk/webrtc/commit/da9f0586fcd4442071e3a7a6c36915599ce0f29a

[97.4692.02] - 2022.05.10

* Pre-compiled M97 97.4692.02.
* Added `VideoTrack.shouldReceive()` and `setShouldReceive(boolean)`
* Built from https://github.com/webrtc-sdk/webrtc/commit/415fbe5e175b7f5815d497c7563eb03ee6687fbe

[97.4692.01] - 2022.02.15

* Upgrade to WebRTC-SDK M97.4692.01
* Built from https://github.com/webrtc-sdk/webrtc/commit/8c7139f8e6fa19ddf2c91510c177a19746e1ded3

--------------------------------------------
[93.4577.01] - 2021.12.29

* Upgrade to WebRTC-SDK M93.4577.01

[92.4515.03] - 2021.10.27

* Pre-compiled M92 92.4515.03.
* Added PeerConnectionObserverJni::OnRemoveTrack()

[92.4515.02] - 2021.10.26

* Pre-compiled M92 92.4515.02.
* Built from https://github.com/webrtc-sdk/webrtc/commit/7ca0fa605f208ebbfb50c296249b0a3628aac2bc

--------------------------------------------
[92.4515.01] - 2021.09.08

* Pre-compiled M92 92.4515.01.
