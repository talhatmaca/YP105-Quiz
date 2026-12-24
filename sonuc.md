# Sonuç ve Karşılaştırma

## 1. Prompt Deneylerinin Karşılaştırılması

Bu çalışmada temel prompt ve geliştirilmiş prompt kullanılarak iki farklı e-posta üzerinde spam tespiti deneyi yapılmıştır.

### Temel Prompt Sonuçları

- E-posta 1: Spam olarak değerlendirildi.
- E-posta 2: Normal e-posta olarak değerlendirildi.

Temel prompt kısa ve genel bir talimat içerdiği için yalnızca spam olup olmadığına ilişkin değerlendirme yapmıştır.

### Geliştirilmiş Prompt Sonuçları

- E-posta 1: %95 spam skoru verilerek doğrudan spam klasörüne gönderilmesi önerildi.
- E-posta 2: %5 spam skoru verilerek gelen kutusunda bırakılması önerildi.

Geliştirilmiş prompt, belirlenen karar eşiklerini kullanarak daha ayrıntılı sonuçlar üretmiştir.

## 2. Promptların Karşılaştırılması

| Özellik | Temel Prompt | Geliştirilmiş Prompt |
|---|---|---|
| Spam değerlendirmesi | Var | Var |
| Spam skoru | Yok | Var |
| Karar kuralları | Yok | Var |
| Gerekçe açıklaması | Var | Var |
| Yanlış sınıflandırma değerlendirmesi | Yok | Var |
| Sonuç tablosu | Yok | Var |

## 3. Yapay Zekâ Neden Her Zaman Doğru Sonuç Vermez?

Yapay zekâ her zaman doğru sonuç vermez çünkü verilen bilgileri yanlış yorumlayabilir, eksik bilgiyle değerlendirme yapabilir veya yanıltıcı içeriklerden etkilenebilir.

## 4. Yüksek Güven Skoru Sonucun Kesinlikle Doğru Olduğunu Gösterir mi?

Hayır. Yüksek güven veya spam skoru sonucun kesinlikle doğru olduğunu göstermez. Sistem yanlış değerlendirme yapabilir. Bu nedenle yalnızca skora güvenilmemelidir.

## 5. Yanlış Kararların Azaltılması İçin Neler Yapılabilir?

- Daha kaliteli ve çeşitli veriler kullanılabilir.
- Karar eşikleri dikkatli belirlenebilir.
- Gönderen adresleri ve bağlantılar incelenebilir.
- Şüpheli e-postalar insan kontrolüne yönlendirilebilir.
- Sistem düzenli olarak test edilip geliştirilebilir.

## 6. Bu Sistemde İnsan Kontrolü Neden Önemlidir?

İnsan kontrolü, sistemin yanlış sınıflandırdığı e-postaların fark edilmesini sağlar. Özellikle önemli bir e-postanın yanlışlıkla spam olarak işaretlenmesini önlemeye yardımcı olur.

## 7. Genel Sonuç

Bu çalışma sonucunda yapay zekâ destekli spam e-posta tespit sistemlerinin karar verme süreçleri incelenmiştir.

Yapılan olasılık hesaplamalarında sistemin gerçek spam e-postaları tespit etme oranı %75, normal e-postaları yanlışlıkla spam olarak işaretleme oranı ise %10 olarak bulunmuştur.

Prompt deneylerinde geliştirilmiş promptun temel prompta göre daha ayrıntılı ve kurallı sonuçlar ürettiği görülmüştür.

Sonuç olarak yapay zekâ spam tespitinde yararlı bir araçtır ancak yanlış karar verme ihtimali bulunduğundan insan kontrolü önemlidir.

**Not:** Prompt deneylerinde kullanılan spam skorları yapay zekânın metin içeriğine dayalı tahminleridir. Gerçek sistem performansının ölçümü değildir.
