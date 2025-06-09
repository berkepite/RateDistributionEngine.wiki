## Genel Bakış

- Platformlardan biri TCP biri REST API ile veri sağlayacak şekilde geliştirilmiştir.
- TCP platformu standalone bir java uygulamasıdır.
- Platformlarda veri simulasyonu özelliği vardır. Veri simülasyonunun *düşük*, *orta*, *yüksek* gibi dalgalanma seçenekleri vardır.
- Platformların ilk verileri docker-compose dosyasına mount edilerek verilebilir.
### REST Platform Format  
  
```json  
{  
  "name": "USDTRY",
   "bid": 34.44,
   "ask": 35.43,
   "timestamp": "2024-12-14T21:18:21"
}  
```

### TCP Platform Format  
  
```  
name=USDTRY|bid=34.44|ask=35.43|timestamp=2024-12-14T21:18:21  
```
## Kullanım

```yaml
# platforma erişim sağlamak için kullanıcı ismi
TCP_SERVER_USER: ${TCP_SERVER_USER} 
# platforma erişim sağlamak için kullanıcı şifresi
TCP_SERVER_PASSWORD: ${TCP_SERVER_PASSWORD}
# simülasyon kur güncelleme sıklığı (milisaniye cinsinden)
TCP_SIMULATOR_UPDATE_INTERVAL: 2000  
# platform yayın limiti
TCP_SERVER_TOTAL_STREAMS: 1000  
# platform yayın sıklığı (milisaniye cinsinden)
TCP_SERVER_STREAM_INTERVAL: 2100
# uygulama profili
APPLICATION_PROFILE: prod  
# simülator aktifliği
SIMULATOR_ENABLED: true  
# simülator dalgalanma yoğunluğu
SIMULATOR_INTENSITY: med # low, med, high
```

TCP platformu için yukarıdaki parametreler sağlanarak platform ayağa kaldırılabilir.

---

```yaml
# platforma erişim sağlamak için kullanıcı ismi
REST_SERVER_USER: ${REST_SERVER_USER}  
# platforma erişim sağlamak için kullanıcı şifresi
REST_SERVER_PASSWORD: ${REST_SERVER_PASSWORD}  
# platform istek limiti
REST_REQUEST_LIMIT: 1000  
# uygulama profili
SPRING_PROFILES_ACTIVE: prod  
# simülator aktifliği
SIMULATOR_ENABLED: true  
# simülator dalgalanma yoğunluğu
SIMULATOR_INTENSITY: med # low, med, high
```

REST platformu için yukarıdaki parametreler sağlanarak platform ayağa kaldırılabilir.