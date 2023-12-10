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
# INTERFACE

