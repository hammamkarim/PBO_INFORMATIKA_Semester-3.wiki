# Overriding & Overloading

## Overriding
Overriding adalah sebuah konsep dimana sebuah **subclass** dapat melakukan sebuah implementasi ulang atau mengantikan implementasi method yang sudah didefinisikan di dalam **superclass**. Secara sederhana subclass dapat **melakukan implementasi yang berbeda untuk sebuah method yang sama** yang sudah ada pada **superclass**

### Implementasi Overriding

![shape (2)](https://github.com/hammamkarim/PBO_INFORMATIKA_Semester-3/assets/114963944/93feb627-7d6a-4692-b025-9a124c9e8ae2)

Pada gambar tersebut, terdapat **superclass** yang bernama `shape` dan memiliki subclass bernama `Circle` dan `Rectangle`. Child dari parent akan mendapatkan semua method dari parent (`class Shape`), kita dapa melakukan `override` pada method dari parent class yang telah dibuat sebelumnya. Berikut adalah contoh code program yang mengimplementasikan **overriding** :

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

`Rentangle.java`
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
