# Hadi Bil sitesi · yeniden tasarım brifi (önce bunu oku, başka dosya okumana gerek yok)

Bu dal (`deneyim-taslak`) yayında değil. `main` dalına itilen her şey **anında** hadibilapp.com.tr'de yayınlanır (GitHub Pages, `.nojekyll`).
Bu yüzden: işi bu dalda yap, `main`'e itme. Yayını Yunus onaylar.

## Ürün
Hadi Bil: ücretsiz bilgi yarışması ve sınav hazırlık uygulaması (Android, iPhone, web).
- 69.948 soru (metinde "65.000’den fazla" yazılır), her sorunun açıklaması var. 8 genel kültür kategorisi + 35’ten fazla sınav (KPSS, YKS, LGS, 17 ÖABT alanı, AGS, ALES, DGS, YDS, YÖKDİL, TUS, DUS, ehliyet, İSG, SRC, ÖGG, SEGEM, SPL, hâkimlik, YÖS, IELTS, TOEFL, SAT).
- Modlar: bire bir düello (aynı 10 soru, hızlı olan kazanır), canlı yarış (10 kişiye kadar), özel oda (kod/QR), **Akşam Arenası** (her akşam 20:00, 100 kişi, 50 soru, tek yanlışta elenme), haftalık lig (Bakır, Bronz, Gümüş, Altın, Zümrüt, Yakut, Elmas, Efsane; puan satın alınamaz), günlük görevler, sınav denemeleri, Yanlışlarım.
- Hedef kitle: sınava hazırlanan öğrenciler ve öğretmen adayları (16–35), genel kültür sevenler. Türkçe, mobil ağırlıklı.

## Marka
- Renkler: gece #16123A (zemin), gece2 #211B52, mor #5B3DF5, mor2 #A897FF, turuncu #FF8A3D (ana düğme, gölgesi #C9621F), sarı #FFD84D (vurgu), lavanta #F4F2FB, yeşil #1F9D6B / #3DDC97 (doğru), kırmızı #E5484D (yanlış).
- Yazı: başlıklar Bricolage Grotesque 800, gövde Plus Jakarta Sans (ikisi de `yazi/yazi.css` ile siteden sunulur; dış font yükleme yok).
- Logo: `ikon-192.png`, yazı "hadi bil" küçük harf.
- Ses tonu: samimi, kısa, "sen" diliyle. Abartılı vaat yok.

## Başlangıç noktası
`deneyim.html` kaydırmalı bir prototip (tek dosya, bağımlılıksız): soru → düello → Arena (100 noktadan 1'e elenme) → lig merdiveni → sınav çipleri → indirme. Üzerine kur ya da daha iyisini yap.
Mevcut ana sayfa `index.html` + `site.css` (içerik kaynağı olarak kullanılabilir). Uygulama ekran görüntüleri: `ekran-1..6.webp`, tanıtım videosu `tanitim.mp4`.

## Kurallar (değişmez)
1. Yasal sayfalara (`gizlilik.html`, `kosullar.html`, `acik-riza.html`, `hesap-silme.html`, `yasal.html`) ve `oyna/` (web oyunu) klasörüne dokunma.
2. Her sayfada şu not görünür kalır: "Hadi Bil bağımsız bir uygulamadır; ÖSYM, MEB ya da başka bir resmî kurumla bağlantısı yoktur. Sorular sınav formatında özgün olarak hazırlanmıştır." (Google Play politikası.)
3. İndirme bağlantıları `indir.html?k=<kaynak>` biçiminde (kaynak sayımı için), mağaza bağlantıları: Play `https://play.google.com/store/apps/details?id=app.hadibil`, App Store `https://apps.apple.com/tr/app/hadi-bil/id6833868435`, web `oyna/`.
4. Sayılar uydurulmaz; yukarıdaki sayıları kullan. "Gerçek sınav sorusu", "resmî", "garantili" gibi ifadeler yok.
5. Performans: dış kütüphane gerekiyorsa tek ve küçük olsun (ör. GSAP + ScrollTrigger, sabit sürüm, cdnjs). Görseller webp, LCP < 2,5 sn, mobilde akıcı (60 fps hedefi; `transform`/`opacity` ile animasyon).
6. Erişilebilirlik: `prefers-reduced-motion` açıkken animasyonsuz son hâl; klavye odak görünür; metinler gerçek metin (görsel içinde yazı değil); kontrast AA.
7. SEO: `<title>`, `description`, `canonical`, Open Graph ve mevcut JSON-LD blokları korunur; `index.html`'deki `google-site-verification` ve `google-adsense-account` meta etiketleri silinmez.
8. Kişisel veri toplama, çerez, analitik betiği ekleme.

## Teslim
- Bu dalda değişiklik + telefon (390 px) ve masaüstü (1280 px) ekran kaydı ya da görüntüleri.
- Ne değişti, kısa liste. Yayın için Yunus'un onayını bekle.
