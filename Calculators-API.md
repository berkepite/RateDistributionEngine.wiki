### Genel Bakış

- Platformların sağladığı kurlarla hesap yapmak için Javascript ve Python tercih edilmiştir. Bunun için GraalVM kullanılır (GraalVM'in desteklediği diğer scripting dilleri de implemente edilebilir). GraalVM'in polyglot API sayesinde runtimeda python ve javascript kodları çalıştırılabiliyor.
### Kullanım

1. Hangi dil kullanılacaksa ilk önce o dilde belli başlı fonksiyonlar tanımlanıp export edilmelidir. Export edilen fonksiyonların isimleri sabittir, başka isim kullanılamaz (örnekte daha iyi anlaşılacaktır).
2. Fonksiyonlar yazılıp implemente edildikten sonra javascript kullandıysak, javascript dosyamızı uygulamanın ana dizinindeki `rate_calculators` adlı klasöre atıyoruz. Eğer dış bir kütüphane kullandıysak bu kütüphaneyi de `rate_calculators/vendor` içine atıyoruz.
3. Sonrasında `docker_compose.yml` dosyasındaki `RDE_RATE_CALCULATION_STRATEGY` ve `RDE_RATE_CALCULATOR_PATH` parametreleri uygun şekilde değiştirilerek kullanıma hazır hale gelir.

#### Fonksiyonlar
Fonksiyonların dönüş değerleri double, number ya da float olmalıdır.

| Fonksiyon                                                            | Açıklama                                                                                                                                                    |
| -------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------- |
| calculateMeanRate(bids, asks)                                        | Bids ve Asklar için ayır ortalama hesabı yapar, geriye bir liste döndürür. İlk elemanı bid ortalaması, ikinci elemanı ask ortalamasıdır.                    |
| hasAtLeastOnePercentDiff(rate1_bid, rate1_ask, rate2_bid, rate2_ask) | rate1'in bid ve ask değeriyle rate2'nin bid ve ask değeri arasındaki farkı yüzdelik hesaplar, %1'den büyükse true, değilse false döndürür                   |
| calculateUSDMID(bids, asks)                                          | Bids ve asks değerlerinden USDMID hesaplayıp döndürür.                                                                                                      |
| calculateForRawRateType(usdmid, bids, asks)                          | USDMID, bids ve asks değerlerinden ortalama bid ve ortalama ask değeri hesaplar. Liste döndürür, ilk elemanı ortalama bid, ikinci elemanı ortalama ask'tır. |
| calculateForUSD_TRY(bids, asks)                                      | Bids ve asks değerlerinden USD_TRY hesaplar. *calculateForRawRateType* ile tek farkı hesaplamada USDMID kullanılmaması.                                     |

---
#### Örnek Kullanım (Javascript):

my_calculator.mjs
```js
export function calculateMeanRate(bids, asks) {  
    // fonksiyon gövdesi 
}  
  
export function hasAtLeastOnePercentDiff(rate1_bid, rate1_ask, rate2_bid, rate2_ask) {
    // fonksiyon gövdesi   
}  
  
export function calculateUSDMID(bids, asks) {  
    // fonksiyon gövdesi 
}  
  
export function calculateForRawRateType(usdmid, bids, asks) {  
    // fonksiyon gövdesi  
}  
  
export function calculateForUSD_TRY(bids, asks) {  
   // fonksiyon gövdesi 
}
```

> Yukarıdaki fonksiyon isimleri sizin fonksiyonlarınızla birebir aynı olmalıdır!

`RDE_RATE_CALCULATION_STRATEGY: JAVASCRIPT`  
`RDE_RATE_CALCULATOR_PATH: /app/rate_calculators/my-calculator.mjs`

---
#### Örnek Kullanım (Python):

my_calculator.py
```python
import polyglot  
  
@polyglot.export_value  
def calculate_mean_rate(bids, asks):  
    # fonksiyon gövdesi
  
  
@polyglot.export_value  
def has_at_least_one_percent_diff(rate1_bid, rate1_ask, rate2_bid, rate2_ask):  
    # fonksiyon gövdesi
  
  
@polyglot.export_value  
def calculate_usdmid(bids, asks):  
    # fonksiyon gövdesi 
  
  
@polyglot.export_value  
def calculate_for_raw_rate_type(usdmid, bids, asks):  
    # fonksiyon gövdesi 
  
  
@polyglot.export_value  
def calculate_for_USD_TRY(bids, asks):  
    # fonksiyon gövdesi  
```

> Yukarıdaki fonksiyon isimleri sizin fonksiyonlarınızla birebir aynı olmalıdır!

`RDE_RATE_CALCULATION_STRATEGY: PYTHON`
`RDE_RATE_CALCULATOR_PATH: /app/rate_calculators/my-calculator.py`

---