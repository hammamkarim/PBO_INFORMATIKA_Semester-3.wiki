# Inheritance dan Polymorphism

## Syntax This
Syntax `this` dalam konteks pemrograman bahasa JAVA digunakan untuk membantu membedakan atara variabel atribut dari class dengan parameter yang memiliki nama yang sama. Pengunaan `this` adalah untuk menyatakan variabel yang kita maksud adalah variabel yang ada di dalam class. Secara sederhana `this` digunakan sebagai referensi dari class itu sendiri (this artinya class itu sendiri). Sebagai catatan, syntax `this` tidak bisa digunakan pada Main class. Untuk lebih memahami konsep this bisa diperhatikan contoh codingan berikut :


![image](https://github.com/hammamkarim/PBO_INFORMATIKA_Semester-3/assets/114963944/56dd3f74-31ba-409a-9f59-2433f39ece8b)

Bisa dilihat dalam code tersebut, atirbut `username` dalam method `set_username` menggunakan syntax `this`. Hal tersebut dilakukan untuk membedakan antara atribut `username` dari class tersebut dengan atribut `username` parameter

Jika syntax `this` dihilangkan maka akan membuat komputer bingung, karena tidak tahu variabel `username` mana yang dimaksud, apakah variabel yang di class (`private String username`) ataukah variabel `username` yang ada di dalam parameter.

Sebenarnya, penggunaan this tidak selalu diperlukan, terutama jika tidak ada ambiguitas nama variabel. Namun, dalam beberapa kasus, penggunaan this dapat meningkatkan kejelasan dan membantu pembacaan kode.

## Inheritance
Inheritance atau bisa disebut juga hubungan pewarisan, adalah salah satu konsep OOP dimana suatu class dimungkinkan untuk mewarisi atribut dan method dari kelas lain. Dengan menggunakan inheritance kita dapat membuat sebuah hierarki class di mana class anak dapat menggunakan atau memodifikasi atribut dan method dari parent class. Adapun beberapa istilah dalam inheritance antara lain :

1. superclass (parent class) : class yang mewariskan datanya ke subclass. Kelas ini bersifat lebih umum.
2. subclass (child class) : class yang datanya diwarisi dari superclass. Kelas ini bersifat lebih khusus
3. extends : kata kunci untuk melakukan pewarisan dalam bahasa java. adapun sintaxnya adalah `[subclass] extends [superclass]`.

## Kenapa Inheritance Penting ?
1. **Code Reusability** : Data yang ada di superclass dijamin dapat diakses di subclass, sehingga tidak perlu menulisnya ulang. 
2. **Method Overriding** : subclass dapat mengambil alih method yang ada di superclass dengan menggantinya dengan kebutuhan yang lebih spesifik. Hal ini memungkinkan terjadinya polimorfisme (polymorphism) .

## Implementasi Program Inheritance
### Contoh 1

**Dokter.java**
````
// deklarasi class bernama dokte yang akan digunakan sebagai super class
public class Dokter
{
    // deklaraasi atibut dengan modefier protected bertipe data boolean
    protected boolean worksAtHospital;

    // Ini adalah construktor
    // (boolean worksAtHospital) = konstruktor menerima satu parameter bertipe data boolean dengan nama worksAtHospital. 
    // Parameter ini digunakan untuk menginisialisasi atribut worksAtHospital dalam objek yang dibuat dari kelas Dokter.
    // Dengan konstruktor ini, ketika Anda membuat objek Dokter, Anda perlu memberikan nilai awal untuk atribut worksAtHospital
    // contoh : Dokter dokterBaru = new Dokter(true);
    public Dokter(boolean worksAtHospital)
    {
        // menginisialisasi atribut worksAtHospital dari objek yang sedang dibuat (yakni objek yang akan dihasilkan oleh konstruktor saat dipanggil) dengan nilai yang diteruskan sebagai argumen ke konstruktor.
        // this.worksAtHospital = adalah atribut worksAtHospital dari objek saat ini (objek yang sedang dibuat).
        // worksAtHospital = parameter konstruktor yang mewakili nilai yang diteruskan saat membuat objek.
        // Jadi, pernyataan ini sebenarnya adalah cara untuk mengatur nilai awal dari atribut worksAtHospital
        this.worksAtHospital = worksAtHospital;
    }

    // method obati pasien
    public void obatiPasien()
    {
        System.out.println("Memeriksa Pasien...");
    }

    // method setter untuk ntuk mengatur nilai atribut worksAtHospital dari objek Dokter
    // (boolean worksAtHospital): Method ini menerima satu parameter bertipe data boolean yang digunakan untuk mengganti nilai atribut worksAtHospital.
    public void setWorksAtHospital (boolean worksAtHospital)
    {
        // pernyataan yang mengatur nilai atribut worksAtHospital dari objek saat ini (yang memanggil metode) dengan nilai yang diteruskan sebagai argumen.
        this.worksAtHospital = worksAtHospital;
    }

    // method getter
    public boolean getWorksAtHospital()
    {
        return this.worksAtHospital; // mengembalikan nilai dari atribut worksAtHospital dari objek yang memanggil method ini
    }
}
````

**FamilyDoctor**
````
package Inheritance;

// pembuatan subclass bernama FamilyDoctor dati super class DOkter
public class FamilyDoctor extends Dokter
{
    // deklarasi atribut tambahan dengan tipe data private
    private boolean buatPanggilan;

    // constructor FamilyDoctor yang menerima 2 parameter yaitu worksAtHospital dan buatPanggilan dan bertipe data boolean
    //  Parameter ini digunakan untuk menginisialisasi atribut dari objek yang akan dibuat/dipanggil menggunakan konstruktor ini
    // Jadi, ketika membuat objek FamilyDoctor dan memanggil konstruktor ini, kita perlu memberikan dua nilai boolean sebagai argumen.
    // contoh : FamilyDoctor dokterKeluarga = new FamilyDoctor(true, false);
    public FamilyDoctor(boolean worksAtHospital, boolean buatPanggilan)
    {
        // panggilan ke konstruktor kelas superclass, yaitu kelas Dokter.
        // super: Ini adalah kata kunci yang digunakan untuk merujuk ke superclass.
        // (worksAtHospital): Parameter yang diteruskan ke konstruktor kelas Dokter. nilai yang diteruskan adalah worksAtHospital, yang kemudian digunakan untuk menginisialisasi atribut worksAtHospital dari kelas Dokter.
       // Dengan menggunakan super(worksAtHospital);, konstruktor dari kelas FamilyDoctor dapat memastikan bahwa atribut yang dimiliki oleh kelas Dokter juga diinisialisasi dengan benar
        super(worksAtHospital);
        // atribut buatPanggilan akan diisi dengan nilai baru yaitu nilai yang ada di parameter bernama buatPanggilan
        this.buatPanggilan = buatPanggilan;
    }

    // method beri saran
    public void beriSaran()
    {
        System.out.println("Memberikan anjuran dokter...");
    }

    // getter
    public boolean getPanggilan()
    {
        // meretrunkan nilai dari atribut buatPanggilan pada objek yang memanggil metode tersebut.
        return this.buatPanggilan;
    }
}

//  kelas FamilyDoctor tidak memiliki metode setter eksplisit untuk atribut buatPanggilan. Ini dapat diartikan bahwa atribut buatPanggilan di kelas FamilyDoctor hanya dapat diatur (set) pada saat pembuatan objek melalui konstruktor:
// FamilyDoctor familyDoctor = new FamilyDoctor(true, true);
// Dalam contoh di atas, nilai true yang diteruskan ke konstruktor akan dijadikan nilai awal untuk atribut buatPanggilan objek FamilyDoctor. 
// Namun, setelah objek dibuat, tidak ada metode setter yang memungkinkan perubahan nilai buatPanggilan secara terpisah.

// kalau ada method setter bisa kayak gini : familyDoctor.setPanggilan(false); nilai yang awalnya true diubah jadi false
````

**Hammam.java**
````
// pembuatan sub class bernama Hammam dari super class Dokter.
public class Hammam extends Dokter
{
    // construcor dengan 1 parameter bertipe data boolean dengan nama worksAtHospital
    // Parameter ini digunakan untuk menginisialisasi atribut dari objek yang akan dibuat menggunakan konstruktor.
    public Hammam(boolean worksAtHospital)
    {
        // memanggil konstruktor dari kelas induk (Dokter) dengan meneruskan nilai worksAtHospital sebagai argumen.
        // demikian, atribut worksAtHospital dari kelas Dokter diinisialisasi dengan nilai yang diteruskan melalui konstruktor Hammam.
        super(worksAtHospital);
    }

    // method overriding
    // melakukan override terhadap method obati pasien
    @Override // meng-override (menggantikan) metode dari kelas induk (superclass).
    // method obatiPasien() dari kelas Hammam menggantikan atau menimpa metode obatiPasien() dari kelas Dokter.
    public void obatiPasien()
    {
        System.out.println("Hammam sedang membedah pasien...");
    }

    // method tambahan dari class Hammam
    public void membuatSayatan()
    {
        System.out.println("Membuat irisan kulit...");
    }
}
````

**Main.java**
````
// main program
public class Main
{
    public static void main(String[] args)
    {
        // Membuat instance dari Dokter
        // new Dokter(true):  konstruktor dipanggil untuk membuat objek baru dari kelas Dokter. Dalam hal ini, objek tersebut akan diinisialisasi dengan nilai true untuk atribut worksAtHospital.
        Dokter Dokter1 = new Dokter(true); // membuat objek dari class dokter dengan nama Dokter1 dan atribut worksAtHospital diinisialisasi dengan nilai true
        Dokter1.setWorksAtHospital(false); // memanggil method setworksAtHospital yang digunakan untuk objek Dokter 1 dengan argumen bernilai false
        System.out.println("Dokter : " + Dokter1.getWorksAtHospital()); // mencetak output dengan memanggil method getter dari clas dokter untuk objek DOkter1
        Dokter1.obatiPasien();
        
        // Membuat instance dari FamilyDoctor
        // konstruktor dipanggil untuk membuat objek baru dari kelas FamilyDoctor. Dalam hal ini, objek tersebut akan diinisialisasi dengan nilai false untuk atribut worksAtHospital dan nilai true untuk atribut buatPanggilan.
        FamilyDoctor familyDoctor = new FamilyDoctor(false,true); // membuat objek dari class FamilyDoctor dengan nama familyDoctor. atribut worksAtHospital diinisialisasi dengan nilai False dan atribut buatPanggilan diinisialisasi dengan nilai true
        familyDoctor.setWorksAtHospital(true); // memanggil method setworksAtHospital yang digunakan untuk objek Dokter 1 dengan argumen bernilai true
        System.out.println("FamilyDoctor : " + familyDoctor.getWorksAtHospital()); // mencetak output dengan memanggil method getter dari class FamilyDoctor untuk objek familyDoctor
        System.out.println("FamilyDoctor : " + familyDoctor.getPanggilan()); // mencetak output dengan memanggil method getter dari class FamilyDoctor untuk objek familyDoctor

        // Membuat instance dari Hammam
        // konstruktor dipanggil untuk membuat objek baru dari kelas Hammam. Dalam hal ini, objek tersebut akan diinisialisasi dengan nilai true untuk atribut worksAtHospital.
        Hammam Hammam = new Hammam(true); // membuat objek dari class Hammam dengan nama hammam dan atribut worksAtHospital diinisialisasi dengan nilai true
        Hammam.obatiPasien(); // memanggil prosedur method bernama obatiPasien untuk objek Hammam
        Hammam.membuatSayatan(); // memanggil prosedur method bernama membuatSayatan untuk objek Hammam
    }
}
````

### Contoh 2

**Guru.java**
````
public class Guru 
{
    // deklarasi atribut bertipe data boolean bernama bekerjaDiSekolah dengan modifier Protected.
    protected boolean bekerjaDiSekolah;

    // constructor bernama guru dengan terdapat 1 parameter didalamnya dan menerima argumen. Constructor akan otomatis berjalan saat ada objek yang dibuat menggunakan class Guru
    public Guru(boolean bekerjaDiSekolahValue)
    {
        // atribut bekerjaDiSekolah akan diisi dengan nilai argumen yang diteruskan pada saat pembuatan objek dari class Guru
        // parameter pada constructor akan menampung nilai yang diteruskan bernama argumen dan disimpan dalam variabel parameter bernama bekerjaDiSekolahValue.
        // atribut bekerjaDiSekolah akan diisi dengan nilai yang ada pada variabel parameter bernama bekerjaDiSekolahValue.
        this.bekerjaDiSekolah = bekerjaDiSekolahValue;
    }

    // methodMengajar dalam bentuk prosedur
    public void methodMengajar()
    {
        System.out.println("Guru sedang mengajar...");
    }

    // method Setter yang bisa digunakan untuk mengatur nilai pada suatu atribut. method settr juga bisa digunakan untuk mengubah nilai yang sebelumnya sudah diatur oleh constructor pada saat pembuatan objek pertama kali
    public void Setter(boolean bekerjaDiSekolahValue)
    {
        // atribut bekerjaDiSekolah akan diisi dengan nilai yang ada pada variabel parameter bernama bekerjaDiSekolahValue.
        this.bekerjaDiSekolah = bekerjaDiSekolahValue;
    }

    // method getter untuk mengembalikan nilai.
    public boolean getter()
    {
        // nilai dari atribut bekerjaDiSekolah akan di returnkan.
        return this.bekerjaDiSekolah;
    }
}
````

**GuruBIndo.java**
````
// subclass bernama GuruBIndo yang diturunkan dari superclass bernama Guru
public class GuruBIndo extends Guru
{
    // constructor bernama guruBIndo dengan terdapat 1 parameter didalamnya dan menerima argumen. Constructor akan otomatis berjalan saat ada objek yang dibuat menggunakan class GuruBIndo
    public GuruBIndo(boolean bekerjaDiSekolahValue)
    {
        // memanggil konstruktor dari kelas induk (Guru) dan meneruskan nilai bekerjaDIsekolah yang diinputkan sebagai argumen pada saat membuat sebuah objek dari class GuruBIndo
        // atribut berkerjaDIsekolah dari class Guru diinisialisasi dengan nilai yang diteruskan melalui konstruktor GuruBIndo
        super(bekerjaDiSekolahValue);
    }

    // melakukan override terhadap methodMengajar dari class Guru
    // methodMegajar() dari kelas GuruBIndo menggantikan atau menimpa metode methodMengajar() dari kelas Guru.
    @Override
    public void methodMengajar()
    {
        System.out.println("Guru B Indo sedang mengajar");
    }

    // method milik guruBIndo
    public void methodGuruBIndo()
    {
        System.out.println("Materi yang diajarkan adalah tentang kalimat efektif");
    }
}
````

**GuruMTK.java**
````
// subclass bernama GuruMTK yang diturunkan dari superclass bernama Guru
public class GuruMTK extends Guru
{
    // constructor bernama guruMTK dengan terdapat 1 parameter didalamnya dan menerima argumen. Constructor akan otomatis berjalan saat ada objek yang dibuat menggunakan class GuruMTK
    public GuruMTK(boolean bekerjaDiSekolahValue)
    {
        // memanggil konstruktor dari kelas induk (Guru) dan meneruskan nilai bekerjaDIsekolah yang diinputkan sebagai argumen pada saat membuat sebuah objek dari class GuruMTK
        // atribut berkerjaDIsekolah dari class Guru diinisialisasi dengan nilai yang diteruskan melalui konstruktor GuruMTK
        super(bekerjaDiSekolahValue);
    }

    // melakukan override terhadap methodMengajar dari class Guru
    // methodMegajar() dari kelas GuruMTK menggantikan atau menimpa metode methodMengajar() dari kelas Guru.
    @Override
    public void methodMengajar()
    {
        System.out.println("Guru MTK sedang mengajar");
    }

    // method milik guruMTK
    public void methodGuruMTK()
    {
        System.out.println("Materi yang diajarkan adalah Aljabar");
    }
}
````

**WaliMurid.java**
````
// subclass bernama WaliMurid yang diturunkan dari superclass bernama Guru
public class WaliMurid extends Guru
{
    // deklarasi atribut bertipe data boolean bernama bekerjaDiSekolah dengan modifier Private
    private boolean parenting;

    // constructor bernama WaliMurid dengan terdapat 2 parameter didalamnya dan menerima argumen. Constructor akan otomatis berjalan saat ada objek yang dibuat menggunakan class WaliMurid
    public WaliMurid(boolean bekerjaDiSekolahValue, boolean parentingValue)
    {
        // memanggil konstruktor dari kelas induk (Guru) dan meneruskan nilai bekerjaDIsekolah yang diinputkan sebagai argumen pada saat membuat sebuah objek dari class WaliMurid
        // atribut berkerjaDIsekolah dari class Guru diinisialisasi dengan nilai yang diteruskan melalui konstruktor WaliMurid
        super(bekerjaDiSekolahValue);
        // atribut parenting akan diisi dengan nilai yang ada pada variabel parameter bernama parentingValue.
        this.parenting = parentingValue;
    }

    // method parenting
    public void methodParenting()
    {
        System.out.println("Guru memberikan hasil evaluasi setiap siswa kepada para wali murid yang bersangkutan");
    }

    // method getter untuk mengembalikan nilai.
    public boolean getterParenting()
    {
        // nilai dari atribut parenting akan di returnkan.
        return this.parenting;
    }
}
````

**Main.java**
````
public class Main 
{
    public static void main(String[] args)
    {
        // membuat objeck bernama guru dari kelas guru dan terdapat sebuah argumen bernilai false yang akan diteruskan dan menjadi sebuah nilai pada parameter bernama bekerjaDiSekolahValue pada class Guru di method constructornya
        Guru guru = new Guru(false);
        // memanggil method setter untuk objek bernama guru dan terdapat satu argumen didalamnya yang bernilai true yang akan diteruskan dan menjadi sebuah nilai pada parameter bernama bekerjaDiSekolahValue pada class Guru di method setter nya
        // nilai bekerjaDiSekolah yang sebelumnya diisi false akan diubah jadi true melalui method setter
        guru.Setter(true);
        // mencetak output dengan memanggil nilai yang direturnkan melalui method getter untuk objek guru
        System.out.println("Guru bekerja di sekolah : " + guru.getter());
        // memanggil methodMengajar untuk objek guru
        guru.methodMengajar();

        // membuat objeck bernama waliMurid1 dari kelas WaliMurid dan terdapat sebuah argumen bernilai false dan true yang akan diteruskan dan menjadi sebuah nilai pada parameter bernama bekerjaDiSekolahValue dan parentingValue pada class WaliMurid di method constructor nya
        WaliMurid waliMurid1 = new WaliMurid(false, true);
        // memanggil method setter untuk objek bernama waliMurid1 dan terdapat satu argumen didalamnya yang bernilai false yang akan diteruskan dan menjadi sebuah nilai pada parameter bernama bekerjaDiSekolahValue pada class WaliMurid di method setter nya
        // nilai bekerjaDiSekolah yang sebelumnya diisi false akan tetap false 
        waliMurid1.Setter(false);
        // mencetak output dengan memanggil nilai yang direturnkan melalui method getter untuk objek waliMurid1
        System.out.println(" Wali murid bekerja di Sekolah : " + waliMurid1.getter());
        // mencetak output dengan memanggil nilai yang direturnkan melalui method getterParenting untuk objek waliMurid1
        System.out.println("Parenting : " + waliMurid1.getterParenting());
        // memanggil methodMengajar untuk objek waliMurid1
        waliMurid1.methodParenting();

        System.out.println("\n");

        // membuat objeck bernama guruMTK1 dari kelas guruMTK dan terdapat sebuah argumen bernilai false yang akan diteruskan dan menjadi sebuah nilai pada parameter bernama bekerjaDiSekolahValue pada class GuruMTK di method constructornya
        GuruMTK guruMTK1 = new GuruMTK(false);
        // memanggil method setter untuk objek bernama guruMTK1 dan terdapat satu argumen didalamnya yang bernilai true yang akan diteruskan dan menjadi sebuah nilai pada parameter bernama bekerjaDiSekolahValue pada class Guru di method setter nya
        // method setter pada class guru sudah diturunkan kepada class GuruMTK, hai ini dikarenakan class GuruMTK adalah turunan dari class Guru
        // nilai bekerjaDiSekolah yang sebelumnya diisi false akan diubah jadi true melalui method setter
        guruMTK1.Setter(true);
        // mencetak output dengan memanggil nilai yang direturnkan melalui method getter untuk objek guruMTK1
        // method getter pada class guru sudah diturunkan kepada class GuruMTK, hai ini dikarenakan class GuruMTK adalah turunan dari class Guru
        System.out.println("Bekerja di sekolah : " + guruMTK1.getter());
        // mengambil methodMengajar yang sudah di override untuk objek guruMTK1
        guruMTK1.methodMengajar();
        // memanggil methodGuruMTK
        guruMTK1.methodGuruMTK();

        System.out.println("\n");

        // membuat objeck bernama guruBIndo1 dari kelas guruBIndo dan terdapat sebuah argumen bernilai true yang akan diteruskan dan menjadi sebuah nilai pada parameter bernama bekerjaDiSekolahValue pada class GuruBIndo di method constructornya
        GuruBIndo guruBIndo1 = new GuruBIndo(true);
        // memanggil method setter untuk objek bernama guru dan terdapat satu argumen didalamnya yang bernilai true yang akan diteruskan dan menjadi sebuah nilai pada parameter bernama bekerjaDiSekolahValue pada class Guru di method setter nya
        // method setter pada class guru sudah diturunkan kepada class GurBIndo, hai ini dikarenakan class GuruBIndo adalah turunan dari class Guru
        // nilai bekerjaDiSekolah yang sebelumnya diisi false akan diubah jadi true melalui method setter
        guruBIndo1.Setter(true);
        // mencetak output dengan memanggil nilai yang direturnkan melalui method getter untuk objek guruBIndo1
        // method getter pada class guru sudah diturunkan kepada class GurBIndo, hai ini dikarenakan class GuruBIndo adalah turunan dari class Guru
        System.out.println("Bekerja di Sekolah : " + guruBIndo1.getter());
        // mengambil methodMengajar yang sudah di override untuk objek guruBIndo1
        guruBIndo1.methodMengajar();
        // memanggil methodGuruBindo
        guruBIndo1.methodGuruBIndo();
    }
}
````

## Polymorphism
Polymorphism adalah fitur dalam pemrograman yang memungkinkan kita **menggunakan satu nama (nama method atau variabel) untuk beberapa hal yang berbeda**. Prinsip ini dimungkinkan untuk terjadi ketika kita punya banyak kelas yang berhubungan satu sama lain melalui prinsip inheritance. Dengan polymorphism, kita dapat melakukan satu tugas dengan banyak cara dan menggunakan suatu kelas dasar untuk mereferensikan objek yang dihasilkan dari kelas yang berbeda.

Sebenarnya pada sub bab sebelumnya kita telah menerapkan polymorphism pada program inheritance yang telah dibuat. Pada program inheritence tersebut kita telah menerapkan **polymorphism by method overriding**, sebagai contoh pada method `methodMengajar()` yang ada di class `Guru`, `GuruMTK`, dan `GuruBIndo`. Pada method tersebut perintah yang dilakukan adalah satu tugas yang sama, tapi ojek melakukan dengan cara yang berbeda. Jika berbicara mengenai polymorphism, maka fungsi overriding dan overloading tidak akan pernah bisa telepas dari hal tersebut. Pembahasan lebih lanjut mengenai overiding dan overloading akan dibahas di BAB selanjutnya. Pada sub bab kali ini akan difokuskan pembahasan mengenai **polymorphism by variable**, disini kita akan bermain dengan reference variable.

### Pembahasan Reference Variabel
**Referenc Variabel** adlaah variabel yang digunakan untuk menyimpan alamat memori dari suatu objek. Dalam konteks OOP ketika sebuah objek dibuat dari suatu class, reference variabel akan menunjuk ke objek tersebut. Contoh sebagai berikut :

`Human Manusia = new Human();`
Pada kode tersebut kita mendeklarasikan sebuah **Reference Variabel** dengan bernama Manusia dengan tipe Human. Kode tesebut akan menghubungkan reference variabel ke objek baru dengan tipe data yang sama.

Pada fungsi polymorphism, kita bisa mendeklarasikan reference variabel dengan tip yang berbeda dengan objek yang dibuat.

### Implementasi Polymorphism (Polimorphism by Variable)

**Contoh 1**

**ProgrammingLanguage.java**
````
// Superclass
public class ProgrammingLanguage 
{
    // deklarasi atribut
    public boolean isCompiled;
    public String paradigma;

    // constructor pertama, menginisialisasi atribut dengan nilai default
    public ProgrammingLanguage()
    {
        this.isCompiled = false; // atribut isCompiled diberi nilai awal false
        this.paradigma = null; // atribut paradigma diberi nilai awal null
    }

    // constructor kedua (overloading)
    public ProgrammingLanguage(boolean isCompiledParameter, String paradigmaParameter)
    {
        this.isCompiled = isCompiledParameter;
        this.paradigma = paradigmaParameter;
    }

    // method display
    public void display()
    {
        // program akan dijalankan jika atribut isCompiled bernilai false dan paradigma bernilai null
        if (isCompiled == false && paradigma == null)
        {
            // Jika menggunakan constructor, maka akan dipanggil
            System.out.println("Ini adalah bahasa pemrograman");
        }
        // kondisi selai if
        // jika tidak menggunakan default constructor, maka akan dipanggil
        else
        {
            
            // ini adalah operator ternary yang digunakan untuk mebuat kode yang lebih singkat dlm menentukan nilai dari atrbut 'type' berdasar dari kondisi isCompiled
            // isCompiled ? "compiled" : "interpreted"; adalah ekspresi ternary. Ini berarti, jika nilai dari isCompiled adalah true, maka ekspresi ini menghasilkan nilai "compiled". Jika isCompiled adalah false, maka ekspresi ini menghasilkan nilai "interpreted".
            String type = isCompiled ? "compiled" : "interpreted";
            System.out.println("Ini adalah " + type + " dan " + paradigma + " bahasa..."); // cetak output
        }
    }
}
````

**C.java**
````
// sub class dari class ProgrammingLanguage
public class C extends ProgrammingLanguage
{
    // inisialisasi atribut hasPointer dgn nilai true
    public boolean hasPointer = true;

    // constructor
    public C()
    {
        // pemanggilan constructor dari superclass
        // constructor otomatis dijalankan ketika membuat sebuah objek dari class C
        // terdapat 2 argumen yang akan diteruskan ke superclass
        super(true, "imperative");
    }

    // method display
    public void display()
    {
        System.out.println("Ini adalah bahasa pemrogaman C");
        super.display(); // memanggil method display dari superclass
    }
}
````
**Java.java**
````
// sub class dari class ProgrammingLanguage
public class Java extends ProgrammingLanguage
{
    // inisialisasi atribut hasJVM dgn nilai true
    public boolean hasJVM = true;

    // construcotr
    public Java()
    {
        // pemanggilan constructor dari superclass
        // constructor otomatis dijalankan ketika membuat sebuah objek dari class Java
        // terdapat 2 argumen yang akan diteruskan ke superclass
        super(true, "object-oriented");
    }

    // method display
    public void display()
    {
        System.out.println("Ini adalah pemrogaman bahasa java");
        super.display(); // memanggil method display dari superclass
    }
}
````
**Python.java**
````
// subclass
public class Python extends ProgrammingLanguage
{
    // inisialisasi atribut isLooselyTyped dgn nilai true
    public boolean isLooselyTyped = true;

    public Python()
    {
        // pemanggilan constructor dari superclass
        // constructor otomatis dijalankan ketika membuat sebuah objek dari class Java
        // terdapat 2 argumen yang akan diteruskan ke superclass
        super(false, "OOP");
    }

    // method display
    public void display()
    {
        System.out.println("Ini adalah bahasa pemrograman Python");
        super.display();// memanggil method display yg ada di superclass
    }
}
````

**Main.java**
````
// Main program
public class Main 
{
    public static void main(String[] args)
    {
        // membuat object baru dengan tipe yang sama dengan reference variable-nya
        ProgrammingLanguage bahasaPemrograman = new ProgrammingLanguage();
        bahasaPemrograman.display(); // memanggil method display yg ada di class ProgrammingLanguage untuk objek bahasaPemrograman

        System.out.println();

        // membuat object baru dengan tipe yang berbeda dengan reference variable-nya
        ProgrammingLanguage bahasaC = new C();
        bahasaC.display(); // memanggil method display yg ada di class C untuk objek bahasaC

        System.out.println();

        // membuat object baru dengan tipe yang berbeda dengan reference variable-nya
        ProgrammingLanguage bahasaJava = new Java();
        bahasaJava.display(); // memanggil method display yg ada di class Java untuk objek bahasaJava

        System.out.println();

        // membuat object baru dengan tipe yang berbeda dengan reference variable-nya
        ProgrammingLanguage bahasaPython = new Python();
        bahasaPython.display(); //memanggil method display yg ada di class Python untuk objek bahasaPython
    }
}
````

Pada program tersebut, kita sedang melakukan **downcasting**, yaitu sebuah **typecasting** tetapi dari superclass menjadi subclass sehingga kita dapat mengakses methodnya.

Namun, apa hubungannya dengan polymorphism?

Coba lihat ketika prosedur display dipanggil. Outputnya akan berbeda-beda walaupun reference variable-nya sama. Output yang berbeda tersebut disebabkan oleh perbedaan object yang diinstansiasikan melalui downcasting.

````
ProgrammingLanguage bahasaC = new C();

// akan memiliki implementasi method yang berbeda dengan

ProgrammingLanguage bahasaJava = new Java();
````

Di sini, kita telah melakukan 1 tugas **(display)**, namun dengan banyak cara. **Inilah polymorphism**.


**Contoh 2**

**Hewan.java**
````
public class Hewan 
{
    // deklarasi atribut
    public boolean perkembangbiakan;
    public String suara;

    // constructor 1, setting nilai default
    public Hewan()
    {
        this.perkembangbiakan = false;
        this.suara = null;
    }

    // constructor 2, overloading
    public Hewan(boolean perkembangbiakanParameter, String suaraParameter)
    {
        this.perkembangbiakan = perkembangbiakanParameter;
        this.suara = suaraParameter;
    }

    // method display
    public void display()
    {
        if (perkembangbiakan == false && suara == null)
        {
            System.out.println("Data hewan belum ditambahkan.");
        }
        else
        {
            // operator ternary
            String tipe = perkembangbiakan ? "Vivipar" : "Ovipar";
            System.out.println("Suara hewan tersebut adalah : " + suara + ", dan berkembangbiak dengan cara : " + tipe);
        }
    }
}
````

**Kambing.java**
````
public class Kambing extends Hewan
{
    public boolean kambing = true;

    public Kambing()
    {
        // mengirimkan argumen ke supeclass
        super(true, "mbeeeeeek !!!");
    }

    public void display()
    {
        System.out.println("Ini adalah Kambing");
        // memanggil method yg ada di superclass
        super.display();
    }
}
````
**Ayam.java**
````
public class Ayam extends Hewan
{
    public boolean ayam = true;

    public Ayam()
    {
        super(false, "Ptokk ptoook !!!");
    }

    public void display()
    {
        System.out.println("Ini adalah ayam");
        super.display();
    }
}
````
**Main.java**
````
public class Main 
{
    public static void main(String[] args)
    {
        Hewan hewan1 = new Hewan();
        hewan1.display();

        System.out.println();
        
        Hewan kambing1 = new Kambing();
        kambing1.display();

        System.out.println();

        Hewan ayam1 = new Ayam();
        ayam1.display();
    }
}
````

### Polymorphic List
Polymorphic List merujuk pada struktur data lis dimana elemennya dapat memiliki tipe yg berbeda beda atau dapat merujuk pada objek-objek dari class yg berbeda-beda dan memiliki inheritance. polymorphism memungkinkan penggunaan objek dari kelas yang berbeda, yang memiliki metode-metode dengan nama yang sama, dalam satu struktur data.

Sebagai contoh, kita memiliki kelas-kelas turunan seperti **Shape**, **Circle**, dan **Rectangle**, maka polymorphic list dapat berisi objek-objek dari ketiga kelas tersebut. Meskipun berbeda tipe, mereka dapat dimasukkan ke dalam list karena semuanya adalah turunan dari kelas Shape. Kemudian, kita dapat mengakses metode-metode yang didefinisikan dalam kelas Shape tanpa perlu tahu tipe spesifik dari setiap objek dalam list.

**Contoh 1, Main.java pada contoh 1**
````
// Main program
public class Main 
{
    public static void main(String[] args) 
    {
        // inisialisasi variabel untuk array dengan panjang = 4
        int arrLength = 4;

        // ProgrammingLanguage[]: deklarasi variabel dengan nama bahasaPemrograman yang merupakan sebuah array dari objek-objek yang bertipe ProgrammingLanguage
        // bahasaPemrograman : adalah sebuah array yang dapat menyimpan objek dari kelas ProgrammingLanguage atau kelas turunannya.
        // new ProgrammingLanguage[arrLength]:inisialisasi array dengan menggunakan kata kunci new, kita membuat sebuah array dari objek-objek kelas ProgrammingLanguage dengan panjang yang ditentukan oleh variabel arrLength
        ProgrammingLanguage [] bahasaPemrograman = new ProgrammingLanguage[arrLength];
        
        // indeks array ke 0
        bahasaPemrograman [0] = new ProgrammingLanguage();
        // indeks array ke 1
        bahasaPemrograman [1] = new C();
        // indeks array ke 2
        bahasaPemrograman [2] = new Java();
        // indeks array ke 3
        bahasaPemrograman [3] = new Python();

        // penggunaan polymorphism dalam loop
        for (int i = 0; i < arrLength; i ++)
        {
            // method display akan dipanggil dan digunakan untuk objek bahasaPemrograman ke-i
            bahasaPemrograman[i].display();
            System.out.println();
        }
    }
}
````

**Contoh 2, Main.java pada contoh 2**
````
public class Main 
{
    public static void main(String[] args)
    {
        // inisialisasi panjang array
        int array = 3;

        // inisialisasi array dengan nama hewan bertipe Hewan. Panjang dari array diisi dengan nilai dai variabel array yaitu 3
        Hewan hewan[] = new Hewan[array];

        hewan[0] = new Hewan();
        hewan[1] = new Kambing();
        hewan[2] = new Ayam();

        for (int i = 0; i < array; i++)
        {
            hewan[i].display();
            System.out.println();
        }
    }
}
````





