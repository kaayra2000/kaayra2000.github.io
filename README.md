# Kişisel Web Sitesi

Bu repo, GitHub Pages üzerinde yayınlanan kişisel web sitesinin kaynaklarını
içerir. Site saf HTML, CSS ve JavaScript ile hazırlanmıştır; ek bir derleme
aracı gerektirmez.

## Özellikler

- Hakkımda ve oyunlar sayfaları
- Türkçe ve İngilizce CV bağlantıları
- Açık, orta açık, orta koyu ve koyu tema seçenekleri
- JavaScript ile dinamik sayfa yükleme
- Masaüstü ve mobil ekranlara uyumlu temel arayüz

## Dizin Yapısı

- `index.html`: giriş sayfası ve navigasyon
- `html/`: sayfa içerikleri ve küçük tarayıcı oyunları
- `css/`: tema ve yerleşim stilleri
- `js/`: sayfa yükleme, tema ve yardımcı fonksiyonlar
- `assets/`: Türkçe ve İngilizce CV PDF dosyaları
- `data.json`: profil bilgileri

## Yerel Çalıştırma

Tarayıcıların yerel dosya kısıtlamalarına takılmamak için basit bir HTTP
sunucusu kullanılabilir:

```bash
python3 -m http.server 8000
```

Ardından `http://localhost:8000` adresi açılır.

`main` branch'ine gönderilen değişiklikler GitHub Pages tarafından yayınlanır.
