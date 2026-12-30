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
Ortalama ödül (kabul oranı), 10 tohumun ortalaması:

| Model | Eğitim ödülü | Test ödülü |
|---|---|---|
| Rastgele | 0.562 | 0.556 |
| ε-greedy | 0.710 | 0.728 |
| Beta TS | 0.713 | 0.728 |
| Doğrusal TS | 0.667 | 0.731 |

### Yorum
- **Thompson ve rastgele seçim:** Test ödülü Beta TS'te 0.728, Doğrusal TS'te 0.731, rastgele seçimde 0.556'dır. Thompson modelleri yaklaşık 17 puan daha iyidir.
- **ε-greedy:** Testte Beta TS ile aynı sonucu (0.728) vermiştir, çünkü ikisi de her zaman *Carry out & Take away* kuponunu seçmektedir.
- **Bağlamın katkısı:** Doğrusal TS kararlarını bağlama göre 5 kupona dağıtmış (1300 satırda *Carry out*), ancak Beta TS'e göre farkı (0.003) standart sapmanın (0.011-0.022) altındadır. Anlamlı bir kazanç gösterilememiştir. Eğitimde daha düşük ödül alması (0.667) daha uzun süre keşif yapmasıyla açıklanabilir.
- **En iyi kol:** *Carry out & Take away* (kabul oranı yaklaşık %73), ardından *Restaurant(<20)* (%71) gelir.

**Sınırlılıklar:** Veri anket senaryolarından gelir; replay yöntemi kayıttaki kupon dağıtımının bağlamdan bağımsız olduğunu varsayar, bu tam sağlanmayabilir. Testte her model için yaklaşık 480-500 satır eşleşmiştir, bu yüzden küçük farklar güvenilir değildir. Standart sapmalar yalnızca tohum değişiminden gelir.
