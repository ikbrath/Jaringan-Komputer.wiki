# DOKUMENTASI HASIL PENGERJAAN 
berikut adalah cara menginstall, dan mengconfigurasi web server berbasis Docker dengan jenis http yang berbeda


## PERSIAPAN
1. install Docker dan Wireshark di sistem 
2. pastikan browser Google Chrome telah terupdate

## Konfigurasi
Menggunakana NGINX sebagai web server untuk mengakses HTTP/1.1, HTTP/2, dan HTTP/3.

1. File Docker
buat direktori baru dengan label docker atau lain sebagainya, kemudian di dalam direktori itu buat file `docker-compose.yml`, dengan konfigurasi:

```
version: '3.8'
services:
  web:
    image: nginx:latest
    ports:
      - "80:80"       # HTTP/1.1
      - "443:443"     # HTTP/2 dan HTTP/3
    volumes:
      - ./conf.d:/etc/nginx/conf.d
      - ./certs:/etc/nginx/certs
      - /var/www/project_http:/var/www/project_http
```



