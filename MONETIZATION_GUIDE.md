# 💰 Kelime Düellosu - Para Kazanma Kurulum Rehberi

Bu rehber, oyununa **Reklam (AdMob)** ve **Uygulama İçi Satın Alma (In-App Purchase)** özelliklerini eklemek için gereken kimlik bilgilerini (ID/Key) nereden alacağını anlatır.

---

## 1. Google AdMob (Reklamlar İçin)

Reklam gösterip para kazanmak için **Google AdMob** hesabı açman lazım.

### Adım 1: Hesap Oluşturma
1. [apps.admob.com](https://apps.admob.com) adresine git ve Google hesabınla giriş yap.
2. Kayıt adımlarını tamamla.

### Adım 2: Uygulama Ekleme
1. Sol menüden **Uygulamalar > Uygulama Ekle**'ye tıkla.
2. Platformu seç (Android veya iOS).
3. "Uygulamanız desteklenen bir uygulama mağazasında listeleniyor mu?" sorusuna şimdilik **Hayır** de (Yayınlayınca Evet'e çevireceksin).
4. Uygulama adını gir: `Kelime Düellosu`.

### Adım 3: App ID Alma
1. Uygulama oluşunca sana bir **App ID** verecek. Şuna benzer: `ca-app-pub-3940256099942544~3347511713`
2. Bu kodu kopyala.

### Adım 4: Reklam Birimi (Ad Unit) Oluşturma
Bize "Ödüllü Reklam" (Rewarded Ad) lazım.
1. AdMob panelinde uygulamanı seç.
2. **Reklam Birimleri > Reklam Birimi Ekle**'ye tıkla.
3. **Ödüllü (Rewarded)** seçeneğini seç.
4. Birim Adı: `Odullu_Elmas_Kazan` gibi bir şey yaz.
5. Sana bir **Ad Unit ID** verecek. Şuna benzer: `ca-app-pub-3940256099942544/5224354917`
6. Bu kodu da kopyala.

---

## 2. Google Play Console (Satın Alma İçin)

Elmas satmak için **Google Play Geliştirici Hesabı** ($25 tek seferlik ücret) lazım.

### Adım 1: Ürün (Elmas) Oluşturma
1. [play.google.com/console](https://play.google.com/console) adresine gir.
2. Uygulamanı oluştur ve **Monetize (Para Kazanma) > Products (Ürünler) > In-app products (Uygulama içi ürünler)** menüsüne git.
3. **Create Product** de.
4. **Product ID** çok önemli! Kodla aynı olmalı. Şunları oluştur:
   - `gems_50`
   - `gems_100`
   - `gems_500`
5. İsimlerini ve fiyatlarını (örn: 19.99 TRY) gir ve kaydet.
6. Durumlarını "Active" yap.

---

## 3. Kodlara Nereye Yazacaksın?

Aldığın bu kodları projede şu dosyalara yazacağız:

### A. AdMob App ID
Bu dosya: `android/app/src/main/AndroidManifest.xml`

```xml
<meta-data
    android:name="com.google.android.gms.ads.APPLICATION_ID"
    android:value="BURAYA_ADMOB_APP_ID_GELECEK"/> 
```
*(Şu an test ID'si var, onu kendi ID'nle değiştireceksin)*

### B. Ad Unit ID (Reklam Birimi)
Bu dosya: `lib/services/ad_service.dart` (Henüz oluşturmadıysak oluşturacağız veya GameProvider içine ekleyeceğiz).

```dart
// Test ID'si yerine kendi aldığın ID'yi yazacaksın
final adUnitId = Platform.isAndroid
    ? 'ca-app-pub-SENIN_KODUN/SENIN_BIRIMIN'
    : 'ios_varsa_onun_kodu';
```

### C. Ürün ID'leri (Product IDs)
Kodda `games_50`, `games_100` gibi yazdığımız ID'ler, Google Play Console'da oluşturduklarınla BİREBİR AYNI olmalı.

---

**Önemli Not:**
Uygulamanı Google Play'e yüklemeden ve oradan indirmeden "Satın Alma" butonları çalışmaz (veya test kartı gerektirir). Ancak Reklamlar (AdMob) test cihazı tanımlayarak çalıştırılabilir.
