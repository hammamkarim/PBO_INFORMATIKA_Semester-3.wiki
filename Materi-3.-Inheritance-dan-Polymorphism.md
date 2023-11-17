# Inheritance dan Polymorphism

## Inheritance
Inheritance atau bisa disebut juga hubungan pewarisan, adalah salah satu konsep OOP dimana suatu class dimungkinkan untuk mewarisi atribut dan method dari kelas lain. Dengan menggunakan inheritance kita dapat membuat sebuah hierarki class di mana class anak dapat menggunakan atau memodifikasi atribut dan method dari parent class. Adapun beberapa istilah dalam inheritance antara lain :

1. superclass (parent class) : class yang mewariskan datanya ke subclass. Kelas ini bersifat lebih umum.
2. subclass (child class) : class yang datanya diwarisi dari superclass. Kelas ini bersifat lebih khusus
3. extends : kata kunci untuk melakukan pewarisan dalam bahasa java. adapun sintaxnya adalah `[subclass] extends [superclass]`.

## Kenapa Inheritance Peinting ?
1. **Code Reusability** : Data yang ada di superclass dijamin dapat diakses di subclass, sehingga tidak perlu menulisnya ulang. 
2. **Method Overriding** : subclass dapat mengambil alih method yang ada di superclass dengan menggantinya dengan kebutuhan yang lebih spesifik. Hal ini memungkinkan terjadinya polimorfisme (polymorphism) .

## Implementasi Program Inheritance