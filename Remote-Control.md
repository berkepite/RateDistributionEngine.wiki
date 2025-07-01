### Genel Bakış

- Uygulamayı dışardan HTTP istekleri ile kontrol etmek için tasarlandı.
- Uygulamadaki subscriberlara bağlanma, bağlantıyı kesme, belli kurlara abone olma veya abonelikten çıkma istekleri gönderilebiliyor.
### Kullanım

Uygulamayı dockerda ayağa hangi portta kaldırdıysak o porttan herhangi bir araçla uygulamaya HTTP istekleri atarak kullanılabilir.

**Endpoints:**

| HTTP Method | Endpoint           | Query Parametreler  | Request Body (JSON) | Açıklama                                      |
| ----------- | ------------------ | ------------------- | ------------------- | --------------------------------------------- |
| GET         | `/api/ping`        | Yok                 | Yok                 | Servisin çalıştığını test eder (`pong` döner) |
| GET         | `/api/subscribers` | Yok                 | Yok                 | Tüm subscriber isimlerini listeler            |
| POST        | `/api/subscribe`   | `subscriber={NAME}` | `["USD_TRY", "EUR_USD", "GBP_USD"]`    | Subscriber'ı belirtilen rate'lere abone eder  |
| POST        | `/api/unsubscribe` | `subscriber={NAME}` | `["EUR_USD", "GBP_USD"]`    | Subscriber'ı belirtilen rate'lerden çıkarır   |
| GET         | `/api/connect`     | `subscriber={NAME}` | Yok                 | Subscriber'ı platforma bağlar                 |
| GET         | `/api/disconnect`  | `subscriber={NAME}` | Yok                 | Subscriber'ı platformla bağlantısını keser    |


#### Örnek:
```bash
curl -X POST "http://localhost:8080/api/unsubscribe?subscriber=my-subscriber" \
     -u admin:1234 \
     -H "Content-Type: application/json" \
     -d '["USD", "EUR"]'
```

```bash
curl -X GET "http://localhost:8080/api/disconnect?subscriber=my-subscriber" -u admin:1234
```

```bash
curl -X GET "http://localhost:8080/api/connect?subscriber=my-subscriber" -u admin:1234
```