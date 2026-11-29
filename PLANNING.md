# Socratex 問題修復與本地鑑權規劃

建立日期：2026-10-05。Review 基準：2026-10-04，版本 `2.0.20`，提交 `a7c3592`。

本文件記錄目前的問題、修復方向及驗收條件，並提出內建帳號管理與代理登入的設計。下一個里程碑是可靠完成 HTTPS proxy、CONNECT、認證、PAC 與憑證續期的端到端驗證；先處理安全邊界及協議正確性，再量測效能。

所有 checklist 均代表尚未完成的修復或設計工作。已重現問題不代表已修復；靜態發現和待驗證風險也不視為已確認的執行結果。本輪只新增 planning 文件，沒有實作鑑權系統。

## 驗證基線

- 現有 `npm test` 通過，執行四次外網 curl；缺少回應內容與認證結果的斷言。
- 核心七個 `.mjs` 檔案通過 `node --check`。
- 額外完成十組本機隔離驗證，覆蓋 IP 授權沿用、過期紀錄、分段 CONNECT、CONNECT 後首批資料、代理憑證轉發、上游 body 重建、Basic PAC 認證、async hook、IPv6 和隧道資料誤判。
- 隔離驗證使用 Node `v26.10.0`。未完成 Node LTS 相容性矩陣、真實 ACME 續期、各作業系統的登入框驗證或長時間壓力測試。
- 當時本地依賴樹的 `npm audit --omit=dev` 報告 10 個受影響套件項：2 critical、3 high、5 moderate。這是依賴告警的快照，並非十個已證實可利用的 Socratex 漏洞。
- 重現腳本及 audit 快照暫存於 `/tmp/socratex-review-Tx4hEP/`。這個路徑可能被清理；正式修復時需將必要案例移入 repository 測試，不能依賴暫存檔作為長期證據。

P1 表示下個穩定版本前優先處理，P2 表示其後完成的可靠性、相容性及維護工作。

## 認證與權限問題

- [ ] **R01 P1 消除預設依來源 IP 沿用代理授權**

  **證據與位置：** 已重現。`lib/socratex.mjs` 的 `isAuthenticated()` 會查詢以 `remoteAddress` 為 key 的 `SECURITY_LOG`；同 IP 的新 socket 不提供帳密仍得到 `200 OK`，認證 callback 只執行一次。

  **影響：** 共用 NAT、公司出口或 CGNAT 的其他使用者可能沿用授權。帳號、裝置與來源網路無法分開管理。

  **修復方向：** 預設從代理請求或 CONNECT 的憑證取得 principal，綁定到該請求或已驗證的隧道。來源 IP 只用於日誌、限速及額外策略。若保留 IP 放行，需明確啟用相容模式。

  **驗收：** 同 IP 上的 A 成功登入後，未帶憑證的 B 仍得到 407；不同 IP 上的有效憑證按策略正常認證；不同 Socratex instance 不共享隱式授權。

- [ ] **R02 P1 修復授權期限與過期紀錄清理**

  **證據與位置：** 已重現。`lib/web.mjs` 的 `cleanStatus()` 使用 `lastVisit + IDLE_CLIENT_TIMEOUT`，沒有轉成數值時間戳；2000 年的紀錄經清理後仍保留。`isAuthenticated()` 本身也沒有檢查期限。

  **影響：** 過期紀錄仍能放行新連線；只修背景清理也會留下清理間隔內的授權窗口。

  **修復方向：** 使用明確的 `expiresAt` 或毫秒時間戳；每次授權判斷都檢查期限、撤銷與帳號狀態，背景清理只負責回收。拒絕無效或無法解析的時間。

  **驗收：** 過期、無效時間及撤銷紀錄即時拒絕；期限邊界有可控時鐘測試；保存、重啟恢復及 worker IPC 後行為一致。

- [ ] **R03 P1 防止代理帳密轉發到目標網站**

  **證據與位置：** 已重現。`lib/socratex.mjs` 的 `onOpen()` 在沒有上游帳密時呼叫 `onDirectConnectionOpen(data)`，保留原始 `Proxy-Authorization`；本機 origin 收到完整 Basic 憑證。

  **影響：** HTTP 目標網站可取得代理登入秘密。外層 TLS 不會修復錯誤的標頭轉發。

  **修復方向：** 消耗本代理的 `Proxy-Authorization`；保留屬於目標網站的 `Authorization`；需要上游認證時，只加入該上游的獨立憑證。清楚區分管理網站、代理及目標網站三個認證範圍。

  **驗收：** 直連 origin 收不到代理憑證；上游只收到自己的憑證；origin 的合法 `Authorization` 不被刪除或誤當代理登入。依據：[RFC 9110 代理認證](https://www.rfc-editor.org/rfc/rfc9110.html#section-11.7.2)。

- [ ] **R04 P2 修復有效 Basic 認證仍無法取得 PAC 或 console**

  **證據與位置：** 已重現 PAC 回 401。`lib/web.mjs` 的 `route()` 只比較 URL token，沒有使用前面已驗證的使用者；CLI 卻輸出 Basic 認證的 PAC、WPAD 和 console URL。

  **修復方向：** 將已驗證 principal 傳給網站 route，為 PAC 下載與管理頁明確設定獨立權限。管理網站使用普通網站認證語義；代理請求使用代理認證語義。另提供不依賴下載時彈出登入框的 PAC 發放方式，不能把修復 Basic route 等同於所有 PAC 客戶端皆可用。

  **驗收：** 合法網站登入按權限取得內容，非法登入被拒絕；PAC 下載能力不自動授予代理使用權或 console 管理權。Chrome 的 PAC 下載不能提示 HTTP 認證登入框，需納入相容性驗證。依據：[Chromium PAC 下載行為](https://chromium.googlesource.com/chromium/src/+/HEAD/net/docs/proxy.md#Downloading-PAC-scripts)。

- [ ] **R05 P2 修復 CLI 指定 token 未被採用**

  **證據與位置：** 靜態確認。`main.mjs` 宣告 `--token`，但 `ensureToken()` 只讀已存配置或生成 token，沒有使用 `argv.token`。

  **修復方向：** 定義 CLI、配置檔與自動生成的優先順序；驗證 token 格式；輪換後使舊 token 按明確策略失效。

  **驗收：** 首次與後續啟動皆採用指定值；省略參數時保留現有配置；輪換、錯誤值及舊值失效有測試。

## HTTP 與隧道問題

- [ ] **R06 P1 正確處理跨多個 TCP chunk 的 HTTP 標頭**

  **證據與位置：** 已重現。`onDataFromClient()` 把每個 chunk 轉成完整請求；先傳 `CON`、稍後再傳剩餘 CONNECT，會在目標解析中觸發例外。

  **修復方向：** 使用原生 HTTP／HTTPS parser 處理完整請求與 `connect` 事件，或實作有界的增量 parser。設定標頭長度和讀取期限；不完整資料不能被當成無效的完整請求。

  **驗收：** 在 request line、header 名稱、header 值及結尾任意切分，結果與一次傳送相同；過長標頭與慢速標頭安全結束該連線。

- [ ] **R07 P1 將非同步錯誤限制在個別連線**

  **證據與位置：** 已重現程序退出碼 1。`onDataFromClient()` 的 `try/catch` 中使用 `return handleProxyTunnel(...)`，沒有等待其 rejected Promise；其他 async socket listener 也缺少統一錯誤邊界。

  **修復方向：** 等待並處理需要捕捉的 Promise；在 socket callback 邊界集中處理錯誤；建立連線或 callback 失敗只關閉該 session。避免錯誤處理再次引用已刪除的 session。

  **驗收：** 畸形請求、callback reject、DNS／連線錯誤不使 worker 退出；其他 session 可繼續服務；沒有未處理 Promise rejection。

- [ ] **R08 P1 保留 CONNECT 標頭後同批到達的隧道資料**

  **證據與位置：** 已重現。`onOpen()` 的直接 CONNECT 分支只回 200，沒有轉發原始資料中標頭後的 bytes；`EARLY-DATA` 消失，下一批 `LATER-DATA` 才送達 origin。

  **修復方向：** 保留 CONNECT parser 的 `head`，在上游建立後按原順序送出，之後進入位元組轉發。

  **驗收：** 同批首包與後續資料逐 byte 一致且順序不變。參考：[Node CONNECT 範例](https://nodejs.org/api/http.html#event-connect)。

- [ ] **R09 P1 隧道建立後停止 HTTP 與認證解析**

  **證據與位置：** 已重現。`handleProxyTunnel()` 以第一行是否包含 `CONNECT` 判斷；隧道中傳送含這段字串的應用資料會被重新路由、回 404 並關閉。

  **修復方向：** 定義讀取請求、認證、建立上游、轉發和關閉狀態；建立隧道後僅轉發 Buffer。攔截模式使用獨立明確流程。

  **驗收：** 任意二進位或含 HTTP 方法文字的資料可透明轉發；隧道資料不再觸發登入或路由邏輯。

- [ ] **R10 P1 修復上游認證重建請求時丟失 body**

  **證據與位置：** 已重現。`rebuildHeaders()` 使用三組 CRLF 分割標頭與 body，且把整包轉成字串；5 bytes 的二進位 body 被丟掉，只剩額外換行。

  **修復方向：** 由 parser 定義標頭邊界，body 保持 Buffer／stream；重寫標頭不改變 body、Content-Length 或傳輸編碼。普通 HTTP 與 CONNECT 分別處理。

  **驗收：** 文字、二進位、分段上傳及 chunked body 在有／無上游認證時內容一致；沒有多餘換行或截斷。

- [ ] **R11 P1 修復標頭值含冒號時被截斷**

  **證據與位置：** 已重現。`parseHeaders()` 使用 `split(':')` 只取前兩項；`Host: example.invalid:8080` 轉發後失去埠號。

  **修復方向：** 使用原生 parser；若保留自訂解析，只以第一個冒號分隔名稱與值，並正確處理大小寫、重複欄位及 framing 相關欄位。

  **驗收：** 含埠號、URL 和多個冒號的合法值保留完整；非法或有歧義的 framing 被拒絕，而非靜默重寫。

- [ ] **R12 P2 支援 IPv6 目標與正確的 authority 解析**

  **證據與位置：** 已重現 `[::1]:8080` 回 404。`getAddressAndPortFromString()` 使用冒號切割，無法保留 IPv6 位址。

  **修復方向：** 分別解析 absolute URL、CONNECT authority 和上游 proxy URL；IPv6 使用方括號語法；嚴格驗證 host、port 和 scheme。

  **驗收：** IPv4、domain、IPv6、預設埠、非預設埠及錯誤輸入均有測試；IPv6 可實際建立隧道。

## 連線可靠性與效能問題

- [ ] **R13 P1 實作 socket 寫入背壓**

  **證據與位置：** 靜態確認。`socketWrite()` 忽略 `write()` 回傳值；轉發流程沒有對應的 `pause`、`resume` 或 `drain` 協調。尚未量測記憶體上限。

  **修復方向：** 使用 stream pipe／pipeline 或明確的背壓協調；需要非同步注入時，採用保持順序的轉換流程。

  **驗收：** 慢速上游與慢速客戶端測試中，緩衝與 RSS 保持有界；資料完整、順序一致；不犧牲快速連線吞吐量。

- [ ] **R14 P1 定義各階段連線期限與資源上限**

  **證據與位置：** 靜態確認。核心沒有明確的標頭、TLS handshake、上游建立及 idle tunnel timeout，也沒有 session 數或單使用者資源限制。

  **修復方向：** 分階段配置期限；設定總連線與使用者限額；到期或超限時回收資源。活躍長連線和閒置連線使用不同策略。

  **驗收：** 不送資料、慢速標頭、無回應上游及超限 session 被按策略回收；正常長時間下載不被錯誤切斷。

- [ ] **R15 P2 統一 async callback 支援與執行順序**

  **證據與位置：** `injectData: async data => data` 已重現把 Promise 傳給 socket，造成程序退出。README 宣稱支援 async；`injectResponse`、`keys` 與 `tcpOutgoingAddress` 也未一致等待結果，後三者尚未逐一執行驗證。

  **修復方向：** 明確定義每個 hook 的回傳型別；等待支援的 async hook；保持 session 內資料順序；捕捉錯誤並處理等待期間的關閉事件。

  **驗收：** 各 hook 的同步、非同步、reject、錯誤型別及延遲結果均符合文件，不崩潰、不重排、不洩漏 session。

- [ ] **R16 P2 建立可重複執行的關閉與排空流程**

  **證據與位置：** 靜態待驗證。`onClose()` 在等待後仍直接使用取得的 session；session 可能已被其他事件刪除。CLI 沒有明確排空協調，依賴中的 worker SIGTERM handler 直接退出。

  **修復方向：** 關閉操作保持冪等；錯誤事件與 close 事件共用安全的狀態管理；停機時停止接受新連線，排空後於期限內退出。

  **驗收：** 同時 error／close、認證中斷線、連線建立中停機不產生第二次錯誤；無 socket 或 session 洩漏。

- [ ] **R17 P2 移除未量測且可能阻塞首包的工作**

  **證據與位置：** 靜態確認。`onOpen()` 先等待 GeoIP 才回 CONNECT 200 或轉發請求；隧道資料反覆轉成字串、解析標頭；認證與日誌依賴 primary IPC。尚未確認各項實際耗時。

  **修復方向：** 先量測建立連線 p50／p95、吞吐量、CPU、RSS 及 IPC 負載；GeoIP 依功能需求延後或快取；隧道直接轉發 Buffer；為日誌與認證同步制定有界策略。

  **驗收：** 有可重複的基線與前後比較；GeoIP 故障不阻斷正常轉發；效能改動通過協議和背壓測試。

## TLS 與憑證問題

- [ ] **R18 P1 驗證並修復 worker 憑證更新通知**

  **證據與位置：** 靜態發現，未做真實續期。`main.mjs` 只在 primary 的 `onReady` 呼叫 `ssl.init()`；目前依賴 `utilitas@1995.1.6` 的 worker 分支需要此呼叫才會訂閱 `SSL_RESET`，而 `getCert()` 有常駐快取。

  **影響：** 已快取舊憑證的 worker 可能在續期後繼續提供舊憑證。

  **修復方向：** 所有 worker 啟動前建立更新訂閱；憑證載入與替換有明確版本；更新失敗保留仍有效的憑證並回報健康狀態；建立續期與重載測試。

  **驗收：** 所有 worker 在更新後的新 TLS handshake 提供新憑證；包含先快取預設憑證、續期、worker 重啟與更新失敗情境。

- [ ] **R19 P2 補齊 MITM 模式的安全契約與相容性驗證**

  **證據與位置：** 靜態補充。`Session._updateSockets()` 的上游 TLS 使用 `rejectUnauthorized: false`；攔截相關舊測試大多停用。本次未驗證完整 MITM 流程。

  **修復方向：** 維持明確的實驗功能定位；定義可信 CA、上游憑證驗證與 SNI；不把攔截能力作為登入框或裝置識別的前提。測試完成前避免擴大承諾。

  **驗收：** 一般隧道不受攔截設定影響；MITM 在可信與不可信上游憑證、巢狀 TLS、注入及關閉情境中有明確結果。

## CLI 與分流問題

- [ ] **R20 P1 修復 bypass 集合型別不匹配**

  **證據與位置：** 已確認。`main.mjs` 建立 Array，`lib/socratex.mjs` 卻呼叫 `.has(country)`，optional chaining 使判斷靜默失效。

  **修復方向：** 統一正規化成 Set 或使用 Array 的 membership API；在程序邊界與配置儲存時明確序列化。

  **驗收：** 指定國家命中時產生預期 PAC bypass，不命中時保持代理；重啟後配置一致。

- [ ] **R21 P2 支援重複 bypass 參數並消除短參數衝突**

  **證據與位置：** 重複參數已重現。`--bypass=CN --bypass=US` 只保留 US；`argsOptions` 的 domain 與 port 都使用 `-o`。

  **修復方向：** 將 bypass 宣告為多值參數並去重；為短參數分配唯一名稱；更新 help 和 README，明確處理非法埠號。

  **驗收：** 單值、多值、重複值及長短參數組合得到一致配置；非法值直接回報清楚錯誤。

## 測試與依賴問題

- [ ] **R22 P1 將外網 smoke 改成有斷言的本機回歸測試**

  **證據與位置：** 已確認。`test.mjs` 只打印 curl 結果，依賴外網服務和固定埠；DNS 錯誤的文字也被當作一般結果打印。

  **修復方向：** 使用 `node:test`、隨機本機埠、HTTP／TLS origin、TCP echo 和假上游；加入內容、狀態碼、憑證與退出行為斷言；每個測試有期限與清理。將外網 smoke 保留為獨立可選檢查。

  **驗收：** 沒有網路也能跑核心測試；上述已重現缺陷均有可失敗的案例；CI 不留下 socket、程序或 inspector。

- [ ] **R23 P1 恢復認證與攔截等缺失的測試覆蓋**

  **證據與位置：** 靜態確認。`test.mjs` 的認證與多數注入／MITM 測試被註解，部分仍使用舊 `auth` API。

  **修復方向：** 依現行契約重寫認證、上游、async hook、TLS 和失敗路徑測試；平台限制以具體 skip 理由記錄，不能將停用測試視為支援證據。

  **驗收：** 認證成功、失敗、撤銷、同 IP 隔離、hook reject、TLS 更新及中途關閉都在 CI 驗證；未支援功能在文件中明示。

- [ ] **R24 P1 處理目前依賴安全告警**

  **證據與位置：** 2026-10-04 的 audit 快照有 10 個受影響套件項，包括 `acme-client`、`utilitas` 及其 transitive dependencies；critical 項涉及 `form-data` 與 `jsrsasign`。

  **修復方向：** 以正式安裝基線重新 audit，逐項確認執行路徑與修復版本；優先處理可到達的風險，再做受測試保護的依賴升級。避免直接執行未評估的強制升級。

  **驗收：** 提交依賴變更及更新的 audit 結果；剩餘告警有具體適用性、處理方式及追蹤項，TLS／ACME／代理測試通過。

- [ ] **R25 P2 建立可重現的依賴安裝**

  **證據與位置：** 靜態確認。`.gitignore` 忽略 `package-lock.json`；CI 使用 `npm install`；本機依賴樹還有 extraneous 套件。

  **修復方向：** 明確制定應用與 npm library 的依賴策略；提交用於 CI／映像的 lockfile 並使用 `npm ci`；以乾淨安裝驗證。

  **驗收：** 相同提交在乾淨環境得到相同依賴樹；CI 與映像建置不依賴本機殘留套件。

- [ ] **R26 P2 統一 Node 支援版本**

  **證據與位置：** 靜態確認。README 寫 Node 16，package engines 寫 19，已安裝 utilitas 要求至少 20，CI 使用 22，Docker 使用浮動 Current。

  **修復方向：** 選定受支援 LTS 作為部署基線，統一 engines、README、CI 和 Docker；以相容性矩陣確認額外支援版本。

  **驗收：** 所有聲稱支援的版本通過核心測試；不支援的版本在安裝或啟動時清楚拒絕；版本選擇在實作時重新確認官方生命週期。

## CI 與發佈問題

- [ ] **R27 P1 避免測試前提交並推送 release 版本**

  **證據與位置：** 靜態確認。`.github/workflows/build.yml` 在 `npm install` 和 `npm test` 之前執行 `npm version` 與 `git push`。

  **修復方向：** 驗證工作先完成；版本與發布在獨立流程中進行，使用可追溯的已驗證提交。

  **驗收：** 測試失敗不修改遠端版本歷史、不發布套件或映像；發布產物能對應測試過的提交。

- [ ] **R28 P1 將 pull request 驗證與發佈工作分開**

  **證據與位置：** 靜態確認。同一 workflow 同時由 push 和 pull_request 觸發，沒有獨立的事件條件阻止 PR 執行 push／publish 步驟；是否成功還受事件類型與 secrets 權限影響。

  **修復方向：** PR 只執行安裝、檢查和測試；發布只從明確的 release／tag 或受控流程觸發，使用最小權限。

  **驗收：** 同 repository 與 fork PR 都能完成驗證，且皆不執行發布；發布權限與觸發條件可審查。

- [ ] **R29 P2 讓 Docker 映像對應同一份已驗證代碼**

  **證據與位置：** 靜態確認。Dockerfile 使用 `npm install -g socratex`，不直接打包 checkout；base image 浮動，version label 仍是 `v1.x.y`。

  **修復方向：** 從已驗證提交或明確版本的 npm tarball 建置；固定基底版本，寫入實際版本與 revision；以非 root 執行並提供明確資料目錄及低埠部署方式。

  **驗收：** 映像回報的版本、revision、npm 產物和測試提交一致；乾淨容器可啟動，重啟後配置保留。

## 文件問題

- [ ] **R30 P2 更新 README 範例與實際支援範圍**

  **證據與位置：** 靜態確認。範例仍使用 CommonJS `require()`，但項目宣告 ESM；部分使用舊 `auth` API 或錯誤相對路徑。README 的程式片段亦有語法錯誤，平台支援和登入方式尚未形成實測矩陣。

  **修復方向：** 使用現行 ESM 與 API；提供能直接執行的完整範例；區分 HTTPS-to-proxy 與經 HTTP proxy 代理 HTTPS；按實際客戶端記錄配置和登入方式。

  **驗收：** 範例可在乾淨環境執行；文件中的平台支援、async hook、Basic／token／PAC 行為與測試一致。

- [ ] **R31 P2 將 SECURITY 文件改為項目實際政策**

  **證據與位置：** 靜態確認。`SECURITY.md` 仍是模板，列出與目前 2.x 不符的版本，沒有有效的漏洞回報流程。

  **修復方向：** 記錄實際維護版本、回報管道、處理流程及安全邊界；不把未驗證功能寫成安全保證。

  **驗收：** 維護者確認內容，版本政策與發布流程一致，回報方式可用。

## 本地鑑權與登入設計

### 設計假設

暫按「Socratex 伺服器內建帳號與權限管理，使用者電腦不安裝新程式」規劃。若使用者指的是「電腦上的本地代理程式」，登入介面與裝置識別能力會不同，需改用下方本地代理方案。

內建鑑權不需要依賴第三方登入服務，但仍必須透過客戶端支援的協議把登入證明帶到每個新代理請求或 CONNECT。伺服器有本地帳號資料庫，並不代表它能從來源 IP 判斷是哪台電腦。

### 原生代理登入流程

1. 客戶端透過 TLS 連到 Socratex，送出 HTTP 請求或 CONNECT。
2. 沒有有效代理憑證時，回 `407 Proxy Authentication Required` 及 `Proxy-Authenticate` challenge，先不建立目標連線。
3. 支援互動認證的瀏覽器或系統可顯示原生登入框；已有有效快取時也可能直接使用。無互動介面的 app 可能直接回報失敗。
4. 客戶端重試並附上 `Proxy-Authorization`。Socratex 驗證使用者、裝置登記憑證、期限及使用權限。
5. 驗證成功後，建立該請求的轉發或 CONNECT 隧道；隧道以已驗證 principal 作為授權上下文，資料直接轉發。

這個登入框由客戶端控制，Socratex 無法保證所有程式都會彈窗。407 與代理憑證的語義依據 [RFC 9110](https://www.rfc-editor.org/rfc/rfc9110.html#section-15.5.8)；macOS 支援配置代理使用者名稱和密碼，見 [Apple 代理設定](https://support.apple.com/en-ca/guide/mac-help/mchlp2591/mac)。具體 browser、OS、app 的行為仍需實測。

Basic credentials 僅經可信且驗證過的 TLS-to-proxy 通道傳送。HTTPS 目標經普通 HTTP proxy 的 CONNECT，不代表建立 CONNECT 時的代理帳密也受到 TLS 保護。

### 自訂網頁登入與 PAC 的限制

自訂登入頁可以在使用者主動開啟 Socratex 的網站時顯示，用來登入管理頁、註冊裝置或取得代理配置。這個網頁登入的 cookie 不會自動變成代理請求的 `Proxy-Authorization`；管理網站 session 與代理使用權需有明確的轉換／發放流程。

對未授權的 HTTPS CONNECT，不能靠回傳 HTML 或 302 保證把正在訪問的網站變成登入頁。客戶端正在建立隧道，並不是直接開啟 Socratex 的登入網站。不應為了登入而攔截目標 HTTPS。

PAC 的工作是回傳代理路由。下載 URL 的 token 不會自動被加到後續 CONNECT；PAC 也不是能替所有 app 設定認證標頭的程式。尤其 Chrome 的 PAC 下載無法提示 HTTP 認證登入框，因此「在 PAC 下載時要求登入」和「代理使用時要求登入」需分開驗證。來源：[Chromium 代理與 PAC 行為](https://chromium.googlesource.com/chromium/src/+/HEAD/net/docs/proxy.md)。

### 使用者與裝置可識別程度

| 方式 | 能識別的對象 | 是否需要 IP 作為身份 | 限制 |
| --- | --- | --- | --- |
| 每人一組代理帳密 | 持有該使用者憑證的客戶端 | 否 | 帳密共享時不能區分裝置；不同 app 的憑證儲存與 UI 不一致 |
| 每個裝置登記一組獨立代理憑證 | 裝置登記或安裝實例 | 否 | 可單獨撤銷，但秘密複製到另一台電腦後仍可使用 |
| 每裝置 client certificate 或密鑰 | 持有對應私鑰的客戶端 | 否 | 私鑰的保護方式決定是否能複製；代理端及客戶端需支援此協議 |
| 本地代理程式加裝置密鑰 | 登記的本地代理實例 | 否 | 需要安裝與維護程式；可支援自訂登入 UI 和明確憑證傳遞 |
| 網頁登入後放行來源 IP | 該出口網路上的請求 | 是 | 共用出口、IP 變動與轉交均影響授權，不能稱為裝置身份 |

Chromium 文件記錄 HTTPS proxy 可使用 client certificate，但不能據此宣稱所有系統代理及 app 都支援；PAC 下載又是不同流程。若要更接近「綁定實體電腦」，需進一步驗證不可匯出私鑰、硬體保護與註冊流程，而不能只憑裝置名稱或 IP。來源：[Chromium HTTPS proxy](https://chromium.googlesource.com/chromium/src/+/HEAD/net/docs/proxy.md#HTTPS-proxy-scheme)。

### 建議方案

第一版建議使用內建帳號管理、標準代理認證與可撤銷的裝置登記憑證。憑證是授權依據，IP 是稽核與限速屬性。這能在共用出口下分開管理使用者和登記裝置，並保留客戶端零安裝的方向。

此方案對裝置的識別是「持有此裝置憑證」，不是不可偽造的實體硬體身份。若需求包括所有 app 的自訂登入框，或不能複製的裝置綁定，再評估本地代理程式或受支援的 client certificate。

登入與授權不足也要分開：缺少或無效代理憑證時使用 407；身份有效但沒有代理使用權時拒絕該操作，例如回 403，而不是反覆要求輸入密碼。現有 `throwUnauted()` 回 401 的代理錯誤路徑需一起修正；401 留給直接存取管理網站的網站認證。

- [ ] **A01 確認本地鑑權的部署位置與客戶端支援矩陣**

  **工作：** 確認採伺服器內建帳號管理或客戶端本地代理；列出 macOS、Windows、Linux、瀏覽器及實際需要的 app。記錄 TLS-to-proxy、407、原生登入框、PAC 下載、憑證快取和重新登入行為。

  **驗收：** 至少一個主要客戶端完成完整登入與代理流程；任何不支援或只能手動設定的情況都有明確配置說明。不能將原生登入框視為跨平台保證。

- [ ] **A02 建立本地使用者與權限資料模型**

  **工作：** 定義 User、DeviceCredential 與 AuthorizationPolicy；至少區分代理使用與管理權限。帳號支援停用；密碼使用成熟的雜湊方案及獨立 salt；設定寫入、備份與敏感資料權限有明確契約。

  **驗收：** 不保存登入密碼明文；建立、驗證、停用及恢復可測試；一般代理使用者不能查看管理 console。可評估 Node 內建 [scrypt](https://nodejs.org/api/crypto.html#cryptoscryptpassword-salt-keylen-options-callback)，具體參數需在實作時確認。

- [ ] **A03 實作標準代理認證與登入失敗處理**

  **工作：** 使用 407 challenge 驗證代理請求，修正代理錯誤帳密回 401 的現有行為，與管理網站的 401／登入 session 分開；身份有效但沒有代理使用權時按授權失敗回應。禁止來源 IP 隱式放行，並限制登入嘗試。

  **驗收：** 原生登入及無互動 app 的失敗行為符合支援矩陣；失敗不建立目標連線；敏感憑證不出現在 URL、一般日誌或 origin。

- [ ] **A04 建立每裝置獨立憑證與撤銷流程**

  **工作：** 由已登入的使用者或管理者發放獨立代理憑證，關聯 `userId`、`deviceId`、期限、版本與撤銷狀態。文件說明它識別的是登記憑證，允許裝置重新註冊及輪換。代理端不保存可直接使用的 token 明文。

  **驗收：** 同 IP 的兩組裝置憑證分開記錄及限額；撤銷 A 不影響 B；IP 改變後有效憑證按策略正常使用。明確定義已建立隧道在停用或撤銷後是立即關閉或於期限內重新檢查，並以測試證明。

- [ ] **A05 分離管理登入 PAC 發放與代理使用授權**

  **工作：** 自訂登入頁用於管理與裝置註冊；PAC 提供路由配置，不含長期代理秘密。若需 PAC 下載 token，僅授予取得配置的範圍並允許輪換，不能自動轉成整個 IP 的代理授權。

  **驗收：** 管理 cookie、PAC token 及裝置代理憑證無法互相越權；PAC 更新不要求每次觸發 UI；首次設定、憑證輪換及失效都可依文件完成。

- [ ] **A06 明確選擇是否保留 IP 相容模式**

  **工作：** 建議預設停用。若必須支援完全無法帶代理憑證的客戶端，可提供短期、有限範圍、可撤銷的 IP lease，記錄為網路授權並設定最長期限。遷移現有配置時須明示行為變更。

  **驗收：** 嚴格模式完全不讀 IP 放行紀錄；相容模式有明確提示、到期及撤銷；不承諾同一出口下的裝置隔離。

## 執行順序與里程碑

| 階段 | 涉及項目 | 完成條件 |
| --- | --- | --- |
| 1 回歸基線與設計確認 | R22、R23、R27、R28、A01 | 本機測試可重現主要缺陷；PR 不發布；至少一個原生代理登入流程驗證完成 |
| 2 認證與權限 | R01–R05、A02–A06 | 憑證與 IP 分離；同 IP 隔離、期限、撤銷、管理權限及 PAC 發放通過測試 |
| 3 協議與 TLS | R06–R16、R18–R21 | 分段、首包、二進位、IPv6、async、背壓、關閉及憑證更新通過測試；MITM 支援範圍明確 |
| 4 依賴部署與量測 | R17、R24–R26、R29–R31 | 乾淨安裝可重現；映像可追溯；文件可執行；效能有基線與驗證結果 |

可到達的高風險依賴告警不必等待第 4 階段；確認適用性後應提前處理。原生 HTTP parser 的採用可以先解決協議正確性，再逐步整理內部模組，避免一次改動全部公開 API。

勾選一項前，需記錄完成提交及驗收證據；只有測試通過但未完成要求的端到端流程時，維持未勾選並寫明剩餘條件。
