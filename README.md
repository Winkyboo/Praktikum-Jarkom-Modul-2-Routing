[![Review Assignment Due Date](https://classroom.github.com/assets/deadline-readme-button-22041afd0340ce965d47ae6ef1cefeee28c7c493a6346c4f15d667ab976d596c.svg)](https://classroom.github.com/a/1niUih_B)
| Name           | NRP        | Kelas     |
| ---            | ---        | ----------|
| Willy Marcelius | 5025241096 | Jarkom C |



## Put your topology config image here!

<img width="1228" height="952" alt="image" src="https://github.com/user-attachments/assets/76c1af99-019c-4811-8f2d-32a766e22537" />


## Put your GNS3 Project file here!

`https://drive.google.com/file/d/16bvl5Sm8HVQ9EnLaG4Td5h2abCtUycCm/view?usp=sharing`

<br>

## Soal 1

> Dokumentasikan hasil pengelompokan subnet yang telah dibuat.

> _Document the results of the subnet grouping that has been created._

**Answer:**

- Screenshot

  ![WhatsApp Image 2025-10-03 at 23 51 51_1caf9e06](https://github.com/user-attachments/assets/8c21afa5-60eb-4d1a-b941-f5d943807c08)


- Explanation

  `Untuk nomor 1 saya mengelompokkan subnet sesuai pada gambar yang saya cantumkan di atas.`

<br>

## Soal 2

> Lakukan konfigurasi routing agar setiap node dapat saling berkomunikasi. Pastikan setiap router dapat mengirimkan paket ke jaringan lain melalui tabel routing yang sesuai. Sertakan bukti bahwa Falcon bisa melakukan ping ke SpiderMan, DoctorStrange, dan ScarletWitch.

> _Configure routing so that each node can communicate with each other. Ensure each router can forward packets to other networks through the appropriate routing table. Include proof that Falcon can ping SpiderMan, Doctor Strange, and ScarletWitch._

**Answer:**

- Screenshot

  `Falcon ping ke SpiderMan`

  <img width="984" height="307" alt="image" src="https://github.com/user-attachments/assets/2f5fe3be-8518-4aad-b872-34cfa36a94fe" />

  `Falcon ping ke DoctorStrange`

  <img width="980" height="359" alt="image" src="https://github.com/user-attachments/assets/e45a2ab5-99fc-4245-9ae1-93acec62f325" />

  `Falcon ping ke ScarletWitch`

  <img width="983" height="340" alt="image" src="https://github.com/user-attachments/assets/b2f2605e-31fe-4195-8d48-046e29d6241d" />




- Explanation

  `Konfigurasi routing pada topologi ini dilakukan menggunakan metode Routing Statis. Setiap router secara manual dikonfigurasi untuk mengenali subnet-subnet yang tidak terhubung langsung dengannya. Sebagai contoh, pada router BlackPanther, ditambahkan rute statis untuk menuju jaringan-jaringan di seberang IronMan (seperti 10.200.5.0/24 milik ScarletWitch) dengan 10.200.1.1 (IP IronMan) sebagai gateway. Proses serupa dilakukan di semua router (IronMan, BlackWidow, Vision) untuk membangun tabel routing yang lengkap. Selain itu, fitur IP Forwarding diaktifkan pada setiap router (net.ipv4.ip_forward=1) agar mereka diizinkan untuk meneruskan paket data antar interfacenya. Bukti screenshot menunjukkan bahwa Falcon berhasil melakukan ping ke SpiderMan, DoctorStrange, dan ScarletWitch ini membuktikan bahwa konfigurasi routing statis telah berhasil diterapkan dan semua node dapat saling berkomunikasi di seluruh jaringan. sintaksnya adalah up ip route add <SUBNET TUJUAN>/<NETMASK> via <GATEWAY>`

<br>

## Soal 3

> Lakukan konfigurasi agar semua node dapat terhubung ke internet. Sertakan hasil uji coba dengan melakukan ping ke google.com dari node Falcon, CaptainAmerica, SpiderMan, dan Thor.

> _Configure all nodes to connect to the internet. Include test results by pinging google.com from the Falcon, CaptainAmerica, SpiderMan, and Thor nodes._

**Answer:**

- Screenshot

  `ping ke google.com dari node Falcon`

  <img width="982" height="477" alt="image" src="https://github.com/user-attachments/assets/485cbc35-a99e-4515-a7a3-559019e93149" />

  `ping ke google.com dari node CaptainAmerica`

  <img width="989" height="599" alt="image" src="https://github.com/user-attachments/assets/b698035a-6e70-4491-8f31-34fc7edf510a" />

  `ping ke google.com dari node SpiderMan`

  <img width="985" height="435" alt="image" src="https://github.com/user-attachments/assets/22f7a07b-99a3-4e7d-922d-5807b075697d" />

  `ping ke google.com dari node Thor`

  <img width="993" height="480" alt="image" src="https://github.com/user-attachments/assets/15e42b76-58b0-4712-9261-e10484979f67" />





- Explanation

  `Konfigurasi DNS: Semua node (baik statis maupun dinamis) dikonfigurasi untuk menggunakan DNS 192.168.122.1. Untuk klien dinamis, ini diatur melalui opsi DHCP di server CaptainAmerica. Ini memungkinkan node untuk menerjemahkan google.com menjadi alamat IP.
Default Route: Router IronMan bertindak sebagai gateway ke internet. Semua router internal lainnya (BlackPanther, BlackWidow, Vision) dikonfigurasi dengan default route yang mengarah ke IronMan. Ini memastikan semua lalu lintas yang menuju internet akan dikirimkan ke pintu keluar yang benar.
NAT (Network Address Translation): Di IronMan, iptables dikonfigurasi untuk melakukan NAT. Ini menerjemahkan alamat IP privat dari jaringan internal menjadi alamat IP publik milik IronMan, sehingga memungkinkan komunikasi dengan server di internet.`

<br>

## Soal 4

> Berikan Falcon alamat IP dalam rentang [Prefix IP].3.20 - [Prefix IP].3.25
> <br> </br>
> Berikan Hawkeye alamat IP dalam rentang [Prefix IP].4.30 - [Prefix IP].4.35
> <br> </br>
> Berikan Hulk alamat IP dalam rentang [Prefix IP].6.50 - [Prefix IP].6.55

<br>

> _Give Falcon an IP address in the range [IP Prefix].3.20 - [IP Prefix].4.35_
> <br> </br>
> _Give Hawkeye an IP address in the range [IP Prefix].4.30 - [IP Prefix].4.35_
> <br> </br>
> _Give Hulk an IP address in the range [IP Prefix].6.50 - [IP Prefix].6.55_

**Answer:**

- Screenshot

  `alamat IP Falcon`

  <img width="985" height="238" alt="image" src="https://github.com/user-attachments/assets/5cc2e07a-aeb5-4440-a86f-be864e02339c" />

  `alamat IP Hawkeye`

  <img width="991" height="219" alt="image" src="https://github.com/user-attachments/assets/ce1b596f-57dc-4489-a9f6-6356294f32d5" />

  `alamat IP Hulk`

  <img width="991" height="204" alt="image" src="https://github.com/user-attachments/assets/342d5b4b-93a3-4d38-99fd-5bf54a94f89e" />




- Explanation
```
  file konfigurasi DHCP Server (/etc/dhcp/dhcpd.conf) pada CaptainAmerica dimodifikasi seperti:
  1. Untuk Subnet 3 (jaringan Falcon), range diatur menjadi 10.200.3.20 10.200.3.25.
  2. Untuk Subnet 4 (jaringan Hawkeye), range diatur menjadi 10.200.4.30 10.200.4.35.
  3. Untuk Subnet 6 (jaringan Hulk), range diatur menjadi 10.200.6.50 10.200.6.55.
  4. Setelah menyimpan perubahan, layanan isc-dhcp-server di-restart.
```



<br>

## Soal 5

> Berikan ScarletWitch dan Thor alamat IP dalam rentang [Prefix IP].5.40 - [Prefix IP].5.45 dan [Prefix IP].5.100 - [Prefix IP].5.105

> _Give ScarletWitch and Thor IP addresses in the range [IP Prefix].5.40 - [IP Prefix].5.45 and [IP Prefix].5.100 - [IP Prefix].5.105_

**Answer:**

- Screenshot

  `alamat IP ScarletWitch`

  <img width="981" height="191" alt="image" src="https://github.com/user-attachments/assets/a1be04c1-e850-4908-a7f0-f932bab9ac39" />

  `alamat IP Thor`

  <img width="986" height="186" alt="image" src="https://github.com/user-attachments/assets/6909093e-28d2-400c-9422-4455806d0087" />



- Explanation

 ```
  file konfigurasi DHCP Server (/etc/dhcp/dhcpd.conf) pada CaptainAmerica dimodifikasi seperti:
  1. Untuk Subnet 5 (jaringan Thor & ScarletWitch), ditambahkan range 10.200.5.40 10.200.5.45; dan range 10.200.5.100 10.200.5.105;
  2. Setelah menyimpan perubahan, layanan isc-dhcp-server di-restart.
```

<br>

## Soal 6

> Berikan SpiderMan dan DoctorStrange alamat IP dalam rentang [Prefix IP].7.60 - [Prefix IP].7.65  dan [Prefix IP].7.110 - [Prefix IP].7.115

> _Give SpiderMan and DoctorStrange IP addresses in the ranges [IP Prefix].7.60 - [IP Prefix].7.65 and [IP Prefix].7.110 - [IP Prefix].7.115_

**Answer:**

- Screenshot

  `alamat IP SpiderMan`

  <img width="985" height="192" alt="image" src="https://github.com/user-attachments/assets/33badc9f-a73e-4204-b082-26c6b44e937f" />

  `alamat IP DoctorStrange`

  <img width="990" height="190" alt="image" src="https://github.com/user-attachments/assets/2d8d4c95-0517-4ff7-a219-7a0f8249d902" />



- Explanation

 ```
  file konfigurasi DHCP Server (/etc/dhcp/dhcpd.conf) pada CaptainAmerica dimodifikasi seperti:
  1. Untuk Subnet 7 (jaringan DoctorStrange & SpiderMan), ditambahkan range 10.200.7.60 10.200.7.65; dan range 10.200.7.110 10.200.7.115;
  2. Setelah menyimpan perubahan, layanan isc-dhcp-server di-restart.
```

<br>

## Soal 7

> Tetapkan waktu peminjaman alamat IP pada DHCP server untuk client yang terhubung melalui Switch 2 selama 5 menit (Default), dan untuk client melalui Switch 5 selama 10 menit (Default). Tetapkan juga batas waktu peminjaman maksimal selama 2 jam.
> <br> </br>
> Tetapkan waktu peminjaman alamat IP pada DHCP server untuk client yang terhubung melalui Switch 1 dan Switch 3 selama 2 menit (Default). Tetapkan juga batas waktu peminjaman maksimal selama 100 menit.

<br>

> _Set the IP address lease period on the DHCP server for clients connected through Switch 2 to 5 minutes (default), and for clients connected through Switch 5 to 10 minutes (default). Also, set the maximum lease period to 2 hours._
> <br> </br>
> _Set the IP address lease time on the DHCP server for clients connected via Switch 1 and Switch 3 to 2 minutes (default). Also set the maximum lease time limit to 100 minutes._

**Answer:**

- Screenshot

  `Contoh di switch 3`

  <img width="513" height="356" alt="image" src="https://github.com/user-attachments/assets/9a72fce0-fcd1-4ce7-b119-66b9924e9133" />


- Explanation

  ```
  Untuk menetapkan waktu peminjaman IP yang berbeda-beda, file konfigurasi DHCP Server (/etc/dhcp/dhcpd.conf) pada CaptainAmerica dimodifikasi.
  Di dalam setiap blok subnet, parameter default-lease-time dan max-lease-time diatur nilainya (dalam detik) sesuai dengan switch yang terhubung ke subnet tersebut:
  Switch 1 & 3 (Subnet 3 & 5): default-lease-time diatur ke 120 (2 menit) dan max-lease-time ke 6000 (100 menit).
  Switch 2 (Subnet 4): default-lease-time diatur ke 300 (5 menit) dan max-lease-time ke 7200 (2 jam).
  Switch 5 (Subnet 7): default-lease-time diatur ke 600 (10 menit) dan max-lease-time ke 7200 (2 jam).
  ``` 

<br>

## Soal 8

> Ubah konfigurasi DHCP Server agar Hawkeye, Thor, dan SpiderMan mendapatkan IP statis dengan [Prefix IP].x.5, namun masih menggunakan DHCP.

> _Change the DHCP Server configuration so that Hawkeye, Thor, and SpiderMan get static IPs with [Prefix IP].x.5, but still use DHCP._

**Answer:**

- Screenshot

  `IP Hawkeye`

  <img width="896" height="159" alt="image" src="https://github.com/user-attachments/assets/52e45265-28a1-49d2-94ce-c831f7c7bc9f" />

  `IP Thor`

  <img width="837" height="322" alt="image" src="https://github.com/user-attachments/assets/7bf44358-bdad-48ed-a6b7-7e34eafafd19" />

  `IP SpiderMan`

  <img width="894" height="118" alt="image" src="https://github.com/user-attachments/assets/2b820ba7-cadc-4c54-852b-36b26ac3e115" />



- Explanation

  `Untuk memberikan alamat IP statis melalui DHCP (fitur yang dikenal sebagai DHCP Reservation), file konfigurasi /etc/dhcp/dhcpd.conf pada server CaptainAmerica dimodifikasi.
Pertama, MAC Address unik dari setiap klien (Hawkeye, Thor, dan SpiderMan) diidentifikasi. Kemudian, untuk setiap klien, sebuah blok host ditambahkan ke dalam file konfigurasi. Blok ini mencocokkan hardware ethernet (MAC Address) klien dengan fixed-address (IP statis yang diinginkan).
Sesuai soal, Hawkeye diberi 10.200.4.5, Thor 10.200.5.5, dan SpiderMan 10.200.7.5. Setelah layanan isc-dhcp-server di-restart, klien-klien tersebut akan selalu menerima alamat IP yang sama setiap kali mereka membuat permintaan. Bukti screenshot menunjukkan bahwa ketiga klien berhasil mendapatkan IP statis yang telah ditentukan untuk mereka.`

<br>

## Soal 9

> Buatlah konfigurasi DHCP Failover dengan WinterSoldier sebagai DHCP server backup untuk CaptainAmerica.

> _Create a DHCP Failover configuration with WinterSoldier as the backup DHCP server for CaptainAmerica._

**Answer:**

- Screenshot
  `potongan config wintersoldier`

  <img width="665" height="648" alt="image" src="https://github.com/user-attachments/assets/a79e54c1-1eff-4453-8a9d-773b03f16252" />


- Explanation

  `Untuk menciptakan redundansi (sistem cadangan), fitur DHCP Failover dikonfigurasi antara CaptainAmerica (sebagai primary) dan WinterSoldier (sebagai secondary).
Hal ini dilakukan dengan menambahkan blok failover peer di file /etc/dhcp/dhcpd.conf pada kedua server. Konfigurasi ini mendefinisikan peran masing-masing dan alamat IP partner mereka (10.200.3.2 dan 10.200.4.2) agar dapat saling berkomunikasi dan menyinkronkan database lease. Setiap subnet juga diubah untuk menggunakan blok pool yang mereferensikan failover peer ini.
Sebagai pendukung, konfigurasi DHCP Relay di semua router (BlackPanther, BlackWidow, Vision) diperbarui agar meneruskan permintaan DHCP ke kedua alamat server (SERVERS="10.200.3.2 10.200.4.2").
Dengan konfigurasi ini, jika server primary mati, secondary akan secara otomatis mengambil alih, memastikan klien tetap bisa mendapatkan alamat IP tanpa gangguan.`

<br>

## Soal 10

> Buatlah konfigurasi agar CaptainAmerica dan WinterSoldier berjalan dengan mode Load Balancing.

> _Create a configuration so that CaptainAmerica and WinterSoldier run in Load Balancing mode._

**Answer:**

- Screenshot

  `Falcon dan Thor tetap dapat IP dan bisa ping meskipun salah satu DHCP server di stop`

  <img width="900" height="439" alt="image" src="https://github.com/user-attachments/assets/a1d71af2-3522-40c1-8b35-89dfdab459a8" />


- Explanation

  ```
  Di file dhcpd.conf pada server primary (CaptainAmerica), terdapat dua baris penting di dalam blok failover peer:
  split 128;: Perintah ini menginstruksikan kedua server untuk membagi tanggung jawab dalam melayani klien. Nilai 128 (dari total 256) berarti beban kerja dibagi rata 50/50.
  load balance max seconds 3;: Ini mengatur bahwa jika sebuah server menerima permintaan, ia akan menunggu maksimal 3 detik untuk melihat apakah partnernya merespon lebih dulu, sebelum akhirnya ia yang akan       melayani klien.
  ```

<br>
  
## Problems
Problem terbesar saya adalah pada tools yang kita pakai, GNS3. Seringkali web console yang bawaan dari GNS3 error, GNS3 juga rentan sekali database error yang membuat saya mengerjakan ulang semua pengerjaan saya dari awal.

## Revisions (if any)
Menambahkan penjelasan di bagian Problems karena sebelumnya belum saya cantumkan.
