# ABSTRACT CLASS 
Abstrct class adalah kelas yang terletak di posisi tertinggi dalam hierarki class. **Abstract class adalah class yang tidak dapat diinstansiasi (tidak dapat membuat objek secara langsung dari class tersebut)**, akan tetapi class ini bisa memiliki method yang memiliki implemantasi (kode didalamnya) maupun method yang dideklarasikan tanpa implementasi (tidak ada code didalamnya, hanya nama methodnya), method yang dideklarasikan tanpa implementasi disebut **abstract methods**

````
// Abstract class
abstract class Shape 
{
    // Abstract method (tidak memiliki implementasi)
    public abstract double calculateArea();
    
    // Metode biasa dengan implementasi
    public void display() 
    {
        System.out.println("This is a shape.");
    }
}
````

### Deklarasi Abstract Class
````
public abstract class namaClassAbstract
{
    // deklarasi variabel dan abstract method
    // definisi method tidak abstract
}
````

### Penggunaan Abstract Class
````
public class namaClassPengguna extends namaClassAbstract 
{
    // penggunaan variabel dan method tidak abstract
    // pendefinisian abstract method
}
````

## Implementasi

### Contoh 1
`Hewan.java`
````
public abstract class Hewan 
{
    // deklarasi atribut bernama "nama"
    public String nama;

    // deklarasi abstract method
    public abstract void habitatHewan();

    public void namaHewan()
    {
        System.out.println("\nMethod di dalam abstract class Hewan");
        System.out.println("Nama Hewan : " + nama);
    }
}
````

`Karnivora.java`
````
public class Karnivora extends Hewan
{
    String habitat;

    // pendefinisian abstract method
    public void habitatHewan()
    {
        System.out.println("\nMethod di dalam class Karnivora");
        System.out.println("Habitat Hewan : " + habitat);
    }
}
````

`Main.java`
````
public class Main 
{
    public static void main(String[] args) 
    {
        System.out.println("\tMENERAPKAN PENGGUNAAN ABSTRACT CLASS #1");
        Karnivora Singa = new Karnivora();
        
        Singa.nama = "Singa";
        Singa.habitat = "Darat";
        Singa.namaHewan();
        Singa.habitatHewan();
    }
}
````

**Penjelasan Tambahan**
1. Apabila kita membuat suatu method di dalam sebuah abstrack classs maka method yang kita buat di abstract class tersebut harus didefinisikan kembali di subclass yang akan menggunakan abstract class tersebut. Sebagai contoh, pada contoh code program tersebut kita membuat sebuah method dalam abstract class `Hewan.java` bernama `habitatHewan()`, maka dalam subclass yang menggunakan abstract class tersebut `Karnivora.java` kita harus mendefinisikan method `habitatHewan()` tersebut

### Contoh 2

`Hewan.java`
````
public abstract class Hewan 
{
    public String namaHewan;

    public abstract void habitatHewanMethod();

    public void namaHewanMethod()
    {
        System.out.println("Nama Hewan : " + namaHewan);
    }

}
````

`Tumbuhan.java`
````
public abstract class Tumbuhan 
{
    public String namaTumbuhan;

    public abstract void habitatTumbuhanMethod();

    public void namaTumbuhanMethod()
    {
        System.out.println("Nama Tumbuhan : " + namaTumbuhan);
    }
}
````

`Karnivora.java`
````
public class Karnivora extends Hewan 
{
    public String habitatHewanKarnivora;

    public void habitatHewanMethod()
    {
        System.out.println("Habitat : " + habitatHewanKarnivora);
    }
}
````
`Herbivora.java`
````
public class Herbivora extends Hewan 
{
    public String habitatHewanHerbivora;

    public void habitatHewanMethod()
    {
        System.out.println("Habitat : " + habitatHewanHerbivora);
    }
}
````
`Tunas.java`
````
public class Tunas extends Tumbuhan
{
    public String habitatTumbuhan;

    public void habitatTumbuhanMethod()
    {
        System.out.println("Habitat : " + habitatTumbuhan);
    }
}

````
`Main.java`
````
public class Main 
{
    public static void main(String[] args) 
    {
        Herbivora Hewan1 = new Herbivora();
        Karnivora Hewan2 = new Karnivora();

        Tunas Tumbuhan1 = new Tunas();

        Hewan1.namaHewan = "Kambing";
        Hewan1.habitatHewanHerbivora = "Darat";
        
        Hewan2.namaHewan = "Hiu";
        Hewan2.habitatHewanKarnivora = "Laut";

        Tumbuhan1.namaTumbuhan = "Bambu";
        Tumbuhan1.habitatTumbuhan = "Darat";

        Hewan1.namaHewanMethod();
        Hewan1.habitatHewanMethod();

        System.out.println();

        Hewan2.namaHewanMethod();
        Hewan2.habitatHewanMethod();

        System.out.println();

        Tumbuhan1.namaTumbuhanMethod();
        Tumbuhan1.habitatTumbuhanMethod();
    }    
}
````

**Latihan 1**

Tunjukkan hasil kompilasi program dan berikan penjelasan singkat jika method namaHewan() diubah menjadi method abstract!

`Hewan.java`
````
public abstract class Hewan 
{
    // deklarasi abstract method
    public abstract void habitatHewan();

    public abstract void namaHewan();
    
}
````

`Karnivora.java`
````
public class Karnivora extends Hewan
{
    public String habitat;
    public String nama;

    // pendefinisian abstract method
    public void habitatHewan()
    {
        System.out.println("\nMethod di dalam class Karnivora");
        System.out.println("Habitat Hewan : " + habitat);
    }

    public void namaHewan()
    {
        System.out.println("\nMethod di dalam Class Karnivora");
        System.out.println("Nama Hewan : " + nama) ;
    }
}
````

`Main.java`
````
public class Main 
{
    public static void main(String[] args) 
    {
        System.out.println("\tMENERAPKAN PENGGUNAAN ABSTRACT CLASS #1");
        Karnivora Singa = new Karnivora();
        
        Singa.nama = "Singa";
        Singa.habitat = "Darat";
        Singa.namaHewan();
        Singa.habitatHewan();
    }
}
````

**OUTPUT**

![image](https://github.com/hammamkarim/PBO_INFORMATIKA_Semester-3/assets/114963944/e202cc79-6c96-4f0b-b86e-74571dd24753)

**Penjelasan**

Jika method `namaHewan()` diubah menjadi method abstract, maka kita harus mendefinisikan method `namaHewan()` tersebut dalam suatu subclass yang menggunakan abstract class sebagai parent class nya yang mana di dalam abstract class tersebut terdapat method `namaHewan()`.


# INTERFACE

Interface mangacu pada sebuah konsep yang memungkinkan kita untuk mendefinisikan method tanpa memberikan implementasi konkretnya. Sebuah interface hanya berisi deklarasi method dan tidak memberikan implementasinya, implementasi method harus dilakukan oleh class yang mengimplementasikan interface tersebut.

Secara sederhana interface digunakan untuk menentukan bentuk method, interface juga bisa digunakan untuk berbagi konstanta. Sebuah class dapat mengimplementasikan lebih dari satu interface. Penentu akses untuk definisi konstanta adalah `public static final`. Sedangkan penentuk akases untuk deklarasi abstract method adalah `public abstract`. Kedua penentu akses ini tidak harus dituliskan secara eksplisit dalam kode program karena Java akan menggunakan kedua penentu akses ini sebagai penentu akses default bila sekiranya tidak ditulis secara eksplisit.

### Perbedaan Interface dengan Abstract Class
1. Abstract class dapat mengandung abstract method maupun method tidak abstract, sedangkan interface hanya boleh mengandung abstract method saja.
2. Abstract class dapat mendeklarasikan variabel instant, sedangkan interface hanya bisa mendeklarasikan konstanta
3. Abstract Class digunakan oleh class lain menggunakan pewarisa `extends`, sedangkan interface diimplementasikan ke dalam suatu class menggunakan `implements`

### Deklarasi Interface
````
public interface namaInterface 
{
    // definisi konstanta
    // deklarasi abstract method
}
````
### Penggunaan Interface
````
public class namaClassPengguna implements namaInterface
{
    // penggunaan konstanta
    // pendefinisian method
}
````
### Pewarisan Interface
````
public interface Interface_Y extends Interface_X {
 //definisi konstanta
 //deklarasi abstract method
}
````

## Implementasi
`Shape.java`
````
public interface Shape
{
    // definisi konstanta
    public double PI = 3.14;

    // deklarasi abstract method untuk menghitung luas
    public double hitungLuas();

    // deklarasi abstract method untuk menghitung keliling
    public double hitungKeliling();
}
````
`Lingkaran.java`
````
public class Lingkaran implements Shape 
{
    // atribut jari jari
    public double jariJari;

    // construktor
    public Lingkaran(double jariJariParameter)
    {
        this.jariJari = jariJariParameter;
    }

    // implementasi method untuk menghitung luas
    public double hitungLuas()
    {
        // menggunakan konstanta PI dari interface
        return PI * Math.pow(this.jariJari, 2);
    }

    // implementasi method untuk menghitung keliling
    public double hitungKeliling()
    {
        // menggunakan konstanta PI dari interface
        return 2 * PI * this.jariJari;
    }
    
}
````
`Main.java`
````
public class Main 
{
    public static void main(String[] args) 
    {
        Lingkaran Lingkaran1 = new Lingkaran(5.0);

        double Luas = Lingkaran1.hitungLuas();
        double Keliling = Lingkaran1.hitungKeliling();

        System.out.println("Luas Lingkaran = " + Luas);
        System.out.println("Keliling Lingkaran = " + Keliling);
    }    
}
````

**Keterangan Tambahan**

Metode `Math.pow` adalah bagian dari kelas utilitas Math dalam paket `java.lang` yang disediakan oleh **Java Standard Library**. Kelas Math menyediakan sejumlah metode matematis statis untuk melakukan operasi-operasi matematis umum. Dalam konteks code tersebut, `Math.pow` digunakan untuk menghitung hasil pangkat dari suatu bilangan. 

**Template Awal**

`public static double pow(double base, double exponent)`


