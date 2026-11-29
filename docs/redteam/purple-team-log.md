# PURPLE TEAM LOG

## TEK1314 -- Keamanan Siber \| Kelompok 7

**Proyek:** Purple Team Loop -- Target Node Replika\
**Lingkungan:** VirtualBox Lab\
**Target:** Ubuntu Server / MUSH Dashboard\
**IP Target:** `192.168.7.5`\
**IP Red Team:** `192.168.7.100`\
**Periode dokumentasi:** November 2026

------------------------------------------------------------------------

## 1. Tujuan

Dokumen ini mencatat pelaksanaan Purple Team Loop yang dilakukan oleh
Red Team dan Blue Team pada lingkungan replika proyek PBL Keamanan
Siber.

Setiap skenario didokumentasikan melalui lima tahapan:

1.  **Attack:** Red Team menjalankan simulasi serangan.
2.  **Detection:** Blue Team memantau aktivitas melalui Security Onion
    dan log host.
3.  **Analysis:** Tim menganalisis hasil pengujian, dampak, serta akar
    masalah.
4.  **Mitigation:** Blue Team menerapkan kontrol keamanan untuk
    mengurangi risiko.
5.  **Verification:** Red Team melakukan pengujian ulang untuk memeriksa
    efektivitas mitigasi.

Seluruh pengujian dilakukan pada lingkungan replika dan tidak ditujukan
pada sistem produksi.

## 2. Arsitektur Pengujian

  Host                         Peran                     IP Address
  ---------------------------- ------------------------- ----------------------------
  Kali Linux                   Red Team / Attacker       `192.168.7.100`
  Ubuntu Server (mushserver)   Target / MUSH Dashboard   `192.168.7.5`
  Security Onion               Blue Team / Monitoring    Sesuaikan dengan IP aktual

**Teknologi yang digunakan:**

-   Kali Linux
-   Ubuntu Server
-   Nmap
-   Wireshark
-   Hydra
-   Security Onion
-   SQuert
-   Kibana
-   UFW
-   Fail2Ban
-   MUSH Dashboard (Flask)
-   PostgreSQL

## 3. Ringkasan Hasil Purple Team Loop

  ------------------------------------------------------------------------------
  ID             Skenario         Hasil Serangan Deteksi         Mitigasi /
                                                                 Verifikasi
  -------------- ---------------- -------------- --------------- ---------------
  S1             Reconnaissance   Host aktif,    Alert Nmap      UFW dan
                 (Nmap)           port SSH dan   ditemukan di    pembatasan
                                  HTTP terbuka;  SQuert          PostgreSQL
                                  PostgreSQL                     diterapkan;
                                  filtered                       hasil scan
                                                                 ulang perlu
                                                                 dibedakan dari
                                                                 baseline

  S2             Web Application  SQL Injection  Trafik HTTP     Parameterized
                 Security         berhasil pada  terlihat di     query
                                  versi BEFORE;  Kibana; alert   diterapkan;
                                  Stored XSS     spesifik        SQLi AFTER
                                  diuji          payload belum   ditolak dan XSS
                                                 terkonfirmasi   tampil sebagai
                                                                 teks

  S3             SSH Unauthorized Percobaan      Fail2Ban        SSH hardening,
                 Access           akses SSH dari mencatat        UFW, dan
                                  Kali; baseline aktivitas;      Fail2Ban
                                  Hydra tidak    trafik SSH      diterapkan; IP
                                  dilakukan      terlihat di     belum terbukti
                                  setelah        Kibana          diblokir
                                  hardening                      
  ------------------------------------------------------------------------------

**Catatan:** Deteksi trafik atau aktivitas pada host tidak selalu
berarti Security Onion menghasilkan alert spesifik untuk teknik serangan
tersebut.

------------------------------------------------------------------------

# 4. Detail Purple Team Loop

## Skenario 1 -- Reconnaissance dan Enumerasi (Nmap)

### Tahap 1 -- Attack

**Pelaksana:** Red Team\
**Attacker:** Kali Linux (`192.168.7.100`)\
**Target:** Ubuntu Server (`192.168.7.5`)\
**Tools:** Nmap dan Wireshark

Red Team melakukan pemindaian port dan identifikasi layanan pada target
menggunakan Nmap.

Perintah pengujian:

``` bash
nmap -sS -sV -p 22,80,5432 -O -oN b2-nmap-before.txt 192.168.7.5
```

Hasil aktual:

  Port       Status     Service      Versi
  ---------- ---------- ------------ -----------------------
  22/tcp     Open       SSH          OpenSSH 9.6p1
  80/tcp     Open       HTTP         Werkzeug 3.1.9
  5432/tcp   Filtered   PostgreSQL   Tidak teridentifikasi

Host target berhasil terdeteksi aktif.

**Kesimpulan:** Red Team berhasil melakukan reconnaissance dan
mengidentifikasi layanan SSH serta HTTP yang dapat dijangkau dari
jaringan pengujian. Port PostgreSQL terdeteksi filtered.

### Tahap 2 -- Detection

**Pelaksana:** Blue Team\
**Tools:** Security Onion dan SQuert

Aktivitas pemindaian diperiksa melalui alert SQuert.

Alert yang ditemukan:

1.  `ET SCAN Potential SSH Scan OUTBOUND` -- SID `2003068`.
2.  `ET SCAN Nmap Scripting Engine User-Agent Detected` -- SID
    `2009358`.
3.  `ET SCAN NMAP OS Detection Probe` -- SID `2018489`.
4.  `ET SCAN Possible Nmap User-Agent Observed` -- SID `2024364`.

Alert tersebut menunjukkan adanya aktivitas pemindaian dan karakteristik
trafik Nmap dari mesin penguji.

**Kesimpulan:** Aktivitas reconnaissance terdeteksi melalui beberapa
signature pada Security Onion.

### Tahap 3 -- Analysis

Hasil pemindaian menunjukkan bahwa layanan SSH dan HTTP dapat dijangkau
dari segmen jaringan pengujian.

Informasi versi layanan juga dapat diperoleh melalui service detection
Nmap.

Akar masalah yang ditemukan adalah layanan SSH dan HTTP dapat diakses
dari jaringan lab, sehingga informasi layanan dapat dikumpulkan oleh
mesin penguji.

### Tahap 4 -- Mitigation

Blue Team menerapkan pembatasan akses jaringan menggunakan UFW dan
membatasi layanan PostgreSQL agar hanya listen pada alamat localhost.

Kontrol yang didokumentasikan:

-   UFW diaktifkan.
-   Akses SSH dibatasi menggunakan aturan firewall.
-   Akses HTTP dibatasi sesuai kebutuhan jaringan lab.
-   PostgreSQL dikonfigurasi agar hanya listen pada `127.0.0.1:5432`.

### Tahap 5 -- Verification

Red Team melakukan pemeriksaan ulang terhadap target setelah penerapan
kontrol keamanan.

Hasil pemindaian yang terdokumentasi:

  Port       Status
  ---------- ----------
  22/tcp     Open
  80/tcp     Open
  5432/tcp   Filtered

**Kesimpulan verifikasi:** PostgreSQL tidak terjangkau melalui
pemindaian jaringan. SSH dan HTTP masih dapat dijangkau dari segmen lab
sesuai aturan akses yang diterapkan. Dengan demikian, mitigasi membatasi
paparan PostgreSQL, tetapi tidak menghilangkan seluruh layanan yang
terbuka.

------------------------------------------------------------------------

## Skenario 2 -- Web Application Security

### Tahap 1 -- Attack

**Pelaksana:** Red Team\
**Attacker:** Kali Linux (`192.168.7.100`)\
**Target:** MUSH Dashboard (`192.168.7.5`)\
**Tools:** Browser Firefox dan pengujian input aplikasi.

Pengujian dilakukan terhadap beberapa komponen aplikasi:

1.  SQL Injection pada halaman login.
2.  Stored Cross-Site Scripting (XSS) pada catatan batch.
3.  Pengujian akses API tanpa sesi autentikasi.
4.  Pemeriksaan konektivitas PostgreSQL.

**Hasil BEFORE:**

-   SQL Injection berhasil melewati proses login pada versi aplikasi
    sebelum perbaikan.
-   Pengujian Stored XSS dilakukan pada fitur catatan batch.
-   Pemeriksaan akses API dilakukan untuk mengetahui apakah endpoint
    dapat diakses tanpa autentikasi.
-   Ekstraksi data PostgreSQL tidak terkonfirmasi.

### Tahap 2 -- Detection

**Pelaksana:** Blue Team\
**Tools:** Security Onion, Kibana, dan log jaringan.

Trafik HTTP dari Kali Linux menuju Ubuntu Server ditemukan pada Kibana.

Salah satu event yang diperiksa menunjukkan:

  Field              Nilai
  ------------------ -----------------
  Source IP          `192.168.7.100`
  Destination IP     `192.168.7.5`
  Destination Port   `80`
  Method             `POST`
  URI                `/`
  Status             `302 FOUND`

Event tersebut membuktikan adanya komunikasi HTTP POST dari mesin
penguji ke target.

**Catatan analisis:** Event HTTP tersebut tidak memuat payload request
secara lengkap. Oleh karena itu, event tersebut tidak dapat digunakan
sebagai bukti bahwa Security Onion secara spesifik mendeteksi payload
SQL Injection atau XSS.

### Tahap 3 -- Analysis

Akar masalah SQL Injection pada versi BEFORE adalah penggunaan input
pengguna secara langsung dalam penyusunan query SQL menggunakan f-string
tanpa parameterisasi.

Kondisi tersebut memungkinkan input pengguna memengaruhi struktur query
SQL.

Pada pengujian XSS, input berupa payload script digunakan untuk menguji
apakah aplikasi menampilkan input tanpa penanganan yang aman.

### Tahap 4 -- Mitigation

Blue Team melakukan perbaikan pada aplikasi MUSH.

Kontrol yang diterapkan:

-   Mengganti query login yang rentan dengan parameterized query.
-   Menggunakan placeholder `%s` pada query database.
-   Memisahkan input pengguna dari struktur perintah SQL.
-   Melakukan penanganan output agar payload XSS tidak dieksekusi.
-   Membatasi akses API berdasarkan autentikasi atau sesi pengguna.

### Tahap 5 -- Verification

Red Team melakukan pengujian ulang pada versi AFTER.

Hasil pengujian:

  -----------------------------------------------------------------------
  Pengujian               BEFORE                  AFTER
  ----------------------- ----------------------- -----------------------
  SQL Injection login     Login berhasil dilewati Payload ditolak

  Stored XSS              Payload diuji dan       Payload ditampilkan
                          dieksekusi pada versi   sebagai teks
                          rentan                  

  API tanpa sesi          Pengujian akses         Mengembalikan
                          dilakukan               unauthorized

  PostgreSQL              Ekstraksi tidak         Tidak ada bukti
                          terkonfirmasi           ekstraksi
  -----------------------------------------------------------------------

**Kesimpulan verifikasi:** Perbaikan parameterized query mencegah
payload SQL Injection melewati login pada pengujian AFTER. Penanganan
output juga mencegah payload XSS dieksekusi.

------------------------------------------------------------------------

## Skenario 3 -- SSH Unauthorized Access

### Tahap 1 -- Attack

**Pelaksana:** Red Team\
**Attacker:** Kali Linux (`192.168.7.100`)\
**Target:** Ubuntu Server (`192.168.7.5`)\
**Tools:** Nmap, SSH client, dan Hydra pada tahap pengujian yang
tersedia.

Skenario ini bertujuan mengevaluasi keamanan autentikasi SSH pada Ubuntu
Server.

Pengujian mencakup pemeriksaan port SSH, percobaan akses autentikasi,
dan pemeriksaan log aktivitas.

**Catatan:** Baseline brute-force Hydra tidak dilakukan pada kondisi
awal yang belum di-hardening karena target telah menerapkan konfigurasi
keamanan SSH.

### Tahap 2 -- Detection

**Pelaksana:** Blue Team\
**Tools:** Security Onion, Kibana, Fail2Ban, dan `/var/log/auth.log`.

Bukti yang diperiksa:

-   Trafik SSH dari `192.168.7.100` menuju `192.168.7.5` terlihat di
    Kibana.
-   Log autentikasi Ubuntu mencatat aktivitas pengguna tidak valid,
    termasuk `Invalid user admin`.
-   Fail2Ban mendeteksi aktivitas pada jail `sshd`.

Pemeriksaan terakhir menunjukkan:

-   Total failed: 3.
-   Currently banned: 0.

**Kesimpulan:** Aktivitas autentikasi SSH teramati pada host dan trafik
SSH terlihat pada monitoring. Pemblokiran IP oleh Fail2Ban belum
terbukti pada pemeriksaan terakhir.

### Tahap 3 -- Analysis

Layanan SSH merupakan layanan administrasi yang dapat dijangkau dari
jaringan pengujian.

Percobaan autentikasi yang tidak sah dapat meningkatkan risiko akses
tanpa izin apabila konfigurasi autentikasi tidak dibatasi.

Akar masalah yang menjadi perhatian adalah paparan layanan SSH dan
risiko percobaan autentikasi berulang.

### Tahap 4 -- Mitigation

Blue Team menerapkan hardening SSH dan kontrol jaringan.

Kontrol yang didokumentasikan:

-   `PasswordAuthentication no`.
-   `PubkeyAuthentication yes`.
-   `PermitRootLogin no`.
-   `MaxAuthTries 3`.
-   UFW menerapkan pembatasan koneksi SSH.
-   Fail2Ban mengaktifkan jail `sshd`.

### Tahap 5 -- Verification

Pemeriksaan setelah hardening menunjukkan bahwa autentikasi menggunakan
password ditolak dan autentikasi diarahkan menggunakan public key.

Fail2Ban mendeteksi aktivitas pada jail SSH, tetapi status terakhir
menunjukkan `Currently banned = 0`.

**Kesimpulan verifikasi:** Konfigurasi SSH hardening telah membatasi
metode autentikasi. Namun, keberhasilan pemblokiran alamat IP oleh
Fail2Ban belum dapat dinyatakan karena tidak ditemukan status IP yang
sedang diblokir pada pemeriksaan terakhir.

------------------------------------------------------------------------

# 5. Evaluasi Keseluruhan

  -----------------------------------------------------------------------
  Aspek                               Hasil
  ----------------------------------- -----------------------------------
  Reconnaissance                      Nmap berhasil mengidentifikasi
                                      layanan target dan aktivitasnya
                                      terdeteksi oleh signature SQuert

  Web Application                     SQL Injection BEFORE berhasil;
                                      parameterized query dan penanganan
                                      XSS diterapkan pada AFTER

  SSH                                 Hardening SSH diterapkan; aktivitas
                                      autentikasi teramati; pemblokiran
                                      Fail2Ban belum terkonfirmasi
  -----------------------------------------------------------------------

## 6. Lessons Learned

Berdasarkan hasil pengujian, tim memperoleh beberapa pembelajaran:

1.  Pemindaian jaringan membantu mengidentifikasi layanan yang dapat
    dijangkau dari jaringan pengujian.
2.  Security Onion membantu Blue Team memantau dan menganalisis
    aktivitas jaringan melalui alert dan event.
3.  Parameterized query merupakan kontrol penting untuk mencegah SQL
    Injection.
4.  Penanganan output aplikasi diperlukan untuk mencegah eksekusi
    payload XSS.
5.  Hardening SSH dan pembatasan firewall dapat mengurangi risiko akses
    tidak sah.
6.  Keberadaan log atau event tidak selalu berarti serangan telah
    berhasil diblokir.
7.  Verifikasi harus menggunakan hasil pengujian ulang dan bukti yang
    sesuai.

## 7. Catatan Bukti dan Dokumentasi

Dokumentasi pendukung disimpan pada repository GitHub kelompok.

Bukti yang perlu dihubungkan atau dilengkapi:

  -----------------------------------------------------------------------
  Skenario                            Bukti
  ----------------------------------- -----------------------------------
  S1                                  IP Kali dan Ubuntu, hasil Nmap
                                      BEFORE, Wireshark, alert SQuert,
                                      hasil pemeriksaan AFTER

  S2                                  SQLi BEFORE/AFTER, XSS
                                      BEFORE/AFTER, API, event HTTP
                                      Kibana

  S3                                  SSH hardening, UFW, Fail2Ban, log
                                      autentikasi, event SSH Kibana
  -----------------------------------------------------------------------

**Catatan akhir:** Seluruh hasil pada dokumen ini didasarkan pada bukti
pengujian yang tersedia. Status yang belum terverifikasi tidak
dinyatakan sebagai keberhasilan mitigasi.
