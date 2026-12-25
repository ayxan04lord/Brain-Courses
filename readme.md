# 🎓 Brain Courses - Kurs İdarəetmə Sistemi

Çoxdilli (Azərbaycan, İngilis, Rus) kurs idarəetmə platforması. CodeIgniter 3 framework-ü ilə hazırlanmış modern və funksional veb tətbiq.

[![PHP Version](https://img.shields.io/badge/PHP-8.0%2B-blue)](https://www.php.net/)
[![CodeIgniter](https://img.shields.io/badge/CodeIgniter-3.x-orange)](https://codeigniter.com/)
[![MySQL](https://img.shields.io/badge/MySQL-8.0-green)](https://www.mysql.com/)
[![License](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

---

## 📋 Mündəricat

- [Xüsusiyyətlər](#-xüsusiyyətlər)
- [Sistem Tələbləri](#-sistem-tələbləri)
- [Quraşdırma](#-quraşdırma)
- [Konfiqurasiya](#️-konfiqurasiya)
- [İstifadə](#-istifadə)
- [Layihə Strukturu](#-layihə-strukturu)
- [Texnologiyalar](#-texnologiyalar)
- [Müəllif](#-müəllif)

---

## ✨ Xüsusiyyətlər

### 🎯 Əsas Funksionallıqlar

- **🌍 Çoxdilli Dəstək** - Azərbaycan, İngilis və Rus dilləri
- **📚 Kurs İdarəetməsi** - Kursların yaradılması, redaktəsi və silinməsi
- **📂 Kateqoriya Sistemi** - Kurslar üçün kateqoriya idarəetməsi
- **🎞️ Slider İdarəetməsi** - Dinamik ana səhifə slider-ləri
- **🤝 Tərəfdaş İdarəetməsi** - Partnyorlar bölməsi
- **📧 Əlaqə Forması** - İstifadəçi mesajları üçün əlaqə forması
- **🔐 Admin Paneli** - Tam funksional idarəetmə paneli
- **📱 Responsive Dizayn** - Mobil və desktop uyğunluq

### 🛡️ Təhlükəsizlik

- CSRF (Cross-Site Request Forgery) qorunması
- SQL Injection qorunması
- XSS (Cross-Site Scripting) filtrasiyası
- Şifrələnmiş parol saxlanması (MD5)
- Session əsaslı autentifikasiya

---

## 🔧 Sistem Tələbləri

### Minimum Tələblər

| Komponent | Versiya |
|-----------|---------|
| **PHP** | 8.0 və ya daha yüksək |
| **MySQL/MariaDB** | 8.0+ / 10.4+ |
| **Apache** | 2.4+ |
| **mod_rewrite** | Aktiv olmalıdır |

### PHP Uzantıları

```
- mysqli
- mbstring
- openssl
- json
- session
```

### Tövsiyə olunan Server Mühiti

**XAMPP / WAMP / MAMP**
- **HTTP Server:** Apache 2.4+
- **PHP:** 8.0 və ya 8.1
- **Database:** MySQL 8.0 / MariaDB 10.4+
- **Encoding:** UTF-8 (utf8mb4_general_ci)

---

## 📥 Quraşdırma

### 1️⃣ Layihəni Yükləyin

```bash
# Git ilə klonlama
git clone https://github.com/ayxansumqayit/course.git

# və ya ZIP faylını yükləyin və açın
```

### 2️⃣ XAMPP/WAMP Quraşdırması

#### **Windows (XAMPP)**

```bash
# Layihəni htdocs qovluğuna köçürün
C:\xampp\htdocs\course\

# XAMPP Control Panel açın və Apache və MySQL-i başladın
```

#### **macOS (MAMP)**

```bash
# Layihəni htdocs qovluğuna köçürün
/Applications/MAMP/htdocs/course/
```

#### **Linux**

```bash
# Layihəni Apache document root-a köçürün
/var/www/html/course/

# İcazələri təyin edin
sudo chown -R www-data:www-data /var/www/html/course/
sudo chmod -R 755 /var/www/html/course/
```

### 3️⃣ Verilənlər Bazasını Yaradın

#### **phpMyAdmin ilə:**

1. Brauzerinizə `http://localhost/phpmyadmin` yazın
2. Sol tərəfdə **"New"** düyməsinə basın
3. Database adı: `brain_courses`
4. Collation: `utf8mb4_general_ci`
5. **"Create"** düyməsinə basın
6. **"Import"** tab-ına keçin
7. `brain_courses.sql` faylını seçin və import edin

#### **Terminal/CMD ilə:**

```bash
# MySQL-ə daxil olun
mysql -u root -p

# Verilənlər bazası yaradın
CREATE DATABASE brain_courses CHARACTER SET utf8mb4 COLLATE utf8mb4_general_ci;

# SQL faylını import edin
USE brain_courses;
SOURCE /path/to/brain_courses.sql;

# və ya birbaşa
mysql -u root -p brain_courses < brain_courses.sql
```

### 4️⃣ Konfiqurasiya Fayllarını Yeniləyin

**Database Konfiqurasiyası** (`application/config/database.php`):

```php
$db['default'] = array(
    'hostname' => 'localhost',
    'username' => 'root',      // MySQL istifadəçi adınız
    'password' => '',          // MySQL şifrəniz
    'database' => 'brain_courses',
    'dbdriver' => 'mysqli',
    'char_set' => 'utf8',
    'dbcollat' => 'utf8_general_ci',
);
```

**Base URL Konfiqurasiyası** (`application/config/config.php`):

```php
// XAMPP üçün (htdocs root-da):
$config['base_url'] = 'http://localhost/';

// və ya alt qovluqda:
$config['base_url'] = 'http://localhost/course/';
```

### 5️⃣ Brauzerinizi Açın

```
http://localhost/
```

🎉 **Layihə hazırdır!**

---

## ⚙️ Konfiqurasiya

### Session Konfiqurasiyası

```php
// application/config/config.php
$config['sess_driver'] = 'files';
$config['sess_save_path'] = NULL;
$config['sess_expiration'] = 7200; // 2 saat
```

### Email Konfiqurasiyası

```php
// application/config/email.php (yaradın)
$config['protocol'] = 'smtp';
$config['smtp_host'] = 'your-smtp-host.com';
$config['smtp_port'] = 587;
$config['smtp_user'] = 'your-email@example.com';
$config['smtp_pass'] = 'your-password';
$config['mailtype'] = 'html';
$config['charset'] = 'utf-8';
```

### Upload Konfiqurasiyası

Şəkil yükləmə qovluqlarına yazma icazəsi verin:

```bash
# Windows (PowerShell - Admin olaraq)
icacls "C:\xampp\htdocs\course\uploads" /grant Everyone:F

# Linux/macOS
chmod -R 777 uploads/
```

---

## 📖 İstifadə

### Admin Paneli

**URL:** `http://localhost/admin_login`

**Default Login:**
- **İstifadəçi adı:** `ayxan`
- **Şifrə:** `123`

> ⚠️ **Təhlükəsizlik:** İstifadəyə verməzdən əvvəl admin şifrəsini dəyişdirin!

### Şifrəni Dəyişmək

1. phpMyAdmin açın
2. `brain_courses` verilənlər bazasını seçin
3. `admin` cədvəlinə gedin
4. Yeni şifrəni MD5 hash-ə çevirin: https://www.md5hashgenerator.com/
5. `a_password` sahəsini yeniləyin

```sql
-- Və ya SQL sorğusu ilə:
UPDATE admin SET a_password = MD5('yeni_şifrə') WHERE a_username = 'ayxan';
```

### Dil Dəyişmək

Səhifənin yuxarı sağ hissəsindəki bayraq ikonalarına basaraq dili dəyişə bilərsiniz:
- 🇦🇿 Azərbaycan
- 🇬🇧 English
- 🇷🇺 Русский

---

## 📁 Layihə Strukturu

```
course/
├── application/
│   ├── config/           # Konfiqurasiya faylları
│   ├── controllers/      # Controller faylları
│   │   ├── Admin_controller.php
│   │   ├── User_controller.php
│   │   └── Language_Switcher.php
│   ├── models/          # Model faylları
│   │   ├── Admin_model.php
│   │   └── User_model.php
│   ├── views/           # View faylları
│   │   ├── admin/       # Admin panel görünüşləri
│   │   └── user/        # İstifadəçi görünüşləri
│   ├── language/        # Çoxdilli fayllar
│   │   ├── az/          # Azərbaycan
│   │   ├── en/          # İngilis
│   │   └── ru/          # Rus
│   └── hooks/           # Hook faylları
├── public/              # Public assets
│   ├── assets/          # CSS, JS, şəkillər
│   └── admin/           # Admin assets
├── system/              # CodeIgniter core
├── uploads/             # Yüklənmiş fayllar
│   ├── courses/         # Kurs şəkilləri
│   ├── slider/          # Slider şəkilləri
│   └── partners/        # Partner logoları
├── .gitignore
├── .htaccess
├── brain_courses.sql    # Database backup
├── index.php            # Giriş nöqtəsi
└── readme.md           # Bu fayl
```

---

## 🛠 Texnologiyalar

### Backend
- **Framework:** CodeIgniter 3.x
- **Language:** PHP 8.0+
- **Database:** MySQL 8.0 / MariaDB 10.4+

### Frontend
- **HTML5** - Struktur
- **CSS3** - Stil
- **JavaScript** - İnteraktivlik
- **Bootstrap 4** - Responsive framework
- **jQuery** - DOM manipulyasiyası
- **Font Awesome** - İkonlar
- **Owl Carousel** - Slider

### Database Schema

```
Cədvəllər:
├── admin          # Admin istifadəçilər
├── category       # Kurs kateqoriyaları
├── courses        # Kurslar
├── slider         # Ana səhifə slider-lər
├── partners       # Tərəfdaşlar
└── contact        # Əlaqə mesajları
```

---

## 🚀 Deployment (İstifadəyə Vermə)

### Production üçün Addımlar

1. **Environment-i dəyişin:**

```php
// index.php
define('ENVIRONMENT', 'production');
```

2. **Database konfiqurasiyasını yeniləyin**
3. **Base URL-i domen adınıza dəyişin**
4. **Error reporting-i söndürün:**

```php
// application/config/config.php
$config['log_threshold'] = 1; // Yalnız error-lar
```

5. **Təhlükəsizlik yoxlaması:**
   - Admin şifrəsini dəyişin
   - Upload qovluqlarını qoruyun
   - SSL sertifikatı əlavə edin (HTTPS)

---

## 🐛 Problemlərin Həlli

### "404 Page Not Found" xətası

```bash
# 1. mod_rewrite-ın aktiv olduğunu yoxlayın
# httpd.conf faylında:
LoadModule rewrite_module modules/mod_rewrite.so

# 2. .htaccess faylının olduğunu yoxlayın
# 3. Base URL-i düzgün təyin edin
```

### CSS/JS yüklənmir

```php
// config.php-də base_url-ı yoxlayın
$config['base_url'] = 'http://localhost/'; // Slash ile bitməlidir
```

### Session xətası

```php
// autoload.php-də session library-nin yüklənməsini yoxlayın
$autoload['libraries'] = array('database', 'session');
```

### Database bağlantı xətası

```php
// database.php-də məlumatları yoxlayın
'hostname' => 'localhost',
'username' => 'root',
'password' => '',
'database' => 'brain_courses',
```

---

## 📝 Lisenziya

Bu layihə MIT lisenziyası altında paylanır. Ətraflı məlumat üçün [LICENSE](LICENSE) faylına baxın.

---

## 👨‍💻 Müəllif

**Ayxan Mustafayev**

- GitHub: [@ayxansumqayit](https://github.com/ayxansumqayit)
- Email: ayxan.mustafayev.2004@mail.ru

---

## 🙏 Təşəkkürlər

Bu layihə Brain Academy kurslarında sertifikat əldə etmək üçün hazırlanmışdır.

---

## 📞 Dəstək

Suallarınız və ya problemləriniz varsa, zəhmət olmasa GitHub Issues bölməsində yeni issue yaradın.

**Layihədə uğurlar! 🚀**
