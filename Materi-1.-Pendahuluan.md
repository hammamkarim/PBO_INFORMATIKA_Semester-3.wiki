# Pendahuluan

## Pengenalan Pemrograman Berbasis Objek
Pemrograman berbasis objek adalah metode pemrograman yang berorientasi pada objek. Pemrograman berbasis objek memungkinkan untuk menyimpan beberapa jenis data dan fungsi secara bersamaan dalam satu variabel. Tidak seperti pemrograman prosedural yang hanya mengizinkan satu variabel mempunyai satu tipe data saja, dan struct yang mampu menyimpan beberapa jenis tipe data, namun tidak mampu dalam menyimpan fungsi.

### Class & Object
Class adalah template dari object, sedangkan object adalah hasil realisasi dari class tersebut.

**Cara membuat Class dan object**
````
// syntax pembuatan class : class NamaClass
class NamaClass // Deklarasi Class (Class harus ada di atas class utama)
{
    // atribut dan method
}

// class utama
public class Pengenalan
{
    public static void main(String[] args)
    {
        // deklarasi object : NamaClass namaObject = new NamaClass
        NamaClass namaObject = new NamaClass();
    }

}
````

````
class Hewan
{

}

public class Pengenalan2
{
    public static void main(String[] args)
    {
        Hewan Singa = new Hewan();
    }
}
````

### Atribut
Atribut merupakan nilai / data yang dimiliki oleh suatu class. Secara sederhana atribut adalah ciri ciri yang menggambarkan karakteristik dari objek.

**Contoh Program**
````
class NamaClass
{
    // deklarasi atribut
    int nomor;
    char huruf;
    String kalimat;
    float pecahan;
}

public class Atribut1
{
    public static void main(String[] args)
    {
        // deklarasi object
        NamaClass namaObject = new NamaClass();

        // Untuk memberikan nilai terhadap atribut : NamaObject.NamaAtribut = Nilai;
        namaObject.nomor = 1;
        namaObject.huruf = 'a';
        namaObject.kalimat = "ini nilai";
        namaObject.pecahan = 2.1f;
````

````
class Human
{
    int umur;
    char jenis_kelamin;
    String nama_lengkap;
}

public class Atribut2
{
    public static void main(String[] args)
    {
        Human Hammam =  new Human();

        Hammam.umur = 19;
        Hammam.jenis_kelamin = 'L';
        Hammam.nama_lengkap = "Hammam Jauharul Karim ";
    }
}
````

### Method
Method adalah perilaku dari object, atau fungsi dan apa yang bisa dilakukan oleh suatu class tertentu. Mudahnya method merupakan function atau procedur yang dituliskan/dimiliki oleh class.

****Contoh Penulisan Program Method****
````
class NomerClass
{
    int nomer1;
    int nomer2;

    // Penulisan method : TipeData NamaMethod (TipeData Parameter NamaParamete (Opsional)) {Statement}
    int TambahkanNomer() // Method dalam bentuk fungsi dan melakukan pengolahan data
    {
        return nomer1 + nomer2;
    }

    void TampilkanNomer() // Method dalam bentuk prosedur tanpa melakukan pengolahan data
    {
        System.out.printf("Nomer 1 = %d dan Nomer 2 = %d\n", nomer1, nomer2);
    }
}

public class Method1
{
    public static void main(String[] args)
    {
        // NomerClass diambil dari nama class yang ada di atas public class
        NomerClass MantanTerindah = new NomerClass();
        
        MantanTerindah.nomer1 = 1;
        MantanTerindah.nomer2 = 2;

        // variabel hasil akan menyimpan return value/nilai kembalian dari method
        int hasil = MantanTerindah.TambahkanNomer();
        System.out.printf("Hasil dari penjumlahan = %d\n", hasil);

        // Atau dapat langsung ditampilkan seperti ini :
        System.out.printf("Hasil dari penjumlahan = %d\n", MantanTerindah.TambahkanNomer());

        // Melakukan pemanggilan/pengunaan method :
        MantanTerindah.TampilkanNomer();
    }
}
````

````
class Penjumlahan
{
    int a;
    int b;
    int c;
    int d;

    int operasi()
    {
        return a + b;
    }

    int operasi2()
    {
        return c + d;
    }

    void tampilkan_nomer()
    {
        System.out.printf("\nNilai dari a = %d, b = %d, c = %d, d = %d", a, b, c, d);
    }
}

public class Method2
{
    public static void main(String[] args)
    {
        Penjumlahan operasi_pertama = new Penjumlahan();

        operasi_pertama.a = 1;
        operasi_pertama.b = 2;
        operasi_pertama.c = 3;
        operasi_pertama.d = 4;

        operasi_pertama.tampilkan_nomer();

        int hasil = operasi_pertama.operasi();
        System.out.printf("\n\nhasil dari a + b = %d\n", hasil);

        System.out.printf("hasil dari c + d = %d\n", operasi_pertama.operasi2());


    }
}
````

## Implementasi Program
Berikut merupakan contoh dari penulisan OOP dalam bahasa Java :

### Contoh 1
**Manusia.java**
````
class Manusia 
{
    String warna_rambut, warna_kulit, nama;
    int umur;

    int tampil_umur()
    {
        return umur;
    }

    void tampil_ciri()
    {
        System.out.println("Nama : " + nama);
        System.out.println("Warna Kulit : " + warna_kulit);
        System.out.println("Warna Kulit : " + warna_rambut);
        System.out.println("Umur : " + tampil_umur());
    }
}
````
**Main.java**
````
public class Main 
{
    public static void main(String[] args)
    {
        Manusia mantanTerindah = new Manusia();
        Manusia bismillahJodoh = new Manusia();

        mantanTerindah.nama = "Fakhri";
        mantanTerindah.warna_kulit = "Sawo Matang";
        mantanTerindah.warna_rambut = "Hitam";
        mantanTerindah.umur = 22;

        bismillahJodoh.nama = "Member JKT48";
        bismillahJodoh.warna_kulit = "Putih";
        bismillahJodoh.warna_rambut = "Coklat";
        bismillahJodoh.umur = 21;

        mantanTerindah.tampil_ciri();
        bismillahJodoh.tampil_ciri();
    }
}
````

### Contoh 2
**Human.java**
````
class Human
{
    String nama;
    int umur;
    char jenis_kelamin;
    String prodi;
    String NIM;

    String tampil_nama()
    {
        return nama;
    }

    void tampilkan_data()
    {
        System.out.println("Nama : " + tampil_nama());
        System.out.println("Umur : " + umur);
        System.out.println("Jenis Kelamin : " + jenis_kelamin);
        System.out.println("Prodi : " + prodi);
        System.out.println("NIM : " + NIM);
    }
}
````
**Main.java**
````
public class Main 
{
    public static void main(String[] args)
    {
        Human Hammam = new Human();

        Hammam.nama = "Hammam";
        Hammam.umur = 19;
        Hammam.jenis_kelamin = 'L';
        Hammam.prodi = "INFORMATIKA";
        Hammam.NIM = "1203222050";

        Human Agus = new Human();

        Agus.nama = "Agus";
        Agus.umur = 20;
        Agus.jenis_kelamin = 'L';
        Agus.prodi = "RPL";
        Agus.NIM = "123456";

        Hammam.tampilkan_data();
        Agus.tampilkan_data();
    }
}
````