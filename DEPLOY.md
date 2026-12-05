# POE2 查價與掉落圖鑑 · GitHub + Cloudflare Pages 部署說明

## 目錄結構
- `index.html`：純靜態前端單頁（含 Favicon 與繁簡互搜）
- `_headers`：Cloudflare Pages 靜態快取規則（`prices.json` 永不快取，圖標強快取 1 年）
- `data/drops.json`：全量掉落資料（大版本重跑更新）
- `data/prices.json`：即時市集價格（每小時覆蓋更新）
- `data/hero-bg.jpg` & `data/icons/*`：全本地化圖庫（803 張圖標，約 7.6MB）

## 部署步驟（一次設定，之後全自動）
1. 在 GitHub 建一個新倉庫（例：`poe2-site`，建議 Private 或 Public 皆可）。
2. 把本目錄推上 GitHub `main` 分支：
   ```bash
   git remote add origin https://github.com/<你的用戶名>/poe2-site.git
   git push -u origin main
   ```
3. 登入 Cloudflare Dashboard → **Workers & Pages** → **Create** → **Pages** → **Connect to Git**：
   - 選擇剛剛的 `poe2-site` 倉庫
   - Framework preset 選 **None**
   - Build command **留空**
   - Build output directory 填 **`.`**（或留空 `/`）
   - 點 **Save and Deploy**，約 30 秒拿到公網 `*.pages.dev` 網址。
4. 後續更新：只要往 `main` 推送新的 `data/prices.json`（或交給 GitHub Actions / 墨墨定時任務 `git push`），Cloudflare Pages 就會在數十秒內自動更新上線。
