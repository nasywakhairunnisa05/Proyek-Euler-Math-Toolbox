# EMT untuk Perhitungan Aljabar
Pada notebook ini Anda belajar menggunakan EMT untuk melakukan
berbagai perhitungan terkait dengan materi atau topik dalam Aljabar.
Kegiatan yang harus Anda lakukan adalah sebagai berikut:


* 
Membaca secara cermat dan teliti notebook ini;

* 
Menerjemahkan teks bahasa Inggris ke bahasa Indonesia;

* 
Mencoba contoh-contoh perhitungan (perintah EMT) dengan cara
* meng-ENTER setiap perintah EMT yang ada (pindahkan kursor ke baris
* perintah)

* 
Jika perlu Anda dapat memodifikasi perintah yang ada dan memberikan
* keterangan/penjelasan tambahan terkait hasilnya.

* 
Menyisipkan baris-baris perintah baru untuk mengerjakan soal-soal
* Aljabar dari file PDF yang saya berikan;

* 
Memberi catatan hasilnya.

* 
Jika perlu tuliskan soalnya pada teks notebook (menggunakan format
* LaTeX).

* 
Gunakan tampilan hasil semua perhitungan yang eksak atau simbolik
* dengan format LaTeX. (Seperti contoh-contoh pada notebook ini.)


## Contoh pertama



Menyederhanakan bentuk aljabar merupakan proses mengubah suatu
ekspresi aljabar menjadi bentuk yang lebih sederhana tanpa mengubah
nilai atau maknanya. Penyederhanaan dilakukan dengan menggunakan
sifat-sifat operasi aljabar, seperti perkalian, pembagian,
penjumlahan, pengurangan, dan aturan perpangkatan.


Salah satu aturan penting dalam penyederhanaan bentuk aljabar adalah
sifat-sifat bilangan berpangkat. Beberapa sifat yang digunakan antara
lain:


- Perkalian dengan basis yang sama:


* 
Pembagian dengan basis yang sama:
*   \frac{a^m}{a^n}=a^{m-n}, \quad a\neq 0

* 
Perpangkatan dari suatu perpangkatan:
*   (a^m)^n=a^{mn}

* 
Perpangkatan dengan pangkat nol:
*   a^0=1, \quad a\neq 0

* 
Perpangkatan dengan pangkat negatif:
*   a^{-n}=\frac{1}{a^n}, \quad a\neq 0
* Dalam melakukan penyederhanaan, koefisien atau bilangan pengali
* dihitung secara terpisah dari variabel. Sementara itu, pangkat
* variabel yang memiliki basis sama dapat dijumlahkan atau dikurangkan
* sesuai dengan aturan perpangkatan.


Dengan menggunakan aturan-aturan tersebut, bentuk aljabar yang rumit
dapat diubah menjadi bentuk yang lebih sederhana. Perhitungan simbolik
seperti ini dapat dilakukan menggunakan Euler Math Toolbox (EMT).


Menyederhanakan bentuk aljabar:


\>$&6\*x^(-3)\*y^5\*-7\*x^2\*y^(-9)


    

Menjabarkan:


\>$&showev('expand((6\*x^(-3)+y^5)\*(-7\*x^2-y^(-9))))


## The Command Line

Baris perintah merupakan tempat untuk memasukkan instruksi atau
operasi matematika yang akan dijalankan oleh EMT. Setiap perintah
dapat menghasilkan keluaran berupa angka, ekspresi, maupun bentuk
perhitungan lainnya. Penggunaan tanda koma dan titik koma menentukan
apakah hasil perhitungan akan ditampilkan atau tidak.


Baris perintah Euler terdiri dari satu atau beberapa perintah Euler
yang diakhiri dengan tanda titik koma (;) atau koma (,). Tanda titik
koma mencegah hasil ditampilkan. Koma setelah perintah terakhir boleh
dihilangkan.


Baris perintah berikut hanya akan menampilkan hasil ekspresi, bukan
hasil penugasan atau perintah format.


\>r:=2; h:=4; pi\*r^2\*h/3


    16.7551608191

Setiap perintah harus dipisahkan dengan spasi. Baris perintah berikut
akan menampilkan dua hasil perhitungan.


\>pi\*2\*r\*h, %+2\*pi\*r\*h // Ingat tanda % menyatakan hasil perhitungan terakhir sebelumnya


    50.2654824574
    100.530964915

Baris perintah dijalankan sesuai urutan ketika pengguna menekan Enter.
Dengan demikian, kamu akan mendapatkan nilai baru setiap kali
menjalankan baris kedua.


\>x := 1;

\>x := cos(x) // nilai cosinus (x dalam radian)


    0.540302305868

\>x := cos(x)


    0.857553215846

Jika dua baris dihubungkan dengan tanda “...”, kedua baris tersebut
akan selalu dijalankan secara bersamaan.


\>x := 1.5; ...  
\>   x := (x+2/x)/2, x := (x+2/x)/2, x := (x+2/x)/2, 


    1.41666666667
    1.41421568627
    1.41421356237

Cara ini juga merupakan metode yang baik untuk membagi perintah
panjang menjadi dua baris atau lebih. Kamu dapat menekan Ctrl+Return
untuk membagi satu baris menjadi dua pada posisi kursor saat ini, atau
Ctrl+Back untuk menggabungkan kembali baris-baris tersebut.


Untuk melipat semua baris ganda, tekan Ctrl+L. Setelah itu,
baris-baris berikutnya hanya akan terlihat jika salah satunya sedang
aktif. Untuk melipat satu kelompok baris ganda, awali baris pertama
dengan “%+ ”.


\>%+ x=4+5; ...  
\>    // Baris ini tidak akan terlihat setelah kursor berpindah dari baris tersebut


Baris yang diawali dengan %% tidak akan terlihat sama sekali.


    81

Euler mendukung perulangan dalam baris perintah, selama perulangan
tersebut dapat dimuat dalam satu baris atau beberapa baris. Dalam
program, tentu saja, batasan ini tidak berlaku. Untuk informasi lebih
lanjut, lihat bagian pengantar berikut.


\>x=1; for i=1 to 5; x := (x+2/x)/2, end; // menghitung akar 2


    1.5
    1.41666666667
    1.41421568627
    1.41421356237
    1.41421356237

Kamu dapat menggunakan beberapa baris. Pastikan baris perintah
diakhiri dengan tanda “...”.


\>x := 1.5; // komentar ditulis di sini sebelum tanda ...  
\>   repeat xnew:=(x+2/x)/2; until xnew~=x; ...  
\>      x := xnew; ...  
\>   end; ...  
\>   x,


    1.41421356237

Struktur kondisional juga dapat digunakan.


\>if E^pi\>pi^E; then "Thought so!", endif;


    Thought so!

Ketika menjalankan suatu perintah, kursor dapat berada di posisi mana
pun pada baris perintah. Kamu dapat kembali ke perintah sebelumnya
atau berpindah ke perintah berikutnya menggunakan tombol panah. Kamu
juga dapat mengeklik bagian komentar di atas perintah untuk menuju ke
perintah tersebut.


Ketika kursor digerakkan sepanjang baris, pasangan tanda kurung buka
dan tutup akan disorot. Perhatikan juga baris status. Setelah tanda
kurung buka pada fungsi sqrt(), baris status akan menampilkan teks
bantuan untuk fungsi tersebut. Jalankan perintah dengan menekan tombol
Enter.


\>sqrt(sin(10°)/cos(20°))


    0.429875017772

Untuk melihat bantuan dari perintah terakhir, buka jendela bantuan
dengan menekan F1. Di sana kamu dapat memasukkan teks yang ingin
dicari. Jika baris kosong, bantuan mengenai jendela bantuan akan
ditampilkan. Kamu dapat menekan Esc untuk menghapus isi baris atau
menutup jendela bantuan.


Kamu dapat mengeklik dua kali pada perintah apa pun untuk membuka
bantuan mengenai perintah tersebut. Cobalah mengeklik dua kali
perintah exp di bawah ini pada baris perintah.


\>exp(log(2.5))


    2.5

Kamu juga dapat menyalin dan menempel teks di Euler. Gunakan Ctrl+C
dan Ctrl+V untuk melakukannya. Untuk memilih teks, seret mouse atau
gunakan tombol Shift bersama tombol panah. Selain itu, kamu juga dapat
menyalin tanda kurung yang disorot.


## Basic Syntax

Sintaks dasar merupakan aturan penulisan perintah dalam EMT.


Penulisan sintaks yang benar diperlukan agar komputer dapat


memahami operasi matematika yang diberikan. Beberapa hal yang


perlu diperhatikan adalah penggunaan tanda operasi, kurung,


variabel, serta urutan pengerjaan operasi matematika.


Euler mengenali fungsi-fungsi matematika yang umum digunakan. Seperti
yang telah kamu lihat sebelumnya, fungsi trigonometri dapat
menggunakan satuan radian atau derajat. Untuk mengubah ke satuan
derajat, tambahkan simbol derajat (dengan tombol F7) pada nilai, atau
gunakan fungsi rad(x). Fungsi akar kuadrat disebut sqrt dalam Euler.
Tentu saja, penggunaan x^(1/2) juga diperbolehkan.


Untuk menetapkan variabel, gunakan tanda "=" atau ":=". Agar lebih
jelas, pengantar ini menggunakan bentuk yang terakhir. Spasi tidak
berpengaruh. Namun, spasi di antara perintah tetap diperlukan.


Beberapa perintah dalam satu baris dipisahkan dengan tanda "," atau
";". Tanda titik koma akan menyembunyikan hasil keluaran perintah.
Pada akhir baris perintah, tanda "," dianggap ada secara otomatis jika
tanda ";" tidak digunakan.


\>g:=9.81; t:=2.5; 1/2\*g\*t^2


    30.65625

EMT menggunakan sintaks pemrograman untuk menuliskan ekspresi. Untuk
memasukkan:


Kamu harus menggunakan tanda kurung yang tepat dan menggunakan tanda /
untuk pecahan. Perhatikan tanda kurung yang disorot sebagai bantuan.
Perlu diketahui bahwa konstanta Euler e ditulis sebagai E dalam EMT.


\>E^2\*(1/(3+4\*log(0.6))+1/7)


    8.77908249441

Untuk menghitung ekspresi yang rumit seperti:


Kamu perlu memasukkannya dalam bentuk satu baris perintah.


\>((1/7 + 1/8 + 2) / (1/3 + 1/2))^2 \* pi


    23.2671801626

Letakkan tanda kurung dengan tepat pada subekspresi yang harus
dihitung terlebih dahulu. EMT membantu dengan menyorot ekspresi yang
diakhiri oleh tanda kurung tutup. Kamu juga harus memasukkan nama "pi"
untuk menyatakan huruf Yunani pi.


Hasil perhitungan ini berupa bilangan titik mengambang (floating
point). Secara default, hasil ditampilkan dengan ketelitian sekitar 12
digit. Pada baris perintah berikutnya, kita juga akan mempelajari cara
menggunakan hasil perhitungan sebelumnya dalam baris yang sama.


\>1/3+1/7, fraction %


    0.47619047619
    10/21

Perintah Euler dapat berupa ekspresi atau perintah dasar. Ekspresi
terdiri dari operator dan fungsi. Jika diperlukan, ekspresi harus
menggunakan tanda kurung untuk memastikan urutan pengerjaan yang
benar. Jika ragu, menggunakan tanda kurung merupakan pilihan yang
baik. Perlu diketahui bahwa EMT menampilkan tanda kurung buka dan
tutup saat mengedit baris perintah.


\>(cos(pi/4)+1)^3\*(sin(pi/4)+1)^2


    14.4978445072

Operator numerik dalam Euler meliputi:


 + operator plus (unari)  
 - operator minus (unari)  
 *, /  
 . perkalian matriks  
 a^b perpangkatan untuk a positif atau b bilangan bulat  
 n! operator faktorial  

dan masih banyak lagi.


Berikut adalah beberapa fungsi yang mungkin kamu perlukan. Masih
banyak fungsi lainnya.


 sin,cos,tan,atan,asin,acos,rad,deg  
 log,exp,log10,sqrt,logbase  
 bin,logbin,logfac,mod,floor,ceil,round,abs,sign  
 conj,re,im,arg,conj,real,complex  
 beta,betai,gamma,complexgamma,ellrf,ellf,ellrd,elle  
 bitand,bitor,bitxor,bitnot  

Beberapa perintah memiliki nama alternatif (alias), misalnya ln untuk
log.


\>ln(E^2), arctan(tan(0.5))


    2
    0.5

\>sin(30°)


    0.5

Pastikan untuk menggunakan tanda kurung biasa setiap kali terdapat
keraguan mengenai urutan pengerjaan! Ekspresi berikut tidak sama
dengan (2^3)^4, yang merupakan urutan pengerjaan default untuk 2^3^4
dalam EMT (beberapa sistem numerik menggunakan urutan yang berbeda).


\>2^3^4, (2^3)^4, 2^(3^4)


    2.41785163923e+24
    4096
    2.41785163923e+24

## Bilangan Real

Bilangan real adalah bilangan yang dapat dinyatakan pada garis


bilangan, termasuk bilangan bulat, pecahan, dan desimal. Dalam EMT,
bilangan real disimpan menggunakan format floating point


dengan tingkat ketelitian tertentu. Oleh karena itu, hasil


perhitungan desimal terkadang memiliki sedikit perbedaan pembulatan.


Tipe data utama dalam Euler adalah bilangan real. Bilangan real
direpresentasikan dalam format IEEE dengan ketelitian sekitar 16 digit
desimal.


\>longest 1/3


         0.3333333333333333 

Representasi dual internal membutuhkan ruang sebesar 8 byte.


\>printdual(1/3)


    1.0101010101010101010101010101010101010101010101010101*2^-2

\>printhex(1/3)


    5.5555555555554*16^-1

## String

String merupakan kumpulan karakter yang digunakan untuk menyimpan


atau menampilkan teks. Dalam EMT, string ditulis menggunakan


tanda petik dua ("..."). String dapat digabungkan dengan string


lain maupun dengan angka yang secara otomatis diubah menjadi teks.


String dalam Euler didefinisikan menggunakan tanda petik dua ("...").


\>"Sebuah string dapat berisi berbagai jenis karakter atau teks."


    Sebuah string dapat berisi berbagai jenis karakter atau teks.

String dapat digabungkan menggunakan operator | atau +. Hal ini juga
berlaku untuk bilangan, yang akan diubah menjadi string ketika
digabungkan.


\>"Luas lingkaran dengan jari-jari " + 2 + " cm is " + pi\*4 + " cm^2."


    Luas lingkaran dengan jari-jari 2 cm is 12.5663706144 cm^2.

Fungsi print juga dapat mengubah bilangan menjadi string. Fungsi ini
dapat menerima jumlah digit dan jumlah angka di belakang koma (0 untuk
keluaran rapat), serta satuan secara opsional.


\>"Rasio Emas : " + print((1+sqrt(5))/2,5,0)


    Rasio Emas : 1.61803

Terdapat string khusus bernama none yang tidak menampilkan keluaran.
Nilai ini dikembalikan oleh beberapa fungsi ketika hasilnya tidak
diperlukan. (Nilai ini dikembalikan secara otomatis jika fungsi tidak
memiliki pernyataan return.)


\>none


Untuk mengubah string menjadi bilangan, cukup evaluasi string
tersebut. Cara ini juga berlaku untuk ekspresi (lihat contoh di
bawah).


\>"1234.5"()


    1234.5

Untuk mendefinisikan vektor string, gunakan notasi vektor [...].


\>v:=["affe","charlie","bravo"]


    affe
    charlie
    bravo

Vektor string kosong dinyatakan dengan [none]. Vektor string dapat
digabungkan.


\>w:=[none]; w|v|v


    affe
    charlie
    bravo
    affe
    charlie
    bravo

String dapat berisi karakter Unicode. Secara internal, string tersebut
menggunakan kode UTF-8. Untuk membuat string seperti itu, gunakan
u"..." dan salah satu entitas HTML.


String Unicode dapat digabungkan seperti string lainnya.


\>u"&alpha; = " + 45 + u"&deg;" // pdfLaTeX mungkin gagal menampilkan secara benar


    α = 45°

I


Dalam komentar, entitas seperti a, ß, dan sebagainya juga dapat
digunakan. Hal ini dapat menjadi alternatif cepat untuk LaTeX.
(Penjelasan lebih lanjut mengenai komentar terdapat di bagian bawah).


Terdapat beberapa fungsi untuk membuat atau menganalisis string
Unicode. Fungsi strtochar() dapat mengenali string Unicode dan
menerjemahkannya dengan benar.


\>v=strtochar(u"&Auml; adalah huruf Jerman")


    [196,  32,  97,  100,  97,  108,  97,  104,  32,  104,  117,  114,
    117,  102,  32,  74,  101,  114,  109,  97,  110]

Hasilnya berupa vektor bilangan Unicode. Fungsi kebalikannya adalah
chartoutf().


\>v[1]=strtochar(u"&Uuml;")[1]; chartoutf(v)


    Ü is a German letter

Fungsi utf() dapat mengubah string yang berisi entitas dalam suatu
variabel menjadi string Unicode.


\>s="Kita memiliki &alpha;=&beta;."; utf(s) // pdfLaTeX mungkin gagal menampilkan secara benar


    Kita memiliki Î±=Î².

Entitas numerik juga dapat digunakan.


\>u"&#196;hnliches"


    Ähnliches

## Boolean Values

Nilai Boolean merupakan tipe data yang hanya memiliki dua kemungkinan,


yaitu benar (true) dan salah (false). Dalam EMT, nilai benar


irepresentasikan dengan angka 1, sedangkan nilai salah dengan angka 0.


Nilai Boolean biasanya digunakan dalam operasi perbandingan dan


kondisi untuk menentukan apakah suatu pernyataan memenuhi syarat.


Nilai Boolean direpresentasikan dengan angka 1 = true (benar) atau 0 =
false (salah) dalam Euler. String (teks) juga dapat dibandingkan, sama
seperti angka.


\>2<1, "apel"<"pisang"


    0
    1

"and" adalah operator &amp;&amp; dan "or" adalah operator ||, seperti dalam
bahasa C. (Kata "and" dan "or" hanya dapat digunakan dalam kondisi
untuk "if".)


\>2<E && E<3


    1

Operator Boolean mengikuti aturan bahasa matriks.


\>(1:10)\>5, nonzeros(%)


    [0,  0,  0,  0,  0,  1,  1,  1,  1,  1]
    [6,  7,  8,  9,  10]

Kita dapat menggunakan fungsi nonzeros() untuk mengambil elemen
tertentu dari sebuah vektor. Dalam contoh ini, kita menggunakan
kondisi isprime(n).


\>N=2|3:2:99 // N berisi elemen 2 dan bilangan2 ganjil dari 3 s.d. 99


    [2,  3,  5,  7,  9,  11,  13,  15,  17,  19,  21,  23,  25,  27,  29,
    31,  33,  35,  37,  39,  41,  43,  45,  47,  49,  51,  53,  55,  57,
    59,  61,  63,  65,  67,  69,  71,  73,  75,  77,  79,  81,  83,  85,
    87,  89,  91,  93,  95,  97,  99]

\>N[nonzeros(isprime(N))] //pilih anggota2 N yang prima


    [2,  3,  5,  7,  11,  13,  17,  19,  23,  29,  31,  37,  41,  43,  47,
    53,  59,  61,  67,  71,  73,  79,  83,  89,  97]

## Format Keluaran

Format keluaran digunakan untuk mengatur bagaimana hasil perhitungan


ditampilkan pada layar. EMT menyediakan beberapa pilihan format,


seperti menampilkan angka dengan jumlah digit tertentu, menampilkan


lebih banyak angka di belakang koma, atau menampilkan hasil dalam


bentuk pecahan. Pengaturan format keluaran tidak mengubah nilai


asli yang disimpan dalam perhitungan.


Format keluaran standar EMT menampilkan 12 digit. Untuk memastikan
bahwa kita melihat format standar tersebut, kita mengatur ulang
formatnya.


\>defformat; pi


    3.14159265359

Secara internal, EMT menggunakan standar IEEE untuk bilangan double
dengan sekitar 16 digit desimal. Untuk melihat jumlah digit secara
lengkap, gunakan perintah "longestformat", atau gunakan operator
"longest" untuk menampilkan hasil dalam format terpanjang.


\>longest pi


          3.141592653589793 

Berikut adalah representasi heksadesimal internal dari sebuah bilangan
double.


\>printhex(pi)


    3.243F6A8885A30*16^0

Format keluaran dapat diubah secara permanen menggunakan perintah
format.


\>format(12,5); 1/3, pi, sin(1)


        0.33333 
        3.14159 
        0.84147 

Format default-nya adalah format(12).


\>format(12); 1/3


    0.333333333333

Fungsi seperti "shortestformat", "shortformat", dan "longformat"
bekerja untuk vektor dengan cara berikut.


\>shortestformat; random(3,8)


      0.66    0.2   0.89   0.28   0.53   0.31   0.44    0.3 
      0.28   0.88   0.27    0.7   0.22   0.45   0.31   0.91 
      0.19   0.46  0.095    0.6   0.43   0.73   0.47   0.32 

Format default untuk nilai skalar adalah format(12). Namun, format ini
dapat diubah.


\>setscalarformat(5); pi


    3.1416

Fungsi longestformat juga mengatur format bilangan skalar.


\>longestformat; pi


    3.141592653589793

Sebagai referensi, berikut daftar format keluaran yang paling penting:


 shortestformat shortformat longformat, longestformat  
 format(length,digits) goodformat(length)  
 fracformat(length)  
 defformat  

Ketelitian internal EMT adalah sekitar 16 digit desimal, sesuai dengan
standar IEEE. Angka disimpan dalam format internal tersebut.


Namun, format keluaran EMT dapat diatur secara fleksibel.


\>longestformat; pi,


    3.141592653589793

\>format(10,5); pi


      3.14159 

Format default adalah defformat().


\>defformat; // default


Terdapat operator singkat yang hanya menampilkan satu nilai. Operator
longest akan menampilkan semua digit valid dari suatu bilangan.


\>longest pi^2/2


          4.934802200544679 

Terdapat juga operator singkat untuk menampilkan hasil dalam bentuk
pecahan. Kita telah menggunakannya sebelumnya.


\>fraction 1+1/2+1/3+1/4


    25/12

Karena format internal menggunakan sistem biner untuk menyimpan angka,
nilai 0,1 tidak dapat direpresentasikan secara tepat. Kesalahan
tersebut sedikit terakumulasi, seperti yang dapat dilihat pada
perhitungan berikut.


\>longest 0.1+0.1+0.1+0.1+0.1+0.1+0.1+0.1+0.1+0.1-1


     -1.110223024625157e-16 

Namun, dengan format default longformat, kesalahan ini tidak akan
terlihat. Untuk kemudahan, hasil bilangan yang sangat kecil
ditampilkan sebagai 0.


\>0.1+0.1+0.1+0.1+0.1+0.1+0.1+0.1+0.1+0.1-1


    0

# Expressions

Ekspresi merupakan bentuk matematika yang terdiri dari angka,


variabel, operator, dan fungsi. Dalam EMT, ekspresi dapat disimpan


menggunakan string atau nama variabel, kemudian dievaluasi untuk


memperoleh hasil perhitungan. Ekspresi juga dapat menggunakan


variabel global sebagai bagian dari proses evaluasinya.


String atau nama dapat digunakan untuk menyimpan ekspresi matematika
yang dapat dievaluasi oleh EMT. Untuk melakukannya, gunakan tanda
kurung setelah ekspresi tersebut. Jika kamu ingin menggunakan sebuah
string sebagai ekspresi, gunakan konvensi penamaan seperti "fx",
"fxy", dan sebagainya. Expressions memiliki prioritas lebih tinggi
daripada functions.


Variabel global dapat digunakan dalam proses evaluasi.


\>r:=2; fx:="pi\*r^2"; longest fx()


          12.56637061435917 

Parameter diberikan kepada x, y, dan z secara berurutan. Parameter
tambahan dapat ditambahkan menggunakan parameter yang diberi nilai.


\>fx:="a\*sin(x)^2"; fx(5,a=-1)


    -0.919535764538

Perlu diperhatikan bahwa expression akan selalu menggunakan variabel
global, meskipun terdapat variabel di dalam sebuah function dengan
nama yang sama. (Jika tidak demikian, evaluasi expression di dalam
function dapat menghasilkan sesuatu yang sangat membingungkan bagi
pengguna yang memanggil function tersebut.)


\>at:=4; function f(expr,x,at) := expr(x); ...  
\>   f("at\*x^2",3,5) // computes 4\*3^2 not 5\*3^2


    36

Jika kamu ingin menggunakan nilai "at" yang berbeda dari nilai
globalnya, kamu perlu menambahkan "at=value".


\>at:=4; function f(expr,x,a) := expr(x,at=a); ...  
\>   f("at\*x^2",3,5)


    45

Sebagai informasi, perlu diketahui bahwa call collections (yang
dibahas di bagian lain) dapat berisi expressions. Jadi, contoh di atas
dapat dibuat sebagai berikut.


\>at:=4; function f(expr,x) := expr(x); ...  
\>   f({{"at\*x^2",at=5}},3)


    45

Expressions dalam x sering digunakan seperti functions.


Perlu diperhatikan bahwa mendefinisikan sebuah function dengan nama
yang sama seperti global symbolic expression akan menghapus variabel
tersebut untuk menghindari kebingungan antara symbolic expressions dan
functions.


\>f &= 5\*x;

\>function f(x) := 6\*x;

\>f(2)


    12

Berdasarkan konvensi, symbolic atau numerical expressions sebaiknya
diberi nama fx, fxy, dan sebagainya. Pola penamaan ini tidak boleh
digunakan untuk functions.


\>fx &= diff(x^x,x); $&fx


Bentuk khusus dari sebuah expression memungkinkan variabel apa pun
digunakan sebagai parameter tanpa nama dalam evaluasi expression
tersebut, tidak hanya "x", "y", dan sebagainya. Untuk melakukannya,
awali expression dengan "@(variables) ...".


\>"@(a,b) a^2+b^2", %(4,5)


    @(a,b) a^2+b^2
    41

Hal ini memungkinkan kita memanipulasi expressions dalam variabel lain
untuk functions EMT yang membutuhkan expression dalam "x".


Cara paling sederhana untuk mendefinisikan sebuah function adalah
dengan menyimpan rumusnya dalam symbolic atau numerical expression.
Jika variabel utamanya adalah x, expression tersebut dapat dievaluasi
seperti sebuah function.


Seperti yang dapat kamu lihat pada contoh berikut, variabel global
dapat digunakan selama proses evaluasi.


\>fx &= x^3-a\*x;  ...  
\>   a=1.2; fx(0.5)


    -0.475

Semua variabel lain dalam expression dapat ditentukan saat evaluasi
menggunakan parameter yang diberi nilai.


\>fx(0.5,a=1.1)


    -0.425

Sebuah expression tidak harus berbentuk symbolic. Hal ini diperlukan
jika expression tersebut berisi functions yang hanya dikenal dalam
numerical kernel, bukan dalam Maxima.


# Symbolic Mathematics

Matematika simbolik merupakan metode perhitungan matematika yang


enggunakan simbol, variabel, dan bentuk aljabar tanpa harus


langsung mengganti variabel dengan nilai angka tertentu.


Dalam EMT, perhitungan simbolik dilakukan dengan bantuan Maxima.


Metode ini dapat digunakan untuk menyederhanakan ekspresi,


melakukan turunan, integral, faktorisasi, dan menyelesaikan


persamaan secara simbolik.


EMT melakukan perhitungan matematika simbolik dengan bantuan Maxima.
Untuk lebih jelasnya, mulailah dengan tutorial berikut atau lihat
dokumentasi referensi Maxima. Pengguna yang sudah ahli dalam Maxima
perlu memperhatikan bahwa terdapat perbedaan sintaks antara sintaks
asli Maxima dan sintaks bawaan untuk ekspresi simbolik di EMT.


Matematika simbolik terintegrasi secara langsung ke dalam Euler
menggunakan tanda &amp;. Setiap ekspresi yang diawali dengan &amp; merupakan
ekspresi simbolik. Ekspresi tersebut dievaluasi dan ditampilkan oleh
Maxima.


Pertama-tama, Maxima memiliki aritmetika "tak terbatas" yang dapat
menangani bilangan yang sangat besar.


\>$&44!


Dengan cara ini, kamu dapat menghitung hasil bilangan besar secara
eksak. Mari kita hitung:


\>$& 44!/(34!\*10!) // nilai C(44,10)


    

Tentu saja, Maxima memiliki fungsi yang lebih efisien untuk melakukan
hal ini (begitu juga dengan bagian numerik EMT).


\>$binomial(44,10) //menghitung C(44,10) menggunakan fungsi binomial()


Untuk mempelajari lebih lanjut tentang fungsi tertentu, klik dua kali
pada fungsi tersebut. Sebagai contoh, cobalah klik dua kali pada
"&amp;binomial" di baris perintah sebelumnya. Hal ini akan membuka
dokumentasi Maxima yang disediakan oleh para pengembang program
tersebut.


Kamu akan mengetahui bahwa perintah berikut juga dapat digunakan.


\>$binomial(x,3) // C(x,3)


Jika kamu ingin mengganti x dengan nilai tertentu, gunakan perintah
"with".


\>$&binomial(x,3) with x=10 // substitusi x=10 ke C(x,3)


Dengan cara tersebut, kamu dapat menggunakan penyelesaian dari suatu
persamaan ke dalam persamaan lainnya.


Ekspresi simbolik ditampilkan oleh Maxima dalam bentuk 2D. Hal ini
disebabkan oleh adanya tanda simbolik khusus di dalam string.


Seperti yang telah kamu lihat pada contoh sebelumnya dan contoh
berikutnya, jika LaTeX sudah terpasang, kamu dapat menampilkan
ekspresi simbolik menggunakan LaTeX. Jika tidak, perintah berikut akan
menampilkan pesan kesalahan.


Untuk menampilkan ekspresi simbolik menggunakan LaTeX, gunakan $ di
depan &amp; (atau kamu dapat menghilangkan &amp;) sebelum perintah. Jangan
jalankan perintah Maxima dengan $ jika LaTeX belum terpasang.


\>$(3+x)/(x^2+1)


Ekspresi simbolik diproses oleh Euler. Jika kamu membutuhkan sintaks
yang kompleks dalam satu ekspresi, kamu dapat mengapit ekspresi
tersebut dengan tanda kutip "...". Penggunaan lebih dari satu ekspresi
sederhana memang memungkinkan, tetapi sangat tidak disarankan.


\>&"v := 5; v^2"


    
                                      25
    

Sebagai pelengkap, perlu diketahui bahwa ekspresi simbolik dapat
digunakan dalam program, tetapi harus diapit dengan tanda kutip.
Selain itu, akan jauh lebih efisien jika Maxima dipanggil pada saat
kompilasi apabila memungkinkan.


\>$&expand((1+x)^4), $&factor(diff(%,x)) // diff: turunan, factor: faktor


Sekali lagi, % merujuk pada hasil sebelumnya.


Untuk mempermudah, kita menyimpan hasilnya ke dalam variabel simbolik.
Variabel simbolik didefinisikan menggunakan &amp;=.


\>fx &= (x+1)/(x^4+1); $&fx


Ekspresi simbolik dapat digunakan di dalam ekspresi simbolik lainnya.


\>$&factor(diff(fx,x))


Kamu juga dapat memasukkan perintah Maxima secara langsung. Awali
baris perintah dengan "::". Sintaks Maxima akan disesuaikan dengan
sintaks EMT (disebut "compatibility mode" atau mode kompatibilitas).


\>&factor(20!)


    
                             2432902008176640000
    

\>::: factor(10!)


    
                                   8  4  2
                                  2  3  5  7
    

\>:: factor(20!)


    
                            18  8  4  2
                           2   3  5  7  11 13 17 19
    

Jika kamu sudah ahli dalam Maxima, kamu mungkin ingin menggunakan
sintaks asli Maxima. Kamu dapat melakukannya dengan menggunakan ":::".


\>::: av:g$ av^2;


    
                                       2
                                      g
    

\>fx &= x^3\*exp(x), $fx


    
                                     3  x
                                    x  E
    

Variabel seperti ini dapat digunakan dalam ekspresi simbolik lainnya.
Perhatikan bahwa pada perintah berikut, bagian kanan dari &amp;=
dievaluasi terlebih dahulu sebelum dilakukan pemberian nilai kepada
Fx.


\>&(fx with x=5), $%, &float(%)


    
                                         5
                                    125 E
    
    
                              18551.64488782208
    

\>fx(5)


    18551.6448878

Untuk mengevaluasi suatu ekspresi dengan nilai variabel tertentu, kamu
dapat menggunakan operator "with".


Baris perintah berikut juga menunjukkan bahwa Maxima dapat
mengevaluasi suatu ekspresi secara numerik menggunakan float().


\>&(fx with x=10)-(fx with x=5), &float(%)


    
                                    10        5
                              1000 E   - 125 E
    
    
                             2.20079141499189e+7
    

\>$factor(diff(fx,x,2))


Untuk mendapatkan kode LaTeX dari suatu ekspresi, kamu dapat
menggunakan perintah tex.


\>tex(fx)


    x^3\,e^{x}

Ekspresi simbolik dapat dievaluasi seperti halnya ekspresi numerik.


\>fx(0.5)


    0.206090158838

Pada ekspresi simbolik, cara tersebut tidak dapat digunakan karena
Maxima tidak mendukungnya. Sebagai gantinya, gunakan sintaks "with"
(bentuk yang lebih sederhana dari perintah at(...) milik Maxima).


\>$&fx with x=1/2


Pemberian nilai juga dapat dilakukan secara simbolik.


\>$&fx with x=1+t


Perintah solve digunakan untuk menyelesaikan ekspresi simbolik
terhadap suatu variabel di Maxima. Hasilnya berupa vektor yang berisi
penyelesaian.


\>$&solve(x^2+x=4,x)


Bandingkan dengan perintah numerik "solve" di Euler, yang membutuhkan
nilai awal dan secara opsional dapat menggunakan nilai target.


\>solve("x^2+x",1,y=4)


    1.56155281281

Nilai numerik dari penyelesaian simbolik dapat dihitung dengan
mengevaluasi hasil simboliknya. Euler akan membaca pemberian nilai
seperti x= dan sebagainya. Jika kamu tidak membutuhkan hasil numerik
untuk perhitungan selanjutnya, kamu juga dapat meminta Maxima untuk
mencari nilai numeriknya.


\>sol &= solve(x^2+2\*x=4,x); $&sol, sol(), $&float(sol)


    [-3.23607,  1.23607]

To get a specific symbolic solution, one can use "with" and an index.


\>$&solve(x^2+x=1,x), x2 &= x with %[2]; $&x2


Untuk mendapatkan penyelesaian simbolik tertentu, kamu dapat
menggunakan "with" dan sebuah indeks.


\>sol &= solve([x+y=3,x^2+y^2=5],[x,y]); $&sol, $&x\*y with sol[1]


Ekspresi simbolik dapat memiliki flags (penanda) yang menunjukkan
perlakuan khusus di Maxima. Beberapa flags juga dapat digunakan
sebagai perintah, sedangkan yang lainnya tidak. Flags ditambahkan
menggunakan tanda "|" (bentuk yang lebih sederhana dari
"ev(...,flags)").


\>$& diff((x^3-1)/(x+1),x) //turunan bentuk pecahan

\>$& diff((x^3-1)/(x+1),x) | ratsimp //menyederhanakan pecahan

\>$&factor(%)


# Functions

Fungsi merupakan suatu aturan yang menghubungkan nilai masukan


dengan nilai keluaran. Dalam EMT, fungsi dapat dibuat sendiri


menggunakan perintah function. Fungsi dapat berisi operasi


matematika sederhana maupun beberapa perintah sekaligus.


Dengan menggunakan fungsi, suatu perhitungan dapat digunakan


kembali tanpa harus menuliskan rumus yang sama berulang kali.


Di EMT, fungsi merupakan program yang didefinisikan menggunakan
perintah "function". Fungsi dapat berupa fungsi satu baris atau fungsi
beberapa baris.


Fungsi satu baris dapat berupa fungsi numerik atau simbolik. Fungsi
numerik satu baris didefinisikan menggunakan :=.


\>function f(x) := x\*sqrt(x^2+1)


Sebagai gambaran, berikut ditampilkan semua kemungkinan definisi untuk
fungsi satu baris. Sebuah fungsi dapat dievaluasi seperti fungsi
bawaan Euler lainnya.


\>f(2)


    4.472135955

Fungsi ini juga dapat digunakan untuk vektor, mengikuti bahasa matriks
Euler, karena ekspresi yang digunakan dalam fungsi tersebut telah
mendukung operasi vektor.


\>f(0:0.1:1)


    [0,  0.100499,  0.203961,  0.313209,  0.430813,  0.559017,  0.699714,
    0.854459,  1.0245,  1.21083,  1.41421]

Fungsi dapat digambarkan dalam bentuk grafik. Sebagai pengganti
ekspresi, kita hanya perlu memberikan nama fungsinya.


Berbeda dengan ekspresi simbolik atau numerik, nama fungsi harus
diberikan dalam bentuk string.


\>solve("f",1,y=1)


    0.786151377757

Secara default, jika kamu perlu menimpa fungsi bawaan, kamu harus
menambahkan kata kunci "overwrite". Menimpa fungsi bawaan berisiko dan
dapat menimbulkan masalah pada fungsi lain yang bergantung padanya.


Kamu tetap dapat memanggil fungsi bawaan dengan menggunakan format
"_...", jika fungsi tersebut merupakan fungsi yang terdapat di inti
Euler.


\>function overwrite sin (x) := \_sin(x°) // redine sine in degrees

\>sin(45)


    0.707106781187

Sebaiknya kita menghapus pendefinisian ulang fungsi sin ini.


\>forget sin; sin(pi/4)


    0.707106781187

## Default Parameters

Fungsi numerik dapat memiliki parameter default.


\>function f(x,a=1) := a\*x^2


Jika parameter ini tidak dicantumkan, nilai default akan digunakan.


\>f(4)


    16

Memberikan nilai pada parameter tersebut akan menggantikan nilai
default.


\>f(4,5)


    80

Parameter yang diberi nilai secara langsung juga dapat menggantikan
nilai default. Cara ini digunakan oleh banyak fungsi Euler seperti
plot2d dan plot3d.


\>f(4,a=1)


    16

Jika suatu variabel bukan merupakan parameter, variabel tersebut harus
bersifat global. Fungsi satu baris dapat mengakses variabel global.


\>function f(x) := a\*x^2

\>a=6; f(2)


    24

Namun, parameter yang diberi nilai secara langsung akan menggantikan
nilai global.


Jika argumen tidak terdapat dalam daftar parameter yang telah
ditentukan sebelumnya, argumen tersebut harus dideklarasikan
menggunakan :=!


\>f(2,a:=5)


    20

Fungsi simbolik didefinisikan menggunakan &amp;=. Fungsi ini didefinisikan
di Euler dan Maxima, serta dapat digunakan di kedua lingkungan
tersebut. Ekspresi yang digunakan untuk mendefinisikan fungsi akan
diproses melalui Maxima sebelum fungsi tersebut didefinisikan.


\>function g(x) &= x^3-x\*exp(-x); $&g(x)


Fungsi simbolik dapat digunakan dalam ekspresi simbolik.


\>$&diff(g(x),x), $&% with x=4/3


Fungsi tersebut juga dapat digunakan dalam ekspresi numerik. Tentu
saja, hal ini hanya dapat dilakukan jika EMT dapat memahami semua hal
yang terdapat di dalam fungsi tersebut.


\>g(5+g(1))


    178.635099908

Fungsi tersebut dapat digunakan untuk mendefinisikan fungsi atau
ekspresi simbolik lainnya.


\>function G(x) &= factor(integrate(g(x),x)); $&G(c) // integrate: mengintegralkan


\>solve(&g(x),0.5)


    0.703467422498

Perintah berikut juga dapat digunakan karena Euler menggunakan
ekspresi simbolik dalam fungsi g jika tidak menemukan variabel
simbolik g, tetapi menemukan fungsi simbolik g.


\>solve(&g,0.5)


    0.703467422498

\>function P(x,n) &= (2\*x-1)^n; $&P(x,n)

\>function Q(x,n) &= (x+2)^n; $&Q(x,n)

\>$&P(x,4), $&expand(%)

\>P(3,4)


    625

\>$&P(x,4)+ Q(x,3), $&expand(%)

\>$&P(x,4)-Q(x,3), $&expand(%), $&factor(%)

\>$&P(x,4)\*Q(x,3), $&expand(%), $&factor(%)

\>$&P(x,4)/Q(x,1), $&expand(%), $&factor(%)

\>function f(x) &= x^3-x; $&f(x)


Dengan &amp;=, fungsi tersebut bersifat simbolik dan dapat digunakan dalam
ekspresi simbolik lainnya.


\>$&integrate(f(x),x)


Dengan :=, fungsi tersebut bersifat numerik. Contoh yang baik adalah
integral tentu seperti:


yang tidak dapat dievaluasi secara simbolik.


Jika kita mendefinisikan ulang fungsi menggunakan kata kunci "map",
fungsi tersebut dapat digunakan untuk vektor x. Secara internal,
fungsi akan dipanggil untuk setiap nilai x satu kali, kemudian
hasilnya disimpan dalam sebuah vektor.


\>function map f(x) := integrate("x^x",1,x)

\>f(0:0.5:2)


    [-0.783431,  -0.410816,  0,  0.676863,  2.05045]

Fungsi dapat memiliki nilai default untuk parameternya.


\>function mylog (x,base=10) := ln(x)/ln(base);


Sekarang fungsi tersebut dapat dipanggil dengan atau tanpa parameter
"base".


\>mylog(100), mylog(2^6.7,2)


    2
    6.7

Selain itu, kita juga dapat menggunakan parameter yang diberi nilai
secara langsung.


\>mylog(E^2,base=E)


    2

Sering kali, kita ingin menggunakan fungsi untuk vektor pada suatu
bagian dan untuk elemen individual pada bagian lainnya. Hal ini dapat
dilakukan dengan menggunakan parameter vektor.


\>function f([a,b]) &= a^2+b^2-a\*b+b; $&f(a,b), $&f(x,y)


Fungsi simbolik seperti ini dapat digunakan untuk variabel simbolik.


Namun, fungsi tersebut juga dapat digunakan untuk vektor numerik.


\>v=[3,4]; f(v)


    17

Terdapat juga fungsi yang sepenuhnya bersifat simbolik dan tidak dapat
digunakan secara numerik.


\>function lapl(expr,x,y) &&= diff(expr,x,2)+diff(expr,y,2)//turunan parsial kedua


    
                     diff(expr, y, 2) + diff(expr, x, 2)
    

\>$&realpart((x+I\*y)^4), $&lapl(%,x,y)


Namun, tentu saja, fungsi tersebut dapat digunakan dalam ekspresi
simbolik atau dalam pendefinisian fungsi simbolik.


\>function f(x,y) &= factor(lapl((x+y^2)^5,x,y)); $&f(x,y)


To summarize


* 
&amp;= mendefinisikan fungsi simbolik,

* 
:= mendefinisikan fungsi numerik,

* 
&amp;&amp;= mendefinisikan fungsi yang sepenuhnya bersifat simbolik.


# Solving Expressions

Ekspresi dapat diselesaikan secara numerik maupun simbolik.


Untuk menyelesaikan ekspresi sederhana dengan satu variabel, kita
dapat menggunakan fungsi solve(). Fungsi ini membutuhkan nilai awal
untuk memulai pencarian. Secara internal, solve() menggunakan metode
secant.


\>solve("x^2-2",1)


    1.41421356237

Cara ini juga berlaku untuk ekspresi simbolik. Perhatikan fungsi
berikut.


\>$&solve(x^2=2,x)

\>$&solve(x^2-2,x)

\>$&solve(a\*x^2+b\*x+c=0,x)

\>$&solve([a\*x+b\*y=c,d\*x+e\*y=f],[x,y])


\>px &= 4\*x^8+x^7-x^4-x; $&px


Sekarang kita mencari titik ketika polinomial bernilai 2. Pada
solve(), nilai target bawaan y=0 dapat diubah dengan menggunakan
variabel yang diberi nilai secara langsung.


Kita menggunakan y=2 dan memeriksanya dengan mengevaluasi polinomial
pada hasil sebelumnya.


\>solve(px,1,y=2), px(%)


    0.966715594851
    2

Menyelesaikan ekspresi simbolik dalam bentuk simbolik akan
menghasilkan daftar penyelesaian. Kita menggunakan pemecah simbolik
solve() yang disediakan oleh Maxima.


\>sol &= solve(x^2-x-1,x); $&sol


Cara termudah untuk mendapatkan nilai numerik adalah dengan
mengevaluasi penyelesaian tersebut secara numerik seperti sebuah
ekspresi.


\>longest sol()


        -0.6180339887498949       1.618033988749895 

Untuk menggunakan penyelesaian tersebut secara simbolik dalam ekspresi
lain, cara termudah adalah menggunakan "with".


\>$&x^2 with sol[1], $&expand(x^2-x-1 with sol[2])


Menyelesaikan sistem persamaan secara simbolik dapat dilakukan dengan
menggunakan vektor yang berisi persamaan-persamaan dan pemecah
simbolik solve(). Hasilnya berupa daftar yang berisi beberapa daftar
persamaan.


\>$&solve([x+y=2,x^3+2\*y+x=4],[x,y])


Fungsi f() dapat mengakses variabel global. Namun, sering kali kita
ingin menggunakan parameter lokal.


dengan a=3.


\>function f(x,a) := x^a-a^x;


Salah satu cara untuk memberikan parameter tambahan kepada f() adalah
dengan menggunakan daftar yang berisi nama fungsi dan parameternya
(cara lainnya adalah menggunakan parameter yang dipisahkan dengan
titik koma).


\>solve({{"f",3}},2,y=0.1)


    2.54116291558

Cara ini juga dapat digunakan pada ekspresi. Namun, dalam hal
tersebut, elemen daftar harus diberi nama. (Penjelasan lebih lanjut
mengenai daftar terdapat dalam tutorial tentang sintaks EMT).


\>solve({{"x^a-a^x",a=3}},2,y=0.1)


    2.54116291558

# Menyelesaikan Pertidaksamaan

Untuk menyelesaikan pertidaksamaan, EMT tidak akan dapat melakukannya,
melainkan dengan bantuan Maxima, artinya secara eksak (simbolik).
Perintah Maxima yang digunakan adalah fourier_elim(), yang harus
dipanggil dengan perintah "load(fourier_elim)" terlebih dahulu.


\>&load(fourier\_elim)


    
            C:/Program Files/Euler x64/maxima/share/maxima/5.35.1/share/f\
    ourier_elim/fourier_elim.lisp
    

\>$&fourier\_elim([x^2 - 1\>0],[x]) // x^2-1 \> 0

\>$&fourier\_elim([x^2 - 1<0],[x]) // x^2-1 < 0

\>$&fourier\_elim([x^2 - 1 # 0],[x]) // x^-1 <\> 0

\>$&fourier\_elim([x # 6],[x])

\>$&fourier\_elim([x < 1, x \> 1],[x]) // tidak memiliki penyelesaian

\>$&fourier\_elim([minf < x, x < inf],[x]) // solusinya R

\>$&fourier\_elim([x^3 - 1 \> 0],[x])

\>$&fourier\_elim([cos(x) < 1/2],[x]) // ??? gagal


\>$&fourier\_elim([y-x < 5, x - y < 7, 10 < y],[x,y]) // sistem pertidaksamaan

\>$&fourier\_elim([y-x < 5, x - y < 7, 10 < y],[y,x])

\>$&fourier\_elim((x + y < 5) and (x - y \>8),[x,y])

\>$&fourier\_elim(((x + y < 5) and x < 1) or  (x - y \>8),[x,y])

\>&fourier\_elim([max(x,y) \> 6, x # 8, abs(y-1) \> 12],[x,y])


    
            [6 &lt; x, x &lt; 8, y &lt; - 11] or [8 &lt; x, y &lt; - 11]
     or [x &lt; 8, 13 &lt; y] or [x = y, 13 &lt; y] or [8 &lt; x, x &lt; y, 13 &lt; y]
     or [y &lt; x, 13 &lt; y]
    

\>$&fourier\_elim([(x+6)/(x-9) <= 6],[x])


# The Matrix Language

Dokumentasi inti EMT memuat pembahasan terperinci mengenai bahasa
matriks Euler.


Vektor dan matriks dimasukkan menggunakan tanda kurung siku. Elemen
dipisahkan dengan tanda koma, sedangkan baris dipisahkan dengan tanda
titik koma.


\>A=[1,2;3,4]


                1             2 
                3             4 

Perkalian matriks dinyatakan menggunakan tanda titik.


\>b=[3;4]


                3 
                4 

\>b' // transpose b


    [3,  4]

\>inv(A) //inverse A


               -2             1 
              1.5          -0.5 

\>A.b //perkalian matriks


               11 
               25 

\>A.inv(A)


                1             0 
                0             1 

Hal utama dari bahasa matriks adalah bahwa semua fungsi dan operator
bekerja pada setiap elemen secara terpisah.


\>A.A


                7            10 
               15            22 

\>A^2 //perpangkatan elemen2 A


                1             4 
                9            16 

\>A.A.A


               37            54 
               81           118 

\>power(A,3) //perpangkatan matriks


               37            54 
               81           118 

\>A/A //pembagian elemen-elemen matriks yang seletak


                1             1 
                1             1 

\>A/b //pembagian elemen2 A oleh elemen2 b kolom demi kolom (karena b vektor kolom)


         0.333333      0.666667 
             0.75             1 

\>A\\b // hasilkali invers A dan b, A^(-1)b 


               -2 
              2.5 

\>inv(A).b


               -2 
              2.5 

\>A\\A   //A^(-1)A


                1             0 
                0             1 

\>inv(A).A


                1             0 
                0             1 

\>A\*A //perkalin elemen-elemen matriks seletak


                1             4 
                9            16 

Ini bukan perkalian matriks, melainkan perkalian elemen demi elemen.
Hal yang sama juga berlaku untuk vektor.


\>b^2 // perpangkatan elemen-elemen matriks/vektor


                9 
               16 

Jika salah satu operand merupakan vektor atau skalar, operand tersebut
akan diperluas secara alami.


\>2\*A


                2             4 
                6             8 

Sebagai contoh, jika operand merupakan vektor kolom, elemen-elemennya
diterapkan pada semua baris matriks A.


\>[1,2]\*A


                1             4 
                3             8 

Jika operand merupakan vektor baris, elemen-elemennya diterapkan pada
semua kolom matriks A.


\>A\*[2,3]


                2             6 
                6            12 

Perkalian ini dapat dibayangkan seolah-olah vektor baris v digandakan
sehingga membentuk matriks dengan ukuran yang sama seperti A.


\>dup([1,2],2) // dup: menduplikasi/menggandakan vektor [1,2] sebanyak 2 kali (baris)


                1             2 
                1             2 

\>A\*dup([1,2],2) 


                1             4 
                3             8 

Hal ini juga berlaku untuk dua vektor, ketika salah satunya merupakan
vektor baris dan yang lainnya merupakan vektor kolom. Kita menghitung
i*j untuk i dan j dari 1 sampai 5. Caranya adalah dengan mengalikan
1:5 dengan transposenya. Bahasa matriks Euler secara otomatis
menghasilkan sebuah tabel nilai.


\>(1:5)\*(1:5)' // hasilkali elemen-elemen vektor baris dan vektor kolom


                1             2             3             4             5 
                2             4             6             8            10 
                3             6             9            12            15 
                4             8            12            16            20 
                5            10            15            20            25 

Sekali lagi, ingat bahwa ini bukan perkalian matriks!


\>(1:5).(1:5)' // hasilkali vektor baris dan vektor kolom


    55

\>sum((1:5)\*(1:5)) // sama hasilnya


    55

Bahkan operator seperti &lt; atau == juga bekerja dengan cara yang sama.


\>(1:10)<6 // menguji elemen-elemen yang kurang dari 6


    [1,  1,  1,  1,  1,  0,  0,  0,  0,  0]

Sebagai contoh, kita dapat menghitung banyaknya elemen yang memenuhi
kondisi tertentu menggunakan fungsi sum().


\>sum((1:10)<6) // banyak elemen yang kurang dari 6


    5

Euler memiliki operator perbandingan, seperti ==, yang digunakan untuk
memeriksa kesamaan.


Hasilnya berupa vektor yang berisi angka 0 dan 1, dengan angka 1
menyatakan kondisi benar (true).


\>t=(1:10)^2; t==25 //menguji elemen2 t yang sama dengan 25 (hanya ada 1)


    [0,  0,  0,  0,  1,  0,  0,  0,  0,  0]

Dari vektor tersebut, fungsi nonzeros memilih elemen-elemen yang tidak
bernilai nol.


Dalam kasus ini, kita mendapatkan indeks dari semua elemen yang lebih
besar dari 50.


\>nonzeros(t\>50) //indeks elemen2 t yang lebih besar daripada 50


    [8,  9,  10]

Tentu saja, kita dapat menggunakan vektor indeks ini untuk mendapatkan
nilai elemen yang bersesuaian di dalam t.


\>t[nonzeros(t\>50)] //elemen2 t yang lebih besar daripada 50


    [64,  81,  100]

Sebagai contoh, mari kita cari semua bilangan kuadrat dari angka 1
sampai 1000 yang memiliki sisa 5 ketika dibagi 11 dan sisa 3 ketika
dibagi 13.


\>t=1:1000; nonzeros(mod(t^2,11)==5 && mod(t^2,13)==3)


    [4,  48,  95,  139,  147,  191,  238,  282,  290,  334,  381,  425,
    433,  477,  524,  568,  576,  620,  667,  711,  719,  763,  810,  854,
    862,  906,  953,  997]

EMT tidak sepenuhnya efektif untuk perhitungan bilangan bulat. Di
dalam prosesnya, EMT menggunakan bilangan pecahan dengan presisi ganda
(double precision floating point). Namun, EMT tetap sering kali sangat
berguna.


Kita dapat memeriksa apakah suatu bilangan merupakan bilangan prima.
Mari kita cari tahu berapa banyak bilangan kuadrat yang ditambah 1
menghasilkan bilangan prima.


\>t=1:1000; length(nonzeros(isprime(t^2+1)))


    112

Fungsi nonzeros() hanya bekerja untuk vektor. Sedangkan untuk matriks,
terdapat fungsi mnonzeros().


\>seed(2); A=random(3,4)


         0.765761      0.401188      0.406347      0.267829 
          0.13673      0.390567      0.495975      0.952814 
         0.548138      0.006085      0.444255      0.539246 

Fungsi tersebut menghasilkan indeks dari elemen-elemen yang tidak
bernilai nol.


\>k=mnonzeros(A<0.4) //indeks elemen2 A yang kurang dari 0,4


                1             4 
                2             1 
                2             2 
                3             2 

Indeks-indeks ini dapat digunakan untuk mengubah elemen-elemen matriks
menjadi suatu nilai tertentu.


\>mset(A,k,0) //mengganti elemen2 suatu matriks pada indeks tertentu


         0.765761      0.401188      0.406347             0 
                0             0      0.495975      0.952814 
         0.548138             0      0.444255      0.539246 

Fungsi mset() juga dapat mengubah elemen-elemen pada indeks tertentu
menggunakan nilai dari matriks lain.


\>mset(A,k,-random(size(A)))


         0.765761      0.401188      0.406347     -0.126917 
        -0.122404     -0.691673      0.495975      0.952814 
         0.548138     -0.483902      0.444255      0.539246 

Selain itu, kita juga dapat mengambil elemen-elemen tersebut ke dalam
sebuah vektor.


\>mget(A,k)


    [0.267829,  0.13673,  0.390567,  0.006085]

Fungsi lain yang berguna adalah extrema, yang menghasilkan nilai
minimum dan maksimum pada setiap baris matriks beserta posisi
masing-masing nilai tersebut.


\>ex=extrema(A)


         0.267829             4      0.765761             1 
          0.13673             1      0.952814             4 
         0.006085             2      0.548138             1 

Kita dapat menggunakan fungsi ini untuk mengambil nilai maksimum pada
setiap baris.


\>ex[,3]'


    [0.765761,  0.952814,  0.548138]

Tentu saja, hasil tersebut sama dengan menggunakan fungsi max().


\>max(A)'


    [0.765761,  0.952814,  0.548138]

Namun, dengan mget(), kita dapat mengambil indeks-indeks tersebut dan
menggunakannya untuk mengambil elemen pada posisi yang sama dari
matriks lain.


\>j=(1:rows(A))'|ex[,4], mget(-A,j)


                1             1 
                2             4 
                3             1 
    [-0.765761,  -0.952814,  -0.548138]

# Other Matrix Functions (Building Matrix)

Untuk membentuk sebuah matriks, kita dapat menumpuk satu matriks di
atas matriks lainnya. Jika keduanya tidak memiliki jumlah kolom yang
sama, matriks yang lebih pendek akan dilengkapi dengan angka 0.


\>v=1:3; v\_v


                1             2             3 
                1             2             3 

Demikian pula, kita dapat menggabungkan sebuah matriks dengan matriks
lainnya secara berdampingan jika keduanya memiliki jumlah baris yang
sama.


\>A=random(3,4); A|v'


         0.032444     0.0534171      0.595713      0.564454             1 
          0.83916      0.175552      0.396988       0.83514             2 
        0.0257573      0.658585      0.629832      0.770895             3 

Jika keduanya tidak memiliki jumlah baris yang sama, matriks yang
lebih pendek akan dilengkapi dengan angka 0.


Ada pengecualian untuk aturan ini. Jika sebuah bilangan real
digabungkan dengan matriks, bilangan tersebut akan digunakan sebagai
satu kolom yang seluruh elemennya berisi bilangan real tersebut.


\>A|1


         0.032444     0.0534171      0.595713      0.564454             1 
          0.83916      0.175552      0.396988       0.83514             1 
        0.0257573      0.658585      0.629832      0.770895             1 

Kita dapat membuat sebuah matriks dari vektor baris dan vektor kolom.


\>[v;v]


                1             2             3 
                1             2             3 

\>[v',v']


                1             1 
                2             2 
                3             3 

Tujuan utama dari hal ini adalah untuk menerapkan sekumpulan ekspresi
pada vektor kolom.


\>"[x,x^2]"(v')


                1             1 
                2             4 
                3             9 

Untuk mengetahui ukuran matriks A, kita dapat menggunakan
fungsi-fungsi berikut.


\>C=zeros(2,4); rows(C), cols(C), size(C), length(C)


    2
    4
    [2,  4]
    4

Untuk vektor, kita dapat menggunakan fungsi length().


\>length(2:10)


    9

Ada banyak fungsi lainnya yang dapat digunakan untuk menghasilkan
matriks.


\>ones(2,2)


                1             1 
                1             1 

Fungsi ini juga dapat digunakan dengan satu parameter. Untuk
mendapatkan vektor yang berisi angka selain 1, gunakan perintah
berikut.


\>ones(5)\*6


    [6,  6,  6,  6,  6]

Matriks yang berisi bilangan acak juga dapat dibuat menggunakan fungsi
random (distribusi seragam) atau normal (distribusi Gauss).


\>random(2,2)


          0.66566      0.831835 
            0.977      0.544258 

Berikut adalah fungsi berguna lainnya yang dapat menyusun ulang
elemen-elemen suatu matriks ke dalam bentuk matriks yang lain.


\>redim(1:9,3,3) // menyusun elemen2 1, 2, 3, ..., 9 ke bentuk matriks 3x3


                1             2             3 
                4             5             6 
                7             8             9 

Dengan fungsi berikut, kita dapat menggunakan fungsi dup untuk membuat
fungsi rep() yang mengulang sebuah vektor sebanyak n kali.


\>function rep(v,n) := redim(dup(v,n),1,n\*cols(v))


Mari kita coba.


\>rep(1:3,5)


    [1,  2,  3,  1,  2,  3,  1,  2,  3,  1,  2,  3,  1,  2,  3]

Fungsi multdup() menggandakan setiap elemen dalam sebuah vektor.


\>multdup(1:3,5), multdup(1:3,[2,3,2])


    [1,  1,  1,  1,  1,  2,  2,  2,  2,  2,  3,  3,  3,  3,  3]
    [1,  1,  2,  2,  2,  3,  3]

Fungsi flipx() dan flipy() membalik urutan baris atau kolom pada suatu
matriks. Dengan kata lain, fungsi flipx() membalik secara horizontal.


\>flipx(1:5) //membalik elemen2 vektor baris


    [5,  4,  3,  2,  1]

Untuk melakukan rotasi, Euler menyediakan fungsi rotleft() dan
rotright().


\>rotleft(1:5) // memutar elemen2 vektor baris


    [2,  3,  4,  5,  1]

Salah satu fungsi khusus adalah drop(v,i), yang menghapus
elemen-elemen dari vektor v berdasarkan indeks yang terdapat dalam i.


\>drop(10:20,3)


    [10,  11,  13,  14,  15,  16,  17,  18,  19,  20]

Perhatikan bahwa vektor i pada drop(v,i) mengacu pada indeks elemen
dalam v, bukan pada nilai elemennya. Jika ingin menghapus elemen
tertentu, kita harus mencari elemen tersebut terlebih dahulu. Fungsi
indexof(v,x) dapat digunakan untuk menemukan elemen x dalam vektor v
yang sudah diurutkan.


\>v=primes(50), i=indexof(v,10:20), drop(v,i)


    [2,  3,  5,  7,  11,  13,  17,  19,  23,  29,  31,  37,  41,  43,  47]
    [0,  5,  0,  6,  0,  0,  0,  7,  0,  8,  0]
    [2,  3,  5,  7,  23,  29,  31,  37,  41,  43,  47]

Seperti yang dapat dilihat, tidak masalah jika indeks yang dimasukkan
berada di luar jangkauan (seperti 0), memiliki indeks yang sama lebih
dari satu kali, atau tidak tersusun secara berurutan.


\>drop(1:10,shuffle([0,0,5,5,7,12,12]))


    [1,  2,  3,  4,  6,  8,  9,  10]

Ada beberapa fungsi khusus untuk mengatur elemen diagonal atau
menghasilkan matriks diagonal.


Kita mulai dengan matriks identitas.


\>A=id(5) // matriks identitas 5x5


                1             0             0             0             0 
                0             1             0             0             0 
                0             0             1             0             0 
                0             0             0             1             0 
                0             0             0             0             1 

Kemudian, kita mengatur diagonal bawah (diagonal ke-1) menjadi nilai 1
sampai 4.


\>setdiag(A,-1,1:4) //mengganti diagonal di bawah diagonal utama


                1             0             0             0             0 
                1             1             0             0             0 
                0             2             1             0             0 
                0             0             3             1             0 
                0             0             0             4             1 

Perhatikan bahwa kita tidak mengubah matriks A. Kita mendapatkan
matriks baru sebagai hasil dari fungsi setdiag().


Berikut adalah fungsi yang menghasilkan matriks tridiagonal, yaitu
matriks yang memiliki elemen tidak nol pada diagonal utama dan dua
diagonal di sekitarnya.


\>function tridiag (n,a,b,c) := setdiag(setdiag(b\*id(n),1,c),-1,a); ...  
\>   tridiag(5,1,2,3)


                2             3             0             0             0 
                1             2             3             0             0 
                0             1             2             3             0 
                0             0             1             2             3 
                0             0             0             1             2 

Diagonal dari suatu matriks juga dapat diambil dari matriks tersebut.
Untuk menunjukkan hal ini, kita menyusun ulang vektor 1:9 menjadi
matriks berukuran 3×3.


\>A=redim(1:9,3,3)


                1             2             3 
                4             5             6 
                7             8             9 

Sekarang kita dapat mengambil elemen-elemen diagonalnya.


\>d=getdiag(A,0)


    [1,  5,  9]

Sebagai contoh, kita dapat membagi matriks dengan elemen-elemen
diagonalnya. Bahasa matriks secara otomatis mengatur agar vektor kolom
d diterapkan pada matriks baris demi baris.


\>fraction A/d'


            1         2         3 
          4/5         1       6/5 
          7/9       8/9         1 

# Vectorization

Hampir semua fungsi dalam Euler juga dapat digunakan untuk masukan
berupa matriks dan vektor, selama penggunaannya sesuai.


Sebagai contoh, fungsi sqrt() menghitung akar kuadrat dari setiap
elemen dalam vektor atau matriks.


\>sqrt(1:3)


    [1,  1.41421,  1.73205]

Dengan demikian, kita dapat dengan mudah membuat tabel nilai. Cara ini
merupakan salah satu metode untuk menggambarkan suatu fungsi dalam
bentuk grafik (cara lainnya menggunakan sebuah ekspresi).


\>x=1:0.01:5; y=log(x)/x^2; // terlalu panjang untuk ditampikan


Dengan menggunakan cara ini dan operator titik dua a:delta:b, kita
dapat dengan mudah menghasilkan vektor yang berisi nilai-nilai suatu
fungsi.


Pada contoh berikut, kita membuat vektor nilai t[i] dengan jarak antar
elemen sebesar 0,1, mulai dari -1 sampai 1. Kemudian, kita
menghasilkan vektor yang berisi nilai-nilai dari fungsi berikut:


\>t=-1:0.1:1; s=t^3-t


    [0,  0.171,  0.288,  0.357,  0.384,  0.375,  0.336,  0.273,  0.192,
    0.099,  0,  -0.099,  -0.192,  -0.273,  -0.336,  -0.375,  -0.384,
    -0.357,  -0.288,  -0.171,  0]

EMT menerapkan operator pada skalar, vektor, dan matriks dengan cara
yang sesuai dengan bentuk masing-masing.


Sebagai contoh, perkalian antara vektor kolom dan vektor baris akan
menghasilkan sebuah matriks jika menggunakan operator yang sesuai.
Pada contoh berikut, v' merupakan hasil transpose dari vektor, yaitu
vektor kolom.


\>shortest (1:5)\*(1:5)'


         1      2      3      4      5 
         2      4      6      8     10 
         3      6      9     12     15 
         4      8     12     16     20 
         5     10     15     20     25 

Perhatikan bahwa operasi ini sangat berbeda dari perkalian matriks.
Dalam EMT, perkalian matriks dinyatakan dengan tanda titik (.).


\>(1:5).(1:5)'


    55

Secara default, vektor baris ditampilkan dalam format yang ringkas.


\>[1,2,3,4]


    [1,  2,  3,  4]

Untuk matriks, operator khusus . menyatakan perkalian matriks,
sedangkan A' menyatakan operasi transpose. Matriks berukuran 1×1 dapat
digunakan seperti bilangan real biasa.


\>v:=[1,2]; v.v', %^2


    5
    25

Untuk melakukan transpose pada suatu matriks, kita menggunakan tanda
apostrof (').


\>v=1:4; v'


                1 
                2 
                3 
                4 

Dengan demikian, kita dapat menghitung hasil perkalian matriks A
dengan vektor b.


\>A=[1,2,3,4;5,6,7,8]; A.v'


               30 
               70 

Perhatikan bahwa v tetap merupakan vektor baris. Oleh karena itu,
hasil v'.v berbeda dengan hasil v.v'.


\>v'.v


                1             2             3             4 
                2             4             6             8 
                3             6             9            12 
                4             8            12            16 

v.v' menghitung kuadrat norma dari vektor baris v. Hasilnya berupa
matriks berukuran 1×1 yang dapat digunakan seperti bilangan real.


\>v.v'


    30

Selain itu, terdapat fungsi norm() beserta berbagai fungsi lainnya
dalam aljabar linear.


\>norm(v)^2


    30

Operator dan fungsi mengikuti aturan bahasa matriks Euler.


Berikut adalah ringkasan aturan-aturannya.


* 
Fungsi yang diterapkan pada vektor atau matriks akan diterapkan pada
* setiap elemennya.


* 
Operator yang bekerja pada dua matriks dengan ukuran yang sama akan
* diterapkan pada setiap pasangan elemen yang bersesuaian.


* 
Jika kedua matriks memiliki ukuran yang berbeda, keduanya akan
* diperluas dengan cara yang sesuai sehingga memiliki ukuran yang sama.


Sebagai contoh, perkalian skalar dengan vektor akan mengalikan nilai
skalar tersebut dengan setiap elemen vektor. Sementara itu, perkalian
matriks dengan vektor menggunakan operator *, bukan ., akan memperluas
vektor hingga memiliki ukuran yang sama dengan matriks melalui
penggandaan elemen.


Berikut adalah contoh sederhana penggunaan operator ^.


\>[1,2,3]^2


    [1,  4,  9]

Berikut adalah contoh yang lebih rumit. Perkalian antara vektor baris
dan vektor kolom akan memperluas keduanya melalui penggandaan elemen.


\>v:=[1,2,3]; v\*v'


                1             2             3 
                2             4             6 
                3             6             9 

Perhatikan bahwa perkalian skalar menggunakan perkalian matriks, bukan
operator *!


\>v.v'


    14

Ada banyak fungsi yang dapat digunakan untuk matriks. Berikut adalah
daftar singkat beberapa di antaranya. Untuk mendapatkan informasi
lebih lanjut mengenai perintah-perintah tersebut, kamu dapat melihat
dokumentasinya.


  sum,prod computes the sum and products of the rows  
  cumsum,cumprod does the same cumulatively  
  computes the extremal values of each row  
  extrema returns a vector with the extremal information  
  diag(A,i) returns the i-th diagonal  
  setdiag(A,i,v) sets the i-th diagonal  
  id(n) the identity matrix  
  det(A) the determinant  
  charpoly(A) the characteristic polynomial  
  eigenvalues(A) the eigenvalues  

\>v\*v, sum(v\*v), cumsum(v\*v)


    [1,  4,  9]
    14
    [1,  5,  14]

Operator : menghasilkan vektor baris dengan jarak antar elemen yang
sama dan dapat menggunakan ukuran langkah tertentu.


\>1:4, 1:2:10


    [1,  2,  3,  4]
    [1,  3,  5,  7,  9]

Untuk menggabungkan matriks dan vektor, terdapat operator | dan _.


\>[1,2,3]|[4,5], [1,2,3]\_1


    [1,  2,  3,  4,  5]
                1             2             3 
                1             1             1 

Elemen-elemen suatu matriks dapat diakses menggunakan bentuk A[i,j].


\>A:=[1,2,3;4,5,6;7,8,9]; A[2,3]


    6

Untuk vektor baris atau vektor kolom, v[i] menunjukkan elemen ke-i
dari vektor tersebut. Sementara itu, untuk matriks, bentuk ini
menghasilkan seluruh baris ke-i dari matriks.


\>v:=[2,4,6,8]; v[3], A[3]


    6
    [7,  8,  9]

Indeks juga dapat berupa vektor baris yang berisi beberapa indeks.
Tanda : menunjukkan seluruh indeks.


\>v[1:2], A[:,2]


    [2,  4]
                2 
                5 
                8 

Bentuk singkat dari tanda : adalah dengan mengosongkan bagian indeks
sepenuhnya.


\>A[,2:3]


                2             3 
                5             6 
                8             9 

Untuk keperluan vektorisasi, elemen-elemen matriks dapat diakses
seolah-olah elemen tersebut merupakan sebuah vektor.


\>A{4}


    4

Suatu matriks juga dapat diubah menjadi bentuk satu dimensi
menggunakan fungsi redim(). Proses ini juga tersedia melalui fungsi
flatten().


\>redim(A,1,prod(size(A))), flatten(A)


    [1,  2,  3,  4,  5,  6,  7,  8,  9]
    [1,  2,  3,  4,  5,  6,  7,  8,  9]

Untuk menggunakan matriks sebagai tabel, mari kita kembalikan format
ke pengaturan awal, kemudian menghitung tabel nilai sinus dan kosinus.
Perhatikan bahwa secara default, sudut dinyatakan dalam satuan radian.


\>defformat; w=0°:45°:360°; w=w'; deg(w)


                0 
               45 
               90 
              135 
              180 
              225 
              270 
              315 
              360 

Sekarang kita menambahkan beberapa kolom ke dalam sebuah matriks.


\>M = deg(w)|w|cos(w)|sin(w)


                0             0             1             0 
               45      0.785398      0.707107      0.707107 
               90        1.5708             0             1 
              135       2.35619     -0.707107      0.707107 
              180       3.14159            -1             0 
              225       3.92699     -0.707107     -0.707107 
              270       4.71239             0            -1 
              315       5.49779      0.707107     -0.707107 
              360       6.28319             1             0 

Dengan menggunakan bahasa matriks, kita dapat menghasilkan beberapa
tabel dari berbagai fungsi sekaligus.


Pada contoh berikut, kita menghitung t[j]^i untuk nilai i mulai dari 1
sampai n. Hasilnya adalah sebuah matriks yang setiap barisnya berisi
nilai t^i untuk satu nilai i. Dengan kata lain, matriks tersebut
memiliki elemen-elemen: a_{i,j} = t_j^i, \quad 1 \le j \le 101, \quad
1 \le i \le n


Fungsi yang tidak dapat menerima masukan berupa vektor perlu dibuat
menjadi fungsi yang tervectorisasi (vectorized). Hal ini dapat
dilakukan dengan menggunakan kata kunci map pada definisi fungsi.
Dengan demikian, fungsi tersebut akan dihitung untuk setiap elemen
dari parameter vektor.


Integrasi numerik menggunakan integrate() hanya dapat bekerja dengan
batas interval berupa skalar. Oleh karena itu, kita perlu membuat
fungsi tersebut menjadi tervectorisasi.


\>function map f(x) := integrate("x^x",1,x)


Kata kunci map membuat fungsi menjadi tervectorisasi. Dengan demikian,
fungsi tersebut sekarang dapat bekerja dengan vektor yang berisi
bilangan.


\>f([1:5])


    [0,  2.05045,  13.7251,  113.336,  1241.03]

# Submatriks dan Elemen Matriks

Untuk mengakses suatu elemen matriks, gunakan notasi tanda kurung
siku.


\>A=[1,2,3;4,5,6;7,8,9], A[2,2]


                1             2             3 
                4             5             6 
                7             8             9 
    5

Kita dapat mengakses satu baris penuh dari suatu matriks.


\>A[2]


    [4,  5,  6]

Jika digunakan pada vektor baris atau vektor kolom, bentuk tersebut
akan menghasilkan satu elemen dari vektor.


\>v=1:3; v[2]


    2

Untuk memastikan bahwa kita mendapatkan baris pertama dari matriks
berukuran 1×n maupun m×n, tentukan seluruh kolom dengan mengosongkan
indeks kedua.


\>A[2,]


    [4,  5,  6]

Jika indeks berupa vektor yang berisi beberapa indeks, Euler akan
menghasilkan baris-baris matriks yang sesuai dengan indeks tersebut.


Pada contoh ini, kita ingin mengambil baris pertama dan kedua dari
matriks A.


\>A[[1,2]]


                1             2             3 
                4             5             6 

Kita bahkan dapat mengubah urutan matriks A menggunakan vektor indeks.
Namun, perlu diperhatikan bahwa dalam hal ini kita tidak mengubah
matriks A yang asli, melainkan menghitung bentuk baru dari matriks A
dengan urutan yang berbeda.


\>A[[3,2,1]]


                7             8             9 
                4             5             6 
                1             2             3 

Cara penggunaan indeks ini juga berlaku untuk kolom.


Contoh berikut memilih seluruh baris dari matriks A serta kolom kedua
dan ketiga.


\>A[1:3,2:3]


                2             3 
                5             6 
                8             9 

Sebagai bentuk singkat, tanda : digunakan untuk menunjukkan seluruh
indeks baris atau kolom.


\>A[:,3]


                3 
                6 
                9 

Sebagai alternatif, kita dapat mengosongkan indeks pertama.


\>A[,2:3]


                2             3 
                5             6 
                8             9 

Kita juga dapat mengambil baris terakhir dari matriks A.


\>A[-1]


    [7,  8,  9]

Sekarang mari kita mengubah elemen-elemen matriks A dengan memberikan
nilai tertentu pada bagian submatriksnya. Operasi ini benar-benar
mengubah matriks A yang tersimpan.


\>A[1,1]=4


                4             2             3 
                4             5             6 
                7             8             9 

Kita juga dapat memberikan nilai tertentu pada salah satu baris
matriks A.


\>A[1]=[-1,-1,-1]


               -1            -1            -1 
                4             5             6 
                7             8             9 

Kita bahkan dapat memberikan nilai pada suatu submatriks selama
ukurannya sesuai.


\>A[1:2,1:2]=[5,6;7,8]


                5             6            -1 
                7             8             6 
                7             8             9 

Selain itu, beberapa bentuk penulisan singkat juga diperbolehkan.


\>A[1:2,1:2]=0


                0             0            -1 
                0             0             6 
                7             8             9 

Peringatan: indeks yang berada di luar batas dapat menghasilkan
matriks kosong atau pesan kesalahan, bergantung pada pengaturan
sistem. Secara default, sistem akan menampilkan pesan kesalahan.
Namun, perlu diingat bahwa indeks negatif dapat digunakan untuk
mengakses elemen matriks dengan menghitung posisi dari bagian akhir.


\>A[4]


    Row index 4 out of bounds!
    Error in:
    A[4] ...
        ^

# Sorting and Shuffling

Fungsi sort() digunakan untuk mengurutkan sebuah vektor baris.


\>sort([5,6,4,8,1,9])


    [1,  4,  5,  6,  8,  9]

Terkadang kita perlu mengetahui indeks dari vektor yang telah
diurutkan berdasarkan posisi elemen pada vektor aslinya. Informasi ini
dapat digunakan untuk mengurutkan vektor lain dengan urutan yang sama.


Mari kita acak sebuah vektor.


\>v=shuffle(1:10)


    [4,  5,  10,  6,  8,  9,  1,  7,  2,  3]

Indeks tersebut menunjukkan urutan elemen yang sesuai dari vektor v.


\>{vs,ind}=sort(v); v[ind]


    [1,  2,  3,  4,  5,  6,  7,  8,  9,  10]

Cara ini juga berlaku untuk vektor yang berisi string atau teks.


\>s=["a","d","e","a","aa","e"]


    a
    d
    e
    a
    aa
    e

\>{ss,ind}=sort(s); ss


    a
    a
    aa
    d
    e
    e

Seperti yang dapat dilihat, posisi elemen-elemen yang memiliki nilai
sama dapat tersusun secara acak.


\>ind


    [4,  1,  5,  2,  6,  3]

Fungsi unique menghasilkan daftar elemen unik dari suatu vektor dalam
urutan yang telah diurutkan.


\>intrandom(1,10,10), unique(%)


    [4,  4,  9,  2,  6,  5,  10,  6,  5,  1]
    [1,  2,  4,  5,  6,  9,  10]

Fungsi ini juga dapat digunakan pada vektor yang berisi string atau
teks.


\>unique(s)


    a
    aa
    d
    e

# Aljabar Linear

EMT memiliki banyak fungsi untuk menyelesaikan sistem persamaan
linear, sistem persamaan sparse (jarang), maupun permasalahan regresi.


Untuk sistem persamaan linear Ax=b, kamu dapat menggunakan algoritma
Gauss, matriks invers, atau pencocokan linear (linear fit). Operator
A\b menggunakan salah satu bentuk algoritma Gauss.


\>A=[1,2;3,4]; b=[5;6]; A\\b


               -4 
              4.5 

Sebagai contoh lainnya, kita membuat matriks berukuran 200×200 dan
menghitung jumlah setiap barisnya. Kemudian, kita menyelesaikan Ax=b
menggunakan matriks invers. Kesalahan dihitung berdasarkan
penyimpangan maksimum seluruh elemen terhadap angka 1, yang merupakan
solusi yang benar.


\>A=normal(200,200); b=sum(A); longest totalmax(abs(inv(A).b-1))


      8.790745908981989e-13 

Jika sistem tidak memiliki solusi, pencocokan linear (linear fit) akan
meminimalkan norma dari kesalahan Ax-b.


\>A=[1,2,3;4,5,6;7,8,9]


                1             2             3 
                4             5             6 
                7             8             9 

Determinan dari matriks ini adalah 0.


\>det(A)


    0

# Matriks Simbolik

Maxima memiliki fitur untuk menangani matriks simbolik. Tentu saja,
Maxima dapat digunakan untuk menyelesaikan permasalahan aljabar linear
sederhana seperti ini. Kita dapat mendefinisikan matriks untuk Euler
dan Maxima menggunakan &amp;:=, kemudian menggunakannya dalam ekspresi
simbolik. Bentuk penulisan matriks biasa menggunakan [...] juga dapat
digunakan dalam Euler untuk mendefinisikan matriks simbolik.


\>A &= [a,1,1;1,a,1;1,1,a]; $A

\>$&det(A), $&factor(%)

\>$&invert(A) with a=0

\>A &= [1,a;b,2]; $A


Seperti variabel simbolik lainnya, matriks-matriks ini dapat digunakan
dalam ekspresi simbolik yang lain.


\>$&det(A-x\*ident(2)), $&solve(%,x)


Nilai eigen juga dapat dihitung secara otomatis. Hasilnya berupa
sebuah vektor yang berisi dua vektor, yaitu vektor nilai eigen dan
vektor multiplisitasnya.


\>$&eigenvalues([a,1;1,a])


Untuk mengambil vektor eigen tertentu, diperlukan penggunaan indeks
secara cermat.


\>$&eigenvectors([a,1;1,a]), &%[2][1][1]


    
                                   [1, - 1]
    

Matriks simbolik dapat dihitung secara numerik dalam Euler, sama
seperti ekspresi simbolik lainnya.


\>A(a=4,b=5)


                1             4 
                5             2 

Dalam ekspresi simbolik, gunakan perintah with.


\>$&A with [a=4,b=5]


Cara mengakses baris pada matriks simbolik sama seperti cara mengakses
baris pada matriks numerik.


\>$&A[1]


Sebuah ekspresi simbolik dapat berisi perintah pemberian nilai.
Perintah tersebut juga akan mengubah matriks A.


\>&A[1,1]:=t+1; $&A


Maxima memiliki fungsi-fungsi simbolik untuk membuat vektor dan
matriks. Untuk mempelajarinya lebih lanjut, lihat dokumentasi Maxima
atau tutorial mengenai Maxima yang tersedia dalam EMT.


\>v &= makelist(1/(i+j),i,1,3); $v


\>B &:= [1,2;3,4]; $B, $&invert(B)


Hasilnya dapat dihitung secara numerik dalam Euler. Untuk informasi
lebih lanjut mengenai Maxima, lihat bagian pengantar Maxima.


\>$&invert(B)()


               -2             1 
              1.5          -0.5 

Euler juga memiliki fungsi xinv() yang lebih canggih, yang melakukan
proses perhitungan lebih lanjut untuk mendapatkan hasil yang lebih
akurat.Perhatikan bahwa dengan menggunakan &amp;:=, matriks B
didefinisikan sebagai matriks simbolik dalam ekspresi simbolik dan
sebagai matriks numerik dalam ekspresi numerik. Oleh karena itu, kita
dapat menggunakannya di sini.


\>longest B.xinv(B)


                          1                       0 
                          0                       1 

Sebagai contoh, nilai eigen dari matriks A dapat dihitung secara
numerik.


\>A=[1,2,3;4,5,6;7,8,9]; real(eigenvalues(A))


    [16.1168,  -1.11684,  0]

Nilai eigen juga dapat dihitung secara simbolik. Untuk penjelasan
lebih lanjut mengenai hal ini, lihat tutorial tentang Maxima.


\>$&eigenvalues(@A)


# Nilai Numerik dalam Ekspresi Simbolik

Penyelesaian ekspresi bertujuan untuk mencari nilai variabel


yang memenuhi suatu persamaan. Dalam EMT, persamaan dapat


diselesaikan secara numerik maupun simbolik. Penyelesaian


numerik menghasilkan nilai pendekatan, sedangkan penyelesaian


simbolik dapat memberikan hasil dalam bentuk eksak, seperti


pecahan atau akar. 


Ekspresi simbolik merupakan sebuah string yang berisi suatu ekspresi.
Jika kita ingin mendefinisikan sebuah nilai agar dapat digunakan dalam
ekspresi simbolik maupun ekspresi numerik, kita harus menggunakan &amp;:=.


\>A &:= [1,pi;4,5]


                1       3.14159 
                4             5 

Masih terdapat perbedaan antara bentuk numerik dan bentuk simbolik.
Ketika matriks diubah ke dalam bentuk simbolik, nilai bilangan real
akan menggunakan pendekatan dalam bentuk pecahan.


\>$&A


Untuk menghindari hal tersebut, tersedia fungsi mxmset(variable).


\>mxmset(A); $&A


Maxima juga dapat melakukan perhitungan menggunakan bilangan pecahan
desimal (floating point), bahkan dengan bilangan desimal berukuran
besar yang memiliki 32 digit. Namun, proses perhitungannya akan jauh
lebih lambat.


\>$&bfloat(sqrt(2)), $&float(sqrt(2))


Tingkat presisi dari bilangan desimal berukuran besar tersebut dapat
diubah.


\>&fpprec:=100; &bfloat(pi)


    
            3.14159265358979323846264338327950288419716939937510582097494\
    4592307816406286208998628034825342117068b0
    

Variabel numerik dapat digunakan dalam ekspresi simbolik apa pun
dengan menggunakan bentuk @var.


Perhatikan bahwa cara ini hanya diperlukan jika variabel tersebut
telah didefinisikan sebagai variabel numerik menggunakan := atau =.


\>B:=[1,pi;3,4]; $&det(@B)


# Demonstrasi – Suku Bunga

Pada bagian berikut, kita akan menggunakan Euler Math Toolbox (EMT)
untuk melakukan perhitungan suku bunga. Perhitungan dilakukan secara
numerik dan simbolik untuk menunjukkan bagaimana Euler dapat digunakan
dalam menyelesaikan permasalahan kehidupan nyata.


Misalkan kamu memiliki modal awal sebesar 5000 (misalnya dalam satuan
dolar).


\>K=5000


    5000

Sekarang kita mengasumsikan tingkat suku bunga sebesar 3% per tahun.
Mari kita tambahkan bunga tersebut satu kali dan hitung hasilnya.


\>K\*1.03


    5150

Euler juga dapat memahami bentuk penulisan berikut.


\>K+K\*3%


    5150

Namun, akan lebih mudah jika kita menggunakan faktor pengali.


\>q=1+3%, K\*q


    1.03
    5150

Untuk jangka waktu 10 tahun, kita cukup memangkatkan faktor pengali
tersebut untuk mendapatkan nilai akhir dengan menggunakan bunga
majemuk.


\>K\*q^10


    6719.58189672

Untuk keperluan ini, kita dapat mengatur format agar menampilkan dua
angka di belakang tanda desimal.


\>format(12,2); K\*q^10


        6719.58 

Mari kita tampilkan hasil tersebut dengan pembulatan dua angka di
belakang koma dalam bentuk kalimat lengkap.


\>"Starting from " + K + "$ you get " + round(K\*q^10,2) + "$."


    Starting from 5000$ you get 6719.58$.

Bagaimana jika kita ingin mengetahui hasil perhitungan untuk setiap
tahun, mulai dari tahun pertama sampai tahun kesembilan? Dalam hal
ini, bahasa matriks Euler sangat membantu. Kamu tidak perlu menuliskan
perulangan (loop), tetapi cukup memasukkan perintah berikut.


\>K\*q^(0:10)


    Real 1 x 11 matrix
    
        5000.00     5150.00     5304.50     5463.64     ...

Bagaimana hal ini dapat terjadi? Pertama, ekspresi 0:10 menghasilkan
sebuah vektor yang berisi bilangan bulat.


\>short 0:10


    [0,  1,  2,  3,  4,  5,  6,  7,  8,  9,  10]

Selanjutnya, semua operator dan fungsi dalam Euler dapat diterapkan
pada setiap elemen vektor. 


\>short q^(0:10)


    [1,  1.03,  1.0609,  1.0927,  1.1255,  1.1593,  1.1941,  1.2299,
    1.2668,  1.3048,  1.3439]

Dengan demikian, kita mendapatkan sebuah vektor yang berisi
faktor-faktor dari q^0 sampai q^10. Vektor tersebut kemudian dikalikan
dengan K sehingga menghasilkan vektor nilai akhir.


\>VK=K\*q^(0:10);


Tentu saja, cara yang lebih realistis untuk menghitung bunga tersebut
adalah dengan membulatkan hasil ke nilai sen terdekat setiap tahunnya.
Mari kita tambahkan sebuah fungsi untuk melakukan hal ini.


\>function oneyear (K) := round(K\*q,2)


Mari kita bandingkan kedua hasil tersebut, yaitu hasil dengan
pembulatan dan tanpa pembulatan.


\>longest oneyear(1234.57), longest 1234.57\*q


                    1271.61 
                  1271.6071 

Sekarang tidak ada rumus sederhana untuk menghitung nilai pada tahun
ke-n, sehingga kita harus melakukan perulangan setiap tahun. Euler
menyediakan beberapa cara untuk melakukannya.


Cara termudah adalah menggunakan fungsi iterate, yang menjalankan
suatu fungsi sebanyak jumlah pengulangan yang ditentukan.


\>VKr=iterate("oneyear",5000,10)


    Real 1 x 11 matrix
    
        5000.00     5150.00     5304.50     5463.64     ...

Kita dapat menampilkan hasil tersebut dengan lebih rapi menggunakan
format yang memiliki jumlah angka tetap di belakang koma.


\>VKr'


        5000.00 
        5150.00 
        5304.50 
        5463.64 
        5627.55 
        5796.38 
        5970.27 
        6149.38 
        6333.86 
        6523.88 
        6719.60 

Untuk mengambil elemen tertentu dari sebuah vektor, kita menggunakan
indeks di dalam tanda kurung siku.


\>VKr[2], VKr[1:3]


        5150.00 
        5000.00     5150.00     5304.50 

Menariknya, kita juga dapat menggunakan sebuah vektor yang berisi
beberapa indeks. Ingat bahwa 1:3 menghasilkan vektor [1,2,3].


Mari kita bandingkan elemen terakhir dari nilai yang telah dibulatkan
dengan nilai yang tidak dibulatkan.


\>VKr[-1], VK[-1]


        6719.60 
        6719.58 

Perbedaannya sangat kecil.


# Menyelesaikan Persamaan

Sekarang kita menggunakan fungsi yang lebih lanjut, yaitu fungsi yang
menambahkan sejumlah uang tertentu setiap tahunnya.


\>function onepay (K) := K\*q+R


Kita tidak perlu menentukan nilai q atau R ketika mendefinisikan
fungsi tersebut. Nilai-nilai tersebut hanya perlu ditentukan ketika
kita menjalankan perintahnya. Pada contoh ini, kita memilih R=200.


\>R=200; iterate("onepay",5000,10)


    Real 1 x 11 matrix
    
        5000.00     5350.00     5710.50     6081.82     ...

Bagaimana jika kita mengambil sejumlah uang yang sama setiap tahunnya?


\>R=-200; iterate("onepay",5000,10)


    Real 1 x 11 matrix
    
        5000.00     4950.00     4898.50     4845.45     ...

Kita dapat melihat bahwa jumlah uang semakin berkurang. Jelas bahwa
jika bunga yang diperoleh pada tahun pertama hanya sebesar 150, tetapi
kita mengambil 200, maka jumlah uang akan terus berkurang setiap
tahunnya.


Bagaimana cara menentukan berapa tahun uang tersebut akan bertahan?
Untuk mengetahuinya, kita perlu melakukan perulangan. Cara termudah
adalah menjalankan pengulangan dalam jumlah yang cukup panjang.


\>VKR=iterate("onepay",5000,50)


    Real 1 x 51 matrix
    
        5000.00     4950.00     4898.50     4845.45     ...

Dengan menggunakan bahasa matriks, kita dapat menentukan nilai negatif
pertama dengan cara berikut.


\>min(nonzeros(VKR<0))


          48.00 

Alasannya adalah karena nonzeros(VKR&lt;0) menghasilkan sebuah vektor
indeks i, di mana VKR[i]&lt;0, dan min menghitung indeks terkecil.


Karena indeks vektor selalu dimulai dari angka 1, maka jawabannya
adalah 47 tahun.


Fungsi iterate() memiliki satu kemampuan tambahan. Fungsi ini dapat
menerima kondisi berhenti sebagai argumen. Setelah itu, fungsi akan
menghasilkan nilai akhir dan jumlah pengulangan yang telah dilakukan.


\>{x,n}=iterate("onepay",5000,till="x<0"); x, n,


         -19.83 
          47.00 

Mari kita coba menjawab pertanyaan yang lebih rumit. Misalkan kita
mengetahui bahwa jumlah uang menjadi 0 setelah 50 tahun. Berapakah
tingkat suku bunganya?


Mari kita coba menjawab pertanyaan yang lebih rumit. Misalkan kita
mengetahui bahwa jumlah uang menjadi 0 setelah 50 tahun. Berapakah
tingkat suku bunganya?


Langkah pertama adalah mendefinisikan sebuah fungsi yang melakukan
pengulangan sebanyak n kali. Kita memasukkan seluruh parameter yang
diperlukan ke dalam fungsi tersebut.


\>function f(K,R,P,n) := iterate("x\*(1+P/100)+R",K,n;P,R)[-1]


Proses pengulangannya sama seperti contoh sebelumnya.


Namun, sekarang kita tidak lagi menggunakan nilai global R dalam
ekspresi. Fungsi seperti iterate() memiliki fitur khusus dalam Euler.
Kita dapat memasukkan nilai variabel yang digunakan dalam ekspresi
sebagai parameter yang dipisahkan dengan tanda titik koma. Dalam
contoh ini, variabel tersebut adalah P dan R.


Selain itu, kita hanya tertarik pada nilai terakhir. Oleh karena itu,
kita mengambil elemen dengan indeks [-1].


Mari kita coba mengujinya.


\>f(5000,-200,3,47)


         -19.83 

Sekarang kita dapat menyelesaikan permasalahan tersebut.


\>solve("f(5000,-200,x,50)",3)


           3.15 

Prosedur solve menyelesaikan persamaan ekspresi=0 terhadap variabel x.
Hasil yang diperoleh adalah 3,15% per tahun. Kita menggunakan nilai
awal sebesar 3% untuk algoritma tersebut. Fungsi solve() selalu
membutuhkan nilai awal sebagai titik permulaan perhitungan.


Kita dapat menggunakan fungsi yang sama untuk menyelesaikan pertanyaan
berikut: Berapa banyak uang yang dapat kita ambil setiap tahun agar
modal awal habis setelah 20 tahun, dengan asumsi tingkat suku bunga
sebesar 3% per tahun?


\>solve("f(5000,x,3,20)",-200)


        -336.08 

Perhatikan bahwa kita tidak dapat mencari jumlah tahun secara langsung
menggunakan cara tersebut karena fungsi yang kita buat mengasumsikan
bahwa n merupakan bilangan bulat.


## Penyelesaian Simbolik untuk Permasalahan Suku Bunga

Kita dapat menggunakan bagian simbolik dari Euler untuk mempelajari
permasalahan ini. Pertama, kita mendefinisikan fungsi onepay() secara
simbolik.


\>function op(K) &= K\*q+R; $&op(K)


Sekarang kita dapat melakukan pengulangan terhadap fungsi tersebut.


\>$&op(op(op(op(K)))), $&expand(%)


Kita dapat melihat suatu pola. Setelah n periode, kita memperoleh:


Rumus tersebut merupakan rumus jumlah deret geometri yang sudah
dikenal oleh Maxima.


\>&sum(q^k,k,0,n-1); $& % = ev(%,simpsum)


Bagian ini sedikit rumit. Penjumlahan tersebut dihitung menggunakan
opsi simpsum untuk menyederhanakannya menjadi bentuk pecahan.


Mari kita buat sebuah fungsi untuk rumus tersebut.


\>function fs(K,R,P,n) &= (1+P/100)^n\*K + ((1+P/100)^n-1)/(P/100)\*R; $&fs(K,R,P,n)


Fungsi ini melakukan hal yang sama seperti fungsi f yang telah kita
buat sebelumnya. Namun, fungsi ini lebih efisien.


\>longest f(5000,-200,3,47), longest fs(5000,-200,3,47)


         -19.82504734650985 
         -19.82504734652684 

Sekarang kita dapat menggunakannya untuk mencari waktu n. Kapan modal
kita akan habis? Sebagai nilai awal, kita menggunakan perkiraan 30
tahun.


\>solve("fs(5000,-330,3,x)",30)


          20.51 

Hasil tersebut menunjukkan bahwa jumlah uang akan menjadi negatif
setelah 21 tahun.


Kita juga dapat menggunakan bagian simbolik dari Euler untuk
menghitung rumus pembayaran.


Misalkan kita memperoleh pinjaman sebesar K dan melakukan pembayaran
sebanyak n kali dengan jumlah R setiap pembayaran, dimulai setelah
tahun pertama. Setelah pembayaran terakhir, masih terdapat sisa utang
sebesar Kn. Rumus untuk kondisi tersebut adalah:


\>equ &= fs(K,R,P,n)=Kn; $&equ


Biasanya, rumus ini dinyatakan menggunakan bentuk:


\>equ &= (equ with P=100\*i); $&equ


Kita dapat menyelesaikan persamaan tersebut secara simbolik untuk
mendapatkan nilai pembayaran R.


\>$&solve(equ,R)


Seperti yang dapat dilihat dari rumus tersebut, fungsi ini
menghasilkan kesalahan floating point ketika i=0. Meskipun demikian,
Euler tetap dapat menggambarkan grafiknya.


Tentu saja, kita memiliki limit berikut.


\>$&limit(R(5000,0,x,10),x,0)


Jelas bahwa tanpa adanya bunga, kita harus membayar kembali pinjaman
tersebut dalam 10 kali pembayaran, masing-masing sebesar 500.


Persamaan tersebut juga dapat diselesaikan untuk mencari nilai n.
Hasilnya akan terlihat lebih sederhana jika kita menerapkan beberapa
penyederhanaan.


\>fn &= solve(equ,n) | ratsimp; $&fn


