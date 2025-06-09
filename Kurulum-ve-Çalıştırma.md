Gerekenler:
- [Docker](https://www.docker.com/)
- [Docker Compose](https://docs.docker.com/compose/)
- Java JDK 23+
### 1. Reponun klonlanması

```bash
git clone https://github.com/berkepite/RateDistributionEngine.git
cd RateDistributionEngine
````

### 2. Ortam değişkenlerini tanımlama

`.env` dosyasını oluşturun veya örnek dosyanın ismini `.env` yapıp kendi değerleriniz ile değiştirin.

### 3. Servisleri başlatın

Servisleri başlatmak için:

```bash
docker-compose up -d
```

> İlk çalıştırma birkaç dakika sürebilir çünkü tüm servisler birbirine bağımlıdır ve OpenSearch gibi bazı containerlar sağlıklı duruma gelene kadar beklenir.

### Servisleri durdurma

```bash
docker-compose down
```