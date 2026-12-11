<p align="right"><a href="README.md" title="View this page in English">English</a></p>

<p align="center"><img src=".github/assets/logo.svg" alt="Spring JPA API Example logosu" width="160"></p>

<h1 align="center">Spring JPA API Example</h1>

<p align="center">Spring Boot, Spring Data JPA, SQLite ve Swagger ile yazılmış küçük bir müşteri (Customer) CRUD API'si.</p>

<p align="center">
  <a href="#özellikler">Özellikler</a> ·
  <a href="#gereksinimler">Gereksinimler</a> ·
  <a href="#başlarken">Başlarken</a> ·
  <a href="#api">API</a> ·
  <a href="#proje-yapısı">Proje yapısı</a>
</p>

Bu proje, Serkan İŞLEYEN'in verdiği İleri Seviye Java Programlama (Java 401) dersinin final ödevi olarak yazıldı. Tek bir `Customer` entity'si etrafında katmanlı bir Spring Boot API'sini; istek ve yanıt DTO'larını ve Swagger UI üzerindeki etkileşimli dokümantasyonu gösterir.

## Özellikler

- REST API üzerinden müşteri oluşturma, okuma, güncelleme ve silme.
- Dosya tabanlı SQLite veritabanı ile Spring Data JPA. Ayrı bir veritabanı sunucusu gerekmez.
- Oluşturma, güncelleme ve yanıt için ayrı DTO'lar; dönüşümler ModelMapper ile yapılır.
- Dokümantasyon ve test için Swagger UI; `/` adresindeki karşılama sayfasından bağlantı verilir.
- Tek entity örneği: ad, soyad, telefon numarası ve doğum tarihi alanlarına sahip `Customer`.

## Gereksinimler

| Araç | Sürüm |
|---|---|
| Java | 11 veya üzeri |
| Maven | Maven Wrapper (`mvnw`) olarak projeyle birlikte gelir |

Ana kütüphaneler: Spring Boot 2.7.7 (Web, Data JPA, DevTools), SQLite JDBC 3.40.0.0, Springfox 3.0.0, ModelMapper 3.1.1, Lombok.

## Başlarken

Depoyu klonlayın ve uygulamayı Maven Wrapper ile başlatın:

```bash
./mvnw spring-boot:run
```

Windows'ta `mvnw.cmd spring-boot:run` komutunu kullanın.

Ardından şu adresleri açın:

- Karşılama sayfası için `http://localhost:8080/`
- Swagger UI için `http://localhost:8080/swagger-ui/`

Çalıştırılabilir jar oluşturmak için:

```bash
./mvnw package
java -jar target/example-0.0.1-SNAPSHOT.jar
```

Veritabanı, çalışma dizinindeki `app.db` adlı SQLite dosyasıdır. Şema uygulama açılırken oluşturulur, kapanırken silinir (`spring.jpa.hibernate.ddl-auto=create-drop`); bu yüzden veriler çalıştırmalar arasında korunmaz. Ayarlar `src/main/resources/application.properties` dosyasındadır.

Henüz test bulunmuyor. Katkıda bulunmak isterseniz memnuniyetle karşılanır.

## API

| Metot | Yol | Açıklama |
|---|---|---|
| `POST` | `/customers` | Müşteri oluşturur |
| `PUT` | `/customers` | Müşteriyi günceller (`id` istek gövdesinde gönderilir) |
| `GET` | `/customers/{id}` | Tek bir müşteriyi getirir |
| `GET` | `/customers/` | Tüm müşterileri listeler |
| `DELETE` | `/customers/{id}` | Müşteriyi siler |

`POST /customers` için örnek istek gövdesi:

```json
{
  "firstName": "Ada",
  "lastName": "Lovelace",
  "telephoneNumber": "5550000000",
  "birthDate": "1990-01-01"
}
```

## Proje yapısı

Kod, `src/main/java/com/enesthedev/example` altında katmanlı bir MVC düzenini izler:

```
config/         ModelMapper, Swagger ve karşılama sayfası ayarları
controllers/    CustomerController
dto/Customer/   CustomerCreateDto, CustomerUpdateDto, CustomerDto
entities/       Customer
repositories/   CustomerRepository
services/       CustomerService ve CustomerServiceImpl
utils/          MapperUtil
```

Karşılama sayfası `src/main/resources/static/index.html` dosyasıdır.
