
# SMTP (Simple Mail Transfer Protocol)

## Apa itu SMTP?

SMTP (Simple Mail Transfer Protocol) adalah protokol yang digunakan untuk mengirimkan email antar server melalui jaringan internet. SMTP berfungsi untuk mentransfer pesan email dari klien email ke server email dan juga antara server email satu dengan yang lainnya. SMTP hanya digunakan untuk mengirimkan email, bukan untuk menerima atau menyimpan email, itu tugas dari protokol lain seperti POP3 atau IMAP.

## Fungsi SMTP

1. **Pengiriman Email:** SMTP bertanggung jawab mengirimkan email dari klien email (seperti Outlook atau Gmail) ke server email.
2. **Relay Email:** SMTP juga digunakan untuk meneruskan email antar server hingga mencapai server penerima.
3. **Transmisi Data:** Menggunakan perintah dan respons berbasis teks untuk memastikan email dikirimkan ke alamat tujuan.

## Bagaimana Cara Kerja SMTP?

Proses pengiriman email menggunakan SMTP melibatkan beberapa langkah berikut:

1. **Klien Email Mengirim Email:** Pengguna menulis email di aplikasi email dan mengklik tombol kirim.
2. **Pengiriman ke Server SMTP:** Email akan dikirimkan dari klien email ke server SMTP yang terkonfigurasi.
3. **Proses Relaying:** Server SMTP akan mengecek alamat penerima dan memutuskan apakah email bisa diteruskan ke server penerima atau harus diteruskan ke server lain.
4. **Pengiriman ke Server Penerima:** Server SMTP akan mengirimkan email ke server email penerima.
5. **Email Masuk ke Kotak Masuk Penerima:** Setelah email diterima, server email penerima akan menyimpannya dalam kotak masuk (inbox) penerima.

## Diagram Alur Kerja SMTP

Berikut adalah diagram alur pengiriman email menggunakan SMTP:

![image](https://github.com/user-attachments/assets/c42adf31-48ca-4f1c-9d4c-80609c86f2c9)

## Contoh Praktek Penggunaan SMTP

Berikut adalah contoh praktek pengiriman email menggunakan Python dengan library `smtplib`.

### Persiapan

Sebelum memulai, pastikan kamu memiliki:

- Akun email yang dapat digunakan untuk pengiriman (misalnya, Gmail).
- Akses ke server SMTP yang sesuai (misalnya, server SMTP Gmail: `smtp.gmail.com`).

### Install `smtplib`

Jika menggunakan Python, kamu tidak perlu menginstal `smtplib` karena sudah termasuk dalam library standar Python.

### Contoh Kode Pengiriman Email dengan SMTP

Berikut adalah contoh kode Python untuk mengirim email menggunakan Gmail SMTP server:

```python
import smtplib
from email.mime.multipart import MIMEMultipart
from email.mime.text import MIMEText

# Setelan pengirim dan penerima
sender_email = "your_email@gmail.com"
receiver_email = "receiver_email@example.com"
password = "your_email_password"

# Membuat MIME untuk email
msg = MIMEMultipart()
msg['From'] = sender_email
msg['To'] = receiver_email
msg['Subject'] = "Test Email from Python"

# Isi email
body = "This is a test email sent using Python and SMTP."
msg.attach(MIMEText(body, 'plain'))

# Mengirim email melalui server SMTP Gmail
try:
    # Menyambung ke server SMTP Gmail
    server = smtplib.SMTP('smtp.gmail.com', 587)
    server.starttls()  # Memulai enkripsi TLS

    # Login ke akun email
    server.login(sender_email, password)

    # Mengirim email
    text = msg.as_string()
    server.sendmail(sender_email, receiver_email, text)

    print("Email sent successfully!")

except Exception as e:
    print(f"Error: {e}")

finally:
    server.quit()  # Menutup koneksi ke server SMTP
