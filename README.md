# 晨間簡報 - 公開訪問設定

## 方案一：GitHub Pages（推薦）

### 一次性設定：

1. **在 GitHub 創建新的 public repo**
   - 名稱：`morning-brief`（或任何你想要的）
   
2. **推送這個資料夾到 GitHub**
   ```bash
   cd C:\home\a9544827\clawd\morning-brief\reports
   git init
   git add .
   git commit -m "Initial commit"
   git branch -M main
   git remote add origin https://github.com/YOUR_USERNAME/morning-brief.git
   git push -u origin main
   ```

3. **啟用 GitHub Pages**
   - 到 repo 的 Settings → Pages
   - Source 選擇 `main` 分支
   - 保存

4. **獲得公開網址**
   - 大約 1 分鐘後，會在 `https://YOUR_USERNAME.github.io/morning-brief/` 看到報告

### 每日更新（自動化）：

創建一個自動推送腳本：
```bash
# 在 morning-brief/reports 資料夾內執行
git add latest.html brief-*.html
git commit -m "Update: $(date)"
git push
```

---

## 方案二：Vercel（更快）

1. **安裝 Vercel CLI**
   ```bash
   npm install -g vercel
   ```

2. **部署**
   ```bash
   cd C:\home\a9544827\clawd\morning-brief\reports
   vercel --prod
   ```

3. **獲得公開網址**
   - 會得到一個 `.vercel.app` 的網址

---

## 方案三：Netlify Drop（最簡單）

1. 到 [Netlify Drop](https://app.netlify.com/drop)
2. 拖曳整個 `reports` 資料夾
3. 立即獲得公開網址

缺點：每次更新都要手動上傳。

---

## 建議

- **最簡單**：Netlify Drop（不需要任何設定）
- **最自動化**：GitHub Pages + 定時推送
- **最快速**：Vercel CLI
