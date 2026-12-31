# Music Monopoly 音樂大富翁

A live classroom board game about classical composers, rhythm, intervals and instruments.
The teacher controls the game on one computer; students watch the board, cards and scores live on their phones.

## 架設到 GitHub Pages

1. 登入 GitHub，按右上角 **+ → New repository**。
   - Repository name：`music-monopoly`
   - 選 **Public**，按 **Create repository**。
2. 在新的 repository 頁面按 **uploading an existing file**，把這個資料夾裡的所有檔案和資料夾（`index.html`、`img`、`vendor`、`README.md`）一起拖進去，按 **Commit changes**。
3. 到 **Settings → Pages**：
   - Source 選 **Deploy from a branch**
   - Branch 選 **main**，資料夾選 **/ (root)**，按 **Save**。
4. 等 1–2 分鐘，網址會是：
   `https://<你的 GitHub 帳號>.github.io/music-monopoly/`

## 上課怎麼用

1. 老師在自己的電腦打開上面的網址，按 **Start a new game (teacher)**。
2. 右側「STUDENTS JOIN HERE」有 QR code（按 **Big QR code** 可放大投影）。學生掃描就能即時觀看，不用登入任何帳號。
3. 只有開始遊戲的那台電腦（同一個瀏覽器）可以控制。要換電腦控制，按 **Teacher link…** 複製老師專用連結，在另一台電腦打開。**老師連結不要給學生。**
4. 下次上課要接著玩，用同一台電腦打開同一個遊戲網址即可；要重新開始就按 **New game…**。

## 注意

- 即時同步使用公開的 MQTT 服務（HiveMQ public broker）。老師送出的每一步都有數位簽章，學生端只接受老師的資料，其他人無法改動畫面。
- 如果學校網路擋住這個服務，右上角會顯示 offline。老師端仍可照常操作並投影，只是學生手機看不到即時畫面。
- 遊戲內容（作曲家、節奏、音程、樂器、知識卡）都在 `index.html` 和 `img/` 裡，不需要任何伺服器或資料庫。
- 作曲家卡答案下方的 Listen ↗ 會在 YouTube 搜尋該曲目；原本 PPT 連結的 mp3 檔沒有放上網，避免公開散布錄音。
