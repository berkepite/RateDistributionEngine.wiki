### Genel Bakış

- Uygulamada bir sorun oluştuğunda yetkili birimlerin bilgilendirilmesi için oluşturulmuştur. Belli hata durumlarında 3 sınıftan (arttırılabilir) biri hata durumuna göre uygulama tarafından seçilip o sınıftaki tüm mail adreslerine uyarı maili atılır.
- Bunun için google SMTP serverı kullanılır.
### Kullanım

1. Eğer yoksa öncelikle [myaccount.google.com](https://myaccount.google.com/) adresinden bir uygulama şifresi oluşturulur. Daha fazla bilgi için [tıklayınız.](https://support.google.com/accounts/answer/185833?hl=en)

2. Şifre oluşturulan e-posta adresi ve şifreyi ortam değişkenleri dosyasına (.env) yazıyoruz.
	`RDE_EMAIL_USERNAME: <e-posta>`
	`RDE_EMAIL_PASSWORD: <uygulama şifresi>`

3. E-posta gönderimini aktif ediyoruz.
	`RDE_EMAIL_ENABLED: true`

4. Herhangi bir isimde bir dosya açıp içine aşağıdaki sınıflar dahilinde mailleri yazıyoruz.

```
fatal:eposta1@gmail.com,eposta4@gmail.com
info:eposta2@gmail.com,eposta3@gmail.com,eposta4@gmail.com
warn:eposta3@gmail.com
```

5. Bu dosyayı volume mount ediyoruz.
```
volumes:  
  - ./email-groups.txt:/app/email-groups.txt:ro
```

6. `RDE_EMAIL_GROUPS` ortam değişkenini dosya yolu olarak ayarlıyoruz.
```
environment:  
  RDE_EMAIL_GROUPS: /app/email-groups.txt
```

Kurulum tamamdır.

---