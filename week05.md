# 第 5 週｜技術科：網路安全

> iPAS 資訊安全工程師（初級）讀書講義
> 本週主題：TCP/IP 與 OSI 對照、常見埠號、防火牆、IDS/IPS、VPN、NAT、DMZ、常見網路攻擊

## 學習目標

讀完本週，你應該能夠：

- 說出 OSI 七層與 TCP/IP 四層（或五層）的對應關係，並判斷某個協定、設備、攻擊屬於哪一層
- 背出常見服務的埠號與傳輸協定（TCP/UDP），並分辨明文與加密版本
- 區分封包過濾、狀態檢測、應用層閘道／代理、次世代防火牆（NGFW）、WAF 的差別
- 說明 IDS 與 IPS 的差別，以及特徵比對與異常偵測兩種偵測方式的優缺點
- 解釋 VPN 的目的與常見類型（IPsec、SSL/TLS VPN、Site-to-Site 與 Remote Access）
- 解釋 NAT 的作用、類型與它「不是」資安防護的原因
- 畫出 DMZ 的基本架構，說明哪些伺服器該放 DMZ、哪些不該
- 分辨 DDoS、ARP Spoofing、DNS 攻擊、中間人攻擊（MitM）的原理與防禦方式

---

## 1. OSI 七層與 TCP/IP 對照

### 定義

OSI 模型是 ISO 制定的「觀念模型」，把網路通訊拆成七層，每層只跟上下層溝通，方便設計與除錯。TCP/IP 模型是網際網路實際使用的模型，層數較少。考試幾乎必考對照與「某協定在哪一層」。

OSI 由下而上：

1. <span style="color:#d32f2f"><strong>實體層（Physical）</strong></span>：傳輸原始位元，管電纜、訊號、集線器（Hub）、中繼器。
2. <span style="color:#d32f2f"><strong>資料連結層（Data Link）</strong></span>：在同一網段內用 MAC 位址傳訊框（Frame），交換器（Switch）、ARP 在這一層運作。
3. <span style="color:#d32f2f"><strong>網路層（Network）</strong></span>：用 IP 位址跨網段路由，路由器、IP、ICMP 在這一層。
4. <span style="color:#d32f2f"><strong>傳輸層（Transport）</strong></span>：端到端傳輸，TCP、UDP、埠號（Port）在這一層。
5. <span style="color:#d32f2f"><strong>會議層（Session）</strong></span>：建立、管理、結束連線對話。
6. <span style="color:#d32f2f"><strong>表現層（Presentation）</strong></span>：資料格式轉換、編碼、加密解密（觀念上）。
7. <span style="color:#d32f2f"><strong>應用層（Application）</strong></span>：使用者直接面對的協定，如 HTTP、FTP、DNS、SMTP。

TCP/IP 常見講法是四層：網路介面層（對應 OSI 實體＋資料連結）、網際網路層（對應網路層）、傳輸層（對應傳輸層）、應用層（對應 OSI 會議＋表現＋應用）。有些教材用五層，把實體與資料連結拆開，觀念相同，考試看到五層不要慌，重點是對應關係。

### 白話例子

寄包裹：實體層是馬路與貨車，資料連結層是「這一條街內送到哪一戶」（MAC），網路層是「跨城市的路線規劃」（IP 路由），傳輸層是「確保包裹完整送達、遺失重寄」（TCP）或「丟出去就不管」（UDP），應用層是你寫的信件內容格式（HTTP）。

封裝（Encapsulation）是往下層走時逐層加標頭：應用層資料 → 加 TCP 標頭變區段（Segment）→ 加 IP 標頭變封包（Packet）→ 加 MAC 標頭變訊框（Frame）→ 變位元送出。接收端反過來拆。

### <mark style="background:#fff59d">常考陷阱</mark>

- <mark style="background:#fff59d"><span style="color:#d32f2f"><strong>常考陷阱</strong></span>：交換器是第二層（依 MAC 轉送）、路由器是第三層（依 IP 路由）、Hub 是第一層（全部廣播）。但「第三層交換器」兼具路由功能，題目若寫 L3 Switch，要選具備網路層功能。</mark>
- <mark style="background:#fff59d"><span style="color:#d32f2f"><strong>常考陷阱</strong></span>：ARP 雖然處理 IP 與 MAC 的對應，考試多歸在資料連結層（或介於第二、三層之間）；ICMP 是網路層，不是傳輸層，Ping 用的就是 ICMP。</mark>
- <mark style="background:#fff59d"><span style="color:#d32f2f"><strong>常考陷阱</strong></span>：TCP 是連線導向、可靠、保證順序；UDP 是非連線、不保證送達，但速度快、標頭小。DNS 查詢、影音串流、VoIP 常用 UDP；網頁、檔案傳輸、郵件常用 TCP。說「UDP 比 TCP 安全」是錯的，兩者本身都不加密。</mark>
- <mark style="background:#fff59d"><span style="color:#d32f2f"><strong>常考陷阱</strong></span>：加密在 OSI 觀念上屬表現層，但 TLS 實際運作在傳輸與應用之間，考試若問 HTTPS 的加密層，常見答案是傳輸層／表現層，依選項判斷，不要死背單一答案，先看其他選項是否更離譜。</mark>

## 2. 常見埠號

### 定義

埠號是傳輸層用來區分同一台主機上不同服務的編號，範圍 0–65535。0–1023 為知名埠（Well-known Ports），1024–49151 為註冊埠，49152 之後為動態／私有埠，客戶端連出時多使用動態埠。

必背清單（服務／埠／協定／是否加密）：

- FTP：21（控制）、20（主動模式資料），TCP，明文
- SSH：22，TCP，加密（取代 Telnet）
- Telnet：23，TCP，明文（不安全）
- SMTP：25，TCP，寄信（伺服器間轉送）；提交郵件常用 587
- DNS：53，UDP 為主、TCP 為輔（區域傳送、大回應）
- DHCP：67（伺服器）／68（客戶端），UDP
- TFTP：69，UDP，明文、無認證
- HTTP：80，TCP，明文
- POP3：110，TCP，明文收信；POP3S：995，加密
- IMAP：143，TCP，明文收信；IMAPS：993，加密
- SNMP：161（查詢）／162（Trap），UDP；舊版社群字串明文
- LDAP：389，TCP；LDAPS：636，加密
- HTTPS：443，TCP，加密
- SMB：445，TCP（檔案分享，勒索軟體常利用）
- RDP：3389，TCP，遠端桌面

### 白話例子

IP 位址像大樓地址，埠號像房間號碼。同一個 IP 上，80 房間是網站、22 房間是遠端登入。防火牆封鎖埠，等於把某個房間的門鎖起來。

### <mark style="background:#fff59d">常考陷阱</mark>

- <mark style="background:#fff59d"><span style="color:#d32f2f"><strong>常考陷阱</strong></span>：DNS 不是只有 UDP。查詢多用 UDP，但區域傳送（Zone Transfer）與回應過大時改用 TCP 53。題目寫「DNS 只用 UDP」就是錯的。</mark>
- <mark style="background:#fff59d"><span style="color:#d32f2f"><strong>常考陷阱</strong></span>：明文與加密成對考：Telnet 23 vs SSH 22、HTTP 80 vs HTTPS 443、FTP 21 vs SFTP（走 SSH 22）／FTPS（FTP over TLS）。注意 SFTP 與 FTPS 不同：SFTP 是 SSH 的子協定，FTPS 是 FTP 加 TLS。</mark>
- <mark style="background:#fff59d"><span style="color:#d32f2f"><strong>常考陷阱</strong></span>：SMTP 25 是寄信／轉送，POP3／IMAP 是收信。IMAP 郵件留在伺服器、多裝置同步；POP3 傳統上下載到本機。題目問「多裝置同步」選 IMAP。</mark>
- <mark style="background:#fff59d"><span style="color:#d32f2f"><strong>常考陷阱</strong></span>：埠號改掉（例如把 SSH 改到 2222）只能減少自動化掃描噪音，不等於安全，叫「以隱匿求安全」不可靠，仍需強認證與更新。</mark>

## 3. 防火牆類型

### 定義

防火牆是依規則允許或阻擋網路流量的控制點，核心原則是「預設拒絕、僅允許必要」（Default Deny）。依檢測深度可分：

1. <span style="color:#d32f2f"><strong>封包過濾（Packet Filtering）</strong></span>：只看標頭的來源／目的 IP、埠、協定。快、便宜，但不懂連線狀態，容易被偽造封包繞過。
2. <span style="color:#d32f2f"><strong>狀態檢測（Stateful Inspection）</strong></span>：記錄連線狀態表，知道哪個回應封包屬於已建立的連線，只放行合法回應。現代防火牆的基本能力。
3. <span style="color:#d32f2f"><strong>應用層閘道／代理（Application Gateway / Proxy）</strong></span>：在應用層理解協定內容，例如只允許 HTTP GET、阻擋特定指令。檢測最深，但效能較差、需為每種協定寫代理。
4. <span style="color:#d32f2f"><strong>次世代防火牆（NGFW）</strong></span>：整合狀態檢測、深層封包檢測（DPI）、入侵防禦、應用程式識別、使用者身分識別、威脅情資等。
5. <span style="color:#d32f2f"><strong>WAF（Web Application Firewall）</strong></span>：專門保護網站應用，阻擋 SQL Injection、XSS 等應用層攻擊，通常放在網站前方，屬於第七層防護。

另有主機型防火牆（裝在單一主機上，如作業系統內建）與網路型防火牆（保護整個網段）之分。

### 白話例子

封包過濾像門口警衛只看信封地址；狀態檢測像警衛記得「這是剛才寄出去那封信的回信」；代理像祕書把信拆開看內容再決定要不要送進去；WAF 像專門檢查送進網站的表單有沒有藏惡意指令。

### <mark style="background:#fff59d">常考陷阱</mark>

- <mark style="background:#fff59d"><span style="color:#d32f2f"><strong>常考陷阱</strong></span>：防火牆不能擋所有攻擊。它擋不住已允許埠（如 443）裡夾帶的應用層攻擊、內部人員濫用、加密流量裡的惡意內容（除非做 TLS 檢測）、以及社交工程。題目寫「裝防火牆就安全」一定錯。</mark>
- <mark style="background:#fff59d"><span style="color:#d32f2f"><strong>常考陷阱</strong></span>：WAF 與一般防火牆不同：一般防火牆看 IP／埠，WAF 看 HTTP 內容。SQL Injection 要靠 WAF 與程式參數化查詢，封埠沒用，因為網站本來就要開 443。</mark>
- <mark style="background:#fff59d"><span style="color:#d32f2f"><strong>常考陷阱</strong></span>：規則順序很重要，多數防火牆由上而下比對、符合第一條就執行，所以允許規則與拒絕規則的先後會改變結果。最後應有一條隱含的全部拒絕。</mark>
- <mark style="background:#fff59d"><span style="color:#d32f2f"><strong>常考陷阱</strong></span>：出口過濾（Egress Filtering）常被忽略：限制內部主機只能連出必要服務，可降低惡意程式回連（C2）與資料外洩的機會。</mark>

## 4. IDS 與 IPS

### 定義

IDS（Intrusion Detection System，入侵偵測系統）負責「發現並告警」；IPS（Intrusion Prevention System，入侵防禦系統）負責「發現並阻擋」。關鍵差別在部署位置與是否能即時攔截：

- IDS 多以旁路（Out-of-band）部署，透過交換器鏡像埠（SPAN／Mirror Port）複製一份流量來分析，不影響原流量，故障不中斷網路，但只能事後告警。
- IPS 以串接（Inline）部署，流量必須穿過它，發現攻擊可直接丟棄封包；但它若故障或誤判，可能中斷正常服務，效能與可用性風險較高。

偵測方式兩大類：

- <span style="color:#d32f2f"><strong>特徵比對（Signature-based）</strong></span>：比對已知攻擊特徵。準確、誤報低，但擋不住未知攻擊（零日攻擊），需持續更新特徵庫。
- <span style="color:#d32f2f"><strong>異常偵測（Anomaly-based）</strong></span>：建立正常行為基準，偏離基準就告警。能發現未知攻擊，但誤報率較高，需調校。

依監控對象又分網路型（NIDS／NIPS，看網段流量）與主機型（HIDS／HIPS，看單機的檔案、登錄、程序行為）。

### 白話例子

IDS 像監視器：拍到小偷、發出警報，但人已經進來了。IPS 像自動門禁：辨識出小偷就當場把門鎖上，但若把員工誤認成小偷，大家就進不來了。

### <mark style="background:#fff59d">常考陷阱</mark>

- <mark style="background:#fff59d"><span style="color:#d32f2f"><strong>常考陷阱</strong></span>：IDS 不能阻擋攻擊，只能偵測告警；要即時阻擋選 IPS。題目問「自動阻斷」不要選 IDS。</mark>
- <mark style="background:#fff59d"><span style="color:#d32f2f"><strong>常考陷阱</strong></span>：特徵比對對未知攻擊無效、異常偵測誤報高，這組優缺點幾乎必考，選項常把兩者講反。</mark>
- <mark style="background:#fff59d"><span style="color:#d32f2f"><strong>常考陷阱</strong></span>：加密流量（如 HTTPS）若未解密，IDS／IPS 只能看到標頭與中繼資料，看不到內容，偵測能力受限。</mark>
- <mark style="background:#fff59d"><span style="color:#d32f2f"><strong>常考陷阱</strong></span>：誤報（False Positive，把正常當攻擊）與漏報（False Negative，把攻擊當正常）要分清：異常偵測常見問題是誤報多；特徵比對面對新攻擊是漏報。</mark>

## 5. VPN

### 定義

VPN（Virtual Private Network，虛擬私人網路）在不安全的公共網路上建立加密隧道，讓遠端使用者或分公司能安全存取內部資源，兼顧機密性與完整性，常結合身分認證。

常見類型：

- <span style="color:#d32f2f"><strong>Remote Access VPN</strong></span>：個人從外面連回公司，適合遠距工作。
- <span style="color:#d32f2f"><strong>Site-to-Site VPN</strong></span>：兩個據點的網路整體互連，如總公司與分公司。
- <span style="color:#d32f2f"><strong>IPsec VPN</strong></span>：在網路層（第三層）運作，含 AH（驗證、完整性，不加密）與 ESP（加密加驗證）兩種協定，以及 IKE 負責金鑰交換。常用於 Site-to-Site。
- <span style="color:#d32f2f"><strong>SSL/TLS VPN</strong></span>：在傳輸／應用層運作，透過瀏覽器或輕量客戶端連線，部署方便，常用於 Remote Access。

隧道模式（Tunnel Mode）把整個原始封包包起來再加新標頭，隱藏內部 IP；傳輸模式（Transport Mode）只保護資料部分，原始 IP 標頭保留，多用於主機對主機。

### 白話例子

不用 VPN 時，資料像明信片，沿途的人都看得到。用 VPN 等於把明信片裝進上鎖的信封，經由專屬通道送到公司，途中只能看到信封外面的地址。

### <mark style="background:#fff59d">常考陷阱</mark>

- <mark style="background:#fff59d"><span style="color:#d32f2f"><strong>常考陷阱</strong></span>：AH 不提供加密，只提供完整性與來源驗證；要機密性必須用 ESP。題目問「IPsec 哪個協定負責加密」選 ESP。</mark>
- <mark style="background:#fff59d"><span style="color:#d32f2f"><strong>常考陷阱</strong></span>：VPN 保護的是「傳輸途中」，不保證連進來的電腦本身乾淨。員工電腦中毒後連 VPN，惡意程式等於進了內網，所以要配合端點防護、多因素認證、最小權限。</mark>
- <mark style="background:#fff59d"><span style="color:#d32f2f"><strong>常考陷阱</strong></span>：免費 VPN 服務不等於安全：你的流量改經由該業者，業者若記錄或販售資料，風險只是換了對象。公司 VPN 與消費型「翻牆」VPN 目的不同，考試問企業遠端存取選前者概念。</mark>
- <mark style="background:#fff59d"><span style="color:#d32f2f"><strong>常考陷阱</strong></span>：分割隧道（Split Tunnel）只讓公司流量走 VPN、一般上網直連，省頻寬但增加暴露面；全隧道（Full Tunnel）全部流量走 VPN，控管較嚴。資安要求高時傾向全隧道。</mark>

## 6. NAT

### 定義

NAT（Network Address Translation，網路位址轉換）把私有 IP（如 192.168.x.x、10.x.x.x、172.16–31.x.x）轉換成公開 IP，讓多台內部裝置共用一個公開 IP 上網，緩解 IPv4 位址不足。

- <span style="color:#d32f2f"><strong>靜態 NAT</strong></span>：一對一固定對應，常用於對外伺服器。
- <span style="color:#d32f2f"><strong>動態 NAT</strong></span>：從公開 IP 池中動態分配一對一。
- <span style="color:#d32f2f"><strong>PAT／NAPT（埠位址轉換，俗稱 NAT Overload）</strong></span>：多對一，靠不同埠號區分連線，家庭與公司路由器最常見。

### 白話例子

公司總機：外面只知道總機號碼，內部分機號碼不對外。回電時總機依紀錄轉給正確分機。PAT 就是總機加分機的對照表。

### <mark style="background:#fff59d">常考陷阱</mark>

- <mark style="background:#fff59d"><span style="color:#d32f2f"><strong>常考陷阱</strong></span>：NAT 不是防火牆、不是資安防護。它只是位址轉換，順帶讓外部無法直接連入未對應的內部主機，但不能檢測惡意內容，也擋不住內部主動連出的惡意流量。考試最愛考這點。</mark>
- <mark style="background:#fff59d"><span style="color:#d32f2f"><strong>常考陷阱</strong></span>：私有 IP 不能直接在網際網路上路由；看到 192.168、10 開頭、172.16–31，要判斷為私有位址。172.32 之後就不是私有範圍，選項常在這裡動手腳。</mark>
- <mark style="background:#fff59d"><span style="color:#d32f2f"><strong>常考陷阱</strong></span>：NAT 會破壞端到端原則，讓某些協定（如舊式 FTP、VoIP、IPsec 的 AH）需要額外處理，因為它改了標頭內容。AH 與 NAT 不相容就是經典例子，因為 AH 驗證的範圍包含 IP 標頭。</mark>

## 7. DMZ

### 定義

DMZ（Demilitarized Zone，非軍事區／隔離區）是介於網際網路與內部網路之間的緩衝網段。對外提供服務的伺服器（網站、郵件、DNS、FTP、反向代理）放在 DMZ；即使被攻陷，攻擊者也還隔著一層防火牆，無法直接進入內部網路。

典型架構：網際網路 → 外層防火牆 → DMZ → 內層防火牆 → 內部網路（資料庫、檔案伺服器、員工電腦）。可以用兩台防火牆，也可以用一台三介面防火牆（外部、DMZ、內部三個介面）達成。

原則：DMZ 主機只能被外部存取必要服務；DMZ 主機主動連入內部應嚴格限制（例如網站伺服器只能連資料庫的特定埠）；資料庫原則上放內部，不直接放 DMZ 對外。

### 白話例子

銀行大廳與金庫：大廳（DMZ）開放民眾進來辦事，金庫（內網）在後面還有一道門。歹徒闖進大廳，不等於拿到金庫裡的錢。

### <mark style="background:#fff59d">常考陷阱</mark>

- <mark style="background:#fff59d"><span style="color:#d32f2f"><strong>常考陷阱</strong></span>：資料庫、網域控制站、員工檔案伺服器不該放 DMZ 對外；放 DMZ 的是「需要被外部存取」的公開服務。題目問「哪台不適合放 DMZ」通常選資料庫或內部系統。</mark>
- <mark style="background:#fff59d"><span style="color:#d32f2f"><strong>常考陷阱</strong></span>：DMZ 不是把伺服器「完全暴露」就好，DMZ 前後仍要有防火牆規則，只開必要埠。把主機設成家用路由器裡的「DMZ Host」（全部埠轉送）是另一回事，資安上不建議，考試概念以企業隔離網段為準。</mark>
- <mark style="background:#fff59d"><span style="color:#d32f2f"><strong>常考陷阱</strong></span>：DMZ 降低的是「攻陷公開伺服器後橫向進入內網」的風險，不能防止公開伺服器本身被攻陷，所以 DMZ 主機仍要更新、強化、監控。</mark>

## 8. 常見網路攻擊

### 8.1 DDoS（分散式阻斷服務）

<span style="color:#d32f2f"><strong>定義</strong></span>：攻擊者控制大量裝置（殭屍網路 Botnet）同時向目標發送海量請求或流量，耗盡頻寬、連線數或運算資源，讓正常使用者無法使用。單一來源叫 DoS，多來源分散叫 DDoS。依手法分容量型（灌爆頻寬）、協定型（耗盡連線狀態，如 SYN Flood）、應用層型（大量看似正常的 HTTP 請求耗盡伺服器）。

<span style="color:#d32f2f"><strong>白話例子</strong></span>：一群人同時堵住店門口假裝要買東西，真正的客人進不來。店沒被偷，但生意做不成，屬於可用性（Availability）受損。

<span style="color:#d32f2f"><strong>防禦</strong></span>：流量清洗服務／CDN 分散、速率限制、SYN Cookie、擴充頻寬與負載平衡、異常流量偵測。

<mark style="background:#fff59d">常考陷阱：DDoS 傷害的是可用性，不是機密性；它通常不竊取資料。SYN Flood 利用 TCP 三方交握未完成連線占住資源，屬於協定型。放大攻擊（Amplification）利用 DNS／NTP 等服務把小請求放大成大回應，並偽造來源 IP 指向受害者。</mark>

### 8.2 ARP Spoofing（ARP 欺騙）

<span style="color:#d32f2f"><strong>定義</strong></span>：ARP 負責把 IP 對應到 MAC，但協定本身沒有認證。攻擊者在同一網段發送偽造的 ARP 回應，宣稱「閘道器的 IP 是我的 MAC」，讓受害者把流量先送到攻擊者主機，攻擊者再轉送出去，藉此竊聽或竄改，成為中間人。

<span style="color:#d32f2f"><strong>白話例子</strong></span>：在大樓裡假裝自己是總機，貼公告說總機號碼改成我的分機，大家的電話就先打到我這裡。

<span style="color:#d32f2f"><strong>防禦</strong></span>：交換器啟用 Dynamic ARP Inspection（DAI）、DHCP Snooping、靜態 ARP 綁定（規模小才可行）、使用加密協定（HTTPS、SSH）讓竊聽也看不懂。

<mark style="background:#fff59d">常考陷阱：ARP Spoofing 只能在同一區域網路／廣播網段內進行，跨網際網路做不到。題目若描述「在同網段偽造 MAC 對應」就是它；防禦選項中 DAI 是正解。</mark>

### 8.3 DNS 攻擊

<span style="color:#d32f2f"><strong>定義</strong></span>：DNS 把網域名稱翻成 IP。常見攻擊：

- <span style="color:#d32f2f"><strong>DNS Spoofing／Cache Poisoning（快取毒化）</strong></span>：把錯誤的對應塞進 DNS 快取，讓使用者被導到假網站，即使網址打對也中招。
- <span style="color:#d32f2f"><strong>DNS 劫持（Hijacking）</strong></span>：竄改 DNS 設定或攔截查詢，導向攻擊者控制的伺服器。
- <span style="color:#d32f2f"><strong>DNS Tunneling</strong></span>：把資料藏在 DNS 查詢裡外洩或做惡意程式回連，因為 DNS 流量常被放行。
- <span style="color:#d32f2f"><strong>DNS 放大攻擊</strong></span>：見 DDoS。

<span style="color:#d32f2f"><strong>白話例子</strong></span>：電話簿被偷改：你查「銀行」查到的號碼是詐騙集團的，你還以為自己打對了。

<span style="color:#d32f2f"><strong>防禦</strong></span>：DNSSEC（驗證回應真偽與完整性）、DoH／DoT（加密查詢過程）、監控異常 DNS 查詢、限制區域傳送。

<mark style="background:#fff59d">常考陷阱：DNSSEC 提供的是驗證與完整性，不是加密查詢內容；加密查詢是 DoH（DNS over HTTPS）／DoT（DNS over TLS）。兩者功能常被故意混淆。另，DNS 查詢走 UDP 53，所以偽造回應相對容易，這是快取毒化的背景。</mark>

### 8.4 中間人攻擊（MitM）

<span style="color:#d32f2f"><strong>定義</strong></span>：攻擊者暗中插入通訊雙方之間，雙方都以為在跟對方說話，實際上流量經過攻擊者，可竊聽、竄改、冒充。常見手法：ARP Spoofing、假 Wi-Fi 熱點（Evil Twin，下週會談）、DNS 欺騙、SSL Stripping（把 HTTPS 降級成 HTTP）。

<span style="color:#d32f2f"><strong>白話例子</strong></span>：你以為在跟朋友講電話，其實中間有人接聽、轉述，還能偷改內容。

<span style="color:#d32f2f"><strong>防禦</strong></span>：全程加密加身分驗證：HTTPS 憑證驗證、HSTS（強制 HTTPS）、SSH 主機金鑰確認、VPN、憑證綁定（Certificate Pinning）。使用者看到憑證警告不要隨意按繼續。

<mark style="background:#fff59d">常考陷阱：單純加密不夠，還要驗證對方身分。沒有憑證驗證的加密，攻擊者可以跟你建立一條加密連線、再跟真正的伺服器建立另一條，照樣當中間人。這是「加密 ≠ 認證」的經典考點。SSL Stripping 的防禦是 HSTS。</mark>

---

## <span style="color:#1565c0"><strong>重點整理表</strong></span>

| 主題 | 一句話重點 | 最常考的分辨 |
|---|---|---|
| OSI／TCP/IP | OSI 七層觀念模型，TCP/IP 是實際使用模型 | Switch 第二層、Router 第三層、Hub 第一層 |
| 埠號 | 服務的身分證，知名埠 0–1023 | 明文 vs 加密成對：23/22、80/443、21 vs SFTP |
| 封包過濾 | 只看標頭，快但不懂狀態 | 與狀態檢測差在連線狀態表 |
| 狀態檢測 | 記住連線，只放行合法回應 | 現代防火牆基本能力 |
| 代理／NGFW／WAF | 檢測深度遞增；WAF 專守網站 | SQL Injection 靠 WAF＋參數化查詢 |
| IDS vs IPS | IDS 告警、IPS 阻擋 | IDS 旁路、IPS 串接；IPS 有誤擋風險 |
| 特徵 vs 異常 | 特徵準但怕未知，異常能抓未知但誤報高 | 優缺點不要選反 |
| VPN | 公共網路上的加密隧道 | AH 不加密、ESP 加密；VPN 不保證端點乾淨 |
| NAT／PAT | 私有 IP 轉公開 IP，多對一靠埠區分 | NAT 不是防火牆、不是資安防護 |
| DMZ | 公開服務放緩衝區，內網再隔一層 | 資料庫不放 DMZ 對外 |
| DDoS | 灌爆資源，傷可用性 | SYN Flood、放大攻擊、殭屍網路 |
| ARP Spoofing | 同網段偽造 IP–MAC 對應 | 防禦：DAI、DHCP Snooping |
| DNS 攻擊 | 毒化快取導向假站、隧道外洩 | DNSSEC 驗證、DoH/DoT 加密，不要混 |
| MitM | 插入雙方之間竊聽竄改 | 加密還要驗證身分；HSTS 防降級 |

---

## 練習題

1. 交換器（Switch）主要依據下列何者轉送資料，屬於 OSI 哪一層？
   A. IP 位址，網路層
   B. MAC 位址，資料連結層
   C. 埠號，傳輸層
   D. 網域名稱，應用層

2. 下列哪一組「服務—埠號—協定」配對正確？
   A. HTTPS—443—UDP
   B. SSH—22—TCP
   C. Telnet—22—TCP
   D. DNS—53—只能使用 TCP

3. 關於 DNS，下列敘述何者正確？
   A. 一般查詢多用 UDP，區域傳送等情況可使用 TCP
   B. DNS 屬於傳輸層協定
   C. DNS 查詢本身預設加密
   D. DNS 埠號為 67

4. 公司網站常遭 SQL Injection 攻擊，在不改程式的前提下，最直接的網路層面防護設備是？
   A. 封包過濾防火牆封鎖 80 埠
   B. NAT
   C. WAF
   D. Hub

5. 關於 IDS 與 IPS，下列何者正確？
   A. IDS 串接在流量路徑上，可即時阻擋
   B. IPS 只能告警，不能阻擋
   C. IDS 多為旁路部署，故障通常不中斷網路
   D. IPS 不會有誤擋正常流量的風險

6. 異常偵測（Anomaly-based）相較於特徵比對，主要優點與缺點是？
   A. 能偵測未知攻擊，但誤報率較高
   B. 只能偵測已知攻擊，但誤報率較高
   C. 能偵測未知攻擊，且幾乎不誤報
   D. 不需要建立行為基準

7. IPsec 中負責提供加密（機密性）的是？
   A. AH
   B. ESP
   C. IKE 本身的標頭
   D. NAT-T

8. 關於 NAT，下列敘述何者正確？
   A. NAT 是一種防火牆，可檢測惡意內容
   B. PAT 可讓多台內部主機共用一個公開 IP
   C. 私有 IP 可直接在網際網路上路由
   D. NAT 能防止內部主機連出惡意網站

9. 下列哪一台伺服器最不適合放在 DMZ 對外提供服務？
   A. 公開網站伺服器
   B. 對外郵件伺服器
   C. 存放客戶個資的資料庫伺服器
   D. 公開 DNS 伺服器

10. 攻擊者在同一網段發送偽造 ARP 回應，把閘道器 IP 對應到自己的 MAC，主要目的是？
    A. 進行 DDoS 放大攻擊
    B. 成為中間人竊聽或竄改流量
    C. 破解 WPA3 密碼
    D. 進行 SQL Injection

---

## <span style="color:#2e7d32"><strong>答案與解析</strong></span>

1. <span style="color:#d32f2f"><strong>B</strong></span>。交換器依 MAC 位址轉送，屬資料連結層（第二層）。依 IP 路由的是路由器（第三層），埠號是傳輸層概念。
2. <span style="color:#d32f2f"><strong>B</strong></span>。SSH 為 TCP 22。HTTPS 是 TCP 443，Telnet 是 23，DNS 查詢多用 UDP、必要時用 TCP。
3. <span style="color:#d32f2f"><strong>A</strong></span>。DNS 屬應用層，埠號 53，預設查詢未加密；67 是 DHCP 伺服器埠。
4. <span style="color:#d32f2f"><strong>C</strong></span>。WAF 檢測 HTTP 內容，可阻擋 SQL Injection 等應用層攻擊。封鎖 80 埠會讓網站無法服務，NAT 不檢測內容。
5. <span style="color:#d32f2f"><strong>C</strong></span>。IDS 旁路偵測告警，故障不影響流量；IPS 串接阻擋，有誤擋與單點故障風險。
6. <span style="color:#d32f2f"><strong>A</strong></span>。異常偵測以行為基準判斷，能發現未知攻擊，但正常行為變化易造成誤報。
7. <span style="color:#d32f2f"><strong>B</strong></span>。ESP 提供加密與驗證；AH 只提供完整性與來源驗證，不加密。
8. <span style="color:#d32f2f"><strong>B</strong></span>。PAT 以埠號區分多台主機共用一個公開 IP。NAT 不是防火牆，私有 IP 不可直接在網際網路路由，也擋不住連出流量。
9. <span style="color:#d32f2f"><strong>C</strong></span>。資料庫含敏感資料，應放內部網路，僅允許 DMZ 的應用伺服器以特定埠存取，不直接對外。
10. <span style="color:#d32f2f"><strong>B</strong></span>。ARP Spoofing 讓受害者流量先經攻擊者，達成中間人竊聽／竄改；防禦可用 Dynamic ARP Inspection 與加密協定。

---

## 本週複習清單

- [ ] 能默寫 OSI 七層並對照 TCP/IP，舉出每層代表協定或設備
- [ ] 能默寫常見埠號表，特別是明文／加密成對服務
- [ ] 能分辨封包過濾、狀態檢測、代理、NGFW、WAF 的檢測深度
- [ ] 能說明 IDS／IPS 的部署方式與風險差異
- [ ] 能比較特徵比對與異常偵測的優缺點、誤報與漏報
- [ ] 能說明 IPsec 的 AH 與 ESP 差別、Site-to-Site 與 Remote Access
- [ ] 能解釋 NAT／PAT 原理，並說出「NAT 不是資安防護」的理由
- [ ] 能畫出 DMZ 架構並判斷伺服器該放哪一區
- [ ] 能分辨 DDoS、ARP Spoofing、DNS 攻擊、MitM 的原理與防禦
- [ ] 練習題錯題已重看對應章節，陷阱點已做記號
