# Tugas 1 Protocol HTTP.cap

HTTP (HyperText Transfer Protocol) adalah protokol yang digunakan untuk mengirimkan data di web, memungkinkan komunikasi antara klien (misalnya, browser web) dan server. File http.cap adalah file tangkapan network (network capture) yang berisi data HTTP dalam bentuk paket yang dapat dianalisis, seperti menggunakan Wireshark atau alat lain. Berikut adalah penjelasan detail mengenai cara kerja protokol HTTP dan aspek teknisnya:

# Daftar isi
* Cara kerja HTTP dan Socket
* Hasil pengerjaan HTTP
* Capture wireshark

# Cara kerja HTTP dan Socket
* HTTP (Hypertext Transfer Protocol) adalah protokol berbasis teks yang bekerja pada lapisan aplikasi dalam model referensi OSI. Protokol ini digunakan untuk pertukaran data antara klien, seperti browser web, dan server yang menyediakan sumber daya, seperti halaman web. Proses komunikasi dimulai ketika klien mengirimkan permintaan (request) ke server, yang kemudian merespons dengan data yang diminta. Koneksi antara klien dan server dibuat melalui soket TCP, di mana port 80 digunakan untuk komunikasi HTTP standar, sementara port 443 digunakan untuk HTTPS yang aman, yang mengenkripsi data menggunakan SSL/TLS untuk melindungi informasi yang dipertukarkan. Dalam konteks ini, HTTP mengatur format pesan, struktur komunikasi, dan bagaimana data dipindahkan antara sistem di internet.
* Socket memulai proses ketika klien membuka soket TCP yang menghubungkan ke alamat IP server pada port yang telah ditentukan, lalu mengirimkan permintaan HTTP. Koneksi TCP ini dilakukan dengan menggunakan mekanisme three-way handshake, yang terdiri dari tiga langkah: pertama, klien mengirimkan segmen SYN untuk memulai koneksi; kedua, server merespons dengan segmen SYN-ACK sebagai tanda persetujuan; dan ketiga, klien mengirimkan segmen ACK untuk menyelesaikan proses negosiasi dan membentuk koneksi yang stabil. Setelah koneksi terbentuk, data dapat dipertukarkan antara klien dan server.
* Pada HTTP/1.1, koneksi tetap terbuka untuk memungkinkan komunikasi yang lebih efisien, sementara HTTP/2 dan HTTP/3 memiliki pengelolaan koneksi yang lebih canggih dan paralel.

## Hasil pengerjaan pembuatan server sederhana

### Server
<img width="50%" alt="Screenshot 2024-11-13 160849" src="https://github.com/user-attachments/assets/0d10d4cc-9a53-40d2-9390-035c73e61a1d">

Analisis Kode Server-Klien Sederhana:
Kode yang diberikan merupakan contoh dasar dari sebuah program server-klien yang berkomunikasi menggunakan socket. Berikut adalah ringkasan analisisnya:

* Kompilasi: Kode sumber C dikompilasi menjadi program yang dapat dieksekusi menggunakan perintah make. Proses kompilasi ini mengikuti aturan yang telah didefinisikan dalam Makefile.
* Eksekusi Server:
Program server dijalankan.
Server menunggu koneksi dari klien.
Setelah ada koneksi, server menerima data dari klien.
Data yang diterima kemudian diproses dan dikirimkan kembali sebagai respons.
Proses ini berulang untuk setiap koneksi baru.

kode ini melakukan hal berikut:

* Menerima koneksi: Server mendengarkan pada port tertentu dan menerima koneksi dari klien.
* Mengirim dan menerima data: Setelah terhubung, server dan klien dapat saling mengirim dan menerima data.
* Memproses data: Server memproses data yang diterima dari klien dan mengirimkan respons.

Istilah Penting:

* Socket: Mekanisme untuk komunikasi antar proses melalui jaringan.
* Server: Program yang menunggu koneksi dari klien.
* Klien: Program yang memulai koneksi ke server.

### Klien

<img width="50%" alt="Screenshot 2024-11-13 160930" src="https://github.com/user-attachments/assets/c2ce37d3-573a-4e77-b6b8-807447f06629">

Analisis Potongan Kode dan Output:
Dari potongan kode dan output yang diberikan, dapat disimpulkan bahwa pengguna sedang berinteraksi dengan sebuah program sederhana yang memungkinkan pengguna untuk mengirim pesan dan menerima balasan dari server. Program ini tampaknya telah dikompilasi dan siap digunakan.

Proses yang Terjadi:

* Program klien dijalankan: Pengguna menjalankan program klien yang akan terhubung ke server.
* Pengguna memasukkan pesan: Program meminta pengguna untuk memasukkan pesan yang ingin dikirim ke server.
* Pesan dikirim ke server: Pesan yang dimasukkan pengguna kemudian dikirim ke server melalui jaringan.
* Server memproses pesan: Server menerima pesan dari klien dan memprosesnya. Dalam kasus ini, server tampaknya hanya mengembalikan pesan yang sama persis.
* Server mengirim balasan: Server mengirimkan balasan ke klien.
* Klien menampilkan balasan: Program klien menampilkan balasan yang diterima dari server di layar.

### Komunikasi Server-Klien

<img width="50%" alt="Screenshot 2024-11-13 161053" src="https://github.com/user-attachments/assets/19cbd6bd-a123-414e-9420-18680e0c1469">


Analisis
Potongan kode di atas menunjukkan aktivitas seorang pengguna yang sedang bekerja dengan sebuah program komputer yang disebut "server-klien". Program ini memungkinkan pengguna untuk berkomunikasi dengan sebuah server (komputer lain) melalui jaringan.

Langkah-langkah yang Terjadi:

* Program dijalankan: Pengguna menjalankan program untuk memulai komunikasi dengan server.
* Pengguna mengirim pesan: Pengguna mengirimkan pesan teks kepada server melalui program tersebut.
* Server membalas pesan: Server menerima pesan dari pengguna dan mengirimkan balasan.
* Pengguna melihat balasan: Program menampilkan balasan dari server di layar komputer pengguna.

Kesimpulan:
Secara sederhana, potongan kode ini menggambarkan proses dasar komunikasi antara pengguna dan sebuah server melalui sebuah program komputer. Program ini memungkinkan pengguna untuk mengirimkan pesan dan menerima balasan dari server.

# Capture Wireshark

<img width="50%" alt="Screenshot 2024-11-13 160648" src="https://github.com/user-attachments/assets/9a00c95d-ea89-4b9b-9ee9-6d64ba3657ed">

## Analisis Data Tangkapan Wireshark
Memahami Data Tangkapan

Data tangkapan Wireshark yang ditampilkan memberikan gambaran tentang lalu lintas jaringan yang terjadi pada sebuah perangkat. Dalam kasus ini, perangkat tersebut tampaknya sedang melakukan sejumlah permintaan DNS (Domain Name System). DNS adalah layanan yang menerjemahkan nama domain (seperti [www.google.com](https://www.google.com/url?sa=E&source=gmail&q=https://www.google.com)) menjadi alamat IP (seperti 192.168.1.1) yang dapat dimengerti oleh komputer.

### Rincian Analisis

* Jenis Lalu Lintas: Hampir seluruh lalu lintas yang ditangkap adalah permintaan DNS. Ini menunjukkan bahwa perangkat yang sedang diamati sedang aktif melakukan pencarian nama domain.
* Tujuan Permintaan: Permintaan DNS yang dilakukan sebagian besar ditujukan ke alamat IP 10.255.255.254. Ini kemungkinan adalah alamat IP dari server DNS lokal atau server DNS yang digunakan oleh jaringan tersebut.

Nama Domain yang Dicari: 

Beberapa nama domain yang dicari antara lain:
* wireshark.org
* gitlab.com
* motd.ubuntu.com

Respons DNS: 
Untuk setiap permintaan DNS, terdapat respons DNS yang berisi alamat IP yang sesuai dengan nama domain yang diminta.

Kesimpulan
Berdasarkan data tangkapan ini, dapat disimpulkan bahwa perangkat yang sedang diamati sedang melakukan aktivitas browsing atau mengakses layanan jaringan yang membutuhkan resolusi nama domain. Perangkat tersebut secara aktif mencari alamat IP dari berbagai nama domain untuk dapat terhubung ke server yang bersangkutan.