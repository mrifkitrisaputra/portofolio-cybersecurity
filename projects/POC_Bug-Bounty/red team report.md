# PENETRATION TESTING REPORT

## Target: Ip 10.10.200.129/24

## 1. Ringkasan Eksekutif

Pada tanggal 13 Desember 2025, tim keamanan (Red Team) melakukan uji penetrasi (Penetration Testing) terhadap server internal dengan alamat IP **10.10.200.129/24** Tujuan pengujian ini adalah untuk mengidentifikasi kerentanan keamanan yang dapat dimanfaatkan oleh pihak tidak bertanggung jawab.

**Kesimpulan Utama:** Tim penguji menemukan kerentanan KRITIS (Critical) pada layanan transfer file (FTP). Kerentanan ini memungkinkan penyerang eksternal untuk mengambil alih kendali penuh server (Root Access) tanpa memerlukan kata sandi. Sebagai bukti dampak, tim berhasil mengakses dan menyalin dokumen rahasia perusahaan        **(rahasia.txt)**.

Rekomendasi Strategis: Manajemen sangat disarankan untuk segera menonaktifkan server tersebut dari jaringan atau melakukan pembaruan perangkat lunak secara total, karena risiko kebocoran data sangat tinggi.

**Severity:** **Critical**

## 2. Scope & Rule

### In Scope

* Sistem target: Metasploitable
* Seluruh layanan jaringan yang terekspos pada host target

### Out of Scope

* Serangan Denial of Service (DoS)
* Penghapusan atau modifikasi data
* Pembuatan mekanisme persistensi

## 3. Metodologi
Pengujian keamanan ini menggunakan pendekatan **Cyber Kill Chain** untuk mensimulasikan tahapan serangan yang realistis, sebagaimana dilakukan oleh aktor ancaman di dunia nyata.

Tahapan yang digunakan meliputi:

1. **Reconnaissance** – Pengumpulan informasi awal dan identifikasi layanan yang terekspos
2. **Weaponization** – Identifikasi kerentanan yang dapat dimanfaatkan
3. **Delivery** – Interaksi awal dengan layanan target
4. **Exploitation** – Pemanfaatan kerentanan untuk memperoleh akses
5. **Installation** – *Tidak dilakukan* (sesuai aturan pengujian)
6. **Command and Control** – Validasi kendali terhadap sistem
7. **Actions on Objectives** – Akses data sensitif untuk membuktikan dampak
8. **Covering Tracks** – Meminimalkan jejak dan tidak meninggalkan persistensi

## 4. Identifikasi Kerentanan

### Kerentanan: VSFTPD 2.3.4 Backdoor Command Execution

* **Tingkat Resiko**: 🔴 Critical
* **CVSS v2 Score**: 10.0 (Tertinggi)
* **CVE ID**: CVE-2011-2523

**Deskripsi Teknis**

Layanan vsftpd (Very Secure FTP Daemon) versi 2.3.4 yang berjalan pada port 21 mengandung kode berbahaya (backdoor) yang disisipkan oleh penyusup ke dalam kode sumber asli pada tahun 2011.

Mekanisme backdoor ini terpicu jika pengguna mengirimkan username yang diakhiri dengan simbol smiley face :). Setelah terpicu, sistem secara otomatis membuka shell interaktif pada port TCP 6200 dengan hak akses tertinggi (root), melewati semua mekanisme otentikasi password.

## 5. Proof Of Concept

1.  **Reconnaissance**
    
    Tim melakukan pemindaian menggunakan Nmap untuk memverifikasi layanan yang berjalan.

    ![f](./documetation/Screenshot%202025-12-13%20084402.png)

    Terlihat jelas pada hasil diatas, bahwa target menjalankan versi perangkat lunak yang diketahui memiliki celah keamanan publik.

2.  **Exploitation**
    
    Tim Menggunakan framework Metasploit, modul `exploit/unix/ftp/vsftpd_234_backdoor` dijalankan terhadap target.

    ![f](./documetation/Screenshot%202025-12-13%20084858.png)

    Metasploit menunjukkan sesi shell berhasil dibuka (Session 1 opened).

3.  **Post-Exploitation**
    
    Setelah mendapatkan akses shell, tim melakukan verifikasi identitas pengguna `whoami` dan mengambil sampel data sensitif `rahasia.txt` sebagai bukti dampak `proof of impact`.

    ![f](./documetation/Screenshot%202025-12-13%20090738.png)

    TIm mendapatkan akses Root dan berhasil membaca file rahasia.

## 6. Analisis Dampak Bisnis

Jika kerentanan ini dieksploitasi oleh aktor jahat (black hat hacker), dampaknya meliputi:

1. Hilangnya Kerahasiaan `Confidentiality`: Penyerang dapat menyalin seluruh data pelanggan, laporan keuangan, dan properti intelektual perusahaan.
2. Hilangnya Integritas `Integrity`: Penyerang dapat memodifikasi data, menanam virus/ransomware, atau mengubah konfigurasi sistem tanpa terdeteksi.
3. Hilangnya Ketersediaan `Availability`: Penyerang dapat menghapus file sistem `rm -rf /` yang menyebabkan server mati total, mengganggu operasional bisnis.

## 7. Rekomendasi Mitigasi

Untuk mengurangi risiko keamanan, disarankan langkah-langkah berikut:

1. Menghapus atau memperbarui layanan VSFTPD ke versi yang aman
2. Menonaktifkan layanan FTP jika tidak diperlukan
3. Membatasi akses layanan menggunakan firewall
4. Menerapkan manajemen patch secara berkala
5. Melakukan pengujian keamanan rutin
