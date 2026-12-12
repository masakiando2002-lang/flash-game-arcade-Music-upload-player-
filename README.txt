PLAY HUB — Flash Game Arcade & Music Player

【遊び方】
1. ZIPを解凍します。
2. すべてのファイル（index.html / arcade.html / music.html / 各SWF）を同じフォルダに置いたままにします。
3. index.html をWebサーバーまたは静的サイトホスティングにアップロードします。
4. 公開したURLを開き、FLASH GAME ARCADE または MUSIC PLAYER を選びます。

ローカルで試す場合は、簡易サーバーを起動してください（例）:
  npx serve .
  または Python: python -m http.server 8000

【含まれているもの】
- index.html     … ハブページ（ここから両方へ）
- arcade.html    … Flashゲームアーケード（5本）
- music.html     … ミュージックプレイヤー
- guruguru.swf
- saisen.swf
- thquiz.swf
- Cirno_training.swf
- cirno_lamune.swf

【注意】
- FlashゲームはRuffle（ブラウザ上のFlash互換プレイヤー）をCDNから読み込みます。
  プレイ時はインターネット接続が必要です。
- SWFファイルを別フォルダへ移動・改名すると読み込めなくなります。
- ミュージックプレイヤーはブラウザのメモリ上だけに曲を保持します。
  ページをリロードするとすべて消えます。サーバーには一切送信されません。

Google Sitesに直接埋め込むより、静的ホスティング
（GitHub Pages / Netlify / Vercel など）へアップロードし、
そのURLを埋め込む方法がおすすめです。
