### Genel Bakış

- Uygulamanın hangi kur değerlerine abone olacağı dışarıdan belirtilir. Bunun için `RatesLoader` isimli bir servis geliştirilmiştir.
- Bu servis eğer ortam değişkenlerindeki `RDE_RATES` değerinde bir dosya yolu varsa o yoldaki dosyayı açar ve csv formatındaki kur tiplerini okuyup kullanır. `RDE_RATES` değerinde eğer csv formatında kur tipleri varsa direkt olarak bu tipleri kullanır.
### Kullanım

Dosya olarak kullanılacaksa, dosya `docker-compose` dosyasında container'a mount edilmeli ardından dosya yolu `RDE_RATES`'e yazılmalıdır. 

Kurlar direkt olarak verilecekse `RDE_RATES`'e yazılmalıdır.

#### Örnek:

**Dosya yolu:** 

```
environment:
	RDE_RATES: /app/rates.csv
```
 
```
volumes:  
  - ./rates.csv:/app/rates.csv:ro
```

*rates.csv*
```csv
USD_TRY,GBP_USD,EUR_USD
```

**Direkt:** 

```
environment:
	RDE_RATES: USD_TRY,GBP_USD,EUR_USD
```