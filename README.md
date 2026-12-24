<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/hero-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="./assets/hero-light.svg" />
    <img alt="ishp@ctrin — CS Student &amp; Software Craft" src="./assets/hero-dark.svg" width="100%" />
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
    千葉工業大学 情報工学科（CS）で学びながら、<b>「あったら気持ちいい」「仕組みから自分で解いてみたい」</b>と思ったものを形にしています。<br />
    データ基盤の双方向トランスパイラから、ブラウザだけで動く Keynote レンダラ、運指を科学するタイピング解析アプリ、閉形式の数理プロトコルまで、ジャンルをまたいで手を動かすのが好きです。
  </p>
</div>

---

## ✦ Featured Craft

共通 IR トランスパイラ・タイピング解析・Pure JS レンダラ・閉形式の数理プロトコルなど、現在もっとも力を入れている主力プロジェクトです。

<table width="100%">
  <tr>
    <td width="50%" valign="top">
      <h3>🗿 <a href="https://github.com/iotaish/rosettabular">rosettabular</a></h3>
      <p><sub><b>Bidirectional Tabular Transpiler · PyPI</b></sub></p>
      <p>
        Excel / Power BI（<code>PBIP</code>・<code>.pbit</code>・<code>.pbix</code>・<code>.xlsx</code>）と実行可能な <code>uv</code> Python プロジェクト（Parquet・Polars・Malloy / DuckDB）の世界を、共通 IR（<code>ProjectIR</code>）経由で丸ごと行き来する双方向トランスパイラ。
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
        気持ちよく打ちながら運指のボトルネック（IKI・ダイグラフ・同一指連続・ローマ字複数綴り）を暴き、弱点特訓ドリルへ直結させる配列非依存のローカルタイピング解析ラボ。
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
        外部サーバーも macOS / Keynote.app も WebAssembly もなし。ブラウザと純 JavaScript だけで Apple Keynote（<code>.key</code> / <code>.iwa</code>）をマルチページ PDF 1.4 へ描き出すレンダラ。
      </p>
      <p>
        <code>QuickLook/Preview.pdf</code> の高速抽出に加え、内蔵プレビューのない近年の <code>.key</code> も <code>.iwa</code> のグループ・接続線・ベジェ図形・文字装飾・表セルまで自前解析し、Keynote 純正 PDF との差分回帰検収で精度を磨いています。
      </p>
      <p><code>JavaScript</code> <code>Deno</code> <code>Canvas</code> <code>PDF 1.4</code> <code>Playwright</code></p>
    </td>
    <td width="50%" valign="top">
      <h3>⚖️ <a href="https://github.com/iotaish/dynaflux">dynaflux</a></h3>
      <p><sub><b>Autonomous Verifiable Thermostatic Currency</b></sub></p>
      <p>
        2 つの時間スケールの指数減衰状態（<code>late</code> / <code>early</code>）だけで通貨発行量と移転税率を自律調整する <i>O</i>(1) サーモスタット暗号資産プロトコル。
      </p>
      <p>
        区間縮小つきパデ有理関数近似と微分方程式の厳密積分による<b>完全な分割不変性</b>、および <code>stateHash</code> 監査チェーンを備え、Ethereum Sepolia と Cloudflare Workers（Discord Bot）を直結してサーバーレス稼働します。
      </p>
      <p><code>Solidity</code> <code>EVM</code> <code>Python</code> <code>Cloudflare Workers</code> <code>Closed-Form Math</code></p>
    </td>
  </tr>
</table>

## ✦ Tools, Extensions & Community

大学生活や日々の開発環境で感じる小さな不便を解消する拡張機能・CLI ツールと、学科コミュニティの基盤運用です。

<table width="100%">
  <tr>
    <td width="50%" valign="top">
      <h3>🧩 <a href="https://github.com/iotaish/manaba-extension">manaba-extension</a></h3>
      <p><sub><b>Cross-Browser Extension · Chrome / Edge / Firefox</b></sub></p>
      <p>
        千葉工業大学 manaba（<code>*.manaba.jp</code>）の日々の小さなストレスを解消する拡張機能。提出ファイルのアップロード前後リネーム、<code>key2pdf</code> 統合による <code>.key</code> のブラウザ内事前 <code>.pdf</code> 変換＆即プレビュー、複数資料の同時ウィンドウ表示をサーバー不要で実現します（任意の Deno ローカル変換併用可）。
      </p>
      <p><code>JavaScript</code> <code>Deno</code> <code>WebExtensions</code> <code>key2pdf</code></p>
    </td>
    <td width="50%" valign="top">
      <h3>📦 <a href="https://github.com/iotaish/zipdir">zipdir</a></h3>
      <p><sub><b>Declarative Directory Packaging CLI</b></sub></p>
      <p>
        <code>.gitignore</code> 風の <code>.zipignore</code> だけで <code>.git/</code> や LaTeX 中間生成物を掃き出しつつ、必要な成果物（<code>out/report.pdf</code> 等）だけを救出・再配置・リネームして ZIP 化する Python 製 CLI。4 階層カスケードの優先度解決と <code>--explain</code> 診断を備えます。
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

## 🧰 Craft & Toolbox

| 領域 | よく使う技術・ツール | 主な用途・プロジェクト |
|---|---|---|
| 📊 **Data & Analytics** | Polars, DuckDB, Malloy, SQLite, Parquet, Power Query M, DAX / TMDL | [`rosettabular`][repo-rosettabular], [`typing-summary`][repo-typing-summary] |
| 🌐 **Web, Client & Edge** | TypeScript, Vanilla JS, Bun, Deno, Tauri, Cloudflare Workers, WebExtensions | [`key2pdf`][repo-key2pdf], [`manaba-extension`][repo-manaba-extension], [`typing-summary`][repo-typing-summary] |
| ⚙️ **Systems & Logic** | Python, C, Shell, MCP (stdio) | [`rosettabular`][repo-rosettabular], [`zipdir`][repo-zipdir], [`karabiner-json-generator`][repo-karabiner] |
| ⛓️ **Smart Contract** | Solidity, Ethereum (EVM) | [`dynaflux`][repo-dynaflux] |
| 🛡️ **Quality & Governance** | uv, Ruff, Pyright, mypy, pytest, Playwright, GitHub Rulesets, SSH Signing | 静的解析・差分回帰検収・PyPI / Release 運用 |
| 📐 **Writing & Specs** | LaTeX, Markdown (`markdownlint`) | 学術レポート・ドキュメント整備 |

<details>
<summary>♠️ 設計メモ — 普段意識していること</summary>

- **スペードアーキテクチャ**: 処理の冗長性を「幅」として捉え、不要な型の詰め替えを避ける 4 層設計。
   - **切っ先（入力）**: 事実と接続だけを最小定義し、SSOT で入口を細く保つ。
   - **翼（正規空間）**: スペードで最も大きく膨らむ中核層。入力を関係演算やグラフ探索ができる表現（共通 IR・DB 等）へ持ち上げ、各処理が関心のある属性だけを扱い無関心な属性は透過させる。
   - **柄（宣言的集約）**: Malloy・DAX・CSS などの静的契約で必要な判断を導き、受け手へ命令的な集計を漏らさない。
   - **裾（接地）**: 結果を UI・PDF・次のスペードの切っ先など利用可能な形へ射影する。
- **3 本柱の仕様書体系**: `breakdown/`・`hygiene/`・`procedures/` でコードの書き写しを排し、意図（Why &amp; Intent）を単一情報源（SSOT）として保つドキュメント運用。

</details>

<br />

<div align="center">
  <sub>Built with curiosity &amp; craft — <b>ishp@ctrin</b> ♠</sub>
</div>

[repo-rosettabular]: https://github.com/iotaish/rosettabular
[repo-dynaflux]: https://github.com/iotaish/dynaflux
[repo-typing-summary]: https://github.com/iotaish/typing-summary
[repo-key2pdf]: https://github.com/iotaish/key2pdf
[repo-manaba-extension]: https://github.com/iotaish/manaba-extension
[repo-zipdir]: https://github.com/iotaish/zipdir
[repo-karabiner]: https://github.com/iotaish/karabiner-json-generator
