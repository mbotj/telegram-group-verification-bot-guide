# Telegram Grup doğrulama botu · Kullanım kılavuzu

[简体中文](../README.md) · [English](en.md) · [العربية](ar.md) · [Español](es.md) · [Français](fr.md) · [हिन्दी](hi.md) · [Bahasa Indonesia](id.md) · [日本語](ja.md) · [한국어](ko.md) · [Português](pt.md) · [Русский](ru.md) · [ไทย](th.md) · **Türkçe** · [Tiếng Việt](vi.md) · [繁體中文（香港）](zh-HK.md) · [繁體中文（台灣）](zh-TW.md)

Telegram ve web'de grup izinleri, anahtar kelimeler, selamlamalar, paylaşılan önayarlamalar ve oturum açma ve kapatma yönetin. Erişim sahibi ve yönetici izinlerine bağlıdır.

[Ürün sayfası](https://krgbot.com/intl/tr/bots/groupguard?utm_source=github&utm_medium=referral&utm_campaign=krg_handbooks&utm_content=groupguard_tr) · [@KRGBOT](https://t.me/KRGBOT?start=ref_github) · [Tüm botlar](https://github.com/mbotj/krgbot-telegram-bot-guides/blob/main/languages/tr.md)

## Özellikler

- Kesin veya kısmi anahtar kelime eşleşmesi, çoklu cevaplar, uygun roller ve etkinleştirme durumunu ayarlayabilirsiniz.
- Beşe kadar hoş geldin mesajını ayrı içerik, medya, düğmeler ve silme gecikmeleri ile ayarlayabilirsiniz.
- Sözcük anahtarlarını ve hoş geldin önayarlarını kaydet ve canlı güncellemeler için bağlantı gruplarını oluştur.
- Açılan ve kapanan oturumlar için metin ve resimleri ayrı ayrı ayarlayınız. Grup eylemlerini elle kaydet, önizle ve çalıştır.
- Grup ayrıntılarını ve bot izinlerini kontrol edin, mesajları sabitleyin, davet bağlantılarını oluşturun veya yenileyin ve bilgiyi yeniden yükleyin.
- Sahip, yönetici kimliklerini ve küresel başlatma mesajını yönetir. Yöneticiler sadece kendilerine ait grupları yönetirler.

## Kullanım kılavuzu

### 1. Günlük işlemler

Grup oluşturma girişinden ana bota girip talimatla klonlayın, grup yönetim anahtarıyla giriş yapın. Kendi botunuzu gerekli yönetici izinleriyle ekleyin. Grup sahipliği gerçek Telegram sahibinden doğrulanır. Sahip Telegram UID ile yönetici ekler/kaldırır ve web hesaplarını gerçek UID ile bağlar. Yöneticiler yalnızca yetkili grupları yönetir, yönetici ekleyemez veya genel başlangıcı değiştiremez. Grup kontrolü yalnızca doğrulamayı yeniler; kaldırma bu örneğin grup ayarını ayırır.

### 2. Mesajlar ve ayarlar

Tam anahtar kelime tüm mesajla, bulanık eşleşme içerilen metinle eşleşir. Yönetici yanıtı tetikleyici kimliğini seçin. Çok gruplu önayardan önce tek grupta test edin. Her kelimede bağımsız yanıtlar: tam/bulanık, herkes/yönetici, etkinlik, metin, düğme ve medya. En çok beş karşılama, ayrı temizleme saniyeleri; 0 korur. Canlı bağlı önayar düzenlemesi tüm bağlı grupları etkiler. Silme bağ adını tutar ama kelime ve karşılamayı durdurur; aynı adla yeniden oluşturmak etkinleştirir. Temizleme ve toplu tam işlemlerde kapsamı kontrol edip onaylayın. Ders başı/sonu metin, resim ve düğmelerini ayrı ayarlayın. Elle çalıştırmadan kaydedip önizleyin ve onaylayın; mevcut bağımsız susturmalar korunur. Resim 10 MiB; animasyon, video, belge, ses ve sesli mesaj 50 MiB; örnek toplamı 100 MiB. Yükleme sonrası önizleyin, bot ID otomatik bağlanır; bu örneğin kayıtlı medyasını kullanabilirsiniz. http, https, tg veya özgün callback düğmeleri satırla eklenir; gelişmiş düzenleme iki boyutlu JSON korur. Özgün kurallar başlangıç/ders ayarını saklar ama JSON düğmelerini göstermez. Normal emoji var, premium özel Emoji yok.

### 3. Kontrol ve izinler

Örnek, hedef grup ve izinleri denetleyin. Sabitleme, davet ve hak değişimi kendi Telegram izinlerini ister; başarılı kayıt/bağ güncel izni kanıtlamaz. Grup kayıpsa bot üyeliği ve gerçek sahibi kontrol edip yeniden denetleyin. Sabitleme gerçek grup mesaj ID ister. Geçici davet, davet güncelleme ve reload kullanılabilir. Kuyruk Telegram teslim sonucunu bekler, başarı değildir. Belirtilen onay metniyle sıfırlama yalnızca bu örneğin grup ayarlarını temizler, diğer örnekleri veya platform hesaplarını etkilemez. Hata taslağı korur; çakışmada yeniden okuyup kontrol ederek kaydedin.

## Sık sorulan sorular

### Grupları kim yönetebilir?

Sahip, küresel başlangıç mesajını, yönetici erişimini ve web hesapları ve gerçek Telegram kullanıcı kimlikleri arasındaki bağlantıları yönetir. Yöneticiler sadece kendilerine ait grupları yönetirler.

### Basın sözcükleri ve selamlamalar da dahil olabilir mi?

Bu örneğinden medyayı yükle veya tekrar kullan. Kaydet ve önizle. Düğme desteği değişir. Başlatma mesajları ve oturum açma ve kapatma mesajları JSON düğmelerini göstermez.

### Önayardaki değişiklikler hangi grupları etkiler?

Değişiklikler derhal uygulandığı için düzenlemeden önce bağlantılı tüm grupları kontrol edin. Bir önayar silildiğinde adı bağlantılı olarak kalır. Aynı isimle yeniden oluşturmak onu tekrar etkinleştirir.

### Neden bir davet bağlantısı yapıştırma veya oluşturma başarısız oldu?

Botun hala grupta olup olmadığını ve gerekli yönetici izinlerine sahip olup olmadığını kontrol edin. ID mesajı hedef gruba ait olmalı. Ayarları kaydetme Telegram izinlerini sağlayamaz.
