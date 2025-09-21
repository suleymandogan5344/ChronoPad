<img width="1024" height="1024" alt="banner" src="https://github.com/user-attachments/assets/af50ce45-7a50-4680-bc5f-f8fb13ac34c0" />

# 📖 ChronoPad – Skill Queue Engine

**Adil PK için Devrim**

---
# 📖 Önyazı

Yaklaşık **18 yıllık MMORPG deneyimim** boyunca, oyun dünyasında oyuncuların adil olmayan avantajlar elde etmesine sebep olan yüzlerce farklı mekanik ve bug gözlemledim. Bu süreçte en çok dikkatimi çeken sorunlardan biri, **Knight Online ve benzeri MMORPG’lerdeki skill kullanımı mekanikleri** oldu.

Donanım gücü, internet hızı, üçüncü parti yazılımlar, hatta özel olarak üretilmiş “pedal” donanımları bile oyuncuların başarıya ulaşmasında belirleyici hale geldi. Bu, oyunun özündeki **adalet ve rekabet ruhunu zedeleyen** bir durumdu.

Uzun süren araştırmalar, deneyler ve oyun içi gözlemlerimin sonucunda **ChronoPad – Skill Queue Engine** sistemini geliştirdim. Bu sistem, yıllardır süregelen pedal, makro ve lag sorunlarını kökten çözecek; hem PC hem mobil oyuncuları eşit şartlarda buluşturacak bir **devrim niteliğinde** yaklaşımdır.

Ben bu sistemi tasarlarken biliyordum ki; **ileride mutlaka taklit edilecek.** Bu nedenle, fikrin ve tasarımın ilk kez bana ait olduğunu gösterebilmek için bu dokümantasyonu oluşturuyorum. Buradaki içerik, commit tarihi ile birlikte **benim keşfimi ve öncülüğümü tescil edecek bir kayıt** niteliğindedir.

ChronoPad’in MMORPG dünyasında **yeni bir standart** olacağına inanıyorum. Bu doküman, hem gelecekteki geliştiricilere rehber olması hem de bu fikri ilk ortaya koyan kişi olarak **bana ait olduğunun kanıtı** olması için hazırlanmıştır.

— Süleyman Doğan, 21.09.2025

---

## 🎯 Problem Tanımı – Eski Sistem

* **Direkt tetikleme:** Oyuncu skill tuşuna bastığında istemci paketi anında sunucuya iletir.
* **Cast/Animasyon manipülasyonu:** CastTime ve ReCastTime, animasyon kırma/iptali ile atlanabilir.
* **Combo:** Oyuncular animasyonu keserek skill spam yapar, bu bir bug iken zamanla özellik olarak benimsendi.
* **Donanım bağımlılığı:** FPS yüksekse, işlemci hızlıysa veya pedal/makro kullanılıyorsa saniyede çok daha fazla skill basılabiliyor.
* **Ping avantajı:** Sunucuya fiziksel olarak yakın olan veya hızlı hat kullanan oyuncular diğerlerini haksız yere domine ediyor.
* **Adaletsizlik:** Donanım ve yazılım, karakterin kılıcı/armoru gibi “oyun dışı item” haline geliyor.

---

## 🚀 Çözüm – Yeni Sistem (ChronoPad)

ChronoPad ile skill sistemi yeniden tasarlandı:

* Tuşa hızlı basmak önemsiz hale geldi.
* Skill periyotlarını ve zaman dizilimini **motor ve sunucu deterministik olarak belirler**.
* Oyuncu sadece **doğru skill sırasını kuyrukta biriktirir**.
* Kuyruk periyodik olarak **toplu (bulk) paketler** halinde sunucuya gönderilir.
* Sistem, **ping ve jitter değerine göre zamanlamayı ayarlayarak lagı sıfırlar**.
* Mobil ve PC oyuncuları aynı şartlarda savaşır.
* Pedal ve makro hiçbir üstünlük sağlamaz.

---

## 🏗️ Sistem Mimarisi

### 1. **Input Collector (Girdi Toplayıcı)**

* Kullanıcıdan gelen **buton, joystick, swipe hareketleri** toplanır.
* Mobil gamepad UI, PC klavye veya telefon → PC gamepad aplikasyon bağlantısı desteklenir.
* Tüm girdiler **“skill event”** olarak kuyruk yapısına aktarılır.

---

### 2. **Skill Queue Manager (Kuyruk Yöneticisi)**

* Skill’ler **FIFO kuyruğu** içinde tutulur.
* **Aynı skill tekrarında**: `castTime + reCastTime` uygulanır.
* **Farklı skill tekrarında**: sadece `castTime` uygulanır.
* Kuyruk ≤ RTT analiz süresi eşiğinin altında ise anında commit edilir.
* Kuyruk > RTT analiz süresi eşiğinin üstünde ise aşan kısmı bulk paketlenerek gönderilir.
* Aynı skill ardışık ise `count` parametresiyle birleştirilir.

---

### 3. **Sync Engine (Lag Kompanzasyon Motoru)**

* RTT (Round Trip Time) ölçülerek **dinamik delay hesaplama** yapılır.
* Ping/jitter değerine göre skill’ler arası delay yeniden düzenlenir.
* Sonuç: **200ms pingli oyuncu ile 20ms pingli oyuncu aynı hızda skill basar.**

---

### 4. **Server Commit Handler (Sunucu İşleyici)**

* İstemciden gelen **toplu kuyruk paketlerini** işler.
* Tüm oyuncuların skill dizilimi **deterministik aynı sırada** uygulanır.
* Sunucu otoriterdir (server authoritative), client manipülasyon yapamaz.

---

### 5. **UI & Accessibility Layer (Arayüz ve Erişilebilirlik Katmanı)**

* Mobil kullanıcılar için **yüksek hassasiyetli octagonal swipe, toggle, spam butonları**.
* Geleneksel butonlar + sürükle-bırak skill paneli.
* UI tamamen kişiselleştirilebilir.
* Mobil uygulama → PC’ye bağlanarak gamepad olarak kullanılabilir.

---

## 🔒 Avantajlar

* **Donanım eşitliği:** FPS, CPU, ekran kartı farkı önemsiz.
* **Hilesiz oyun:** Pedal, makro, 3rd party program etkisiz.
* **Lag yok:** Gelecek skill seti önden commit edilerek gecikme sıfırlanır.
* **Mobil/PC uyumu:** Farklı platformlar eşit şartlarda.
* **Adalet:** PK artık sadece strateji ve doğru skill sırasına bağlı.

---

## 🌍 İnovasyon – Mobil Gamepad Entegrasyonu

ChronoPad sadece yeni bir skill sistemi değil, aynı zamanda bir **oyun içi donanım inovasyonudur**:

* ChronoPad gamepad aplikasyonu yüklü mobil cihaz → PC’ye bağlanarak **ikinci ekran gamepad** olarak kullanılabilir.
* Özellikle 20+ skill kombinasyonu gerektiren sınıflar için ideal.
* Mobil uygulama → PC’ye gamepad olarak bağlanma özelliği sadece 3. parti yazılımlarda vardır. Bu özelliği kendi bünyesinde geliştirip oyuncularına sunan ilk MMORPG **KO1**dir.

---

## 📌 Sonuç

ChronoPad, MMORPG’lerde skill kullanımını kökten değiştiren, **adil PK için devrim** niteliğinde bir sistemdir.

* Donanım avantajları tarihe karışır.
* Lag sıfırlanır.
* Pedal ve makro çağı kapanır.
* Strateji ve beceri tek belirleyici olur.

**“PK artık sadece zekâ ve stratejiye bağlı.”**

---







