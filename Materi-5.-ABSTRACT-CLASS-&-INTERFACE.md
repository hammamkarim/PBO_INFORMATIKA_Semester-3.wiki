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

**Latihan 1**
Tunjukkan hasil kompilasi program dan berikan penjelasan singkat jika method namaHewan() diubah menjadi method abstract!

# INTERFACE

