# Overriding & Overloading

## Overriding
Overriding adalah sebuah konsep dimana sebuah **subclass** dapat melakukan sebuah implementasi ulang atau mengantikan implementasi method yang sudah didefinisikan di dalam **superclass**. Secara sederhana subclass dapat **melakukan implementasi yang berbeda untuk sebuah method yang sama** yang sudah ada pada **superclass**

### Implementasi Overriding

![shape (2)](https://github.com/hammamkarim/PBO_INFORMATIKA_Semester-3/assets/114963944/93feb627-7d6a-4692-b025-9a124c9e8ae2)

Pada gambar tersebut, terdapat **superclass** yang bernama `shape` dan memiliki subclass bernama `Circle` dan `Rectangle`. Child dari parent akan mendapatkan semua method dari parent (`class Shape`), kita dapa melakukan `override` pada method dari parent class yang telah dibuat sebelumnya. Berikut adalah contoh code program yang mengimplementasikan **overriding** :


### Contoh 1
`Shape.java`
````
// super class
public class Shape
{
    // method draw berbentuk prodedur
    public void draw()
    {
        System.out.println("Menggambar (bentuk umum)");
    }

    // method calculateArea berbentuk fungsi
    public double calculateArea()
    {
        System.out.println("Menghitung luas (bentuk umum)");

        return 0;
    }
}
````

`Rectangle.java`
````
// subclasss
public class Rectangle extends Shape
{
    // deklarasi atribut
    private double legth;
    private double width;

    // constructor dengan 2 parameter
    public Rectangle(double legthParameter, double widthParameter)
    {
        this.legth = legthParameter;
        this.width = widthParameter;
    }

    @Override // menimpa method draw dari superclass dan diganti dengan method draw dari subclass
    public void draw()
    {
        System.out.println("Menggambar bentuk persegi panjang dengan panjang " + legth + "dan lebar" + width);
    }

    @Override // menimpa method calculateArea dari superclass dan diganti dengan method draw dari subclass
    public double calculateArea()
    {
        return legth * width;
    }
}
````

`Circle.java`
````
// subclass
public class Circle extends Shape
{
    // deklarasi atribut
    private double radius;

    // constructor dengan 1 parameter
    public Circle(double radiusParameter)
    {
        this.radius = radiusParameter;
    }

    @Override // menimpa method draw dari superclass dan diganti dengan method draw dari subclass
    public void draw()
    {
        System.out.println("Menggambar lingkaran dengan radius " + this.radius);
    }

    @Override // menimpa method draw dari superclass dan diganti dengan method calculateArea dari subclass
    public double calculateArea()
    {
        // return hasil dari operasi phi * r * r
        // Math = java class Math, (java.lang.Math) library
        return Math.PI * radius * radius;
    }
}
````

**Keterangan Tambahan**
* Math.PI adalah sebuah konstanta yang disediakan oleh class Math dalam pustaka standar Java (java.lang.Math).
* Konstanta Math.PI merepresentasikan nilai π (pi), yang merupakan konstanta matematis untuk perbandingan keliling lingkaran dengan diameternya.
* Tidak perlu melakukan import untuk kelas java.lang.Math di awal program Java. Kelas-kelas yang berada dalam paket java.lang secara otomatis diimpor oleh Java secara default.

`Main.java`
```` 
// main class
public class Main
{
    public static void main(String[] args)
    {
        // pendefinisian array bernama shapeList dengan tipe class shape yang dapat menampung total 3 elemen
        // shapeList adalah sebuah array yang dapat menyimpan tiga objek dari kelas Shape atau kelas turunannya
        // note : array bukanlah objek
        Shape shapeList[] = new Shape[3];

        // penerapan polymorphism
        // pembuatan objek baru dari kelas Shape dan disimpan dalam array shapeList
        shapeList[0] = new Shape();
        // pembuatan objek baru dari kelas Circle dengan menggunakan konstruktor Circle dan disimpan dalam array shapeList
        shapeList[1] = new Circle(10);
        // pembuatan objek baru dari kelas Rectangle dengan menggunakan konstruktor Rectangle dan disimpan dalam array shapeList
        shapeList[2] = new Rectangle(15,10);

        // loop for-each untuk mengiterasi melalui setiap elemen dalam array tanpa memerlukan pengelolaan indeks manual.
        // Shape shape: Mendeklarasikan variabel shape dengan tipe Shape. Variabel ini akan digunakan untuk menyimpan nilai setiap elemen saat iterasi.
        // shapeList: Merupakan array atau koleksi yang ingin diiterasi.
        for (Shape shape : shapeList)
        {
            //  Pada setiap iterasi, variabel shape akan merepresentasikan objek Shape atau objek dari kelas turunannya yang berada dalam array shapeList.
            // jadi secara sederhana setiap perulangan akan mewakili setiap objek yang ada pada array ShapeList
            // memanggil method draw untuk objek shape
            shape.draw();
            // variabel area diisi dengan nilai dari hasil dari pemgaggilan calculateArea untuk setiap objek shape
            double area = shape.calculateArea();
            System.out.println("Luas : " + area);
            System.out.println();
        }
    }
}
````

### Contoh 2

`Shape.java`
````
public class Shape
{
    public void hitungLuas()
    {
        System.out.println("Menghitung Luas");
    }

    public int hitungKeliling()
    {
        System.out.println("Menghitung Keliling");
        return 0;
    }
}
````

`Persegi.java`
````
public class Persegi extends Shape
{
    private int sisi;

    Persegi(int sisiParameter)
    {
        this.sisi = sisiParameter;
    }

    @Override
    public void hitungLuas()
    {
        System.out.println("Hitung Luas Persegi");
        int luas = this.sisi * this.sisi;
        System.out.println("Luas dari persegi dengan sisi " + sisi + " adalah " + luas);
    }

    @Override
    public int hitungKeliling()
    {
        return this.sisi + this.sisi + this.sisi + this.sisi;
    }
}
````

`JajarGenjang.java`
````
public class JajarGenjang extends Shape
{
    private int alas;
    private int tinggi;
    private int sisiA;
    private int sisiB;

    public JajarGenjang(int alasParameter, int tinggiParameter, int sisiAParameter, int sisiBParameter)
    {
        this.alas = alasParameter;
        this.tinggi = tinggiParameter;
        this.sisiA = sisiAParameter;
        this.sisiB = sisiBParameter;
    }

    @Override
    public void hitungLuas()
    {
        System.out.println("Hitung Luas Jajar Genjang");
        int luas =  this.alas * this.tinggi;
        System.out.println("Luas dari Jajar Genjang dengan alas " + alas + " dan tinggi " + tinggi + " adalah " + luas );
        System.out.println("Panjang sisi A = " + this.sisiA + " dan Panjang sisi B = " + this.sisiB + " , maka keliling nya adalah : ");
    }

    @Override
    public int hitungKeliling()
    {
       return 2*(this.sisiA + this.sisiB) ;
    }
}
````

`Main.java`
````
public class Main
{
    public static void main(String[] args) 
    {
        Shape shapeList[] = new Shape[3];

        shapeList[0] = new Shape();
        shapeList[1] = new Persegi (15);
        shapeList[2] = new JajarGenjang (10, 20, 15, 5);

        for (Shape shapeLoop : shapeList)
        {
            shapeLoop.hitungLuas();
            int keliling = shapeLoop.hitungKeliling();
            System.out.println("Keliling : " + keliling);
            System.out.println();
        }
    }
}
````

## Overloading
Dala konteks pemrograman bahasa java, overloading adalah sebuah kemampuan untuk membuat beberapa method atau constructor dengan nama yang sama dalam satu class. Overloading memungkinkan untuk memiliki beberapa versi dari method atau constructor tersebut tetapi dengan parameter berbeda. Secara sederhana Method overloading hanyalah penggunaan ulang nama method hanya saja berbeda daftar parameter-nya.

Overloading dapat membuat kode program menjadi lebih efisien, karena overloading memungkinkan kita untuk menggunakan nama method yang sama untuk operasi yang mirip. Saat kita memanggil method atau construcor dengan nama yang sama, Java akan memilih implementasi yang sesuai berdasarkan jumlah dan tipe parameter yang diberikan. Sebagai tambahan informasi,  maksud dari parameter yang berbeda adalah jumlah parameter yang berbeda atau bisa juga pada perbedaan dalam tipe data parameter. Contoh seperti code berikut :

````
public void walk() {
    System.out.println("Walking...");
}

public void walk(String name){
    System.out.println(name + " " + "is walking");
}

public void walk(String name, int duration){
    System.out.println(name + " " + "is walking for" + " " + duration + " " + "hours");
}
````

Ketiga method di atas memiliki nama sama, namun dianggap sebagai 3 method yang berbeda karena memiliki daftar parameter yang berbeda. Inilah konsep overloading. Adapun untuk melakukan method overloading, beberapa hal ini harus diperhatikan:

1. Boleh memiliki return type yang berbeda asalkan daftar parameternya berbeda.
2. Tidak boleh hanya mengganti return type karena Java compiler akan menganggapnya sebagai method overriding. Jadi, daftar parameter harus berbeda
3. Boleh memvariasikan access modifier di setiap overloaded methodnya
4. **Constructor juga bisa di-overload** karena sejatinya constructor adalah method, hanya saja sedikit lebih spesial.

**Apa itu return type ?**
````
public int tambahkanAngka(int a, int b) 
{
    return a + b;
}
````

Pada contoh program tersebut, int adalah return type dari method fungsi tambahkanAngka, yang berarti metode ini diharapkan mengembalikan nilai bertipe integer.

### Implementasi Overloading

`Human.java`
````
public class Human
{
    // deklarasi atribut
    public String name;
    public int age;
    public String email;

    // constructor 1
    public Human ()
    {
        // setting nilai awal atribut.
        // object yang dibuat dengan menggunakan constructor ini nilainya akan otomatis disetting dengan nilai seperti dibawah ini
        this.name = "unamed";
        this.age = 0;
        this.email = "example@gmail.com";
    }

    // overloaded pertama constructor 2
    public Human(String nameParameter, int ageParameter)
    {
        this.name = nameParameter;
        this.age = ageParameter;
        this.email = "empty";
    }

    // overloaded kedua constructor 3
    public Human(String nameParameter, int ageParameter, String emailParameter)
    {
        this.name = nameParameter;
        this.age = ageParameter;
        this.email = emailParameter;
    }

    // method 1
    public void walk()
    {
        System.out.println(this.name + " " + "sedang berjalan");
    }

    // method 2
    public String sendEmail(String receiver)
    {
        return "Email terkirim dari " + this.email + " ke " + receiver;
    }

    // overloaded pertama untuk method 1
    public void walk(int duration)
    {
        System.out.println(this.name + " sedang berjalan selama " + duration + " jam");
    }

    // overloaded pertama untuk method 2
    public void sendEmail(String receiver, String subject)
    {
        System.out.println("Email terkirim dari " + this.email + " ke" + receiver);
        System.out.println("subject : " + subject);
    }

    // meng override fungsi method toString dari class bawaan JAVA yaitu class object
    @Override
    public String toString()
    {
        // mengembalikan nilai atribut Name, Age, dan email
        return "Name\t: " + this.name + "\n" + "Age\t: " + this.age + "\n" + "Email\t: " + this.email;
    }
}
````

**Keterangan Tambahan**

1. Method toString() adalah metode bawaan dalam bahasa pemrograman Java yang berasal dari kelas dasar Object
2. Kelas Object sendiri memiliki beberapa metode bawaan yang dapat di-override oleh kelas anaknya, dan salah satunya adalah toString()
3. Setiap kelas Java secara tidak langsung mewarisi dari kelas Object, sehingga dapat menggunakan atau mengganti metode-metode yang didefinisikan di kelas Object, termasuk metode toString()
4. Tujuan utama metode toString() adalah memberikan representasi string yang dapat dibaca manusia dari objek tertentu
5. Dalam praktiknya, metode toString() sering di-override oleh pengembang kelas untuk memberikan representasi yang lebih informatif dan sesuai dengan konteks kelas tersebut.

`Main.java`
````
public class Main
{
    public static void main(String[] args)
    {
        // membuat objek bernama unamed dari class Human
        Human unamed = new Human();
        // memanggil method toString dari class Human
        System.out.println(unamed.toString());

        System.out.println();

        // membuat objek bernama Agus dari class Human dengan mengirimkan dan menggunakan method yang dapat menerima 2 argumen yaitu agumen Name dan age
        Human Agus = new Human("Agus Widodo", 40);
        // memanggil method toString untuk objek Agus, method toString dipanggil untuk mendapatkan nilai argumen yang telah dikirimkan
        System.out.println(Agus.toString());
        // memanggil method walk untuk objek Agus yang tidak menerima arguman
        Agus.walk();
        // memanggil method walk yang bisa menerima 1 argumen untuk objek Agus
        Agus.walk(3);

        System.out.println();

        // membuat objek bernama eko dari class Human dan menggunakan method yang dapat menerima 3 argumen yaitu Name, age, dan email
        Human Eko = new Human("Eko Pramudi", 37, "ekoPramudi@gmail.com");
        // memanggil method toString untuk objek Eko, method toString dipanggil untuk mendapatkan nilai argumen yang telah dikirimkan
        System.out.println(Eko.toString());
        // membuat variabel bernama ekoEmailSent yang diisi dengan value hasil pemanggilan dari objek Eko yang menggunakan method sendEmail
        String ekoEmailSent = Eko.sendEmail("ekoPramudi@gmail.com");
        // mencetak value yang ada didalam variabel ekoEmailSent
        System.out.println(ekoEmailSent);
        // memanggil method sendEmail yang dapat menerima 2 parameter yaitu receiver dan subject untuk objek Eko
        Eko.sendEmail("contact@agusWidodo.online", "Mengirim email sederhana");

    }
}
````

### Implementasi Overloading V2

`Hewan.java`
````
public class Hewan
{
    public String nama;
    public String suara;
    public int jumlahKaki;

    public Hewan()
    {
        this.nama = "Data belum ditambahkan";
        this.suara = "Data belum ditambahkan";
        this.jumlahKaki = 0;
    }

    public Hewan (String namaParameter, int jumlahKakiParameter)
    {
        this.nama = namaParameter;
        this.jumlahKaki = jumlahKakiParameter;
        this.suara = "Data belum ditambahkan";
    }

    public Hewan (String namaParameter, int jumlahKakiParameter, String suaraParameter)
    {
        this.nama = namaParameter;
        this.jumlahKaki = jumlahKakiParameter;
        this.suara = suaraParameter;
    }

    public void bergerak()
    {
        System.out.println(this.nama + " sedang bergerak");
    }

    public void bergerak (String caraGerakParameter)
    {
        System.out.println(this.nama + " sedang bergerak dengan cara " + caraGerakParameter);
    }

    public String karakteristik(String habitat)
    {
        return this.nama + " hidup di " + habitat;
    }

    public void karakteristik (String jenisMakanan, String caraBerkembangbiak)
    {
        System.out.println(this.nama + " termasuk kedalam hewan " + jenisMakanan);
        System.out.println("Berkembangbiak dengan cara " + caraBerkembangbiak);
    }

    @Override
    public String toString()
    {
        return "Nama Hewan : " + this.nama + "\n" + "Suara : " + this.suara + "\n" + "Jumlah Kaki : " + this.jumlahKaki;
    }
}
````

`Main.java`
````
public class Main
{
    public static void main(String[] args)
    {
        Hewan Hewan1 = new Hewan();
        System.out.println(Hewan1.toString());

        System.out.println();

        Hewan Hewan2 = new Hewan("Burung", 2);
        System.out.println(Hewan2.toString());
        Hewan2.bergerak();
        Hewan2.bergerak("Terbang");

        System.out.println();

        Hewan Hewan3 = new Hewan("Singa", 4, "Aaaauum");
        System.out.println(Hewan3.toString());
        Hewan3.karakteristik("Darat");
        Hewan3.karakteristik("karnivora", "melahirkan");
    }
}

````

## Latihan 

### Nomer 1
Pada BAB Overriding Buatlah subclass baru bernama Triangle  dan override methode `draw()` dan `calculateArea()` dengan mengimplementasikan rumus segitiga didalamnya, sebagai tambahan, main class nya tidak boleh berada di package yang sama dengan subclassnya.

`Latihan1/Shape.java`
````
package Latihan1;

// super class
public class Shape
{
    // method draw berbentuk prodedur
    public void draw()
    {
        System.out.println("Menggambar (bentuk umum)");
    }

    // method calculateArea berbentuk fungsi
    public double calculateArea()
    {
        System.out.println("Menghitung luas (bentuk umum)");

        return 0;
    }
}

````
`Latihan1/Circle.java`
````
package Latihan1;

public class Circle extends Shape
{
    // deklarasi atribut
    private double radius;

    // constructor dengan 1 parameter
    public Circle(double radiusParameter)
    {
        this.radius = radiusParameter;
    }

    @Override // menimpa method draw dari superclass dan diganti dengan method draw dari subclass
    public void draw()
    {
        System.out.println("Menggambar lingkaran dengan radius " + this.radius);
    }

    @Override // menimpa method draw dari superclass dan diganti dengan method calculateArea dari subclass
    public double calculateArea()
    {
        // return hasil dari operasi phi * r * r
        // Math = java class Math, (java.lang.Math) library
        return Math.PI * radius * radius;
    }
}

````
`Latihan1/Rectangle.java`
````
package Latihan1;

public class Rectangle extends Shape
{
    // deklarasi atribut
    private double legth;
    private double width;

    // constructor dengan 2 parameter
    public Rectangle(double legthParameter, double widthParameter)
    {
        this.legth = legthParameter;
        this.width = widthParameter;
    }

    @Override // menimpa method draw dari superclass dan diganti dengan method draw dari subclass
    public void draw()
    {
        System.out.println("Menggambar bentuk persegi panjang dengan panjang " + legth + "dan lebar" + width);
    }

    @Override // menimpa method calculateArea dari superclass dan diganti dengan method draw dari subclass
    public double calculateArea()

    {
        return legth * width;
    }
}

````
`Latihan1/Triangle.java`
````
package Latihan1;

public class Triangle extends Shape
{
    private double alas;
    private double tinggi;

    public Triangle(double alasParameter, double tinggiParameter)
    {
        this.alas = alasParameter;
        this.tinggi = tinggiParameter;
    }

    @Override
    public void draw()
    {
        System.out.println("Menggambar bentuk segitiga dengan alas " + this.alas + " dan tinggi " + this.tinggi);
    }

    @Override
    public double calculateArea()
    {
        return (this.alas * this.tinggi) / 2; 
    }

}

````
`Main.java`
````
import Latihan1.Shape;
import Latihan1.Circle;
import Latihan1.Rectangle;
import Latihan1.Triangle;

// main class
public class Main
{
    public static void main(String[] args)
    {
        // pendefinisian array bernama shapeList dengan tipe class shape yang dapat menampung total 3 elemen
        // shapeList adalah sebuah array yang dapat menyimpan tiga objek dari kelas Shape atau kelas turunannya
        // note : array bukanlah objek
        Shape shapeList[] = new Shape[4];

        // penerapan polymorphism
        // pembuatan objek baru dari kelas Shape dan disimpan dalam array shapeList
        shapeList[0] = new Shape();
        // pembuatan objek baru dari kelas Circle dengan menggunakan konstruktor Circle dan disimpan dalam array shapeList
        shapeList[1] = new Circle(10);
        // pembuatan objek baru dari kelas Rectangle dengan menggunakan konstruktor Rectangle dan disimpan dalam array shapeList
        shapeList[2] = new Rectangle(15,10);
        shapeList[3] = new Triangle(7, 5);

        // loop for-each untuk mengiterasi melalui setiap elemen dalam array tanpa memerlukan pengelolaan indeks manual.
        // Shape shape: Mendeklarasikan variabel shape dengan tipe Shape. Variabel ini akan digunakan untuk menyimpan nilai setiap elemen saat iterasi.
        // shapeList: Merupakan array atau koleksi yang ingin diiterasi.
        for (Shape shape : shapeList)
        {
            //  Pada setiap iterasi, variabel shape akan merepresentasikan objek Shape atau objek dari kelas turunannya yang berada dalam array shapeList.
            // jadi secara sederhana setiap perulangan akan mewakili setiap objek yang ada pada array ShapeList
            // memanggil method draw untuk objek shape
            shape.draw();
            // variabel area diisi dengan nilai dari hasil dari pemgaggilan calculateArea untuk setiap objek shape
            double area = shape.calculateArea();
            System.out.println("Luas : " + area);
            System.out.println();
        }
    }
}
````

### Nomer 2
Kreasikan source code di bab 2 (Overloading), dengan menambahkan 1 atribute baru dan melakukan overload pada constructor dan method yang sudah ada (masing-masing 1). Kemudian implementasikan di class utama.


`Human.java`
````
public class Human
{
    // deklarasi atribut
    public String name;
    public int age;
    public String email;
    public String address;

    // constructor 1
    public Human ()
    {
        // setting nilai awal atribut.
        // object yang dibuat dengan menggunakan constructor ini nilainya akan otomatis disetting dengan nilai seperti dibawah ini
        this.name = "unamed";
        this.age = 0;
        this.email = "example@gmail.com";
        this.address = "example";
    }

    // overloaded pertama constructor 2
    public Human(String nameParameter, int ageParameter)
    {
        this.name = nameParameter;
        this.age = ageParameter;
        this.email = "empty";
        this.address = "empty";
    }

    // overloaded kedua constructor 3
    public Human(String nameParameter, int ageParameter, String emailParameter)
    {
        this.name = nameParameter;
        this.age = ageParameter;
        this.email = emailParameter;
        this.address = "empty";
    }

    public Human(String nameParameter, int ageParameter, String emailParameter, String addressParameter)
    {
        this.name = nameParameter;
        this.age = ageParameter;
        this.email = emailParameter;
        this.address = addressParameter;
    }

    // method 1
    public void walk()
    {
        System.out.println(this.name + " " + "sedang berjalan");
    }

    // method 2
    public String sendEmail(String receiver)
    {
        return "Email terkirim dari " + this.email + " ke " + receiver;
    }

    // overloaded pertama untuk method 1
    public void walk(int duration)
    {
        System.out.println(this.name + " sedang berjalan selama " + duration + " jam");
    }

    // overloaded pertama untuk method 2
    public void sendEmail(String receiver, String subject)
    {
        System.out.println("Email terkirim dari " + this.email + " ke" + receiver);
        System.out.println("subject : " + subject);
    }

    public void walk(int duration, String destination)
    {
        System.out.println(this.name + " sedang berjalan selama " + duration + " jam menuju rumahnya yang berlokasi di " + destination);
    }

    public void sendEmail(String receiver, String subject, int time)
    {
        System.out.println("Email terkirim dari " + this.email + " ke " + receiver);
        System.out.println("subject : " + subject);
        System.out.println("Dikirim " + time + " menit yang lalu");
    }

    // meng override fungsi method toString dari class bawaan JAVA yaitu class object
    @Override
    public String toString()
    {
        // mengembalikan nilai atribut Name, Age, dan email
        return "Name\t: " + this.name + "\n" + "Age\t: " + this.age + "\n" + "Email\t: " + this.email + "\n" + "Address\t: " + this.address;
    }
}
````

`Main.java`
````
public class Main
{
    public static void main(String[] args)
    {
        // membuat objek bernama unamed dari class Human
        Human unamed = new Human();
        // memanggil method toString dari class Human
        System.out.println(unamed.toString());

        System.out.println();

        // membuat objek bernama Agus dari class Human dengan mengirimkan dan menggunakan method yang dapat menerima 2 argumen yaitu agumen Name dan age
        Human Agus = new Human("Agus Widodo", 40);
        // memanggil method toString untuk objek Agus, method toString dipanggil untuk mendapatkan nilai argumen yang telah dikirimkan
        System.out.println(Agus.toString());
        // memanggil method walk untuk objek Agus yang tidak menerima arguman
        Agus.walk();
        // memanggil method walk yang bisa menerima 1 argumen untuk objek Agus
        Agus.walk(3);

        System.out.println();

        // membuat objek bernama eko dari class Human dan menggunakan method yang dapat menerima 3 argumen yaitu Name, age, dan email
        Human Eko = new Human("Eko Pramudi", 37, "ekoPramudi@gmail.com");
        // memanggil method toString untuk objek Eko, method toString dipanggil untuk mendapatkan nilai argumen yang telah dikirimkan
        System.out.println(Eko.toString());
        // membuat variabel bernama ekoEmailSent yang diisi dengan value hasil pemanggilan dari objek Eko yang menggunakan method sendEmail
        String ekoEmailSent = Eko.sendEmail("ekoPramudi@gmail.com");
        // mencetak value yang ada didalam variabel ekoEmailSent
        System.out.println(ekoEmailSent);
        // memanggil method sendEmail yang dapat menerima 2 parameter yaitu receiver dan subject untuk objek Eko
        Eko.sendEmail("contact@agusWidodo.online", "Mengirim email sederhana");

        System.out.println();

        Human Bambang = new Human("Bambang Pamungkas", 25, "bambangpamungkas@gmail.com", "Ketingtang");
        System.out.println(Bambang.toString());
        Bambang.walk();
        Bambang.walk(5);
        Bambang.walk(5, "Ketintang");

        System.out.println();
        
        Human Joko = new Human("Joko Sinogo", 51, "jokosinogo@gmail.com", "Wonokromo");
        System.out.println(Joko.toString());
        String jokoEmailSent = Joko.sendEmail("bambangpamungkas@gmail.com");
        System.out.println(jokoEmailSent);
        Joko.sendEmail("bambangpamungkas@gmail.com", "Mengirim email sederhana", 45);


    }
}
````




