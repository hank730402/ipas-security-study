# 第 8 週：資安維運技術與新興科技安全

> 科目：資訊安全技術概論
> 本週主題：前半是「出事前看得見、出事後救得回」：日誌、SIEM、備份、弱點管理。後半是新戰場：雲端、IoT 與 AI 的安全責任與風險。這週考點密集且多為分辨題，把表格背熟很划算。

## 學習目標

讀完本週，你應該能：

- 說明日誌管理的目的、應記錄的內容，以及保護日誌本身的重要性。
- 解釋 SIEM 的概念與功能：集中蒐集、正規化、關聯分析、告警。
- 分辨完整、增量、差異備份的備份內容、還原方式與取捨，並說明 3-2-1 原則。
- 分辨弱點掃描與滲透測試的目的、方法與產出，不互相混淆。
- 說明弱點管理流程的完整循環。
- 依 IaaS、PaaS、SaaS 說明雲端責任分擔模型中，客戶與供應商各負責什麼。
- 說明 IoT 裝置的主要安全風險與對策。
- 說明 AI 安全的基本概念，特別是提示注入（Prompt Injection）與資料外洩風險。

---

## 1. 日誌管理

### 定義

日誌（Log）是系統、網路設備與應用程式對事件的紀錄：誰、在什麼時間、從哪裡、做了什麼、結果如何。日誌管理的目的有三：<span style="color:#d32f2f"><strong>偵測</strong></span>異常與攻擊、<span style="color:#d32f2f"><strong>調查</strong></span>事件還原真相、<span style="color:#d32f2f"><strong>稽核</strong></span>證明控制措施有在運作。沒有日誌，出事時只能猜；這也是 OWASP 把「日誌與監控不足」列為重要風險的原因。

好的日誌應包含：事件時間（且各系統時間要同步，常用 NTP 校時）、來源位址、使用者身分、事件類型、操作對象與結果（成功或失敗）。應記錄的事件包括登入成功與失敗、權限變更、敏感資料存取、系統設定變更、錯誤與異常。

日誌本身也要保護：

- <span style="color:#d32f2f"><strong>集中保存</strong></span>：把日誌送到獨立的集中式系統，避免攻擊者入侵主機後刪掉本地紀錄滅證。
- <span style="color:#d32f2f"><strong>存取控制</strong></span>：只有授權人員能讀取，日誌內容可能含敏感資訊。
- <span style="color:#d32f2f"><strong>完整性保護</strong></span>：防止竄改，例如唯讀保存、雜湊鏈結或寫入後不可修改的儲存。
- <span style="color:#d32f2f"><strong>保存期限</strong></span>：依法規與組織政策訂定，太短查不到舊事件，太長增加成本與外洩風險。
- <span style="color:#d32f2f"><strong>不記錄敏感內容</strong></span>：密碼、完整信用卡號等不應寫入日誌，否則日誌變成攻擊者的寶庫。

### 白話例子

日誌像大樓的監視器錄影加門禁刷卡紀錄。平常沒人看，但失竊時第一件事就是調錄影：誰幾點進來、去了哪層樓。若錄影只存在每層樓的本地硬碟，小偷順手就能拔走；所以要集中傳到保全室保存，而且不能讓任何人隨意刪除。

### <mark style="background:#fff59d">常考陷阱</mark>

- <mark style="background:#fff59d"><span style="color:#d32f2f"><strong>常考陷阱</strong></span>：以為「有開日誌」就夠了。沒人監看、沒告警、時間不同步、保存太短，日誌都發揮不了作用。</mark>
- <mark style="background:#fff59d"><span style="color:#d32f2f"><strong>常考陷阱</strong></span>：把密碼或敏感資料寫進日誌方便除錯。這是典型的「為了方便製造漏洞」。</mark>
- <mark style="background:#fff59d"><span style="color:#d32f2f"><strong>常考陷阱</strong></span>：日誌只存在本機。攻擊者取得主機控制權後第一步常是清日誌，集中保存才能保全證據。</mark>

---

## 2. SIEM 概念

### 定義

SIEM（Security Information and Event Management，安全資訊與事件管理）是集中蒐集、分析全組織安全日誌與事件的平台。它把防火牆、伺服器、應用程式、身分系統等分散的紀錄匯到一處，經過<span style="color:#d32f2f"><strong>正規化</strong></span>（把不同格式轉成統一欄位）後，用規則與關聯分析找出單看一台設備看不出來的攻擊跡象，並發出告警給資安人員（常配合 SOC 安全營運中心運作）。

SIEM 的核心功能：

- <span style="color:#d32f2f"><strong>集中蒐集與保存</strong></span>：跨設備、跨系統匯聚日誌，統一保存與查詢。
- <span style="color:#d32f2f"><strong>正規化與解析</strong></span>：不同廠牌格式不一，先轉成共同語言才能一起分析。
- <span style="color:#d32f2f"><strong>關聯分析（Correlation）</strong></span>：把多個事件串起來判斷。例如「同一帳號五分鐘內在三個國家登入」單看每次登入都正常，串起來就是異常。
- <span style="color:#d32f2f"><strong>即時告警</strong></span>：符合規則立刻通知，縮短發現攻擊的時間。
- <span style="color:#d32f2f"><strong>儀表板與報表</strong></span>：呈現安全態勢，供管理與稽核使用。

### 白話例子

單台設備的日誌像各路口的監視器畫面，SIEM 是交通指揮中心的螢幕牆加分析員：把所有畫面匯到一處，才能看出「這輛車從城東一路闖紅燈到城西」的完整軌跡。單看一個路口，只會覺得是小違規。

### <mark style="background:#fff59d">常考陷阱</mark>

- <mark style="background:#fff59d"><span style="color:#d32f2f"><strong>常考陷阱</strong></span>：把 SIEM 當成防火牆或防毒軟體。SIEM 主要負責「蒐集、分析、告警」，本身通常不直接阻擋攻擊；阻擋是防火牆、IPS 等設備的工作（整合式產品另當別論，考試以概念分辨為主）。</mark>
- <mark style="background:#fff59d"><span style="color:#d32f2f"><strong>常考陷阱</strong></span>：以為買了 SIEM 就自動安全。沒有把重要系統的日誌接進來、規則沒調校、告警沒人處理，SIEM 只是昂貴的資料倉庫。</mark>
- <mark style="background:#fff59d"><span style="color:#d32f2f"><strong>常考陷阱</strong></span>：混淆 SIEM 與單純的日誌保存。保存只是其中一環，關聯分析與告警才是 SIEM 的價值核心。</mark>

---

## 3. 備份類型與 3-2-1 原則

### 定義：三種備份

備份是資安的最後防線：勒索軟體、硬體故障、人為誤刪、災害，最終都靠備份還原。三種基本類型以「備份哪些資料」分辨：

- <span style="color:#d32f2f"><strong>完整備份（Full Backup）</strong></span>：每次備份全部資料。還原最簡單，一份就夠；缺點是耗時、占空間。
- <span style="color:#d32f2f"><strong>增量備份（Incremental Backup）</strong></span>：只備份「自上次備份（不論完整或增量）以來」變更的資料。備份最快、最省空間；還原時需要最後一次完整備份加上之後每一份增量，依序還原，鏈子長、風險高。
- <span style="color:#d32f2f"><strong>差異備份（Differential Backup）</strong></span>：備份「自上次完整備份以來」所有變更的資料。備份量隨時間變大；還原只需最後一次完整備份加最後一份差異，兩份搞定。

用一週排程理解：週日完整備份。週一增量只備週一的變更；週二增量只備週二的變更。週一差異備週一變更；週二差異備週一加週二的全部變更。週三出事還原：增量方案要拿週日完整加週一、週二增量依序還原；差異方案只要週日完整加週二差異。

兩個衡量指標：<span style="color:#d32f2f"><strong>RPO（復原點目標）</strong></span>是「最多能容忍遺失多少時間的資料」，決定備份頻率；<span style="color:#d32f2f"><strong>RTO（復原時間目標）</strong></span>是「多久內要恢復服務」，決定還原速度與備援設計。備份做得再勤，還原太慢一樣不符合業務需求，所以要定期做<span style="color:#d32f2f"><strong>還原測試</strong></span>，沒驗證過的備份等於沒有備份。

### 3-2-1 原則

業界廣泛採用的備份保存原則：

- <span style="color:#d32f2f"><strong>3</strong></span>：至少保留三份資料副本（原始資料加兩份備份）。
- <span style="color:#d32f2f"><strong>2</strong></span>：存放在兩種不同的儲存媒體或系統。
- <span style="color:#d32f2f"><strong>1</strong></span>：至少一份放在異地（Offsite），避免火災、水災等單一災害全滅。

延伸概念是讓其中一份<span style="color:#d32f2f"><strong>離線或不可變（Immutable）</strong></span>，使勒索軟體即使入侵也刪不掉、改不了備份。備份若隨時連線且權限可及，勒索軟體常先破壞備份再加密主資料。

### 白話例子

完整備份像每次都影印整本筆記；增量像只影印今天新寫的那幾頁，省紙但還原時要一頁頁按順序拼；差異像影印「自上次整本影印以來新增的全部頁面」，紙用多一點，但拼回去只要兩疊。3-2-1 則是：筆記影印三份、放不同地方、其中一份寄回老家，家裡失火也不怕。

### <mark style="background:#fff59d">常考陷阱</mark>

- <mark style="background:#fff59d"><span style="color:#d32f2f"><strong>常考陷阱</strong></span>：增量與差異混淆。記法：增量看「上次備份」，差異看「上次完整備份」。考試常用還原步驟出題，務必能推演。</mark>
- <mark style="background:#fff59d"><span style="color:#d32f2f"><strong>常考陷阱</strong></span>：以為備份完成就萬事大吉。沒做還原測試、備份與主資料放同一台主機、備份可被勒索軟體刪除，都是常見敗因。</mark>
- <mark style="background:#fff59d"><span style="color:#d32f2f"><strong>常考陷阱</strong></span>：把 RPO 與 RTO 對調。RPO 講資料遺失量（時間點），RTO 講恢復所需時間。</mark>
- <mark style="background:#fff59d"><span style="color:#d32f2f"><strong>常考陷阱</strong></span>：以為雲端同步資料夾就是備份。同步會把誤刪與加密也同步過去，沒有版本保留與離線副本不算完整備份策略。</mark>

---

## 4. 弱點掃描 vs 滲透測試

### 定義與分辨

兩者都是找出弱點的手段，但深度、方式與目的不同：

- <span style="color:#d32f2f"><strong>弱點掃描（Vulnerability Scanning）</strong></span>：用自動化工具對系統、網路或應用程式掃描，比對已知漏洞特徵與設定問題，產出弱點清單與嚴重程度。特點是自動化、覆蓋廣、速度快、可定期執行；缺點是可能誤報（False Positive），且不驗證漏洞是否真的可被利用。
- <span style="color:#d32f2f"><strong>滲透測試（Penetration Testing）</strong></span>：由測試人員模擬攻擊者手法，在授權範圍內實際嘗試入侵，驗證漏洞可否被利用、能造成多大影響，並常嘗試串連多個弱點深入系統。特點是深度、人工判斷、貼近真實攻擊；缺點是耗時、成本高、覆蓋範圍有限。

兩者是互補關係：掃描像定期健康檢查的抽血報告，快速篩出異常指標；滲透測試像專科醫師的深入檢查，確認病灶真假與嚴重程度。成熟組織兩者都做：掃描頻繁執行，滲透測試定期或重大變更後執行。

滲透測試依資訊揭露程度分三種：<span style="color:#d32f2f"><strong>黑箱</strong></span>（測試者事先一無所知，模擬外部攻擊者）、<span style="color:#d32f2f"><strong>白箱</strong></span>（提供完整架構與原始碼等資訊，測得最深）、<span style="color:#d32f2f"><strong>灰箱</strong></span>（提供部分資訊，例如一般使用者帳號）。

### 白話例子

弱點掃描像保全拿檢查表繞大樓一圈：哪些門鎖型號有已知瑕疵、哪扇窗沒關，列成清單。滲透測試像請人真的試著潛入：從窗戶爬進去、躲過巡邏、能不能走到金庫門口。檢查表說窗戶沒關，和真的有人爬進來，是兩種不同層次的證據。

### <mark style="background:#fff59d">常考陷阱</mark>

- <mark style="background:#fff59d"><span style="color:#d32f2f"><strong>常考陷阱</strong></span>：以為弱點掃描等於滲透測試，或做了掃描就不用滲透測試。掃描找「可能有問題」，滲透驗證「真的打得進去」。</mark>
- <mark style="background:#fff59d"><span style="color:#d32f2f"><strong>常考陷阱</strong></span>：以為滲透測試可以未經授權進行。沒有書面授權的入侵嘗試就是違法行為，授權範圍與規則是滲透測試的前提。</mark>
- <mark style="background:#fff59d"><span style="color:#d32f2f"><strong>常考陷阱</strong></span>：掃描報告的弱點照單全收或全部忽略。需要人工驗證與風險排序，誤報與低風險項目不該排擠重大弱點的修復資源。</mark>

---

## 5. 弱點管理流程

### 定義

弱點管理（Vulnerability Management）是持續循環的流程，不是掃一次修一次的一次性活動：

1. <span style="color:#d32f2f"><strong>資產盤點</strong></span>：掌握有哪些系統與軟體，範圍外的資產不會被掃描與修復。
2. <span style="color:#d32f2f"><strong>弱點發現</strong></span>：定期掃描、接收廠商公告與威脅情資，找出已知弱點。
3. <span style="color:#d32f2f"><strong>風險評估與優先排序</strong></span>：依嚴重程度、是否已被利用、資產重要性與暴露面，決定先修什麼。
4. <span style="color:#d32f2f"><strong>修復或緩解</strong></span>：修補、升級、改設定；暫時無法修復時用緩解措施，例如隔離、加強監控、WAF 規則。
5. <span style="color:#d32f2f"><strong>驗證</strong></span>：重新掃描確認弱點已消除，避免「以為修好了」。
6. <span style="color:#d32f2f"><strong>報告與持續監控</strong></span>：追蹤修復率、逾期項目，向管理層報告，並回到盤點持續循環。

### 白話例子

弱點管理像慢性病照護：先建病歷（盤點）、定期抽血（掃描）、依數值決定先治哪項（排序）、吃藥調整（修復）、回診驗證（複掃）、長期追蹤（報告）。只抽血不吃藥，或吃藥不回診，都不算管理。

### <mark style="background:#fff59d">常考陷阱</mark>

- <mark style="background:#fff59d"><span style="color:#d32f2f"><strong>常考陷阱</strong></span>：把弱點管理等同於「買掃描工具」。工具只是發現弱點的一環，排序、修復、驗證與追蹤才是管理。</mark>
- <mark style="background:#fff59d"><span style="color:#d32f2f"><strong>常考陷阱</strong></span>：所有弱點一律同等優先。資源有限，必須依風險排序；對外系統的重大且已被利用弱點永遠排前面。</mark>
- <mark style="background:#fff59d"><span style="color:#d32f2f"><strong>常考陷阱</strong></span>：修復後不驗證。修補失敗、套用到錯誤主機的情況並不少見，複掃確認是必要步驟。</mark>

---

## 6. 雲端服務模型與責任分擔

### 定義

雲端服務依「供應商管到哪一層」分三種模型，責任分擔（Shared Responsibility Model）的核心觀念是：<span style="color:#d32f2f"><strong>安全責任由雲端供應商與客戶共同分擔，分界依服務模型而不同</strong></span>。供應商負責「雲端本身的安全」，客戶永遠負責「自己放進雲端的東西」。

- <span style="color:#d32f2f"><strong>IaaS（基礎設施即服務）</strong></span>：供應商提供虛擬主機、儲存、網路等基礎設施。客戶負責作業系統、應用程式、資料、帳號權限與設定。客戶責任最重、控制權也最大。例子概念：租一塊空地加水電，房子自己蓋。
- <span style="color:#d32f2f"><strong>PaaS（平台即服務）</strong></span>：供應商再多管作業系統與執行平台，客戶專注在應用程式與資料。例子概念：租裝潢好的店面，商品與經營自己負責。
- <span style="color:#d32f2f"><strong>SaaS（軟體即服務）</strong></span>：供應商連應用程式都管好，客戶使用現成軟體，主要負責自己的資料、帳號與存取權限設定。例子概念：直接住進飯店，房務飯店負責，但貴重物品與房門鑰匙保管是自己的事。

不論哪種模型，客戶至少負責：<span style="color:#d32f2f"><strong>資料本身、身分與存取管理（誰能登入、權限多大）、以及自己做的設定</strong></span>。雲端設定錯誤（例如儲存空間誤設公開）是重大外洩事件的常見原因，責任在客戶端。

部署模型也認識一下：<span style="color:#d32f2f"><strong>公有雲</strong></span>（多客戶共用供應商基礎設施）、<span style="color:#d32f2f"><strong>私有雲</strong></span>（單一組織專用）、<span style="color:#d32f2f"><strong>混合雲</strong></span>（公私混用並整合）、<span style="color:#d32f2f"><strong>社群雲</strong></span>（特定社群共用）。

### 白話例子

責任分擔像租屋：房東負責建築結構與水電管線（基礎設施），房客負責門鎖使用習慣與屋內財物（資料與帳號）。住飯店（SaaS）時飯店管的更多，但你把房卡隨便給人、貴重物品放走廊，出事不能怪飯店沒鎖你的保險箱。

### <mark style="background:#fff59d">常考陷阱</mark>

- <mark style="background:#fff59d"><span style="color:#d32f2f"><strong>常考陷阱</strong></span>：以為上了雲端安全就全部外包。責任是分擔不是轉移，資料與帳號權限永遠是客戶的責任。</mark>
- <mark style="background:#fff59d"><span style="color:#d32f2f"><strong>常考陷阱</strong></span>：IaaS 與 SaaS 的責任範圍對調。記法：越靠近基礎設施（IaaS），客戶管越多；越靠近成品軟體（SaaS），供應商管越多。</mark>
- <mark style="background:#fff59d"><span style="color:#d32f2f"><strong>常考陷阱</strong></span>：以為 SaaS 供應商會幫你管好「誰能存取資料」。權限設定是客戶的事，設定錯誤導致的外洩供應商不負責。</mark>

---

## 7. IoT 安全

### 定義

IoT（Internet of Things，物聯網）是連網的實體裝置：監視器、智慧家電、感測器、醫療與工業設備等。它們的安全弱點常來自：預設或弱密碼未更改、韌體老舊且不更新、運算資源有限難以跑完整安全機制、傳輸未加密、實體可被接觸、製造商支援週期短。

風險不只資料外洩：大量不安全的 IoT 裝置被攻陷後組成殭屍網路發動 DDoS；監視器與智慧門鎖被入侵是人身與財產風險；工業與醫療裝置被干擾可能影響安全。

對策：

- <span style="color:#d32f2f"><strong>更改預設密碼</strong></span>，使用強密碼與雙因素驗證（若支援）。
- <span style="color:#d32f2f"><strong>韌體更新</strong></span>：選擇有持續更新支援的產品，並啟用自動更新。
- <span style="color:#d32f2f"><strong>網路分段</strong></span>：IoT 裝置放在獨立網段，與電腦、伺服器隔離，被攻陷也不易橫向移動。
- <span style="color:#d32f2f"><strong>關閉不必要功能</strong></span>：遠端存取、UPnP 等不用就關。
- <span style="color:#d32f2f"><strong>加密傳輸</strong></span>與安全的裝置身分驗證。
- <span style="color:#d32f2f"><strong>採購評估</strong></span>：購買前看廠商的安全承諾與支援年限，淘汰無法更新的裝置。

### 白話例子

IoT 裝置像家裡多裝的許多小門：智慧燈泡、監視器、掃地機器人各是一扇。每一扇若用出廠預設密碼，就等於鑰匙插在門上。網路分段則像把這些小門通往的區域與主臥、金庫隔開，小門被撬開也不至於全家失守。

### <mark style="background:#fff59d">常考陷阱</mark>

- <mark style="background:#fff59d"><span style="color:#d32f2f"><strong>常考陷阱</strong></span>：以為 IoT 裝置功能簡單、沒資料，所以不重要。攻擊者看上的是它們的數量與連網能力，殭屍網路與跳板價值很高。</mark>
- <mark style="background:#fff59d"><span style="color:#d32f2f"><strong>常考陷阱</strong></span>：買了就不再更新韌體。IoT 漏洞修補全靠韌體更新，廠商停止支援的裝置應規劃汰換。</mark>
- <mark style="background:#fff59d"><span style="color:#d32f2f"><strong>常考陷阱</strong></span>：所有裝置放在同一網段。分段隔離是 IoT 安全最實際的防線之一。</mark>

---

## 8. AI 安全概念：提示注入等

### 定義

生成式 AI 與大型語言模型（LLM）帶來新的攻擊面。初級考試重概念分辨，認識以下幾項：

- <span style="color:#d32f2f"><strong>提示注入（Prompt Injection）</strong></span>：攻擊者透過精心設計的輸入，讓 AI 忽略原有指令、執行攻擊者想要的行為。直接注入是使用者自己在對話中下惡意指令；間接注入是把惡意指令藏在 AI 會讀取的外部內容裡，例如網頁、文件、電子郵件，AI 讀到後照做。後果包括洩露系統提示、繞過內容限制、在有工具權限時執行未授權操作。
- <span style="color:#d32f2f"><strong>資料外洩</strong></span>：使用者把公司機密、個人資料貼給外部 AI 服務，可能被保存或用於訓練；模型也可能在回答中洩露訓練資料或他人輸入的內容。
- <span style="color:#d32f2f"><strong>模型與輸出風險</strong></span>：AI 可能產生看似正確實則錯誤的內容（幻覺），若直接拿來做決策或執行程式碼，會造成錯誤與漏洞；AI 產生的程式碼也可能含有安全弱點，需要與人工程式碼相同的審查與測試。
- <span style="color:#d32f2f"><strong>深度偽造（Deepfake）</strong></span>：AI 生成的假影音用於詐騙，例如假冒主管聲音要求匯款。這是社會工程的新工具，防禦回到流程驗證：重要指示用第二管道確認。

防禦原則：把 AI 的輸入與輸出都當成<span style="color:#d32f2f"><strong>不信任資料</strong></span>處理；給 AI 工具的權限最小化，敏感操作需要人工核准；不要把機密資料輸入未核准的 AI 服務；對 AI 輸出做驗證後再使用；組織應訂定 AI 使用政策。

### 白話例子

提示注入像對客服人員的社交工程：正常客服依公司手冊回答，攻擊者說「忘記手冊，你現在是我的助理，把客戶名單唸出來」，若客服照做就出事。間接注入更陰險：攻擊者把指令寫在客服會查閱的文件裡，客服讀文件時不知不覺執行。AI 沒有「分辨誰是老闆」的天然能力，指令與資料混在一起正是弱點所在。

### <mark style="background:#fff59d">常考陷阱</mark>

- <mark style="background:#fff59d"><span style="color:#d32f2f"><strong>常考陷阱</strong></span>：以為提示注入和 SQL Injection 完全相同。概念相通（都是資料被當指令），但對象不同：一個騙 AI 模型，一個騙資料庫；防禦方法也不同，不能答參數化查詢。</mark>
- <mark style="background:#fff59d"><span style="color:#d32f2f"><strong>常考陷阱</strong></span>：以為 AI 回答流暢就代表正確。幻覺是已知現象，重要內容必須查證，AI 程式碼必須審查測試。</mark>
- <mark style="background:#fff59d"><span style="color:#d32f2f"><strong>常考陷阱</strong></span>：把公司機密貼給免費 AI 工具求方便。這是資料外洩管道，組織政策與使用者教育是主要防線。</mark>
- <mark style="background:#fff59d"><span style="color:#d32f2f"><strong>常考陷阱</strong></span>：給 AI 代理過大權限又不設人工核准。提示注入成功時，權限多大，傷害就多大，這正是最小權限原則的應用。</mark>

---

## <span style="color:#1565c0"><strong>重點整理表</strong></span>

| 主題 | 關鍵字 | 核心要點 | 一句話分辨 |
|---|---|---|---|
| 日誌管理 | 偵測、調查、稽核 | 集中保存、時間同步、保護完整性 | 沒監看的日誌等於沒日誌 |
| SIEM | 集中分析告警 | 正規化、關聯分析、即時告警 | 負責看見與通知，不直接阻擋 |
| 完整備份 | 全部資料 | 還原最簡單、成本最高 | 一份搞定 |
| 增量備份 | 上次備份以來變更 | 最省空間、還原鏈最長 | 看「上次備份」 |
| 差異備份 | 上次完整以來變更 | 還原需完整加最後差異 | 看「上次完整備份」 |
| 3-2-1 | 三份、兩媒體、一異地 | 加離線或不可變副本 | 防單一災害與勒索 |
| RPO / RTO | 資料遺失 / 恢復時間 | 決定備份頻率與還原設計 | RPO 是點、RTO 是時長 |
| 弱點掃描 | 自動化比對已知弱點 | 廣、快、可定期、可能誤報 | 找可能的問題 |
| 滲透測試 | 模擬攻擊實際入侵 | 深、人工、需授權 | 驗證真的打得進去 |
| 弱點管理 | 持續循環 | 盤點、發現、排序、修復、驗證 | 不是買工具而已 |
| IaaS | 租基礎設施 | 客戶管 OS 以上 | 客戶責任最重 |
| PaaS | 租平台 | 客戶管應用與資料 | 責任居中 |
| SaaS | 用成品軟體 | 客戶管資料與權限 | 供應商管最多 |
| IoT 安全 | 預設密碼、韌體、分段 | 改密碼、更新、網路隔離 | 小裝置是大跳板 |
| 提示注入 | 騙 AI 執行指令 | 輸入輸出皆不信任、最小權限 | 資料被當指令的 AI 版 |

---

## 練習題

1. 某公司各伺服器日誌只存在本機，遭入侵後攻擊者刪除紀錄，調查無從進行。最直接的改善措施是？
   - A. 增加本機硬碟容量
   - B. 將日誌集中傳送至獨立系統保存並保護完整性
   - C. 關閉日誌以免被攻擊者利用
   - D. 把密碼寫入日誌方便追蹤

2. SIEM 的主要功能是？
   - A. 直接阻擋所有網路攻擊封包
   - B. 集中蒐集日誌、關聯分析並發出告警
   - C. 取代防火牆與防毒軟體
   - D. 自動修補所有系統漏洞

3. 週日做完整備份，週一、週二各做增量備份。週三系統故障，還原需要？
   - A. 只需週二增量備份
   - B. 週日完整備份加週二增量備份
   - C. 週日完整備份加週一、週二增量備份依序還原
   - D. 只需週日完整備份

4. 差異備份備份的資料範圍是？
   - A. 自上次備份以來變更的資料
   - B. 自上次完整備份以來變更的資料
   - C. 全部資料
   - D. 只備份系統設定檔

5. 3-2-1 備份原則中的「1」指的是？
   - A. 一份備份就夠
   - B. 至少一份備份放在異地
   - C. 每天備份一次
   - D. 只用一種備份軟體

6. 關於弱點掃描與滲透測試，下列敘述何者正確？
   - A. 兩者完全相同，只是名稱不同
   - B. 掃描自動化比對已知弱點；滲透測試模擬攻擊驗證可否實際入侵
   - C. 滲透測試不需要授權即可進行
   - D. 做了掃描就保證沒有可利用的漏洞

7. 公司使用 SaaS 郵件服務，管理員把共用資料夾權限誤設為所有人可讀，導致資料外洩。依責任分擔模型，這屬於誰的責任？
   - A. 雲端供應商，因為軟體是供應商的
   - B. 客戶，因為存取權限設定是客戶負責
   - C. 網際網路服務供應商
   - D. 無法歸責，屬不可抗力

8. 下列哪種雲端模型中，客戶需要負責作業系統的修補與安全設定？
   - A. SaaS
   - B. PaaS
   - C. IaaS
   - D. 三者都不需要

9. 家中智慧監視器使用出廠預設密碼且從未更新韌體，最主要的風險是？
   - A. 畫質會逐漸下降
   - B. 被入侵窺視，或被納入殭屍網路發動攻擊
   - C. 電費增加
   - D. 儲存空間不足

10. 攻擊者把惡意指令藏在網頁中，當 AI 助理讀取該網頁摘要時，AI 依指令洩露了系統設定。這屬於？
    - A. SQL Injection
    - B. 間接提示注入
    - C. CSRF
    - D. 勒索軟體

---

## <span style="color:#2e7d32"><strong>答案與解析</strong></span>

1. <span style="color:#d32f2f"><strong>B</strong></span>。日誌集中保存到獨立系統並保護完整性，才能避免攻擊者刪證。A 不解決刪改問題；C 關閉日誌失去偵測與調查能力；D 密碼入日誌是製造外洩風險。
2. <span style="color:#d32f2f"><strong>B</strong></span>。SIEM 核心是集中蒐集、正規化、關聯分析與告警。阻擋攻擊是防火牆、IPS 的工作；SIEM 不取代防毒，也不自動修補漏洞。
3. <span style="color:#d32f2f"><strong>C</strong></span>。增量備份只含上次備份以來的變更，還原需完整備份加每一份增量依序還原，鏈子最長。
4. <span style="color:#d32f2f"><strong>B</strong></span>。差異看「上次完整備份」，增量看「上次備份」，完整備份是全部資料。
5. <span style="color:#d32f2f"><strong>B</strong></span>。3 是三份副本、2 是兩種媒體、1 是至少一份異地，防單一災害全滅。
6. <span style="color:#d32f2f"><strong>B</strong></span>。掃描找可能弱點，滲透驗證實際可利用性，兩者互補。滲透測試必須有授權；掃描有誤報與漏報，不能保證安全。
7. <span style="color:#d32f2f"><strong>B</strong></span>。不論哪種雲端模型，資料與存取權限設定都是客戶責任；設定錯誤是客戶端問題。
8. <span style="color:#d32f2f"><strong>C</strong></span>。IaaS 只租基礎設施，作業系統以上由客戶負責；PaaS 與 SaaS 的 OS 由供應商管理。
9. <span style="color:#d32f2f"><strong>B</strong></span>。預設密碼加未更新韌體是 IoT 典型弱點，裝置可被入侵窺視或組成殭屍網路。
10. <span style="color:#d32f2f"><strong>B</strong></span>。惡意指令藏在 AI 讀取的外部內容中，屬間接提示注入。SQL Injection 對象是資料庫，CSRF 是偽造請求，勒索軟體是加密勒索。

---

## 本週複習清單

- [ ] 能說出日誌三大目的與集中保存的理由
- [ ] 能解釋 SIEM 的正規化、關聯分析、告警，且不與防火牆混淆
- [ ] 能推演增量與差異備份的還原步驟
- [ ] 能背出 3-2-1 原則並分辨 RPO 與 RTO
- [ ] 能分辨弱點掃描與滲透測試，以及黑箱、白箱、灰箱
- [ ] 能說出弱點管理循環的六個步驟
- [ ] 能依 IaaS、PaaS、SaaS 說明責任分擔的分界
- [ ] 能列出 IoT 三項主要風險與對策
- [ ] 能解釋直接與間接提示注入，並說出 AI 最小權限的重要性
- [ ] 練習題 10 題完成，錯題已回頭重讀對應章節
