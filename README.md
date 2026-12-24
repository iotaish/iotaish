# ishp@ctrin

<p>
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python" />
  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript" />
  <img src="https://img.shields.io/badge/Solidity-363636?style=flat-square&logo=solidity&logoColor=white" alt="Solidity" />
  <img src="https://img.shields.io/badge/Polars-CD792C?style=flat-square&logo=polars&logoColor=white" alt="Polars" />
  <img src="https://img.shields.io/badge/DuckDB-1A1A1A?style=flat-square&logo=duckdb&logoColor=FFF000" alt="DuckDB" />
  <img src="https://img.shields.io/badge/Bun-000000?style=flat-square&logo=bun&logoColor=white" alt="Bun" />
  <img src="https://img.shields.io/badge/Deno-000000?style=flat-square&logo=deno&logoColor=white" alt="Deno" />
  <img src="https://img.shields.io/badge/Cloudflare_Workers-F38020?style=flat-square&logo=cloudflare&logoColor=white" alt="Cloudflare Workers" />
  <img src="https://img.shields.io/badge/uv-DE5FE9?style=flat-square&logo=astral&logoColor=white" alt="uv" />
</p>

情報工学科（CS）専攻。
共通中間表現（IR）による双方向トランスパイラや数理モデルの厳密実装、ブラウザ・ローカル完結の解析／レンダリングツール、および多段階の型変換を排したソフトウェア設計（スペードアーキテクチャ）を軸に開発を行っています。

## 目次 <!-- omit in toc -->

- [1. 主要プロジェクト][主要プロジェクト]
   - [1.1. データ工学・トランスパイラ・数理モデル][データ工学・トランスパイラ・数理モデル]
   - [1.2. ブラウザ・デスクトップアプリ・レンダリング][ブラウザ・デスクトップアプリ・レンダリング]
   - [1.3. 開発者ツール・ワークフロー自動化][開発者ツール・ワークフロー自動化]
   - [1.4. コミュニティ・基盤運用][コミュニティ・基盤運用]
- [2. 技術スタック・言語ポートフォリオ][技術スタック・言語ポートフォリオ]
- [3. 設計原則][設計原則]

## 1. 主要プロジェクト

### 1.1. データ工学・トランスパイラ・数理モデル

1. **[`rosettabular`][repo-rosettabular]** — Excel / Power BI ⇔ Polars / Malloy (DuckDB) 双方向トランスパイラ
   - Excel / Power BI（`PBIP`, `.pbit`, `.pbix`, `.xlsx`）と実行可能な `uv` Python プロジェクト（Parquet・Polars・Malloy / DuckDB）を、言語間・形式間の直接変換を行わず共通中間表現（`ProjectIR` / `ProjectBundle`）経由で丸ごと双方向変換する CLI ツールおよび Python ライブラリです（PyPI 公開）。
   - ETL（Power Query M ⇔ Polars `LazyFrame`）、セマンティックモデル（TMDL / DAX ⇔ Malloy）、および Excel 構造化参照ライブ数式の 3 トラックについて安全サブセットを定義し、未対応構文を黙って誤訳せず行・列・セル位置つきの構造化診断（`Diagnostic`）および `audit` カバレッジ検証を提供します。
1. **[`dynaflux`][repo-dynaflux]** — Autonomous Verifiable Thermostatic Currency
   - 2つの時間スケールの指数減衰状態（`late` / `early`）により通貨発行量と移転税率を自律制御する $O(1)$ サーモスタット暗号資産プロトコルです。
   - 区間縮小つきパデ型有理関数近似による減衰計算、微分方程式の厳密積分による**完全な分割不変性（Path-Independent Split-Invariance）**、および `stateHash` 監査チェーンを備え、Ethereum Sepolia と Cloudflare Workers（Discord Bot）を直結してサーバーレスで稼働します。

### 1.2. ブラウザ・デスクトップアプリ・レンダリング

1. **[`typing-summary`][repo-typing-summary]** — レイアウト非依存タイピング練習・運指分析アプリ
   - QWERTY を前提とせずカスタム配列（レイヤー・Shift・指担当）に対応し、打鍵テンポ（IKI）・ダイグラフ・同一指連続（SFB）・ローマ字複数綴りの運指効率を実測分析して弱点特訓ドリルへ繋げる、ローカル完結型のタイピング練習・統計分析アプリです（Bun + バニラ HTML/CSS/TypeScript + Tauri デスクトップ版）。
   - 打鍵ログをローカル SQLite（WAL）へ永続化し、Malloy / DuckDB によるリアルタイム集計モデル、`READ_ONLY` ガードレールつき stdio MCP サーバー、および OpenAI 互換ローカル LLM（Ollama / LM Studio）と連携する自然言語分析エージェント（回帰評価スイート完備）を備えています。
1. **[`key2pdf`][repo-key2pdf]** — Pure JavaScript Apple Keynote (`.key` / `.iwa`) → PDF レンダラ
   - 外部サーバーや macOS / Keynote.app、WebAssembly に依存せず、ブラウザ・拡張機能・JS ランタイム上で Apple Keynote ファイル（`.key` / `.iwa`）を PDF へ変換する純 JavaScript ライブラリです。
   - `QuickLook/Preview.pdf` の優先無変換抽出に加え、内蔵プレビューを持たない近年の `.key` についても `.iwa` アーカイブのグループ・接続線・ベジェ図形・文字装飾・表セルを解析し、Canvas 描画からマルチページ PDF 1.4 を生成します（Playwright Chromium を用いた Keynote 純正 PDF との回帰差分検収機構つき）。
1. **[`manaba-extension`][repo-manaba-extension]** — manaba (`*.manaba.jp`) 向けクロスブラウザ拡張機能
   - 千葉工業大学 manaba を含む `*.manaba.jp` 向けに、提出ファイルのアップロード前後リネーム、`key2pdf` 統合による `.key` ファイルのブラウザ内事前 `.pdf` 変換・即時プレビュー、および複数資料の同時ウィンドウ表示を提供するクロスブラウザ拡張機能です（Chrome / Edge / Firefox 対応）。
   - 追加サーバー不要で完結する設計を基本としつつ、任意で同梱の Deno ローカル変換エンドポイント（Keynote / LibreOffice）を併用できるほか、変換不可時の元ファイル保存フォールバックと禁止文字サニタイズを備えています。

### 1.3. 開発者ツール・ワークフロー自動化

1. **[`zipdir`][repo-zipdir]** — 宣言的ルールに基づくディレクトリ・パッケージング CLI
   - `.gitignore` 風の直感的なルール記法（`.zipignore`）により、`.git/` やビルド中間生成物（`.aux`, `.log` 等）を一括除外しつつ、必要な成果物（`out/report.pdf` 等）だけを救出・再配置・リネームして ZIP 化する Python 製 CLI ツールです。
   - 4階層カスケードのルール優先度解決、`--explain` による評価診断、および容量上限・空アーカイブ防止ガードを備えています。
1. **[`karabiner-json-generator`][repo-karabiner]** — Karabiner-Elements 設定ジェネレータ
   - 冗長な JSON ボイラープレートを排し、簡潔な YAML 定義から macOS Karabiner-Elements 用の `complex_modifications` ルールを生成するツールです。

### 1.4. コミュニティ・基盤運用

1. **[`cit-cs-hub`][org-cit-cs-hub]** — 千葉工業大学 情報工学科コミュニティ Organization
   - 講義知見の体系的アーカイブ、Fork & PR による課題コードの相互ピアレビュー、および GitHub Rulesets と Verified 署名を組み合わせた実践的な開発ガバナンス基盤を設計・運用しています。

## 2. 技術スタック・言語ポートフォリオ

| 領域 | 技術スタック・ツール | 主な適用領域・プロジェクト |
|---|---|---|
| **Data & Analytics** | Polars, DuckDB, Malloy, SQLite, Parquet, Power Query M, DAX / TMDL | 共通 IR 双方向トランスパイラ（`rosettabular`）、セマンティック集計・打鍵解析（`typing-summary`） |
| **Web, Client & Edge** | TypeScript, Vanilla JS, Bun, Deno, Tauri, Cloudflare Workers, WebExtensions | ブラウザ内レンダラ（`key2pdf`）、拡張機能（`manaba-extension`）、ローカル Web / デスクトップアプリ（`typing-summary`）、エッジ実行 |
| **Systems & Logic** | Python, C, Shell, MCP (stdio) | CLI ツール・ライブラリ開発（`rosettabular`, `zipdir`, `karabiner-json-generator`）、ローカル LLM 連携・自動化 |
| **Smart Contract** | Solidity, Ethereum (EVM) | プロトコル設計、検証可能な自律経済モデル（`dynaflux`） |
| **Dev Environment** | uv, Ruff, Pyright, mypy, pytest, Playwright, GitHub Rulesets, SSH Commit Signing | 厳格な静的解析、差分回帰検証、PyPI / Release パッケージング、Git/GitHub ガバナンス |
| **Documentation** | LaTeX, Markdown (markdownlint 準拠) | 学術レポート、3本柱仕様書体系（`breakdown/` 構造化） |

## 3. 設計原則

1. **スペードアーキテクチャ (Spade Architecture)**
   - 入力事実の最小定義（Tip / 切っ先）、関係・グラフによる正規空間（Wings / 翼）、Malloy・DAX・CSS 等による宣言的集約（Handle / 柄）、および出力射影（Base / 裾）の4層で責務を分離し、中間の冗長なデータ構造変換を排除します。
1. **3本柱の仕様書体系 (3-Pillar Specifications)**
   - 課題の再帰的分解ツリー（`breakdown/`）、実装・思考・ドメインの衛生規律（`hygiene/`）、および運用手順（`procedures/`）によって「Why & Intent」を単一情報源（SSOT）として管理します。

[主要プロジェクト]: #1-主要プロジェクト
[データ工学・トランスパイラ・数理モデル]: #11-データ工学トランスパイラ数理モデル
[ブラウザ・デスクトップアプリ・レンダリング]: #12-ブラウザデスクトップアプリレンダリング
[開発者ツール・ワークフロー自動化]: #13-開発者ツールワークフロー自動化
[コミュニティ・基盤運用]: #14-コミュニティ基盤運用
[技術スタック・言語ポートフォリオ]: #2-技術スタック言語ポートフォリオ
[設計原則]: #3-設計原則
[repo-rosettabular]: https://github.com/iotaish/rosettabular
[repo-dynaflux]: https://github.com/iotaish/dynaflux
[repo-typing-summary]: https://github.com/iotaish/typing-summary
[repo-key2pdf]: https://github.com/iotaish/key2pdf
[repo-manaba-extension]: https://github.com/iotaish/manaba-extension
[repo-zipdir]: https://github.com/iotaish/zipdir
[repo-karabiner]: https://github.com/iotaish/karabiner-json-generator
[org-cit-cs-hub]: https://github.com/cit-cs-hub
