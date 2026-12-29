# Türk Masalları Kütüphanesi

Sekiz Türk masalını okuma, metin analizi ve canlı ansiklopedi bilgisiyle bir araya getiren tek sayfalık web sitesi.

**Hazırlayan:** Osman Kemal Altay
**Ders:** Programlamaya Giriş, final projesi

![Keloğlan masallarının kelime bulutu](keloglan_bulut.png)

## Sitede neler var?

- **Masal Fermanları:** Üç türde sekiz masal. Arama, türe göre filtreleme, okundu işareti ve gece modu.
- **Metin Analizi & Figürler:** Tıklayınca kelime bulutuna dönüşen silüetler, grafikler ve yorumları.
- **Folklor Ansiklopedisi:** Türkçe Wikipedia'dan canlı bilgi.

## Metin analizi

Analiz, Google Colab'da Python ile yapıldı: `turk_masallari_analiz.ipynb`

| Çalışma | Kütüphane |
|---|---|
| Metin temizleme ve kelimelere ayırma | NLTK, re |
| Kelime sıklığı | Pandas, Matplotlib |
| Anahtar kelime çıkarımı (TF-IDF) | scikit-learn |
| Masalların karşılaştırılması | scikit-learn, Seaborn |
| Kelime bulutları | WordCloud, Pillow |

Öne çıkan sonuçlar:

- En sık geçen kelimeler "Keloğlan" ve "yılan" (8'er kez).
- "Sihirli" 6 kez geçiyor ama 5 masalda ortak olduğu için ayırt edici değil.
- Birbirine en çok benzeyen iki metin, iki Keloğlan masalı.

Metinler kısa özetler olduğu için (toplam 447 kelime) sonuçlar kesin değil, bir eğilim gösterir.

## API

Site, [Türkçe Wikipedia](https://tr.wikipedia.org) API'sini kullanır. API ücretsizdir ve anahtar gerektirmez.

1. Seçilen başlık için `/api/rest_v1/page/summary/` adresine istek gönderilir.
2. Gelen JSON verisinden başlık, özet, resim ve bağlantı alınıp sayfada gösterilir.
3. Aranan başlıkta madde yoksa ikinci bir istekle en yakın sonuç bulunur ve bu durum ziyaretçiye yazılır.

## Nasıl çalıştırılır?

Dosyaları aynı klasöre indirip `index.html` dosyasını tarayıcıda açmak yeterli. Wikipedia bilgisi için internet bağlantısı gerekir.

## Dosyalar

| Dosya | İçerik |
|---|---|
| `index.html` | Web sitesi |
| `turk_masallari_analiz.ipynb` | Python ile metin analizi |
| `*_figur.png`, `*_bulut.png` | Silüetler ve kelime bulutları |
| `analiz_*.png` | Analiz grafikleri |
