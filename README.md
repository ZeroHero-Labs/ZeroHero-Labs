![ZeroHero](ZeroHero-banner.png)

<p align="center"><strong>Blue Team &nbsp; • &nbsp; Security Operations &nbsp; • &nbsp; Systems Administration</strong></p>

<div dir="rtl">

شغلي بيجمع بين إدارة الأنظمة والدفاع السيبراني. في مركز العمليات الأمنية، بتابع التنبيهات وبحلّل نشاط الأجهزة وحركة الشبكة عشان أحدد مصدر التهديد ومدى تأثيره.

وقت الاستجابة لحادث، بربط سجلات الدخول بصلاحيات الحسابات والنشاط اللي حصل على الأجهزة المتأثرة. وفي إدارة الثغرات، بحدّد أولوية المعالجة حسب خطورة الثغرة وأهمية الخدمة اللي ممكن تتأثر بيها.

</div>

I work in security operations and systems administration. In the SOC, I investigate alerts by tracing activity across endpoints and network traffic to identify where a threat started and how far it spread.

During incident response, I compare sign-in records with account permissions and activity on affected systems. When prioritizing vulnerabilities, I weigh the severity of each issue against the impact it could have on critical services.

## Windows tools by category · الأدوات حسب التخصص

| Collection · القسم | Tools · عدد الأدوات | Scope · النطاق |
|---|---:|---|
| [System Administration · إدارة الأنظمة](https://github.com/ZeroHero-Labs/Hero-SysAdmin) | 25 | Systems, devices and support · الأجهزة والدعم الفني |
| [Networking · الشبكات](https://github.com/ZeroHero-Labs/Hero-Network) | 12 | Wi-Fi, connectivity and monitoring · الاتصال والمراقبة |
| [Cybersecurity · الأمن السيبراني](https://github.com/ZeroHero-Labs/Hero-Security) | 14 | Access, policy and file review · الصلاحيات والحماية |

Open a collection for screenshots and documentation, or expand a section for direct downloads.

اختار القسم لعرض الشرح والصور، أو افتح القائمة تحت للتحميل المباشر.

<details>
<summary>System Administration · إدارة الأنظمة</summary>

[Guides, screenshots and releases · الشرح والصور والإصدارات](https://github.com/ZeroHero-Labs/Hero-SysAdmin)

| Tool · الأداة | الاستخدام | Download · تحميل |
|---|---|---|
| [Hero Profile Manager](https://github.com/ZeroHero-Labs/Hero-SysAdmin#hero-profile-manager) · Profile data copy | نسخ بيانات المستخدم | [EXE](https://github.com/ZeroHero-Labs/Hero-SysAdmin/releases/download/v1.2.0/HeroProfileManager.exe) |
| [Hero Service Manager](https://github.com/ZeroHero-Labs/Hero-SysAdmin#hero-service-manager) · Service state and dependencies | الخدمات والاعتماديات | [EXE](https://github.com/ZeroHero-Labs/Hero-SysAdmin/releases/download/v1.2.0/HeroServiceManager.exe) |
| [Hero Storage Analyzer](https://github.com/ZeroHero-Labs/Hero-SysAdmin#hero-storage-analyzer) · Disk and pool health | الأقراص ومجموعات التخزين | [EXE](https://github.com/ZeroHero-Labs/Hero-SysAdmin/releases/download/v1.2.0/HeroStorageAnalyzer.exe) |
| [Hero Virtual Manager](https://github.com/ZeroHero-Labs/Hero-SysAdmin#hero-virtual-manager) · Local Hyper-V | إدارة Hyper-V | [EXE](https://github.com/ZeroHero-Labs/Hero-SysAdmin/releases/download/v1.2.0/HeroVirtualManager.exe) |
| [Hero File Lock](https://github.com/ZeroHero-Labs/Hero-SysAdmin#hero-file-lock) · Local file owners | البرامج اللي فاتحة الملف | [EXE](https://github.com/ZeroHero-Labs/Hero-SysAdmin/releases/download/v1.2.0/HeroFileLock.exe) |
| [Hero Server Health](https://github.com/ZeroHero-Labs/Hero-SysAdmin#hero-server-health) · Windows health snapshot | حالة الخوادم | [EXE](https://github.com/ZeroHero-Labs/Hero-SysAdmin/releases/download/v1.1.0/HeroServerHealth.exe) |
| [Hero File Server Manager](https://github.com/ZeroHero-Labs/Hero-SysAdmin#hero-file-server-manager) · SMB sessions and shares | المشاركات والجلسات | [EXE](https://github.com/ZeroHero-Labs/Hero-SysAdmin/releases/download/v1.1.0/HeroFileServerManager.exe) |
| [Hero GPO Analyzer](https://github.com/ZeroHero-Labs/Hero-SysAdmin#hero-gpo-analyzer) · Policy sources and precedence | مصادر السياسات | [EXE](https://github.com/ZeroHero-Labs/Hero-SysAdmin/releases/download/v1.1.0/HeroGPOAnalyzer.exe) |
| [Hero Software Inventory](https://github.com/ZeroHero-Labs/Hero-SysAdmin#hero-software-inventory) · Desktop app versions | جرد البرامج | [EXE](https://github.com/ZeroHero-Labs/Hero-SysAdmin/releases/download/v1.1.0/HeroSoftwareInventory.exe) |
| [Hero File Recovery](https://github.com/ZeroHero-Labs/Hero-SysAdmin#hero-file-recovery) · FAT32 image recovery | استعادة ملفات من صورة FAT32 | [EXE](https://github.com/ZeroHero-Labs/Hero-SysAdmin/releases/download/v1.1.0/HeroFileRecovery.exe) |
| [Hero Boot Analyzer](https://github.com/ZeroHero-Labs/Hero-SysAdmin#hero-boot-analyzer) · Startup events and delays | تحليل الإقلاع | [EXE](https://github.com/ZeroHero-Labs/Hero-SysAdmin/releases/download/v1.1.0/HeroBootAnalyzer.exe) |
| [Hero AD Manager](https://github.com/ZeroHero-Labs/Hero-SysAdmin#hero-ad-manager) · Review account status | مراجعة حسابات الدومين | [EXE](https://github.com/ZeroHero-Labs/Hero-SysAdmin/releases/download/v1.0.0/HeroADManager.exe) |
| [Hero BSOD Analyzer](https://github.com/ZeroHero-Labs/Hero-SysAdmin#hero-bsod-analyzer) · Inspect crash dumps | تحليل ملفات الأعطال | [EXE](https://github.com/ZeroHero-Labs/Hero-SysAdmin/releases/download/v1.0.0/HeroBSODAnalyzer.exe) |
| [Hero Printer Doctor](https://github.com/ZeroHero-Labs/Hero-SysAdmin#hero-printer-doctor) · Check print queues | تشخيص الطابعات | [EXE](https://github.com/ZeroHero-Labs/Hero-SysAdmin/releases/download/v1.0.0/HeroPrinterDoctor.exe) |
| [Hero Driver Manager](https://github.com/ZeroHero-Labs/Hero-SysAdmin#hero-driver-manager) · Review and export drivers | مراجعة التعريفات ونسخها | [EXE](https://github.com/ZeroHero-Labs/Hero-SysAdmin/releases/download/v1.0.0/HeroDriverManager.exe) |
| [Hero Duplicate Finder](https://github.com/ZeroHero-Labs/Hero-SysAdmin#hero-duplicate-finder) · Match files by content | اكتشاف الملفات المكررة | [EXE](https://github.com/ZeroHero-Labs/Hero-SysAdmin/releases/download/v1.0.0/HeroDuplicateFinder.exe) |
| [Hero Performance](https://github.com/ZeroHero-Labs/Hero-SysAdmin#hero-performance) · Monitor CPU, RAM and disk | متابعة الأداء | [EXE](https://github.com/ZeroHero-Labs/Hero-SysAdmin/releases/download/v1.0.0/HeroPerformance.exe) |
| [Hero Disk 1.2](https://github.com/ZeroHero-Labs/Hero-Tools#hero-disk) · Folder tree, treemap and Recycle Bin | شجرة المجلدات وخريطة المساحة وسلة المحذوفات | [EXE](https://github.com/ZeroHero-Labs/Hero-Tools/releases/download/v1.2.0/HeroDisk.exe) |
| [Hero Backup](https://github.com/ZeroHero-Labs/Hero-Tools#hero-backup) · Back up and restore folders | نسخ المجلدات واسترجاعها | [EXE](https://github.com/ZeroHero-Labs/Hero-Tools/releases/download/v1.1.0/HeroBackup.exe) |
| [Hero Change](https://github.com/ZeroHero-Labs/Hero-Tools#hero-change) · Compare Windows snapshots | مقارنة البرامج والخدمات وبدء التشغيل | [EXE](https://github.com/ZeroHero-Labs/Hero-Tools/releases/download/v1.1.0/HeroChange.exe) |
| [Hero LogView](https://github.com/ZeroHero-Labs/Hero-Tools#hero-logview) · Review Windows errors | مراجعة أخطاء ويندوز | [EXE](https://github.com/ZeroHero-Labs/Hero-Tools/releases/download/v1.1.0/HeroLogView.exe) |
| [Hero Hardware](https://github.com/ZeroHero-Labs/Hero-Tools#hero-hardware) · Hardware and drive health report | تقرير المكونات وحالة الأقراص | [EXE](https://github.com/ZeroHero-Labs/Hero-Tools/releases/download/v1.3.0/HeroHardware.exe) |
| [Hero Patch](https://github.com/ZeroHero-Labs/Hero-Tools#hero-patch) · Check missing updates | فحص تحديثات ويندوز | [EXE](https://github.com/ZeroHero-Labs/Hero-Tools/releases/download/v1.1.0/HeroPatch.exe) |
| [Hero Windows Repair](https://github.com/ZeroHero-Labs/Hero-Tools#hero-windows-repair) · Windows servicing diagnostics | فحص وإصلاح ملفات ويندوز | [EXE](https://github.com/ZeroHero-Labs/Hero-Tools/releases/download/v1.3.0/HeroWindowsRepair.exe) |
| [Hero Uninstaller](https://github.com/ZeroHero-Labs/Hero-Tools#hero-uninstaller) · Desktop app removal and review | إزالة برامج سطح المكتب ومراجعة البقايا | [EXE](https://github.com/ZeroHero-Labs/Hero-Tools/releases/download/v1.3.0/HeroUninstaller.exe) |

</details>

<details>
<summary>Networking · الشبكات</summary>

[Guides, screenshots and releases · الشرح والصور والإصدارات](https://github.com/ZeroHero-Labs/Hero-Network)

| Tool · الأداة | الاستخدام | Download · تحميل |
|---|---|---|
| [Hero IPAM](https://github.com/ZeroHero-Labs/Hero-Network#hero-ipam) · IPv4 register | سجل العناوين | [EXE](https://github.com/ZeroHero-Labs/Hero-Network/releases/download/v1.2.0/HeroIPAM.exe) |
| [Hero DNS Manager](https://github.com/ZeroHero-Labs/Hero-Network#hero-dns-manager) · Windows DNS A records | سجلات DNS | [EXE](https://github.com/ZeroHero-Labs/Hero-Network/releases/download/v1.2.0/HeroDNSManager.exe) |
| [Hero Route Monitor](https://github.com/ZeroHero-Labs/Hero-Network#hero-route-monitor) · IPv4 route changes | تغييرات المسار | [EXE](https://github.com/ZeroHero-Labs/Hero-Network/releases/download/v1.2.0/HeroRouteMonitor.exe) |
| [Hero VPN Monitor](https://github.com/ZeroHero-Labs/Hero-Network#hero-vpn-monitor) · Tunnel status | متابعة اتصال VPN | [EXE](https://github.com/ZeroHero-Labs/Hero-Network/releases/download/v1.2.0/HeroVPNMonitor.exe) |
| [Hero Subnet Studio](https://github.com/ZeroHero-Labs/Hero-Network#hero-subnet-studio) · VLSM planning | تخطيط الشبكات | [EXE](https://github.com/ZeroHero-Labs/Hero-Network/releases/download/v1.2.0/HeroSubnetStudio.exe) |
| [Hero SNMP Dashboard](https://github.com/ZeroHero-Labs/Hero-Network#hero-snmp-dashboard) · Interface traffic and errors | عدادات المنفذ | [EXE](https://github.com/ZeroHero-Labs/Hero-Network/releases/download/v1.1.0/HeroSNMPDashboard.exe) |
| [Hero Network Diagram](https://github.com/ZeroHero-Labs/Hero-Network#hero-network-diagram) · Interactive CSV topology | رسم الشبكة | [EXE](https://github.com/ZeroHero-Labs/Hero-Network/releases/download/v1.1.0/HeroNetworkDiagram.exe) |
| [Hero DHCP Manager](https://github.com/ZeroHero-Labs/Hero-Network#hero-dhcp-manager) · IPv4 scopes and utilization | متابعة نطاقات DHCP | [EXE](https://github.com/ZeroHero-Labs/Hero-Network/releases/download/v1.1.0/HeroDHCPManager.exe) |
| [Hero WiFi Analyzer](https://github.com/ZeroHero-Labs/Hero-Network#hero-wifi-analyzer) · Review signal and channels | تحليل الإشارة والقنوات | [EXE](https://github.com/ZeroHero-Labs/Hero-Network/releases/download/v1.0.0/HeroWiFiAnalyzer.exe) |
| [Hero Network Repair](https://github.com/ZeroHero-Labs/Hero-Network#hero-network-repair) · Diagnose adapter and DNS issues | تشخيص وإصلاح الاتصال | [EXE](https://github.com/ZeroHero-Labs/Hero-Network/releases/download/v1.0.0/HeroNetworkRepair.exe) |
| [Hero Bandwidth](https://github.com/ZeroHero-Labs/Hero-Tools#hero-bandwidth) · Live TCP rates by process | سرعة النقل لكل برنامج | [EXE](https://github.com/ZeroHero-Labs/Hero-Tools/releases/download/v1.3.0/HeroBandwidth.exe) |
| [Hero Uptime](https://github.com/ZeroHero-Labs/Hero-Tools#hero-uptime) · Host and website availability | متابعة توافر المواقع والأجهزة | [EXE](https://github.com/ZeroHero-Labs/Hero-Tools/releases/download/v1.3.0/HeroUptime.exe) |

</details>

<details>
<summary>Cybersecurity · الأمن السيبراني</summary>

[Guides, screenshots and releases · الشرح والصور والإصدارات](https://github.com/ZeroHero-Labs/Hero-Security)

| Tool · الأداة | الاستخدام | Download · تحميل |
|---|---|---|
| [Hero Integrity](https://github.com/ZeroHero-Labs/Hero-Security#hero-integrity) · Folder integrity | متابعة تغييرات الملفات | [EXE](https://github.com/ZeroHero-Labs/Hero-Security/releases/download/v1.2.0/HeroIntegrity.exe) |
| [Hero BitLocker Manager](https://github.com/ZeroHero-Labs/Hero-Security#hero-bitlocker-manager) · BitLocker protection | حماية BitLocker | [EXE](https://github.com/ZeroHero-Labs/Hero-Security/releases/download/v1.2.0/HeroBitLockerManager.exe) |
| [Hero Browser Guard](https://github.com/ZeroHero-Labs/Hero-Security#hero-browser-guard) · Browser extensions | إضافات المتصفح | [EXE](https://github.com/ZeroHero-Labs/Hero-Security/releases/download/v1.2.0/HeroBrowserGuard.exe) |
| [Hero Security Timeline](https://github.com/ZeroHero-Labs/Hero-Security#hero-security-timeline) · Security events | أحداث الأمان | [EXE](https://github.com/ZeroHero-Labs/Hero-Security/releases/download/v1.2.0/HeroSecurityTimeline.exe) |
| [Hero File Trust](https://github.com/ZeroHero-Labs/Hero-Security#hero-file-trust) · Authenticode checks | توقيع الملفات | [EXE](https://github.com/ZeroHero-Labs/Hero-Security/releases/download/v1.2.0/HeroFileTrust.exe) |
| [Hero Email Analyzer](https://github.com/ZeroHero-Labs/Hero-Security#hero-email-analyzer) · Offline EML review | مراجعة رسائل البريد | [EXE](https://github.com/ZeroHero-Labs/Hero-Security/releases/download/v1.1.0/HeroEmailAnalyzer.exe) |
| [Hero Firewall Manager](https://github.com/ZeroHero-Labs/Hero-Security#hero-firewall-manager) · Compare and back up rules | مقارنة قواعد الحماية | [EXE](https://github.com/ZeroHero-Labs/Hero-Security/releases/download/v1.0.0/HeroFirewallManager.exe) |
| [Hero Document Inspector](https://github.com/ZeroHero-Labs/Hero-Security#hero-document-inspector) · Check Office and PDF indicators | فحص مؤشرات المستندات | [EXE](https://github.com/ZeroHero-Labs/Hero-Security/releases/download/v1.0.0/HeroDocumentInspector.exe) |
| [Hero Permissions](https://github.com/ZeroHero-Labs/Hero-Tools#hero-permissions) · Folder access and SMB rules | صلاحيات المجلدات والمشاركات | [EXE](https://github.com/ZeroHero-Labs/Hero-Tools/releases/download/v1.3.0/HeroPermissions.exe) |
| [Hero USB Control](https://github.com/ZeroHero-Labs/Hero-Tools#hero-usb-control) · USB storage history and policy | سجل وحدات USB وسياسات التخزين | [EXE](https://github.com/ZeroHero-Labs/Hero-Tools/releases/download/v1.3.0/HeroUSBControl.exe) |
| [Hero CertWatch](https://github.com/ZeroHero-Labs/Hero-Tools#hero-certwatch) · Check HTTPS and local certificates | فحص شهادات المواقع والجهاز | [EXE](https://github.com/ZeroHero-Labs/Hero-Tools/releases/download/v1.1.0/HeroCertWatch.exe) |
| [Hero Shield](https://github.com/ZeroHero-Labs/Hero-Tools#hero-shield) · Review nine Windows settings | مراجعة ٩ إعدادات أمان | [EXE](https://github.com/ZeroHero-Labs/Hero-Tools/releases/download/v1.1.0/HeroShield.exe) |
| [Hero Watch](https://github.com/ZeroHero-Labs/Hero-Watch) | مراجعة مؤشرات التعدين | [EXE](https://github.com/ZeroHero-Labs/Hero-Watch/releases/latest/download/HeroWatch.exe) |
| [Hero RDP](https://github.com/ZeroHero-Labs/Hero-RDP) | سجل الدخول عن بُعد | [EXE](https://github.com/ZeroHero-Labs/Hero-RDP/releases/latest/download/HeroRDP.exe) |

</details>

## Support · الدعم

Report issues in the relevant repository. Include your Windows version and remove private details from screenshots.

بلّغ عن المشكلة في مستودع الأداة، واذكر إصدار ويندوز واخفي بياناتك من الصور.
