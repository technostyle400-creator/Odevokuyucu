# Ödev Koçu (Android) – v5.0

Her dersten ödev / test sayfasının fotoğrafı yüklenir; sayfa **olduğu gibi yazıya dökülür**,
boşluklar cümlenin içinde doldurulur, **Kontrol Et** ile yanlışların yanına doğrusu yazılır ve
neden yanlış olduğu açıklanır.

- **Diller:** Türkçe / English / Русский (Ayarlar'dan seçilir; yapay zekâ açıklamaları da bu dilde gelir)
- **Arayüz:** Kotlin + Jetpack Compose (Material 3)
- **Sayfa okuma:** Fotoğraflar (en fazla 5) tek bir Claude çağrısıyla yapılandırılmış JSON'a dönüştürülür:
  `bolumler → maddeler → parcalar (metin | bosluk | secim)`, her boşluğun doğru cevabıyla.
- **Kontrol:** Birebir doğru olanlar internetsiz onaylanır; geri kalanlar tek bir Claude çağrısında
  değerlendirilir (eşdeğer cevaplar doğru sayılır), yanlışlara soruya özel açıklama döner.
- **Kayıt:** Room veritabanı; kontrol edilen her boşluk, toplam ve ders bazlı başarı.
- **Zorunlu güncelleme:** Uygulama her açılışta `https://odevkocu.atsbilisim.com/surum.json` dosyasını okur;
  `versionCode` yüklü sürümden büyükse kapatılamayan güncelleme penceresi çıkar, APK indirilip kurulur.

## v5.0 özellikleri
- **Yanlış defteri:** yanlışlar deftere düşer; doğru yapılınca çıkar.
- **Benzer 3 soru:** yanlış bir soru için aynı kuraldan yeni alıştırma üretir.
- **İpucu:** cevabı söylemeden yol gösterir. **Oku / Söyle:** sesli okuma (TextToSpeech) ve sesle cevap.
- **Puan, seri, 11 rozet**, **günlük hedef** ve akşam **hatırlatma bildirimi** (WorkManager).
- **Veli raporu** (metin paylaşımı veya PDF), **veli şifresi** (Ayarlar), **birden fazla çocuk profili**.
- **Fotoğraftaki resimlerin kırpılması** (Claude'dan piksel koordinatları), **PDF ödev yükleme**,
  WhatsApp vb. uygulamalardan **Paylaş** ile alma, **kayıtlı sayfalar** ve internetsiz kontrol.
- **Sunucu üzerinden kullanım:** telefonlarda API anahtarı gerekmez (aşağıya bakın).

## Sunucu (odevkocu.atsbilisim.com)
- `sunucu/api/index.php`: Claude API aracı. Uygulama kodunu doğrular, cihaz başına günlük istek sınırı uygular,
  yalnızca izinli modellere izin verir ve isteği Claude'a iletir.
- Gerçek API anahtarı web klasörünün **dışındaki** `~/odevkocu_config.php` dosyasındadır
  (`anthropic_key`, `uygulama_kodu`, `gunluk_limit`). hPanel → Dosya Yöneticisi ile düzenleyin.
- Uygulama kodu derlemede `gizli.properties` (git'te yok) dosyasından okunur: `uygulamaKodu=...`

## Yeni sürüm yayınlama
1. `app/build.gradle.kts` içinde `versionCode` ve `versionName` değerlerini artırın.
2. `./gradlew assembleRelease` (imza için `keystore.properties` + `keystore/odevkocu.jks` gerekir – git'te yoktur).
3. `app/build/outputs/apk/release/app-release.apk` dosyasını sunucuya `OdevKocu.apk` adıyla yükleyin.
4. `sunucu/surum.json` içindeki `versionCode` / `versionName` / `notlar` alanlarını güncelleyip sunucuya yükleyin.
   Telefonlar bir sonraki açılışta güncellemeye zorlanır.

> Önemli: Her sürüm **aynı imza anahtarıyla** imzalanmalıdır, yoksa güncelleme kurulamaz.
> Anahtarı güvenli bir yerde saklayın.

## Klasörler
- `app/` – Android uygulaması
- `sunucu/` – Sunucudaki indirme sayfası (`index.html`), `surum.json`, `.htaccess`

## Kurulum (kullanıcı)
1. https://odevkocu.atsbilisim.com adresinden APK'yı indirip açın ("Bilinmeyen kaynaklar" iznini verin).
2. **Ayarlar**: dil, Claude API anahtarı (console.anthropic.com) ve çocuğun adı.
3. **Ödev**: fotoğraf çek/seç → **Sayfayı Hazırla** → boşlukları doldur → **Kontrol Et**.
