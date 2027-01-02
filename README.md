# Nozomu Kubota · 窪田 望

**I study what AI discards.**

Contemporary artist and AI researcher based in Tokyo.

[Artworks & CV](https://nozomukubota.com/) · [Open source](#selected-open-source-contributions) · [日本語](README.ja.md)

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

**36 pull requests merged across two upstream open-source projects** · [Meta Muse Gadget SDK (35)](https://github.com/meta/muse-gadget-sdk/pulls?q=is%3Apr+is%3Amerged+author%3Anozomugit) · [Apple MLX (1)](https://github.com/ml-explore/mlx/pull/5179)

**#5 in Meta Muse Gadget SDK by all-time commits** · [35 commits](https://github.com/meta/muse-gadget-sdk/graphs/contributors?all=1) as of January 2, 2027 (JST). Based on GitHub Insights, excluding merge commits. Only merged upstream contributions are counted above; open PRs and self-owned repositories are excluded from the PR total.

My open-source work focuses on making silent data loss observable, preserving multilingual input, and improving software reliability. My AI-assisted contributions include reproducible bug reports and regression testing; the linked PRs document the changes and validation.

### Where did the sound go?

When the crickets went silent over Zoom, I could hear the difference between the room and the call. In software, I want to pinpoint the step where the sound disappears.

In the Muse Linux client, the microphone statistics could show zero seconds muted even when the client had discarded microphone input during a hold. I added a [separate counter for that discarded audio](https://github.com/meta/muse-gadget-sdk/pull/1002). I also [fixed a race in the capture queue](https://github.com/meta/muse-gadget-sdk/pull/983) that could drop an extra 40 ms of sound, and [made otherwise silent capture-queue loss observable](https://github.com/meta/muse-gadget-sdk/pull/1048). These changes help developers distinguish software-side capture loss from device overflow and server-side suppression. On the receiving side, I added [PCM diagnostics for silent voice calls](https://github.com/meta/muse-gadget-sdk/pull/1055) and [fixed an Opus receive-path defect](https://github.com/meta/muse-gadget-sdk/pull/1061) that could replace real audio with unnecessary concealment audio.

### Where did the text go?

A terminal editor could silently remove a Japanese full-width space or a non-breaking space. [Unicode space separators are now preserved](https://github.com/meta/muse-gadget-sdk/pull/1041). [Editing combining marks](https://github.com/meta/muse-gadget-sdk/pull/1004) and [cursor movement around wide characters](https://github.com/meta/muse-gadget-sdk/pull/1008) also became more reliable. I also [preserved Unicode join controls](https://github.com/meta/muse-gadget-sdk/pull/1049), important for Persian, Indic scripts and joined emoji, and [prevented message submission from trimming meaningful whitespace](https://github.com/meta/muse-gadget-sdk/pull/1051). The work addresses concrete ways that multilingual text can be lost or corrupted before reaching a model.

<details>
<summary>View all 36 merged upstream pull requests</summary>

**Meta Muse Gadget SDK**

| PR | Contribution |
| --- | --- |
| [#801](https://github.com/meta/muse-gadget-sdk/pull/801), [#844](https://github.com/meta/muse-gadget-sdk/pull/844) | Make voice suppression observable through server-side input suppression notifications and local microphone muting statistics. |
| [#871](https://github.com/meta/muse-gadget-sdk/pull/871), [#872](https://github.com/meta/muse-gadget-sdk/pull/872), [#874](https://github.com/meta/muse-gadget-sdk/pull/874) | Improve Linux Bluetooth configuration: scope MTU updates to GATT, allow users to opt out of BlueZ configuration, and preserve the original configuration backup. |
| [#877](https://github.com/meta/muse-gadget-sdk/pull/877), [#878](https://github.com/meta/muse-gadget-sdk/pull/878) | Harden the Linux installer by rejecting unsafe flag combinations and invalid proxy hosts or ports. |
| [#902](https://github.com/meta/muse-gadget-sdk/pull/902) | Fix a bug where discarded microphone frames could cause the client to transmit below-threshold audio for up to 400 ms after a call resumed. |
| [#903](https://github.com/meta/muse-gadget-sdk/pull/903) | Validate the microphone threshold before voice-call setup so invalid arguments are reported before pairing or connection begins. |
| [#924](https://github.com/meta/muse-gadget-sdk/pull/924) | Handle malformed proxy URLs without crashing or exposing credentials in diagnostics. |
| [#925](https://github.com/meta/muse-gadget-sdk/pull/925) | Fall back to advertised media addresses when DNS resolution fails. |
| [#926](https://github.com/meta/muse-gadget-sdk/pull/926), [#927](https://github.com/meta/muse-gadget-sdk/pull/927) | Validate H.264 STAP-A aggregates and RTP extension/padding lengths, rejecting malformed media input and supporting recovery. |
| [#934](https://github.com/meta/muse-gadget-sdk/pull/934), [#935](https://github.com/meta/muse-gadget-sdk/pull/935) | Preserve Unicode variation selectors at wrap boundaries and align tabs by terminal cell width. |
| [#936](https://github.com/meta/muse-gadget-sdk/pull/936) | Report truncated WAV input while preserving support for streamed audio with an unknown length. |
| [#937](https://github.com/meta/muse-gadget-sdk/pull/937) | Reject invalid pairing timeouts before Bluetooth setup and display the exact setup duration, including seconds. |
| [#942](https://github.com/meta/muse-gadget-sdk/pull/942) | Race DNS resolution with advertised media addresses under the same connection deadline, improving ICE connection reliability. |
| [#943](https://github.com/meta/muse-gadget-sdk/pull/943) | Discard unfinished H.264 units when RTP timestamps change and request a keyframe to recover. |
| [#945](https://github.com/meta/muse-gadget-sdk/pull/945) | Enforce UTF-8 decoding for NDJSON streams, rejecting malformed encodings while preserving valid fragmented Japanese text and UTF-8 BOM support. |
| [#946](https://github.com/meta/muse-gadget-sdk/pull/946) | Keep Unicode nonspacing and enclosing marks with their base glyphs to prevent broken text wrapping and tab alignment. |
| [#983](https://github.com/meta/muse-gadget-sdk/pull/983) | Prevent a capture-queue race from dropping an extra microphone frame, avoiding an unnecessary 40 ms audio gap. |
| [#995](https://github.com/meta/muse-gadget-sdk/pull/995) | Report PortAudio input-overflow and output-underflow callbacks, making audio-device failures observable without changing buffering. |
| [#1002](https://github.com/meta/muse-gadget-sdk/pull/1002) | Measure microphone input discarded by call gating separately from threshold muting, including actual discarded PCM duration. |
| [#1004](https://github.com/meta/muse-gadget-sdk/pull/1004) | Preserve decomposed combining marks with their base characters in terminal input editing without normalizing the text. |
| [#1008](https://github.com/meta/muse-gadget-sdk/pull/1008) | Keep cursor positions distinct across wrapping spaces in terminal chat drafts. |
| [#1012](https://github.com/meta/muse-gadget-sdk/pull/1012) | Allow full-duplex video calls to stop while microphone input remains buffered, keeping half-duplex processing unchanged. |
| [#1041](https://github.com/meta/muse-gadget-sdk/pull/1041) | Preserve Unicode space separators in terminal input, including Japanese full-width and non-breaking spaces. |
| [#1048](https://github.com/meta/muse-gadget-sdk/pull/1048) | Report skipped live microphone buffers between consecutive reads, distinguishing capture-queue loss from other sources of audio suppression. |
| [#1049](https://github.com/meta/muse-gadget-sdk/pull/1049) | Preserve zero-width joiner and non-joiner in terminal chat, preventing silent changes to Persian and Indic text and joined emoji. |
| [#1051](https://github.com/meta/muse-gadget-sdk/pull/1051) | Preserve leading and trailing message whitespace (including code indentation and Unicode spaces) when submitting terminal chat messages. |
| [#1055](https://github.com/meta/muse-gadget-sdk/pull/1055) | Summarize received, all-zero and queued voice downlink PCM in debug logs, making silent audio easier to diagnose without recording samples or transcripts. |
| [#1061](https://github.com/meta/muse-gadget-sdk/pull/1061) | Skip padding-only RTP in Opus reception so empty media payloads do not generate spurious concealment audio or cause valid audio packets to be discarded. |
| [#1063](https://github.com/meta/muse-gadget-sdk/pull/1063) | Reject incomplete PCM16 samples in finite WAV data instead of silently truncating them, without overwriting existing output. |
| [#1068](https://github.com/meta/muse-gadget-sdk/pull/1068) | Distinguish an unestablished media connection, no valid video RTP, and received packets without a complete video frame in Linux call reports. |

**Apple MLX**

[#5179](https://github.com/ml-explore/mlx/pull/5179) — Reorder Huber loss arithmetic to prevent intermediate float16 overflow.

</details>

[Explore my public pull requests](https://github.com/pulls?q=is%3Apr+author%3Anozomugit)

## Selected recognition and academic service

- **[Prix Ars Electronica 2026](https://ars.electronica.art/negotiatinghumanity/en/view/ais-silent-omissions-39938ddb450c805fa16bc26f87c6891d/)** — Honorary Mention, Digital Humanity, for *AI’s Silent Omissions*.
- **NeurIPS 2026** — Creative AI Track [poster presenter](https://neurips.cc/virtual/2026/loc/sydney/poster/160694) and panelist, [“Who Gets to Shape Culture?”](https://neurips.cc/virtual/2026/loc/sydney/special/181141)
- **AIES 2026** — [Program Committee member](https://www.aies-conference.com/2026/pcs/).

Researcher, Institute of Science Tokyo · Former Visiting Researcher, [RIKEN](https://www.bdr.riken.jp/en/research/labs/kataoka-y/index.html) · MFA, Tokyo University of the Arts · BA, Keio University.

## Get in touch

If you have found a case where a model silently drops part of its input, I would love to see a minimal reproducible example.

Issues and discussions are welcome on the relevant repositories. For research and artistic collaborations, reach me through [my website](https://nozomukubota.com/).
