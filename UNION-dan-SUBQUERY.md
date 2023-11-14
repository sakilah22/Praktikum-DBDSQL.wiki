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

4. 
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


5. 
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


6. 
```
select M.nim, M.nama, M.angkatan
from mahasiswa as M
join mahasiswa_pindahan as MP on M.kota_lahir = MP.kota_lahir
where MP.nama = 'BUDI';
```
![image](https://github.com/sakilah22/Praktikum-DBDSQL/assets/119830261/6ae65f90-b2ab-4237-91f9-076cad919ef3)

7. 
```
select nim, nama, angkatan
from mahasiswa 
where KOTA_LAHIR in(select distinct KOTA_LAHIR from mahasiswa_pindahan);

```
![image](https://github.com/sakilah22/Praktikum-DBDSQL/assets/119830261/47bdabd8-99fe-4940-a309-beec5571b086)

