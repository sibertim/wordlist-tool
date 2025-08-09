<div align="center">
  <img src="logo/logo.jpg" alt="Sibertim.com Logo" width="250"/>
  
  # 🔐 Sibertim.com İçerikleri
  
  **Siber güvenlik alanında bilgi edinmek ve pratik yapmak için oluşturulmuş içerikler**
  
  [![Website](https://img.shields.io/badge/Website-sibertim.com-blue?style=for-the-badge)](https://sibertim.com)
  [![License](https://img.shields.io/badge/License-Educational-green?style=for-the-badge)](LICENSE)
  [![Version](https://img.shields.io/badge/Version-2025.08.09-orange?style=for-the-badge)](#)
  
</div>

---

# SİBERTİM – Akıllı Wordlist Üretici

Basit bir Tkinter arayüzü ile akıllı şifre/wordlist varyasyonları üreten masaüstü uygulaması.
Anahtar kelimenin farklı yazım türlerini, leetspeak dönüşümlerini, ters yazımını üretir; ayrıca başına/sonuna sayılar, semboller ve ekstra kelimeler ekleyerek geniş bir wordlist oluşturur. 
Üretilen liste TXT olarak kaydedilebilir veya ZIP içinde dışa aktarılabilir.

## Özellikler
- **Anahtar kelime tabanlı üretim**: lower/upper/capitalize, ters yazım, leetspeak.
- **Kombinasyonlar**: Anahtar kelimeye sayı, sembol ve ekstra kelimeyi başa/sona ekleme; sayı+sembol gibi çiftli kombinasyonlar.
- **Dışa aktarma**: TXT olarak kaydetme veya otomatik ZIP’e koyma.
- **Hızlı**: Basit kural tabanlı üretim, tek tıkla listeleme.

---

## Gereksinimler
- Python 3.9+ (Windows/macOS/Linux)
- Tkinter (Python ile birlikte gelir; Linux’ta paket yöneticisinden `tk` kurulumu gerekebilir)
- Pillow (PIL)

## Çalıştırma
```bash
python ilk.py
```

## Kullanım
1. "Anahtar Kelime" girin (ör.: `sibertim`).
2. "Sayılar"ı virgülle ayırarak ekleyin (ör.: `123,2024`).
3. "Semboller"i bitişik yazın (ör.: `!@.+`).
4. "Ekstra Kelimeler"i virgülle girin (ör.: `admin,test`).
5. "Varyasyonları Oluştur"a tıklayın. Aşağıdaki metin alanında sonuçlar listelenecek.
6. İsterseniz **TXT Olarak Kaydet** veya **ZIP Olarak Kaydet** butonları ile dışa aktarın.

Notlar:
- TXT/ZIP kaydında dosya seçici açılır; konumu ve adı değiştirebilirsiniz.
- Windows’ta kayıttan sonra dosya otomatik açılır.


## Üretilen Varyasyon Mantığı
- Temel varyasyonlar: `keyword`, `keyword.lower()`, `keyword.upper()`, `keyword.capitalize()`, leetspeak, `keyword[::-1]`.
- Her temel varyasyon için: başa/sona sayı, sembol, ekstra kelime eklenir.
- Sayı+sembol ikilisiyle ek kombinasyonlar üretilir (örn.: `keyword!123`, `!keyword123`, `123keyword!`).

---

## Güvenlik ve Sorumluluk Reddi
Bu araç eğitim ve test amaçlıdır. Üretilen wordlist’leri yalnızca yetkili olduğunuz sistemlerde, yasal çerçevede kullanın. Girdiğiniz kişisel veriler (anahtar kelime vb.) yerel cihazınızda işlenir.

## Katkıda Bulunma

Katkıda bulunmak isteyenler, yeni içerik ekleyebilir veya mevcut içerikleri güncelleyebilir. Lütfen katkı yapmadan önce bir issue açınız.

Tüm içerikler eğitim amaçlıdır. İzinsiz çoğaltılamaz veya ticari amaçla kullanılamaz.

---
<footer align="center">
  <p>© 2025 Sibertim.com | <a href="https://sibertim.com" target="_blank">sibertim.com</a></p>
</footer>