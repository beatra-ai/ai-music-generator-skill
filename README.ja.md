# AI Music Generator Skill

[English](./README.md) | [简体中文](./README.zh-CN.md) | 日本語

> 👉 こちらもどうぞ [Lyrics to Song Skill](https://github.com/beatra-ai/lyrics-to-song-skill)

テーマ、歌詞、参考音源から、楽曲・インスト・サウンドトラックを作成。Claude Code、Cursor、Codex、Windsurf、Cline、OpenClaw のどれからでもそのまま使えます。

> [!IMPORTANT]
> 生成には [Beatra](https://beatra.ai?utm_source=github&utm_medium=flagship&utm_campaign=ai-music-generator-skill) アカウントが必要で、クレジットを消費します。スキル自体のインストールは無料です。

| 項目 | 内容 |
| --- | --- |
| **できること** | テーマ、歌詞、映像、または参考音源から、ジャンル、構成、ボーカルを整理し、試聴できる楽曲、インスト、BGM、動画音楽を制作して重要な点を絞って改善します。 |
| **モデル** | Suno 6、MiniMax Music 3.0 |
| **動作要件** | Python 3.10 以上と、`SKILL.md` を読み込めるエージェント |
| **費用** | インストールは無料。新規 Beatra アカウントには有効期限なしの初期クレジット 600 が付与されます（カード登録不要）。自動更新なしの買い切り制：Starter $9.90（17,000 クレジット・30 日間）または有効期限なしの追加パック $5（7,500 クレジット）から。課金は、その生成を明示的に依頼したとき、または価格カードを承認したときのみ実行されます。 |
| **対応エージェント** | Claude Code、Cursor、Codex、Windsurf、Cline、OpenClaw |

<p align="center"><img src="assets/cover.webp" width="800" alt="深夜に誰もいない街をドライブする曲「Green Lights All the Way」のカバーアート。Beatra AI で生成。"></p>

*深夜に誰もいない街をドライブする曲「Green Lights All the Way」のカバーアート。Beatra AI で生成。*

| Skill | Entry point | Version |
| --- | --- | --- |
| [`music-generation-studio`](skills/music-generation-studio) | [SKILL.md](skills/music-generation-studio/SKILL.md) | 0.3.5 |

このリポジトリは [beatra-ai/beatra-skills](https://github.com/beatra-ai/beatra-skills/tree/main/skills/music-generation-studio) から自動的に公開されています。問題の報告はそちらへお願いします。

このスキルは `ai-music-generator` としても知られています（インストール名：`music-generation-studio`）。

## インストール

Beatra のリモート MCP サーバーに直接接続する場合（標準 MCP OAuth によるブラウザサインイン、または SSH／コンテナ向けの[デバイス認証](https://docs.beatra.ai/ja/docs/agent-connect?utm_source=github&utm_medium=flagship&utm_campaign=ai-music-generator-skill)）：

```bash
claude mcp add --transport http beatra https://mcp.beatra.ai/mcp
```

[`skills`](https://skills.sh) CLI を使う場合：

```bash
npx skills add beatra-ai/ai-music-generator-skill
```

Claude Code プラグインとして：

```bash
claude plugin marketplace add beatra-ai/ai-music-generator-skill
claude plugin install music-generation-studio@ai-music-generator-skill
```

Codex プラグインとして：

```bash
codex plugin marketplace add beatra-ai/ai-music-generator-skill
codex plugin add music-generation-studio@ai-music-generator-skill
```

GitHub Copilot CLI プラグインとして：

```bash
copilot plugin marketplace add beatra-ai/ai-music-generator-skill
copilot plugin install music-generation-studio@ai-music-generator-skill
```

Gemini CLI 拡張機能として：

```bash
gemini extensions install https://github.com/beatra-ai/ai-music-generator-skill
```

Antigravity CLI プラグインとして：

```bash
agy plugin install https://github.com/beatra-ai/ai-music-generator-skill
```

GitHub CLI を使う場合：

```bash
gh skill install beatra-ai/ai-music-generator-skill music-generation-studio
```

または、このリポジトリをクローンして `skills/music-generation-studio` を次の場所にコピーします：Claude Code は `~/.claude/skills/`、Cursor は `~/.cursor/skills/`、Codex は `~/.agents/skills/`、Windsurf は `~/.codeium/windsurf/skills/`、Cline は `~/.cline/skills/`、OpenClaw は `~/.openclaw/skills/`。

または、次の文をエージェントに貼り付けてください：

```text
https://github.com/beatra-ai/ai-music-generator-skill から music-generation-studio スキル（フォルダ skills/music-generation-studio）をインストールし、その SKILL.md に従って私の Beatra アカウントに接続してください。
```

クリーン環境で動作確認済み：Antigravity CLI (2026-11-09)。

## 作例

<p align="center"><img src="assets/cover.webp" width="800" alt="深夜に誰もいない街をドライブする曲「Green Lights All the Way」のカバーアート。Beatra AI で生成。"></p>

[▶ 試聴する（MP3）](assets/sample.mp3)

*「Green Lights All the Way」の冒頭 60 秒。深夜のドライブというテーマから作詞・制作した、女性ボーカルのインディーポップ。Beatra AI で生成。*

エージェントへの依頼例：

```text
深夜に誰もいない街をドライブする、女性ボーカルの明るい英語インディーポップを作詞・制作して。出だしは静かで落ち着かず、最後のサビで解放感が出るように。
```

プロンプト：

```text
Upbeat English indie-pop single about a late-night drive through an empty city. Arc: restless and quiet at the start, lifting into carefree release by the final chorus. Driving straight eighth-note groove, mid-fast tempo feel. Chorus-pedal electric guitar arpeggios, pulsing analog synth bass, bright vintage polysynth pads, crisp live drums with tambourine on the chorus. Compact conversational verses, rising pre-chorus, wide vowel-led chorus hook, short instrumental synth-guitar break, final chorus gains stacked harmonies, clean ending. Warm, slightly breathy female lead, natural English. Polished modern indie mix, wide stereo, warm tape sheen.
```

## 入力と出力

| | 種類 | 形式 | 仕様 |
| --- | --- | --- | --- |
| **入力** | テキスト：テーマ、歌詞の一節、映像の場面、または自作の歌詞 | — | — |
| **入力** | 音声：アレンジ用の参考音源（任意） | FLAC、MP3、WAV | 6〜480 秒 |
| **出力** | テキスト：ジャンル、感情、構成、歌いやすい歌詞、ボーカルの方向 | — | 編集可能 |
| **出力** | 音声：試聴できる楽曲、インスト、BGM、ジングル | — | — |

## 技術仕様と出力上限

2026-12-09 時点。最新の一覧：https://docs.beatra.ai/ja/docs/models

- **アップロード** — 1 ファイルあたり最大 100 MB。下記の各モデルの入力制限も適用されます
- **テキストから音楽** — 2 モデル（Suno 6、MiniMax Music 3.0）／MP3
  - Suno 6：プロンプトは最大 500、歌詞は最大 5000、タイトルは最大 80 文字
  - MiniMax Music 3.0：プロンプトは最大 2000、歌詞は最大 3500、タイトルは最大 100 文字
- **参照音声から音楽** — 2 モデル（Suno 6、MiniMax Music 3.0）／MP3
  - Suno 6：プロンプトは最大 500、歌詞は最大 5000、タイトルは最大 80 文字／参照音声 6〜480 秒（FLAC、MP3、WAV）
  - MiniMax Music 3.0：プロンプトは最大 300、歌詞は最大 1000、タイトルは最大 100 文字／参照音声 6〜360 秒、最大 50 MB（FLAC、MP3、WAV）

## 得られるもの

- **音楽のアイデア全体を育てる** — 断片から、タイトル、フック、歌詞、構成、ボーカル、アレンジを一貫した楽曲設計にまとめます。
- **用途に合う制作ルートを選ぶ** — ボーカル曲、インスト、BGM、ジングル、動画音楽、多言語曲、参考音源からの新しいアレンジを選べます。
- **最も良い結果を選んで磨く** — 返された全バージョンを聴き、良い点を残し、最も大きな課題を次の制作案で改善します。

## 活用シーン

- **アイデアからオリジナル曲** — 物語、感情、歌詞の断片、フックから、構成と個性が明確なボーカル曲を作ります。
- **歌詞から楽曲** — 用意した完全な歌詞を使うか、歌いやすい歌詞を整えてから、ジャンル、声、アレンジを決めます。
- **動画、キャンペーン、ブランド音楽** — テンポ、感情、会話の余白、終わり方に合わせてBGM、動画音楽、ジングル、ブランド音楽を作ります。
- **ゲーム、ポッドキャスト、プロダクト体験** — 用途に合わせて、テーマ音楽、イントロ、トランジション、雰囲気を支えるインストゥルメンタル・キューを作ります。
- **多言語曲と参考音源を使ったアレンジ** — バイリンガル曲や参考音源からの新アレンジを計画し、生成結果の旋律、声の質感、エネルギー、アレンジを確認します。

## よくある質問

### この音楽生成スタジオでは何を作れますか？

オリジナル曲、インスト、BGM、動画・ゲーム音楽、ジングル、ブランド音楽、ポッドキャストテーマ、多言語曲、参考音源からの新しいアレンジを制作できます。

### 歌詞を書いたり、用意した歌詞を使ったりできますか？

はい。要件から歌いやすい歌詞を作ることも、用意した完成済みの歌詞を使うこともでき、選んだジャンル、感情、構成、歌唱、アレンジの方向に合わせます。

### インスト、ループBGM、目標の長さはどう設計しますか？

目標尺、終わり方、ループ位置、エネルギーの流れ、会話の余白、楽器編成を指定すると、その長さとループ位置で、流す場面に合わせた曲を作ります。

### どの音楽モデルを使いますか？

標準はSuno 6です。要件に合えば、利用できる別の音楽モデルを指定することもできます。

### 参考音源から新しいアレンジを作れますか？

はい。残したい部分と変えたい部分を伝えると、旋律、声の質感、エネルギー、楽器、アレンジをそれに沿って組み立てた新しいアレンジを作ります。

## 更新とセキュリティ

2026 年 10 月のリリース以降、このスキルに自動更新機能はありません。インストールしたファイルだけを実行し、
自動的に置き換えることはありません。更新はインストールに使ったツール（`npx skills update music-generation-studio` または
`gh skill update music-generation-studio`）で行ってください。詳細はスキル内の `references/updates-and-security.md` を参照してください。

## ライセンス

このリポジトリのスキルファイル（`SKILL.md`、リファレンス、スクリプト）とこの README は [MIT-0](LICENSE) で提供しています。商用を含め、自由に使用・改変・再配布でき、クレジット表記は不要です。

生成は Beatra のクラウドサービスで行われ、[Beatra 利用規約](https://beatra.ai/terms?utm_source=github&utm_medium=flagship&utm_campaign=ai-music-generator-skill)が適用されます。

## リンク

- スキルページ — https://beatra.ai/skills/music-generation-studio?utm_source=github&utm_medium=flagship&utm_campaign=ai-music-generator-skill
- ウェブサイト — https://beatra.ai?utm_source=github&utm_medium=flagship&utm_campaign=ai-music-generator-skill
- ドキュメント — https://docs.beatra.ai?utm_source=github&utm_medium=flagship&utm_campaign=ai-music-generator-skill
- コンソール — https://console.beatra.ai
- AI エージェント向け — https://beatra.ai/llms.txt （インデックス）· https://beatra.ai/llms-full.txt （全スキルを 1 ファイルに）
