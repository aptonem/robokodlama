# robokodlama.me yayınlama adımları

Bu klasördeki dosyalar sitenin kendisi. GitHub Pages ile ücretsiz yayınlanır.

## 1. GitHub'a yükle
1. github.com'da ücretsiz hesap aç (varsa giriş yap).
2. Sağ üstteki + > New repository. Adı: `robokodlama`. Public seç, Create repository.
3. Açılan sayfada "uploading an existing file" bağlantısına tıkla.
4. Bu klasörün İÇİNDEKİ her şeyi (fonts klasörü dahil) sürükleyip bırak. Commit changes.

## 2. Pages'i aç
1. Depoda Settings > Pages.
2. Source: Deploy from a branch. Branch: main, klasör: / (root). Save.
3. Custom domain kutusuna `robokodlama.me` yaz, Save.

## 3. Alan adını bağla (alan adını aldığın firmanın DNS ayarları)
Eski A kayıtlarını (park sayfası vb.) sil, şunları ekle:

| Tür   | Ad (Host) | Değer                    |
|-------|-----------|--------------------------|
| A     | @         | 185.199.108.153          |
| A     | @         | 185.199.109.153          |
| A     | @         | 185.199.110.153          |
| A     | @         | 185.199.111.153          |
| CNAME | www       | KULLANICIADIN.github.io  |

DNS'in yayılması birkaç saat (en fazla 24 saat) sürebilir. Sonra Settings > Pages'te
"Enforce HTTPS" kutusunu işaretle.

## 4. Google'a tanıt
1. search.google.com/search-console > Mülk ekle > Alan adı: robokodlama.me (DNS'e bir TXT kaydı ekletir).
2. Sitemaps bölümüne `sitemap.xml` yaz, gönder.
3. Site çocuklara yönelik olduğu için Search Console'daki "çocuklara yönelik işlem" (Tag for child-directed treatment) ayarıyla siteyi işaretle.

## Dosyalar
- index.html: oyun + veli/öğretmen bölümü
- gizlilik.html: gizlilik politikası
- ses/: seslendirme dosyaları (yoksa oyun tarayıcının sesiyle okur)
- CNAME, robots.txt, sitemap.xml, manifest.webmanifest, favicon.svg, icon-512.png, og.png

## Kaynak kod ve koruma
- `kaynak/` klasörü GitHub'a GİTMEZ (`.gitignore`). Okunur oyun kodu, bölüm üretici ve bölüm çözümleri orada.
- Oyunu değiştirmek için `kaynak/index.html` dosyasını düzenle, sonra:
  `cd kaynak && npm install && npm run build`
  Bu, kökteki `index.html` dosyasını karıştırılmış ve alan adına kilitli olarak yeniden yazar.
- Kilit: oyun sadece robokodlama.me, www.robokodlama.me, aptonem.github.io ve localhost'ta çalışır.
  Başka sitede açılırsa ya da başka bir sayfaya gömülürse "Bu oyunun orijinali: robokodlama.me" çıkar.
  Liste `kaynak/build.js` içindeki HOSTS satırında.
- `kaynak/` klasörünün yedeğini GitHub dışında bir yerde de tut (bilgisayar, Drive vb.); kaybolursa okunur kod gider.
- LICENSE: Tüm hakları saklıdır. Kopya görürsen barındıran firmaya telif (DMCA) şikâyeti gönderebilirsin.

## Sayfalar (SEO)
- index.html: oyun + veli/öğretmen bölümü
- ogretmenler.html: 3 ders planı, kodlama-nedir.html: veliler için yazı
- hakkimizda.html, iletisim.html, gizlilik.html, 404.html
- Bu sayfalar `python3 kaynak/pages.py` ile üretilir (metni orada düzenle, sonra çalıştır).
- İletişim e-postası: aptonem@gmail.com (kaynak/pages.py içinde).

## Geliştirme notları
- Bölümler `kaynak/index.html` içindeki `const LV=[...]` dizisinde. 1-22 elle yapıldı, 23-100 `kaynak/gen.js` ile üretildi (her bölüm çözücüyle doğrulanır).
- `const ALL_OPEN=true` şu an tüm bölümleri açık tutuyor. Sırayla açılan ilerleme için `false` yap ve build al.
- Sesler `ses/01.mp3 ... ses/92.mp3` olarak aranır; yoksa tarayıcının sesi kullanılır. Metinler: `kaynak/seslendirme-listesi.md`.
- Yerelde denemek için kök klasörde: `python3 -m http.server` ve http://localhost:8000
