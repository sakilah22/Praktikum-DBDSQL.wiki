### Tugas 4 Praktikum DBD-SQL
> Irba Sakilah/225150600111007/DBD-SQL-A

# MODUL 7 : SQL JOIN
## SOAL
Mengacu pada data berikut https://drive.google.com/drive/folders/1PP6tSH-
XIAokt00jeOhxXxTc3rQ26Ra2?usp=sharing

Silakan download dan jalankan, kemudian lakukan perintah soal berikut :
1. Tampilkan semua nama Mahasiswa beserta nama department.
2. Tampilkan semua nama student beserta nama department yang memiliki total SKS
(total credit) lebih dari 100.
3. Tampilkan nama student dan nama instructor yang bekerja pada department yang
sama

## Langkah-Langkah

### 1. Menampilkan semua nama Mahasiswa beserta nama department
Query tersebut melakukan pemilihan data dari tabel "student" dan "department". Dengan menggunakan perintah JOIN, data dari kedua tabel tersebut dihubungkan berdasarkan kolom "dept_name" yang sama. Hasilnya adalah daftar nama mahasiswa ("name" dari tabel "student") dengan nama departemen ("dept_name" dari tabel "department"). Alias "student_name" digunakan untuk "name" dari tabel "student", dan "department_name" untuk "dept_name" dari tabel "department".

```
SELECT student.name AS student_name, department.dept_name AS department_name
FROM student
JOIN department ON student.dept_name = department.dept_name;
```
![1  Praktikum 8](https://github.com/sakilah22/Praktikum-DBDSQL/assets/119830261/d78c259b-9bcb-4dd8-b3bc-4e5d9944c701)


### 2. Menampilkan semua nama student beserta nama department yang memiliki total SKS (total credit) lebih dari 100.
Code tersebut melakukan pemilihan data dari tabel "student" dan "department". Dengan menggunakan perintah JOIN, data dari kedua tabel tersebut dihubungkan berdasarkan kolom "dept_name" yang sama. Hanya baris-baris di mana nilai kolom "dept_name" dari kedua tabel sama yang akan diambil. Query WHERE, yaitu student.tot_cred > 100, membatasi hasil yang ditampilkan hanya pada baris di mana nilai kolom "tot_cred" dari tabel "student" lebih besar dari 100.
```
SELECT student.name AS student_name, department.dept_name AS department_name
FROM student
JOIN department ON student.dept_name = department.dept_name
WHERE student.tot_cred > 100;
```
![2  Praktikum 8](https://github.com/sakilah22/Praktikum-DBDSQL/assets/119830261/c3b86c44-0a38-4af1-97aa-f0213b94b316)


### 3. Menampilkan nama student dan nama instructor yang bekerja pada department yang sama
Query tersebut mencoba untuk menggabungkan data antara tabel "student" dan "instructor" dengan tujuan mengambil kolom "name" dari "student" dengan alias "student_name", "name" dari "instructor" dengan alias "instructor_name", dan "dept_name" dari "student" dengan alias "department_name". 
```
SELECT student.name AS student_name, instructor.name AS instructor_name, student.dept_name AS department_name
FROM student
JOIN instructor ON student.dept_name = instructor.dept_name;
```
![3  Praktikum 8](https://github.com/sakilah22/Praktikum-DBDSQL/assets/119830261/80090b39-f28f-4c2c-a4a5-15aad5f0b2da)



