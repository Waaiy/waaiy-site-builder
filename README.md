# Waaiy Site Builder

Site fikrini bir kodlama ajanına anlat. Ajan sıfırdan bir Laravel ve Blade projesi oluşturur, `waaiy/api` Composer paketini kurar ve siteyi Waaiy Headless CMS'e bağlar.

## İlk siteni oluştur

1. Bu klasörü kodlama ajanının çalışma alanı olarak aç.
2. İstediğin siteyi doğal dille tarif et. Kullanıcıdan istenen tek girdi site tarifidir.
3. Ajan, aksi belirtilmedikçe siteyi bu klasörün altında yeni bir proje dizinine yazar. Teslimde proje yolunu, çalıştırma komutunu ve doğrulama sonucunu verir.

> İzmir'deki seramik atölyem için Türkçe ve İngilizce bir site yap. Krem zemin ve toprak tonları kullan. Ana sayfada yaklaşan atölyeleri öne çıkar. Katalog, atölye günlüğü ve iletişim sayfası ekle.

Proje üretmek ve çalıştırmak için dosyalara ve terminale erişebilen bir ajan, PHP 8.4.1+ ve Composer 2 gerekir. İlk kurulumda Composer'ın paket kaynaklarına erişimi gerekir.

## Ajanlar

| Ajan | Proje yönergesi |
| --- | --- |
| Codex ve Cursor | [AGENTS.md](AGENTS.md) |
| Claude Code | [CLAUDE.md](CLAUDE.md) |
| Gemini CLI | [GEMINI.md](GEMINI.md) |
| GitHub Copilot | [Copilot yönergeleri](.github/copilot-instructions.md) |
| Windsurf | [Windsurf kuralı](.windsurf/rules/waaiy-website.md) |

Ajan proje yönergelerini otomatik yüklemiyorsa site tarifinden önce [AGENTS.md](AGENTS.md), [skill](.agents/skills/waaiy-website/SKILL.md) ve [SDK rehberini](.agents/skills/waaiy-website/references/waaiy-api.md) çalışma bağlamına ekle.

## Waaiy özellikleri

- Site ayarları, menüler ve CMS sayfaları
- Blog ve ürün kataloğu, kategori ağaçları ve sayfalama
- Veri setleri, medya, çok dilli rotalar ve arayüz çevirileri
- İletişim formları, bülten aboneliği ve moderasyonlu yorumlar
- SEO meta alanları, canonical, hreflang, JSON-LD, yönlendirmeler, sitemap ve robots.txt

Ajan, görünür bölümleri site tarifine göre seçer. Diğer modüller CMS içeriği veya proje ayarlarıyla etkinleştirilebilir.

## Demo ve canlı bağlantı

Üretilen proje `WAAIY_MODE=demo` ile anahtarsız çalışır. Yerel örnek içerik gösterir ve form, abonelik ve yorum gönderimlerini simüle eder. Ajan projeyi hazırladıktan sonra proje dizininde `php artisan serve` ile çalıştırabilirsin.

Canlı içerik için **üretilen projenin** sunucu ortamında şu değişkenleri ayarla.

```dotenv
WAAIY_MODE=live
WAAIY_API_URL=
WAAIY_PUBLIC_KEY=
WAAIY_PRIVATE_KEY=
WAAIY_USER_KEY=
```

API adresini HTTPS olarak, anahtarları aynı Waaiy sitesine ait değerlerle doldur. Projenin `.env.example` dosyasında belirtilen menü, veri seti, form, medya ve kategori ayarlarını kendi Waaiy içeriğine göre tamamla. Anahtarları sunucuda tut. Tüm Waaiy çağrıları sunucudaki `waaiy/api` paketi üzerinden yapılır.
