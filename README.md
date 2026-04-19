# 📈 BIST Damodaran Tarayıcı

Damodaran değerleme felsefesine göre BIST hisselerini tarar ve sınıflandırır.

## 🎯 Sistem Mantığı

**Sabit eşik yok** — Her dönem BIST'in kendi dağılımından (Q1/medyan/Q3) dinamik eşik hesaplanır.

### Damodaran 4 Adım Tarama
1. **Fiyat** — F/K, PD/DD, FD/FAVÖK (sektör medyanına göre)
2. **Risk** — Net Borç/FAVÖK, Cari Oran, Piotroski F Skoru
3. **Büyüme** — Net Satış, Net Kar, FAVÖK büyümesi
4. **Kalite** — ROIC ve ROE (değer yaratıyor mu?)

### Sinyaller
| Sinyal | Açıklama | Puan |
|--------|----------|------|
| 🔥🔥 | 4 adımı geçti, güçlü fırsat | 75+ |
| 🔥 | Çok iyi aday | 60-74 |
| ⭐ | İzleme listesi | 45-59 |
| 🟢 | Temel kriterler sağlıklı | 30-44 |
| 🟡 | Nötr | <30 |
| 🔴 | Pahalı bölge | - |

## 🚀 Kurulum

```bash
npm install
npm run dev
```

## 📊 Veri Güncelleme

Fastweb'den yeni dönem Excel'ini indirip `data/` klasörüne koy:

```bash
python scripts/parse_excels.py <excel_klasörü>
```

Çıktı: `data/bist_app_data.json`, `data/bist_sonuclar.json`

## 📁 Dosya Yapısı

```
bist_proje/
├── src/
│   ├── main.jsx              # Giriş noktası
│   ├── bist_tarayici.jsx     # Ana tarayıcı + hisse detay
│   ├── bist_endeks.jsx       # Büyüme endeks grafiği
│   └── bist_grafik.jsx       # Finansal grafik bileşeni
├── data/
│   ├── bist_app_data.json    # Birleşik uygulama verisi
│   ├── bist_esikler.json     # Dönemsel dinamik eşikler
│   └── bist_sonuclar.json    # Son dönem tarama sonuçları
├── scripts/
│   └── parse_excels.py       # Excel → JSON dönüştürücü
├── package.json
├── vite.config.js
└── README.md
```

## 💡 Kaynak

- **Damodaran**: https://pages.stern.nyu.edu/~adamodar/
- **Veri**: Fastweb (29 dönem, 2018/12 - 2025/12)
- **Felsefe**: Corporate Life Cycles, Investment Valuation, Narrative & Numbers
