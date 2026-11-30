# Kişisel Web Sitesi

Bu repo, [kaayra2000.github.io](https://kaayra2000.github.io) adresinde GitHub Pages ile yayınlanan kişisel sitenin kaynaklarını içerir. Site tek sayfalık, derleme gerektirmeyen saf HTML ve CSS'tir.

## İçerik

- Hakkımda, deneyim, eğitim, yayınlar, öne çıkan projeler ve eğitmenlik bölümleri
- Türkçe ve İngilizce CV indirme bağlantıları (`assets/cv_tr.pdf`, `assets/cv_en.pdf`)
- Sistem temasına göre otomatik açık/koyu görünüm

## Dizin Yapısı

- `index.html`: sayfa içeriği
- `style.css`: stiller
- `assets/`: profil fotoğrafı ve CV PDF dosyaları

## Yerel Çalıştırma

```bash
python3 -m http.server 8000
```

Ardından `http://localhost:8000` adresi açılır. `main` branch'ine gönderilen değişiklikler GitHub Pages tarafından yayınlanır.
