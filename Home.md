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
```
SELECT student.name AS student_name, department.dept_name AS department_name
FROM student
JOIN department ON student.dept_name = department.dept_name;
```
![alt text](https://github.com/sakilah22/DBDSQL-DML-PRAK3/blob/main/TABLE%20FAKULTAS.png)

### 2. Menampilkan semua nama student beserta nama department yang memiliki total SKS (total credit) lebih dari 100.
```
SELECT student.name AS student_name, department.dept_name AS department_name
FROM student
JOIN department ON student.dept_name = department.dept_name
WHERE student.tot_cred > 100;
```
![alt text](https://github.com/sakilah22/DBDSQL-DML-PRAK3/blob/main/TABLE%20FAKULTAS.png)

### 3. Menampilkan nama student dan nama instructor yang bekerja pada department yang sama
```
SELECT student.name AS student_name, instructor.name AS instructor_name, student.dept_name AS department_name
FROM student
JOIN instructor ON student.dept_name = instructor.dept_name;
```
![alt text](https://github.com/sakilah22/DBDSQL-DML-PRAK3/blob/main/TABLE%20FAKULTAS.png)

```


