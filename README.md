# 科目英雄自走棋（Subject Hero Autochess）

給台灣小學生（小三至小六）的課業複習網頁遊戲：五科英雄自動戰鬥，聚氣滿時暫停答該科題目，答對施放全螢幕必殺技。純靜態網站，不需要後端、資料庫或建置工具，一個 `index.html` 加 `assets/` 圖片即可部署到任何靜態主機。

> 目前為**試玩版全開放**：全角色、全必殺技與被動、全部關卡、圖鑑直接開放供測試；正式版再恢復解鎖條件。星星、等級與學習紀錄照常保存在瀏覽器本機（localStorage）。

## 玩法

1. **設定年級**：點上方「年級設定」選三到六年級，題目依年級與科目出題，高年級經驗較多。
2. **編隊與佈陣**：從 15 位英雄選 5 位上場（可自由搭配科目與職業），點英雄再點左上虛線框內的格子，或直接拖曳。我方在左上、敵人在右下沿對角線對峙；近戰放靠右下前排，遠程放左上後排。另可選 1 隻科目夥伴上場。
3. **自動戰鬥**：開戰後戰場放大填滿畫面，英雄自動接近、進入射程才攻擊。五科相剋造成 1.5 倍傷害：國語剋自然、自然剋數學、數學剋社會、社會剋英語、英語剋國語。
4. **聚氣答題放必殺**：英雄聚氣滿（約 25–34 秒）時戰鬥暫停，答該科題目（不倒數）：答對即播放約 2.7 秒全螢幕必殺技演出並以 100% 威力施放；答錯則該次招式施放失敗、重新聚氣，並顯示詳解與收進錯題本複習。
5. **養成與複習**：答對得該科經驗升級（提升生命、攻擊、防禦）；答錯的題目收進錯題本化身復仇怪；連續答對有連擊獎勵；知識卡翻卡複習、家長報告可匯出。

## 內容一覽

| 項目 | 數量 |
| --- | --- |
| 英雄 | 15 位（每科 3 位、不同職業；科目與職業獨立交叉） |
| 科目夥伴 | 10 隻（每科 2 隻） |
| 關卡 | 50 關兩章地圖、150 顆星、12 位魔王 |
| 敵人 | 精英怪 7 種詞綴、10 種小怪（含治療、刺客、召喚、狙擊等） |
| 題庫 | 800 題（小三至小六 × 五科 × 每組 40 題，六種題型，182 個單元） |
| 知識卡 | 150 張 |
| 英雄小劇場 | 45 段 |
| 成就 | 103 個（六大分類，可佩戴稱號） |

模式：關卡劇情、自由練習、錯題復仇、每日挑戰、無盡試煉塔、魔王連戰、鏡像競技場、單元練習、考試衝刺、季節活動（6 個節日）、親子共玩。系統：羈絆連攜、難度選擇、天氣地形、學習護照、家長報告匯出、戰報卡、編隊預設、基地裝飾、無障礙設定、存檔備份匯出匯入、背景音樂與音效。

五科主色與圖示：國語紅（毛筆）、數學藍（除號）、英語紫（ABC）、自然綠（葉）、社會棕（地球）。

## 專案結構

```
.
├── index.html   # 遊戲本體：版面、樣式、全部遊戲邏輯與題庫都在這一個檔案
├── assets/      # 全部圖片素材（137 個檔案，約 23 MB）
│   ├── anim-*.webp     # 戰鬥動作圖（英雄／小怪／魔王）
│   ├── walk-*.webp     # 走路 8 幀圖
│   ├── avatar-*.png    # 英雄頭像
│   ├── fullbody-*.webp # 英雄全身立繪
│   ├── cutin-*.webp    # 必殺技演出特寫
│   └── pet-*.webp      # 科目夥伴圖與卡片圖
├── README.md    # 本文件
└── AGENTS.md    # 給其他 AI／開發者的開發規範（改之前必讀）
```

- 無建置步驟、無套件相依；唯一外部資源是 Google Fonts 的 Noto Sans TC（載不到時自動退回系統字體，遊戲照常運作）。
- 圖片以相對路徑 `assets/…` 引用，檔名由程式依角色代號與版本後綴組裝（見 `AGENTS.md`），所以整個資料夾可原樣搬到任何靜態主機或子路徑。
- 存檔存在瀏覽器 localStorage（同一瀏覽器、同一網域）；遊戲內有存檔備份匯出／匯入可搬移。

## 本機執行

不要直接雙擊 `index.html` 用 `file://` 開（部分瀏覽器會擋本機圖片與存檔行為），請起一個靜態伺服器：

```bash
# 任選一種，在專案根目錄執行
python3 -m http.server 8000
# 或
npx serve .
```

然後瀏覽器開 <http://localhost:8000>。手機測試可用同網段 IP 連入，或用瀏覽器開發者工具的裝置模擬。

## 部署到 Oracle（nginx）

目標架構：GitHub 存程式碼與素材 → Oracle 主機 `git pull` → nginx 直接供應靜態檔案。以下假設主機已裝 git 與 nginx，且有一個能寫網站目錄的帳號（不要用受限的唯讀帳號架站）。

```bash
# 1. 首次部署：把倉庫複製到網站目錄
sudo mkdir -p /var/www/subject-hero-autochess
sudo chown "$USER" /var/www/subject-hero-autochess
git clone https://github.com/<你的帳號>/subject-hero-autochess.git /var/www/subject-hero-autochess
```

```nginx
# 2. /etc/nginx/sites-available/subject-hero-autochess
server {
    listen 80;
    server_name game.example.com;   # 改成你的網域；沒網域可先用主機 IP 並刪掉這行

    root /var/www/subject-hero-autochess;
    index index.html;

    # index.html 不快取，確保玩家拿到最新版
    location = /index.html {
        add_header Cache-Control "no-cache";
    }

    # 圖片檔名帶版本後綴，可長期快取
    location /assets/ {
        expires 30d;
        add_header Cache-Control "public, immutable";
    }

    # 遊戲是單頁，不需要 SPA fallback；找不到就回 404
    location / {
        try_files $uri $uri/ =404;
    }
}
```

```bash
# 3. 啟用站台並重載
sudo ln -s /etc/nginx/sites-available/subject-hero-autochess /etc/nginx/sites-enabled/
sudo nginx -t && sudo systemctl reload nginx
```

注意事項：

- Oracle Cloud 除了主機防火牆，還要在雲端主控台的 **VCN 安全清單／網路安全群組**放行 80（與之後 HTTPS 的 443）連接埠，否則外面連不進來。
- 綁網域後建議用 Let's Encrypt（certbot）上 HTTPS；存檔以網域為單位，換網域等於換存檔，請在正式網域確定後再推廣。
- 更新流程：本機改好推上 GitHub → 主機上 `cd /var/www/subject-hero-autochess && git pull` 即完成部署（靜態檔案免重啟）。之後可再加 GitHub Actions 或 webhook 做推上自動部署。
- 素材約 23 MB 全放倉庫即可（單檔最大不到 1 MB，不需要 Git LFS）。

## 參與開發

改程式或素材前請先讀 [`AGENTS.md`](AGENTS.md)：裡面有不可違反的鐵則（畫風、角色一致性、題庫格式、試玩全開放、無機甲／無語音／不抽卡）與交付前驗證要求。

## 授權

尚未定版。倉庫公開不代表授權重用；正式推廣前請由維護者補上授權條款（例如程式碼與美術素材分別授權）。
