# Nozomu Kubota · 窪田 望

**I study what AI discards.**

Contemporary artist and AI researcher based in Tokyo.

[Artworks & CV](https://nozomukubota.com/) · [日本語](README.ja.md)

In one of my installations, visitors could hear bell crickets in the room. People joining over Zoom could see the installation, but the call filtered out the crickets’ song.

My work begins where something is classified as noise, an error, or an outlier.

**What gets discarded, at which step, and whose experience gets lost along the way?**

## GitHub as an artistic medium

### [I Am Improving — 改善しています](https://github.com/nozomugit/i-am-improving)

An ongoing artwork (2026–). Every day, AI adds two lines to a text file:

> 改善しています  
> I am improving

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

Changes merged upstream:

| Project | Contribution |
| --- | --- |
| [Meta Muse Gadget SDK #801](https://github.com/meta/muse-gadget-sdk/pull/801) | Notify voice observers when the server suppresses input. |
| [Meta Muse Gadget SDK #844](https://github.com/meta/muse-gadget-sdk/pull/844) | Report how much voice input the microphone threshold muted. |
| [Apple MLX #5179](https://github.com/ml-explore/mlx/pull/5179) | Reorder Huber loss arithmetic to prevent intermediate float16 overflow. |

The first two changes help make silent suppression observable. The third prevents an intermediate overflow: for an error of 300 in the quadratic region, squaring first produces 90,000, whereas halving first keeps the computation in range.

[Explore my public pull requests](https://github.com/pulls?q=is%3Apr+author%3Anozomugit)

## Selected recognition and academic service

- **[Prix Ars Electronica 2026](https://ars.electronica.art/negotiatinghumanity/en/view/ais-silent-omissions-39938ddb450c805fa16bc26f87c6891d/)** — Honorary Mention, Digital Humanity, for *AI’s Silent Omissions*.
- **NeurIPS 2026** — Creative AI Track poster presenter and panelist, “Who Gets to Shape Culture?”
- **AIES 2026** — Program Committee member.

Researcher, Institute of Science Tokyo · Former Visiting Researcher, RIKEN · MFA, Tokyo University of the Arts · BA, Keio University.

## Get in touch

If you have found a case where a model silently drops part of its input, I would love to see a minimal reproducible example.

Issues and discussions are welcome on the relevant repositories. For research and artistic collaborations, reach me through [my website](https://nozomukubota.com/).
