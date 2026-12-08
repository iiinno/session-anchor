# session-anchor

AIとのセッションが長くなると、序盤に伝えた指示や制約、方針を忘れやすくなる問題に対処するエージェントスキルです。セッションを1ターンずつ振り返って合意事項を整理し、ワークスペースの `.session-anchor.md` に保存したうえで、今後の進め方をユーザーへ宣言します。

![普通の圧縮とsession-anchorの比較](./assets/concept-eli5.svg)

## 背景と課題

通常のコンテキスト圧縮（`/compact` など）は、会話が長くなったときにトークン数を抑えるため古い履歴を削ります。その結果、序盤に与えた「目的」「禁止事項」「方針」まで薄れたり消えたりして、AIが直近の作業だけを基準に動き出すことがあります。

`session-anchor` は、時系列の「ターン別振り返り」と、いま有効な「合意事項（Active Anchor）」を分けて管理し、ユーザーの前で認識を揃え直してから作業を再開します。

## 主な特徴

1. 一次ソースの参照
   可能な環境では `transcript.jsonl` などの履歴ログや既存の `.session-anchor.md` を読み込み、元のユーザー発話（`USER_INPUT`）を1ターン目から辿ります。履歴ファイルを参照できない場合も推測で補完せず、コンテキスト内で確認できる範囲と欠落の可能性を明記します。
2. 2層構造での整理
   各ターンの指示・意図・決定事項・結果を記録する「ターン別振り返り」と、現在有効なルール・方針の変遷・却下済み事項・現在地を1枚にまとめた「Active Anchor」に分けて整理します。
3. ズレの自己点検（Drift Check）
   直近の作業や判断が、1ターン目の思想や途中で追加された制約から逸脱していないかを自己監査して報告します。
4. `.session-anchor.md` 保存と `/compact` 連携
   整理した内容をワークスペース直下の `.session-anchor.md` に保存します（読み取り専用・書き込み禁止の指定がある場合は除く）。標準の `/compact` を実行したあとでも、同ファイルを読み込むことで前提を復元できます。
5. 宣言直後の一時停止
   宣言を出力した直後はファイル編集やコマンド実行へ勝手に入らず、ユーザーの承認または修正指示を待って一時停止します。

## 処理の流れ

![Session Anchor ワークフロー](./assets/workflow.svg)

## インストール

### Skills Manager を使う場合

```bash
skills-manager-cli skills install https://github.com/iiinno/session-anchor
skills-manager-cli skills deploy session-anchor --agent claude_code
```

配布先の `--agent` には利用しているエージェント（`claude_code`、`codex`、`antigravity`、`gemini_cli` など）を指定してください。

### 手動で配置する場合

このリポジトリの `SKILL.md` を、利用しているエージェントのスキルディレクトリ（例：`~/.claude/skills/session-anchor/SKILL.md`）へコピーします。

## 使い方

セッションが長くなったときや、AIと認識を揃え直したいときに次のように指示します。

- `/session-anchor`
- 「セッションを振り返って」
- 「最初の指示を確認して」
- 「認識を合わせて」
- 「コンテキストを整理して」

### `/compact` と組み合わせる推奨フロー

1. `session-anchor` を実行し、出力された宣言にズレがないか確認します（必要なら修正を指示します）。
2. `/compact` を実行して会話履歴を圧縮します。
3. 「`.session-anchor.md` を読んで作業を再開して」と伝え、続きの作業を進めます。

## 保存されるファイル

実行時にワークスペース直下へ `.session-anchor.md` が作成または更新されます。主な構成は以下のとおりです。

- 最上位の目的・思想（Why）
- 現行ルール・制約（Must / Must Not）
- やらないこと・却下済み事項（Non-Goals / Rejected）
- 方針の変遷（Changelog）
- 現在地と決定事項（State & Decisions）
- 直近のズレ自己点検（Drift Check）
- これからの進め方（Next Plan）
- ターン別振り返り（Audit Log）
