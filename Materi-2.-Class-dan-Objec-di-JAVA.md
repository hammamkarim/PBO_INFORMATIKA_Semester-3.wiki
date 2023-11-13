# Class dan Object di JAVA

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
        mobil1.harga = 700000000;

        // pemanggilan method
        System.out.println(mobil1.hidupkan_mobil());
        System.out.println(mobil1.matikan_mobil());
    }

    
}
````

### Program Mengakses Objek
````
// pembuatan class mobil
public class Mobil 
{
    // deklarasi atribut
    String pemilik;
    String merek;
    int harga;

    // pembuatan method dengan pengembalian nilai
    String hidupkan_mobil()
    {
        return "Mesin mobil telah dihidupkan";
    }

    // pembuatan methon tanpa pengembalian nilai
    void matikan_mobil()
    {
        System.out.println("Mesin mobil telah dimatikan");
    }
}

// Main program
public class Main 
{
    public static void main(String[] args)
    {
        // membuat 3 objek dari class mobil
        Mobil mobil1 = new Mobil();
        Mobil mobil2 = new Mobil();
        Mobil mobil3 = new Mobil();

        // Inisiliasi nilai setiap atribut
        mobil1.pemilik = "Hammam";
        mobil2.pemilik = "Agus";
        mobil3.pemilik = "Joko";

        mobil1.merek = "Pajero";
        mobil2.merek = "Inova";
        mobil3.merek = "Avanza";

        mobil1.harga = 700000000;
        mobil2.harga = 400000000;
        mobil3.harga = 200000000;

        // Pengaksesan object 1 dan methodnya
        System.out.println("Pemilik : " + mobil1.pemilik);
        System.out.println("Merek : " + mobil1.merek);
        System.out.println("Harga : RP " + mobil1.harga);
        System.out.println(mobil1.hidupkan_mobil());
        mobil1.matikan_mobil();
        System.out.print("\n");
        
        // Pengaksesan object 2 dan methodnya
        System.out.println("Pemilik : " + mobil2.pemilik);
        System.out.println("Merek : " + mobil2.merek);
        System.out.println("Harga : RP " + mobil2.harga);
        System.out.println(mobil2.hidupkan_mobil());
        mobil2.matikan_mobil();
        System.out.print("\n");

        // Pengaksesan object 3 dan methodnya
        System.out.println("Pemilik : " + mobil3.pemilik);
        System.out.println("Merek : " + mobil3.merek);
        System.out.println("Harga : RP " + mobil3.harga);
        System.out.println(mobil3.hidupkan_mobil());
        mobil3.matikan_mobil();
        System.out.print("\n");
    }
}
````

Sebuah class dapat digunakan sebagai template untuk membuat banyak objek. Setiap objek bersifat saling terpisah namun tetap memiliki semua atribut dan method yang berasal dari class asal.

### Program Lanjutan
**CONTOH 1**
````
// Main program
public class Game 
{
    public static void main(String[] args) 
    {
        // pembuatan objek
        Player Player1 = new Player();

        // Pengisian nilai atribut
        Player1.nama_karakter = "Gojo Satoru";
        Player1.speed = 200;
        Player1.health_point = 0;

        // memanggil method bernama run. Data atribut menggunakan data objek Player 1
        Player1.run();

        // kode program yang akan berjalan jika kondisi method game_over bernilai true
        if (Player1.game_over()) 
        {
            System.out.println("GAME OVER !!!");
        }
    } 
}

// pembuatan class bernama Player
public class Player 
{
    // deklarasi atribut
    String nama_karakter;
    int speed;
    int health_point;

    // method run tanpa pengembalian nilai
    void run()
    {
        System.out.println(nama_karakter + " sedang berlari dari kejaran zombie");
        System.out.println(nama_karakter + " belari dengan kecepatan " + speed);
    }

    // method game_over bertipe data boolean dengan pengembalian nilai yang bisa mereturnkan nilai true dan false.
    boolean game_over()
    {
        if(health_point == 0) // pengecekan apakah health_poin = 0
        return true; // jika health_poin = 0, maka akan direturnkan nilai true
        return false; // jika health_poin != 0, maka akan direturnkan nilai False
    }
}
````

**CONTOH 2**
````

public class Game 
{
    public static void main(String[] args) 
    {
        Player Player1 = new Player();

        Player1.nama_karakter = "Eren Yeager";
        Player1.speed = 50;
        Player1.health_point = 100;

        Player1.run();

        if (Player1.game_over()) 
        {
            System.out.println(Player1.nama_karakter + " dimakan Zombie!");
        }
    }
}


public class Player 
{
    String nama_karakter;
    int speed;
    int health_point;

    void run()
    {
        System.out.println(nama_karakter + " Sedang berlari dikejar Zombie");
        System.out.println(nama_karakter + " berlari dengan kecepatan " + speed);
        
        if (speed < 70)
        {
            health_point = 0;
        }
    }

    boolean game_over()
    {
        if(health_point == 0)
        return true;
        return false;
    }
}
````


## Constructor
Contructor adalah sebuah method yang dijalankan secara otomatis pada saat sebuah objek dibuat. Pada java constructor dibuat dengan cara membuat sebuah method yang nama dari method tersebut sama dengan nama classnya. Sebagai contoh jika kita memiliki sebuah class benama mobil, maka nama dari method constructornya juga harus bernnama mobil. Sebuah constructor tidak mengembalikan nilai, sehingga tidak perlu menulis tipe data saat membuat construtor. Constructor juga harus memiliki hak akses public, yang apabila tidak ditulis dianggap public secara default.

### Pembuatan Constructor
````
public class Mobil 
{
    // Pembuatan konstruktor yang berisi sebuah perintah
    Mobil ()
    {
        System.out.println("Sebuah object telah berhasil dibuat");
    }
}


public class Main 
{
    public static void main(String[] args) 
    {
        Mobil mobil1 = new Mobil();
        Mobil mobil2 = new Mobil();
        Mobil Mobil3 = new Mobil();
    }
}
````

### Operasi Constructor

**Constructor Sebagai Tempat Inisialisasi atribut**
````

public class Mobil 
{

    // pembuatan constructor sekaligus mengisi atribut
    Mobil()
    {
        String merek = "Pajero";
        String pemilik = "Hammam";

        System.out.println("Objek mobil dengan merek : " + merek + ", atas nama : " + pemilik + ", berhasil deibuat" );
    }
}


public class Main 
{
    public static void main(String[] args) 
    {
        Mobil mobil1 = new Mobil();
    }
}
````

**Mengisi Constructor dengan Parameter/Argument**
````

public class Mobil 
{

    // membuat constructor sekaligus membuat atribut menggunakan parameter
    Mobil(String merek, String pemilik)
    {
        System.out.println("Objek mobil dengan merek : " + merek + ", atas nama : " + pemilik + ", berhasil dibuat");
    }
}

// main program
public class Main 
{
    public static void main(String[] args) 
    {
        // Membaut objek sekaligus memberikan nilai pada setiap atribut menggunakan argumen
        Mobil mobil1 = new Mobil("Pajero", "Hammam");
        Mobil mobil2 = new Mobil("Inova", "Agus");
        Mobil mobil3 = new Mobil("Avanza", "Joko");
    }
}
````

## Modifiers
Modifier dalam Java adalah syntax yang digunakan untuk mengubah sifat atau perilaku dari elemen program seperti kelas, metode, atau variabel. Modifiers memberikan informasi tambahan tentang bagaimana elemen tersebut dapat diakses, diwarisi, atau diubah. Secara umum ada 3 macam modifier yang digunakan dalam Java: public, private, dan protected. Apabila kita tidak menggunakan tiga kata kunci tersebut, maka member atau class itu tidak menggunakan modifier (no modifier). Masing-masing modifier akan menentukan di mana saja member bisa diakses. Berikut ini tabel jangkauan untuk masing-masing modifier:

![image](https://github.com/hammamkarim/PBO_INFORMATIKA_Semester-3/assets/114963944/5b73c07f-3f64-4ec3-ae1d-854a0cf57421)

**Keterangan**
* Subclass artinya class anak;
* World artinya seluruh package di aplikasi. 

### Cara Membuat Modifier

**PUBLIC**
````

class Public
{
    public String nama; // atribut nama dengan modifier public

    // method ubah_nama dengan modifier public
    // method ini digunakan untuk mengubah nilai dari atibut nama;
    public void ubah_nama(String nama_baru)
    {
        // mengatur nilai atribut name dari objek saat ini ke nilai yang diberikan oleh parameter newName
        this.nama = nama_baru; 
        // "this" merujuk pada objek saat ini yang sedang diproses
    }
}
````

**PROTECTED**
````
// pembuatan class bernama protected
public class Protected 
{
    // pembuatan atribut nama dengan modifier berjenis protected
    protected String nama;

    // pembuatan method dengan modifier public
    public void atur_nama(String nama_baru)
    {
        this.nama = nama_baru; // objek yang dipanggil menggunakan method ini, maka nilai yang ada pada atribut nama akan diganti jadi nilai yang ada pada parameter method yaitu nama_baru.
    }

    // method untuk mengembalikan nilai yang ada pada atribut nama
    public String display()
    {
        return this.nama;
    }
}
````
Atribut yang diberi modifier akses protected dapat diakses oleh kelas yang sama, kelas-kelas dalam paket yang sama, dan kelas-kelas turunan.

**PRIVATE**
````
// pembuatan class bernama private
class Private 
{
    // pembuatan atribut nama dengan modifier berjenis private
    private String nama;

    // pembuatan method dengan modifier public.
    public void atur_nama(String nama_baru)
    {
        this.nama = nama_baru; // objek yang dipanggil menggunakan method ini, maka nilai yang ada pada atribut nama akan diganti jadi nilai yang ada pada parameter method yaitu nama_baru.
    }

    // method untuk mengembalikan nilai pada atribut nama
    public String display()
    {
        return this.nama;
    }
}
````
Atribut yang diberi modifier private hanya dapat diakses secara langsung oleh metode-metode dalam kelas tersebut dan tidak bisa diakses secara langsung dari luar kelas.

### Implementasi Modifier
--- COOMING SOON ---

### Perintah Static
Static adalah sebuah perintah khusus yang memungkinkan kita untuk mengakses sebuah atribut atau mthod tanpa melalui instansiasi objek, tapi cukup menulis nama classnya saja diikuti dengan nama fungsi staticnya. Perintah static bisa me return nilai.
````
public class Mobil 
{
    // ini adalah perintah static dengan tipe data berbentuk string
    static String cek_info()
    {
        return "Mobil tersebut milik Hammam";
    }
}


public class Main 
{
    public static void main(String[] args) 
    {
        // memanggil perintah statik dengan cara menulis nama classnya diikuti dengan nama fungsi staticnya
        System.out.println(Mobil.cek_info());
    }
}
````

## Encapsulation
![image](https://github.com/hammamkarim/PBO_INFORMATIKA_Semester-3/assets/114963944/df8a597f-f4f4-4839-8446-6885c85c0f8b)

Encapsulation adalah sebuah konsep dalam pemrograman berorientasi obejek yang berhubungan dengan pengelompokan data dan method yang beroperasi dalam satu unit yang disebut class. Tujuan dari encapsulation adalah untuk menyembunyikan operasi program didalam class tersebut dari luar dan hanya menunjukkan fungsionalitas yang diperlukan. Secara sederhana Enkapsulasi adalah cara untuk memastikan bahwa data "sensitif" disembunyikan dari pengguna.

Sebagai contoh bayngkan class sebagai sebuah "kotak hitam" yang menyimpan data dan menyediakan method untuk berinteraksi dengan data tersebut. Dalam kotak hitam ini, data dan method yang terkait bersatu untuk membentuk suatu konsep atau objek. Pengguna dari objek tersebut hanya perlu tahu cara menggunakan metode yang disediakan oleh objek tersebut, tanpa perlu tahu bagaimana implementasi metode tersebut dilakukan atau bagaimana data disimpan.

Adapun cara untuk menerapkan encapsulation adalah sebagai berikut :
1. Atrtibut yang dimiliki sebuah class harus dideklarasikan dengan modifier private
2. Buat method `get` dan `set publik` untuk mengakses dan memperbarui nilai private variabel
3. metode set dan get bisa dibuat dengan membuat sebuah method didalam class bernama `setter` dan `getter`. Method setter dan getter adalah dua method yang tugasnya untuk mengambil dan mengisi data ke dalam objek.

**Fungsi Encapsulation**
1. Meningkatkan keamanan data
2. Atribut dan method menjadi lebih mudah dikontrol
3. Class bisa kita buat menjadi read-only dan write-only
4. Menjadi lebih fleksibel, karena programm dapat mengubah sebagian dari kode tanpa harus takut akan berdampak pada kode yang lain.

### Cara membuat Encapsulation
````
public class User
{
    // atribut harus menggunakan modifier private
    private String username;
    private String password;

    // method setter untuk username dengan parameter
    public void set_username(String username)
    {
        this.username = username;
    }

    // method getter untuk memngembalikan nilai yang ada didalam username
    public String get_username()
    {
        return this.username;
    }

    // method setter untuk password dengan parameter
    public void set_password(String password)
    {
        this.password = password;
    }

    // method getter untuk memngembalikan nilai yang ada didalam password
    public String get_password()
    {
        return this.password;
    }
}
````

**Penjelasan**
1. Method setter dan getter harus diberikan modifier public, karena method ini akan diakses dari luar class.
2. Method setter tidak memiliki nilai kembalian void (kosong). Karena tugasnya hanya untuk mengisi data ke dalam atribut.
3. Method getter memiliki nilai kembalian sesuai dengan tipe data yang akan diambil.

### Implementasi
````
public class User
{
    // atribut harus menggunakan modifier private
    private String username;
    private String password;

    // method setter untuk username dengan parameter
    public void set_username(String username)
    {
        this.username = username;
    }

    // method getter untuk memngembalikan nilai yang ada didalam username
    public String get_username()
    {
        return this.username;
    }

    // method setter untuk password dengan parameter
    public void set_password(String password)
    {
        this.password = password;
    }

    // method getter untuk memngembalikan nilai yang ada didalam password
    public String get_password()
    {
        return this.password;
    }
}


public class Main 
{
    public static void main(String[] args) 
    {
        // pembuatan objek
        User user1 = new User();

        // menggunakan method setter
        user1.set_username("HJK"); // nilai dari username diisi dengan data ini menggunakan argumen
        user1.set_password("123456789"); // nilai dari username diisi dengan data ini menggunakan argumen

        System.out.println("Usenrname : " + user1.get_username()); // memanggil nilai dari username yang sudah di returnkan oleh method get_username
        System.out.println("Password : " + user1.get_password()); // memanggil nilai dari password yang sudah di returnkan oleh method get_password
        
    }
}
````




