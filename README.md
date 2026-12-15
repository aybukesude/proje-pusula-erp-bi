# Proje PUSULA – ERP & BI Dönüşümü (PM / BA Vaka Çalışması)

Marmara Gıda Dağıtım A.Ş. (hayali şirket) için sipariş–stok–teslimat–tahsilat sürecini tek bir ERP sistemine taşıyan ve yönetime BI paneli sağlayan dijital dönüşüm projesinin **Proje Yöneticisi (Project Manager)** ve **İş Analisti (Business Analyst)** olarak uçtan uca simülasyonu.

> Tüm şirket, kişi ve veriler hayalidir; veriler sentetik olarak üretilmiştir. Proje, gerçek bir kurumsal projenin başlatmadan kapanışa kadar tüm aşamalarını uygulamalı olarak deneyimlemek için hazırlanmıştır.

## Vaka Özeti

| Başlık | Bilgi |
| --- | --- |
| Şirket | Bursa merkezli gıda toptancısı · 140 çalışan · 2 depo · ~2.400 ürün · ~850 müşteri |
| Sorun | Sipariş WhatsApp + Excel ile yürüyor; stok farkı %11, SKT imhası yıllık ~9,2 milyon TL, tahsilat süresi 78 gün |
| Proje | ERP ile Order-to-Cash ve lot/SKT takibi + yönetim BI paneli |
| Kısıtlar | 4,8 milyon TL bütçe · 24 hafta · go-live en geç 1 Ağustos 2027 |
| Rolüm | Project Manager + Business Analyst |

Detaylı vaka tanımı: [docs/00-vaka/Vaka_Tanimi.md](docs/00-vaka/Vaka_Tanimi.md) · Vaka özeti: [DL-01 (PDF)](docs/01-baslatma/DL-01_Vaka_Ozeti_v1.0.pdf)

## Yol Haritası ve İlerleme

| Aşama | Çıktılar | Durum |
| --- | --- | --- |
| 1. Başlatma | Vaka özeti, Stakeholder Map, Project Charter | 🟡 Devam ediyor |
| 2. İş Analizi | AS-IS / TO-BE süreç akışları, BRD, user story'ler | ⚪ Başlamadı |
| 3. Planlama | WBS, Gantt (ProjectLibre), Jira backlog, Risk Register, RACI | ⚪ Başlamadı |
| 4. Veri ve Uygulama | ERD, sentetik veri, SQL ile veri temizliği | ⚪ Başlamadı |
| 5. BI ve Test | Power BI dashboard, UAT test senaryoları | ⚪ Başlamadı |
| 6. Kapanış | Lessons Learned, kapanış raporu | ⚪ Başlamadı |

**Takvim:** Başlangıç 11 Aralık 2026 · Başlatma–Planlama çıktıları 31 Aralık 2026 · Bitiş 9 Ocak 2027

Güncel ilerleme, kararlar, riskler ve değişiklikler: [proje-yonetimi/PUSULA_Proje_Kayitlari.md](proje-yonetimi/PUSULA_Proje_Kayitlari.md)

## Kullanılan Araçlar

| Araç | Kullanım |
| --- | --- |
| Jira | Backlog, user story, sprint takibi |
| ProjectLibre | WBS, Gantt, kritik yol, baseline |
| draw.io | Süreç akışları, ERD |
| PostgreSQL / SQL | Veri modeli ve sorgular |
| Python / Pandas | Sentetik veri üretimi ve veri temizliği |
| Excel | Risk Register, RACI, UAT, paydaş analizi |
| Power BI | Yönetim dashboard'u |
| Git / GitHub | Doküman ve sürüm yönetimi |

## Klasör Yapısı

```
docs/
  00-vaka/            Vaka tanımı
  01-baslatma/        Vaka özeti, paydaş analizi, Project Charter
  02-is-analizi/      Süreç akışları, BRD, user story'ler
  03-planlama/        WBS, Gantt, Risk Register, RACI, iletişim planı
  04-veri-uygulama/   ERD, SQL, Python, veri kalitesi raporu
  05-bi-test/         Power BI dashboard, UAT senaryoları
  06-kapanis/         Lessons Learned, kapanış raporu
proje-yonetimi/       Proje kayıtları (Decision / Change / Risk / Issue Log)
```
