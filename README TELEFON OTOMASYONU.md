# 🔋 Samsung Galaxy S22 — Batarya, Vardiya ve Akıllı Bağlantı Otomasyonları

Bu depo (repository), **Samsung Galaxy S22** cihazında **Modes and Routines** kullanılarak oluşturulan; gece vardiyası çalışma düzenine, gündüz uykusuna, spor salonu rutinine ve yoldayken kesintisiz iletişim ihtiyacına göre optimize edilmiş pil tasarrufu ve bağlantı otomasyonlarını içerir.

---

## 🎯 Sistemin Temel Amaçları
* **Maksimum Pil Tasarrufu:** Wi-Fi bağlıyken mobil veriyi kapatmak, dışarıdayken yalnızca ihtiyaç duyulan uygulamalar açıldığında veya belirli yol saatlerinde mobil veriyi devreye sokmak.
* **Batarya Sağlığını Korumak:** Gündüz uyku saatlerinde yavaş şarj (Fast Charging kapalı) ve tam güç tasarrufu sağlamak.
* **Kesintisiz Ulaşılabilirlik:** İş-ev arası yol saatlerinde ve hafta sonu spor geçişlerinde WhatsApp aramaları/mesajları için interneti otomatik aktif tutmak.
* **Çakışmasız Çalışma:** Farklı Wi-Fi ağları, konum servisleri ve uygulama tetikleyicileri arasındaki döngüleri engellemek.

---

## ⚙️ Aktif Rutinler (Modes and Routines)

### 1. Ağ ve Mobil Veri Yönetimi

#### 🏠 Ev Wi-Fi Bağlantısı (`Home Wi-Fi Connected Mobile Off`)
* **If (Koşul):** Wi-Fi network → *Ev Ağı (Connected)*
* **Then (Eylem):** Mobile data → *Off*

#### 🏢 İş Yeri Wi-Fi Bağlantısı (`Work Wi-Fi On Data Off`)
* **If (Koşul):** Wi-Fi network → *Admin / İş Ağı (Connected)*
* **Then (Eylem):** Mobile data → *Off*

#### 📱 Uygulama Bazlı Akıllı Mobil Veri (`Apps Opened Data On Vice Versa`)
* **Mantık:** Tüm koşulların aynı anda sağlanması gerekir (*When all conditions below are met*).
* **If (Koşullar):**
  * App opened → *İnternet gerektiren uygulamalar (WhatsApp, Spotify, Maps, Chrome vb. — Samsung Notes hariç)*
  * Wi-Fi network → *Disconnected*
* **Then (Eylem):** Mobile data → *On*
* **When routine ends:** Mobile data → *Off* (Uygulama kapatıldığında veri kesilir)

---

### 2. Yol ve Ulaşılabilirlik Rutinleri (Acil Durum & WhatsApp Çağrıları)

#### 🛣️ Hafta İçi Yol — Pazar–Çarşamba
* **If (Koşullar):**
  * Wi-Fi network → *Admin (Disconnected)*
  * Time period → *21:30 - 22:50 (Pazar, Pazartesi, Salı, Çarşamba)*
* **Then (Eylem):** Mobile data → *On*

#### 🛣️ Hafta İçi Yol — Perşembe–Cuma
* **If (Koşullar):**
  * Wi-Fi network → *Admin (Disconnected)*
  * Time period → *17:30 - 18:50 (Perşembe, Cuma)*
* **Then (Eylem):** Mobile data → *On*

#### 🏋️ Hafta Sonu Spor Yolu — Cumartesi
* **If (Koşullar):**
  * Wi-Fi network → *Ev Ağı (Disconnected)*
  * Time period → *13:00 - 19:00 (Cumartesi)*
* **Then (Eylem):** Mobile data → *On*

---

### 3. Uyku, Şarj ve Pil Koruması

#### 😴 Gündüz Uykusu & Yavaş Şarj (`Uyurken Fast Charging Yapma`)
* **If (Koşullar):**
  * Charging status → *Charging*
  * Time period → *Gündüz uyku saat aralığı*
* **Then (Eylemler):**
  * Fast charging → *Off*
  * Power saving → *On*
  * Always On Display → *Off*
  * Adaptive brightness → *Off* & Brightness → *%5*
  * Sound mode and volume → *Mute*
  * Auto sync → *Off*
  * Mobile data → *Off*

#### 🪫 Kritik Pil Koruması (`Battery Level Under 35% Save Power`)
* **If (Koşul):** Battery level → *Below %35*
* **Then (Eylem):** Power saving → *On*

---

### 4. Spor Salonu ve Günlük Yardımcılar

#### 🚪 Spor Salonu Kapı Geçişi (`MAC+ Opened Bluetooth Off`)
* **If (Koşul):** App opened → *MAC+*
* **Then (Eylem):** Bluetooth → *Off*

#### 🗑️ Galeri Çöp Kutusu Hatırlatıcısı
* **If (Koşul):** Time period → *Belirlenen gün ve saat*
* **Then (Eylem):** Show custom notification → *"Çöp kutusunu boşalt"*

---

## 🛠️ Sistem ve Uygulama İçi Optimizasyonlar

* **Spotify Arka Plan İzni:** `Settings > Apps > Spotify > Battery > Unrestricted` (Ekran kilitliyken kesintileri önlemek için).
* **WhatsApp Otomatik Medya İndirme:** `WhatsApp > Settings > Storage and data > Media auto-download` altında *Mobile data*, *Wi-Fi* ve *Roaming* için tüm otomatik indirmeler kapalı.
* **Ekran Görüntüsü Temizliği:**
  * Sistem ayarı: `Settings > Advanced features > Screenshots and screen recorder > Delete after sharing (On)`.
  * **MacroDroid Makrosu:** *Trigger:* `Screen Off` → *Action:* `File Operation > Delete (DCIM/Screenshots/*)`.
