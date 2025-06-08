Gerekenler:
- [Docker](https://www.docker.com/)
- [Docker Compose](https://docs.docker.com/compose/)
- GraalVM 23+ (derlenecekse)
### 1. Reponun klonlanması

```bash
git clone https://github.com/berkepite/RateDistributionEngine.git
cd RateDistributionEngine
````

### 2. Ortam değişkenlerini tanımlama

`.env` dosyasını oluşturun veya örnek dosyanın ismini `.env` yapıp kendi değerleriniz ile değiştirin.

### 3. Uygulamayı çalıştırma

rest-subscriber, tcp-subscriber projeleri için:

```bash
cd rest-subscriber
../gradlew jar
```
```bash
cd tcp-subscriber
../gradlew jar
```
yazıp örnek subscriber config dosyalarını da `subscribers` klasörünün içine atıp isimlerini `tcp-config.yaml` ve `rest-config.yaml` olarak değiştiriyoruz.


Servisleri başlatmak için:

```bash
docker-compose up -d
```

> İlk çalıştırma birkaç dakika sürebilir çünkü tüm servisler birbirine bağımlıdır ve OpenSearch gibi bazı containerlar sağlıklı duruma gelene kadar beklenir.

### 5. Servisleri durdurma

```bash
docker-compose down
```