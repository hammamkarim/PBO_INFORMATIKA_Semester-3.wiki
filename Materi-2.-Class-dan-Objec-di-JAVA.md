# Class dan Objec di JAVA

## Pendahuluan Class
Class bertugas untuk mengumpulkan prosedur / fungsi dan variabel dalam satu tempat.Class adalah template, sedangkan object adalah realisasi dari template tersebut. Sebagai contoh ada class bernama hewan, maka class tersebut dapat direalisasikan dalam bentuk objek seperti Singa, Harimau, Kucing, dll. Sebuah objek dari class hewan akan memiliki seluruh ciri ciri dari class hewan, temasuk atribut dan methodnya.

### Program Membuat Class dan Objek

````
// pembuatan class Mobil
public class Mobil
{
    // deklarasi atribut
    String merek; 
    String pemilik;
    int harga;

    // method 1
    String hidupkan_mobil()
    {
        return "Mesin mobil dihidupkan";
    }

    // method 2
    String matikan_mobil()
    {
        return "Mesin mobil dimaktikan";
    }
}

// Main class
public class Main
{
    public static void main(String[] args)
    {
        // instansiasi objek 1
        Mobil mobil1 = new Mobil();

        // pemberian nilai pada atribut objek 1
        mobil1.merek = "Pajero";
        mobil1.pemilik = "Hammam";
        mobil1.harga = 7000000;

        // pemanggilan method
        System.out.println(mobil1.hidupkan_mobil());
        System.out.println(mobil1.matikan_mobil());
    }

    
}
````
