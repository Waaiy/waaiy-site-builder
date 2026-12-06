---
name: waaiy-website
description: Tek bir site tarifinden sıfırdan çalışan Laravel sitesi üretir ve Waaiy Headless CMS özelliklerini waaiy/api Composer paketiyle bağlar.
---

# Waaiy ile site oluştur

Girdi, kullanıcının doğal dildeki site tarifidir. Tariften marka, dil, görsel yön ve bilgi mimarisini çıkar. Yalnızca site tarifiyle ilerle. API anahtarları ve CMS tanımları canlıya geçerken sunucu ortamından yapılandırılır.

1. Kullanıcı hedef belirtmediyse çalışma kökünde tarife uygun, kullanılmayan bir alt klasör seç. Temiz bir Laravel 13 uygulaması oluştur, Blade kullan ve `waaiy/api` paketini Composer ile çalışma zamanı bağımlılığı olarak kur. [SDK rehberindeki](references/waaiy-api.md) kurulum ve sürüm denetimini uygula.
2. Tarife özgü arayüzü, rotaları ve içeriği yaz. Ayarlar, menüler, sayfalar, blog, ürün kataloğu, veri setleri, medya, çok dillilik, çeviriler, formlar, abonelik, yorumlar ve SEO için rehberdeki SDK entegrasyonlarını tamamla. Her modüle uygulamada çalışan bir giriş noktası ver. Menüde ve ana sayfada sitenin tarifine uygun bölümleri göster. Diğer modüller ayarlar veya CMS içeriğiyle görünür hâle gelebilsin.
3. Aynı rotaları ve görünüm modellerini anahtarsız demo ve canlı modda kullan. Demo, yerel örnek veri ve etkileşim simülasyonuyla çalışsın. Canlı mod bütün Waaiy işlemlerini sunucudan paket aracılığıyla yapsın. CMS yapılandırması ve kimlik bilgileri için boş alanlarla `.env.example` sağla.
4. Projeyi çalıştır. Demo rotalarını ve canlı modda SDK üzerinden giden istekleri sahte taşıyıcıyla doğrula. Rehberdeki her özellik grubuna en az bir doğrulama ekle. Proje yolunu, çalıştırma komutunu, test sonucunu ve canlıda doldurulacak ayarları teslim et.

Kullanıcının yazacağı örnek prompt:

> İzmir’de bir seramik atölyesi için Türkçe ve İngilizce bir site yap. Krem zemin, toprak tonları ve büyük atölye fotoğrafları kullan. Ana sayfada yaklaşan atölyeleri öne çıkar. Katalog, atölye günlüğü ve iletişim sayfası ekle.
