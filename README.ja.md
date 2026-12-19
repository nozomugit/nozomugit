# 窪田 望｜Nozomu Kubota

[English](https://github.com/nozomugit/nozomugit/blob/main/README.md)

東京を拠点に活動する現代美術家・AI研究者です。［[作品・略歴](https://nozomukubota.com/)］

**私は、AIが捨てたものから、制作と研究を始める。**

インスタレーション《バイナリ化する幽玄》では、会場にいる人には鈴虫の声が聞こえます。Zoom越しに参加した人には、作品は見えても、鈴虫の声はノイズとして消されてしまいます。

この経験から生まれた問いが、今も私の作品制作とオープンソースへの貢献を貫いています。

**何が、どの段階で捨てられ、その過程で誰の経験が見えなくなるのか。**

## オープンソースへの貢献

私が提案し、各プロジェクトにマージされた変更を3件紹介します。

- **[Meta Muse Gadget SDK · #801](https://github.com/meta/muse-gadget-sdk/pull/801)** — サーバーが音声入力を抑制したときに、Linuxクライアントから音声を監視する側へ、その事実を通知するようにしました。
- **[Meta Muse Gadget SDK · #844](https://github.com/meta/muse-gadget-sdk/pull/844)** — マイクの閾値設定によって、どれだけの音声入力がミュートされたかを報告する機能を追加しました。この2つの変更で、音声が途切れた原因を調べやすくなります。
- **[Apple MLX · #5179](https://github.com/ml-explore/mlx/pull/5179)** — Huber損失の計算順序を変更し、float16で途中の値がオーバーフローする問題を修正しました。たとえば、二次関数で計算する範囲で誤差が300の場合、先に二乗すると90,000となり、表現できる上限を超えます。先に半分にしてから元の値を掛ければ、計算途中の値も範囲内に収まります。

## 研究と作品

- **[Production of Absence](https://github.com/nozomugit/production-of-absence-nsfw)** — Stable Diffusionの安全フィルタが、どの画像を鑑賞者に届けるかをどのように決めているのか。研究に使ったコードとデータを公開しています。
- **[《AIが消し去る声》](https://nozomukubota.com/en/works/ais-silent-omissions/)** — 画像生成AIに5本指の手を描くよう教えるとき、私たちはどんな身体を当たり前だと考えているのか。手指の形や数が異なる人々の経験から、この問いを考えるドキュメンタリーです。
- **《消えつつある方言のAI的保存》** — 山形県西川町の住民の方々と一緒に地域の言葉を録音し、音声認識AIが山形弁をより正確に聞き取れるようにする取り組みです。

また、エネルギー分野では、電力需要データの欠落が[住宅の屋根に設置する太陽光発電設備の容量選択](https://github.com/nozomugit/pv-calendar-sampling)にどう影響するかを研究しています。

## 主な受賞・学術活動

- **[Prix Ars Electronica 2026](https://ars.electronica.art/negotiatinghumanity/en/view/ais-silent-omissions-39938ddb450c805fa16bc26f87c6891d/)** — 《AIが消し去る声》でDigital Humanity部門のHonorary Mentionを受賞
- **NeurIPS 2026** — Creative AI Trackでポスター発表、パネル「Who Gets to Shape Culture?」に登壇
- **AIES 2026** — プログラム委員

## 研究所属・学歴

- 東京科学大学 研究員
- 理化学研究所 元客員研究員
- 東京藝術大学大学院 美術研究科 先端芸術表現専攻 修士（美術）
- 慶應義塾大学 総合政策学部卒業

## お問い合わせ

モデルが何の警告も出さずに入力の一部を捨ててしまう事例に出会った方は、ぜひ、現象を再現できる小さな例を[ウェブサイト](https://nozomukubota.com/)からお寄せください。
