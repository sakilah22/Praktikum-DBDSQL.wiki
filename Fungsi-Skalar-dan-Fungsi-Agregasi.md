# Fungsi Skalar dan Fungsi Agregasi
Irba Sakilah - 225150600111007
### 1. CONCAT
```
select concat(ID,' ',name,' ',dept_name,' ', tot_cred ) as student_profil
from student;
```

Fungsi CONCAT digunakan untuk menggabungkan semua argumen/input, NULL
value akan diabaikan. Menggabungkan ID, name, dept_name, dan tot_cred menjadi student_profil.

![image](https://github.com/sakilah22/Praktikum-DBDSQL/assets/119830261/7bb22491-fd03-4bdc-ad5e-7008081b3681)

### 2. SUBSTRING_INDEX
```
select substring_index(dept_name,' ', 1) as department_index 
from department;
```

Fungsi SUBSTRING_INDEX hanya menampilkan string yang telah dipisah
berdasarkan delimiter tertentu. Menampilkan kolom dept_name dari index pertama yang berasal dari table department.

![image](https://github.com/sakilah22/Praktikum-DBDSQL/assets/119830261/8fc94601-b5ce-43db-a211-56829f8dbded)

### 3. SUBSTR
```
select substr(dept_name,1,3) as karakter
from department;
```

Fungsi ini akan menampilkan string berdasarkan string yang diinginkan. Menampilkan nilai dari kolom 'dept_name' dari index 1 sampai 3 yang berasal dari table department

![image](https://github.com/sakilah22/Praktikum-DBDSQL/assets/119830261/8385cfbb-e5a7-4d37-83f1-efc7be9fb086)

### 4. LENGTH
```
select course_id,length(course_id) as total_char
from course;
```
Fungsi LENGTH() digunakan untuk menghitung banyaknya karakter pada tiap
data di suatu kolom. Menghitung banyaknya karakter 'course_id' sebagai 'total_char' dari table course.

![image](https://github.com/sakilah22/Praktikum-DBDSQL/assets/119830261/f5bc53ea-7d33-4533-b0a3-d5ade0fcb333)

### 5. REPLACE
```
select replace(name,'Manber','Swift') as new_name
from student;
```

fungsi replace() akan menggantikan sebuah text dengan text
yang diinginkan. Mengganti nilai 'Manber' menjadi 'Swift' dari kolom name yang berasal dari table student.

![image](https://github.com/sakilah22/Praktikum-DBDSQL/assets/119830261/cca94280-5411-4640-aea8-b170ba68c6b5)

### 6. ABS
```
select abs(budget)
from department;
```

Fungsi ini akan mengembalikan nilai absolut dari nilai input. Mengembalikan nilai absolute dari nilai yang ada di kolom budget yang berasal dari table department.

![image](https://github.com/sakilah22/Praktikum-DBDSQL/assets/119830261/d9597b15-2dc3-4bda-9eb2-8e11259e3934)

### 7. CEILING
```
select ceiling(budget)
from department;
```

Fungsi CEILING digunakan untuk mengembalikan nilai integer terbesar dari nilai input tersebut. Mengembalikan nilai integer terbesar dari kolom budget yang berada di table department.

![image](https://github.com/sakilah22/Praktikum-DBDSQL/assets/119830261/891b4c16-0742-48aa-a05c-2c0292bce81e)

### 8. FLOOR
```
select floor(budget)
from department;
```
FLOOR akan mengembalikan nilai integer terkecil yang terdekat dari nilai input. Mengembalikan nilai integer terkecil dari kolom budget yang berada di table department.

![image](https://github.com/sakilah22/Praktikum-DBDSQL/assets/119830261/1371974a-67b4-423b-a4d3-ac58ebc5ba85)

### 9. ROUND
```
select round(budget)
from department;
```

Fungsi ROUND akan mengembalikan nilai pembulatan dari suatu nilai desimal. Mengembalikan nilai pembulatan dari kolom budget yang berada di table department

![image](https://github.com/sakilah22/Praktikum-DBDSQL/assets/119830261/dedb4315-d4c3-44c6-b7ba-17b1b1cc652d)

### 10. SQRT
```
select sqrt(budget)
from department;
```

Fungsi SQRT akan mengembalikan nilai akar kuadrat dari nilai input. Mengembalikan akar dari nilai budget yang berada di table department

![image](https://github.com/sakilah22/Praktikum-DBDSQL/assets/119830261/d421b4cf-4fe4-45e2-9edd-ccf2087f0904)

### 11. CURDATE
```
select curdate() as tanggal_sekarang
```

Fungsi CURDATE() mengembalikan tanggal saat ini. Tanggal dikembalikan sebagai "YYYY-MM-DD" (string) atau sebagai YYYYMMDD (numerik).

![image](https://github.com/sakilah22/Praktikum-DBDSQL/assets/119830261/7c42f498-d1cb-433e-9afe-017ffbe8d06a)

### 12. CURTIME
```
select curtime() as waktu_sekarang
```

Fungsi CURTIME() mengembalikan waktu saat ini. Waktu dikembalikan sebagai "HH-MM-SS" (string) atau sebagai HHMMSS.uuuuuu (numerik).

![image](https://github.com/sakilah22/Praktikum-DBDSQL/assets/119830261/29b5cdac-87e3-4eb7-b59d-2d5fec756140)

### 13. TIMESTAMP
```
select timestamp("2023-07-11") as waktu_saat_ini
```

Fungsi TIMESTAMP() mengembalikan nilai datetime berdasarkan tanggal atau
nilai datetime.

![image](https://github.com/sakilah22/Praktikum-DBDSQL/assets/119830261/4d873986-e62a-4052-8795-5b2b9cd53153)

### 14. SUM
```
select sum(budget) as total_budget
from department;
```
Fungsi SUM untuk menjumlahkan sekelompok nilai dalam satu kolom. Menjumlahkan nilai yang ada di kolom budget dan memberikan nama sebagai total_budget dari table department.

![image](https://github.com/sakilah22/Praktikum-DBDSQL/assets/119830261/b89ac8dd-9b65-47c0-b69f-ede341128af8)

### 15. AVG
```
select avg(budget) as average_budget
from department;
```

Fungsi AVG untuk menghitung rata-rata sekelompok nilai dalam satu kolom. Menghitung rata-rata  nilai yang ada di kolom budget dan memberikan nama sebagai average_budget dari table department.

![image](https://github.com/sakilah22/Praktikum-DBDSQL/assets/119830261/930b7de2-41c9-4b42-bd79-772c9d8585d2)

### 16. COUNT
```
select count(budget) as jumlah_baris
from department;
```

Fungsi COUNT untuk menghitung banyak nya baris di suatu kolom. Menghitung banyak baris pada kolom budget dan memberi nama menjadi jumlah_baris.

![image](https://github.com/sakilah22/Praktikum-DBDSQL/assets/119830261/3db78f43-62a6-4162-b7f1-aeae152a7ec0)


### 17. GROUP BY HAVING
```
select room_number, MAX(capacity) as kapasitas
from classroom 
group by room_number 
having MAX(capacity) < 40;
```

Fungsi klausa GROUP BY digunakan untuk menentukan scope pengelompokan Result Set kembalian dari klausa SELECT yang memanggil Fungsi Agregasi ( COUNT(), MIN(), MAX() ). Klausa HAVING merupakan bagian dari klausa yang ada pada query SELECT yang digunakan untuk memberikan Seleksi Kondisi terhadap Kolom Result Set kembalian yang menggunakan Fungsi Agregasi. 

Mengelompokkan 'room_number' berdasarkan 'capacity' max dan mengubah namanya menjadi kapasitas yang berasal dari table classroom lalu pengelompokkan diseleksi menggunakan having berdasarkan MAx(capacity) , 40.

![image](https://github.com/sakilah22/Praktikum-DBDSQL/assets/119830261/be476dc7-ab54-4d0a-ad75-4e5340645682)
