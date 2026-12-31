# 第 6 週｜技術科：通訊與行動安全、無線安全

> iPAS 資訊安全工程師（初級）讀書講義
> 本週主題：Wi-Fi 加密演進、行動裝置威脅、BYOD、MDM、NFC／行動支付、藍牙安全、電子郵件安全 SPF／DKIM／DMARC

## 學習目標

讀完本週，你應該能夠：

- 說明 Wi-Fi 加密從 WEP、WPA、WPA2 到 WPA3 的演進與各自弱點
- 分辨 Wi-Fi 的個人模式（PSK／SAE）與企業模式（802.1X／EAP、RADIUS）
- 列出行動裝置的主要威脅：遺失竊取、惡意 App、作業系統漏洞、未加密傳輸、側載等
- 解釋 BYOD 的好處、風險與管控原則
- 說明 MDM／UEM／MAM 的功能與差別，及遠端抹除、容器化等做法
- 解釋 NFC 與行動支付的 Tokenization（代碼化）原理，為什麼手機支付比刷實體卡更安全
- 說明藍牙的常見攻擊與安全配對觀念
- 分辨 SPF、DKIM、DMARC 三者各自解決什麼問題，以及它們不能解決什麼

---

## 1. Wi-Fi 加密演進：WEP → WPA → WPA2 → WPA3

### 定義

無線電波沒有牆，任何人在訊號範圍內都收得到，所以 Wi-Fi 必須靠加密與認證保護。演進主線如下：

1. <span style="color:#d32f2f"><strong>WEP（Wired Equivalent Privacy）</strong></span>：最早的標準，使用 RC4 串流加密，靜態金鑰、初始化向量（IV）太短且明文傳送。已被證明可在短時間內破解，<span style="color:#d32f2f"><strong>完全不應再使用</strong></span>。
2. <span style="color:#d32f2f"><strong>WPA（Wi-Fi Protected Access）</strong></span>：WEP 被攻破後的過渡方案，使用 TKIP 改良金鑰管理，仍以 RC4 為基礎。已過時。
3. <span style="color:#d32f2f"><strong>WPA2</strong></span>：改用 AES-CCMP 加密，安全性大幅提升，長年為主流。弱點主要在個人模式的預先共享金鑰（PSK）：密碼太弱可被離線字典攻擊；另曾有 KRACK 類金鑰重裝漏洞，靠更新修補。
4. <span style="color:#d32f2f"><strong>WPA3</strong></span>：現行標準。個人模式改用 SAE（Simultaneous Authentication of Equals）握手，即使密碼被攔截側錄，也難以離線猜測，且提供前向保密；企業模式強化加密強度；另有 Easy Connect 方便無螢幕裝置入網、開放網路的加密（OWE，Opportunistic Wireless Encryption）等改進。

兩種使用模式：

- <span style="color:#d32f2f"><strong>個人模式（Personal）</strong></span>：所有人共用一組密碼（WPA2-PSK／WPA3-SAE），適合家庭與小型辦公室。缺點：密碼外洩要全體更換、無法分辨是誰連入。
- <span style="color:#d32f2f"><strong>企業模式（Enterprise）</strong></span>：採用 802.1X 框架加 EAP 認證，後端接 RADIUS 伺服器，每位使用者（或每台裝置）用自己的帳號或憑證登入，可個別撤銷、可稽核。公司環境應優先採用。

相關名詞：SSID 是網路名稱；隱藏 SSID 只是不廣播名稱，封包裡仍找得到，<span style="color:#d32f2f"><strong>不是安全措施</strong></span>。MAC 位址過濾只允許清單內的裝置連入，但 MAC 可偽造，也只能當輔助。

### 白話例子

WEP 像一把大家都知道齒形的便宜鎖，拿工具幾分鐘就開。WPA2-PSK 像全公司共用一把鑰匙，鑰匙被複製了也不知道是誰。WPA2/WPA3 企業模式像每人一張門禁卡，離職就停卡，還查得到進出紀錄。WPA3-SAE 則讓竊聽者就算錄下你開門的聲音，也猜不出鑰匙長相。

### <mark style="background:#fff59d">常考陷阱</mark>

- <mark style="background:#fff59d"><span style="color:#d32f2f"><strong>常考陷阱</strong></span>：WEP 使用 RC4、WPA 使用 TKIP、WPA2 使用 AES-CCMP、WPA3 個人模式使用 SAE。這組對應幾乎必考，選項常把 TKIP 與 AES 對調。</mark>
- <mark style="background:#fff59d"><span style="color:#d32f2f"><strong>常考陷阱</strong></span>：隱藏 SSID、MAC 過濾、改預設 SSID 都不是真正的加密防護。真正的防護是 WPA2/WPA3 加強密碼或企業認證。題目問「最有效」不要選隱藏 SSID。</mark>
- <mark style="background:#fff59d"><span style="color:#d32f2f"><strong>常考陷阱</strong></span>：企業模式的關鍵字是 802.1X、EAP、RADIUS；個人模式關鍵字是 PSK（WPA2）／SAE（WPA3）。看到「每位員工以個人帳號登入、可個別撤銷」就選企業模式。</mark>
- <mark style="background:#fff59d"><span style="color:#d32f2f"><strong>常考陷阱</strong></span>：開放式公共 Wi-Fi（無密碼）即使有登入頁面（Captive Portal），傳輸仍可能未加密，同網段的人可竊聽。解法是使用 HTTPS 網站、VPN，避免在公共 Wi-Fi 處理敏感交易；假熱點（Evil Twin）會冒用相同 SSID 誘騙連入，屬中間人攻擊。</mark>

## 2. 行動裝置威脅

### 定義

手機同時是電話、錢包、鑰匙與公司信箱，威脅面比桌機更大。常見威脅：

1. <span style="color:#d32f2f"><strong>遺失與竊取</strong></span>：裝置不在手邊，裡面的郵件、照片、公司資料、已登入的帳號全暴露。防禦：螢幕鎖定、生物辨識、全裝置加密、遠端定位與抹除。
2. <span style="color:#d32f2f"><strong>惡意 App</strong></span>：偽裝成正常應用，竊取資料、勒索、監聽。來源多為非官方商店側載（Sideloading）、釣魚連結。防禦：只從官方商店安裝、檢查權限要求、保持系統更新。
3. <span style="color:#d32f2f"><strong>作業系統與 App 漏洞</strong></span>：未更新的舊版本有已知漏洞可被利用。防禦：自動更新、淘汰不再支援更新的裝置。
4. <span style="color:#d32f2f"><strong>不安全的網路傳輸</strong></span>：公共 Wi-Fi 竊聽、App 未用 TLS 傳輸。防禦：HTTPS、VPN、憑證驗證。
5. <span style="color:#d32f2f"><strong>越獄／Root</strong></span>：解除系統限制後，App 沙箱與權限控管被破壞，惡意程式更容易取得高權限。企業通常禁止越獄裝置存取公司資源。
6. <span style="color:#d32f2f"><strong>權限濫用與隱私外洩</strong></span>：App 索取與功能無關的權限（手電筒要讀聯絡人）。防禦：最小權限、定期檢視權限。
7. <span style="color:#d32f2f"><strong>SIM 卡相關攻擊與釣魚</strong></span>：簡訊釣魚（Smishing）、SIM Swap（把你的門號轉到攻擊者的 SIM 卡，攔截簡訊驗證碼）。這也是為什麼簡訊 OTP 安全性弱於驗證器 App 或硬體金鑰。

行動裝置基本防護組合：螢幕鎖＋生物辨識、裝置加密、自動更新、官方商店安裝、遠端抹除、備份、安裝來源控管、不越獄。

### 白話例子

手機掉了不只是少一支電話，而是別人拿到你已登入的信箱、網銀 App、公司通訊軟體。螢幕鎖與加密像把錢包鎖進保險箱，遠端抹除像發現錢包掉了立刻把裡面的卡全部註銷。

### <mark style="background:#fff59d">常考陷阱</mark>

- <mark style="background:#fff59d"><span style="color:#d32f2f"><strong>常考陷阱</strong></span>：生物辨識（指紋、臉部）方便，但通常仍以密碼／PIN 為備援與加密金鑰基礎；裝置重開機後常先要求輸入密碼。生物辨識不是「取代一切」，考試問多因素認證時，生物辨識屬「你是什麼」（Something you are），密碼是「你知道什麼」，手機／金鑰是「你有什麼」。</mark>
- <mark style="background:#fff59d"><span style="color:#d32f2f"><strong>常考陷阱</strong></span>：側載與越獄的風險在於繞過官方審核與沙箱，不是「裝了就一定中毒」，但企業政策通常禁止。題目問 BYOD 風險，越獄裝置無法納管是常見選項。</mark>
- <mark style="background:#fff59d"><span style="color:#d32f2f"><strong>常考陷阱</strong></span>：簡訊 OTP 會被 SIM Swap 與釣魚攔截，安全性低於 TOTP 驗證器 App，更低於 FIDO2／Passkey 這類抗釣魚機制。題目比較認證強度時記住這個排序概念。</mark>
- <mark style="background:#fff59d"><span style="color:#d32f2f"><strong>常考陷阱</strong></span>：全裝置加密保護的是「裝置被拿走、未解鎖」時的資料；裝置已解鎖被使用時，加密不阻止存取。所以螢幕鎖定時間要短、遺失要能遠端抹除，缺一不可。</mark>

## 3. BYOD 與 MDM

### 定義

<span style="color:#d32f2f"><strong>BYOD（Bring Your Own Device，自攜裝置）</strong></span>：員工用自己的手機、筆電處理公事。好處是省採購成本、員工熟悉裝置、生產力高；風險是公司無法完全掌控裝置狀態：系統沒更新、裝了惡意 App、遺失未通報、離職後公司資料還在私人裝置上、個人與公司資料混雜導致隱私與法規問題。

<span style="color:#d32f2f"><strong>MDM（Mobile Device Management，行動裝置管理）</strong></span>：企業用來集中管理行動裝置的平台，可強制政策：密碼複雜度、加密開啟、作業系統最低版本、禁止越獄裝置連入、推送設定與 App、遠端鎖定與抹除、遺失通報處理。進階概念：

- <span style="color:#d32f2f"><strong>UEM（Unified Endpoint Management）</strong></span>：把手機、筆電、桌機等端點統一管理，是 MDM 的擴大版。
- <span style="color:#d32f2f"><strong>MAM（Mobile Application Management）</strong></span>：只管理公司 App 與其中的資料，不整台裝置納管，較適合 BYOD 的隱私平衡。
- <span style="color:#d32f2f"><strong>容器化（Containerization）／工作資料夾（Work Profile）</strong></span>：在裝置上切出公司專區，公司資料與個人資料隔離，離職或遺失時只抹除公司專區，不動個人照片。這是 BYOD 的關鍵做法：<span style="color:#d32f2f"><strong>選擇性抹除（Selective Wipe）</strong></span>。

配套政策：可接受使用政策（AUP）、裝置註冊流程、最低安全要求、遺失通報時限、離職資料回收、公司有權抹除的範圍事先以書面同意。

### 白話例子

BYOD 像員工開自己的車跑業務：省錢方便，但車況、保險、車上文件公司管不到。MDM 像車隊管理系統：檢查車況、規定保養、遺失可定位。容器化像在車上放一個公司專用上鎖文件箱，離職時只收回文件箱，不碰員工私人物品。

### <mark style="background:#fff59d">常考陷阱</mark>

- <mark style="background:#fff59d"><span style="color:#d32f2f"><strong>常考陷阱</strong></span>：MDM 能做的是政策強制、設定推送、遠端抹除、合規檢查；它不能保證員工不拍照螢幕、不口頭洩密，也不能取代使用者教育。題目寫「MDM 可防止所有資料外洩」是錯的。</mark>
- <mark style="background:#fff59d"><span style="color:#d32f2f"><strong>常考陷阱</strong></span>：BYOD 最大的管理難題是隱私與所有權：整台抹除會刪掉員工個人資料，引發爭議，所以要用容器化＋選擇性抹除，並事先取得同意。考題常把「直接整台抹除員工手機」設為錯誤選項。</mark>
- <mark style="background:#fff59d"><span style="color:#d32f2f"><strong>常考陷阱</strong></span>：MDM（管裝置）、MAM（管 App）、UEM（管所有端點）三者範圍不同。題目描述「只管理公司郵件 App，不干涉個人部分」選 MAM／容器化，不要選整機 MDM。</mark>
- <mark style="background:#fff59d"><span style="color:#d32f2f"><strong>常考陷阱</strong></span>：未註冊納管的裝置不應存取公司資源，要結合條件式存取（Conditional Access）：裝置合規＋身分驗證通過才放行。</mark>

## 4. NFC 與行動支付 Tokenization

### 定義

<span style="color:#d32f2f"><strong>NFC（Near Field Communication，近場通訊）</strong></span>：極短距離（約數公分內）的無線通訊，手機感應付款、門禁卡、交通卡都用它。距離短本身降低被遠端攔截的機會，但不代表傳輸內容自動安全，仍需加密與認證。

<span style="color:#d32f2f"><strong>Tokenization（代碼化）</strong></span>：行動支付（如 Apple Pay、Google Pay 類服務）不把真實卡號存在手機裡，也不把真實卡號傳給商家。流程概念：

1. 綁卡時，發卡機構核發一組裝置專屬的代碼（Token／裝置帳號），存在手機的安全元件或安全環境中。
2. 付款時手機送出的是代碼加上一組每次不同的動態驗證資料（一次性密碼學運算結果）。
3. 商家與支付網路把代碼還原對應到真實帳戶完成扣款，商家自始至終沒拿到真實卡號。

好處：商家資料庫外洩，洩漏的只是代碼，無法拿去其他地方盜刷；手機遺失可停用該裝置的代碼，不必換實體卡號；每次交易的動態資料不同，攔截下來也無法重放（Replay）。

搭配驗證：付款前通常需指紋、臉部或密碼解鎖，等於「持有裝置＋生物辨識」雙重確認。

### 白話例子

實體卡付款像把家裡鑰匙交給店員影印，影本流出去誰都能開你家門。Tokenization 像給店員一張一次性兌換券：只能在這家店、用這一次，撿到的人拿去別家店也沒用，你的真鑰匙從未離開口袋。

### <mark style="background:#fff59d">常考陷阱</mark>

- <mark style="background:#fff59d"><span style="color:#d32f2f"><strong>常考陷阱</strong></span>：Tokenization 與加密不同：加密是把資料變亂碼、可還原；代碼化是用無意義的代碼取代真實資料，代碼本身與卡號無數學關係。考題常把兩者混為一談。</mark>
- <mark style="background:#fff59d"><span style="color:#d32f2f"><strong>常考陷阱</strong></span>：NFC 距離短不等於絕對安全，仍可能有竊聽、中繼攻擊（Relay Attack，把訊號即時轉送到遠處）等風險，所以支付還需動態驗證與使用者解鎖確認。</mark>
- <mark style="background:#fff59d"><span style="color:#d32f2f"><strong>常考陷阱</strong></span>：行動支付較安全的原因是「商家拿不到真卡號＋每筆動態資料不同＋需解鎖驗證」，不是因為「手機不會中毒」。手機若越獄或中毒，風險仍上升。</mark>
- <mark style="background:#fff59d"><span style="color:#d32f2f"><strong>常考陷阱</strong></span>：QR Code 支付與 NFC 支付是不同機制；QR Code 可能被偷換成攻擊者的收款碼（靜態碼風險），掃碼前確認商家名稱是基本防禦。</mark>

## 5. 藍牙安全

### 定義

藍牙是短距離無線通訊，用於耳機、鍵盤、穿戴裝置、車載系統。安全演進：舊版配對（PIN 碼、Just Works）較弱；藍牙 4.2 以後引入 LE Secure Connections，使用橢圓曲線 Diffie-Hellman（ECDH）建立金鑰，抗竊聽能力提升；藍牙 5 之後在速度、距離與隱私（隨機位址）上再改進。

常見攻擊與問題：

- <span style="color:#d32f2f"><strong>Bluejacking</strong></span>：傳送未經同意的訊息騷擾，危害較低。
- <span style="color:#d32f2f"><strong>Bluesnarfing</strong></span>：未授權存取裝置資料（聯絡人、訊息），屬資料竊取。
- <span style="color:#d32f2f"><strong>Bluebugging</strong></span>：取得裝置控制權，撥打電話、竊聽等。
- <span style="color:#d32f2f"><strong>竊聽與追蹤</strong></span>：舊版加密弱、裝置位址固定可被追蹤行蹤；新版以隨機位址降低追蹤。
- <span style="color:#d32f2f"><strong>未授權配對</strong></span>：裝置長時間處於可被發現（Discoverable）模式，攻擊者趁機配對。

防禦原則：不用時關閉藍牙或設為不可發現、只與已知裝置配對、配對時確認驗證碼一致、保持韌體更新、公共場所避免接受不明配對請求、遺失裝置要解除配對。

### 白話例子

藍牙像在房間裡小聲講話：距離短，但門沒關好，隔壁還是聽得到。配對驗證碼像雙方先對暗號，確認講話的是對的人再開始聊。

### <mark style="background:#fff59d">常考陷阱</mark>

- <mark style="background:#fff59d"><span style="color:#d32f2f"><strong>常考陷阱</strong></span>：Bluejacking（騷擾訊息）與 Bluesnarfing（竊取資料）危害程度不同，題目問「竊取聯絡人」選 Bluesnarfing，不要被相似名稱騙。</mark>
- <mark style="background:#fff59d"><span style="color:#d32f2f"><strong>常考陷阱</strong></span>：「Just Works」配對不需使用者確認，方便但無法防中間人；需要安全時應使用有驗證碼比對（Numeric Comparison）等需使用者確認的配對方式。</mark>
- <mark style="background:#fff59d"><span style="color:#d32f2f"><strong>常考陷阱</strong></span>：關閉可被發現模式降低被掃描機會，但已配對裝置的連線仍需加密保護；「看不見」不等於「已加密」，與隱藏 SSID 是同類陷阱。</mark>

## 6. 電子郵件安全：SPF、DKIM、DMARC

### 定義

電子郵件協定設計之初沒有驗證寄件者身分，任何人都能偽造寄件地址（Email Spoofing），這是釣魚郵件的根源。三個機制互相搭配：

1. <span style="color:#d32f2f"><strong>SPF（Sender Policy Framework）</strong></span>：網域管理者在 DNS 公布「哪些伺服器有權用我的網域寄信」。收信端檢查寄信伺服器的 IP 是否在名單內。驗證的是「寄信的伺服器有沒有被授權」，不是信件內容，也不是顯示名稱。
2. <span style="color:#d32f2f"><strong>DKIM（DomainKeys Identified Mail）</strong></span>：寄信端用私鑰對郵件（標頭與內文雜湊）簽章，公鑰公布在 DNS。收信端驗證簽章，確認郵件確實來自該網域且途中未被竄改。提供完整性與網域層級的來源驗證。
3. <span style="color:#d32f2f"><strong>DMARC（Domain-based Message Authentication, Reporting and Conformance）</strong></span>：建立在 SPF 與 DKIM 之上，網域管理者在 DNS 公布政策：驗證不過的郵件要放行、隔離（進垃圾郵件）還是拒絕，並要求收信端回報驗證結果。DMARC 還要求「對齊」（Alignment）：SPF 或 DKIM 驗證的網域必須與使用者看到的寄件者網域（From）一致，堵住「驗證過的是別的網域」的漏洞。

三者關係一句話：SPF 查「誰能寄」、DKIM 查「信有沒有被改、是不是該網域簽的」、DMARC 定「不過關怎麼辦、並回報」。

注意：這三者防的是網域偽造，不加密郵件內容。郵件內容加密與端對端簽章是 S/MIME 或 PGP 的範圍；傳輸加密則靠 TLS。

### 白話例子

SPF 像公司公布「只有這幾台傳真機發出的文件算數」；DKIM 像文件上的公司鋼印，收件人可驗真偽且內容被改就對不上；DMARC 像公司事先公告「鋼印對不上的文件請直接銷毀，並把情況回報給我們」。

### <mark style="background:#fff59d">常考陷阱</mark>

- <mark style="background:#fff59d"><span style="color:#d32f2f"><strong>常考陷阱</strong></span>：SPF 驗證的是寄信伺服器 IP 是否授權，不驗證內容完整性；DKIM 才提供簽章與完整性。兩者功能對調是經典錯誤選項。</mark>
- <mark style="background:#fff59d"><span style="color:#d32f2f"><strong>常考陷阱</strong></span>：只做 SPF 或只做 DKIM 都不完整，DMARC 需要 SPF 或 DKIM 至少一項通過「且對齊」才算通過。題目問「防止自家網域被偽造寄釣魚信，應部署什麼政策」選 DMARC（配合 SPF、DKIM）。</mark>
- <mark style="background:#fff59d"><span style="color:#d32f2f"><strong>常考陷阱</strong></span>：SPF／DKIM／DMARC 擋不住「相似網域」釣魚（如把公司網域多加一個字母）與顯示名稱詐騙，也擋不住被盜用的真實帳號寄出的信。使用者教育與多因素認證仍不可少。</mark>
- <mark style="background:#fff59d"><span style="color:#d32f2f"><strong>常考陷阱</strong></span>：DMARC 政策有三種強度：none（只監控回報）、quarantine（隔離）、reject（拒絕）。導入時通常先 none 觀察、再逐步加強到 reject，避免誤擋正常郵件。題目問導入順序就選這個漸進做法。</mark>

---

## <span style="color:#1565c0"><strong>重點整理表</strong></span>

| 主題 | 一句話重點 | 最常考的分辨 |
|---|---|---|
| WEP | RC4、靜態金鑰，已破解禁用 | 與 WPA2 的 AES 不要對調 |
| WPA／TKIP | 過渡方案，已過時 | TKIP 屬 WPA，不是 WPA2 |
| WPA2 | AES-CCMP，長年主流 | PSK 弱密碼可離線猜測 |
| WPA3 | SAE 握手、前向保密 | 個人 SAE vs 企業 802.1X |
| 企業 Wi-Fi | 802.1X＋EAP＋RADIUS，個人帳號 | 可個別撤銷 vs 共用密碼 |
| 隱藏 SSID／MAC 過濾 | 只是遮掩，不是加密 | 問最有效防護不要選它們 |
| 行動威脅 | 遺失、惡意 App、未更新、側載、越獄 | 簡訊 OTP 弱於驗證器與 Passkey |
| BYOD | 省成本但管控難、隱私爭議 | 解法：容器化＋選擇性抹除 |
| MDM／MAM／UEM | 管裝置／管 App／管所有端點 | 只管公司 App 選 MAM |
| NFC 支付 | 短距感應＋代碼化＋動態驗證 | Tokenization 不是加密 |
| 藍牙 | 配對確認、不可發現、更新韌體 | Bluejacking 騷擾 vs Bluesnarfing 竊資 |
| SPF | DNS 公布授權寄信伺服器 | 查伺服器，不查內容 |
| DKIM | 私鑰簽章、公鑰放 DNS | 查完整性與網域來源 |
| DMARC | 政策＋對齊＋回報 | none→quarantine→reject 漸進 |

---

## 練習題

1. 下列 Wi-Fi 安全標準與加密／機制的配對，何者正確？
   A. WEP—AES-CCMP
   B. WPA—TKIP
   C. WPA2—RC4
   D. WPA3 個人模式—WEP 金鑰

2. 公司希望每位員工以個人帳號登入 Wi-Fi，離職時可單獨停用其存取，應採用？
   A. WPA2-PSK 共用密碼
   B. 隱藏 SSID
   C. WPA2/WPA3 企業模式（802.1X＋RADIUS）
   D. MAC 位址過濾

3. 下列何者「不是」有效的 Wi-Fi 安全措施？
   A. 使用 WPA3 並設定強密碼
   B. 隱藏 SSID 後即視為已加密
   C. 企業模式搭配憑證認證
   D. 定期更新無線基地台韌體

4. 員工手機遺失，下列哪一項防護最能直接避免公司資料被讀取？
   A. 手機外觀貼膜
   B. 螢幕鎖定＋全裝置加密＋遠端抹除
   C. 關閉藍牙
   D. 使用公共 Wi-Fi

5. 關於 BYOD 與 MDM，下列敘述何者正確？
   A. BYOD 完全沒有資安風險
   B. MDM 可強制密碼政策、檢查合規並遠端抹除
   C. 員工離職時應直接整台抹除其私人手機且無需同意
   D. MDM 能防止員工用眼睛看螢幕洩密

6. 只想管理公司郵件 App 與其資料、不干涉員工個人部分，最適合？
   A. MAM／容器化（工作資料夾）
   B. 整機 MDM 全面接管
   C. 要求員工交出手機密碼
   D. 禁止所有人使用手機

7. 行動支付的 Tokenization 主要作用是？
   A. 把真實卡號加密後存在商家資料庫
   B. 以裝置專屬代碼取代真實卡號，商家拿不到真卡號
   C. 讓付款不需任何驗證
   D. 把卡號印在 QR Code 上

8. 攻擊者未經授權透過藍牙竊取手機聯絡人資料，稱為？
   A. Bluejacking
   B. Bluesnarfing
   C. Phishing
   D. SQL Injection

9. 下列關於 SPF 與 DKIM 的敘述，何者正確？
   A. SPF 用私鑰簽章郵件內容
   B. DKIM 在 DNS 公布授權寄信伺服器 IP 名單
   C. SPF 檢查寄信伺服器是否被網域授權，DKIM 以簽章驗證來源與完整性
   D. 兩者都能加密郵件內容

10. 公司已設定 SPF 與 DKIM，想進一步要求收信端拒絕偽造自家網域的郵件並回報結果，應部署？
    A. DMARC 並將政策設為 reject（漸進導入）
    B. 隱藏 SSID
    C. NAT
    D. WEP

---

## <span style="color:#2e7d32"><strong>答案與解析</strong></span>

1. <span style="color:#d32f2f"><strong>B</strong></span>。WPA 使用 TKIP；WEP 用 RC4、WPA2 用 AES-CCMP、WPA3 個人模式用 SAE。
2. <span style="color:#d32f2f"><strong>C</strong></span>。企業模式以 802.1X／EAP 搭配 RADIUS 做個人認證，可個別撤銷與稽核；共用密碼做不到。
3. <span style="color:#d32f2f"><strong>B</strong></span>。隱藏 SSID 只是不廣播名稱，封包中仍可發現，不等於加密。
4. <span style="color:#d32f2f"><strong>B</strong></span>。螢幕鎖、裝置加密與遠端抹除是遺失防護的核心組合。
5. <span style="color:#d32f2f"><strong>B</strong></span>。MDM 可強制政策、合規檢查與遠端抹除；BYOD 有風險，整台抹除私人裝置需事先同意且應以選擇性抹除為原則，MDM 也防不了人為洩密。
6. <span style="color:#d32f2f"><strong>A</strong></span>。MAM 與容器化只管公司 App 與資料區，兼顧 BYOD 隱私。
7. <span style="color:#d32f2f"><strong>B</strong></span>。代碼化讓商家只拿到裝置代碼與動態驗證資料，真實卡號不外流；付款仍需解鎖驗證。
8. <span style="color:#d32f2f"><strong>B</strong></span>。Bluesnarfing 是未授權竊取資料；Bluejacking 只是傳送騷擾訊息。
9. <span style="color:#d32f2f"><strong>C</strong></span>。SPF 查授權伺服器，DKIM 查簽章與完整性；兩者都不加密內容，內容加密屬 S/MIME／PGP。
10. <span style="color:#d32f2f"><strong>A</strong></span>。DMARC 在 SPF／DKIM 基礎上定義處置政策與回報，導入時由 none 漸進到 quarantine、reject。

---

## 本週複習清單

- [ ] 能默寫 WEP／WPA／WPA2／WPA3 的加密機制與弱點
- [ ] 能分辨 Wi-Fi 個人模式與企業模式的關鍵字（PSK、SAE、802.1X、RADIUS）
- [ ] 能說出隱藏 SSID、MAC 過濾為何不是真正防護
- [ ] 能列出行動裝置主要威脅與對應防護組合
- [ ] 能比較簡訊 OTP、驗證器 App、Passkey 的安全性概念
- [ ] 能說明 BYOD 的好處、風險與容器化＋選擇性抹除
- [ ] 能分辨 MDM、MAM、UEM 的管理範圍
- [ ] 能解釋 NFC 支付的 Tokenization 流程與它和加密的差別
- [ ] 能分辨 Bluejacking 與 Bluesnarfing，說出藍牙防禦原則
- [ ] 能一句話分辨 SPF、DKIM、DMARC，並知道它們不加密內容
- [ ] 練習題錯題已重看對應章節，陷阱點已做記號
