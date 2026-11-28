# Web 3D Viewer

React + Three.js 基礎 3D Viewer Prototype。

Demo: https://maxyeh666.github.io/web3D_proto_react/（目前以後端 `csharp` 部署，直接打 C# 版服務 `https://web3d-backend.onrender.com`）

[![Web 3D Viewer 畫面預覽：鞋款 glTF 模型與左側材質改色面板](./public/preview.png)](https://maxyeh666.github.io/web3D_proto_react/)

## Features

- Canvas / Scene 渲染鏈（Viewer.tsx / Scene.tsx）
- Cube：mesh + boxGeometry + meshStandardMaterial（Assets.tsx）
- ambientLight + directionalLight + 光源位置標記（Lights.tsx）
- OrbitControls 視角控制 + Reset Camera
- axesHelper + gridHelper
- Appearance 面板：只放當前資產的外觀（cube 模式改 Cube 顏色，glTF 模式列出材質並改選取項目的顏色）；資產未載入時為唯讀
- 資產切換列（畫布頂端）：`Asset` 下拉 + Load Asset，切換檢視多筆資產（local 模式有兩筆示範資產；remote 模式依後端列表）
- Camera / Asset configuration 分離
- AssetRepository 資料存取的固定寫法：local（存在記憶體）/ remote（後端 API）可以換（data/、api/）
- Loading / Error State + Save（寫回資料來源）
- 請求逾時 65 秒；GET 失敗自動重試（最多嘗試 3 次，即重試 2 次、指數退避）
- 慢速載入提示與 Retry（載入 / 儲存錯誤分開顯示）
- 全螢幕 Canvas 版型
- 管理者登入（僅設定 `VITE_API_BASE_URL` 的遠端模式時顯示）：登入後才能 Save；桌機與窄螢幕都以按鈕控制收合（預設收起）；token 過期收到 401 會自動回到未登入
- glTF 模型載入：依資產的 `modelKey` 向後端 `GET /models/:modelKey` 拿檔；`modelKey` 為 `default-cube` 時顯示內建立方體
- 模型下載進度：下載中顯示百分比（Canvas 外的 DOM 浮層）
- 材質改色寫回資產設定：改色存在 `config.model.materialColorOverrides`，Save 後重新整理仍保留；Reset Color 刪掉該筆回到 GLB 原色
- 輔助顯示開關：格線 / 座標軸 / 光源標記一鍵顯示或隱藏
- 窄螢幕（<=600px）排版：控制項與外觀面板重新定位、狀態訊息移到畫面下方
- 首頁分享預覽：title / description / OG 標籤（index.html）

## Development Log

開發過程與設計決策見 [CHANGELOG.md](./CHANGELOG.md)。

## Roadmap

### Phase 1 — Frontend

- [x] Canvas / Scene 渲染鏈
- [x] Cube：mesh + geometry + material
- [x] ambientLight + directionalLight + 光源位置標記
- [x] OrbitControls
- [x] axesHelper + gridHelper
- [x] 全螢幕 Canvas
- [x] Camera Reset
- [x] 3D Object 顏色切換
- [x] JSON Configuration
- [x] React State 管理
- [x] ViewConfig 架構
- [x] Frontend Proto

### Phase 2 — Backend Integration

Backend 在獨立 repository 開發，Node.js 版與 C# 版皆已上線並共用同一顆資料庫（migration 由 Node.js 版執行）。
線上 demo 目前以後端 `csharp` 部署，直接打 C# 版服務（`https://web3d-backend.onrender.com`）。

Frontend-side:

- [x] 資料來源抽象（AssetRepository）
- [x] Loading / Error handling
- [x] Save（寫回資料來源）
- [x] Connect Asset API（設定 VITE_API_BASE_URL 後才會連到後端）
- [x] 管理者登入與寫入權限（`App.tsx` + `api/adminToken.ts`；token 存記憶體，重整需重新登入）
- [x] 逾時 / GET 重試 / 錯誤提示（含 Retry）

Backend-side（兩版皆已上線，共用同一顆資料庫；repo 見 [web3D_proto_backend](https://github.com/maxyeh666/web3D_proto_backend)（Node.js）與 [Web3D.Backend](https://github.com/maxyeh666/Web3D.Backend)（C#））：

- [x] Asset API（SQL 資料表存模型）
- [x] Load Assets from Backend
- [x] 管理者登入 `POST /auth/login` 與寫入權限（`PUT /assets/:id` 需管理者 token）
- [x] 模型端點 `GET /models/:modelKey`（資產存 `modelKey`，不存絕對 URL）
- [x] 部署（Render + 雲端 PostgreSQL；2026-11-28 起 demo 以手動 workflow 選 `csharp` 部署，見下方「切換遠端後端」）

### Phase 3 — 3D / Application

本階段目標：從「顯示單一展示物件」推進到「可切換檢視多筆資產的真實模型」。
編輯器功能（拖曳 / 縮放物件）不在範圍內，詳見 Non-goals。

- [x] glTF 模型載入（模型由後端提供；`modelKey` 為 `default-cube` 時退回內建立方體）
- [x] 模型載入進度（下載中顯示百分比）
- [x] Asset 選擇介面（畫布頂端資產切換列，下拉選單 + Load Asset；切換時載入中鎖定選單，且不套用該資產的 camera，需按 Reset Camera，屬已知限制）
- [x] 材質改色寫回資產設定（`config.model.materialColorOverrides`；Save 後重新整理仍保留，Reset Color 回到 GLB 原色）
- [x] GLB 載入失敗 fallback 與 Retry（失敗退回立方體並顯示原因，`useGLTF.clear()` 清快取後重載）
- [x] 模型依 bounding box 對齊原點平面（最長邊縮放至 2 單位、底部貼齊 y=0 格線）
- [x] 輔助顯示總開關（格線 / 座標軸 / 光源標記一起顯示或隱藏）
- [x] 窄螢幕可操作（`<=600px` 媒體查詢：面板與控制項重新定位、狀態訊息移到下方）
- [x] 儲存中鎖定資產選擇器（`loading` 與 `saving` 都鎖住 `assetList` 相關控制）
- [x] 首頁 title / meta 與分享預覽（`index.html`：title、description、OG 標籤、`og:image` 1200×630、`twitter:card: summary_large_image`；`public/preview.png` 同時當 README 首圖，點圖開 demo）

以下為優化 / 後續調整，不在本階段驗收範圍：

- [ ] 未儲存變更提示（切換資產前未 Save 的編輯會被直接蓋掉）
- [ ] 切換資產時套用該資產的 camera（目前需按 Reset Camera）
- [ ] 切換資產的競態處理（切換中按鈕已鎖定，但沒有取消進行中的請求；`api/client.ts` 已支援呼叫端傳 `signal`）
- [ ] 輔助顯示各自獨立開關（格線 / 座標軸 / 光源標記分開控制；目前為單一總開關）
- [ ] Asset Information Panel（名稱 / 模型來源 / mesh 與頂點數）
- [ ] 手機版控制項改流動版面（目前仍為固定 px 定位）
- [ ] 記住上次選擇的資產
- [ ] Bundle 拆分與載入最佳化
- [ ] Inspector 分頁化（暫不做）：把資產切換列與外觀面板收進同一個側邊面板的分頁（手機改底部抽屜），登入改全螢幕對話框；目前資產切換是獨立頂端列。成本約 1 天以上工時。

## 第三方資產授權

- 3D 模型 `MaterialsVariantsShoe.glb`（預覽圖中的鞋款）：© 2021 Shopify，授權 [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)；來源與完整標註見後端 repo 的 [`models/ATTRIBUTION.md`](https://github.com/maxyeh666/web3D_proto_backend/blob/main/models/ATTRIBUTION.md)。


## Non-goals

- 新增 / 刪除資產：這是「看模型」的 Viewer，不是「管模型」的後台，資產由資料來源提供。
- 即時同步 / WebSocket：單人檢視器沒有協作場景，且免費部署方案（Render 會休眠）不適合長連線。
- 自動化測試：型別由 `tsc -b` 把關、API 契約由後端驗證，此 prototype 未導入測試框架。
- 編輯器功能（拖曳 / 旋轉 / 縮放物件、新增或刪除物件）：這是檢視器，不是 3D 編輯器；需要 transform 與 undo 是另一個規模的專案。

## Tech Stack

### Frontend

- React
- TypeScript
- Vite
- CSS

### 3D

- React Three Fiber
- Three.js
- WebGL

## Project Structure

```text
src/
├── App.tsx
├── main.tsx
├── index.css
├── vite-env.d.ts
├── api/
│   ├── adminToken.ts
│   └── client.ts
├── data/
│   ├── assetRepository.ts
│   ├── localAssetRepository.ts
│   ├── httpAssetRepository.ts
│   └── index.ts
├── hooks/
│   └── useAssetConfig.ts
├── types/
│   ├── viewer.ts
│   ├── asset.ts
│   └── modelMaterial.ts    ← 材質清單的資料形狀（名稱 / mesh / 貼圖型別 / 顏色）
├── config/
│   ├── view.ts
│   ├── camera.ts
│   └── asset.ts
├── components/
    ├── ErrorBoundary.tsx
    ├── Viewer.tsx             ← Appearance 面板 + 模型下載進度浮層 + 狀態列
    ├── Viewer.css
    └── 3d/
        ├── Scene.tsx          ← modelKey 分支：cube 或 glTF；材質槽上報 + 顏色覆寫
        ├── Assets.tsx
        ├── Lights.tsx         ← 光源 + 標記開關（showMarkers）
        └── DebugHelper.tsx
└── constants/
    └── model.ts               ← 預設模型 key（`default-cube`）

## Usage

```bash
npm install
npm run dev
npm run build
npm run lint
```

環境變數（見 `.env.example`）：

| 變數 | 說明 | 未設定時 |
| --- | --- | --- |
| `VITE_API_BASE_URL` | 後端 Asset API 網址 | 使用記憶體資料（local），不打任何網路請求 |
| `VITE_DEFAULT_ASSET_ID` | local 資料源預設載入的資產 id（另一筆示範資產固定為另一個 id） | `2` |

### 切換遠端後端（GitHub Pages）

目前線上 demo 以 `csharp` 部署（2026-11-28 手動執行 workflow）。

GitHub Actions 的 **Deploy to GitHub Pages** 支援手動選擇後端：

1. 到 GitHub → Actions → Deploy to GitHub Pages → Run workflow。
2. 在 Backend API 選擇 `node` 或 `csharp`，再執行。
3. `node` 使用既有 Node Render URL；`csharp` 使用 Repository Variable `VITE_CSHARP_API_BASE_URL`。
4. 第一次部署 C# 前，先到 Repository → Settings → Secrets and variables → Actions → Variables 新增 `VITE_CSHARP_API_BASE_URL`，值填 C# Render Web Service 的根網址（例如 `https://<service>.onrender.com`，不要加 API 路徑）。

一般推送 `main` 仍會沿用 Node Backend，避免未經手動選擇就切換正式網站。手動部署完成後，GitHub Pages 會更新為所選後端；要切回 Node，再手動執行一次並選 `node`。

設定 `VITE_API_BASE_URL` 後：載入為 `GET /assets`（依 `DEFAULT_ASSET_ID` 挑一筆，找不到退回第一筆）→ `GET /assets/:id`（取完整設定），Save 為 `PUT /assets/:id`。線上 demo 目前打 C# 版（`https://web3d-backend.onrender.com`）；本機開發可改 `.env` 指向任一版（`web3d-backend.onrender.com` 或 `web3d-proto-backend.onrender.com`），契約相同。

glTF 模式的材質改色寫回 Asset config（`config.model.materialColorOverrides`，材質槽 id → `#rrggbb` 的稀疏表；沒有改過色的槽不存，缺 key 代表用 GLB 原色）；同一份模型重新載入時不變，換模型則整組重算、畫面回到模型原始色。模型資產（`MaterialsVariantsShoe.glb`）由後端提供，來源與授權見後端 repo 的 `models/ATTRIBUTION.md`。

請求失敗的處理：

- 逾時 65 秒，時間到即中止請求（`src/api/client.ts`）
- 只有 GET 會重試：連線錯誤或回應 408 / 429 / 500 / 502 / 503 / 504 時重試，最多 3 次、間隔 1 秒 / 2 秒；PUT 不重試，避免重複寫入
- 載入超過 5 秒顯示慢速提示（「Still loading… the backend may be waking up.」涵蓋後端冷啟動；切換資產同樣會啟動計時）；載入失敗顯示錯誤與 Retry，儲存失敗單獨顯示、不提供 Retry
- 冷啟動實測（2026-11-28，單一請求計時）：後端休眠後首次請求 C# 版 21.5／24.3 秒、Node 版 17.9／18.7 秒；平台喚醒 14.6–22.4 秒與語言無關，C# 另有約 7.4 秒的行程內首次查詢暖機。65 秒逾時以 Render 官方最壞情況（喚醒約一分鐘）留餘裕，足以涵蓋，不需使用者手動重試（11-01 的 50–52 秒為單次量測、今日未複現）。
