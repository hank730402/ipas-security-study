# 第 7 週：作業系統與應用程式安全

> 科目：資訊安全技術概論
> 本週主題：從作業系統的門戶，到應用程式的輸入點，理解攻擊如何發生、防禦如何落地。你是軟體工程師，這週很多觀念你用過，但考試考的是「分類與原則」，要把工程直覺轉成考試語言。

## 學習目標

讀完本週，你應該能：

- 說明作業系統安全的基本原則：最小權限、帳號與權限管理、服務最小化、安全設定。
- 解釋 OWASP Top 10 的定位：它是 Web 應用程式最常見風險的清單，不是法規，也不是完整漏洞大全。
- 分辨 SQL Injection、XSS、CSRF 三者的攻擊位置、受害者與防禦方式，不互相混淆。
- 依傳播方式與行為，分辨病毒、蠕蟲、木馬、勒索軟體、間諜軟體。
- 說明修補程式管理（Patch Management）的完整流程，以及為什麼不能只靠「自動更新」四個字。
- 說明安全開發生命週期（SDLC / SSDLC）的概念：安全要往左移，在需求與設計階段就介入。
- 說明輸入驗證的原則：白名單優先、伺服器端驗證不可省略、驗證與編碼是兩件事。

---

## 1. 作業系統安全基礎

### 定義

作業系統（Operating System, OS）是所有應用程式的地基。地基若被攻破，上層應用再安全也沒用。OS 安全的核心工作包括：帳號與身分管理、權限控管、關閉不必要的服務與連接埠、移除或停用預設帳號、設定檔與檔案權限、啟用稽核日誌，以及及時修補。

幾個關鍵原則：

- <span style="color:#d32f2f"><strong>最小權限原則（Least Privilege）</strong></span>：每個帳號、每個程式只給完成工作所需的最小權限。日常作業不用管理員帳號，Web 伺服器程序不用 root 執行。
- <span style="color:#d32f2f"><strong>職責分離（Separation of Duties）</strong></span>：重要工作拆給不同人，避免一人獨攬。例如開發者不能直接把程式部署到正式環境並核准自己的變更。
- <span style="color:#d32f2f"><strong>預設安全（Secure by Default）</strong></span>：新系統上線前先做安全強化（Hardening），而不是先上線再慢慢補。預設密碼必須更改，範例程式、測試帳號必須移除。
- <span style="color:#d32f2f"><strong>縱深防禦（Defense in Depth）</strong></span>：不依賴單一防線。防火牆、OS 權限、應用驗證、日誌監控層層疊加，一層被突破還有下一層。

### 白話例子

想像一棟大樓：OS 是大樓的管理室與門禁系統。最小權限是「清潔人員只能進公共區域，不能進金庫」；關閉不必要服務是「沒人用的側門就鎖起來，不要留著方便」；預設帳號是「建商交屋時留的萬用鑰匙，入住第一天就要換鎖」。

實務上常見的 OS 強化清單：停用不用的服務、限制遠端登入來源、設定密碼複雜度與鎖定政策、檔案系統權限最小化、啟用並保護日誌、安裝防惡意程式軟體、定期修補。

### <mark style="background:#fff59d">常考陷阱</mark>

- <mark style="background:#fff59d"><span style="color:#d32f2f"><strong>常考陷阱</strong></span>：以為「裝了防毒軟體 = OS 安全」。防毒只是縱深防禦的一層，權限過大、預設帳號未改、服務開太多，防毒都救不了。</mark>
- <mark style="background:#fff59d"><span style="color:#d32f2f"><strong>常考陷阱</strong></span>：把「最小權限」誤解成「權限越少越好、最好全部拒絕」。正確理解是「剛好夠用」：太少會讓工作無法進行，使用者反而會找繞道方法，製造更大的風險。</mark>
- <mark style="background:#fff59d"><span style="color:#d32f2f"><strong>常考陷阱</strong></span>：認為管理員帳號共用很方便。共用帳號會讓稽核失效，出事時查不出是誰做的，違反可歸責性（Accountability）。</mark>

---

## 2. OWASP Top 10 概念

### 定義

OWASP（Open Web Application Security Project）是開放的 Web 安全社群組織。它發布的 <span style="color:#d32f2f"><strong>OWASP Top 10</strong></span> 是「Web 應用程式最關鍵的十大安全風險」清單，依實際漏洞資料與專家意見排序，定期更新版本。它是開發者與資安人員的共同語言：告訴你先防什麼。

初級考試不需要背誦某一版的完整排序，但要理解清單中常見風險類別的概念，例如：

- <span style="color:#d32f2f"><strong>存取控制失效（Broken Access Control）</strong></span>：使用者能存取不該存取的資料或功能，例如改網址參數就看到別人的訂單。
- <span style="color:#d32f2f"><strong>加密失效（Cryptographic Failures）</strong></span>：敏感資料未加密、用了弱演算法、密鑰管理不當。
- <span style="color:#d32f2f"><strong>注入攻擊（Injection）</strong></span>：SQL Injection 是代表，把惡意輸入當指令執行。
- <span style="color:#d32f2f"><strong>不安全設計（Insecure Design）</strong></span>：架構層面就缺了安全考量，例如沒有做威脅建模、密碼重設流程設計不良。
- <span style="color:#d32f2f"><strong>安全設定錯誤（Security Misconfiguration）</strong></span>：預設密碼、錯誤訊息洩露細節、目錄列表開啟、多餘功能未關。
- <span style="color:#d32f2f"><strong>易受攻擊與過時元件（Vulnerable and Outdated Components）</strong></span>：用了有已知漏洞的函式庫或框架又不更新。
- <span style="color:#d32f2f"><strong>身分驗證失效（Identification and Authentication Failures）</strong></span>：弱密碼、Session 管理不當、憑證填充攻擊沒防。
- <span style="color:#d32f2f"><strong>軟體與資料完整性失效（Software and Data Integrity Failures）</strong></span>：更新或外掛未驗證完整性、CI/CD 管線被入侵。
- <span style="color:#d32f2f"><strong>日誌與監控不足（Security Logging and Monitoring Failures）</strong></span>：出事沒紀錄、沒告警，等使用者通報才知道被駭。
- <span style="color:#d32f2f"><strong>伺服器端請求偽造（SSRF）</strong></span>：讓伺服器去存取攻擊者指定的內部資源，繞過邊界防護。

### 白話例子

OWASP Top 10 像健檢報告上的「十大常見死因」：它不保證你只會得這十種病，但先檢查這十項，投報率最高。開發團隊拿它當檢查清單逐項確認，比憑感覺寫程式可靠得多。

### <mark style="background:#fff59d">常考陷阱</mark>

- <mark style="background:#fff59d"><span style="color:#d32f2f"><strong>常考陷阱</strong></span>：把 OWASP Top 10 當成「法規」或「認證標準」。它是指引與意識提升文件，遵循它不等於合規，也不等於絕對安全。</mark>
- <mark style="background:#fff59d"><span style="color:#d32f2f"><strong>常考陷阱</strong></span>：認為 Top 10 只列十個「漏洞」。實際上它列的是「風險類別」，一個類別包含許多具體漏洞。</mark>
- <mark style="background:#fff59d"><span style="color:#d32f2f"><strong>常考陷阱</strong></span>：背了舊版排序就以為萬無一失。版本會更新，考試若問概念，答「風險類別的意義」比背名次重要；若題目指定版本，再依該版本作答。</mark>

---

## 3. SQL Injection：注入攻擊

### 定義

SQL Injection（SQL 注入）發生在應用程式把使用者輸入直接拼進 SQL 查詢字串，攻擊者藉由輸入特殊字元（例如單引號、註解符號、邏輯運算）改變查詢的原意，讓資料庫執行攻擊者想要的指令。後果包括繞過登入、竊取整張資料表、修改或刪除資料，嚴重時甚至取得主機控制權。

根本原因一句話：<span style="color:#d32f2f"><strong>資料與指令沒有分開</strong></span>。程式把「使用者給的資料」當成「SQL 指令的一部分」。

### 白話例子

登入查詢寫成把帳號密碼直接拼進去。攻擊者在密碼欄輸入一段讓條件永遠成立的內容，資料庫就以為驗證通過。這就像你請櫃檯人員照紙條念，攻擊者卻在紙條上多寫了「並且把金庫鑰匙給我」，櫃檯人員分不清哪句是你寫的、哪句是加的。

### 防禦

- <span style="color:#d32f2f"><strong>參數化查詢（Parameterized Query / Prepared Statement）</strong></span>：最根本的防禦。查詢結構先固定，輸入只當參數值傳入，資料庫不會把參數當指令解析。
- <span style="color:#d32f2f"><strong>最小權限的資料庫帳號</strong></span>：應用程式連資料庫的帳號只給必要權限，例如只能查特定資料表，不能刪表、不能執行系統指令。
- <span style="color:#d32f2f"><strong>輸入驗證</strong></span>：檢查型別、長度、格式，作為輔助，但不能取代參數化查詢。
- <span style="color:#d32f2f"><strong>錯誤訊息不洩露細節</strong></span>：不要把資料庫錯誤原文回給使用者，那是給攻擊者的地圖。
- <span style="color:#d32f2f"><strong>WAF（Web 應用程式防火牆）</strong></span>：可攔截已知攻擊特徵，屬補強層，不是根本解法。

### <mark style="background:#fff59d">常考陷阱</mark>

- <mark style="background:#fff59d"><span style="color:#d32f2f"><strong>常考陷阱</strong></span>：以為「把單引號過濾掉」就安全。攻擊手法多變，黑名單過濾容易被繞過；參數化查詢才是正解，考試選項出現它通常優先。</mark>
- <mark style="background:#fff59d"><span style="color:#d32f2f"><strong>常考陷阱</strong></span>：以為用了 ORM 就自動免疫。ORM 若仍用字串拼接原生查詢，一樣中招。關鍵是查詢是否參數化，不是工具名稱。</mark>
- <mark style="background:#fff59d"><span style="color:#d32f2f"><strong>常考陷阱</strong></span>：把 SQL Injection 的受害者說成「使用者瀏覽器」。它攻擊的是伺服器端的資料庫，與 XSS 不同。</mark>

---

## 4. XSS：跨站腳本攻擊

### 定義

XSS（Cross-Site Scripting，跨站腳本）是攻擊者把惡意腳本（通常是 JavaScript）注入到網頁中，當其他使用者瀏覽該頁面時，腳本在<span style="color:#d32f2f"><strong>受害者的瀏覽器</strong></span>裡執行。因為腳本來自受信任的網站，瀏覽器不疑有他。後果包括竊取 Cookie 與 Session、冒充使用者操作、竄改頁面內容、導向釣魚網站。

三種類型要分清：

- <span style="color:#d32f2f"><strong>儲存型（Stored XSS）</strong></span>：惡意腳本被存進資料庫，例如留言板、個人簡介。之後每個瀏覽的人都中招，危害最大。
- <span style="color:#d32f2f"><strong>反射型（Reflected XSS）</strong></span>：腳本藏在連結參數裡，伺服器把參數直接反射回頁面。受害者要點了攻擊者的連結才觸發。
- <span style="color:#d32f2f"><strong>DOM 型（DOM-based XSS）</strong></span>：問題出在前端 JavaScript 把不信任的資料直接寫入 DOM，伺服器甚至沒參與。

### 白話例子

留言板沒做處理，攻擊者留的不是文字而是一段腳本。之後每個來看留言的人，瀏覽器都默默執行那段腳本，把自己的登入憑證送出去。就像公告欄上貼的不是公告，而是一張會自動影印每個路人證件的紙。

### 防禦

- <span style="color:#d32f2f"><strong>輸出編碼（Output Encoding）</strong></span>：把使用者資料輸出到 HTML 前，將特殊字元編碼成無害形式，讓瀏覽器把它當文字而非標籤或腳本。這是 XSS 的核心防禦。
- <span style="color:#d32f2f"><strong>輸入驗證</strong></span>：限制輸入格式，輔助降低風險。
- <span style="color:#d32f2f"><strong>Content Security Policy（CSP）</strong></span>：透過 HTTP 標頭限制頁面可執行腳本的來源，作為縱深防禦。
- <span style="color:#d32f2f"><strong>Cookie 設定 HttpOnly</strong></span>：讓 JavaScript 無法讀取 Session Cookie，即使有 XSS 也偷不到該 Cookie；再配合 Secure、SameSite 屬性。

### <mark style="background:#fff59d">常考陷阱</mark>

- <mark style="background:#fff59d"><span style="color:#d32f2f"><strong>常考陷阱</strong></span>：以為 XSS 是攻擊伺服器。XSS 的執行地點是受害者瀏覽器，伺服器只是傳遞或儲存腳本的管道。</mark>
- <mark style="background:#fff59d"><span style="color:#d32f2f"><strong>常考陷阱</strong></span>：以為「過濾掉 script 標籤」就夠了。攻擊向量很多（事件屬性、其他標籤等），正解是依輸出情境做編碼。</mark>
- <mark style="background:#fff59d"><span style="color:#d32f2f"><strong>常考陷阱</strong></span>：把 HttpOnly 當成 XSS 的完整解法。它只能保護 Cookie 不被讀取，腳本仍可能冒充使用者在頁面內操作。</mark>

---

## 5. CSRF：跨站請求偽造

### 定義

CSRF（Cross-Site Request Forgery，跨站請求偽造）是攻擊者誘使已登入的使用者，在不知情下向目標網站發出請求。因為瀏覽器會自動附上該網站的 Cookie，伺服器以為是使用者本人的操作，於是執行了轉帳、改密碼、刪除資料等動作。

關鍵差異：CSRF <span style="color:#d32f2f"><strong>不需要竊取憑證</strong></span>，它借用的是受害者瀏覽器裡「已經登入的狀態」。攻擊者看不到回應內容，目的是「讓動作發生」。

### 白話例子

你登入網路銀行後沒登出，又去逛別的網站。那個網站藏了一張看不見的表單，一載入就自動向銀行送出轉帳請求，瀏覽器乖乖附上你的登入 Cookie，銀行照辦。你什麼都沒點，錢卻轉走了。就像有人趁你簽名章還放在桌上，拿去蓋在他們的文件上。

### 防禦

- <span style="color:#d32f2f"><strong>Anti-CSRF Token</strong></span>：表單內嵌不可預測的隨機權杖，伺服器驗證權杖才執行。攻擊者無法取得權杖，偽造請求會被拒。這是最標準的防禦。
- <span style="color:#d32f2f"><strong>SameSite Cookie 屬性</strong></span>：限制跨站請求時 Cookie 的附送，現代瀏覽器已有相當保護。
- <span style="color:#d32f2f"><strong>檢查 Origin / Referer</strong></span>：驗證請求來源，作為輔助。
- <span style="color:#d32f2f"><strong>敏感操作要求重新驗證</strong></span>：例如轉帳要再輸入密碼或一次性驗證碼。
- <span style="color:#d32f2f"><strong>GET 請求不改變狀態</strong></span>：查詢用 GET，修改用 POST 等方法，避免一張圖片連結就觸發異動。

### <mark style="background:#fff59d">常考陷阱</mark>

- <mark style="background:#fff59d"><span style="color:#d32f2f"><strong>常考陷阱</strong></span>：混淆 XSS 與 CSRF。XSS 是「注入腳本、在受害者瀏覽器執行」；CSRF 是「偽造請求、借用登入狀態」。XSS 防禦靠輸出編碼，CSRF 防禦靠 Token，答錯方向整題錯。</mark>
- <mark style="background:#fff59d"><span style="color:#d32f2f"><strong>常考陷阱</strong></span>：以為「有登入驗證就不怕 CSRF」。恰恰相反，CSRF 利用的正是已通過的登入狀態。</mark>
- <mark style="background:#fff59d"><span style="color:#d32f2f"><strong>常考陷阱</strong></span>：以為 HTTPS 能防 CSRF。HTTPS 加密傳輸內容，但偽造請求一樣走加密通道，伺服器仍會照收。</mark>

---

## 6. 惡意程式分類

### 定義與分辨

惡意程式（Malware）是總稱，依「如何傳播」與「做什麼事」分類。考試最愛考分辨，記住每類的關鍵字：

- <span style="color:#d32f2f"><strong>病毒（Virus）</strong></span>：需要<span style="color:#d32f2f"><strong>宿主檔案</strong></span>，把自己附著在正常程式或文件中；需要使用者執行宿主才會發作，並感染其他檔案。關鍵字：寄生、需執行。
- <span style="color:#d32f2f"><strong>蠕蟲（Worm）</strong></span>：<span style="color:#d32f2f"><strong>不需要宿主</strong></span>，能自我複製並透過網路主動傳播，掃描並入侵其他主機。關鍵字：自主傳播、網路擴散。傳播速度快，常造成網路壅塞。
- <span style="color:#d32f2f"><strong>木馬（Trojan Horse）</strong></span>：偽裝成正常或有用的程式，誘騙使用者安裝執行，背後開後門、竊資料。<span style="color:#d32f2f"><strong>不會自我複製</strong></span>。關鍵字：偽裝、欺騙、後門。
- <span style="color:#d32f2f"><strong>勒索軟體（Ransomware）</strong></span>：加密受害者檔案或鎖定系統，要求付贖金才解密。關鍵字：加密、贖金。近年常搭配資料外洩勒索（先偷資料再加密，威脅公開）。
- <span style="color:#d32f2f"><strong>間諜軟體（Spyware）</strong></span>：暗中蒐集使用者資訊，例如鍵盤輸入（Keylogger）、瀏覽紀錄、帳號密碼，再回傳給攻擊者。關鍵字：偷看、蒐集、回傳。

其他常見名詞一併認識：<span style="color:#d32f2f"><strong>後門（Backdoor）</strong></span>是繞過正常驗證的隱藏入口；<span style="color:#d32f2f"><strong>Rootkit</strong></span>是隱藏自身與其他惡意程式存在、取得高權限的工具；<span style="color:#d32f2f"><strong>殭屍網路（Botnet）</strong></span>是大量被控制的主機集合，常被用來發動 DDoS；<span style="color:#d32f2f"><strong>廣告軟體（Adware）</strong></span>以彈出廣告牟利，界線有時模糊。

### 白話例子

病毒像流感病毒，必須附在人（檔案）身上傳；蠕蟲像會自己爬過牆到隔壁家的蟲，不需要人帶；木馬是特洛伊故事本身，送你一匹看似禮物的馬，裡面藏士兵；勒索軟體是綁匪，把你的檔案綁起來要贖金；間諜軟體是裝在你房間的竊聽器，你做什麼它都回報。

### 防禦通則

防惡意程式軟體並保持特徵碼更新、作業系統與應用及時修補、不下載來路不明程式、最小權限（降低感染後果）、郵件與附件過濾、使用者教育，以及最重要的：<span style="color:#d32f2f"><strong>離線或不可變的備份</strong></span>，這是勒索軟體最後的防線（第 8 週會詳談備份）。

### <mark style="background:#fff59d">常考陷阱</mark>

- <mark style="background:#fff59d"><span style="color:#d32f2f"><strong>常考陷阱</strong></span>：病毒與蠕蟲混淆。分辨點就一個：蠕蟲能獨立自我傳播，病毒需要宿主與使用者執行。</mark>
- <mark style="background:#fff59d"><span style="color:#d32f2f"><strong>常考陷阱</strong></span>：以為木馬會自我複製擴散。木馬靠欺騙安裝，不自我複製；若同時具備傳播能力，可能是混合型威脅，題目會給線索。</mark>
- <mark style="background:#fff59d"><span style="color:#d32f2f"><strong>常考陷阱</strong></span>：以為付贖金就能拿回資料。付了也不保證解密，還可能被二次勒索；正確對策是備份與預防。</mark>
- <mark style="background:#fff59d"><span style="color:#d32f2f"><strong>常考陷阱</strong></span>：把所有惡意程式都叫「病毒」。考試中「病毒」是特定類別，不是統稱；統稱是惡意程式（Malware）。</mark>

---

## 7. 修補程式管理

### 定義

修補程式管理（Patch Management）是系統化地追蹤、評估、測試、部署軟體更新，以修復已知漏洞的流程。漏洞公開後到修補完成之間的空窗，是攻擊者最愛的時間；已知漏洞未修補，是入侵事件最常見的原因之一。

完整流程：

1. <span style="color:#d32f2f"><strong>資產盤點</strong></span>：先知道自己有哪些系統、軟體與版本。不知道的資產，永遠不會被修補。
2. <span style="color:#d32f2f"><strong>漏洞資訊蒐集</strong></span>：關注廠商公告與漏洞資料庫，評估嚴重程度與是否已被利用。
3. <span style="color:#d32f2f"><strong>風險評估與排程</strong></span>：依嚴重性、暴露面（是否對外）、業務重要性排優先順序。對外服務的重大漏洞要最快處理。
4. <span style="color:#d32f2f"><strong>測試</strong></span>：先在測試環境驗證修補不會弄壞業務功能，尤其是關鍵系統。
5. <span style="color:#d32f2f"><strong>部署</strong></span>：分批推送，先小範圍再擴大，保留回復（Rollback）方案。
6. <span style="color:#d32f2f"><strong>驗證與紀錄</strong></span>：確認修補成功，更新資產清單與紀錄，供稽核追蹤。
7. <span style="color:#d32f2f"><strong>例外處理</strong></span>：無法修補的系統（例如老舊設備、廠商停止支援）要記錄、隔離、加強監控，並規劃汰換。

### 白話例子

修補管理像大樓的消防設備維護：先盤點每層樓有哪些設備（資產盤點），聽到某型號滅火器有瑕疵（漏洞公告），先換人潮最多的樓層（風險排程），換之前先試一支（測試），換完登記造冊（驗證紀錄）。不能等火災發生才想起滅火器過期。

### <mark style="background:#fff59d">常考陷阱</mark>

- <mark style="background:#fff59d"><span style="color:#d32f2f"><strong>常考陷阱</strong></span>：以為「開啟自動更新」就完成修補管理。自動更新是部署手段之一，仍需要盤點、評估、測試、驗證與例外處理；關鍵伺服器貿然自動更新也可能造成服務中斷。</mark>
- <mark style="background:#fff59d"><span style="color:#d32f2f"><strong>常考陷阱</strong></span>：只修作業系統，不修應用程式與函式庫。瀏覽器、外掛、第三方元件的漏洞同樣致命，這正是 OWASP「易受攻擊與過時元件」類別。</mark>
- <mark style="background:#fff59d"><span style="color:#d32f2f"><strong>常考陷阱</strong></span>：修補順序只看發布日期。應依風險：嚴重程度、是否已被攻擊利用、系統是否對外暴露。</mark>

---

## 8. 安全開發生命週期（SSDLC）

### 定義

傳統開發生命週期（SDLC）包含需求、設計、開發、測試、部署、維運。安全開發生命週期（Secure SDLC, SSDLC）是把安全活動嵌入每個階段，而不是上線前才做一次滲透測試補救。核心理念是 <span style="color:#d32f2f"><strong>Shift Left（安全左移）</strong></span>：越早發現問題，修復成本越低；需求階段改一句話的成本，遠低於上線後改架構。

各階段的安全活動：

- <span style="color:#d32f2f"><strong>需求階段</strong></span>：定義安全需求（例如密碼政策、資料保護等級）、法規與合規要求。
- <span style="color:#d32f2f"><strong>設計階段</strong></span>：威脅建模（Threat Modeling），先想「攻擊者會怎麼打」；安全架構設計、最小權限與縱深防禦的規劃。
- <span style="color:#d32f2f"><strong>開發階段</strong></span>：安全編碼規範、程式碼審查（Code Review）、靜態分析（SAST）在寫程式時就抓漏洞模式。
- <span style="color:#d32f2f"><strong>測試階段</strong></span>：動態分析（DAST）對運行中的應用測試、滲透測試、模糊測試（Fuzzing）用異常輸入試探。
- <span style="color:#d32f2f"><strong>部署階段</strong></span>：安全設定、密鑰管理、環境隔離（開發／測試／正式分開）。
- <span style="color:#d32f2f"><strong>維運階段</strong></span>：日誌監控、漏洞管理、事件應變、持續修補。

### 白話例子

蓋房子時，防水要在施工時就做進牆體，而不是漏水後才在牆面貼膠帶。SSDLC 就是把「防水、防震、防火」寫進設計圖與施工檢查表，每個工種都知道自己的安全責任。

### <mark style="background:#fff59d">常考陷阱</mark>

- <mark style="background:#fff59d"><span style="color:#d32f2f"><strong>常考陷阱</strong></span>：以為安全是測試階段或資安團隊一個人的事。SSDLC 強調全員參與、每個階段都有安全活動。</mark>
- <mark style="background:#fff59d"><span style="color:#d32f2f"><strong>常考陷阱</strong></span>：混淆 SAST 與 DAST。SAST 看原始碼（靜態、不需執行），DAST 測運行中的程式（動態、黑箱角度）。</mark>
- <mark style="background:#fff59d"><span style="color:#d32f2f"><strong>常考陷阱</strong></span>：以為做過滲透測試就等於 SSDLC。滲透測試只是測試階段的一種活動，不能取代設計與開發階段的安全工作。</mark>

---

## 9. 輸入驗證

### 定義

輸入驗證（Input Validation）是檢查所有外部輸入是否符合預期，再決定接受或拒絕。原則是<span style="color:#d32f2f"><strong>永遠不信任輸入</strong></span>：來自使用者、檔案、API、甚至其他系統的資料，都可能被竄改。瀏覽器端驗證只是使用者體驗，攻擊者可繞過，<span style="color:#d32f2f"><strong>伺服器端驗證才是安全防線</strong></span>。

驗證策略：

- <span style="color:#d32f2f"><strong>白名單（Allowlist）優先</strong></span>：只允許已知合法的格式與範圍，其餘一律拒絕。例如學號只允許固定長度數字。
- <span style="color:#d32f2f"><strong>黑名單（Denylist）為輔</strong></span>：列出禁止的內容，問題是列不完，攻擊者總能找到沒列到的變化。
- <span style="color:#d32f2f"><strong>檢查面向</strong></span>：資料型別、長度、範圍、格式（正規表示式）、是否為允許的列舉值。
- <span style="color:#d32f2f"><strong>驗證失敗的處理</strong></span>：拒絕並記錄，不要「自動修正」後照單全收；錯誤訊息不洩露系統細節。

要分清三件事：<span style="color:#d32f2f"><strong>驗證</strong></span>是判斷輸入合不合法；<span style="color:#d32f2f"><strong>編碼／跳脫（Encoding/Escaping）</strong></span>是輸出時把特殊字元轉成無害形式（防 XSS）；<span style="color:#d32f2f"><strong>參數化</strong></span>是查詢時分開資料與指令（防 SQL Injection）。三者各有位置，不能互相取代。

### 白話例子

白名單像演唱會的邀請名單：名單上有名字才放行，其他人一律擋下。黑名單像「禁止名單」：只擋列出來的壞人，沒被列到的新面孔就大搖大擺進場。安全場合永遠優先用邀請名單。

### <mark style="background:#fff59d">常考陷阱</mark>

- <mark style="background:#fff59d"><span style="color:#d32f2f"><strong>常考陷阱</strong></span>：只做前端驗證就以為安全。攻擊者直接送請求到伺服器，前端檢查形同虛設。</mark>
- <mark style="background:#fff59d"><span style="color:#d32f2f"><strong>常考陷阱</strong></span>：以為輸入驗證可以取代參數化查詢或輸出編碼。驗證是輔助層，根本防禦仍是參數化與編碼，考試常把三者放在同一題考你分工。</mark>
- <mark style="background:#fff59d"><span style="color:#d32f2f"><strong>常考陷阱</strong></span>：把黑名單當主要策略。「過濾掉所有危險字元」聽起來合理，但實務上難以窮舉，白名單才是正解。</mark>

---

## <span style="color:#1565c0"><strong>重點整理表</strong></span>

| 主題 | 關鍵字 | 核心防禦 | 一句話分辨 |
|---|---|---|---|
| 最小權限 | 剛好夠用 | 權限控管、不用管理員日常作業 | 不是越少越好，是不多不少 |
| OWASP Top 10 | Web 風險清單 | 逐項檢查、優先修高風險 | 指引而非法規，列的是風險類別 |
| SQL Injection | 注入資料庫 | 參數化查詢 | 資料與指令沒分開，攻擊伺服器端 |
| XSS | 注入腳本 | 輸出編碼、CSP、HttpOnly | 腳本在受害者瀏覽器執行 |
| CSRF | 偽造請求 | Anti-CSRF Token、SameSite | 借用已登入狀態，不偷憑證 |
| 病毒 | 寄生宿主 | 防惡意程式、修補、教育 | 需宿主、需使用者執行 |
| 蠕蟲 | 自主傳播 | 修補、網路分段 | 不需宿主，網路自我擴散 |
| 木馬 | 偽裝欺騙 | 來源控管、防惡意程式 | 不自我複製，開後門 |
| 勒索軟體 | 加密要贖金 | 離線備份、修補 | 備份是最後防線 |
| 間諜軟體 | 暗中蒐集 | 防惡意程式、權限控管 | 偷看並回傳資訊 |
| 修補管理 | 盤點到驗證 | 風險排程、測試後部署 | 自動更新不等於完整管理 |
| SSDLC | 安全左移 | 威脅建模、SAST/DAST | 每階段都有安全活動 |
| 輸入驗證 | 不信任輸入 | 白名單、伺服器端驗證 | 前端驗證只是體驗 |

---

## 練習題

1. 某網站登入功能把使用者輸入直接拼接進 SQL 查詢字串。攻擊者輸入特殊內容後，未持有正確密碼也能登入。此漏洞的根本防禦是？
   - A. 在前端用 JavaScript 檢查輸入長度
   - B. 使用參數化查詢，將資料與指令分開
   - C. 將網站改用 HTTPS
   - D. 要求使用者設定更複雜的密碼

2. 留言板未做處理，攻擊者留言中藏入腳本，之後每位瀏覽者都在不知情下執行該腳本。這屬於哪一種攻擊？
   - A. 反射型 XSS
   - B. 儲存型 XSS
   - C. CSRF
   - D. SQL Injection

3. 使用者登入網路銀行後瀏覽惡意網站，該網站自動向銀行送出轉帳請求並附上使用者的 Cookie。最標準的防禦是？
   - A. 輸出編碼
   - B. 參數化查詢
   - C. Anti-CSRF Token
   - D. 啟用防毒軟體

4. 下列哪一種惡意程式不需要宿主檔案，能透過網路自我複製並主動傳播到其他主機？
   - A. 病毒
   - B. 木馬
   - C. 蠕蟲
   - D. 間諜軟體

5. 關於木馬（Trojan Horse）的敘述，下列何者正確？
   - A. 會自我複製並透過網路快速擴散
   - B. 偽裝成正常程式誘騙使用者執行，常開後門
   - C. 主要目的是加密檔案並要求贖金
   - D. 必須附著在宿主檔案上才能存在

6. 公司發現對外網站伺服器的作業系統有已被公開利用的重大漏洞。依修補程式管理原則，最適當的作法是？
   - A. 等下次例行維護再一起處理
   - B. 依風險優先處理，測試後儘速部署並驗證
   - C. 只開啟自動更新，不需測試與紀錄
   - D. 先關閉所有日誌避免被發現

7. 關於 OWASP Top 10，下列敘述何者正確？
   - A. 它是政府頒布的強制法規
   - B. 它列出 Web 應用程式最關鍵的安全風險類別，作為開發指引
   - C. 遵循它就保證網站不會被入侵
   - D. 它只適用於行動應用程式

8. 安全開發生命週期（SSDLC）的「安全左移」指的是？
   - A. 把所有安全測試移到上線之後
   - B. 在需求與設計等早期階段就介入安全活動
   - C. 只讓資安團隊負責全部安全工作
   - D. 把伺服器搬到機房左邊

9. 輸入驗證的最佳實務是？
   - A. 只在瀏覽器端驗證即可
   - B. 用黑名單列出所有危險字元
   - C. 伺服器端以白名單驗證型別、長度與格式
   - D. 輸入驗證可完全取代參數化查詢

10. 下列何者最符合最小權限原則？
    - A. 所有員工共用一組管理員帳號方便作業
    - B. Web 伺服器程序以 root 權限執行以免權限不足
    - C. 應用程式連資料庫的帳號只給查詢所需資料表的權限
    - D. 新進員工先給最高權限，之後再慢慢收回

---

## <span style="color:#2e7d32"><strong>答案與解析</strong></span>

1. <span style="color:#d32f2f"><strong>B</strong></span>。SQL Injection 的根本原因是資料與指令未分離，參數化查詢讓輸入只被當參數值。A 前端檢查可繞過；C HTTPS 只加密傳輸，不防注入；D 密碼複雜度與注入無關。
2. <span style="color:#d32f2f"><strong>B</strong></span>。腳本被存入系統、之後每位瀏覽者都觸發，是儲存型 XSS。反射型需受害者點擊特製連結；CSRF 是偽造請求而非注入腳本；SQL Injection 攻擊資料庫。
3. <span style="color:#d32f2f"><strong>C</strong></span>。這是 CSRF，借用已登入狀態。Anti-CSRF Token 讓偽造請求因無權杖被拒。A 防 XSS、B 防 SQL Injection，方向錯誤；D 防毒擋不住瀏覽器正常發出的請求。
4. <span style="color:#d32f2f"><strong>C</strong></span>。蠕蟲的定義就是不需宿主、自我複製、網路傳播。病毒需宿主；木馬不自我複製；間諜軟體重點在蒐集資訊。
5. <span style="color:#d32f2f"><strong>B</strong></span>。木馬靠偽裝與欺騙安裝，常開後門。A 是蠕蟲、C 是勒索軟體、D 是病毒。
6. <span style="color:#d32f2f"><strong>B</strong></span>。修補管理依風險排程：對外、重大、已被利用的漏洞優先，經測試部署並驗證紀錄。A 拖延擴大暴露；C 缺乏測試與驗證；D 關閉日誌反而失去監控。
7. <span style="color:#d32f2f"><strong>B</strong></span>。OWASP Top 10 是社群維護的風險清單與指引，不是法規，也不保證絕對安全，適用於 Web 應用程式。
8. <span style="color:#d32f2f"><strong>B</strong></span>。左移指在生命週期早期（需求、設計）就做威脅建模等安全活動，修復成本最低。
9. <span style="color:#d32f2f"><strong>C</strong></span>。白名單加伺服器端驗證是正解。前端驗證可繞過；黑名單列不完；驗證不能取代參數化查詢。
10. <span style="color:#d32f2f"><strong>C</strong></span>。只給必要權限正是最小權限。A 共用帳號破壞可歸責性；B 權限過大；D 先給最高權限違反原則。

---

## 本週複習清單

- [ ] 能用一句話分辨 SQL Injection、XSS、CSRF 的攻擊位置與防禦
- [ ] 能分辨儲存型、反射型、DOM 型 XSS
- [ ] 能依「宿主、自我傳播、偽裝、加密勒索、暗中蒐集」分辨五類惡意程式
- [ ] 能說出 OWASP Top 10 的定位與至少五個風險類別概念
- [ ] 能背出修補管理流程：盤點、蒐集、評估排程、測試、部署、驗證、例外處理
- [ ] 能解釋安全左移與 SAST、DAST 的差異
- [ ] 能說明白名單優於黑名單、伺服器端驗證不可省略
- [ ] 練習題 10 題完成，錯題已回頭重讀對應章節
