# Thompson Örneklemesi ile Araç İçi Kupon Seçimi

## Amaç
Beş kupon türünden kabul edilme olasılığı en yüksek olanı Thompson Örneklemesi ile seçmek; rastgele ve ε-greedy yöntemleriyle karşılaştırmak.

## Veri kaynağı
UCI Machine Learning Repository, *In-Vehicle Coupon Recommendation* (ID 603).
Dosya adı: `in-vehicle-coupon-recommendation.csv`

## Yöntem
Eksik değer doldurma, one-hot kodlama, ölçekleme (yalnızca eğitim verisinden), %80/%20 ayrım, Beta-Bernoulli ve Doğrusal Thompson Örneklemesi, replay değerlendirmesi.

## Çalıştırma
```
pip install numpy pandas matplotlib seaborn scikit-learn jupyter
jupyter notebook thompson_kupon.ipynb
```

## Sonuçlar
| Model | Eğitim ödülü | Test ödülü |
|---|---|---|
| Rastgele | | |
| ε-greedy | | |
| Beta TS | | |
| Doğrusal TS | | |

Yorum:
