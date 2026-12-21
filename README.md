# 作品集網站（前台＋後台）

| 檔案 | 用途 |
|---|---|
| `index.html` | 前台網站，訪客看到的頁面。內容從 `content.json` 讀取。 |
| `admin.html` | 後台，用來修改文字、更換照片、新增/刪除作品，並發布到 GitHub。 |
| `content.json` | 所有文字與圖片路徑。平常用後台修改，不用手動編輯。 |
| `photos/` | 所有照片，用固定檔名對應：`hero` 是主視覺，`01`、`02`… 是作品。 |

## 第一次設定

1. 把這個資料夾裡的所有檔案上傳到 GitHub repo（放在根目錄或 `docs/` 都可以）。
2. repo → **Settings → Pages** → Source 選 **Deploy from a branch**，選 `main` 分支與對應資料夾 → Save。
3. 約 1 分鐘後網站會出現在 `https://你的帳號.github.io/repo名稱/`。
4. 打開 `https://你的帳號.github.io/repo名稱/admin.html`，依照「GitHub 連線設定」裡的步驟建立 token（只勾這個 repo、Contents 設為 Read and write），貼上後按「連線並載入內容」。

## 日常使用

**換照片**（不用進後台）
1. 把新照片改成對應檔名，例如 `03.jpg`（每件作品的檔名在後台「作品」分頁可以看到）。
2. 到 GitHub repo 的 `photos` 資料夾 → **Add file → Upload files** → 拖進照片 → **Commit changes**。同名檔案會直接取代舊的。
3. 同一個編號只留一個檔案：如果副檔名不同（例如舊的是 `03.svg`、新的是 `03.jpg`），請把舊的刪掉。

**改文字、新增作品**
1. 打開 `admin.html` → 修改內容，右邊會即時預覽。
2. 按右上角「**發布到網站**」。新增作品時後台會告訴你它的照片檔名（例如 `05`），再把 `05.jpg` 上傳到 `photos` 即可。

改完都等 1～2 分鐘後重新整理網站。

## 小提醒

- 支援 jpg、png、webp、svg。照片在網站上會裁成正方形（取中間），建議長邊 2000px 以內、檔案 1MB 左右，網頁才不會太慢。
- 換照片後瀏覽器可能還記得舊照片，看不到更新時可以強制重新整理（Ctrl/Cmd + Shift + R）。
- 「首頁精選」勾選的作品會出現在 SELECTED WORKS；建議 4 或 8 件。
- token 只存在你自己的瀏覽器裡。在公用電腦上請不要勾「記住 token」，用完按「清除 token」。
- 後台頁面雖然公開，但沒有 token 就無法發布任何修改。
- 「匯出備份」可以下載一份 `content.json` 備份；也可以直接到 GitHub 的歷史紀錄（commits）把舊版本還原。
- 刪除作品時，`photos` 裡的照片檔不會被刪除，需要時可在 GitHub 上手動刪除。
