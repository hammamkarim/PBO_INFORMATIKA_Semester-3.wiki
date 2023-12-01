# Overriding & Overloading

## Overriding
Overriding adalah sebuah konsep dimana sebuah **subclass** dapat melakukan sebuah implementasi ulang atau mengantikan implementasi method yang sudah didefinisikan di dalam **superclass**. Secara sederhana subclass dapat **melakukan implementasi yang berbeda untuk sebuah method yang sama** yang sudah ada pada **superclass**

### Implementasi Overriding

![shape (2)](https://github.com/hammamkarim/PBO_INFORMATIKA_Semester-3/assets/114963944/93feb627-7d6a-4692-b025-9a124c9e8ae2)

Pada gambar tersebut, terdapat **superclass** yang bernama `shape` dan memiliki subclass bernama `Circle` dan `Rectangle`. Child dari parent akan mendapatkan semua method dari parent (`class Shape`), kita dapa melakukan `override` pada method dari parent class yang telah dibuat sebelumnya. Berikut adalah contoh code program yang mengimplementasikan **overriding** :


````