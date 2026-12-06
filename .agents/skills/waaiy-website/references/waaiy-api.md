# Waaiy SDK rehberi

## Kurulum

PHP 8.4.1+ ve Composer 2 kullan. Temiz proje için `composer create-project laravel/laravel <proje> "^13.0" --no-scripts` çalıştır. Yeni projenin dizininde `composer require waaiy/api` çalıştır. Kararlı sürüm gerekli yöntemleri içermiyorsa yalnızca bu paket için `composer require waaiy/api:dev-master` kullan. Gerçek kurulu sürümü `composer show waaiy/api` ve `vendor/waaiy/api/src/API.php` üzerinden doğrula. Tam özellik kapsamını sağlayan sürümü `composer.lock` ile sabitle. SDK kurulumu engellenirse engeli bildir. Paket uygulamanın Waaiy istemcisidir.

Yeni projede `.env.example` içinden yerel `.env` oluştur ve `php artisan key:generate` çalıştır. Demo için `SESSION_DRIVER=file`, `CACHE_STORE=file` ve gerekiyorsa `QUEUE_CONNECTION=sync` kullan. Waaiy içeriği için yerel veritabanı gerektirme.

`Waaiy\API` istemcisini Laravel servis sağlayıcısında istek kapsamlı bağla. `WAAIY_MODE=demo` varsayılan olsun. Canlı modda `WAAIY_API_URL`, `WAAIY_PUBLIC_KEY`, `WAAIY_PRIVATE_KEY`, `WAAIY_USER_KEY` değerlerini Laravel config üzerinden al. İstemciye HTTPS origin ve `public_key`, `private_key`, `user_key` seçeneklerini ver. İncelenen SDK başında / bulunan yolları kendisi kurar. Kurulu sürümde URL davranışını doğrula. TLS doğrulamasını açık tut ve bağlantı zaman aşımı belirle. Anahtarları tarayıcıya, depoya, view modeline ve loglara taşıma.

## Özellik kapsamı

| Siteye bağlanacak işlev | Waaiy SDK yöntemleri ve kullanım |
| --- | --- |
| Site ayarları ve gezinme | `settings()`, `adjust(slug)`, `menuitems(slug, lang_id)`. Marka ve iletişim ayarlarını layout’a, iç içe menüyü gezinmeye bağla. |
| CMS sayfaları | `page(slug, lang_id)`. Yerelleştirilmiş slug ile sayfa rotası oluştur. |
| Blog | `blogcategories(parent_slug)`, `blogcategory(slug, page, limit, lang_id)`, `blog(slug, lang_id)`. Kategori ağacı, sayfalama ve detay rotaları oluştur. Liste gövdesinde `__BLOGS` kullanılır. |
| Katalog | `productcategories(parent_slug)`, `productcategory(slug, page, limit, lang_id)`, `product(slug, lang_id)`. Kategori, sayfalama ve ürün detayını bağla. Liste gövdesinde `__PRODUCTS` kullanılır. |
| Veri seti ve medya | `dataset(slug, limit, page)`, `media(id, media_url)`, `cover_image_or_first(content, media_url)`. Veri setini ana sayfadaki bir bileşene bağla. Güvenilir HTTPS medya adresi kullan. |
| Dil ve arayüz çevirileri | `languages()`, `set_lang(lang_id)`, `slug(content, lang_id)`, `informations(content, alan, lang_id)`, `translations()`, `translation_map(lang_id)`. URL’deki dili aktif dil listesiyle eşle ve dil değiştiricide doğru yerelleştirilmiş slug’ı kullan. |
| Çeviri kaydı | `translation_create(key, ceviriler, durum)`. Bilinen arayüz anahtarlarını yayınlamak için yetkili, elle çalıştırılan bir Artisan komutu sağla. Varsayılan dilin ID’siyle metin gönder ve mevcut çevirileri varsayılan olarak koru. `translation()` eksik anahtarda yazma yaptığı için ziyaretçi isteklerinde `translation_map()` ve yerel varsayılan kullan. |
| Form ve abonelik | `form_submit(form_slug, veriler)`, `subscribe(eposta, adi, dil_id)`. İletişim ve bülten için doğrulamalı site POST rotaları oluştur. |
| Yorumlar | `comments_tree(tip, icerik_id)`, `comment_add(tip, icerik_id, adi, eposta, mesaj, parent_id)`. CMS detayında onaylanan yorumları ve yanıtları göster. İçerik ID’sini sunucuda slug’dan çöz. Tipler `blog`, `sayfa`, `urun`. Gönderimden sonra moderasyon durumunu bildir. |
| SEO | `seo(content, lang_id)`, `jsonld(content, lang_id)`, `redirect_check(path)`, `sitemap()`, `sitemap_part(tip, sayfa)`, `robots()`. Meta, canonical, hreflang ve JSON-LD’yi detaylara bağla. Bilinmeyen içerik yolunda CMS yönlendirmesini değerlendir. Döngüleri ve geçersiz hedefleri engelle. Üç crawler rotasında doğru XML veya metin içerik tipini koru. Sitemap ve canonical yollarını site rotalarıyla eşle. |

Canlıda gereken ana menü slug’ı, veri seti slug’ı, form slug’ı, medya origin’i ve varsa kategori varsayılanlarını `.env.example` içinde belgele. API kaydı yoksa anlamlı boş durum kullan. Bulunamayan içerik için 404, bağlantı veya yetki sorunu için kontrollü hata göster. CMS HTML’ini izin listesiyle temizle. Etkileşimlerde CSRF, sunucu doğrulaması ve istek sınırı uygula. Test veya kurulum sırasında gerçek form, çeviri, abonelik ve yorum yazma işlemi yapma.

## Doğrulama

Demo isteklerini ve canlı mod yolunu ayrı çalıştır. SDK kurucusundaki `handler` seçeneği destekleniyorsa Guzzle sahte taşıyıcısını kullanarak gerçek SDK ile istek yolu, sorgu, üç yetki başlığı ve POST gövdesini doğrula. İçerik, yerelleştirme, etkileşim ve SEO gruplarını kapsa. Boş liste, 404 ve sağlayıcı hatasını da çalıştır. Çeviri okumasında POST çıkmadığını doğrula.
