# Çalışanların işten ayrılma tahmini

İki kişilik veri madenciliği ders projemizde şu soruyu inceledik. Doğruluk oranı en yüksek model, işten ayrılan çalışanları da en iyi buluyor mu?

IBM’in örnek insan kaynakları verisindeki 1.470 kaydın 237’sinde çalışan işten ayrılmış. Herkes için “kalır” diyen bir model bile yaklaşık %84 doğruluğa ulaşır. Bu yüzden ayrılanların kaçını bulduğumuzu ve kaç yanlış alarm verdiğimizi birlikte değerlendirdik.

## Test sonuçları

Proje raporundaki 294 kayıtlık test grubunda 47 kişi işten ayrılmıştı. Pozitif sınıf `Attrition = Yes`.

| Model | Doğruluk | Kesinlik | Duyarlılık |
| --- | ---: | ---: | ---: |
| Lojistik regresyon | %77,9 | %40,6 | %83,0 |
| Karar ağacı | %84,7 | %55,6 | %21,3 |
| k-NN | %84,7 | %54,5 | %25,5 |

Lojistik regresyon 47 kişiden 39’unu buldu. Buna karşılık, ayrılacağını tahmin ettiği 96 kişiden 57’si işte kaldı. Yanlış alarm maliyeti yüksekse bu sonuç önemli bir sınırlama.

## Orange ile çalıştırma

1. [IBM HR Analytics örnek verisini](https://www.kaggle.com/datasets/pavansubhasht/ibm-hr-analytics-attrition-dataset) indirip `WA_Fn-UseC_-HR-Employee-Attrition.csv` dosyasını iş akışıyla aynı klasöre koyun.
2. Orange Data Mining’de `IBM_HR_Ayrilma_Orange.ows` dosyasını açın. Gerekirse File bileşeninde CSV’yi yeniden seçin. Select Columns içinde hedefin Attrition olduğunu doğrulayın.
3. Data Sampler ile 1.176 eğitim ve 294 test kaydını kontrol edin. Eğitim verisinde beş katlı çapraz doğrulama ile seçilen ayarlar k = 3 ve ağaç derinliği = 4.
4. Test & Score içinde ayrı test verisini ve Yes sınıfını seçin. Confusion Matrix ile hataları inceleyin. Sürüm değişiklikleri sonuçları etkileyebilir.

Veri seti örnek amaçlıdır. Sonuçlar gerçek çalışanlar hakkında karar vermek için kullanılmamalıdır.
