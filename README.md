<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/hero-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="./assets/hero-light.svg" />
    <img alt="ishp@ctrin — Spade Architecture &amp; Systems Craft" src="./assets/hero-dark.svg" width="100%" />
  </picture>

  <br /><br />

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

  <p>
    <i>「同じ属性を何段もの型へ詰め替えるのではなく、構造そのものを美しく組む。」</i>
  </p>

  <p>
    千葉工業大学 情報工学科（CS）で学びながら、<b>共通中間表現（IR）の双方向トランスパイラ</b>、<b>厳密な閉形式の数理モデル</b>、<b>ブラウザ・ローカル完結のレンダラ／解析ツール</b>をつくっています。<br />
    外部サーバーや過剰な抽象化に頼らず、手元で気持ちよく動き、壊れにくい道具を設計するのが好きです。
  </p>
</div>

---

## ✦ Featured Craft

<table width="100%">
  <tr>
    <td width="50%" valign="top">
      <h3>🗿 <a href="https://github.com/iotaish/rosettabular">rosettabular</a></h3>
      <p><sub><b>Bidirectional Tabular Transpiler · PyPI</b></sub></p>
      <p>
        Excel / Power BI（<code>PBIP</code>・<code>.pbit</code>・<code>.pbix</code>・<code>.xlsx</code>）と実行可能な <code>uv</code> Python プロジェクト（Parquet・Polars・Malloy / DuckDB）を、直接変換せず共通 IR（<code>ProjectIR</code>）経由で丸ごと往復させる CLI &amp; ライブラリ。
      </p>
      <p>
        ETL（M ⇔ Polars）・セマンティック（DAX / TMDL ⇔ Malloy）・Excel 構造化数式の安全サブセットを定義し、未対応構文を黙って誤訳せず位置情報つき <code>Diagnostic</code> と <code>audit</code> で可視化します。
      </p>
      <p><code>Python</code> <code>Polars</code> <code>DuckDB</code> <code>Malloy</code> <code>DAX</code> <code>Power Query M</code></p>
    </td>
    <td width="50%" valign="top">
      <h3>⌨️ <a href="https://github.com/iotaish/typing-summary">typing-summary</a></h3>
      <p><sub><b>Biomechanical Typing Lab · Web / Tauri / MCP</b></sub></p>
      <p>
        QWERTY を前提とせずカスタム配列の運指ボトルネック（IKI・ダイグラフ・同一指連続・ローマ字複数綴り）を実測分析し、弱点特訓ドリルへ直結させるローカル完結型タイピング解析アプリ。
      </p>
      <p>
        SQLite（WAL）＋ Malloy / DuckDB リアルタイム集計、<code>READ_ONLY</code> ガードレールつき stdio MCP サーバー、Ollama / LM Studio 連携の自然言語分析エージェント（回帰評価スイート完備）まで統合しています。
      </p>
      <p><code>TypeScript</code> <code>Bun</code> <code>Tauri</code> <code>SQLite</code> <code>Malloy</code> <code>DuckDB</code> <code>MCP</code></p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3>📄 <a href="https://github.com/iotaish/key2pdf">key2pdf</a></h3>
      <p><sub><b>Zero-Server Keynote → PDF Renderer</b></sub></p>
      <p>
        外部サーバーも macOS / Keynote.app も WebAssembly も使わず、ブラウザと純 JavaScript だけで Apple Keynote（<code>.key</code> / <code>.iwa</code>）をマルチページ PDF 1.4 へ描き出すレンダラ。
      </p>
      <p>
        <code>QuickLook/Preview.pdf</code> の高速抽出に加え、内蔵プレビューのない近年の <code>.key</code> も <code>.iwa</code> のグループ・接続線・ベジェ図形・文字装飾・表セルまで解析し、Keynote 純正 PDF との差分回帰検収で精度を磨いています。
      </p>
      <p><code>JavaScript</code> <code>Deno</code> <code>Canvas</code> <code>PDF 1.4</code> <code>Playwright</code></p>
    </td>
    <td width="50%" valign="top">
      <h3>⚖️ <a href="https://github.com/iotaish/dynaflux">dynaflux</a></h3>
      <p><sub><b>Autonomous Verifiable Thermostatic Currency</b></sub></p>
      <p>
        2 つの時間スケールの指数減衰状態（<code>late</code> / <code>early</code>）により、通貨発行量と移転税率を自律制御する <i>O</i>(1) サーモスタット暗号資産プロトコル。
      </p>
      <p>
        区間縮小つきパデ有理関数近似と微分方程式の厳密積分による<b>完全な分割不変性</b>、および <code>stateHash</code> 監査チェーンを備え、Ethereum Sepolia と Cloudflare Workers（Discord Bot）を直結してサーバーレス稼働します。
      </p>
      <p><code>Solidity</code> <code>EVM</code> <code>Python</code> <code>Cloudflare Workers</code> <code>Closed-Form Math</code></p>
    </td>
  </tr>
</table>

## ✦ Tools, Extensions & Community

<table width="100%">
  <tr>
    <td width="50%" valign="top">
      <h3>🧩 <a href="https://github.com/iotaish/manaba-extension">manaba-extension</a></h3>
      <p><sub><b>Cross-Browser Extension · Chrome / Edge / Firefox</b></sub></p>
      <p>
        千葉工業大学 manaba（<code>*.manaba.jp</code>）の小さなストレスを解消する拡張機能。提出ファイルのアップロード前後リネーム、<code>key2pdf</code> 統合による <code>.key</code> のブラウザ内事前 <code>.pdf</code> 変換＆即プレビュー、複数資料の同時ウィンドウ表示をサーバー不要で実現します（任意の Deno ローカル変換併用可）。
      </p>
      <p><code>JavaScript</code> <code>Deno</code> <code>WebExtensions</code> <code>key2pdf</code></p>
    </td>
    <td width="50%" valign="top">
      <h3>📦 <a href="https://github.com/iotaish/zipdir">zipdir</a></h3>
      <p><sub><b>Declarative Directory Packaging CLI</b></sub></p>
      <p>
        <code>.gitignore</code> 風の <code>.zipignore</code> により、<code>.git/</code> や LaTeX 中間生成物を一括除外しつつ必要な成果物（<code>out/report.pdf</code> 等）だけを救出・再配置・リネームして ZIP 化する Python 製 CLI。4 階層カスケードの優先度解決と <code>--explain</code> 診断を備えます。
      </p>
      <p><code>Python</code> <code>uv</code> <code>CLI</code></p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3>🎛️ <a href="https://github.com/iotaish/karabiner-json-generator">karabiner-json-generator</a></h3>
      <p><sub><b>Declarative Keymap Compiler · macOS</b></sub></p>
      <p>
        長大で壊れやすい Karabiner-Elements の JSON ボイラープレートから解放されるための、簡潔な YAML 定義 → <code>complex_modifications</code> JSON ジェネレータ。
      </p>
      <p><code>Python</code> <code>YAML</code> <code>Karabiner-Elements</code></p>
    </td>
    <td width="50%" valign="top">
      <h3>🏛️ <a href="https://github.com/cit-cs-hub">cit-cs-hub</a></h3>
      <p><sub><b>CIT Computer Science Community Organization</b></sub></p>
      <p>
        千葉工業大学 情報工学科の学習・開発コミュニティ Organization。講義知見の体系的アーカイブ、Fork &amp; PR による課題コードの相互ピアレビュー、GitHub Rulesets と SSH Verified 署名を組み合わせた開発ガバナンス基盤を設計・運用しています。
      </p>
      <p><code>GitHub Rulesets</code> <code>Peer Review</code> <code>SSH Signing</code></p>
    </td>
  </tr>
</table>

---

## ♠️ Design Philosophy

<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/spade-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="./assets/spade-light.svg" />
    <img alt="Spade Architecture — Tip, Wings, Handle, Base" src="./assets/spade-dark.svg" width="100%" />
  </picture>
</div>

> [!NOTE]
> **3本柱の仕様書体系（3-Pillar Specifications）** — コードの書き写しを排し、課題の再帰的分解ツリー（`breakdown/`）、実装・思考・ドメインの衛生規律（`hygiene/`）、運用手順（`procedures/`）によって **Why & Intent** を単一情報源（SSOT）として維持します。

---

## 🧰 Craft & Toolbox

| 領域 | よく使う道具 | 活躍している場所 |
|---|---|---|
| 📊 **Data & Analytics** | Polars, DuckDB, Malloy, SQLite, Parquet, Power Query M, DAX / TMDL | [`rosettabular`][repo-rosettabular], [`typing-summary`][repo-typing-summary] |
| 🌐 **Web, Client & Edge** | TypeScript, Vanilla JS, Bun, Deno, Tauri, Cloudflare Workers, WebExtensions | [`key2pdf`][repo-key2pdf], [`manaba-extension`][repo-manaba-extension], [`typing-summary`][repo-typing-summary] |
| ⚙️ **Systems & Logic** | Python, C, Shell, MCP (stdio) | [`rosettabular`][repo-rosettabular], [`zipdir`][repo-zipdir], [`karabiner-json-generator`][repo-karabiner] |
| ⛓️ **Smart Contract** | Solidity, Ethereum (EVM) | [`dynaflux`][repo-dynaflux] |
| 🛡️ **Quality & Governance** | uv, Ruff, Pyright, mypy, pytest, Playwright, GitHub Rulesets, SSH Signing | 静的解析・差分回帰検収・PyPI / Release 運用 |
| 📐 **Writing & Specs** | LaTeX, Markdown (`markdownlint`) | 学術レポート・3本柱仕様書体系 |

<br />

<div align="center">
  <sub>♠ Crafted with clarity, canonical IRs, and zero unnecessary conversions — <b>ishp@ctrin</b> ♠</sub>
</div>

[repo-rosettabular]: https://github.com/iotaish/rosettabular
[repo-dynaflux]: https://github.com/iotaish/dynaflux
[repo-typing-summary]: https://github.com/iotaish/typing-summary
[repo-key2pdf]: https://github.com/iotaish/key2pdf
[repo-manaba-extension]: https://github.com/iotaish/manaba-extension
[repo-zipdir]: https://github.com/iotaish/zipdir
[repo-karabiner]: https://github.com/iotaish/karabiner-json-generator
