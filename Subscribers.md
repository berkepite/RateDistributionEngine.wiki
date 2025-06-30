### Genel Bakış

- Subscriber sınıfları bir jar dosyasından okunup çalışma zamanında dinamik olarak yüklenirler.
- Subscriberların kendi kaynak kodları vardır, ana uygulamaya bağımlı değildirler.
- Ana uygulama ve subscriber sınıfları ortak bir arayüz olan *common* projesine bağımlıdırlar. Bu projede subscriberlar ve ana uygulama için çeşitli arayüzler tanımlıdır.
- Bir subscriber tanımlamak için `ISubscriber` ve `ISubscriberConfig` arayüzleri implemente edilmelidir.
- Subscriberlar `SubscriberException` atacak şekilde yazılmalıdır.
### Süreç

1. Subscriber kodları derlenip JAR haline getirilir. Oluşan JAR dosyası ana dizindeki `subscribers` klasörüne kopyalanır. Klasör yoksa oluşturulur. 
2. Subscriber için yaml formatında subscriber'a özgün bir config dosyası hazırlanıp `subscribers` klasörüne yerleştirilir. Bu config dosyası subscriber'a özeldir ancak hepsi common projesindeki arayüzleri implemente ederler.
3. Ana dizindeki `application-config.yml` dosyasına *subscriber-binding* eklenir.
4. `docker-compose` dosyasında `subscribers` klasörü mount edilir.
5. Ana uygulama `application-config.yml` dosyasından okuduğu *subscriber-binding* konfigürasyonuna göre `subscribers` klasöründeki JAR dosyasından subscriber sınıfını ve subscriber config sınıfını yüklemeye çalışır.

### Örnek

1. Subscriber sınıfı ve config sınıfı yazılıp derlenir, JAR haline getirilip subscribers klasörüne kopyalanır.
2. Subscriber için config dosyası hazırlanıp subscribers klasörüne kopyalanır.

![img](https://github.com/user-attachments/assets/f2f0d82a-a162-4725-8c86-1b9f97cfb77f)

*rest-config.yaml*

```yaml
name: rest_subscriber
classPath: com.berkepite.RateDistributionEngine.RestSubscriber
className: RestSubscriber
url: http://rest-platform:8080
port: 8080
username: client
password: 1234
includeRates:
excludeRates:
requestInterval: 2000
requestRetryLimit: 5
healthRequestRetryLimit: 5
```

3. Subscriber için `application-config.yaml` dosyasına *subscriber-binding* girdisi eklenir.

*application-config.yaml*
```yml
app:  
  coordinator:  
    subscriber-bindings:
      - name: "RestSubscriber"
        enabled: ${RDE_REST_SUBSCRIBER_ENABLED}
        configName: "rest-config.yaml"
        jarName: "rest-subscriber-0.0.1.jar"
        classPath: "com.berkepite.RateDistributionEngine.RestSubscriber.RestSubscriber"
        configClassPath: "com.berkepite.RateDistributionEngine.RestSubscriber.RestConfig"
```