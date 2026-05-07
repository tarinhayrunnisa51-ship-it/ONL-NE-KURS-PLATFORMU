# Online Kurs Platformu Veritabanı Yönetim Sistemi

Bu proje, bir online kurs platformunun öğrenci kayıtlarını, sınıf kontenjanlarını ve eğitmen atamalarını yöneten Python tabanlı bir veritabanı uygulamasıdır. SQLite kullanılarak geliştirilen sistem, iş kurallarını veritabanı seviyesinde (Trigger) koruyarak veri tutarlılığını en üst düzeye çıkarır.

## 🎯 Projenin Amacı

Sistemin temel amacı, sınıflardaki öğrenci dağılımını belirli kurallar çerçevesinde otomatik olarak denetlemektir. Özellikle cinsiyet bazlı kontenjan yönetimi ve toplam kapasite sınırlamaları ile manuel hata payını ortadan kaldırmayı hedefler.

## ✨ Özellikler

*   **İlişkisel Veritabanı Şeması:** Öğrenci, Eğitmen, Sınıflar ve Kayıtlar arasında güçlü bir ilişki yapısı.
*   **Akıllı Kontenjan Yönetimi (Triggers):**
    *   **Genel Kontenjan:** Tüm platform genelinde maksimum 200 öğrenci sınırı.
    *   **Cinsiyet Kotası:** Sınıf bazında maksimum **8 kız** ve **2 erkek** öğrenci sınırı.
*   **Otomatik Hata Yakalama:** Kayıt denemelerinde kotaların aşılması durumunda kullanıcıya anlamlı hata mesajları dönülmesi.
*   **Raporlama:** Tüm kayıtların sınıf, eğitmen ve ders bilgileriyle birlikte listelenmesi.

## 🛠️ Teknolojiler

*   **Dil:** Python 3.x
*   **Veritabanı:** SQLite3

## 📂 Veritabanı Şeması

1.  **Ogrenci:** ID, Ad-Soyad, Cinsiyet.
2.  **Egitmen:** ID, Ad-Soyad, Uzmanlık Alanı, Ders Adı.
3.  **Siniflar:** ID, Sınıf Adı, Eğitmen ID.
4.  **Kayitlar:** Kayıt ID, Öğrenci ID, Sınıf ID, Kayıt Tarihi.

## 🚀 Nasıl Çalıştırılır?

1.  Bilgisayarınızda Python yüklü olduğundan emin olun.
2.  Proje dosyalarını indirin.
3.  Terminal veya komut satırını açarak proje dizinine gidin.
4.  Aşağıdaki komutu çalıştırın:

    ```bash
    python proje_5_online_kurs_platformu.py
    ```

5.  Program çalıştığında, önce veritabanını oluşturacak, ardından örnek verileri yükleyecek ve kota sınırlarını test ederek sonucu terminale yazdıracaktır.

## 📝 Örnek Çıktı

```text
--- İşlem Raporu ---
Başarılı: Öğrenci 1 Sınıf 1'ye eklendi.
...
Hata: Öğrenci 6 eklenemedi -> Hata: Bu sınıfın ERKEK öğrenci kotası (2) dolmuştur!

--- Güncel Sınıf Listesi ---
Sınıf: Sinif-A | Hoca: Hakan Hoca | Ders: Analiz I | Öğrenci: Ayşe Yılmaz (Kız)
```