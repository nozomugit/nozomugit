# 窪田 望 · Nozomu Kubota

**私は、AIが捨てたものから、制作と研究を始める。**

東京を拠点に活動する現代美術家・AI研究者です。

[作品・略歴](https://nozomukubota.com/) · [OSSへの貢献](#オープンソースへの貢献) · [English](README.md)

インスタレーション《バイナリ化する幽玄》では、会場にいる人には鈴虫の声が聞こえます。Zoom越しに参加した人には、作品は見えても、鈴虫の声はノイズとして消されてしまいます。

ノイズ、エラー、外れ値として分類されたものから、私の実践は始まります。

**何が、どの段階で捨てられ、その過程で誰の経験が見えなくなるのか。**

## GitHubを美術表現のメディウムとして

### [《改善しています》 — I Am Improving](https://github.com/nozomugit/i-am-improving)

2026年から継続する作品。AIは毎日、テキストファイルに次の一行を追加します。

> 改善しています

プルリクエスト、承認、マージ。同じ改善の宣言が、繰り返されます。

[作品を見る](https://github.com/nozomugit/i-am-improving) · [プルリクエストの履歴](https://github.com/nozomugit/i-am-improving/pulls?q=is%3Apr+is%3Aclosed)

## 研究・再現可能な実験

| プロジェクト | 研究テーマ |
| --- | --- |
| [Production of Absence](https://github.com/nozomugit/production-of-absence-nsfw) · [論文 DOI](https://doi.org/10.1145/3840416.3840454) | Stable Diffusionの安全フィルタが何を排除するのかをコードと画像分析から検証する。 |
| [Laya-JA](https://github.com/nozomugit/laya-ja) | 日本語モデルの適応と評価。追加学習による改善だけでなく、残された課題も検証する。 |
| [PV calendar sampling](https://github.com/nozomugit/pv-calendar-sampling) | 電力需要データの欠落が住宅用太陽光発電設備の容量選択にどう影響するかを研究する。 |

その他の実践として、手指の形や数が異なる人々の経験から画像生成AIの身体表象を問い直すドキュメンタリー[《AIが消し去る声》](https://nozomukubota.com/en/works/ais-silent-omissions/)や、山形県西川町の住民と共に音声認識AIを用いて地域の言葉を保存する《消えつつある方言のAI的保存》があります。

## オープンソースへの貢献

**2つの本家OSSへのマージ済みプルリクエストは計36件** · [Meta Muse Gadget SDK（35件）](https://github.com/meta/muse-gadget-sdk/pulls?q=is%3Apr+is%3Amerged+author%3Anozomugit) · [Apple MLX（1件）](https://github.com/ml-explore/mlx/pull/5179)

**Meta Muse Gadget SDKの累計コミット数で第5位** · [35コミット](https://github.com/meta/muse-gadget-sdk/graphs/contributors?all=1)（2027年1月2日・日本時間のGitHub Insights。全期間、マージコミットを除く）。PR件数には未マージのPRや自身のリポジトリを含めていません。

OSSでは、気づかれないデータ欠落を可視化すること、多言語の入力を保つこと、ソフトウェアの信頼性を高めることを重視しています。AIを活用した開発でも、不具合の再現と回帰テストを行い、変更と検証の内容をリンク先のPRに記録しています。

### 音はどこで消えたのか

鈴虫の作品では、会場とZoomで聞こえる音の違いを体験してもらいました。コードを書くときは、その違いが生まれる処理を一つずつたどります。

MuseのLinux版では、通話の保留中にマイク入力が破棄されても、音量の閾値によるミュート時間は「0秒」と表示されることがあります。そこで、[送信前に破棄された音声の長さを別に計測できるようにしました](https://github.com/meta/muse-gadget-sdk/pull/1002)。また、[マイク入力の処理が重なると余分に40ミリ秒の音が欠ける不具合](https://github.com/meta/muse-gadget-sdk/pull/983)を修正し、[マイク入力キューで発生した音声欠落も検知できるようにしました](https://github.com/meta/muse-gadget-sdk/pull/1048)。これにより、ソフトウェア内部の欠落と、デバイス側のオーバーフローやサーバー側の抑制を切り分ける手がかりが得られます。受信側でも、[無音の原因を切り分けるPCM診断](https://github.com/meta/muse-gadget-sdk/pull/1055)を追加し、[正常な音声が不要な補間音声に置き換わる可能性のあるOpus受信処理](https://github.com/meta/muse-gadget-sdk/pull/1061)を修正しました。

### 文字はどこで消えたのか

端末の入力処理では、日本語の全角空白や改行禁止スペースが通知なしに消えることがありました。[Unicodeの空白文字を保持する修正](https://github.com/meta/muse-gadget-sdk/pull/1041)に加え、[結合文字を壊さない編集操作](https://github.com/meta/muse-gadget-sdk/pull/1004)や[全角文字と空白が混在する場合のカーソル移動](https://github.com/meta/muse-gadget-sdk/pull/1008)も改善しました。さらに、ペルシア語やインド系文字、結合絵文字に重要な[Unicodeの結合制御文字を保持](https://github.com/meta/muse-gadget-sdk/pull/1049)し、[送信時に意味のある空白が削られる問題](https://github.com/meta/muse-gadget-sdk/pull/1051)を修正しました。モデルに届く前の処理で、多言語のテキストが意図せず欠落・変形する問題への具体的な取り組みです。

<details>
<summary>マージされた36件の詳細を見る</summary>

**Meta Muse Gadget SDK**

| PR | 変更内容 |
| --- | --- |
| [#801](https://github.com/meta/muse-gadget-sdk/pull/801)、[#844](https://github.com/meta/muse-gadget-sdk/pull/844) | サーバーによる音声入力の抑制を通知し、マイクの閾値でミュートされた音声入力の量を可視化する。 |
| [#871](https://github.com/meta/muse-gadget-sdk/pull/871)、[#872](https://github.com/meta/muse-gadget-sdk/pull/872)、[#874](https://github.com/meta/muse-gadget-sdk/pull/874) | LinuxのBluetooth設定を改善。MTUの変更範囲をGATTに限定し、BlueZ設定を変更しない選択肢を設け、元の設定ファイルのバックアップを保持する。 |
| [#877](https://github.com/meta/muse-gadget-sdk/pull/877)、[#878](https://github.com/meta/muse-gadget-sdk/pull/878) | 不適切なオプションの組み合わせ、不正なプロキシホストやポート番号を検出し、Linuxインストーラーを堅牢化する。 |
| [#902](https://github.com/meta/muse-gadget-sdk/pull/902) | 通話の保留時に破棄された音声が発話として扱われ、再開後に閾値未満の音が最大400ミリ秒間送信される不具合を修正。 |
| [#903](https://github.com/meta/muse-gadget-sdk/pull/903) | 音声通話の開始前にマイクの閾値を検証し、不正な引数をペアリングや接続処理の前に通知する。 |
| [#924](https://github.com/meta/muse-gadget-sdk/pull/924) | 不正なプロキシURLを検出した際、認証情報をログに残さず、アプリのクラッシュを防ぐ。 |
| [#925](https://github.com/meta/muse-gadget-sdk/pull/925) | DNSの名前解決に失敗した場合、接続先から通知されたメディア用アドレスで接続を試みる。 |
| [#926](https://github.com/meta/muse-gadget-sdk/pull/926)、[#927](https://github.com/meta/muse-gadget-sdk/pull/927) | H.264 STAP-AとRTPのヘッダー拡張・パディング長を検証し、不正なメディア入力を除外して復旧を支援する。 |
| [#934](https://github.com/meta/muse-gadget-sdk/pull/934)、[#935](https://github.com/meta/muse-gadget-sdk/pull/935) | 折り返し境界でUnicode異体字セレクタを保持し、端末の表示セル幅に基づいてタブを整列する。 |
| [#936](https://github.com/meta/muse-gadget-sdk/pull/936) | WAVファイルが途中で途切れている場合にエラーを通知し、長さが未確定の音声ストリームは末尾まで読み込めるようにする。 |
| [#937](https://github.com/meta/muse-gadget-sdk/pull/937) | Bluetooth設定前に不正なペアリングタイムアウトを検出し、秒単位まで正確なセットアップ時間を表示する。 |
| [#942](https://github.com/meta/muse-gadget-sdk/pull/942) | DNS名前解決と通知済みのメディアアドレスへの接続を同じ期限内で並行して行い、ICE接続の信頼性を向上させる。 |
| [#943](https://github.com/meta/muse-gadget-sdk/pull/943) | RTPタイムスタンプが切り替わった際に未完成のH.264データを破棄し、キーフレームを要求して復旧を促す。 |
| [#945](https://github.com/meta/muse-gadget-sdk/pull/945) | NDJSONストリームのUTF-8デコードを厳格化し、不正な文字エンコーディングを拒否する。分割受信した日本語テキストやUTF-8 BOMへの対応は維持する。 |
| [#946](https://github.com/meta/muse-gadget-sdk/pull/946) | Unicodeの非前進結合記号・囲み結合記号を基底文字と一緒に扱い、端末で文字の折り返しやタブの位置が崩れるのを防ぐ。 |
| [#983](https://github.com/meta/muse-gadget-sdk/pull/983) | マイク入力キューの競合により余分な音声フレームが破棄される不具合を修正し、不必要な40ミリ秒の音声欠落を防ぐ。 |
| [#995](https://github.com/meta/muse-gadget-sdk/pull/995) | PortAudioの入力オーバーフロー・出力アンダーフローが発生したコールバックを集計し、バッファ処理を変更せずに音声デバイスの不具合を可視化する。 |
| [#1002](https://github.com/meta/muse-gadget-sdk/pull/1002) | 通話の保留や半二重モードなどで送信前に破棄されたマイク入力の実際の長さを、閾値によるミュートとは別に計測する。 |
| [#1004](https://github.com/meta/muse-gadget-sdk/pull/1004) | 入力を正規化せず、分解された結合記号を基底文字と一緒に扱う端末編集操作を実装する。 |
| [#1008](https://github.com/meta/muse-gadget-sdk/pull/1008) | 折り返し付近の空白をまたぐ端末チャットの編集中に、カーソル位置を区別できるようにする。 |
| [#1012](https://github.com/meta/muse-gadget-sdk/pull/1012) | マイク入力のバッファが残っていても全二重ビデオ通話を停止できるようにする。半二重処理は維持する。 |
| [#1041](https://github.com/meta/muse-gadget-sdk/pull/1041) | 日本語の全角空白や改行禁止スペースを含むUnicode空白文字を、端末入力時に保持する。 |
| [#1048](https://github.com/meta/muse-gadget-sdk/pull/1048) | 連続した読み取りの間に破棄されたマイク入力バッファを報告し、キュー由来の欠落と他の音声抑制を区別できるようにする。 |
| [#1049](https://github.com/meta/muse-gadget-sdk/pull/1049) | 端末チャットでゼロ幅結合子・非結合子を保持し、ペルシア語・インド系文字や結合絵文字が通知なく変わるのを防ぐ。 |
| [#1051](https://github.com/meta/muse-gadget-sdk/pull/1051) | 端末チャットの送信時にコードのインデントやUnicode空白を含む行頭・行末の空白を保持する。 |
| [#1055](https://github.com/meta/muse-gadget-sdk/pull/1055) | デバッグログに受信音声・全ゼロ音声・再生キューに入ったPCMの量を集計し、音声サンプルや文字起こしを記録せずに無音の原因を切り分けやすくする。 |
| [#1061](https://github.com/meta/muse-gadget-sdk/pull/1061) | Opus受信時にパディングのみのRTPパケットを除外し、不要な補間音声が生成されたり正常な音声パケットが破棄されたりするのを防ぐ。 |
| [#1063](https://github.com/meta/muse-gadget-sdk/pull/1063) | 有限長WAVデータの不完全なPCM16サンプルを黙って切り捨てず、既存の出力ファイルを上書きせずにエラーを通知する。 |
| [#1068](https://github.com/meta/muse-gadget-sdk/pull/1068) | Linuxのビデオ通話の終了時に、メディア接続未確立・有効な映像RTP未受信・受信済みだがフレーム未完成の3状態を区別して報告する。 |

**Apple MLX**

[#5179](https://github.com/ml-explore/mlx/pull/5179) — Huber損失の計算順序を変更し、float16の中間値のオーバーフローを防ぐ。

</details>

[公開プルリクエスト一覧](https://github.com/pulls?q=is%3Apr+author%3Anozomugit)

## 主な受賞・学術活動

- **[Prix Ars Electronica 2026](https://ars.electronica.art/negotiatinghumanity/en/view/ais-silent-omissions-39938ddb450c805fa16bc26f87c6891d/)** — 《AIが消し去る声》でDigital Humanity部門のHonorary Mentionを受賞
- **NeurIPS 2026** — Creative AI Trackで[ポスター発表](https://neurips.cc/virtual/2026/loc/sydney/poster/160694)、パネル[「Who Gets to Shape Culture?」](https://neurips.cc/virtual/2026/loc/sydney/special/181141)に登壇
- **AIES 2026** — [プログラム委員](https://www.aies-conference.com/2026/pcs/)

東京科学大学 研究員 · [理化学研究所](https://www.bdr.riken.jp/ja/research/labs/kataoka-y/index.html) 元客員研究員 · 東京藝術大学大学院 美術研究科 先端芸術表現専攻 修士（美術） · 慶應義塾大学 総合政策学部卒業

## お問い合わせ

モデルが何の警告も出さずに入力の一部を捨ててしまう事例に出会った方は、ぜひ、現象を再現できる小さな例をお寄せください。

関連するリポジトリのIssueも歓迎します。研究・制作に関するお問い合わせは[ウェブサイト](https://nozomukubota.com/)から。
