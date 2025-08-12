 Proje Adı:** phpMyAdmin ile Öğrenci Bilgi Takip Sistemi

---

1. Amacı

Bu projenin amacı, öğrencilerin akademik bilgilerini (ad, soyad, numara, not ortalaması gibi) veritabanında güvenli bir şekilde saklamak ve yönetmektir.
Projede **MySQL veritabanı** kullanılmış ve yönetim işlemleri **phpMyAdmin** arayüzü üzerinden yapılmıştır.
Bu sayede:

* Verilerin daha düzenli ve erişilebilir olması sağlanır.
* SQL komutları bilmeyen kullanıcılar bile görsel arayüz üzerinden veri ekleme, silme, güncelleme yapabilir.
* Yazılım geliştirme sırasında veritabanı yönetimi kolaylaştırılır.

---

2. Kullanımı

1. **Sunucu Ortamı Kurulumu:

   * XAMPP programı yüklenir ve Apache ile MySQL servisleri başlatılır.
   * Tarayıcı üzerinden `http://localhost/phpmyadmin` adresine girilir.

2. **Veritabanı Oluşturma:

   * Yeni bir veritabanı (`ogrenci_sistemi`) oluşturulur.
   * İçine `ogrenciler` isminde tablo eklenir.
   * Sütunlar: `id`, `ad`, `soyad`, `numara`, `not_ort`.

3. **Veri Ekleme:

   * phpMyAdmin’in “Ekle” sekmesi kullanılarak yeni öğrenci bilgileri girilir.
   * Örneğin: *Deniz Yılmaz, 20231234, 3.15*

4. **Veri Listeleme ve Arama:

   * “Gözat” sekmesinden kayıtlar görüntülenebilir.
   * “SQL” sekmesinden sorgular yazılarak filtreleme yapılabilir.

5. **Yedekleme ve Dışa Aktarma:

   * "Export" sekmesi ile veritabanı `.sql` formatında yedeklenebilir.
   * "Import" sekmesi ile başka sistemlerden veri yüklenebilir.


