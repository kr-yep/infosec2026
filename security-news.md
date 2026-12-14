# HW1 資安新聞紀錄

題目來源：[2026 Fall 資訊安全實務與應用](https://hackmd.io/@chiounan/infosec2026)的 HW1: Security News。

進度：持續更新，目前 11 則；最近紀錄日期為 2026-12-14。

## 題目與要求

建立個人 HackMD 或 GitHub 頁面，每週至少整理 1 則資安技術或事件報導，簡述內容並保留來源；全學期至少 15 則。以下依每則新聞列出日期、來源、摘要與學習觀察。

[返回作業總覽與繳交方式](README.md)

## 001 Chrome 桌面版更新修補 32 項安全問題

- 新聞發布日期：2026-09-29
- 紀錄日期：2026-10-05
- 作者與發布單位：Srinivas Sista，Google Chrome
- 原始來源：[Stable Channel Update for Desktop](https://chromereleases.googleblog.com/2026/09/stable-channel-update-for-desktop_01807488085.html)

### 新聞摘要

Google 發布 Chrome 桌面穩定版更新，修補 32 項安全問題。其中包括 ANGLE 元件的緩衝區溢位漏洞 CVE-2026-102331，嚴重度列為 Critical；V8 引擎也有多項列為 High 的型別混淆漏洞。

公告列出的版本為 Windows 與 Mac 的 154.0.8037.92/.93，以及 Linux 的 154.0.8037.92，預計在公告後數天至數週內陸續提供更新。部分漏洞細節會在多數使用者完成更新前限制公開。這份公告沒有提到上述漏洞已被用於實際攻擊。

### 學習觀察

瀏覽器幾乎每天都會用到，安全更新也需要持續留意。這次更新一次修補了 32 項問題，保持更新有助於降低已知漏洞帶來的風險。閱讀這類新聞時，也要分清楚漏洞有多嚴重，以及是否已有人利用它攻擊；只看到 Critical 等級，還不能認定已有受害案例。

## 002 Chrome 155 穩定版更新修補 247 項安全問題

- 新聞發布日期：2026-10-06
- 紀錄日期：2026-10-12
- 作者與發布單位：Daniel Yip，Google Chrome
- 原始來源：[Stable Channel Update for Desktop](https://chromereleases.googleblog.com/2026/10/stable-channel-update-for-desktop_086471744.html)

### 新聞摘要

Google 在 10 月 6 日發布 Chrome 桌面穩定版更新，Windows 與 Mac 更新至 155.0.8059.39/.40，Linux 更新至 155.0.8059.39，並表示將於數天至數週內陸續推出。公告列出 247 項安全修補，包括 Chromecast 的使用後釋放漏洞 CVE-2026-106382，以及 Browser 的使用後釋放漏洞 CVE-2026-106197，兩者皆列為 Critical。官方說明，部分漏洞細節會在多數使用者完成更新前維持限制；公告沒有提到這些漏洞已遭實際攻擊利用。

### 學習觀察

大型軟體更新可能一次修補許多不同元件的問題。使用者應留意穩定版更新並盡快安裝；閱讀漏洞公告時，也要區分嚴重度、修補狀態與實際攻擊證據。這則公告提供漏洞嚴重度與更新資訊，但未說明是否已有受害事件。

## 003 Volexity 揭露 Ivanti Connect Secure 零時差攻擊鏈

- 新聞發布日期：2026-10-13
- 紀錄日期：2026-10-19
- 作者與發布單位：Charlie Gardner、Sean Koessel、Steven Adair 與 Volexity Volcano Team，Volexity
- 原始來源：[A Series of Unauthenticated Events: Chained Exploitation of Ivanti Connect Secure Zero-Days](https://www.volexity.com/blog/2026/10/13/a-series-of-unauthenticated-events-chained-exploitation-of-ivanti-connect-secure-zero-days/)

### 新聞摘要

Volexity 表示，攻擊者在 10 月初利用一組漏洞入侵 Ivanti Connect Secure VPN 設備；調查確認，受害設備當時已更新至 22.8R2.4。攻擊鏈結合認證繞過、遠端程式碼執行與另一項權限提升漏洞，取得未經認證的 root 權限；其中認證繞過與遠端程式碼執行漏洞合併列為 CVE-2026-104935。Volexity 說明，攻擊者曾搜尋並外傳 Active Directory 資料，也利用記憶體修改和清除記錄隱藏活動。Ivanti 於 10 月 13 日釋出 CVE-2026-104935 的修補程式；Volexity 發文時，另一項權限提升漏洞仍待修補。報告也指出，因攻擊者會還原記憶體與設定變更，Ivanti Integrity Checker 可能無法單獨確認設備是否遭入侵。

### 學習觀察

套用已知漏洞的修補程式後，仍要確認攻擊鏈是否包含其他漏洞。這起事件也顯示，檔案完整性檢查可能看不到只在記憶體中發生並被還原的變更；調查時還需檢視網路、記憶體與系統記錄。這是根據 Volexity 調查報告整理的觀察。

## 004 PHP 提醒 CVE-2026-115560 的罕見 RCE 路徑

- 新聞發布日期：2026-10-23
- 紀錄日期：2026-10-26
- 發布單位：PHP Security Team
- 原始來源：[Informational advisory: Session upload progress](https://www.php.net/archive/2026.php#2026-10-23-1)

### 新聞摘要

PHP Security Team 提醒，`session.upload_progress` 可能涉及一條罕見的遠端程式碼執行路徑，列為 CVE-2026-115560。依公告所述，這需要多個條件同時成立：應用程式先把 `session.serialize_handler` 設為 `php_binary` 或 `php_serialize`，再於執行時以 `ini_set()` 改成 `php` 並呼叫 `session_start()`，同時仍啟用上傳進度功能。PHP 建議在下一次例行修補版發布前設定 `session.upload_progress.enabled=0`；未在執行時切換序列化處理器的應用程式可維持啟用。完整技術公告預計隨下次版本發布。

### 學習觀察

軟體是否受漏洞影響，有時不只看版本，也要檢查應用程式執行時如何改變設定。這則公告描述的風險需要特定設定組合，不能據此推論所有 PHP 網站都能透過相同路徑受到攻擊。

## 005 Cisco Talos 揭露 VOLTA 竊資程式以 LLM 排定受害者價值

- 新聞發布日期：2026-10-31
- 紀錄日期：2026-11-06
- 作者與發布單位：Ryan Fetterman，Cisco Talos
- 原始來源：[Appraisal by AI: Model-driven victim prioritization in the VOLTA infostealer](https://blog.talosintelligence.com/appraisal-by-ai-model-driven-victim-prioritization-in-the-volta-infostealer/)

### 新聞摘要

Cisco Talos 分析一款會自行刪除的 Windows 竊資程式 VOLTA-AUTODOXER。它竊取瀏覽器密碼、工作階段、付款與加密貨幣錢包等資料，也會利用受害者仍有效的登入工作階段進一步蒐集資訊，再整理成結構化資料交給 LLM，評估受害者可變現的資產並排序。Talos 指出，這個 AI 階段主要替操作者整理情報；程式還會在模型拒答時切換到其他模型。若懷疑遭感染，Talos 建議保留 `%APPDATA%\volta_debug.txt`，因為主程式可能已自行刪除。

### 學習觀察

竊資程式結合 AI，不一定是用來突破防禦；這個案例把 AI 放在竊取之後，協助整理受害者資料並決定優先目標。因此，事故處理除了清除惡意程式，也要保留殘存紀錄、撤銷可能遭竊的工作階段與憑證，並評估哪些帳戶和資料已暴露。這項觀察是依 Talos 報告整理。

## 006 SonicWall 修補可繞過 SAML 與 MFA 的 SSL-VPN 漏洞

- 新聞發布日期：2026-11-06
- 紀錄日期：2026-11-09
- 發布單位：SonicWall Product Security Incident Response Team
- 原始來源：[SonicWall PSIRT Security Advisory SNWLID-2026-0014](https://psirt.global.sonicwall.com/vuln-detail/SNWLID-2026-0014)；核對：[Canadian Centre for Cyber Security 公告](https://www.cyber.gc.ca/en/alerts-advisories/sonicwall-security-advisory-av26-1133)、[卡達國家網路安全局公告](https://www.ncsa.gov.qa/en/media/cybersecurity-advisories/566504)

### 新聞摘要

SonicWall 公布 SonicOS SSL-VPN 的驗證繞過漏洞 CVE-2026-19868。若 SSL-VPN 使用 SAML 登入，持有其他驗證方式有效帳密的使用者可能繞過 SAML 控制，連帶避開由 SAML 強制執行的多因素驗證（MFA）。SonicWall 表示已調查可能遭利用的通報；加拿大網路安全中心記錄此漏洞已遭利用，且指出 CISA 於 11 月 6 日將其列入已知遭利用漏洞（KEV）目錄。此問題只影響啟用 SAML 的 SSL-VPN 登入情境。

### 學習觀察

啟用 MFA 不代表每一條登入路徑都受到同等保護；若同一服務仍接受可繞過 SAML 的其他帳密，整體登入安全仍可能被較弱的路徑限制。檢查遠端存取時，除了確認 MFA 狀態，也應盤點是否存在其他驗證方式。這是根據廠商公告與政府資安單位公告整理的觀察。

## 007 Microsoft 修補遭利用的 Outlook 欺騙漏洞

- 新聞發布日期：2026-11-10
- 紀錄日期：2026-11-16
- 發布單位：Microsoft Security Response Center
- 原始來源：[CVE-2026-124194：Microsoft Outlook Spoofing Vulnerability](https://msrc.microsoft.com/security-guidance/advisory/CVE-2026-124194)

### 新聞摘要

Microsoft 於 11 月 10 日發布 CVE-2026-124194 資安公告，將其列為 Outlook 欺騙漏洞，嚴重度為 Moderate（CVSS 6.5），並標示「Exploited: Yes」。依公告說明，攻擊者可寄送特製訊息檔，誘使用戶在受影響版本的 Outlook 開啟；程式可能在未顯示外部內容警告時連線至攻擊者控制的網路位置，導致驗證資訊外洩。攻擊需要使用者開啟檔案；預覽窗格不是攻擊途徑。Microsoft 表示已有官方修正可用。

### 學習觀察

漏洞嚴重度分數不是判斷修補優先順序的唯一依據。這個案例雖列為 Moderate，Microsoft 仍確認漏洞已遭利用；維運者應一併查看利用狀態、所需使用者操作及修補資訊。這是根據 Microsoft 公告整理的觀察。

## 008 OpenJDK Base64 解碼器記憶體損毀漏洞

- 新聞發布日期：2026-11-18（CERT-EU 公告；修補程式於 2026-11-17 發布）
- 紀錄日期：2026-11-23
- 發布單位：CERT-EU；修補資訊：Oracle、OpenJDK
- 原始來源：[CERT-EU Security Advisory 2026-021](https://www.cert.europa.eu/publications/security-advisories/2026-021)；核對：[Oracle JDK 17.0.21.1 Release Notes](https://www.oracle.com/java/technologies/javase/17-0-21-1-relnotes.html)

### 新聞摘要

CERT-EU 於 11 月 18 日公告 CVE-2026-114938，CVSS 8.1。漏洞位於 OpenJDK HotSpot 的硬體加速 Base64 解碼器；在特定 x86-64 CPU 指令集支援、intrinsic 啟用，且攻擊者可控制的 Base64 資料送達解碼器等條件同時成立時，可能造成記憶體損毀、阻斷服務，部分情況可導致未經驗證的遠端程式碼執行。ARM64 不受影響。Oracle 與 OpenJDK 於 11 月 17 日發布修補程式；CERT-EU 建議更新受影響版本，優先處理對外服務。各 OpenJDK 發行版的修補時程可能不同。

### 學習觀察

判斷 Java 服務是否受影響，不能只看是否使用 Java；還要核對 CPU 指令集、JVM 設定，以及應用程式是否會把不可信資料交給 Base64 解碼器。更新時也要確認實際使用的發行版已提供修補版本。這是依據 CERT-EU 公告與 Oracle 發行說明整理的觀察。

## 009 Drupal 回報核心安裝器漏洞已遭實際利用

- 新聞發布日期：2026-11-18
- 紀錄日期：2026-11-30
- 發布單位：Drupal Security Team
- 原始來源：[Drupal core - Highly critical - Remote code execution - SA-CORE-2026-017](https://www.drupal.org/sa-core-2026-017)

### 新聞摘要

Drupal Security Team 於 11 月 18 日發布 SA-CORE-2026-017（CVE-2026-132165），將此 Drupal 核心漏洞列為 Highly critical（20/25）。在特定條件下，攻擊者可能利用安裝器 `install.php` 嘗試重新安裝 Drupal，造成網站遭接管或遠端程式碼執行。團隊後續收到通報，指出實際網站最早於 11 月 19 日 19:00 UTC 遭利用。受影響版本為 10.6.22 以前、11.0.0 至 11.3.21，以及 11.4.0 至 11.4.12；應依所在支線升級至 10.6.22、11.3.22 或 11.4.13。安裝完成後也應妥善保護安裝器。

### 學習觀察

安裝程式在網站上線後若仍可被遠端存取，可能留下額外攻擊面；不過公告指出，限制伺服器寫入 `settings.php` 只會緩解部分攻擊途徑，不能取代修補與安裝器防護。這是根據 Drupal Security Team 公告整理的觀察。

## 010 Linux 核心 IPv6 分片漏洞可能繞過防火牆

- 新聞發布日期：2026-12-04（Red Hat 安全勘誤）
- 紀錄日期：2026-12-07
- 發布單位：Red Hat Product Security
- 原始來源：[Red Hat CVE-2026-139281 資訊](https://access.redhat.com/security/cve/cve-2026-139281)；修補公告：[RHSA-2026:108700](https://access.redhat.com/errata/RHSA-2026:108700)

### 新聞摘要

Red Hat 說明 Linux 核心 Netfilter 連線追蹤（conntrack）中的漏洞 CVE-2026-139281：特製 IPv6 分片及延長標頭可能造成位移計算溢位與截斷，使封包重組後的資料遭破壞，令 conntrack 誤判流量並讓惡意封包繞過防火牆規則。Red Hat 將其產品的影響列為 Critical，CVSS 3.1 為 9.1。12 月 4 日發布的 RHSA-2026:108700 修補 RHEL 7 ELS，安裝後須重新啟動。Red Hat 提到的暫時緩解方式是停用 IPv6，但這會關閉系統的所有 IPv6 連線，只適用於不需要 IPv6 的系統。

### 學習觀察

防火牆規則依賴連線追蹤正確解析並重組封包；若追蹤機制誤判流量，存取規則仍可能被繞過。暫時停用 IPv6 也會影響服務連線能力，因此處置前應確認系統對 IPv6 的依賴，並套用適用於自身發行版的修補。這是根據 Red Hat 公告整理的觀察。

## 011 Microsoft 緊急修補遭利用的 IIS 存取限制繞過漏洞

- 新聞發布日期：2026-12-10
- 紀錄日期：2026-12-14
- 發布單位：Microsoft Security Response Center
- 原始來源：[CVE-2026-105519 IIS 更新說明](https://www.microsoft.com/en-us/msrc/blog/2026/12/customer-guidance-for-the-out-of-band-iis-security-update-cve-2026-105519)；核對：[加拿大網路安全中心公告 AL26-031](https://www.cyber.gc.ca/en/alerts-advisories/al26-031-vulnerability-impacting-microsoft-internet-information-services-iis-cve-2026-105519)

### 新聞摘要

Microsoft 於 12 月 10 日發布 IIS 的帶外累積安全更新，修補 CVE-2026-105519，並表示已知此漏洞遭實際利用。未經驗證的攻擊者可能繞過使用 ASP.NET Forms 驗證或 URL 授權的應用程式存取限制；依應用程式設定，影響可能包括敏感資料暴露、取得受保護功能、阻斷服務或遠端程式碼執行。Microsoft 建議優先更新對外服務及承載敏感或關鍵業務的 IIS 伺服器，更新後重新啟動。這項 Windows 更新不包含 12 月 8 日修補另一項 .NET Framework 漏洞 CVE-2026-142748 的更新，適用時須分別安裝。

### 學習觀察

伺服器已安裝一項安全更新，不代表相關元件的其他漏洞也一併修補；應依漏洞編號確認更新涵蓋範圍，並核對伺服器是否完成重新啟動。應用程式的驗證與 URL 授權設定也會影響漏洞造成的後果，因此盤點對外 IIS 的版本、設定與更新狀態，有助於安排修補優先順序。這是根據 Microsoft 與加拿大網路安全中心公告整理的觀察。
