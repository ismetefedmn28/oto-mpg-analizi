# Otomobil Yakıt Verimliliği Analizi (1970-1982)

**Yazar:** İsmet Efe Duman  
**Öğrenci No:** 24 LITT 042  
**Ders:** Veri Analizinde Bilgisayar Programlama 2

🔗 **Canlı Rapor:** https://ismetefedmn28.github.io/oto-mpg-analizi/

> Yukarıdaki URL'yi kendi GitHub kullanıcı adınla değiştir.

## Hakkında

UCI Machine Learning Repository'nin klasik Auto MPG veri setiyle 1970-1982 yılları arasında üretilmiş 398 otomobilin yakıt verimliliği analizi. Araba ağırlığı, motor gücü, silindir sayısı ve üretim bölgesinin mpg üzerindeki etkileri incelenmiştir.

## İçerik

- Tanımsal istatistikler (`describe`, `value_counts`, `groupby`, korelasyon)
- 8 farklı grafik:
  - Histogram, scatter, boxplot, bar (matplotlib/seaborn)
  - Korelasyon ısı haritası
  - 2 etkileşimli Plotly grafiği
- Veri temizliği (eksik horsepower değerlerinin ayrıştırılması)
- Bulgular ve sınırlılıklar bölümü

## Veri Kaynağı

UCI Machine Learning Repository — Auto MPG Dataset  
https://archive.ics.uci.edu/dataset/9/auto+mpg

## Yerel Çalıştırma

```bash
pip install -r requirements.txt
jupyter notebook notebook/rapor.ipynb
```

## Klasör Yapısı

```
oto-mpg-analizi/
├── data/
│   └── auto-mpg.csv
├── notebook/
│   └── rapor.ipynb
├── docs/
│   └── index.html        # GitHub Pages bunu yayınlar
├── requirements.txt
├── .gitignore
└── README.md
```
