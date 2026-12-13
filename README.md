# Tugas 9 - Integrasi Firebase Auth & Push Notification FCM (PHP)

Project aplikasi mobile berbasis Flutter (`latihan_flutter_9`) yang menggabungkan autentikasi pengguna melalui Firebase Authentication dengan sistem penerimaan push notification real-time dari server PHP lokal via Firebase Cloud Messaging (FCM).

## Biodata Mahasiswa
* **Nama:** Fadhil Abi Untoro
* **NIM:** 1124160100
* **Kelas:** TI24 P SE3
* **Program Studi:** Teknik Informatika - Software Engineering

## Alur Kerja & Implementasi
1. **Autentikasi & Registrasi Token:** Setelah berhasil login menggunakan akun Firebase, aplikasi meminta izin notifikasi perangkat, mendaftarkan channel notifikasi lokal (`high_importance_channel`), serta mengambil **FCM Device Token** dan berlangganan topic `kelas`.
2. **Pengiriman Pesan via PHP (`backend/php/index.php`):** Script PHP menandatangani JWT menggunakan private key dari `service-account.json` untuk memperoleh OAuth 2.0 Access Token, lalu mengirimkan payload notifikasi melalui endpoint **FCM HTTP v1 API**.
3. **Penerimaan & Navigasi Detail:** Notifikasi yang dikirim dari dashboard web lokal (`http://localhost:8000`) langsung diterima oleh perangkat Android baik saat aplikasi aktif (*foreground*), berjalan di latar belakang (*background*), maupun tertutup (*terminated*), dan membuka halaman detail pesan ketika diklik.

## Dokumentasi Tampilan
<table>
  <tr>
    <td align="center"><b>1. Dashboard Pengirim Notifikasi (PHP)</b></td>
    <td align="center"><b>2. Profil Pengguna & Notifikasi Masuk</b></td>
    <td align="center"><b>3. Tampilan Notifikasi</b></td>
    <td align="center"><b>4. Setiap user memiliki device</b></td>
    <td align="center"><b>5. Terlihat user telah membaca</b></td>
  </tr>
  <tr>
    <td align="center"><img src="screenshot/ss3.jpeg" width="260" alt="Dashboard Pengirim Notifikasi PHP"></td>
    <td align="center"><img src="screenshot/ss1.jpeg" width="260" alt="Profil Pengguna dan Notifikasi Masuk"></td>
    <td align="center"><img src="screenshot/ss2.jpeg" width="260" alt="Tampilan notifikasi"></td>
    <td align="center"><img src="screenshot/ss5.jpeg" width="260" alt="Setiap user memiliki device"></td>
    <td align="center"><img src="screenshot/ss4.jpeg" width="260" alt="Terlihat user telah membaca"></td>
    
  </tr>
</table>