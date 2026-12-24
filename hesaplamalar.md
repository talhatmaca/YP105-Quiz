# Olasılık Hesaplamaları

## 1. Verilen Veriler

Sistem toplam 200 e-posta üzerinde test edilmiştir.

| E-posta Türü | Spam İşaretlenen | Spam İşaretlenmeyen | Toplam |
|---|---:|---:|---:|
| Gerçek Spam | 30 | 10 | 40 |
| Normal E-posta | 16 | 144 | 160 |
| Toplam | 46 | 154 | 200 |

## 2. Olasılık Hesaplamaları

### 1. Rastgele seçilen bir e-postanın spam olma olasılığı

P(Spam) = 40 / 200 = 0,20 = %20

### 2. Gerçek bir spam e-postanın sistem tarafından spam olarak işaretlenme olasılığı

P(İşaretleme | Spam) = 30 / 40 = 0,75 = %75

### 3. Normal bir e-postanın yanlışlıkla spam olarak işaretlenme olasılığı

P(İşaretleme | Normal) = 16 / 160 = 0,10 = %10

### 4. Spam olarak işaretlenen bir e-postanın gerçekten spam olma olasılığı

P(Spam | İşaretleme) = 30 / 46 = 0,6522 = %65,22

## 3. Genel Değerlendirme

Yapılan hesaplamalara göre sistem gerçek spam e-postaların %75'ini doğru şekilde spam olarak işaretlemektedir.

Normal e-postaların %10'u yanlışlıkla spam olarak sınıflandırılmaktadır.

Spam olarak işaretlenen e-postaların ise %65,22'si gerçekten spamdir.

Bu sonuçlar sistemin başarılı olduğu alanların yanında geliştirilmesi gereken yönleri de bulunduğunu göstermektedir.
