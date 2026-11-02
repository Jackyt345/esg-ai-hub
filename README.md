# 醫療永續 AI 工作站（Google 登入版）

醫療永續與 ESG（XB500201）課程的分組登記、AI 帳號預約與助教聊天室。網頁放在 GitHub Pages，同學以 Google 帳號登入，第一次登入時填寫姓名、學號與組別；資料存在 Firebase，存取權限由伺服器端規則把關。

## 檔案

| 檔案 | 用途 |
| --- | --- |
| `index.html` | GitHub Pages 網頁 |
| `firestore.rules` | 貼到 Firebase 的資料存取規則 |

## 規則摘要（伺服器端執行）

- 未登入或未填寫基本資料者，看不到任何資料。
- 分組卡片只有該組組員與助教能修改。
- A、B 組只能預約 Claude，C、D 組只能預約 ChatGPT；每組每週最多 3 次；已結束的時段不能預約。
- 只能取消自己組別的預約；助教可以取消任何預約、代任何組別預約。
- 聊天室訊息的姓名與組別取自註冊資料，無法冒名；「助教」標記只有助教帳號能使用。
- 註冊名單只有本人與助教能讀取；助教可在網頁下載名單與預約紀錄 CSV。

## 部署步驟

### 一、建立 Firebase 專案

1. 到 https://console.firebase.google.com 以助教的 Google 帳號登入，新增專案，名稱例如 `tmu-esg-ai`；Google Analytics 可關閉。
2. 左側「建構 > Authentication」，按「開始使用」，在登入方式中啟用「Google」，填入支援電子郵件後儲存。
3. 左側「建構 > Firestore Database」，按「建立資料庫」，位置選 `asia-east1`（台灣），以「正式版模式」建立。
4. 進入 Firestore 的「規則」分頁，刪除預設內容，貼上 `firestore.rules` 全文後按「發布」。
5. 回到「專案總覽」，按網頁圖示 `</>` 新增網頁應用程式（暱稱例如 `esg-web`，不需勾選 Hosting），複製畫面上 `firebaseConfig` 的 `apiKey`、`authDomain`、`projectId`、`appId` 四個值。

### 二、放上 GitHub Pages

1. 在 GitHub 建立公開 repository，例如 `esg-ai-hub`。
2. 打開 `index.html`，把 `firebaseConfig` 的四個 `PASTE` 換成上一步的值，上傳到 repository 根目錄。
3. repository 的「Settings > Pages」，Source 選 `Deploy from a branch`，Branch 選 `main`、`/ (root)`，按「Save」。網址為 `https://<GitHub 帳號>.github.io/esg-ai-hub/`。
4. 回到 Firebase「Authentication > 設定 > 已授權網域」，新增 `<GitHub 帳號>.github.io`，否則 Google 登入會被擋下。

### 三、設定助教身分

1. 用助教的 Google 帳號開啟網站並登入，先不要填寫資料。
2. 到 Firebase「Authentication > 使用者」，複製助教帳號的「使用者 UID」。
3. 到 Firestore「資料」分頁，新增集合 `admins`，文件 ID 填剛才的 UID，欄位任意新增一個（例如 `role` 字串 `ta`）。
4. 重新整理網站，組別選單會出現「助教」，填寫後即進入助教模式，頁面最下方出現已註冊名單。

### 四、上線前測試

1. 以另一個 Google 帳號登入，註冊為 A 組，確認只能編輯 A 組卡片、只能預約 Claude 時段。
2. 預約到第 3 次後，確認本週其餘時段無法再預約；取消一格後恢復可預約。
3. 在聊天室送出訊息，再以助教帳號回覆，確認訊息即時出現且帶有「助教」標記。

## 學期結束

1. 以助教帳號在網站下載名單與預約紀錄 CSV 備存。
2. 依蒐集時的承諾刪除個人資料：在 Firestore 刪除 `users`、`bookings`、`quota`、`chat` 集合，並在 Authentication 刪除同學帳號；或直接刪除整個 Firebase 專案。
