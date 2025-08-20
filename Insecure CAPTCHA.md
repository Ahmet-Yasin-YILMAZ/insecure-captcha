# Insecure CAPTCHA Saldırı Raporu - DVWA (Damn Vulnerable Web Application)

# Hedef
- IP: `http://10.0.2.15`
- Uygulama: DVWA
- Modül: Insecure CAPTCHA
- Güvenlik Seviyeleri: Low, Medium, High

# Kullanılan Araçlar
- Kali Linux
- Burp Suite Community Edition
- Web Browser (Firefox)

-------------------

# 1. Low Seviye Testi

## Amaç:
Low güvenlik seviyesinde CAPTCHA doğrulamasının nasıl atlanabileceğini tespit etmek.

## Yapılandırma:
- Giriş Parametreleri:
  - `step`
  - `password_new`
  - `password_conf`
  - `Change`
- Bypass Tekniği: CAPTCHA kontrol ekranını atlayarak doğrudan şifre değiştirme isteği gönderme.

## Sömürü Adımları:
1. DVWA güvenlik seviyesi **Low** olarak ayarlandı.
2. CAPTCHA ekranı açılmadan, Burp Suite üzerinden doğrudan şu parametrelerle istek gönderildi:  
   ?step=2&password_new=1234&password_conf=1234&Change=Change
3. Sunucu CAPTCHA kontrolü yapmadan şifreyi değiştirdi.

## Sonuç:
- CAPTCHA tamamen işlevsizdir.
- Doğrudan parametre manipülasyonu ile şifre değiştirme işlemi yapılmıştır.

-------------------

# 2. Medium Seviye Testi

## Amaç:
Medium güvenlik seviyesinde CAPTCHA doğrulamasının nasıl bypass edilebileceğini göstermek.

## Yapılandırma:
- Giriş Parametreleri:
  - `step`
  - `password_new`
  - `password_conf`
  - `passed_captcha`
  - `Change`
- Bypass Tekniği: `passed_captcha` değerini manipüle ederek CAPTCHA doğrulamasını atlamak.

## Sömürü Adımları:
1. DVWA güvenlik seviyesi **Medium** olarak ayarlandı.
2. Burp Suite üzerinden aşağıdaki parametrelerle istek gönderildi:
   ```
   ?step=2&password_new=1234&password_conf=1234&passed_captcha=true&Change=Change
   ```
3. `passed_captcha` değeri manuel olarak `true` yapıldı.
4. CAPTCHA doğrulaması yapılmadan şifre değiştirildi.

## Sonuç:
- CAPTCHA güvenliği client-side bir parametreye dayandığı için kolayca atlanmıştır.
- Ek kontrol mekanizması sunucu tarafında yoktur.

-------------------

# 3. High Seviye Testi

## Amaç:
High güvenlik seviyesinde eklenen CSRF token ve CAPTCHA kontrolünün nasıl bypass edilebileceğini göstermek.

## Yapılandırma:
- Giriş Parametreleri:
  - `password_new`
  - `password_conf`
  - `Change`
  - `g-recaptcha-response`
  - `user_token`
- Bypass Tekniği:
  1. `User-Agent` başlığını `reCAPTCHA` olarak değiştirmek.
  2. `g-recaptcha-response` alanını `hidd3n_valu3` olarak ayarlamak.
  3. İstekten `user_token` (CSRF token) değerini kaldırmak.

## Sömürü Adımları:
1. DVWA güvenlik seviyesi **High** olarak ayarlandı.
2. Burp Suite üzerinden aşağıdaki şekilde istek düzenlendi:
   http
   POST /dvwa/vulnerabilities/captcha/ HTTP/1.1
   Host: 10.0.2.15
   User-Agent: reCAPTCHA

   password_new=1234&password_conf=1234&g-recaptcha-response=hidd3n_valu3&Change=Change
3. `user_token` parametresi kaldırıldı.
4. Sunucu CAPTCHA doğrulaması olmadan şifre değişikliğine izin verdi.

## Sonuç:
- Geliştirici test amaçlı bırakılan backdoor (hidd3n_valu3) ve `reCAPTCHA` User-Agent zafiyeti kullanılarak CAPTCHA atlanmıştır.
- CSRF token kaldırıldığında kontrol mekanizması etkisiz kalmıştır.

-------------------

# Önerilen Güvenlik Önlemleri:
- CAPTCHA doğrulamasını server-side zorunlu hale getirmek.
- `passed_captcha` gibi client-side parametreleri kaldırmak.
- Test amaçlı bırakılan `hidd3n_valu3` ve User-Agent kontrollerini üretim ortamından çıkarmak.
- CSRF token kontrolünü zorunlu kılmak ve istekte eksik olduğunda işlemi reddetmek.
- Rate limiting ve brute force koruması eklemek.

-------------------

# Hazırlayan
**Ad Soyad:** Ahmet Yasin YILMAZ  
**Tarih:** 05.08.2025  
**Araçlar:** Burp Suite – DVWA – Kali Linux  
