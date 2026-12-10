# MERMAID PWA — başlangıç paketi

## GitHub Pages'e yükleme
1. GitHub'daki `fishing` deposunda mevcut dosyaları yedekle.
2. Bu ZIP'i aç. İçindeki `index.html`, `style.css`, `app.js`, `manifest.webmanifest`, `sw.js` ve `assets` klasörünü deponun kök dizinine yükle. `index.html` kökte olmalı.
3. Settings → Pages → Deploy from a branch → `main` → `/(root)` seç.
4. Yayınlanınca `https://KULLANICI.github.io/fishing/` adresini Safari'de aç.
5. Safari Paylaş → Ana Ekrana Ekle.

## İçerik ve sınırlar
Bu bir ilk PWA iskeletidir; tam MERMAID ürünü değildir. Koyu Türkçe arayüz, Kemer bölge seçimi, OpenStreetMap haritası, Open-Meteo hava/deniz API denemesi, yerel av günlüğü ve JSON dışa aktarma bulunur. Skor yalnızca basit hava/rüzgâr/basınç göstergesidir; gerçek av olasılığı değildir. Harita işaretleri bölge merkezleridir, avlak/balık konumu değildir. Tür fotoğrafları ve batimetri katmanı henüz eklenmemiştir. Harita/API için internet gerekir. Kayıtlar bu cihazın tarayıcı depolamasında tutulur; Safari verileri silinirse kaybolabilir. JSON yedeği al. GitHub deposu herkese açık olabilir; kişisel kayıtlar depoya gönderilmez. Konum izni veya hesap kullanılmaz.
