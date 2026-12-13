# Notifikasi Kampus — Flutter & Firebase (Tugas 9)

Aplikasi mobile Flutter yang terhubung dengan Firebase Authentication, Firebase Cloud Messaging (FCM), dan backend REST API (`notification_api` menggunakan Python Flask dan MySQL) untuk kirim notifikasi ke banyak perangkat sekaligus.

## Fitur yang Dibuat
- **Login Firebase:** Masuk pakai akun email & password, lalu otomatis mengirim Firebase ID Token ke backend di setiap request.
- **Registrasi Device Otomatis:** Begitu user login, FCM token HP langsung tersimpan ke database MySQL (`POST /api/me/devices`), dan terhapus otomatis saat logout (`DELETE /api/me/devices/<token>`).
- **Push Notification Multi-Device:** Notifikasi dari web admin masuk secara real-time, baik saat aplikasi sedang dibuka, di latar belakang, maupun ditutup.
- **Riwayat Notifikasi & Profil:** Menampilkan daftar notifikasi masuk, status sudah dibaca/belum, serta edit nama profil pengguna.

## Cara Menjalankan

Sebelum menjalankan aplikasi, pastikan backend `notification_api` (Laragon MySQL & Python Flask di port `5000`) sudah aktif dan file `google-services.json` sudah ada di folder `android/app/`.

**1. Jalanin lewat kabel USB / Wi-Fi lokal:**

    flutter pub get
    flutter run --dart-define=API_BASE_URL=http://<IP-LAPTOP>:5000/api

**2. Build APK untuk dites ke banyak HP (via Ngrok):**

    flutter build apk --release --dart-define=API_BASE_URL=https://<SUBDOMAIN-NGROK>.ngrok-free.dev/api

Hasil file APK-nya ada di `build/app/outputs/flutter-apk/app-release.apk`.

## Hasil Pengujian 6 Perangkat

Pengujian dilakukan dengan membagikan `app-release.apk` ke 6 HP Android berbeda yang login menggunakan 6 akun terpisah.

### 1. 6 Device Terdaftar di Dashboard Web
![Dashboard 6 Devices](screenshots/dashboard-6-devices.png)

### 2. Riwayat Pengiriman Notifikasi dari Web Admin
![Riwayat Notifikasi](screenshots/riwayat-notifikasi.png)

### 3. Notifikasi Masuk di 6 HP
| Perangkat 1 | Perangkat 2 | Perangkat 3 |
| :---: | :---: | :---: |
| ![HP 1](screenshots/notif-rinda.png) | ![HP 2](screenshots/notif-rani.png) | ![HP 3](screenshots/notif-khilman.png) |

| Perangkat 4 | Perangkat 5 | Perangkat 6 |
| :---: | :---: | :---: |
| ![HP 4](screenshots/notif-ilyas.png) | ![HP 5](screenshots/notif-anom.png) | ![HP 6](screenshots/notif-nathan.png) |