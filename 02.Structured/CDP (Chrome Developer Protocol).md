
#cdp #chrome #webdriver

**[CDP（Chrome DevTools Protocol）](https://chromedevtools.github.io/devtools-protocol/?utm_source=chatgpt.com)** は、**Chromium/Chrome 系ブラウザを外部プログラムから操作・計測・デバッグするためのプロトコル**です。
DevTools 自身もこれでブラウザと会話しています。

# **何ができる？**

- **ナビゲーション／DOM操作／JS評価／スクショ・PDF**、**ネットワークの傍受/モック**、**パフォーマンス計測**などを**コマンド（request）とイベント（push）でやり取りします。機能は「Network」「Runtime」「Page」などのドメイン**単位で分かれています。
  

# **どうやって話す？**

- 一般に **WebSocket で JSON メッセージ**を送受信します（DevTools の「Protocol monitor」でも同じ内容を直接見たり送ったりできます）。 
- 

# **どこで使われている？**

- **Puppeteer** は CDP（および最近は WebDriver BiDi）でブラウザを操作します。低レベル API として **CDPSession** で生のコマンドを送れます。
- **Playwright** も Chromium 系では **connectOverCDP** で既存のブラウザに接続でき、同様に **CDPSession** が使えます。
- **WebView2（Edge 内蔵コントロール）** も CDP を経由して機能拡張できます。


# **WebDriver / WebDriver BiDi との関係**

- **WebDriver** は W3C 標準の“クロスブラウザ自動化”の規格。一方向中心でしたが、後継の **WebDriver BiDi** はイベントのストリーミングなど**双方向**での制御を標準化しています。
- Google 公式も「Chromium には**独自の CDP**があり、WebDriver BiDi はその標準的な代替を目指す」旨を説明しています。
- Selenium は「**BiDi 実装が出揃うまでの**暫定的な CDP 連携」を案内しています。

# **いつ CDP を選ぶ？**

- **Chrome 前提**で、**最新の DevTools 機能**にすぐ触れたい、**細かいネットワーク/パフォーマンス**の制御をしたいときは **CDP** が最短。
- **複数ブラウザを同一仕様で**安定運用したいなら、将来性も含め **WebDriver BiDi**（またはそのラッパである Playwright/Selenium など）を検討。
[[CDP (Chrome Developer Protocol)]]