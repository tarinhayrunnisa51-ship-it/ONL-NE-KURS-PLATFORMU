Online Kurs Platformu Veritabanı Yönetim Sistemi
Bu proje, bir çevrimiçi kurs platformunun öğrenci kayıtlarını, sınıf kontenjanlarını ve eğitmen atamalarını yönetilen Python tabanlı bir veritabanı uygulamasıdır. SQLite bilgilerini ayrıntılarıyla sistem, iş verileri veri tabanı seviyesinde (Trigger) koruyarak veri performansını en üst seviyeye çıkarır.

🎯 Projenin Amacı
Sistemin temel amacı, sınıflardaki öğrencilerin gidişatını belirli kurallar çerçevesinin otomatik olarak denetlemesidir. Özellikle cinsiyet bazlı kontenjan yönetimi ve toplam kapasite sınırlamaları ile manuel hata ödemesini ortadan kaldırmayı hedefler.

✨ Özellikler
İlişkisel Veritabanı Şeması: Öğrenci, Eğitmen, Sınıflar ve Kayıtlar arasında güçlü bir ilişki yapısı.
Akıllı Kontenjan Yönetimi (Tetikleyiciler):
Genel Kontenjan: Tüm platform genelinde maksimum 200 öğrenci sınırı.
Cinsiyet Kotası: Sınıf bazında maksimum 8 kız ve 2 erkek öğrenci sınırı.
Otomatik Hata Yakalama: Kayıt denemelerinde kotaların aşılması durumunda anlamlı hata mesajlarının döndürülmesi.
Raporlama: Tüm kayıtların sınıf, eğitmen ve ders bilgileriyle birlikte listelenmesi.
🛠️ Teknolojiler
Dil: Python 3.x
Veritabanı: SQLite3
📂 Veritabanı Şeması
Öğrenci: ID, Ad-Soyad, Cinsiyet.
Egitmen: ID, Ad-Soyad, Uzmanlık Alanı, Ders Adı.
Siniflar: ID, Sınıf Adı, Eğitmen ID.
Kayıtlar: Kayıt ID, Öğrenci ID, Sınıf ID, Kayıt Tarihi.
🚀 Nasıl Çalıştırılır?
Bilgisayarınızda Python yüklü olduğundan emin olun.

Projeleri okuyun.

Terminal veya komut satırını açarak proje dizinine geçiş.

Aşağıdaki çalıştırma:

python proje_5_online_kurs_platformu.py
Program büyüklüğünü, önce veritabanını oluşturacak, ardından örnek verileri yükleyecek ve kota sınırları içinde test ederek sonucu terminale yazdıracaktır.

📝 Örnek Çıktı
--- İşlem Raporu ---
Başarılı: Öğrenci 1 Sınıf 1'ye eklendi.
...
Hata: Öğrenci 6 eklenemedi -> Hata: Bu sınıfın ERKEK öğrenci kotası (2) dolmuştur!

--- Güncel Sınıf Listesi ---
Sınıf: Sinif-A | Hoca: Hakan Hoca | Ders: Analiz I | Öğrenci: Ayşe Yılmaz (Kız)
