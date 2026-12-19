# Nozomu Kubota

[日本語](https://github.com/nozomugit/nozomugit/blob/main/README.ja.md)

Artist and AI researcher based in Tokyo · [Selected works and CV](https://nozomukubota.com/)

**My art and research begin with what AI discards.**

In one of my installations, visitors could hear bell crickets in the room. People joining over Zoom could see the installation, but the call filtered out the crickets’ song.

That experience led me to a question that now runs through both my artwork and my contributions to open source software.

**What gets discarded, at which step, and whose experience gets lost along the way?**

## Open source

Three changes I contributed that have been merged upstream:

- **[Meta Muse Gadget SDK · #801](https://github.com/meta/muse-gadget-sdk/pull/801)** — Updated the Linux client to notify voice observers when the server suppresses the current input.
- **[Meta Muse Gadget SDK · #844](https://github.com/meta/muse-gadget-sdk/pull/844)** — Added reporting on how much voice input the microphone threshold muted. Together, these changes make it easier to investigate gaps in an audio stream.
- **[Apple MLX · #5179](https://github.com/ml-explore/mlx/pull/5179)** — Reordered the arithmetic in Huber loss to avoid intermediate float16 overflow. For an error of 300 in the quadratic region, squaring first gives 90,000, which overflows. Halving first keeps the calculation within range.

## Research and artwork

- **[Production of Absence](https://github.com/nozomugit/production-of-absence-nsfw)** — Code and data from my study of how Stable Diffusion’s safety filter determines which images reach the viewer.
- **[AI’s Silent Omissions](https://nozomukubota.com/en/works/ais-silent-omissions/)** — A documentary about people with limb differences and the assumptions behind teaching image generators to draw five fingers.
- **Dialect preservation in Nishikawa, Japan** — I worked with residents to record local speech and improve how speech recognition systems handle the Yamagata dialect.

In a separate line of research, I study how gaps in electricity demand data affect [rooftop solar sizing decisions](https://github.com/nozomugit/pv-calendar-sampling).

## Selected recognition and academic service

- **[Prix Ars Electronica 2026](https://ars.electronica.art/negotiatinghumanity/en/view/ais-silent-omissions-39938ddb450c805fa16bc26f87c6891d/)** — Honorary Mention in Digital Humanity for *AI’s Silent Omissions*.
- **NeurIPS 2026** — Presented a poster in the Creative AI Track and spoke on the panel “Who Gets to Shape Culture?”
- **AIES 2026** — Program Committee member.

## Research affiliations and education

- Researcher, Institute of Science Tokyo
- Former Visiting Researcher, RIKEN
- MFA in Intermedia Art, Tokyo University of the Arts
- BA, Faculty of Policy Management, Keio University

## Get in touch

If you’ve found a case where a model silently drops part of its input, I’d love to see a minimal example. You can reach me through [my website](https://nozomukubota.com/).
