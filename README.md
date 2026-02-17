# FitCore -- Evde Egzersiz Uygulaması

**Sürüm:** v1.0.0\
**Geliştirme Tarihi:** Kasım 2025

## 📌 Projenin Amacı

Evde spor yapmak isteyen kullanıcıların seviyelerine uygun hazır
egzersiz programlarına ulaşmasını, program detaylarını incelemesini ve
kendi ilerlemesini takip edebilmesini sağlayan sade ve işlevsel bir
mobil fitness uygulaması geliştirmek.

Uygulama, kullanıcıların kişisel bilgilerini girerek profil
oluşturmasına, egzersiz listelerini görüntülemesine ve aktif
programlarını takip etmesine olanak sağlar.

##  Kullanılan Teknolojiler

-   Flutter
-   Dart
-   Firebase (Authentication)
-   SharedPreferences
-   State Management: setState

##  Öne Çıkan Özellikler

-   Firebase ile kullanıcı kaydı ve girişi\
-   Kullanıcının profil bilgilerinin alınması\
-   Hazır egzersiz programlarının listelenmesi\
-   Program detay sayfaları\
-   Aktif program takibi\
-   Minimal ve responsive UI

##  Sayfa Görevleri ve İçerikleri

### main.dart

-   Uygulamanın giriş noktasıdır.
-   Firebase kurulumu ve route tanımları burada yapılır.

### login_page.dart

-   Kullanıcı giriş ekranı.
-   Firebase Authentication ile doğrulama yapılır.

### register_page.dart

-   Kullanıcı kayıt formu.
-   Bilgiler Firebase Authentication ile kaydedilir.

### user_info_form_page.dart

-   Kullanıcının profil detay bilgilerini gireceği form.

### home_page.dart

-   Ana menü, program listeleri ve yönlendirme butonları.

### ready_programs_page.dart

-   Hazır egzersiz programlarının listesi.

### program_detail_view.dart

-   Seçilen programın egzersiz detayları.

### active_program_page.dart

-   Kullanıcının başlattığı programın günlük egzersizleri.

### exercise_list_page.dart

-   Tüm egzersiz hareketlerinin genel listesi ve açıklamaları.

### day_detail_page.dart

-   Günlük egzersizlerin adım adım gösterimi.

### settings_page.dart

-   Tema, bildirim ve çıkış seçenekleri.

##  Kod Yapısı

    lib/
     ├── datas/
     ├── logic/
     ├── pages/
     ├── services/
     ├── theme/
     └── main.dart

##  Login Bilgilerinin Saklanması

-   Oturum bilgisi SharedPreferences ile tutulur.
-   Uygulama açıldığında otomatik giriş yapılabilir.

##  Firebase Authentication

Kullanılan metotlar: - createUserWithEmailAndPassword\
- signInWithEmailAndPassword

##  Geliştirme Ortamı

-   Flutter SDK 3.x\
-   Dart \>= 3.0.0\
-   Android Studio\
-   Emülatör & fiziksel cihaz testleri
