# SpamAssassin Installation and Sender List Filtering

SpamAssassin 安裝與寄件者名單過濾

<br/>

---------

<h2>Outline｜專題簡介</h2>

This project installs Apache SpamAssassin on Kali Linux, configures sender-based welcomelist and blocklist rules, and verifies both rules with the spamc client.

本專題在 Kali Linux 上安裝 Apache SpamAssassin，設定以寄件者為依據的放行與封鎖名單，並以 spamc 用戶端驗證兩條規則。

Two test messages, one from a welcomelisted sender and one from a blocklisted sender, were scored by the spamd service, and the results were read from the score report and the X-Spam-Status header.

兩封測試郵件分別來自放行名單與封鎖名單中的寄件者，交由 spamd 服務評分後，再從分數報告與 X-Spam-Status 標頭判讀結果。

The project also records what this setup cannot do. A rule that trusts the sender address alone can be bypassed by a forged From header, which is the starting point of the follow-up project on phishing email analysis.

本專題也記錄這種設定做不到的事：只信任寄件者地址的規則，可以被偽造的 From 標頭繞過，這也是後續釣魚郵件分析專題的起點。

<br/>

---------

<h2>Key Learning Outcomes｜主要學習成果</h2>

* Install SpamAssassin and run the spamd service on Linux<br/>
在 Linux 上安裝 SpamAssassin 並執行 spamd 服務

* Update the rule set with sa-update and validate the configuration with a lint check<br/>
以 sa-update 更新規則，並以語法檢查驗證設定

* Configure sender welcomelist and blocklist rules in local.cf<br/>
在 local.cf 中設定寄件者放行與封鎖規則

* Test messages with spamc and read the score report<br/>
以 spamc 測試郵件並判讀分數報告

* Interpret the X-Spam-Status header: verdict, score, threshold and matched rules<br/>
解讀 X-Spam-Status 標頭：判定結果、分數、門檻與命中規則

* Explain why a filtering decision based only on the From address can be forged<br/>
說明為何只依據 From 地址的過濾決策可以被偽造

<br/>

---------

<h2>Tools and Concepts Covered｜涵蓋工具與概念</h2>

| Category 分類 | Tools / Concepts 工具 / 概念 |
| ------------- | ---------------------------- |
| Spam Filtering <br/>垃圾郵件過濾 | Apache SpamAssassin 4.0.3-rc4, spamd |
| Client Testing <br/>用戶端測試 | spamc, `spamc -R` |
| Configuration <br/>設定 | `/etc/mail/spamassassin/local.cf`, `welcomelist_from`, `blocklist_from` |
| Rule Maintenance <br/>規則維護 | `sa-update`, `spamassassin --lint` |
| Service Management <br/>服務管理 | systemd, `systemctl` |
| Header Analysis <br/>標頭分析 | X-Spam-Status, score, required, tests <br/>判定結果、分數、門檻、命中規則 |
| Lab Environment <br/>實驗環境 | Kali Linux, Oracle VirtualBox |

<br/>

---------

<h2>Materials and Methods｜材料與方法</h2>

[Environment]

* Kali Linux VM on Oracle VirtualBox<br/>
Oracle VirtualBox 上的 Kali Linux 虛擬機

* Apache SpamAssassin 4.0.3-rc4 on Perl 5.44.0<br/>
垃圾郵件過濾軟體 SpamAssassin 與 Perl 執行環境

* Test messages written as .eml files and passed directly to spamc, without a mail server<br/>
以 .eml 檔撰寫測試郵件，不經郵件伺服器，直接交給 spamc

[Tasks]

* Install SpamAssassin and Check the Version<br/>
安裝 SpamAssassin 並確認版本

* Configure Sender Welcomelist and Blocklist Rules<br/>
設定寄件者放行與封鎖規則

* Test Sender Rules with spamc<br/>
以 spamc 測試寄件者規則

<br/>

---------

<h2>Practice｜實踐</h2>

<p align="center">
<b>Task 1: Install SpamAssassin and Check the Version<br/> (安裝 SpamAssassin 並確認版本)</b><br/>
<img src="https://i.imgur.com/N1I0xgA.jpeg" height="80%" width="80%" alt="Install SpamAssassin and Check the Version"/>
<br />
* Installed SpamAssassin 4.0.3-rc4 and started the spamd service, which spamc needs in order to score messages.<br/>
安裝 SpamAssassin 並啟動 spamd 服務，spamc 必須透過此服務才能為郵件評分<br/>
<br />
<br />
<b>Task 2: Configure Sender Welcomelist and Blocklist Rules<br/> (設定寄件者放行與封鎖規則)</b><br/>
<img src="https://i.imgur.com/V9F7ued.jpeg" height="80%" width="80%" alt="Configure Sender Welcomelist and Blocklist Rules"/>
<br />
* Added a welcomelist rule for good@unisq.edu.au and a blocklist rule for<br/> bad@unisq.edu.au to local.cf, and the lint check returned 0.<br/>
在 local.cf 加入放行與封鎖規則，語法檢查回傳 0<br/>
<br />
* Since version 4.0, the whitelist and blacklist directives have been renamed to welcomelist and blocklist. <br/>The qw() warning comes from a Perl library used by SpamAssassin, not from this configuration.<br/>
自 4.0 版起，whitelist 與 blacklist 指令已更名為 welcomelist 與 blocklist；<br/>畫面中的 qw() 警告來自 SpamAssassin 使用的 Perl 函式庫，與本次設定無關<br/>
<br />
<br />
<b>Task 3-1: Test a Blocklisted Sender with spamc<br/> (以 spamc 測試封鎖名單寄件者)</b><br/>
<img src="https://i.imgur.com/KCdoGVH.jpeg" height="80%" width="80%" alt="Test a Blocklisted Sender with spamc"/>
<br />
* The message from the blocklisted sender scored 100.0 against a threshold of 5.0,<br/> and USER_IN_BLOCKLIST alone decided the verdict.<br/>
封鎖名單寄件者的郵件得到 100.0 分，門檻為 5.0，判定完全由 USER_IN_BLOCKLIST 決定<br/>
<br />
* NO_RECEIVED and NO_RELAYS added 0 points. They appeared because the message <br/>was passed directly to spamc and never relayed over SMTP.<br/>
NO_RECEIVED 與 NO_RELAYS 為 0 分的資訊性規則，原因是郵件直接交給 spamc，未經 SMTP 轉送<br/>
<br />
<br />
<b>Task 3-2: Test a Welcomelisted Sender with spamc<br/> (以 spamc 測試放行名單寄件者)</b><br/>
<img src="https://i.imgur.com/HVjNGcF.jpeg" height="80%" width="80%" alt="Test a Welcomelisted Sender with spamc"/>
<br />
* The message from the welcomelisted sender scored -100.0, and X-Spam-Status reported it as not spam.<br/>
放行名單寄件者的郵件得到 -100.0 分，X-Spam-Status 判定為非垃圾郵件<br/>
<br />
<br />
</p>

---------

<h2>Results｜專題結論</h2>

This project installed SpamAssassin on Kali Linux, configured sender-based welcomelist and blocklist rules, and confirmed both with spamc. The blocklisted sender was flagged as spam and the welcomelisted sender was accepted, exactly as configured.

本專題在 Kali Linux 上安裝 SpamAssassin，設定以寄件者為依據的放行與封鎖規則，並以 spamc 確認兩者皆如預期運作：封鎖名單寄件者被判定為垃圾郵件，放行名單寄件者則被接受。

The X-Spam-Status header carries the full decision in one line, which makes it the first place to look when a message is unexpectedly blocked or delivered.

X-Spam-Status 標頭在一行之內記錄完整的判定依據，因此當郵件被意外攔截或放行時，它是第一個該檢查的地方。

| Field <br/>欄位 | Meaning <br/>意義 | Blocklisted Sender <br/>封鎖名單寄件者 | Welcomelisted Sender <br/>放行名單寄件者 |
| --- | --- | --- | --- |
| Yes / No | Spam verdict <br/>是否判定為垃圾郵件 | Yes | No |
| score | Total score of the message <br/>郵件總分 | 100.0 | -100.0 |
| required | Spam threshold <br/>判定門檻 | 5.0 | 5.0 |
| tests | Rules matched <br/>命中規則 | USER_IN_BLOCKLIST, NO_RECEIVED, NO_RELAYS | USER_IN_WELCOMELIST, NO_RECEIVED, NO_RELAYS |

<br/>

---------

<h2>Security Insight｜安全洞察</h2>

A sender list decides on the From address alone, and its score outweighs everything else. Each list rule moved the score by 100 points against a threshold of 5.0, so no content rule could change the verdict. The SpamAssassin documentation itself warns that welcomelist_from blindly trusts a header that spammers and phishers routinely forge. If an attacker spoofs a welcomelisted address ([MITRE ATT&CK T1684.002](https://attack.mitre.org/techniques/T1684/002/)), the message is delivered regardless of what it contains.

寄件者名單只依據 From 地址做決定，而且分數壓過其他所有規則。每條名單規則都讓分數變動 100 分，而判定門檻只有 5.0，任何內容規則都無法改變結果。SpamAssassin 官方文件也提醒，welcomelist_from 會盲目信任一個經常被垃圾郵件與釣魚寄件者偽造的標頭。一旦攻擊者偽冒放行名單中的地址 ([MITRE ATT&CK T1684.002](https://attack.mitre.org/techniques/T1684/002/))，無論郵件內容為何都會被放行。

The safer option is welcomelist_auth, which first verifies through SPF or DKIM that the message was sent by an authorised sender for that address. This only works when those checks can run, and the hand-written test messages carried no relay path or DKIM signature for them to verify. Testing a spoofed welcomelisted sender against real phishing content is therefore left to the follow-up project.

較安全的做法是 welcomelist_auth：它會先透過 SPF 或 DKIM 驗證郵件確實由該地址的授權寄件者送出，才予以放行。但這需要相關檢查能夠執行，而本次手寫的測試郵件沒有轉送路徑，也沒有 DKIM 簽章可供驗證。因此，以偽冒的放行名單寄件者搭配真實釣魚內容的測試，留待後續專題進行。

Blocklisting by address has the opposite weakness. An attacker can simply send from a new address, while a wrong entry can silently stop a legitimate partner's mail. List changes affect delivery as much as any access rule, so they should be recorded, owned and reviewed rather than added ad hoc.

依地址封鎖則有相反的弱點：攻擊者只要換一個地址寄信即可繞過，而一筆錯誤的名單項目卻可能悄悄擋下合作夥伴的正常郵件。名單變更對郵件投遞的影響不亞於任何存取規則，因此應留下紀錄、指定負責人並定期覆核，而不是臨時隨意新增。

The lab also has its own limits. The test messages were passed straight to spamc, so they carried no relay path and triggered NO_RECEIVED and NO_RELAYS. The installed version was a release candidate from a rolling distribution, which suits a lab but not a production mail gateway, where stable releases and tested rule updates are expected.

本實驗也有其限制。測試郵件直接交給 spamc，沒有轉送路徑，因此觸發 NO_RECEIVED 與 NO_RELAYS。安裝的版本是滾動更新發行版中的候選發行版，適合實驗，但不適合正式的郵件閘道；正式環境應使用穩定版本，並在部署前測試規則更新。

<br />
<br />

---------

<h2>Reference｜參考</h2>

* [UniSQ] [CSC8520 - Securing Networks](https://handbook-guide.unisq.edu.au/course/2025/CSC8520)<br/>
* [Apache SpamAssassin] [Mail::SpamAssassin::Conf](https://spamassassin.apache.org/doc/Mail_SpamAssassin_Conf.html)<br/>
* [Apache SpamAssassin] [Welcomelist and Blocklist Renaming](https://cwiki.apache.org/confluence/spaces/SPAMASSASSIN/pages/235836763/WelcomelistBlocklist)<br/>
* [MITRE ATT&CK] [T1684.002: Social Engineering: Email Spoofing](https://attack.mitre.org/techniques/T1684/002/)<br/>
<!-- * [Related Project] [Phishing Email Analysis and Filtering](https://github.com/AlmostNeverDone/SOC104) — enable after SOC104 is published -->
<br/>
