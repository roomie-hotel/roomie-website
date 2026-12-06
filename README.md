# ROOMIE 旅米 — V1 local prototype

本機測試：解壓縮後用 VS Code Live Server 或在此資料夾執行 `python -m http.server 8000`，瀏覽 http://localhost:8000/ 及 http://localhost:8000/admin.html 。同一瀏覽器同一來源共享 localStorage。不要輸入真實資料，不要公開部署 admin.html。直接開啟 file:// 時跨頁資料同步不一定有效。

六間飯店只是展示清單，價格未核實、照片待授權，無即時庫存。客服只有本機留言，無真人傳送、回覆或隔離。管理員登入、伺服器端權限、Supabase、逐日房價、付款及正式部署尚未實作。正式版需將公開商品與私人成本拆表、使用 RLS、驗證管理員與每個客人、伺服器端驗證、限制濫用及測試權限。商業授權及商標須先確認。
