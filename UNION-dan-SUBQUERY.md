# UNION dan SUBQUERY
Irba Sakilah - 225150600111007

## SOAL
1. Perintah Insert seperti yang ada pada Perintah 6.7 untuk menambahkan data pada table Mahasiswa
2. Lakukan perintah DDL seperti yang ada pada Perintah 6.8 untuk membuat sebuah table baru Mahasiswa_Pindahan
3. Lakukan perintah Insert seperti yang ada pada Perintah 6.9 untuk menambahkan data pada table Mahasiswa_Pindahan 
4. Tampilkan NIM, Nama dan Angkatan dari Mahasiswa yang memiliki Kota Lahir yang sama dengan Mahasiswa Pindahan dengan nama BUDI
5. Tampilkan NIM, Nama dan Angkatan dari Mahasiswa yang memiliki Kota Lahir yanG sama dengan seluruh Mahasiswa Pindahan
6. Tampilkan NIM, Nama dan Angkatan dari Mahasiswa yang memiliki Kota Lahir yang sama dengan Mahasiswa Pindahan dengan nama BUDI
7. Tampilkan NIM, Nama dan Angkatan dari Mahasiswa yang memiliki Kota Lahir yang sama dengan seluruh Mahasiswa Pindahan

## JAWABAN

1. Menambahkan data (values) ke dalam table mahasiswa

```
insert into mahasiswa 
values('155150404', 1, 212, 'JESSY', 2016, '1999-2-10', 'BANDUNG', 'W'),
('155150405', 2 ,219,'BAMBANG',2014,'1996-9-27','MAKASSAR','P');

```
![image](https://github.com/sakilah22/Praktikum-DBDSQL/assets/119830261/8b6cfd10-aa0e-4a4a-8c93-361e2a90ee57)


2. Membuat table mahasiswa_pindahan di database schema_akademik

```
create table schema_akademik.mahasiswa_pindahan(
NIM VARCHAR(15) NOT NULL PRIMARY KEY,
ID_SELEKSI_MASUK SMALLINT,
FOREIGN KEY (ID_SELEKSI_MASUK) REFERENCES
SCHEMA_AKADEMIK.SELEKSI_MASUK(ID_SELEKSI_MASUK),
ID_PROGRAM_STUDI SMALLINT,
FOREIGN KEY (ID_PROGRAM_STUDI) REFERENCES
SCHEMA_AKADEMIK.PROGRAM_STUDI(ID_PROGRAM_STUDI),
NAMA VARCHAR(45),
ANGKATAN SMALLINT,
TGL_LAHIR DATE,
KOTA_LAHIR VARCHAR(60),
JENIS_KELAMIN CHAR(1) CHECK (JENIS_KELAMIN IN ('P','W'))
)
```
![image](https://github.com/sakilah22/Praktikum-DBDSQL/assets/119830261/fc7d3300-809d-4367-bcc8-0da30bc90f8f)

3. Mengisi data (value) ke dalam table mahasiswa_pindahan
 
```
INSERT INTO SCHEMA_AKADEMIK.MAHASISWA_PINDAHAN
VALUES ('155150500', 1 ,211,'BUDI', 2015,'1997-3-3','BANYUWANGI','P'),
('155150501', 2,212,'ANDI',2015,'1997-2-21','JAKARTA','P'),
('155150502', 2 ,211,'DIMAS', 2015,'1998-4-11','SURABAYA','P'),
('155150503', 2 ,211,'DIDIN',2015,'1997-2-26','BANDUNG','P');
```
![Screenshot (645)](https://github.com/sakilah22/Praktikum-DBDSQL/assets/119830261/62e29675-f701-41e4-a52f-6accea891759)


4. Menggabungkan data dari dua tabel, mahasiswa dan mahasiswa_pindahan, menggunakan operasi UNION. Pertama, query pertama (SELECT pertama) mengambil data mahasiswa dari tabel mahasiswa yang memiliki kota_lahir yang dimulai dengan huruf 'B'. Kemudian, query kedua (SELECT kedua) mengambil data mahasiswa dari tabel mahasiswa_pindahan yang memiliki nama yang dimulai dengan huruf 'D'. Hasil dari kedua query tersebut digabungkan menggunakan UNION dan diurutkan berdasarkan NIM dari kedua tabel tersebut dengan perintah ORDER BY NIM
```
select nim, nama, jenis_kelamin, kota_lahir, angkatan 
from mahasiswa
where KOTA_LAHIR like 'B%'
union 
select nim, nama, jenis_kelamin, kota_lahir, angkatan 
from mahasiswa_pindahan
where NAMA like 'D%'
order by NIM;
```
![image](https://github.com/sakilah22/Praktikum-DBDSQL/assets/119830261/070c587d-10a2-43f3-b043-02c5de37da28)


5.Mengambil data mahasiswa yang terdaftar pada tahun 2015 dari dua tabel yang berbeda, mahasiswa dan mahasiswa_pindahan. Bagian pertama (SELECT pertama) dari query mengambil data mahasiswa dari tabel mahasiswa yang terdaftar pada tahun 2015. Bagian kedua (SELECT kedua) dari query mengambil data mahasiswa dari tabel mahasiswa_pindahan yang juga terdaftar pada tahun 2015 dan memiliki kota_lahir yang tidak dimulai dengan huruf 'M'. Kemudian, hasil dari kedua query tersebut digabungkan menggunakan operasi UNION, yang menghilangkan duplikat dan menghasilkan satu set hasil yang unik. Hasil dari kedua query tersebut akan digabungkan menjadi satu hasil.

```
SELECT NIM, NAMA, JENIS_KELAMIN, KOTA_LAHIR, ANGKATAN
FROM mahasiswa
WHERE ANGKATAN = 2015
UNION
SELECT NIM, NAMA, JENIS_KELAMIN, KOTA_LAHIR, ANGKATAN
FROM mahasiswa_pindahan
WHERE ANGKATAN = 2015 AND KOTA_LAHIR NOT LIKE 'M%'
ORDER BY NIM;

```
![image](https://github.com/sakilah22/Praktikum-DBDSQL/assets/119830261/397662e1-c1d6-4828-bc4a-7c6fc36ad046)


6. Query tersebut menggunakan operasi JOIN untuk menggabungkan data dari dua tabel, mahasiswa dan mahasiswa_pindahan, berdasarkan kolom kota_lahir. SELECT M.nim, M.nama, M.angkatan: Memilih kolom nim, nama, dan angkatan dari tabel mahasiswa dengan alias M. FROM mahasiswa as M: Mendefinisikan tabel mahasiswa sebagai M. JOIN mahasiswa_pindahan as MP on M.kota_lahir = MP.kota_lahir: Menggabungkan tabel mahasiswa_pindahan dengan alias MP berdasarkan kesamaan nilai kolom kota_lahir antara kedua tabel. WHERE MP.nama = 'BUDI': Memfilter hasil gabungan berdasarkan kondisi bahwa nilai kolom nama dari tabel mahasiswa_pindahan adalah 'BUDI'. Jadi, query tersebut mengambil nim, nama, dan angkatan dari mahasiswa yang memiliki kota_lahir yang sama dengan mahasiswa pindahan yang bernama 'BUDI'.

```
select M.nim, M.nama, M.angkatan
from mahasiswa as M
join mahasiswa_pindahan as MP on M.kota_lahir = MP.kota_lahir
where MP.nama = 'BUDI';
```
![image](https://github.com/sakilah22/Praktikum-DBDSQL/assets/119830261/6ae65f90-b2ab-4237-91f9-076cad919ef3)

7. Query tersebut mengembalikan data mahasiswa dari tabel mahasiswa yang memiliki kota_lahir yang sama dengan setiap nilai unik dari kolom kota_lahir dalam tabel mahasiswa_pindahan.

```
select nim, nama, angkatan
from mahasiswa 
where KOTA_LAHIR in(select distinct KOTA_LAHIR from mahasiswa_pindahan);

```
![image](https://github.com/sakilah22/Praktikum-DBDSQL/assets/119830261/47bdabd8-99fe-4940-a309-beec5571b086)

