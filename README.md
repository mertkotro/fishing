# Kemer Fishing Guide — İlk MVP

Bu sürüm iPhone Safari ve GitHub Pages üzerinde çalışacak bir PWA prototipidir.

## İçerik
- Göynük, Beldibi, Kemer Merkez, Kiriş ve Tekirova bölge seçimi
- Tarayıcı GPS izniyle en yakın bölgeyi seçme
- Open-Meteo hava ve Marine API üzerinden saatlik tahmin verileri
- Hava/deniz koşullarından türetilen açıklamalı olmayan, deneysel tür aktivite puanları
- Balık türü rehberi ve ekipman önerileri
- Av günlüğü: kayıtlar cihazın tarayıcı depolamasında tutulur
- PWA manifest ve service worker

## Önemli sınırlar
- Bu MVP balık sürülerini canlı olarak tespit etmez. Aktivite puanı meteoroloji, deniz durumu, saat ve genel mevsimsel varsayımlara dayalı bir prototip puanıdır; doğrulanmış yakalama olasılığı değildir.
- Beş konum yaklaşık bölge merkezleridir. Harita noktaları avlanmaya izin verilen noktaları göstermez.
- Balık türlerinin bölge bazında varlığı henüz bilimsel/yerel kayıtlarla doğrulanmadı.
- Türlerin yasal boy, kota ve yasakları bu sürümde kesin değer olarak sunulmaz. 2026 güncel mevzuatı ayrıca işlenmelidir.
- Hava ve deniz tahminleri internet gerektirir. Av günlüğü aynı cihaz ve aynı tarayıcıda saklanır; Safari verileri silinirse kayıtlar kaybolabilir. Dışa aktar düğmesiyle yedek alın.
- Canlı kullanıcı av raporları, ortak sunucu ve doğrulama sistemi gerektirir; ilk MVP'de yoktur.

## iPhone üzerinden GitHub Pages yayınlama
1. ZIP'i iPhone Dosyalar uygulamasına indir ve klasöre çıkar.
2. GitHub'da yeni, Public bir repository oluştur.
3. Repository içindeki **Add file → Upload files** seçeneğiyle klasörün içindeki dosyaları yükle: `index.html`, `manifest.json`, `sw.js`, `icon.svg`, `README.md`.
4. Commit changes yap.
5. Repository → Settings → Pages bölümünde **Deploy from a branch** seç; `main` ve `/ (root)` seçip Save'e dokun.
6. GitHub Pages adresi hazır olduğunda iPhone Safari'de aç.
7. Paylaş → Ana Ekrana Ekle.

## Veri kaynakları
- Open-Meteo Weather API: https://open-meteo.com/en/docs
- Open-Meteo Marine API: https://open-meteo.com/en/docs/marine-weather-api

API kullanım koşullarını ve ticari kullanım şartlarını yayına almadan önce kontrol edin.
