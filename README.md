# Nozomu Kubota · 窪田 望

**I study what AI discards.**

Contemporary artist and AI researcher based in Tokyo.

[Artworks & CV](https://nozomukubota.com/) · [日本語](README.ja.md)

In one of my installations, visitors could hear bell crickets in the room. People joining over Zoom could see the installation, but the call filtered out the crickets’ song.

My work begins where something is classified as noise, an error, or an outlier.

**What gets discarded, at which step, and whose experience gets lost along the way?**

## GitHub as an artistic medium

### [I Am Improving — 改善しています](https://github.com/nozomugit/i-am-improving)

An ongoing artwork (2026–). Every day, AI appends a single line to a text file:

> 改善しています

A pull request, an approval, a merge. The same declaration of improvement, repeated indefinitely.

[Follow the work](https://github.com/nozomugit/i-am-improving) · [Pull request history](https://github.com/nozomugit/i-am-improving/pulls?q=is%3Apr+is%3Aclosed)

## Research and reproducible experiments

| Project | What it investigates |
| --- | --- |
| [Production of Absence](https://github.com/nozomugit/production-of-absence-nsfw) · [Paper DOI](https://doi.org/10.1145/3840416.3840454) | What Stable Diffusion’s safety checker filters out, examined through code and visual analysis. |
| [Laya-JA](https://github.com/nozomugit/laya-ja) | Japanese-language model adaptation and evaluation, including the gaps that remain after fine-tuning. |
| [PV calendar sampling](https://github.com/nozomugit/pv-calendar-sampling) | How incomplete electricity demand observations affect rooftop solar capacity decisions. |

Other work includes [AI’s Silent Omissions](https://nozomukubota.com/en/works/ais-silent-omissions/), a documentary on people with limb differences and the assumptions behind teaching image generators to draw five fingers, and a project with residents of Nishikawa, Japan, to preserve the Yamagata dialect through speech recognition.

## Selected open-source contributions

**25 pull requests merged upstream across Meta Muse Gadget SDK (24) and Apple MLX (1).**

[Meta Muse Gadget SDK contributor ranking](https://github.com/meta/muse-gadget-sdk/graphs/contributors?all=1): **#5 by all-time commits (24 commits)**, as of December 29, 2026 (GitHub Insights; merge commits excluded).

| Project | Contribution |
| --- | --- |
| Meta Muse Gadget SDK · [#801](https://github.com/meta/muse-gadget-sdk/pull/801), [#844](https://github.com/meta/muse-gadget-sdk/pull/844) | Make voice suppression observable through server-side input suppression notifications and local microphone muting statistics. |
| Meta Muse Gadget SDK · [#871](https://github.com/meta/muse-gadget-sdk/pull/871), [#872](https://github.com/meta/muse-gadget-sdk/pull/872), [#874](https://github.com/meta/muse-gadget-sdk/pull/874) | Improve Linux Bluetooth configuration: scope MTU updates to GATT, allow users to opt out of BlueZ configuration, and preserve the original configuration backup. |
| Meta Muse Gadget SDK · [#877](https://github.com/meta/muse-gadget-sdk/pull/877), [#878](https://github.com/meta/muse-gadget-sdk/pull/878) | Harden the Linux installer by rejecting unsafe flag combinations and invalid proxy hosts or ports. |
| Meta Muse Gadget SDK · [#902](https://github.com/meta/muse-gadget-sdk/pull/902) | Fix a bug where discarded microphone frames could cause the client to transmit below-threshold audio for up to 400 ms after a call resumed. |
| Meta Muse Gadget SDK · [#903](https://github.com/meta/muse-gadget-sdk/pull/903) | Validate the microphone threshold before voice-call setup so invalid arguments are reported before pairing or connection begins. |
| Meta Muse Gadget SDK · [#924](https://github.com/meta/muse-gadget-sdk/pull/924) | Handle malformed proxy URLs without crashing or exposing credentials in diagnostics. |
| Meta Muse Gadget SDK · [#925](https://github.com/meta/muse-gadget-sdk/pull/925) | Fall back to advertised media addresses when DNS resolution fails. |
| Meta Muse Gadget SDK · [#926](https://github.com/meta/muse-gadget-sdk/pull/926), [#927](https://github.com/meta/muse-gadget-sdk/pull/927) | Validate H.264 STAP-A aggregates and RTP extension/padding lengths, rejecting malformed media input and supporting recovery. |
| Meta Muse Gadget SDK · [#934](https://github.com/meta/muse-gadget-sdk/pull/934), [#935](https://github.com/meta/muse-gadget-sdk/pull/935) | Preserve Unicode variation selectors at wrap boundaries and align tabs by terminal cell width. |
| Meta Muse Gadget SDK · [#936](https://github.com/meta/muse-gadget-sdk/pull/936) | Report truncated WAV input while preserving support for streamed audio with an unknown length. |
| Meta Muse Gadget SDK · [#937](https://github.com/meta/muse-gadget-sdk/pull/937) | Reject invalid pairing timeouts before Bluetooth setup and display the exact setup duration, including seconds. |
| Meta Muse Gadget SDK · [#942](https://github.com/meta/muse-gadget-sdk/pull/942) | Race DNS resolution with advertised media addresses under the same connection deadline, improving ICE connection reliability. |
| Meta Muse Gadget SDK · [#943](https://github.com/meta/muse-gadget-sdk/pull/943) | Discard unfinished H.264 units when RTP timestamps change and request a keyframe to recover. |
| Meta Muse Gadget SDK · [#945](https://github.com/meta/muse-gadget-sdk/pull/945) | Enforce UTF-8 decoding for NDJSON streams, rejecting malformed encodings while preserving valid fragmented Japanese text and UTF-8 BOM support. |
| Meta Muse Gadget SDK · [#946](https://github.com/meta/muse-gadget-sdk/pull/946) | Keep Unicode nonspacing and enclosing marks with their base glyphs to prevent broken text wrapping and tab alignment. |
| Meta Muse Gadget SDK · [#983](https://github.com/meta/muse-gadget-sdk/pull/983) | Prevent a capture-queue race from dropping an extra microphone frame, avoiding an unnecessary 40 ms audio gap. |
| Meta Muse Gadget SDK · [#995](https://github.com/meta/muse-gadget-sdk/pull/995) | Report PortAudio input-overflow and output-underflow callbacks, making audio-device failures observable without changing buffering. |
| Meta Muse Gadget SDK · [#1002](https://github.com/meta/muse-gadget-sdk/pull/1002) | Measure microphone input discarded by call gating separately from threshold muting, including actual discarded PCM duration. |
| Apple MLX · [#5179](https://github.com/ml-explore/mlx/pull/5179) | Reorder Huber loss arithmetic to prevent intermediate float16 overflow. |

These contributions span audio observability, configuration integrity, input validation, network reliability, Unicode text rendering, and numerical stability. In particular, the audio work makes previously silent losses observable at distinct stages: microphone capture, client-side gating, threshold muting, and server-side suppression.

[Explore my public pull requests](https://github.com/pulls?q=is%3Apr+author%3Anozomugit)

## Selected recognition and academic service

- **[Prix Ars Electronica 2026](https://ars.electronica.art/negotiatinghumanity/en/view/ais-silent-omissions-39938ddb450c805fa16bc26f87c6891d/)** — Honorary Mention, Digital Humanity, for *AI’s Silent Omissions*.
- **NeurIPS 2026** — Creative AI Track [poster presenter](https://neurips.cc/virtual/2026/loc/sydney/poster/160694) and panelist, [“Who Gets to Shape Culture?”](https://neurips.cc/virtual/2026/loc/sydney/special/181141)
- **AIES 2026** — [Program Committee member](https://www.aies-conference.com/2026/pcs/).

Researcher, Institute of Science Tokyo · Former Visiting Researcher, [RIKEN](https://www.bdr.riken.jp/en/research/labs/kataoka-y/index.html) · MFA, Tokyo University of the Arts · BA, Keio University.

## Get in touch

If you have found a case where a model silently drops part of its input, I would love to see a minimal reproducible example.

Issues and discussions are welcome on the relevant repositories. For research and artistic collaborations, reach me through [my website](https://nozomukubota.com/).
