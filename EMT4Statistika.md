# EMT untuk Statistika
Dalam buku catatan ini, kami mendemonstrasikan plot, uji, dan
distribusi statistik utama di Euler.


Mari kita mulai dengan beberapa statistik deskriptif. Ini bukan
pengantar statistika. Jadi, Anda mungkin memerlukan pengeta-


huan dasar untuk memahami detailnya.


Misalkan pengukuran berikut. Kita ingin menghitung nilai rata-rata dan
simpangan baku terukur


\>M=[1000,1004,998,997,1002,1001,998,1004,998,997]; ...  
\>   median(M), mean(M), dev(M),


    999
    999.9
    2.72641400622

Kita dapat membuat plot kotak-dan-garis untuk data tersebut. Dalam
kasus kita, tidak ada pencilan.


\>aspect(1.75); boxplot(M):


![images/EMT4Statistika-001.png](images/EMT4Statistika-001.png)

Kita menghitung probabilitas bahwa suatu nilai lebih besar dari 1005,
dengan mengasumsikan bahwa nilai-nilai yang diukur mengikuti distri-


busi normal.


Semua fungsi distribusi di Euler diakhiri dengan ...dis dan menghitung
fungsi distribusi kumulatif (CPF).


Kita mencetak hasil dalam % dengan ketelitian 2 digit menggunakan
fungsi print.


\>print((1-normaldis(1005,mean(M),dev(M)))\*100,2,unit=" %")


          3.07 %

Untuk contoh berikutnya, kita mengasumsikan jumlah pria berikut dalam
rentang ukuran tertentu.


\>r=155.5:4:187.5; v=[22,71,136,169,139,71,32,8];


Berikut adalah plot distribusinya.


\>plot2d(r,v,a=150,b=200,c=0,d=190,bar=1,style="\\/"):


![images/EMT4Statistika-002.png](images/EMT4Statistika-002.png)

Kita dapat memasukkan data mentah seperti itu ke dalam tabel.


Tabel adalah metode untuk menyimpan data statistik. Tabel kita harus
memuat tiga kolom: batas bawah rentang, batas atas


rentang, jumlah pria dalam rentang.


Tabel dapat dicetak dengan tajuk. Kita menggunakan vektor string untuk
menetapkan tajuk


\>T:=r[1:8]' | r[2:9]' | v'; writetable(T,labc=["BB","BA","Frek"])


            BB        BA      Frek
         155.5     159.5        22
         159.5     163.5        71
         163.5     167.5       136
         167.5     171.5       169
         171.5     175.5       139
         175.5     179.5        71
         179.5     183.5        32
         183.5     187.5         8

Jika kita memerlukan nilai rata-rata dan statistik lainnya dari ukuran
tersebut, kita perlu menghitung titik tengah rentang. Kita dapat


menggunakan dua kolom pertama tabel kita untuk ini.


Simbol "|" digunakan untuk memisahkan kolom, fungsi "writetable"
digunakan untuk menulis tabel, dengan opsi "labc


" untuk menentukan tajuk kolo


\>(T[,1]+T[,2])/2 // the midpoint of each interval


            157.5 
            161.5 
            165.5 
            169.5 
            173.5 
            177.5 
            181.5 
            185.5 

Namun, lebih mudah jika rentang dilipat dengan vektor [1/2,1/2].


\>M=fold(r,[0.5,0.5])


    [157.5,  161.5,  165.5,  169.5,  173.5,  177.5,  181.5,  185.5]

Sekarang kita dapat menghitung rata-rata dan simpangan sampel dengan
frekuensi yang diberikan.


\>{m,d}=meandev(M,v); m, d,


    169.901234568
    5.98912964449

Mari tambahkan distribusi normal nilai-nilai tersebut ke diagram
batang di atas. Rumus distribusi normal dengan rata-rata m dan
simpangan baku d adalah:


Karena nilainya berada di antara 0 dan 1, agar dapat ditampilkan pada
plot batang, nilainya harus dikalikan dengan 4 kali jum-


lah total data.


\>plot2d("qnormal(x,m,d)\*sum(v)\*4", ...  
\>     xmin=min(r),xmax=max(r),thickness=3,add=1):


![images/EMT4Statistika-003.png](images/EMT4Statistika-003.png)

# Tabel

Di direktori buku catatan ini, terdapat sebuah berkas yang berisi
tabel. Data tersebut merupakan hasil survei. Berikut empat baris


pertama dari berkas tersebut. Data tersebut berasal dari buku daring
berbahasa Jerman "Einführung in die Statistik mit R" karya


A. Handl.


\>printfile("table.dat",4);


    Person Sex Age Titanic Evaluation Tip Problem
    1 m 30 n . 1.80 n
    2 f 23 y g 1.80 n
    3 f 26 y g 1.80 y

Tabel tersebut berisi 7 kolom angka atau token (string). Kita ingin
membaca tabel dari berkas. Pertama, kita menggu-


nakan terjemahan sendiri untuk token.


Untuk ini, kita mendefinisikan kumpulan token. Fungsi strtokens()
mengambil vektor string berisi token dari string yang diberikan


\>mf:=["m","f"]; yn:=["y","n"]; ev:=strtokens("g vg m b vb");


Sekarang kita membaca tabel dengan terjemahan ini.


Argumen tok2, tok4, dan seterusnya adalah terjemahan untuk kolom-kolom
tabel. Argumen ini tidak tercantum dalam


daftar parameter readtable(), jadi Anda perlu memberikannya dengan
":=".


\>{MT,hd}=readtable("table.dat",tok2:=mf,tok4:=yn,tok5:=ev,tok7:=yn);

\>load over statistics;


Untuk mencetak, kita perlu menentukan kumpulan token yang sama. Kita
hanya mencetak empat baris pertama.


\>writetable(MT[1:10],labc=hd,wc=5,tok2:=mf,tok4:=yn,tok5:=ev,tok7:=yn);


     Person  Sex  Age Titanic Evaluation  Tip Problem
          1    m   30       n          .  1.8       n
          2    f   23       y          g  1.8       n
          3    f   26       y          g  1.8       y
          4    m   33       n          .  2.8       n
          5    m   37       n          .  1.8       n
          6    m   28       y          g  2.8       y
          7    f   31       y         vg  2.8       n
          8    m   23       n          .  0.8       n
          9    f   24       y         vg  1.8       y
         10    m   26       n          .  1.8       n

Titik "." mewakili nilai yang tidak tersedia.


Jika kita tidak ingin menentukan token untuk terjemahan terlebih
dahulu, kita hanya perlu menentukan kolom mana yang berisi token dan
bukan angka.


\>ctok=[2,4,5,7]; {MT,hd,tok}=readtable("table.dat",ctok=ctok);


Fungsi readtable() sekarang mengembalikan sekumpulan token.


\>tok


    m
    n
    f
    y
    g
    vg

Tabel memuat entri dari berkas dengan token yang diterjemahkan menjadi
angka.


String khusus NA="." ditafsirkan sebagai "Tidak Tersedia", dan menjadi
NAN (bukan angka) di dalam tabel.


Terjemahan ini dapat diubah dengan parameter NA dan NAval.


\>MT[1]


    [1,  1,  30,  2,  NAN,  1.8,  2]

Berikut isi tabel dengan angka yang belum diterjemahkan


\>writetable(MT,wc=5)


        1    1   30    2    .  1.8    2
        2    3   23    4    5  1.8    2
        3    3   26    4    5  1.8    4
        4    1   33    2    .  2.8    2
        5    1   37    2    .  1.8    2
        6    1   28    4    5  2.8    4
        7    3   31    4    6  2.8    2
        8    1   23    2    .  0.8    2
        9    3   24    4    6  1.8    4
       10    1   26    2    .  1.8    2
       11    3   23    4    6  1.8    4
       12    1   32    4    5  1.8    2
       13    1   29    4    6  1.8    4
       14    3   25    4    5  1.8    4
       15    3   31    4    5  0.8    2
       16    1   26    4    5  2.8    2
       17    1   37    2    .  3.8    2
       18    1   38    4    5    .    2
       19    3   29    2    .  3.8    2
       20    3   28    4    6  1.8    2
       21    3   28    4    1  2.8    4
       22    3   28    4    6  1.8    4
       23    3   38    4    5  2.8    2
       24    3   27    4    1  1.8    4
       25    1   27    2    .  2.8    4

Agar lebih praktis, Anda dapat memasukkan keluaran dari readtable() ke
dalam sebuah list.


\>Table={{readtable("table.dat",ctok=ctok)}};


Dengan menggunakan kolom token yang sama serta token-token yang dibaca
dari berkas, kita dapat mencetak tabel tersebut. Kita bisa menentukan
ctok, tok, dan seterusnya, atau cukup menggunakan list Table.


\>writetable(Table,ctok=ctok,wc=5);


     Person  Sex  Age Titanic Evaluation  Tip Problem
          1    m   30       n          .  1.8       n
          2    f   23       y          g  1.8       n
          3    f   26       y          g  1.8       y
          4    m   33       n          .  2.8       n
          5    m   37       n          .  1.8       n
          6    m   28       y          g  2.8       y
          7    f   31       y         vg  2.8       n
          8    m   23       n          .  0.8       n
          9    f   24       y         vg  1.8       y
         10    m   26       n          .  1.8       n
         11    f   23       y         vg  1.8       y
         12    m   32       y          g  1.8       n
         13    m   29       y         vg  1.8       y
         14    f   25       y          g  1.8       y
         15    f   31       y          g  0.8       n
         16    m   26       y          g  2.8       n
         17    m   37       n          .  3.8       n
         18    m   38       y          g    .       n
         19    f   29       n          .  3.8       n
         20    f   28       y         vg  1.8       n
         21    f   28       y          m  2.8       y
         22    f   28       y         vg  1.8       y
         23    f   38       y          g  2.8       n
         24    f   27       y          m  1.8       y
         25    m   27       n          .  2.8       y

Fungsi tablecol() mengembalikan nilai-nilai dari kolom tabel, dengan
melewati baris yang memiliki nilai NAN (ditandai dengan "." dalam
file), serta indeks kolom yang berisi nilai-nilai tersebut.


\>{c,i}=tablecol(MT,[5,6]);


Kita dapat menggunakan ini untuk mengekstrak kolom-kolom dari tabel
untuk membuat tabel baru.


\>j=[1,5,6]; writetable(MT[i,j],labc=hd[j],ctok=[2],tok=tok)


        Person Evaluation       Tip
             2          g       1.8
             3          g       1.8
             6          g       2.8
             7         vg       2.8
             9         vg       1.8
            11         vg       1.8
            12          g       1.8
            13         vg       1.8
            14          g       1.8
            15          g       0.8
            16          g       2.8
            20         vg       1.8
            21          m       2.8
            22         vg       1.8
            23          g       2.8
            24          m       1.8

Tentu saja, dalam kasus ini kita perlu mengekstrak tabel itu sendiri
dari daftar Table.


\>MT=Table[1];


Tentu saja, kita juga dapat menggunakannya untuk menentukan nilai
rata-rata dari suatu kolom atau nilai statistik lainnya.


\>mean(tablecol(MT,6))


    2.175

Fungsi getstatistics() mengembalikan elemen-elemen dalam sebuah
vektor, beserta jumlah kemunculannya (counts). Kita menerapkannya pada
nilai "m" dan "f" di kolom kedua tabel kita.


\>{xu,count}=getstatistics(tablecol(MT,2)); xu, count,


    [1,  3]
    [12,  13]

Kita dapat mencetak hasilnya dalam sebuah tabel baru.


\>writetable(count',labr=tok[xu])


             m        12
             f        13

Fungsi selecttable() mengembalikan tabel baru dengan nilai-nilai dalam
satu kolom yang dipilih dari sebuah vektor indeks. Pertama-tama kita
mencari indeks dari dua nilai kita di dalam tabel token.


\>v:=indexof(tok,["g","vg"])


    [5,  6]

Sekarang kita dapat memilih baris-baris dari tabel, yang memiliki
salah satu nilai di dalam v pada baris ke-5 mereka (catatan asli:
"5-th row", merujuk pada kolom ke-5).


\>MT1:=MT[selectrows(MT,5,v)]; i:=sortedrows(MT1,5);


Sekarang kita dapat mencetak tabel tersebut, dengan nilai-nilai yang
telah diekstrak dan diurutkan pada kolom ke-5.


\>writetable(MT1[i],labc=hd,ctok=ctok,tok=tok,wc=7);


     Person    Sex    Age Titanic Evaluation    Tip Problem
          2      f     23       y          g    1.8       n
          3      f     26       y          g    1.8       y
          6      m     28       y          g    2.8       y
         18      m     38       y          g      .       n
         16      m     26       y          g    2.8       n
         15      f     31       y          g    0.8       n
         12      m     32       y          g    1.8       n
         23      f     38       y          g    2.8       n
         14      f     25       y          g    1.8       y
          9      f     24       y         vg    1.8       y
          7      f     31       y         vg    2.8       n
         20      f     28       y         vg    1.8       n
         22      f     28       y         vg    1.8       y
         13      m     29       y         vg    1.8       y
         11      f     23       y         vg    1.8       y

Untuk statistik berikutnya, kita ingin menghubungkan dua kolom dari
tabel. Jadi kita mengekstrak kolom 2 dan 4 lalu mengurutkan tabelnya.


\>i=sortedrows(MT,[2,4]);  ...  
\>     writetable(tablecol(MT[i],[2,4])',ctok=[1,2],tok=tok)


             m         n
             m         n
             m         n
             m         n
             m         n
             m         n
             m         n
             m         y
             m         y
             m         y
             m         y
             m         y
             f         n
             f         y
             f         y
             f         y
             f         y
             f         y
             f         y
             f         y
             f         y
             f         y
             f         y
             f         y
             f         y

Dengan getstatistics(), kita juga dapat menghubungkan jumlah
kemunculan (counts) di dalam dua kolom tabel satu sama lain.


\>MT24=tablecol(MT,[2,4]); ...  
\>   {xu1,xu2,count}=getstatistics(MT24[1],MT24[2]); ...  
\>   writetable(count,labr=tok[xu1],labc=tok[xu2])


                       n         y
             m         7         5
             f         1        12

Sebuah tabel dapat ditulis ke dalam sebuah file.


\>filename="test.dat"; ...  
\>   writetable(count,labr=tok[xu1],labc=tok[xu2],file=filename);


Kemudian kita dapat membaca tabel tersebut dari file.


\>{MT2,hd,tok2,hdr}=readtable(filename,\>clabs,\>rlabs); ...  
\>   writetable(MT2,labr=hdr,labc=hd)


                       n         y
             m         7         5
             f         1        12

Dan menghapus file tersebut.


\>fileremove(filename);


# Distribusi

Dengan plot2d, terdapat metode yang sangat mudah untuk memplot
distribusi dari data eksperimen.


\>p=normal(1,1000); //1000 random normal-distributed sample p

\>plot2d(p,distribution=20,style="\\/"); // plot the random sample p

\>plot2d("qnormal(x,0,1)",add=1): // add the standard normal distribution plot


![images/EMT4Statistika-004.png](images/EMT4Statistika-004.png)

Harap perhatikan perbedaan antara plot batang (sampel) dan kurva
normal (distribusi sebenarnya). Masukkan kembali ketiga perintah
tersebut untuk melihat hasil pengambilan sampel lainnya.


Berikut adalah perbandingan dari 10 simulasi terhadap 1000 nilai
berdistribusi normal menggunakan apa yang disebut plot kotak (box
plot). Plot ini menunjukkan median, kuartil 25% dan 75%, nilai minimum
dan maksimum, serta pencilan (outliers).


\>p=normal(10,1000); boxplot(p):


![images/EMT4Statistika-005.png](images/EMT4Statistika-005.png)

Untuk menghasilkan bilangan bulat acak, Euler memiliki intrandom. Mari
kita simulasikan lemparan dadu dan memplot distribusinya. 


Kita menggunakan fungsi getmultiplicities(v,x), yang menghitung
seberapa sering elemen-elemen dari v muncul di dalam x. Kemudian kita
memplot hasilnya menggunakan columnsplot().


\>k=intrandom(1,6000,6);  ...  
\>   columnsplot(getmultiplicities(1:6,k));  ...  
\>   ygrid(1000,color=red):


![images/EMT4Statistika-006.png](images/EMT4Statistika-006.png)

Sementara intrandom(n,m,k) mengembalikan bilangan bulat yang
terdistribusi seragam dari 1 hingga k, dimungkinkan untuk menggunakan
distribusi bilangan bulat lain yang diberikan dengan randpint().


alam contoh berikut, probabilitas untuk 1, 2, 3 masing-masing adalah
0,4, 0,1, 0,5.


\>randpint(1,1000,[0.4,0.1,0.5]); getmultiplicities(1:3,%)


    [378,  102,  520]

Euler dapat menghasilkan nilai acak dari lebih banyak distribusi.
Silakan lihat di dalam referensi.


Misalnya, kita mencoba distribusi eksponensial. Variabel acak kontinu
\(X\) dikatakan memiliki distribusi eksponensial, jika PDF-nya
diberikan oleh




dengan parameter


\>plot2d(randexponential(1,1000,2),\>distribution):


![images/EMT4Statistika-007.png](images/EMT4Statistika-007.png)

Untuk banyak distribusi, Euler dapat menghitung fungsi distribusi dan
inversnya.


\>plot2d("normaldis",-4,4): 


![images/EMT4Statistika-008.png](images/EMT4Statistika-008.png)

Berikut adalah salah satu cara untuk memplot sebuah kuantil.


\>plot2d("qnormal(x,1,1.5)",-4,6);  ...  
\>   plot2d("qnormal(x,1,1.5)",a=2,b=5,\>add,\>filled):


![images/EMT4Statistika-009.png](images/EMT4Statistika-009.png)



Probabilitas untuk berada di area hijau adalah sebagai berikut.


\>normaldis(5,1,1.5)-normaldis(2,1,1.5)


    0.248662156979

Ini dapat dihitung secara numerik dengan integral berikut.


\>gauss("qnormal(x,1,1.5)",2,5)


    0.248662156979

Mari kita bandingkan distribusi binomial dengan distribusi normal yang
memiliki rata-rata dan simpangan yang sama. Fungsi invbindis()
menyelesaikan interpolasi linier di antara nilai-nilai bilangan bulat.


\>invbindis(0.95,1000,0.5), invnormaldis(0.95,500,0.5\*sqrt(1000))


    525.516721219
    526.007419394

Fungsi qdis() adalah kepadatan dari distribusi chi-kuadrat (chi-square
distribution). Seperti biasa, Euler memetakan vektor ke fungsi ini.
Dengan demikian kita mendapatkan plot dari semua distribusi
chi-kuadrat dengan derajat 5 hingga 30 dengan mudah melalui cara
berikut.


\>plot2d("qchidis(x,(5:5:50)')",0,50):


![images/EMT4Statistika-010.png](images/EMT4Statistika-010.png)

Euler memiliki fungsi yang akurat untuk mengevaluasi distribusi. Mari
kita periksa chidis() dengan sebuah integral.


Penamaannya diupayakan agar konsisten. Misalnya,


* 
distribusi chi-kuadrat adalah chidis(),

* 
fungsi inversnya adalah invchidis(),

* 
kepadatannya adalah qchidis().


Komplemen dari distribusi tersebut (ekor atas / upper tail) adalah
chicdis().


ad \mu \text{ is the mean, and denoted by } X \sim
\text{Exponential}(\lambda).


\>chidis(1.5,2), integrate("qchidis(x,2)",0,1.5)


    0.527633447259
    0.527633447259

# Discrete Distributions

To define your own discrete distribution, you can use the following method.


First we set the distribution function.


\>wd = 0|((1:6)+[-0.01,0.01,0,0,0,0])/6


    [0,  0.165,  0.335,  0.5,  0.666667,  0.833333,  1]

The meaning is that with probability wd[i+1]-wd[i] we produce the random value i.


This is almost a uniform distribution. Let us define a random number generator for this. The
find(v,x) function finds the value x in the vector v. It works for vectors x too.


\>function wrongdice (n,m) := find(wd,random(n,m))


The error is so subtle that we see it only with very many iterations.


\>columnsplot(getmultiplicities(1:6,wrongdice(1,1000000))):


![images/EMT4Statistika-011.png](images/EMT4Statistika-011.png)

Here is a simple function to check for uniform distribution of the values 1...K in v. We
accept the result, if for all frequencies


\>function checkrandom (v, delta=1) ...


      K=max(v); n=cols(v);
      fr=getfrequencies(v,1:K);
      return max(fr/n-1/K)<delta/sqrt(n);
      endfunction
</pre>
Indeed the function rejects the uniform distribution.


\>checkrandom(wrongdice(1,1000000))


    0

And it accepts the built-in random generator.


\>checkrandom(intrandom(1,1000000,6))


    1

We can compute the binomial distribution. First there is binomialsum(), which returns the
probability of i or less hits out of n trials.


\>bindis(410,1000,0.4)


    0.751401349654

The inverse Beta function is used to compute a Clopper-Pearson confidence interval for the
parameter p. The default level is alpha.


The meaning of this interval is that if p is outside the interval, the observed result of 410
in 1000 is rare.


\>clopperpearson(410,1000)


    [0.37932,  0.441212]

The following commands are the direct way to get the above result. But for large n, the direct
summation is not accurate and slow.


\>p=0.4; i=0:410; n=1000; sum(bin(n,i)\*p^i\*(1-p)^(n-i))


    0.751401349655

By the way, invbinsum() computes the inverse of binomialsum().


\>invbindis(0.75,1000,0.4)


    409.932733047

In Bridge, we assume 5 outstanding cards (out of 52) in two hands (26 cards). Let us compute
the probability of a distribution worse than 3:2 (e.g. 0:5, 1:4, 4:1 or 5:0).


\>2\*hypergeomsum(1,5,13,26)


    0.321739130435

There is also a simulation of multinomial distributions.


\>randmultinomial(10,1000,[0.4,0.1,0.5])


              381           100           519 
              376            91           533 
              417            80           503 
              440            94           466 
              406           112           482 
              408            94           498 
              395           107           498 
              399            96           505 
              428            87           485 
              400            99           501 

# Plotting Data

To plot data, we try the results of the German elections since 1990, measured in seats.


\>BW := [ ...  
\>   1990,662,319,239,79,8,17; ...  
\>   1994,672,294,252,47,49,30; ...  
\>   1998,669,245,298,43,47,36; ...  
\>   2002,603,248,251,47,55,2; ...  
\>   2005,614,226,222,61,51,54; ...  
\>   2009,622,239,146,93,68,76; ...  
\>   2013,631,311,193,0,63,64];


For the parties, we use a string of names.


\>P:=["CDU/CSU","SPD","FDP","Gr","Li"];


Let us print the percentages nicely.


First we extract the necessary columns. Columns 3 to 7 are the seats of each party, and column
2 is the total number of seats. column is the year of the election.


\>BT:=BW[,3:7]; BT:=BT/sum(BT); YT:=BW[,1]';


Then we print the statistics in table form. We use the names as column headers, and the years
as headers for the rows. The default width for the columns is wc=10, but we prefer a denser
output. The columns will be expanded for the labels of the columns, if necessary.


\>writetable(BT\*100,wc=6,dc=0,\>fixed,labc=P,labr=YT)


           CDU/CSU   SPD   FDP    Gr    Li
      1990      48    36    12     1     3
      1994      44    38     7     7     4
      1998      37    45     6     7     5
      2002      41    42     8     9     0
      2005      37    36    10     8     9
      2009      38    23    15    11    12
      2013      49    31     0    10    10

The following matrix multiplication extracts the sum of the percentages of the two big parties
showing that the small parties have gained footage in the parliament until 2009.


\>BT1:=(BT.[1;1;0;0;0])'\*100


    [84.29,  81.25,  81.1659,  82.7529,  72.9642,  61.8971,  79.8732]

There is also a simple statistical plot. We use it to display lines and points simultaneously.
The alternative is to call plot2d twice with &gt;add.


\>statplot(YT,BT1,"b"):


![images/EMT4Statistika-012.png](images/EMT4Statistika-012.png)

Define some colors for each party.


\>CP:=[rgb(0.5,0.5,0.5),red,yellow,green,rgb(0.8,0,0)];


Now we can plot the results of the 2009 election and the changes into one plot using figure.
We can add a vector of columns to each plot.


\>figure(2,1);  ...  
\>   figure(1); columnsplot(BW[6,3:7],P,color=CP); ...  
\>   figure(2); columnsplot(BW[6,3:7]-BW[5,3:7],P,color=CP);  ...  
\>   figure(0):


![images/EMT4Statistika-013.png](images/EMT4Statistika-013.png)

Data plots combine rows of statistical data in one plot.


\>J:=BW[,1]'; DP:=BW[,3:7]'; ...  
\>   dataplot(YT,BT',color=CP);  ...  
\>   labelbox(P,colors=CP,styles="[]",\>points,w=0.2,x=0.3,y=0.4):


![images/EMT4Statistika-014.png](images/EMT4Statistika-014.png)

A 3D columns plot shows rows of statistical data in form of columns. We provide labels for the
rows and the columns. angle is the viewing angle.


\>columnsplot3d(BT,scols=P,srows=YT, ...  
\>     angle=30°,ccols=CP):


![images/EMT4Statistika-015.png](images/EMT4Statistika-015.png)

Another representation is the mosaic plot. Note that the columns of the plot represent the
columns of the matrix here. Because of the length of the label CDU/CSU, we take a smaller
window than usual.


\>shrinkwindow(\>smaller);  ...  
\>   mosaicplot(BT',srows=YT,scols=P,color=CP,style="#"); ...  
\>   shrinkwindow():


![images/EMT4Statistika-016.png](images/EMT4Statistika-016.png)

We can also do a pie chart. Since black and yellow form a coalition, we reorder the elements.


\>i=[1,3,5,4,2]; piechart(BW[6,3:7][i],color=CP[i],lab=P[i]):


![images/EMT4Statistika-017.png](images/EMT4Statistika-017.png)

Here is another kind of plot.


\>starplot(normal(1,10)+4,lab=1:10,\>rays):


![images/EMT4Statistika-018.png](images/EMT4Statistika-018.png)

Some plots in plot2d are good for statics. Here is an impulse plot of random data, uniformly
distributed in [0,1].


\>plot2d(makeimpulse(1:10,random(1,10)),\>bar):


![images/EMT4Statistika-019.png](images/EMT4Statistika-019.png)

But for exponentially distributed data, we may need a logarithmic plot.


\>logimpulseplot(1:10,-log(random(1,10))\*10):


![images/EMT4Statistika-020.png](images/EMT4Statistika-020.png)

The function columnsplot() is easier to use, since it needs just a vector of values. Moreover,
it can set its labels to anything we want, we demonstrated this already in this tutorial.


Here is another application, where we count characters in a sentence and plot a statistics.


\>v=strtochar("the quick brown fox jumps over the lazy dog"); ...  
\>   w=ascii("a"):ascii("z"); x=getmultiplicities(w,v); ...  
\>   cw=[]; for k=w; cw=cw|char(k); end; ...  
\>   columnsplot(x,lab=cw,width=0.05):


![images/EMT4Statistika-021.png](images/EMT4Statistika-021.png)

It is also possible to manually set axes.


\>n=10; p=0.4; i=0:n; x=bin(n,i)\*p^i\*(1-p)^(n-i); ...  
\>   columnsplot(x,lab=i,width=0.05,<frame,<grid); ...  
\>   yaxis(0,0:0.1:1,style="-\>",\>left); xaxis(0,style="."); ...  
\>   label("p",0,0.25), label("i",11,0); ...  
\>   textbox(["Binomial distribution","with p=0.4"]):


![images/EMT4Statistika-022.png](images/EMT4Statistika-022.png)

The following is a way to plot the frequencies of numbers in a vector.


We create a vector of integer random numbers 1 to 6.


\>v:=intrandom(1,10,10)


    [8,  5,  8,  8,  6,  8,  8,  3,  5,  5]

Then extract the unique numbers in v.


\>vu:=unique(v)


    [3,  5,  6,  8]

And plot the frequencies in a columns plot.


\>columnsplot(getmultiplicities(vu,v),lab=vu,style="/"):


![images/EMT4Statistika-023.png](images/EMT4Statistika-023.png)

We want to demonstrate functions for the empirical distribution of values.


\>x=normal(1,20);


The function empdist(x,vs) needs a sorted array of values. So we have to sort x before we can
use it.


\>xs=sort(x);


Then we plot the empirical distribution and some density bars into one plot. Instead of a bar
plot for the distribution we use a sawtooth plot this time.


\>figure(2,1); ...  
\>   figure(1); plot2d("empdist",-4,4;xs); ...  
\>   figure(2); plot2d(histo(x,v=-4:0.2:4,<bar));  ...  
\>   figure(0):


![images/EMT4Statistika-024.png](images/EMT4Statistika-024.png)

A scatter plot is easy to do in Euler with the usual point plot. The
following graph shows that the X and X+Y are clearly positively
correlated.


\>x=normal(1,100); plot2d(x,x+rotright(x),\>points,style=".."):


![images/EMT4Statistika-025.png](images/EMT4Statistika-025.png)

Often, we wish to compare two samples of different distributions. This can be done with a
quantile-quantile-plot.


For a test, we try the student-t distribution and exponential distribution.


\>x=randt(1,1000,5); y=randnormal(1,1000,mean(x),dev(x)); ...  
\>   plot2d("x",r=6,style="--",yl="normal",xl="student-t",\>vertical); ...  
\>   plot2d(sort(x),sort(y),\>points,color=red,style="x",\>add):


![images/EMT4Statistika-026.png](images/EMT4Statistika-026.png)

The plot clearly shows that the normal distributed values tend to be smaller at the extreme
ends.


If we have two distributions of different size, we can expand the smaller one or shrink the
larger one. The following function is good for both. It takes the median values with
percentages between 0 and 1.


\>function medianexpand (x,n) := median(x,p=linspace(0,1,n-1));


Let us compare two equal distributions.


\>x=random(1000); y=random(400); ...  
\>   plot2d("x",0,1,style="--"); ...  
\>   plot2d(sort(medianexpand(x,400)),sort(y),\>points,color=red,style="x",\>add):


![images/EMT4Statistika-027.png](images/EMT4Statistika-027.png)

# Regression and Correlation

Linear regression can be done with the functions polyfit() or various fit functions.


For a start we find the regression line for univariate data with polyfit(x,y,1).


\>x=1:10; y=[2,3,1,5,6,3,7,8,9,8]; writetable(x'|y',labc=["x","y"])


             x         y
             1         2
             2         3
             3         1
             4         5
             5         6
             6         3
             7         7
             8         8
             9         9
            10         8

We want to compare non-weighted and weighted fits. First the coefficients of the linear fit.


\>p=polyfit(x,y,1)


    [0.733333,  0.812121]

Now the coefficients with a weight that emphasizes the last values.


\>w &= "exp(-(x-10)^2/10)"; pw=polyfit(x,y,1,w=w(x))


    [4.71566,  0.38319]

We put everything into one plot for the points and the regression lines, and for the weights
used.


\>figure(2,1);  ...  
\>   figure(1); statplot(x,y,"b",xl="Regression"); ...  
\>     plot2d("evalpoly(x,p)",\>add,color=blue,style="--"); ...  
\>     plot2d("evalpoly(x,pw)",5,10,\>add,color=red,style="--"); ...  
\>   figure(2); plot2d(w,1,10,\>filled,style="/",fillcolor=red,xl=w); ...  
\>   figure(0):


![images/EMT4Statistika-028.png](images/EMT4Statistika-028.png)

For another example we read a survey of students, their ages, the ages of their parents and
the number of siblings from a file.


This table contains "m" and "f" in the second column. We use the variable tok2 to set the
proper translations instead of letting readtable() collect the translations.


\>{MS,hd}:=readtable("table1.dat",tok2:=["m","f"]);  ...  
\>   writetable(MS,labc=hd,tok2:=["m","f"]);


        Person       Sex       Age    Mother    Father  Siblings
             1         m        29        58        61         1
             2         f        26        53        54         2
             3         m        24        49        55         1
             4         f        25        56        63         3
             5         f        25        49        53         0
             6         f        23        55        55         2
             7         m        23        48        54         2
             8         m        27        56        58         1
             9         m        25        57        59         1
            10         m        24        50        54         1
            11         f        26        61        65         1
            12         m        24        50        52         1
            13         m        29        54        56         1
            14         m        28        48        51         2
            15         f        23        52        52         1
            16         m        24        45        57         1
            17         f        24        59        63         0
            18         f        23        52        55         1
            19         m        24        54        61         2
            20         f        23        54        55         1

How do the ages depend on each other? A first impression comes from a pairwise scatterplot.


\>scatterplots(tablecol(MS,3:5),hd[3:5]):


![images/EMT4Statistika-029.png](images/EMT4Statistika-029.png)

It is clear that the age of the father and mother depend on each other. Let us determine and
plot the regression line.


\>cs:=MS[,4:5]'; ps:=polyfit(cs[1],cs[2],1)


    [17.3789,  0.740964]

This is obviously the wrong model. The regression line would be s=17+0.74t, where t is the age
of the mother and s the age of the father. The age difference may depend a little bit on the
age, but not that much.


Rather, we suspect a function like s=a+t. Then a is the mean of the s-t. It is the average age
difference between fathers and mothers.


\>da:=mean(cs[2]-cs[1])


    3.65

Let us plot this into one scatter plot.


\>plot2d(cs[1],cs[2],\>points);  ...  
\>   plot2d("evalpoly(x,ps)",color=red,style=".",\>add);  ...  
\>   plot2d("x+da",color=blue,\>add):


![images/EMT4Statistika-030.png](images/EMT4Statistika-030.png)

Here is a box plot of the two ages. This only shows, that the ages are different.


\>boxplot(cs,["mothers","fathers"]):


![images/EMT4Statistika-031.png](images/EMT4Statistika-031.png)

It is interesting that the difference in medians is not as large as the difference in means.


\>median(cs[2])-median(cs[1])


    1.5

The correlation coefficient suggests a positive correlation.


\>correl(cs[1],cs[2])


    0.7588307236

The correlation of the ranks is a measure for the same order in both vectors. It is also quite
positive.


\>rankcorrel(cs[1],cs[2])


    0.758925292358

# Creating new Functions

Of course, the EMT language can be used to program new functions. E.g., we define the
skewness function.


where m is the mean of x.


\>function skew (x:vector) ...


    m=mean(x);
    return sqrt(cols(x))*sum((x-m)^3)/(sum((x-m)^2))^(3/2);
    endfunction
</pre>
As you see, we can easily use the matrix language to get a very short
and efficient implementation. Let us try this function.


\>data=normal(20); skew(normal(10))


    -0.198710316203

Here is another function, called the Pearson skewness coefficient.


\>function skew1 (x) := 3\*(mean(x)-median(x))/dev(x)

\>skew1(data)


    -0.0801873249135

# Monte Carlo Simulation

Euler can be used to simulate random events. We have already seen simple examples above. Here
is another one, which simulates 1000 times 3 dice throws, and asks for the distribution of the
sums.


\>ds:=sum(intrandom(1000,3,6))';  fs=getmultiplicities(3:18,ds)


    [5,  17,  35,  44,  75,  97,  114,  116,  143,  116,  104,  53,  40,
    22,  13,  6]

We can plot this now.


\>columnsplot(fs,lab=3:18):


![images/EMT4Statistika-032.png](images/EMT4Statistika-032.png)

To determine the expected distribution is not so easy. We use an advanced recursion for this.


The following function counts the number of ways the number k can be represented as the sum of
n numbers in the range of 1 to m. It works recursively in an obvious way.


\>function map countways (k; n, m) ...


      if n==1 then return k>=1 && k<=m
      else
        sum=0; 
        loop 1 to m; sum=sum+countways(k-#,n-1,m); end;
        return sum;
      end;
    endfunction
</pre>
Here is the result for three throws of dices.


\>countways(5:25,5,5)


    [1,  5,  15,  35,  70,  121,  185,  255,  320,  365,  381,  365,  320,
    255,  185,  121,  70,  35,  15,  5,  1]

\>cw=countways(3:18,3,6)


    [1,  3,  6,  10,  15,  21,  25,  27,  27,  25,  21,  15,  10,  6,  3,
    1]

We add the expected values to the plot.


\>plot2d(cw/6^3\*1000,\>add); plot2d(cw/6^3\*1000,\>points,\>add):


![images/EMT4Statistika-033.png](images/EMT4Statistika-033.png)

For another simulation, the deviation of the mean value of n 0-1-normal distributed random
variables is 1/sqrt(n).


\>longformat; 1/sqrt(10)


    0.316227766017

Let us check this with a simulation. We produce 10000 times 10 random vectors.


\>M=normal(10000,10); dev(mean(M)')


    0.319493614817

\>plot2d(mean(M)',\>distribution):


![images/EMT4Statistika-034.png](images/EMT4Statistika-034.png)

The median of 10 0-1-normal distributed random numbers has a larger deviation.


\>dev(median(M)')


    0.374460271535

Since we can easily generate random walks, we can simulate the Wiener process. We take 1000
steps of 1000 processes. We then plot the standard deviation and the mean of the n-th step of
these processes together with the expected values in red.


\>n=1000; m=1000; M=cumsum(normal(n,m)/sqrt(m)); ...  
\>   t=(1:n)/n; figure(2,1); ...  
\>   figure(1); plot2d(t,mean(M')'); plot2d(t,0,color=red,\>add); ...  
\>   figure(2); plot2d(t,dev(M')'); plot2d(t,sqrt(t),color=red,\>add); ...  
\>   figure(0):


![images/EMT4Statistika-035.png](images/EMT4Statistika-035.png)

# Tests

Tests are an important tool in statistics. In Euler, many tests are implemented. All of these
tests returns the error that we accept if we reject the zero hypothesis.


For an example, we test dice throws for uniform distribution. At 600 throws, we got the
following values, which we plug into the chi-square test.


\>chitest([90,103,114,101,103,89],dup(100,6)')


    0.498830517952

The chi-square test also has a mode, which uses a Monte Carlo simulation to test the
statistics. The result should be almost the same. The parameter &gt;p interprets the y-vector as
a vector of probabilities.


\>chitest([90,103,114,101,103,89],dup(1/6,6)',\>p,\>montecarlo)


    0.526

This error is much too large. So we cannot reject uniform distribution. This does not prove
that our dice was fair. But we cannot reject our hypothesis.


Next we generate 1000 dice throws using the random number generator, and do the same test.


\>n=1000; t=random([1,n\*6]); chitest(count(t\*6,6),dup(n,6)')


    0.528028118442

Let us test for the mean value 100 with the t-test.


\>s=200+normal([1,100])\*10; ...  
\>   ttest(mean(s),dev(s),100,200)


    0.0218365848476

The function ttest() needs the mean value, the deviation, the number of data, and the mean
value to test for.


Now let us check two measurements for the same mean. We reject the hypothesis that they have
the same mean, if the result is &lt;0.05.


\>tcomparedata(normal(1,10),normal(1,10))


    0.38722000942

If we add a bias to one distribution, we get more rejections. Repeat this simulation several
times to see the effect.


\>tcomparedata(normal(1,10),normal(1,10)+2)


    5.60009101758e-07

In the next example, we generate 20 random dice throws 100 times and count the ones in it.
There must be 20/6=3.3 ones on average.


\>R=random(100,20); R=sum(R\*6<=1)'; mean(R)


    3.28

We now compare the number of ones with the binomial distribution. First we plot the
distribution of ones.


\>plot2d(R,distribution=max(R)+1,even=1,style="\\/"):


![images/EMT4Statistika-036.png](images/EMT4Statistika-036.png)

\>t=count(R,21);


Then we compute the expected values.


\>n=0:20; b=bin(20,n)\*(1/6)^n\*(5/6)^(20-n)\*100;


We have to collect several numbers to get categories, which are big enough.


\>t1=sum(t[1:2])|t[3:7]|sum(t[8:21]); ...  
\>   b1=sum(b[1:2])|b[3:7]|sum(b[8:21]);


The chi-square test rejects the hypothesis that our distribution is a binomial distribution,
if its result is &lt;0.05.


\>chitest(t1,b1)


    0.53921579764

The following example contains results of two groups of persons (male and female, say) voting
for one out of six parties.


\>A=[23,37,43,52,64,74;27,39,41,49,63,76];  ...  
\>     writetable(A,wc=6,labr=["m","f"],labc=1:6)


               1     2     3     4     5     6
         m    23    37    43    52    64    74
         f    27    39    41    49    63    76

We wish to test for independence of the votes from the sex. The chi^2 table test does this.
The result is way to large to reject independence. So we cannot say, if the voting depends on
the sex from these data.


\>tabletest(A)


    0.990701632326

The following is the expected table, if we assume the observed frequencies of voting.


\>writetable(expectedtable(A),wc=6,dc=1,labr=["m","f"],labc=1:6)


               1     2     3     4     5     6
         m  24.9  37.9  41.9  50.3  63.3  74.7
         f  25.1  38.1  42.1  50.7  63.7  75.3

We can compute the corrected contingency coefficient. Since it very close to 0, we conclude
that the voting does not depend on the sex.


\>contingency(A)


    0.0427225484717

# Some More Tests

Next we use a variance analysis (F-test) to test three samples of normally distributed data
for same mean value. The method is called ANOVA (analysis of variance). In Euler, the function
varanalysis() is used.


\>x1=[109,111,98,119,91,118,109,99,115,109,94]; mean(x1),


    106.545454545

\>x2=[120,124,115,139,114,110,113,120,117]; mean(x2),


    119.111111111

\>x3=[120,112,115,110,105,134,105,130,121,111]; mean(x3)


    116.3

\>varanalysis(x1,x2,x3)


    0.0138048221371

This means, we reject the hypothesis of same mean value. We do this with an error probability
of 1.3%.


There is also the median test, which rejects data samples with different mean distribution
testing the median of the united sample.


\>a=[56,66,68,49,61,53,45,58,54];

\>b=[72,81,51,73,69,78,59,67,65,71,68,71];

\>mediantest(a,b)


    0.0241724220052

Another test on equality is the rank test. It is much sharper than the median test.


\>ranktest(a,b)


    0.00199969612469

In the following example, both distributions have the same mean.


\>ranktest(random(1,100),random(1,50)\*3-1)


    0.129608141484

Let us now try to simulate two treatments a and b applied to different
persons.


\>a=[8.0,7.4,5.9,9.4,8.6,8.2,7.6,8.1,6.2,8.9];

\>b=[6.8,7.1,6.8,8.3,7.9,7.2,7.4,6.8,6.8,8.1];


The signum test decides, if a is better than b.


\>signtest(a,b)


    0.0546875

This is too much of an error. We cannot reject that a is as good as b.


The Wilcoxon test is sharper than this test, but relies on the quantitative value of the
differences.


\>wilcoxon(a,b)


    0.0296680599405

Let us try two more tests using generated series.


\>wilcoxon(normal(1,20),normal(1,20)-1)


    0.0068706451766

\>wilcoxon(normal(1,20),normal(1,20))


    0.275145971064

# Random Numbers

The following is a test for the random number generator. Euler uses a very good generator, so
we need not expect any problems.


First we generate ten millions of random numbers in [0,1].


\>n:=10000000; r:=random(1,n);


Next we count the distances between two numbers less than 0.05.


\>a:=0.05; d:=differences(nonzeros(r<a));


Finally, we plot the number of times, each distance occurred, and compare with the expected
value.


\>m=getmultiplicities(1:100,d); plot2d(m); ...  
\>     plot2d("n\*(1-a)^(x-1)\*a^2",color=red,\>add):


![images/EMT4Statistika-037.png](images/EMT4Statistika-037.png)

Clear the data.


\>remvalue n;


# Introduction for Users of the R Project

Clearly, EMT is not competing with R as a statistical package. However, there are many
statistical procedures and functions available in EMT too. So EMT may satisfy the basic needs.
After all, EMT comes with numerical packages and a computer algebra system.


This notebook is for you if you are familiar with R, but need to know the differences of the
syntax of EMT and R. We try to give an overview of obvious and less obvious things you need to
know.


Moreover, we look at ways to exchange data between the two systems.


Note that this is a work in progress.


# Basic Syntax

The first thing you learn in R is to make a vector. In EMT, the main difference is that the :
operator can take a step size. Moreover it has a low binding power.


\>n=10; 0:n/20:n-1


    [0,  0.5,  1,  1.5,  2,  2.5,  3,  3.5,  4,  4.5,  5,  5.5,  6,  6.5,
    7,  7.5,  8,  8.5,  9]

The c() function does not exist. It is possible to use vectors to concatenate things.


The following example is, like many others, from the "Interoduction to R" that comes with the
R project. If you read this PDF, you will find that I follow its path in this tutorial.


\>x=[10.4, 5.6, 3.1, 6.4, 21.7]; [x,0,x]


    [10.4,  5.6,  3.1,  6.4,  21.7,  0,  10.4,  5.6,  3.1,  6.4,  21.7]

The colon operator with step size of EMT is replaced by the function seq() in R. We can write
this function in EMT.


\>function seq(a,b,c) := a:b:c; ...  
\>   seq(0,-0.1,-1)


    [0,  -0.1,  -0.2,  -0.3,  -0.4,  -0.5,  -0.6,  -0.7,  -0.8,  -0.9,  -1]

The function rep() of R is not present in EMT. For vector input, it could be written as
follows.


\>function rep(x:vector,n:index) := flatten(dup(x,n)); ...  
\>   rep(x,2)


    [10.4,  5.6,  3.1,  6.4,  21.7,  10.4,  5.6,  3.1,  6.4,  21.7]

Note that "=" or ":=" is used for assignments. The "-&gt;" operator is used for units in EMT.


\>125km -\> " miles"


    77.6713990297 miles

The "&lt;-" operator for assignment is misleading anyway, and not a good idea of R. The following
will compare a and -4 in EMT.


\>a=2; a<-4


    0

In R, "a&lt;-4&lt;3" works, but "a&lt;-4&lt;-3" does not. I had similar ambiguities in EMT too, but tried
to eliminate them by and by.


EMT and R have vectors of boolean type. But in EMT, the numbers 0 and 1 are used to represent
false and true. In R, the values true and false can nevertheless used in ordinary arithmetic
just like in EMT.


\>x<5, %\*x


    [0,  0,  1,  0,  0]
    [0,  0,  3.1,  0,  0]

EMT throws errors or yields NAN depending on the flag "errors".


\>errors off; 0/0, isNAN(sqrt(-1)), errors on;


    NAN
    1

Strings are the same in R and EMT. Both are in the current locale, not in Unicode.


In R there are packages for Unicode. In EMT, a string can be Unicode string. A unicode string
can be translated to the local encoding and vice versa. Moreover, u"..." can contain HTML
entities.


\>u"&#169; Ren&eacut; Grothmann"


    Â© RenÃ© Grothmann

The following may or may not display correctly on your system as A with dot and dash above it.
It depends on the font you are using.


\>chartoutf([480])


    Ç 

The string concatenation is done with "+" or "|". It can include
numbers, which will print in the current format.


\>"pi = "+pi


    pi = 3.14159265359

# Indexing

Most of the time, this will work as in R.


But EMT will interpret negative indices from the back of the vector, while R interprets x[n]
as x without the n-th elements.


\>x, x[1:3], x[-2]


    [10.4,  5.6,  3.1,  6.4,  21.7]
    [10.4,  5.6,  3.1]
    6.4

The behavior of R can be achieved in EMT with drop().


\>drop(x,2)


    [10.4,  3.1,  6.4,  21.7]

Logical vectors are not treated differently as index in EMT, in contrast to R. You need to
extract the non-zero elements first in EMT.


\>x, x\>5, x[nonzeros(x\>5)]


    [10.4,  5.6,  3.1,  6.4,  21.7]
    [1,  1,  0,  1,  1]
    [10.4,  5.6,  6.4,  21.7]

Just as in R, the index vector can contain repetitions.


\>x[[1,2,2,1]]


    [10.4,  5.6,  5.6,  10.4]

But names for indices are not possible in EMT. For a statistical package, this may often be
necessary to ease access to elements of vectors.


To mimic this behavior, we can define a function as the following.


\>function sel (v,i,s) := v[indexof(s,i)]; ...  
\>   s=["first","second","third","fourth"]; sel(x,["first","third"],s)


    
    Trying to overwrite protected function sel!
    Error in:
    function sel (v,i,s) := v[indexof(s,i)]; ... ...
                 ^
    [10.4,  3.1]

# Data Types

EMT has more fixed data types than R. Obviously, in R there exist growing vectors. You can set
an empty numerical vector v and assign a value to the element v[17]. This is not possible in
EMT.


The following is a bit inefficient.


\>v=[]; for i=1 to 10000; v=v|i; end;


EMT will now construct a vector with v and i appended on the stack and copy that vector back
to the global variable v.


The more efficient pre-defines the vector.


\>v=zeros(10000); for i=1 to 10000; v[i]=i; end;


To change date types in EMT, you can use functions like complex().


\>complex(1:4)


    [ 1+0i ,  2+0i ,  3+0i ,  4+0i  ]

Conversions to strings is possible for elementary data types only. The current format is used
for simple string concatenation. But there are functions like print() or frac().


For vectors, you can easily write your own function.


\>function tostr (v) ...


    s="[";
    loop 1 to length(v);
       s=s+print(v[#],2,0);
       if #<length(v) then s=s+","; endif;
    end;
    return s+"]";
    endfunction
</pre>
\>tostr(linspace(0,1,10))


    [0.00,0.10,0.20,0.30,0.40,0.50,0.60,0.70,0.80,0.90,1.00]

For communication with Maxima, there exists a function convertmxm(), which can also be used to
format a vector for output.


\>convertmxm(1:10)


    [1,2,3,4,5,6,7,8,9,10]

For Latex the tex command can be used to obtain the Latex command.


\>tex(&[1,2,3])


    \left[ 1 , 2 , 3 \right] 

# Factors and Tables

In the introduction to R there is an example with so called factors.


The following is a list of the territories of 30 states.


\>austates = ["tas", "sa", "qld", "nsw", "nsw", "nt", "wa", "wa", ...  
\>   "qld", "vic", "nsw", "vic", "qld", "qld", "sa", "tas", ...  
\>   "sa", "nt", "wa", "vic", "qld", "nsw", "nsw", "wa", ...  
\>   "sa", "act", "nsw", "vic", "vic", "act"];


Assume, we have corresponding incomes in each state.


\>incomes = [60, 49, 40, 61, 64, 60, 59, 54, 62, 69, 70, 42, 56, ...  
\>   61, 61, 61, 58, 51, 48, 65, 49, 49, 41, 48, 52, 46, ...  
\>   59, 46, 58, 43];


Now, we want to compute the mean of incomes in the territories. Being a statistical program, R
has factor() and tappy() for this.


EMT can make this by finding the index of territories in the unique list of territories.


\>auterr=sort(unique(austates)); f=indexofsorted(auterr,austates)


    [6,  5,  4,  2,  2,  3,  8,  8,  4,  7,  2,  7,  4,  4,  5,  6,  5,  3,
    8,  7,  4,  2,  2,  8,  5,  1,  2,  7,  7,  1]

At that point, we can write our own loop function to do things for one factor only.


Or we can mimic the tapply() function in the following way.


\>function map tappl (i; f$:call, cat, x) ...


    u=sort(unique(cat));
    f=indexof(u,cat);
    return f$(x[nonzeros(f==indexof(u,i))]);
    endfunction
</pre>
It is a bit inefficient, since it computes The unique territories for each i, but it works.


\>tappl(auterr,"mean",austates,incomes)


    [44.5,  57.3333333333,  55.5,  53.6,  55,  60.5,  56,  52.25]

Note that it works for each vector of territories.


\>tappl(["act","nsw"],"mean",austates,incomes)


    [44.5,  57.3333333333]

Now, the statistical package of EMT defines tables just as in R. The functions readtable() and
writetable() can be used for input and output.


So we can print the average state income in the territories in a friendly way.


\>writetable(tappl(auterr,"mean",austates,incomes),labc=auterr,wc=7)


        act    nsw     nt    qld     sa    tas    vic     wa
       44.5  57.33   55.5   53.6     55   60.5     56  52.25

We can also try to mimic the behavior of R completely.


The factors should clearly be kept in a collection with the types and the categories (states
and territories in our example). For EMT, we add the pre-computed indices.


\>function makef (t) ...


    ## Factor data
    ## Returns a collection with data t, unique data, indices.
    ## See: tapply
    u=sort(unique(t));
    return {{t,u,indexofsorted(u,t)}};
    endfunction
</pre>
\>statef=makef(austates);


Now the third element of the collection will contain the indices.


\>statef[3]


    [6,  5,  4,  2,  2,  3,  8,  8,  4,  7,  2,  7,  4,  4,  5,  6,  5,  3,
    8,  7,  4,  2,  2,  8,  5,  1,  2,  7,  7,  1]

Now we can mimic tapply() in the following way. It will return a table as a collection of
table data and column headings.


\>function tapply (t:vector,tf,f$:call) ...


    ## Makes a table of data and factors
    ## tf : output of makef()
    ## See: makef
    uf=tf[2]; f=tf[3]; x=zeros(length(uf));
    for i=1 to length(uf);
       ind=nonzeros(f==i);
       if length(ind)==0 then x[i]=NAN;
       else x[i]=f$(t[ind]);
       endif;
    end;
    return {{x,uf}};
    endfunction
</pre>
We did not add much type checking here. The only precaution concerns categories (factors) with
no data. But one should check for the correct length of t and for the correctness of the
collection tf.


This table can be printed as a table with writetable().


\>writetable(tapply(incomes,statef,"mean"),wc=7)


        act    nsw     nt    qld     sa    tas    vic     wa
       44.5  57.33   55.5   53.6     55   60.5     56  52.25

# Arrays

EMT has only two dimensions for arrays. The data type is called a matrix. It would be easy to
write functions for higher dimensions or a C library for this, however.


R has more than two dimensions. In R the array is a vector with a dimension field.


In EMT, a vector is a matrix with one row. It can be made into a matrix with redim().


\>shortformat; X=redim(1:20,4,5)


            1         2         3         4         5 
            6         7         8         9        10 
           11        12        13        14        15 
           16        17        18        19        20 

Extraction of rows and columns, or sub-matrices, is much like in R.


\>X[,2:3]


            2         3 
            7         8 
           12        13 
           17        18 

However, in R it is possible to set a list of specific indices of the vector to a value. The
same is possible in EMT only with a loop.


\>function setmatrixvalue (M, i, j, v) ...


    loop 1 to max(length(i),length(j),length(v))
       M[i{#},j{#}] = v{#};
    end;
    endfunction
</pre>
We demonstrate this to show that matrices are passed by reference in EMT. If you do not want
to change the original matrix M, you need to copy it in the function.


\>setmatrixvalue(X,1:3,3:-1:1,0); X,


            1         2         0         4         5 
            6         0         8         9        10 
            0        12        13        14        15 
           16        17        18        19        20 

The outer product in EMT can only be done between vectors. It is automatic due to the matrix
language. One vector needs to be a column vector and the other a row vector.


\>(1:5)\*(1:5)'


            1         2         3         4         5 
            2         4         6         8        10 
            3         6         9        12        15 
            4         8        12        16        20 
            5        10        15        20        25 

In the introduction PDF for R there is an example, which computes the distribution of ab-cd
for a,b,c,d chosen from 0 to n randomly. The solution in R is form a 4-dimensional matrix and
run table() over it.


Of course, this can be achieved with a loop. But loops are not effective in EMT or R. In EMT,
we could write the loop in C and that would be the quickest solution.


But we want to mimic the behavior of R. For this, we need to flatten the multiplications ab
and make a matrix of ab-cd.


\>a=0:6; b=a'; p=flatten(a\*b); q=flatten(p-p'); ...  
\>   u=sort(unique(q)); f=getmultiplicities(u,q); ...  
\>   statplot(u,f,"h"):


![images/EMT4Statistika-038.png](images/EMT4Statistika-038.png)

Besides the exact multiplicities, EMT can compute frequencies in
vectors.


\>getfrequencies(q,-50:10:50)


    [0,  23,  132,  316,  602,  801,  333,  141,  53,  0]

The most easy way to plot this as a distribution is the following.


\>plot2d(q,distribution=11):


![images/EMT4Statistika-039.png](images/EMT4Statistika-039.png)

But it is also possible to pre-compute the count in chosen intervals beforehand. Of course,
the following uses getfrequencies() internally.


Since the histo() function returns frequencies, we need to scale these so that the integral
under the bar graph is 1.


\>{x,y}=histo(q,v=-55:10:55); y=y/sum(y)/differences(x); ...  
\>   plot2d(x,y,\>bar,style="/"):


![images/EMT4Statistika-040.png](images/EMT4Statistika-040.png)

# Lists

EMT has two sorts of lists. One is a global list which is mutable, and the other is a list
type which is immutable. We do not care about global lists here.


The immutable list type is called a collection in EMT. It behaves like a structure in C, but
the elements are just numbered and not named.


\>L={{"Fred","Flintstone",40,[1990,1992]}}


    Fred
    Flintstone
    40
    [1990,  1992]

Currently the elements do not have names, though names can be set for special purposes. They
are accessed by numbers.


\>(L[4])[2]


    1992

# File Input and Output (Reading and Writing Data)

You will often want to import a matrix of data from other sources to EMT. This tutorial tells
you about the many ways to achieve this. Simple functions are writematrix() and readmatrix().


Let us demonstrate how to read and write a vector of reals to a file.


\>a=random(1,100); mean(a), dev(a),


    0.49815
    0.28037

To write the data to a file, we use the function writematrix().


Since this introduction is most likely in a directory, where the user has no write access, we
write the data to the user home directory. For own notebooks, this is not necessary, since the
data file will be written into the same directory.


\>filename="test.dat";


Now we write the column vector a' to the file. This yields one number in each line of the
file.


\>writematrix(a',filename);


To read the data, we use readmatrix().


\>a=readmatrix(filename)';


And remove the file.


\>fileremove(filename);

\>mean(a), dev(a),


    0.49815
    0.28037

The functions writematrix() or writetable() can be configured for other languages.


E.g., if you have an Indonesian system (decimal point with comma), your Excel needs values
with decimal commas separated by semicolons in a csv (the default is comma separated values)
file. The following file "test.csv" should appear on your cuurent folder.


\>filename="test.csv"; ...  
\>   writematrix(random(5,3),file=filename,separator=",");


You can now open this file with an Indonesian Excel directly.


\>fileremove(filename);


Sometimes we have strings with tokens like the following.


\>s1:="f m m f m m m f f f m m f";  ...  
\>   s2:="f f f m m f f";


To tokenize this, we define a vector of tokens.


\>tok:=["f","m"]


    f
    m

Then we can count the number of times each token appears in the string, and put the result
into a table.


\>M:=getmultiplicities(tok,strtokens(s1))\_ ...  
\>     getmultiplicities(tok,strtokens(s2));


Write the table with the token headers.


\>writetable(M,labc=tok,labr=1:2,wc=8)


                   f       m
           1       6       7
           2       5       2

For statics, EMT can read and write tables.


\>file="test.dat"; open(file,"w"); ...  
\>   writeln("A,B,C"); writematrix(random(3,3)); ...  
\>   close();


The file looks like this.


\>printfile(file)


    A,B,C
    0.7003664386138074,0.1875530821001213,0.3262339279660414
    0.5926249243193858,0.1522927283984059,0.368140583062521
    0.8065535209872989,0.7265910840408142,0.7332619844597152
    

The function readtable() in its simplest form can read this and return a collection of values
and heading lines.


\>L=readtable(file,\>list);


This collection can be printed with writetable() to the notebook, or to a file.


\>writetable(L,wc=10,dc=5)


             A         B         C
       0.70037   0.18755   0.32623
       0.59262   0.15229   0.36814
       0.80655   0.72659   0.73326

The matrix of values is the first element of L. Note that mean() in EMT computes the mean
values of the rows of a matrix.


\>mean(L[1])


      0.40472 
      0.37102 
      0.75547 

# CSV Files

First, let us write a matrix into a file. For the output, we generate a file in the current
working directory. 


\>file="test.csv";  ...  
\>   M=random(3,3); writematrix(M,file);


Here is the content of this file.


\>printfile(file)


    0.8221197733097619,0.821531098722547,0.7771240608094004
    0.8482947121863489,0.3237767724883862,0.6501422353377985
    0.1482301827518109,0.3297459716109594,0.6261901074210923
    

This CVS can be opened on English systems into Excel by a double click. If you get such a file
on a German system, you need to import the data into Excel taking care of the decimal dot.


But the decimal dot is the default format for EMT too. You can read a matrix from a file with
readmatrix().


\>readmatrix(file)


      0.82212   0.82153   0.77712 
      0.84829   0.32378   0.65014 
      0.14823   0.32975   0.62619 

It is possible to write several matrices to one file. The open() command can open a file for
writing with the "w" parameter. The default is "r" for reading.


\>open(file,"w"); writematrix(M); writematrix(M'); close();


The matrices are separated by a blank line. To read the matrices, open the file and call
readmatrix() several times.


\>open(file); A=readmatrix(); B=readmatrix(); A==B, close();


            1         0         0 
            0         1         0 
            0         0         1 

In Excel or similar spreadsheets, you can export a matrix as CSV (comma separated values). In
Excel 2007, use "save as" and "other formats", then select "CSV". Make sure, the current table
contains only data you wish to export.


Here is an example.


\>printfile("excel-data.csv")


    0;1000;1000
    1;1051,271096;1072,508181
    2;1105,170918;1150,273799
    3;1161,834243;1233,67806
    4;1221,402758;1323,129812
    5;1284,025417;1419,067549
    6;1349,858808;1521,961556
    7;1419,067549;1632,31622
    8;1491,824698;1750,6725
    9;1568,312185;1877,610579
    10;1648,721271;2013,752707

As you can see, my German system has used a semicolon as separator and a decimal comma. You
can can change this in the system settings or in Excel, but it is not necessary for reading
the matrix into EMT.


The easiest way to read this into Euler is readmatrix(). All commas are replaced by dots with
the parameter &gt;comma. For English CSV, simply omit this parameter.


\>M=readmatrix("excel-data.csv",\>comma)


            0      1000      1000 
            1    1051.3    1072.5 
            2    1105.2    1150.3 
            3    1161.8    1233.7 
            4    1221.4    1323.1 
            5      1284    1419.1 
            6    1349.9      1522 
            7    1419.1    1632.3 
            8    1491.8    1750.7 
            9    1568.3    1877.6 
           10    1648.7    2013.8 

Let us plot this.


\>plot2d(M'[1],M'[2:3],\>points,color=[red,green]'):


![images/EMT4Statistika-041.png](images/EMT4Statistika-041.png)

There are more elementary ways to read data from a file. You can open the file and read the
numbers line by line. The function getvectorline() will read numbers from a line of data. By
default, it expects a decimal dot. But it can also use a decimal comma, if you call
setdecimaldot(",") before you use this function.


The following function is an example for this. It will stop at the end of the file or an empty
line.


\>function myload (file) ...


    open(file);
    M=[];
    repeat
       until eof();
       v=getvectorline(3);
       if length(v)>0 then M=M_v; else break; endif;
    end;
    return M;
    close(file);
    endfunction
</pre>
\>myload(file)


      0.82212   0.82153   0.77712 
      0.84829   0.32378   0.65014 
      0.14823   0.32975   0.62619 

It would also be possible to read all numbers in that file with getvector().


\>open(file); v=getvector(10000); close(); redim(v[1:9],3,3)


      0.82212   0.82153   0.77712 
      0.84829   0.32378   0.65014 
      0.14823   0.32975   0.62619 

Thus it is very easy to save a vector of values, one value in each line and read back this
vector.


\>v=random(1000); mean(v)


    0.50303

\>writematrix(v',file); mean(readmatrix(file)')


    0.50303

# Using Tables

Tables can be used to read or write numerical data. For an example, we write a table with
row and column headers to a file.


\>file="test.tab"; M=random(3,3);  ...  
\>   open(file,"w");  ...  
\>   writetable(M,separator=",",labc=["one","two","three"]);  ...  
\>   close(); ...  
\>   printfile(file)


    one,two,three
          0.09,      0.39,      0.86
          0.39,      0.86,      0.71
           0.2,      0.02,      0.83

This can be imported into Excel.


To read the file in EMT, we use readtable().


\>{M,headings}=readtable(file,\>clabs); ...  
\>   writetable(M,labc=headings)


           one       two     three
          0.09      0.39      0.86
          0.39      0.86      0.71
           0.2      0.02      0.83

# Analyzing a Line

You could even evaluate each line by hand. Suppose, we have a line of the following format.


\>line="2020-11-03,Tue,1'114.05"


    2020-11-03,Tue,1'114.05

First we can tokenize the line.


\>vt=strtokens(line)


    2020-11-03
    Tue
    1'114.05

Then we can evaluate each element of the line using appropriate evaluations.


\>day(vt[1]),  ...  
\>   indexof(["mon","tue","wed","thu","fri","sat","sun"],tolower(vt[2])),  ...  
\>   strrepl(vt[3],"'","")()


    7.3816e+05
    2
    1114

Using regular expressions, it is possible to extract almost any information from a line of
data.


Assume we have the following line an HTML document.


\>line="<tr\><td\>1145.45</td\><td\>5.6</td\><td\>-4.5</td\><tr\>"


    &lt;tr&gt;&lt;td&gt;1145.45&lt;/td&gt;&lt;td&gt;5.6&lt;/td&gt;&lt;td&gt;-4.5&lt;/td&gt;&lt;tr&gt;

To extract this, we use a regular expression, which searches for


 - a closing bracket &gt;,  
 - any string not containing brackets with a sub-match "(...)",  
 - an opening and a closing bracket using the shortest solution,  
 - again any string not containing brackets,  
 - and an opening bracket &lt;.  

Regular expressions are somewhat difficult to learn but very powerful.


\>{pos,s,vt}=strxfind(line,"\>([^<\>]+)<.+?\>([^<\>]+)<");


The result is the position of the match, the matched string, and a vector of strings for
sub-matches.


\>for k=1:length(vt); vt[k](), end;


    1145.5
    5.6

Here is a function, which reads all numerical items between &lt;td&gt; and
&lt;/td&gt;.


\>function readtd (line) ...


    v=[]; cp=0;
    repeat
       {pos,s,vt}=strxfind(line,"<td.*?>(.+?)</td>",cp);
       until pos==0;
       if length(vt)>0 then v=v|vt[1]; endif;
       cp=pos+strlen(s);
    end;
    return v;
    endfunction
</pre>
\>readtd(line+"<td\>non-numerical</td\>")


    1145.45
    5.6
    -4.5
    non-numerical

# Reading from the Web

A web site or a file with an URL can be opened in EMT and can be read line by line.


In the example, we read the current version from the EMT site. We use regular expression to
scan for "Version ..." in a heading.


\>function readversion () ...


    urlopen("http://www.euler-math-toolbox.de/Programs/Changes.html");
    repeat
      until urleof();
      s=urlgetline();
      k=strfind(s,"Version ",1);
      if k>0 then substring(s,k,strfind(s,"<",k)-1), break; endif;
    end;
    urlclose();
    endfunction
</pre>
\>readversion


    Version 2024-01-12

# Input and Output of Variables

You can write a variable in the form of an Euler definition to a file or to the command line.


\>writevar(pi,"mypi");


    mypi = 3.141592653589793;

For a test, we generate an Euler file in the work directory of EMT.


\>file="test.e"; ...  
\>   writevar(random(2,2),"M",file); ...  
\>   printfile(file,3)


    M = [ ..
    0.5991820585590205, 0.7960280262224293;
    0.5167243983231363, 0.2996684599070898];

We can now load the file. It will define the matrix M.


\>load(file); show M,


    M = 
      0.59918   0.79603 
      0.51672   0.29967 

By the way, if writevar() is used on a variable, it will print the variable definition with
the name of this variable.


\>writevar(M); writevar(inch$)


    M = [ ..
    0.5991820585590205, 0.7960280262224293;
    0.5167243983231363, 0.2996684599070898];
    inch$ = 0.0254;

We can also open a new file or append to an existing file. In the example we append to the
previously generated file.


\>open(file,"a"); ...  
\>   writevar(random(2,2),"M1"); ...  
\>   writevar(random(3,1),"M2"); ...  
\>   close();

\>load(file); show M1; show M2;


    M1 = 
      0.30287   0.15372 
       0.7504   0.75401 
    M2 = 
      0.27213 
     0.053211 
      0.70249 

To remove any files use fileremove().


\>fileremove(file);


A row vector in a file does not need commas, if each number is in a new line. Let us generate
such a file, writing every line one by one with writeln().


\>open(file,"w"); writeln("M = ["); ...  
\>   for i=1 to 5; writeln(""+random()); end; ...  
\>   writeln("];"); close(); ...  
\>   printfile(file)


    M = [
    0.344851384551
    0.0807510017715
    0.876519562911
    0.754157709472
    0.688392638934
    ];

\>load(file); M


    [0.34485,  0.080751,  0.87652,  0.75416,  0.68839]

