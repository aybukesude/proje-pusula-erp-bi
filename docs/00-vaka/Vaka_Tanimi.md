# Vaka Çalışması: Marmara Gıda Dağıtım – Proje PUSULA

*Sürüm 1.0 · 30 Kasım 2026 · Tüm şirket, kişi ve rakamlar hayalidir.*

## Simülasyon kapsamı

Bu çalışmada Marmara Gıda Dağıtım A.Ş.'nin dijital dönüşüm projesi **PUSULA**, Proje Yöneticisi (Project Manager) ve İş Analisti (Business Analyst) rolüyle uçtan uca simüle edilmektedir. Şirket, kişiler ve rakamlar hayalidir; veriler sentetik olarak üretilmiştir.

| İlke | Açıklama |
| --- | --- |
| Paydaş görüşmeleri simüle edilir | Eksik bilgiler ilgili paydaşa (ör. CFO) sorularak tamamlanır. |
| Belge bilerek eksik bilgi içerir | Bazı hedefler ve ayrıntılar netleştirilmeyi bekler; bunlar Open Issues kaydında izlenir. |
| Fact / Assumption ayrımı | Vaka tanımındaki bilgi Fact, PM'in tahmini Assumption olarak ayrı kaydedilir. |
| Kararlar kayıt altına alınır | Her karar, risk ve değişiklik proje kayıtlarına (Decision / Risk / Change Log) yazılır. |
| Sıkıştırılmış takvim | Gerçekte 24 hafta sürecek proje 30 iş gününde simüle edilir. |

## Şirket profili

Marmara Gıda Dağıtım A.Ş., Bursa merkezli, paketli gıda ve içecek ürünlerini marketlere, restoranlara ve kafelere dağıtan orta ölçekli bir toptancıdır.

| Bilgi | Değer |
| --- | --- |
| Kuruluş | 2009, aile şirketi (ikinci kuşak yönetimde) |
| Merkez | Bursa (Nilüfer) |
| Çalışan | 140 kişi (38 saha satış temsilcisi, 46 depo/sevkiyat, 22 şoför, 34 ofis) |
| Depolar | 2 adet: Bursa Ana Depo, Kocaeli Aktarma Deposu |
| Ürün | \~2.400 SKU (stok kalemi), 60+ tedarikçi; ürünlerin \~%55'i son kullanma tarihli (SKT) |
| Müşteri | \~850 aktif müşteri: zincir olmayan marketler (%62), restoran/kafe (%28), kurumsal yemek firmaları (%10) |
| Yıllık ciro | \~620 milyon TL (2025) |
| Sipariş hacmi | Günde ortalama 380 sipariş satırı \~ 95 sipariş; Kasım–Aralık'ta \~%40 artış |
| Hedef | 2028 sonuna kadar Ege bölgesine (İzmir) açılmak; mevcut düzenle bu büyümeyi kaldıramayacakları düşünülüyor |

## Mevcut durum (AS-IS) ve sorunlar

Şirket bugün siparişten tahsilata kadar her işi Excel, WhatsApp ve eski bir muhasebe paketiyle yürütüyor; bu da stok, teslimat ve tahsilatta ölçülebilir kayıplara yol açıyor.

**Bugünkü sipariş akışı (Order-to-Cash):**

1. Saha satış temsilcisi siparişi müşteriden alır, WhatsApp'tan fotoğraf/mesaj olarak ofise atar.
2. Sipariş masası (3 kişi) siparişi Excel'e elle girer; stok olup olmadığını depoyu telefonla arayarak sorar.
3. Depo, yazdırılan listeye göre toplar (barkod yok); eksik ürün çıkarsa siparişten düşülür, müşteriye haber verilmez.
4. Şoför teslim eder, irsaliyeyi imzalatır, akşam ofise getirir.
5. Muhasebe, irsaliyelerden faturayı eski muhasebe paketinde keser (genelde 2–3 gün gecikmeli).
6. Tahsilatı saha temsilcisi ve muhasebe ayrı ayrı takip eder; ortak bir liste yok.

**Sorunlar (2025 yılı, şirket iç raporlarından):**

| Sorun | Ölçüm (Fact) | Etkisi |
| --- | --- | --- |
| Stok kayıtları ile fiziksel stok uyuşmuyor | Yıl sonu sayımında SKU'ların %11'inde fark | Satılabilir ürün "yok" görünüyor, yok olan ürün satılıyor |
| SKT'si geçen ürün imhası | Yılda \~9,2 milyon TL | Doğrudan zarar |
| Hatalı/eksik sipariş | Siparişlerin %6,5'inde müşteri şikayeti | İade ve müşteri kaybı |
| Geç teslimat | Teslimatların %14'ü söz verilen günden sonra | Zincir olmayan marketlerde kayıp |
| Geç fatura | Teslimden faturaya ortalama 2,6 gün | Tahsilat gecikiyor |
| Uzun tahsilat süresi | Ortalama tahsilat süresi (DSO) 78 gün | Nakit sıkışıklığı, banka kredisi kullanımı |
| Raporlama | Aylık yönetim raporu 4 iş günü sürüyor, 2 kişi Excel birleştiriyor | Yönetim geç ve güvenilmez veriyle karar veriyor |

## Proje tanımı

Proje PUSULA, sipariş–stok–teslimat–tahsilat sürecini tek bir ERP sistemine taşımayı ve yönetime günlük güncellenen bir BI paneli (dashboard) vermeyi amaçlar.

**Sponsor:** Genel Müdür Selim Karaca · **Proje Yöneticisi:** sen

**Kapsam (In Scope) – Faz 1:**

- Müşteri ve ürün ana verisi (Master Data): temizleme ve yeni sisteme aktarım
- Sipariş yönetimi: saha temsilcisinin siparişi tablet/telefondan girmesi
- Stok yönetimi: depo bazında stok, **lot ve SKT takibi**, barkodlu toplama
- Sevkiyat ve teslimat kaydı
- Fatura ve tahsilat takibi (müşteri bakiyesi, vadesi geçmiş alacaklar)
- Yönetim BI paneli: satış, stok/SKT ve tahsilat göstergeleri

**Kapsam dışı (Out of Scope):** satın alma/tedarikçi yönetimi, üretim, insan kaynakları ve bordro, genel muhasebe (mevcut paket kalır, faturalar entegrasyonla aktarılır), İzmir şubesi. Bunlar Faz 2'ye bırakılmıştır.

**Kısıtlar (Constraints):**

| Kısıt | Değer |
| --- | --- |
| Bütçe | 4,8 milyon TL (lisans, uygulama ortağı, donanım, eğitim dahil) |
| Süre | 24 hafta; başlangıç 4 Ocak 2027 |
| Canlıya geçiş (Go-live) | En geç 1 Ağustos 2027; Kasım–Aralık yoğun sezonu öncesi sistem oturmuş olmalı |
| İç ekip | BT Müdürü (1 kişi) + her departmandan 1 kilit kullanıcı (key user), haftada en fazla 1 gün |
| Dış ekip | ERP yazılım firmasının uygulama ortağı (implementation partner), 2 danışman |
| Operasyon | Proje boyunca sipariş ve teslimat durmamalı |

## Paydaşlar ve görüşme notları

Paydaşların beklentileri birbiriyle çatışıyor; paydaş haritası (Stakeholder Map) bu notlardan çıkarılacaktır.

| Paydaş | Rol | İlk görüşmede söylediği |
| --- | --- | --- |
| Selim Karaca | Genel Müdür, Sponsor | "İzmir'e açılmadan önce bu dağınıklığı bitirmeliyiz. Her sabah telefonumda dünkü satışı ve kimin bize borcu olduğunu görmek istiyorum." |
| Neslihan Aydın | Mali İşler Müdürü (CFO) | "Önceliğim tahsilat. Bütçe 4,8 milyon ve bunun üstüne çıkılmayacak. Muhasebe paketimize dokunulmasın." |
| Murat Şimşek | Satış Müdürü | "Temsilcilerim WhatsApp'la çok hızlı. Tablete sipariş girmek onları yavaşlatırsa satış düşer. Yoğun sezonda kesinlikle değişiklik istemem." |
| Hakan Yıldız | Depo ve Lojistik Müdürü | "Barkod gelirse çok iyi olur ama ekibim zaten eksik. Eğitime adam ayıramam. SKT'yi kimse takip etmiyor, çünkü takip edecek sistem yok." |
| Emre Koç | BT Müdürü (tek kişi) | "Sunucuları da yazıcıları da ben yönetiyorum. Bu projeye haftada en fazla 2 gün verebilirim. Müşteri listesinde aynı firma 3 farklı isimle kayıtlı." |
| Ayşe Demir | Sipariş Masası Sorumlusu (key user adayı) | "Günde 4 saatim WhatsApp'tan Excel'e kopyalamakla geçiyor. Sistem gelirse benim işim ne olacak, onu da merak ediyorum." |
| Danışman firma | ERP uygulama ortağı | "Standart süreçleri kullanırsanız 24 hafta yeterli. Her özel geliştirme (customization) süreyi ve maliyeti artırır." |
| Müşteriler | Marketler, restoranlar | Dolaylı paydaş: zamanında ve eksiksiz teslimat, doğru fatura bekliyorlar. |

**Dikkat:** Satış Müdürü'nün "yoğun sezonda değişiklik yok" talebi ile Genel Müdür'ün takvimi ve Depo Müdürü'nün eğitim kısıtı ileride karar gerektirecek.

## Mevcut veri ve sistemler

Veriler 4 farklı yerde ve farklı formatlarda duruyor; temizlik yapılmadan yeni sisteme aktarılamaz. Bu veri setlerini projede sentetik olarak biz üreteceğiz (bilerek "kirli" olacaklar).

| Veri | Nerede | Bilinen sorun |
| --- | --- | --- |
| Müşteri listesi | Muhasebe paketi + satışçıların Excel'leri | Mükerrer kayıt (aynı firma farklı isimlerle), eksik vergi no ve adres |
| Ürün listesi | Excel (depo) | Aynı ürüne farklı kodlar, birim karışıklığı (adet / koli) |
| Stok | Excel (depo, haftalık güncellenir) | Lot ve SKT bilgisi yok, depo bazında ayrım tutarsız |
| Siparişler | Excel (sipariş masası) | 2025'te \~34.000 sipariş; elle giriş hataları, boş teslim tarihleri |
| Faturalar ve tahsilat | Muhasebe paketi | Sipariş numarasıyla bağ kurulamayan faturalar |

**Projede kullanılan araçlar:** Jira (backlog ve sprint), ProjectLibre (Gantt ve kaynak planı), PostgreSQL veya MySQL (veritabanı), Python/Pandas (sentetik veri ve veri temizliği), Excel, Power BI (dashboard), GitHub (doküman ve sürüm yönetimi).

## Başarı ölçütleri (KPI)

Başlangıç değerleri (Baseline) belli, ancak hedeflerin bir kısmı bilerek belirlenmedi: bunlar ilgili paydaşlarla netleştirilecektir.

| KPI | Baseline (2025) | Hedef (canlıya geçişten 6 ay sonra) | Kimden netleştirilir |
| --- | --- | --- | --- |
| Stok doğruluğu (Inventory Accuracy) | %89 | %97 | Belirlendi |
| SKT kaynaklı imha | 9,2 milyon TL/yıl | Belirlenmedi | Depo Müdürü + CFO |
| Hatalı sipariş oranı | %6,5 | %2'nin altı | Belirlendi |
| Zamanında teslimat (OTIF) | %86 | Belirlenmedi | Satış Müdürü + Depo Müdürü |
| Teslimden faturaya süre | 2,6 gün | Aynı gün | Belirlendi |
| Ortalama tahsilat süresi (DSO) | 78 gün | Belirlenmedi | CFO |
| Aylık rapor hazırlama süresi | 4 iş günü | Belirlenmedi | Genel Müdür |
| Kullanıcı benimsemesi (Adoption) | — | Belirlenmedi | Satış Müdürü |

## 30 günlük yol haritası ve çıktılar

Projeyi 6 aşamada, günde \~3 saatle 30 günde bitiriyoruz; her aşamanın çıktısı GitHub reposunda ayrı bir klasöre girer.

| Aşama | Günler | Çıktılar |
| --- | --- | --- |
| 1. Başlatma | Gün 1–4 | Vaka özeti, Stakeholder Map, Project Charter |
| 2. İş Analizi | Gün 5–10 | AS-IS / TO-BE süreç akışı, BRD, user story'ler |
| 3. Planlama | Gün 11–15 | WBS, Gantt, Jira backlog, Risk Register |
| 4. Veri ve Uygulama | Gün 16–22 | ERD, sentetik veri üretimi, SQL veri temizliği |
| 5. BI ve Test | Gün 23–27 | Power BI dashboard, UAT test senaryoları |
| 6. Kapanış | Gün 28–30 | Lessons Learned, kapanış raporu |

Her aşama bir önceki onaylanmadan başlamaz (ör. Charter sponsor tarafından onaylanmadan analize geçilmez).

