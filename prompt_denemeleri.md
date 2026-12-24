# Yapay Zekâ Prompt Denemeleri

## 1. Temel Prompt

Bir e-postanın spam olup olmadığını değerlendir. Spam skoruna göre karar ver.

## 2. Geliştirilmiş Prompt

Bir yapay zekâ destekli spam e-posta tespit sistemi gibi davran.

Sana verilen e-postaları aşağıdaki kurallara göre değerlendir:

- Spam skoru %80-%100 arasındaysa doğrudan spam klasörüne gönder.
- Spam skoru %40-%79 arasındaysa insan kontrolüne yönlendir.
- Spam skoru %0-%39 arasındaysa gelen kutusunda bırak.

Her e-posta için:
1. Spam skorunu belirt.
2. Verilen kararın ne olduğunu yaz.
3. Kararının nedenini açıkla.
4. Yanlış sınıflandırma ihtimalini değerlendir.

Kesin emin olmadığın durumlarda insan kontrolünü tercih et.

## 3. Deneyin Amacı

İki farklı prompt kullanılarak yapay zekânın e-posta sınıflandırma sonuçlarının karşılaştırılması amaçlanmaktadır.
