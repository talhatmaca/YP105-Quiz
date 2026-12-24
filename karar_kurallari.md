# Spam E-posta Karar Kuralları

## 1. Karar Eşikleri

Sistemin spam skorlarına göre üç farklı karar aralığı belirlenmiştir.

| Spam Skoru | Sistem Kararı |
|---|---|
| %80 - %100 | Doğrudan spam klasörüne gönder |
| %40 - %79 | İnsan kontrolüne yönlendir |
| %0 - %39 | Gelen kutusunda bırak |

## 2. Eşiklerin Seçilme Nedeni

Yüksek spam skoruna sahip e-postaların doğrudan spam klasörüne gönderilmesi amaçlanmıştır.

Orta seviyedeki spam skorlarında yanlış karar verme ihtimalini azaltmak için insan kontrolü tercih edilmiştir.

Düşük spam skoruna sahip e-postaların ise gelen kutusunda bırakılması uygun görülmüştür.

## 3. Örnek E-posta Değerlendirmeleri

| E-posta | Spam Skoru | Karar |
|---|---:|---|
| A | %95 | Doğrudan spam |
| B | %72 | İnsan kontrolü |
| C | %42 | İnsan kontrolü |
| D | %15 | Gelen kutusunda bırak |
| E | %83 | Doğrudan spam |

## 4. Genel Değerlendirme

Belirlenen karar kuralları sayesinde sistemin yanlış sınıflandırma yapma riski azaltılmaya çalışılmıştır.

Özellikle orta seviyedeki skorların insan kontrolüne yönlendirilmesi, önemli e-postaların yanlışlıkla spam klasörüne gönderilmesini önlemeye yardımcı olabilir.
