# EtherChannel Protocol (PAgP / LACP)

## 📖 الوصف
مشروع يوضح مفهوم **EtherChannel** — تجميع عدة روابط فيزيائية بين سويتشين في رابط منطقي واحد لزيادة عرض النطاق الترددي (Bandwidth) وتوفير تكرار (Redundancy).

## 🗺️ التصميم (Topology)
![Topology](./topology.png)

- 6 أجهزة (PC0–PC5) متصلة بـ **Switch0**
- Switch0 متصل بـ **Switch1** عبر قناة (Channel) مجمّعة من عدة منافذ Fast Ethernet (Fa0/1, Fa0/3, Fa0/4, Fa0/6...)
- Switch1 متصل بسيرفر (Server0) عبر منفذ Gigabit

## ⚙️ المفاهيم المطبقة
- بروتوكول **PAgP** (Port Aggregation Protocol) — بروتوكول سيسكو الخاص لتجميع المنافذ
- بروتوكول **LACP** (Link Aggregation Control Protocol) — البروتوكول القياسي (IEEE 802.3ad)
- تجميع عدة روابط Fast Ethernet (100 Mbps) في قناة واحدة لرفع السرعة الإجمالية
- مقارنة السرعات بين الروابط الفردية والقناة المجمّعة

## 🎯 الهدف من المشروع
فهم كيفية زيادة سعة الشبكة بين السويتشات الأساسية (Core Switches) بدون الحاجة لترقية الأجهزة، وضمان استمرارية الاتصال في حال تعطل أحد الروابط الفيزيائية.

## 📂 الملف
- [`EtherChannel-Protocol.pkt`](./EtherChannel-Protocol.pkt) — ملف Packet Tracer الكامل
