# 師友鼓勵卡

校友師友寫俾中六同學嘅網上鼓勵卡。師友填寫感言 + 一條 YouTube 溫書歌連結，出卡後攞到一條專屬網址，傳俾同學；同學撳開，卡帶轉動、歌自動播放。

## 點樣上線（GitHub Pages）

1. 開一個新 repository（例如 `mentor-card`），設為 **Public**。
2. 上載 `index.html`（同埋呢個 `README.md`）去 repo 根目錄。
3. 入 **Settings → Pages**。
4. Source 揀 **Deploy from a branch**，branch 揀 `main`，資料夾揀 `/ (root)`，撳 **Save**。
5. 等一兩分鐘，網址會係 `https://你嘅帳戶名.github.io/mentor-card/`。

## 老師設定

打開 `index.html`，搵最頂 `<script>` 入面呢三行改：

```js
var SCHOOL_NAME      = "校友師友計劃";   // 頁頂顯示嘅計劃名
var TEACHER_FORM_URL = "";               // Google Form 連結，師友出卡後可以順手交一份備份俾你
var TEACHER_EMAIL    = "";               // 例如 "alumni@school.edu.hk"
```

改完再上載一次，GitHub Pages 會自動更新。

## 運作原理

冇資料庫。整張卡嘅內容（名、感言、影片 ID、顏色）壓縮成 Base64 放喺網址嘅 `#` 之後。
即係話：

- 資料唔會上載去任何伺服器，`#` 後面嘅內容連 GitHub 都收唔到。
- 連結冇咗就搵唔返，師友要自己留底。
- 典型連結長約 700–900 字元，WhatsApp、電郵、Signal 都傳得。

## 已知限制

- 唔少學校 Wi-Fi 封咗 YouTube，同學喺校內開卡可能冇聲。
- 自動播放係喺同學撳「開卡」之後先觸發，一般瀏覽器唔會擋；萬一擋咗，卡入面會提示佢撳播放掣。
- 老師睇唔到邊個同學開咗卡。想有記錄嘅話，用上面個 `TEACHER_FORM_URL` 配一個 Google Form。
