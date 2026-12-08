# Kalkulus dengan EMT
Materi Kalkulus mencakup di antaranya:


* 
Fungsi (fungsi aljabar, trigonometri, eksponensial, logaritma, komposisi fungsi)

* 
Limit Fungsi,

* 
Turunan Fungsi,

* 
Integral Tak Tentu,

* 
Integral Tentu dan Aplikasinya,

* 
Barisan dan Deret (kekonvergenan barisan dan deret).


EMT (bersama Maxima) dapat digunakan untuk melakukan semua perhitungan di dalam kalkulus, baik secara numerik maupun analitik
(eksak).


## Mendefinisikan Fungsi

Terdapat beberapa cara mendefinisikan fungsi pada EMT, yakni:


* 
Menggunakan format nama_fungsi := rumus fungsi (untuk fungsi numerik),

* 
Menggunakan format nama_fungsi &amp;= rumus fungsi (untuk fungsi simbolik, namun dapat dihitung secara numerik),

* 
Menggunakan format nama_fungsi &amp;&amp;= rumus fungsi (untuk fungsi simbolik murni, tidak dapat dihitung langsung),

* 
Fungsi sebagai program EMT.


Setiap format harus diawali dengan perintah function (bukan sebagai ekspresi).


Berikut adalah adalah beberapa contoh cara mendefinisikan fungsi:


\>function f(x) := 2\*x^2+exp(sin(x)) // fungsi numerik

\>f(0), f(1), f(pi)


    1
    4.31977682472
    20.7392088022

\>f(a) // tidak dapat dihitung nilainya


    Variable or function a not found.
    Error in:
    f(a) // tidak dapat dihitung nilainya ...
       ^

Silakan Anda plot kurva fungsi di atas!


Berikutnya kita definisikan fungsi:


\>function g(x) := sqrt(x^2-3\*x)/(x+1)

\>g(3)


    0

\>g(0)


    0

\>g(1) // kompleks, tidak dapat dihitung oleh fungsi numerik


    Floating point error!
    Error in sqrt
    Try "trace errors" to inspect local variables after errors.
    g:
        useglobal; return sqrt(x^2-3*x)/(x+1) 
    Error in:
    g(1) // kompleks, tidak dapat dihitung oleh fungsi numerik ...
        ^

Silakan Anda plot kurva fungsi di atas!


\>f(g(5)) // komposisi fungsi


    2.20920171961

\>g(f(5))


    0.950898070639

\>function h(x) := f(g(x)) // definisi komposisi fungsi 

\>h(5) // sama dengan f(g(5))


    2.20920171961

Silakan Anda plot kurva fungsi komposisi fungsi f dan g:


dan


bersama-sama kurva fungsi f dan g dalam satu bidang koordinat.


\>f(0:10) // nilai-nilai f(0), f(1), f(2), ..., f(10)


    [1,  4.31978,  10.4826,  19.1516,  32.4692,  50.3833,  72.7562,
    99.929,  130.69,  163.51,  200.58]

\>fmap(0:10) // sama dengan f(0:10), berlaku untuk semua fungsi


    [1,  4.31978,  10.4826,  19.1516,  32.4692,  50.3833,  72.7562,
    99.929,  130.69,  163.51,  200.58]

\>gmap(200:210)


    [0.987534,  0.987596,  0.987657,  0.987718,  0.987778,  0.987837,
    0.987896,  0.987954,  0.988012,  0.988069,  0.988126]

Misalkan kita akan mendefinisikan fungsi


Fungsi tersebut tidak dapat didefinisikan sebagai fungsi numerik secara "inline" menggunakan
format :=, melainkan didefinisikan sebagai program. Perhatikan, kata "map" digunakan agar fungsi
dapat menerima vektor sebagai input, dan hasilnya berupa vektor. Jika tanpa kata "map" fungsinya
hanya dapat menerima input satu nilai.


\>function map f(x) ...


      if x>0 then return x^3
      else return x^2
      endif;
    endfunction
</pre>
\>f(1)


    1

\>f(-2)


    4

\>f(-5:5)


    [25,  16,  9,  4,  1,  0,  1,  8,  27,  64,  125]

\>aspect(1.5); plot2d("f(x)",-5,5):

\>function f(x) &= 2\*E^x // fungsi simbolik


    
                                        x
                                     2 E
    

\>function f(a) &= 2\*E^a // nilai fungsi secara simbolik


    
                                        a
                                     2 E
    

\>f(E) // nilai fungsi berupa bilangan desimal


    30.308524483

\>f(E), &float(%)


    30.308524483
    
                              30.30852448295852
    

\>function g(x) &= 3\*x+1


    
                                   3 x + 1
    

\>function h(x) &= f(g(x)) // komposisi fungsi


    
                                     3 x + 1
                                  2 E
    

\>plot2d("h(x)",-1,1):


# Latihan

Bukalah buku Kalkulus. Cari dan pilih beberapa (paling sedikit 5 fungsi berbeda
tipe/bentuk/jenis) fungsi dari buku tersebut, kemudian definisikan fungsi-fungsi tersebut dan
komposisinya di EMT pada baris-baris perintah berikut (jika perlu tambahkan lagi). Untuk setiap
fungsi, hitung beberapa nilainya, baik untuk satu nilai maupun vektor. Gambar grafik
fungsi-fungsi tersebut dan komposisi-komposisi 2 fungsi.


Juga, carilah fungsi beberapa (dua) variabel. Lakukan hal sama seperti di atas.


\>function f(x) := x^2+2\*x+1

\>function g(x) := 2\*x+3

\>function h(x) := sin(x)

\>function p(x) := E^x

\>function q(x) := ln(x)

\>f(2)


    9

\>g(2)


    7

\>h(pi/2)


    1

\>p(1)


    2.71828182846

\>q(E)


    1

\>f(-2:1:2)


    [1,  0,  1,  4,  9]

\>g(-2:1:2)


    [-1,  1,  3,  5,  7]

\>h(0:pi/4:pi)


    [0,  0.707107,  1,  0.707107,  0]

\>p(0:1:4)


    [1,  2.71828,  7.38906,  20.0855,  54.5982]

\>q(1:1:5)


    [0,  0.693147,  1.09861,  1.38629,  1.60944]

\>function fg(x) := f(g(x))

\>function gf(x) := g(f(x))

\>fg(2)


    64

\>gf(2)


    21

\>plot2d("f",-5,5):

\>plot2d("g",-5,5):

\>plot2d("h",-pi,pi):

\>plot2d("p",-3,3):

\>plot2d("q",0.1,5):

\>plot2d("fg",-3,3):

\>plot2d("gf",-3,3):


\>function F(x,y) := x^2+y^2

\>function G(x,y) := x\*y+2\*x-y

\>F(1,2)


    5

\>F(2,3)


    13

\>G(1,2)


    2

\>G(2,3)


    7

\>plot3d("F",-3,3,-3,3):

\>plot3d("G",-3,3,-3,3):


TURUNAN FUNGSI


Turunan merupakan konsep dasar dalam kalkulus yang digunakan untuk
mengetahui tingkat perubahan suatu fungsi terhadap variabelnya.
Turunan pertama juga menunjukkan gradien garis singgung suatu kurva


Contoh soal:


Tentukan turunan pertama dari fungsi:


\>&diff(x^3-4\*x^2+5\*x-2,x)


    
                                   2
                                3 x  - 8 x + 5
    

Berdasarkan perhitungan menggunakan EMT, turunan fungsi




Dengan demikian, EMT dapat digunakan untuk menghitung turunan fungsi
secara simbolik sehingga hasil perhitugan lebih cepat dan akurat.


# Menghitung Limit

Perhitungan limit pada EMT dapat dilakukan dengan menggunakan fungsi
Maxima, yakni "limit". Fungsi "limit" dapat digunakan untuk menghitung
limit fungsi dalam bentuk ekspresi maupun fungsi yang sudah
didefinisikan sebelumnya. Nilai limit dapat dihitung pada sebarang
nilai atau pada tak hingga (-inf, minf, dan inf). Limit kiri dan limit
kanan juga dapat dihitung, dengan cara memberi opsi "plus" atau
"minus". Hasil limit dapat berupa nilai, "und" (tak definisi), "ind"
(tak tentu namun terbatas), "infinity" (kompleks tak hingga).


Perhatikan beberapa contoh berikut. Perhatikan cara menampilkan
perhitungan secara lengkap, tidak hanya menampilkan hasilnya saja.


\> ...  
\>  
\>&showev('limit(sqrt(x^2-3\*x)/(x+1),x,inf))


    
                                        2
                                  sqrt(x  - 3 x)
                         limit    -------------- = 1
                         x -&gt; inf     x + 1
    

\>&limit((x^3-13\*x^2+51\*x-63)/(x^3-4\*x^2-3\*x+18),x,3)


    
                                       4
                                     - -
                                       5
    

maxima: 'limit((x^3-13*x^2+51*x-63)/(x^3-4*x^2-3*x+18),x,3)=limit((x^3-13*x^2+51*x-63)/(x^3-4*x^2-3*x+18),x,3)


Fungsi tersebut diskontinu di titik x=3. Berikut adalah grafik
fungsinya.


\>aspect(1.5); plot2d("(x^3-13\*x^2+51\*x-63)/(x^3-4\*x^2-3\*x+18)",0,4); plot2d(3,-4/5,\>points,style="ow",\>add):

\>$limit(2\*x\*sin(x)/(1-cos(x)),x,0)


maxima: 'limit(2*x*sin(x)/(1-cos(x)),x,0)=limit(2*x*sin(x)/(1-cos(x)),x,0)


Fungsi tersebut diskontinu di titik x=0. Berikut adalah grafik
fungsinya.


\>plot2d("2\*x\*sin(x)/(1-cos(x))",-pi,pi); plot2d(0,4,\>points,style="ow",\>add):

\>&limit(cot(7\*h)/cot(5\*h),h,0)


    
                                      5
                                      -
                                      7
    

maxima: showev('limit(cot(7*h)/cot(5*h),h,0))


Fungsi tersebut juga diskontinu (karena tidak terdefinisi) di x=0.
Berikut adalah grafiknya.


\>plot2d("cot(7\*x)/cot(5\*x)",-0.001,0.001); plot2d(0,5/7,\>points,style="ow",\>add):

\>&showev('limit(((x/8)^(1/3)-1)/(x-8),x,8))


    
                                     1/3
                                    x
                                    ---- - 1
                                     2         1
                             limit  -------- = --
                             x -&gt; 8  x - 8     24
    

Tunjukkan limit tersebut dengan grafik, seperti contoh-contoh
sebelumnya.


\>&showev('limit(1/(2\*x-1),x,0))


    
                                       1
                             limit  ------- = - 1
                             x -&gt; 0 2 x - 1
    

Tunjukkan limit tersebut dengan grafik, seperti contoh-contoh
sebelumnya.


\>&showev('limit((x^2-3\*x-10)/(x-5),x,5))


    
                                   2
                                  x  - 3 x - 10
                           limit  ------------- = 7
                           x -&gt; 5     x - 5
    

Tunjukkan limit tersebut dengan grafik, seperti contoh-contoh
sebelumnya.


\>&showev('limit(sqrt(x^2+x)-x,x,inf))


    
                                       2             1
                       limit    (sqrt(x  + x) - x) = -
                       x -&gt; inf                      2
    

Tunjukkan limit tersebut dengan grafik, seperti contoh-contoh
sebelumnya.


\>&showev('limit(abs(x-1)/(x-1),x,1,minus))


    
                                  mabs(x - 1)
                          limit   ----------- = - 1
                          x -&gt; 1-    x - 1
    

Hitung limit di atas untuk x menuju 1 dari kanan.


Tunjukkan limit tersebut dengan grafik, seperti contoh-contoh
sebelumnya.


\>&showev('limit(sin(x)/x,x,0))


    
                                     sin(x)
                              limit  ------ = 1
                              x -&gt; 0   x
    

\>plot2d("sin(x)/x",-pi,pi); plot2d(0,1,\>points,style="ow",\>add):

\>&showev('limit(sin(x^3)/x,x,0))


    
                                          3
                                     sin(x )
                              limit  ------- = 0
                              x -&gt; 0    x
    

Tunjukkan limit tersebut dengan grafik, seperti contoh-contoh
sebelumnya.


\>&showev('limit(log(x), x, minf))


    
                         limit     log(x) = infinity
                         x -&gt; minf
    

\>&showev('limit((-2)^x,x, inf))


    
                                        x
                          limit    (- 2)  = infinity
                          x -&gt; inf
    

\>&showev('limit(t-sqrt(2-t),t,2,minus))


    
                        limit   (t - sqrt(2 - t)) = 2
                        t -&gt; 2-
    

\>&showev('limit(t-sqrt(2-t),t,2,plus))


    
                        limit   (t - sqrt(2 - t)) = 2
                        t -&gt; 2+
    

\>&showev('limit(t-sqrt(2-t),t,5,plus)) // Perhatikan hasilnya


    
                  limit   (t - sqrt(2 - t)) = 5 - sqrt(3) I
                  t -&gt; 5+
    

\>plot2d("x-sqrt(2-x)",0,2):

\>&showev('limit((x^2-9)/(2\*x^2-5\*x-3),x,3))


    
                                      2
                                     x  - 9       6
                          limit  -------------- = -
                          x -&gt; 3    2             7
                                 2 x  - 5 x - 3
    

Tunjukkan limit tersebut dengan grafik, seperti contoh-contoh
sebelumnya.


\>&showev('limit((1-cos(x))/x,x,0))


    
                                   1 - cos(x)
                            limit  ---------- = 0
                            x -&gt; 0     x
    

Tunjukkan limit tersebut dengan grafik, seperti contoh-contoh
sebelumnya.


\>&showev('limit((x^2+abs(x))/(x^2-abs(x)),x,0))


    
                                            2
                                 mabs(x) + x
                          limit  ------------ = - 1
                          x -&gt; 0  2
                                 x  - mabs(x)
    

Tunjukkan limit tersebut dengan grafik, seperti contoh-contoh
sebelumnya.


\>&showev('limit((1+1/x)^x,x,inf))


    
                                      1     x
                            limit    (- + 1)  = E
                            x -&gt; inf  x
    

\>plot2d("(1+1/x)^x",0,1000):

\>&showev('limit((1+k/x)^x,x,inf))


    
                                      k     x    k
                            limit    (- + 1)  = E
                            x -&gt; inf  x
    

\>&howev('limit((1+x)^(1/x),x,0))


    
                                               1/x
                           howev(limit  (x + 1)   )
                                 x -&gt; 0
    

Tunjukkan limit tersebut dengan grafik, seperti contoh-contoh
sebelumnya.


\>&showev('limit((x/(x+k))^x,x,inf))


    
                                       x   x    - k
                           limit    (-----)  = E
                           x -&gt; inf  x + k
    

\>&showev('limit((E^x-E^2)/(x-2),x,2))


    
                                     x    2
                                    E  - E     2
                             limit  ------- = E
                             x -&gt; 2  x - 2
    

Tunjukkan limit tersebut dengan grafik, seperti contoh-contoh
sebelumnya.


\>&showev('limit(sin(1/x),x,0))


    
                                        1
                             limit  sin(-) = ind
                             x -&gt; 0     x
    

\>&showev('limit(sin(1/x),x,inf))


    
                                          1
                             limit    sin(-) = 0
                             x -&gt; inf     x
    

\>plot2d("sin(1/x)",-0.001,0.001):


# Latihan

Bukalah buku Kalkulus. Cari dan pilih beberapa (paling sedikit 5
fungsi berbeda tipe/bentuk/jenis) fungsi dari buku tersebut, kemudian
definisikan di EMT pada baris-baris perintah berikut (jika perlu
tambahkan lagi). Untuk setiap fungsi, hitung nilai limit fungsi
tersebut di beberapa nilai dan di tak hingga. Gambar grafik fungsi
tersebut untuk mengkonfirmasi nilai-nilai limit tersebut.


\>f1 &= x^2+3\*x+2


    
                                  2
                                 x  + 3 x + 2
    

\>&limit(f1,x,1)


    
                                      6
    

\>&limit(f1,x,2)


    
                                      12
    

\>function f1(x) := x^2+3\*x+2

\>plot2d("f1",-5,5):

\>f2 &= (x^2-1)/(x-1)


    
                                     2
                                    x  - 1
                                    ------
                                    x - 1
    

\>&limit(f2,x,1)


    
                                      2
    

\>&limit(f2,x,2)


    
                                      3
    

\>function f2(x) := (x^2-1)/(x-1)

\>plot2d("f2",-5,5):

\>f3 &= sqrt(x)


    
                                   sqrt(x)
    

\>&limit (f3,x,4)


    
                                      2
    

\>&limit(f3,x,9)


    
                                      3
    

\>function f3(x) := sqrt(x)

\>plot2d("f3",0,10):


# Turunan Fungsi

Definisi turunan:


Berikut adalah contoh-contoh menentukan turunan fungsi dengan
menggunakan definisi turunan (limit).


\>&showev('limit(((x+h)^2-x^2)/h,h,0)) // turunan x^2


    
                                        2    2
                                 (x + h)  - x
                          limit  ------------- = 2 x
                          h -&gt; 0       h
    

\>p &= expand((x+h)^2-x^2)|simplify; &p //pembilang dijabarkan dan disederhanakan


    
                                           2
                                  2 h x + h
    

\>q &=ratsimp(p/h); &q // ekspresi yang akan dihitung limitnya disederhanakan


    
                                   2 x + h
    

\>&limit(q,h,0) // nilai limit sebagai turunan


    
                                     2 x
    

\>&showev('limit(((x+h)^n-x^n)/h,h,0)) // turunan x^n


    
                                     n    n
                              (x + h)  - x       n - 1
                       limit  ------------- = n x
                       h -&gt; 0       h
    

Mengapa hasilnya seperti itu? Tuliskan atau tunjukkan bahwa hasil
limit tersebut benar, sehingga benar turunan fungsinya benar.  Tulis
penjelasan Anda di komentar ini.


Sebagai petunjuk, ekspansikan (x+h)^n dengan menggunakan teorema
binomial.


\>&showev('limit((sin(x+h)-sin(x))/h,h,0)) // turunan sin(x)


    
                            sin(x + h) - sin(x)
                     limit  ------------------- = cos(x)
                     h -&gt; 0          h
    

Mengapa hasilnya seperti itu? Tuliskan atau tunjukkan bahwa hasil
limit tersebut


benar, sehingga benar turunan fungsinya benar.  Tulis penjelasan Anda
di komentar ini.


Sebagai petunjuk, ekspansikan sin(x+h) dengan menggunakan rumus jumlah
dua sudut.


\>&showev('limit((log(x+h)-log(x))/h,h,0)) // turunan log(x)


    
                               log(x + h) - log(x)   1
                        limit  ------------------- = -
                        h -&gt; 0          h            x
    

Mengapa hasilnya seperti itu? Tuliskan atau tunjukkan bahwa hasil
limit tersebut


benar, sehingga benar turunan fungsinya benar.  Tulis penjelasan Anda
di komentar ini.


Sebagai petunjuk, gunakan sifat-sifat logaritma dan hasil limit pada
bagian sebelumnya di atas.


\>&showev('limit((1/(x+h)-1/x)/h,h,0)) // turunan 1/x


    
                                    1     1
                                  ----- - -
                                  x + h   x     1
                           limit  --------- = - --
                           h -&gt; 0     h          2
                                                x
    

\>&showev('limit((E^(x+h)-E^x)/h,h,0)) // turunan f(x)=e^x


    Answering "Is x an integer?" with "integer"
    Answering "Is x an integer?" with "integer"
    Answering "Is x an integer?" with "integer"
    Answering "Is x an integer?" with "integer"
    Answering "Is x an integer?" with "integer"
    Maxima is asking
    Acceptable answers are: yes, y, Y, no, n, N, unknown, uk
    Is x an integer?
    
    Use assume!
    Error in:
    &amp;showev('limit((E^(x+h)-E^x)/h,h,0)) // turunan f(x)=e^x ...
                                         ^

Maxima bermasalah dengan limit:


Oleh karena itu diperlukan trik khusus agar hasilnya benar.


\> ...  
\>   &showev('limit((E^h-1)/h,h,0))


    
                                      h
                                     E  - 1
                              limit  ------ = 1
                              h -&gt; 0   h
    

\>&showev('factor(E^(x+h)-E^x))


    
                              x + h    x      h       x
                      factor(E      - E ) = (E  - 1) E
    

\>&showev('limit(factor((E^(x+h)-E^x)/h),h,0)) // turunan f(x)=e^x


    
                                    h
                                   E  - 1   x    x
                           (limit  ------) E  = E
                            h -&gt; 0   h
    

\>function f(x) &= x^x


    
                                       x
                                      x
    

\>&showev('limit(f(x),x,0))


    
                                        x
                                limit  x  = 1
                                x -&gt; 0
    

Silakan Anda gambar kurva


\>function f(x) := x^x

\>plot2d("f",0.1,5):

\>&showev('limit((f(x+h)-f(x))/h,h,0)) // turunan f(x)=x^x


    
                                   x + h    x
                            (x + h)      - x
                     limit  ----------------- = infinity
                     h -&gt; 0         h
    

Di sini Maxima juga bermasalah terkait limit:


Dalam hal ini diperlukan asumsi nilai x.


\>&assume(x\>0); &showev('limit((f(x+h)-f(x))/h,h,0)) // turunan f(x)=x^x


    
                                x + h    x
                         (x + h)      - x     x
                  limit  ----------------- = x  (log(x) + 1)
                  h -&gt; 0         h
    

Mengapa hasilnya seperti itu? Tuliskan atau tunjukkan bahwa hasil limit tersebut benar, sehingga benar turunan fungsinya benar.
Tulis penjelasan Anda di komentar ini.


\>&forget(x\>0) // jangan lupa, lupakan asumsi untuk kembali ke semula


    
                                   [x &gt; 0]
    

\>&forget(x<0)


    
                                   [x &lt; 0]
    

\>&facts()


    
                                      []
    

\>&showev('limit((asin(x+h)-asin(x))/h,h,0)) // turunan arcsin(x)


    
                        asin(x + h) - asin(x)        1
                 limit  --------------------- = ------------
                 h -&gt; 0           h                       2
                                                sqrt(1 - x )
    

Mengapa hasilnya seperti itu? Tuliskan atau tunjukkan bahwa hasil limit tersebut benar, sehingga
benar turunan fungsinya benar. Tulis penjelasan Anda di komentar ini.


\>&showev('limit((tan(x+h)-tan(x))/h,h,0)) // turunan tan(x)


    
                            tan(x + h) - tan(x)      1
                     limit  ------------------- = -------
                     h -&gt; 0          h               2
                                                  cos (x)
    

Mengapa hasilnya seperti itu? Tuliskan atau tunjukkan bahwa hasil limit tersebut benar, sehingga
benar turunan fungsinya benar. Tulis penjelasan Anda di komentar ini.


\>function f(x) &= sinh(x) // definisikan f(x)=sinh(x)


    
                                   sinh(x)
    

\>function df(x) &= limit((f(x+h)-f(x))/h,h,0); &df(x) // df(x) = f'(x)


    
                                - x   2 x
                               E    (E    + 1)
                               ---------------
                                      2
    

Hasilnya adalah cosh(x), karena


\>plot2d(["f(x)","df(x)"],-pi,pi,color=[blue,red]):

\>function f(x) &= sin(3\*x^5+7)^2


    
                                   2    5
                                sin (3 x  + 7)
    

\>diff(f,3), diffc(f,3)


    1198.32948904
    1198.72863721

Apakah perbedaan diff dan diffc?


\>&showev('diff(f(x),x))


    
            d      2    5             4        5             5
            -- (sin (3 x  + 7)) = 30 x  cos(3 x  + 7) sin(3 x  + 7)
            dx
    

\>&% with x=3


    
                d      2    5
            %at(-- (sin (3 x  + 7)), x = 3) = 2430 cos(736) sin(736)
                dx
    

\>&float(%)


    
                 1.0
                d         2      5
            %at(----- (sin (3.0 x  + 7.0)), x = 3.0) = 1198.728637211748
                  1.0
                dx
    

\>plot2d(f,0,3.1):

\>function f(x) &=5\*cos(2\*x)-2\*x\*sin(2\*x) // mendifinisikan fungsi f


    
                          5 cos(2 x) - 2 x sin(2 x)
    

\>function df(x) &=diff(f(x),x) // fd(x) = f'(x)


    
                         - 12 sin(2 x) - 4 x cos(2 x)
    

\>&'f(1)=f(1), &float(f(1)), &'f(2)=f(2), &float(f(2)) // nilai f(1) dan f(2)


    
                          f(1) = 5 cos(2) - 2 sin(2)
    
    
                             - 3.899329036387075
    
    
                          f(2) = 5 cos(4) - 4 sin(4)
    
    
                             - 0.2410081230863468
    

\>xp=solve("df(x)",1,2,0) // solusi f'(x)=0 pada interval [1, 2]


    1.35822987384

\>df(xp), f(xp) // cek bahwa f'(xp)=0 dan nilai ekstrim di titik tersebut


    0
    -5.67530133759

\>plot2d(["f(x)","df(x)"],0,2\*pi,color=[blue,red]): //grafik fungsi dan turunannya


Perhatikan titik-titik "puncak" grafik y=f(x) dan nilai turunan pada saat grafik fungsinya mencapai titik "puncak" tersebut.


# Latihan

Bukalah buku Kalkulus. Cari dan pilih beberapa (paling sedikit 5 fungsi berbeda tipe/bentuk/jenis) fungsi dari buku tersebut,
kemudian definisikan di EMT pada baris-baris perintah berikut (jika perlu tambahkan lagi). Untuk setiap fungsi, tentukan turunannya
dengan menggunakan definisi turunan (limit), menggunakan perintah diff, dan secara manual (langkah demi langkah yang dihitung dengan
Maxima) seperti contoh-contoh di atas. Gambar grafik fungsi asli dan fungsi turunannya pada sumbu koordinat yang sama.


\>function f1(x) &= x^3-4\*x^2+5\*x-2


    
                              3      2
                             x  - 4 x  + 5 x - 2
    

\>&showev('limit((f1(x+h)-f1(x))/h,h,0))


    
                          3            2    3      2
                   (x + h)  - 4 (x + h)  - x  + 4 x  + 5 (x + h) - 5 x
            limit  --------------------------------------------------- = 
            h -&gt; 0                          h
                                                               2
                                                            3 x  - 8 x + 5
    

\>&diff(f1(x),x)


    
                                   2
                                3 x  - 8 x + 5
    

\>&expand((x+h)^3-4\*(x+h)^2+5\*(x+h)-2)


    
             3        2      2      2                    3      2
            x  + 3 h x  - 4 x  + 3 h  x - 8 h x + 5 x + h  - 4 h  + 5 h
                                                                       - 2
    

\>&expand(((x+h)^3-4\*(x+h)^2+5\*(x+h)-2-(x^3-4\*x^2+5\*x-2))/h)


    
                         2                  2
                      3 x  + 3 h x - 8 x + h  - 4 h + 5
    

\>&limit(((x+h)^3-4\*(x+h)^2+5\*(x+h)-2-(x^3-4\*x^2+5\*x-2))/h,h,0)


    
                                   2
                                3 x  - 8 x + 5
    

\>function f1graf(x) &= x^3-4\*x^2+5\*x-2

\>function d1graf(x) := 3\*x^2-8\*x+5

\>plot2d(["f1graf","d1graf"],-3,5):

\>function f2(x) &= (x+2)/(x+1)


    
                                    x + 2
                                    -----
                                    x + 1
    

\>&showev('limit((f2(x+h)-f2(x))/h,h,0))


    
                         x + h + 2   x + 2
                         --------- - -----
                         x + h + 1   x + 1          1
                  limit  ----------------- = - ------------
                  h -&gt; 0         h              2
                                               x  + 2 x + 1
    

\>&diff(f2(x),x)


    
                                 1      x + 2
                               ----- - --------
                               x + 1          2
                                       (x + 1)
    

\>&expand(((x+h+2)/(x+h+1)-(x+2)/(x+1))/h)


    
                 x              2            x         2          1
            ------------ + ------------ - ------- - ------- + ---------
                   2              2       h x + h   h x + h   x + h + 1
            h x + h  + h   h x + h  + h
    

\>&limit(((x+h+2)/(x+h+1)-(x+2)/(x+1))/h,h,0)


    
                                       1
                                - ------------
                                   2
                                  x  + 2 x + 1
    

\>function f2graf(x) := (x+2)/(x+1)

\>function d2graf(x) := -1/(x+1)^2

\>plot2d(["f2graf","d2graf"],-5,5):

\>function f3(x) &= sqrt(x+1)


    
                                 sqrt(x + 1)
    

\>&showev('limit((f3(x+h)-f3(x))/h,h,0))


    
                    sqrt(x + h + 1) - sqrt(x + 1)         1
             limit  ----------------------------- = -------------
             h -&gt; 0               h                 2 sqrt(x + 1)
    

\>&diff(f3(x),x)


    
                                      1
                                -------------
                                2 sqrt(x + 1)
    

\>&expand((sqrt(x+h+1)-sqrt(x+1))/h)


    
                        sqrt(x + h + 1)   sqrt(x + 1)
                        --------------- - -----------
                               h               h
    

\>&limit((sqrt(x+h+1)-sqrt(x+1))/h,h,0)


    
                                      1
                                -------------
                                2 sqrt(x + 1)
    

\>function f3graf(x) := sqrt(x+1)

\>function d3graf(x) := 1/(2\*sqrt(x+1))

\>plot2d(["f3graf","d3graf"],0,10):

\>function f4(x) &= sin(x)


    
                                    sin(x)
    

\>&showev('limit((f4(x+h)-f4(x))/h,h,0))


    
                            sin(x + h) - sin(x)
                     limit  ------------------- = cos(x)
                     h -&gt; 0          h
    

\>&diff(f4(x),x)


    
                                    cos(x)
    

\>&expand((sin(x+h)-sin(x))/h)


    
                             sin(x + h)   sin(x)
                             ---------- - ------
                                 h          h
    

\>&limit((sin(x+h)-sin(x))/h,h,0)


    
                                    cos(x)
    

\>function f4graf(x) := sin(x)

\>function d4graf(x) := cos(x)

\>plot2d(["f4graf","d4graf"],-2\*pi,2\*pi):

\>function f5(x) &= exp(x)


    
                                       x
                                      E
    

\>&showev('limit(factor((E^(x+h)-E^x)/h),h,0))


    
                                    h
                                   E  - 1   x    x
                           (limit  ------) E  = E
                            h -&gt; 0   h
    

\>&diff(f5(x),x)


    
                                       x
                                      E
    

\>&expand((exp(x+h)-exp(x))/h)


    
                                  x + h    x
                                 E        E
                                 ------ - --
                                   h      h
    

\>&limit((E^h-1)/h,h,0)

\>function f5graf(x) := E^x

\>function d5graf(x) := E^x

\>plot2d(["f5graf","d5graf"],-2,2):


# Integral

EMT dapat digunakan untuk menghitung integral, baik integral tak tentu maupun
integral tentu. Untuk integral tak tentu (simbolik) sudah tentu EMT menggunakan
Maxima, sedangkan untuk perhitungan integral tentu EMT sudah menyediakan beberapa
fungsi yang mengimplementasikan algoritma kuadratur (perhitungan integral tentu
menggunakan metode numerik).


Pada notebook ini akan ditunjukkan perhitungan integral tentu dengan menggunakan
Teorema Dasar Kalkulus:


Fungsi untuk menentukan integral adalah integrate. Fungsi ini dapat digunakan untuk
menentukan, baik integral tentu maupun tak tentu (jika fungsinya memiliki
antiderivatif). Untuk perhitungan integral tentu fungsi integrate menggunakan metode
numerik (kecuali fungsinya tidak integrabel, kita tidak akan menggunakan metode ini).


\>&showev('integrate(x^n,x))


    Answering "Is n equal to -1?" with "no"
    
                               /          n + 1
                               [  n      x
                               I x  dx = ------
                               ]         n + 1
                               /
    

\>&showev('integrate(1/(1+x),x))


    
                           /
                           [   1
                           I ----- dx = log(x + 1)
                           ] x + 1
                           /
    

\>&showev('integrate(1/(1+x^2),x))


    
                            /
                            [   1
                            I ------ dx = atan(x)
                            ]  2
                            / x  + 1
    

\>&showev('integrate(1/sqrt(1-x^2),x))


    
                         /
                         [      1
                         I ------------ dx = asin(x)
                         ]           2
                         / sqrt(1 - x )
    

\>&showev('integrate(sin(x),x,0,pi))


    
                               pi
                              /
                              [
                              I   sin(x) dx = 2
                              ]
                              /
                               0
    

\>plot2d("sin(x)",0,2\*pi):

\>&showev('integrate(sin(x),x,a,b))


    
                         b
                        /
                        [
                        I  sin(x) dx = cos(a) - cos(b)
                        ]
                        /
                         a
    

\>&showev('integrate(x^n,x,a,b))


    Answering "Is n positive, negative or zero?" with "positive"
    
                           b
                          /           n + 1    n + 1
                          [   n      b        a
                          I  x  dx = ------ - ------
                          ]          n + 1    n + 1
                          /
                           a
    

\>&showev('integrate(x^2\*sqrt(2\*x+1),x))


    
            /                                7/2            5/2
            [  2                    (2 x + 1)      (2 x + 1)
            I x  sqrt(2 x + 1) dx = ------------ - ------------
            ]                            28             10
            /
                                                                       3/2
                                                              (2 x + 1)
                                                            + ------------
                                                                   12
    

\>&showev('integrate(x^2\*sqrt(2\*x+1),x,0,2))


    
                     2
                    /                           5/2
                    [   2                    2 5       2
                    I  x  sqrt(2 x + 1) dx = ------ - ---
                    ]                          21     105
                    /
                     0
    

\>&ratsimp(%)


    
                      2
                     /                           7/2
                     [   2                    2 5    - 2
                     I  x  sqrt(2 x + 1) dx = ----------
                     ]                           105
                     /
                      0
    

\>&showev('integrate((sin(sqrt(x)+a)\*E^sqrt(x))/sqrt(x),x,0,pi^2))


    
               2
             pi
            /                      sqrt(x)
            [    sin(sqrt(x) + a) E
            I    ------------------------- dx = 
            ]             sqrt(x)
            /
             0
                                         pi                 pi
                                     (- E   - 1) sin(a) + (E   + 1) cos(a)
    

\>&factor(%)


    
               2
             pi
            /                      sqrt(x)
            [    sin(sqrt(x) + a) E
            I    ------------------------- dx = 
            ]             sqrt(x)
            /
             0
                                                 pi
                                             (- E   - 1) (sin(a) - cos(a))
    

\>function map f(x) &= E^(-x^2)


    
                                        2
                                     - x
                                    E
    

\>&showev('integrate(f(x),x))


    
                         /     2
                         [  - x       sqrt(pi) erf(x)
                         I E     dx = ---------------
                         ]                   2
                         /
    

Fungsi f tidak memiliki antiturunan, integralnya masih memuat integral lain.


Kita tidak dapat menggunakan teorema Dasar kalkulus untuk menghitung integral tentu fungsi tersebut jika semua batasnya berhingga.
Dalam hal ini dapat digunakan metode numerik (rumus kuadratur).


Misalkan kita akan menghitung:


maxima: 'integrate(f(x),x,0,pi)


\>x=0:0.1:pi-0.1; plot2d(x,f(x+0.1),\>bar); plot2d("f(x)",0,pi,\>add):


Integral tentu


maxima: 'integrate(f(x),x,0,pi)


dapat dihampiri dengan jumlah luas persegi-persegi panjang di bawah kurva y=f(x)
tersebut. Langkah-langkahnya adalah sebagai berikut.


\>t &= makelist(a,a,0,pi-0.1,0.1); // t sebagai list untuk menyimpan nilai-nilai x

\>fx &= makelist(f(t[i]+0.1),i,1,length(t)); // simpan nilai-nilai f(x)

\>// jangan menggunakan x sebagai list, kecuali Anda pakar Maxima!


Hasilnya adalah:


maxima: 'integrate(f(x),x,0,pi) = 0.1*sum(fx[i],i,1,length(fx))


Jumlah tersebut diperoleh dari hasil kali lebar sub-subinterval (=0.1) dan jumlah nilai-nilai f(x) untuk
x = 0.1, 0.2, 0.3, ..., 3.2.


\>0.1\*sum(f(x+0.1)) // cek langsung dengan perhitungan numerik EMT


    0.836219610253

Untuk mendapatkan nilai integral tentu yang mendekati nilai sebenarnya, lebar
sub-intervalnya dapat diperkecil lagi, sehingga daerah di bawah kurva tertutup
semuanya, misalnya dapat digunakan lebar subinterval 0.001. (Silakan dicoba!)


Meskipun Maxima tidak dapat menghitung integral tentu fungsi tersebut untuk
batas-batas yang berhingga, namun integral tersebut dapat dihitung secara eksak jika
batas-batasnya tak hingga. Ini adalah salah satu keajaiban di dalam matematika, yang
terbatas tidak dapat dihitung secara eksak, namun yang tak hingga malah dapat
dihitung secara eksak.


\>&showev('integrate(f(x),x,0,inf))


    
                            inf
                           /        2
                           [     - x       sqrt(pi)
                           I    E     dx = --------
                           ]                  2
                           /
                            0
    

Tunjukkan kebenaran hasil di atas!


Berikut adalah contoh lain fungsi yang tidak memiliki antiderivatif, sehingga integral tentunya hanya
dapat dihitung dengan metode numerik.


\>function f(x) &= x^x


    
                                       x
                                      x
    

\>&showev('integrate(f(x),x,0,1))


    
                              1          1
                             /          /
                             [   x      [   x
                             I  x  dx = I  x  dx
                             ]          ]
                             /          /
                              0          0
    

\>x=0:0.1:1-0.01; plot2d(x,f(x+0.01),\>bar); plot2d("f(x)",0,1,\>add):


Maxima gagal menghitung integral tentu tersebut secara langsung menggunakan perintah
integrate. Berikut kita lakukan seperti contoh sebelumnya untuk mendapat hasil atau
pendekatan nilai integral tentu tersebut.


\>t &= makelist(a,a,0,1-0.01,0.01);

\>fx &= makelist(f(t[i]+0.01),i,1,length(t));


maxima: 'integrate(f(x),x,0,1) = 0.01*sum(fx[i],i,1,length(fx))


Apakah hasil tersebut cukup baik? perhatikan gambarnya.


\>function f(x) &= sin(3\*x^5+7)^2


    
                                   2    5
                                sin (3 x  + 7)
    

\>integrate(f,0,1)


    0.542581176074

\>&showev('integrate(f(x),x,0,1))


    
             1                           1              pi
            /                      gamma(-) sin(14) sin(--)
            [     2    5                 5              10
            I  sin (3 x  + 7) dx = ------------------------
            ]                                  1/5
            /                              10 6
             0
           4/5                  1          4/5                  1
     - (((6    gamma_incomplete(-, 6 I) + 6    gamma_incomplete(-, - 6 I))
                                5                               5
                 4/5                    1
     sin(14) + (6    I gamma_incomplete(-, 6 I)
                                        5
        4/5                    1                       pi
     - 6    I gamma_incomplete(-, - 6 I)) cos(14)) sin(--) - 60)/120
                               5                       10
    

\>&float(%)


    
             1.0
            /
            [       2      5
            I    sin (3.0 x  + 7.0) dx = 
            ]
            /
             0.0
    0.09820784258795788 - 0.008333333333333333
     (0.3090169943749474 (0.1367372182078336
     (4.192962712629476 I gamma__incomplete(0.2, 6.0 I)
     - 4.192962712629476 I gamma__incomplete(0.2, - 6.0 I))
     + 0.9906073556948704 (4.192962712629476 gamma__incomplete(0.2, 6.0 I)
     + 4.192962712629476 gamma__incomplete(0.2, - 6.0 I))) - 60.0)
    

\>&showev('integrate(x\*exp(-x),x,0,1)) // Integral tentu (eksak)


    
                           1
                          /
                          [     - x             - 1
                          I  x E    dx = 1 - 2 E
                          ]
                          /
                           0
    

# Aplikasi Integral Tentu

\>plot2d("x^3-x",-0.1,1.1); plot2d("-x^2",\>add);  ...  
\>   b=solve("x^3-x+x^2",0.5); x=linspace(0,b,200); xi=flipx(x); ...  
\>   plot2d(x|xi,x^3-x|-xi^2,\>filled,style="|",fillcolor=1,\>add): // Plot daerah antara 2 kurva

\>a=solve("x^3-x+x^2",0), b=solve("x^3-x+x^2",1) // absis titik-titik potong kedua kurva


    0
    0.61803398875

\>integrate("(-x^2)-(x^3-x)",a,b) // luas daerah yang diarsir


    0.0758191713542

Hasil tersebut akan kita bandingkan dengan perhitungan secara analitik.


\>a &= solve((-x^2)-(x^3-x),x); &a // menentukan absis titik potong kedua kurva secara eksak


    
                      - sqrt(5) - 1      sqrt(5) - 1
                 [x = -------------, x = -----------, x = 0]
                            2                 2
    

\>&showev('integrate(-x^2-x^3+x,x,0,(sqrt(5)-1)/2)) // Nilai integral secara eksak


    
                  sqrt(5) - 1
                  -----------
                       2
                 /                                       3/2
                 [                3    2           13 - 5
                 I            (- x  - x  + x) dx = ---------
                 ]                                    24
                 /
                  0
    

\>&float(%)


    
             0.6180339887498949
            /
            [                           3        2
            I                   (- 1.0 x  - 1.0 x  + x) dx = 
            ]
            /
             0.0
                                                       0.07581917135421037
    

## Panjang Kurva

Hitunglah panjang kurva berikut ini dan luas daerah di dalam kurva tersebut.


dengan


\>t=linspace(0,2pi,1000); r=1+sin(3\*t)/2; x=r\*cos(t); y=r\*sin(t); ...  
\>   plot2d(x,y,\>filled,fillcolor=red,style="/",r=1.5): // Kita gambar kurvanya terlebih dahulu

\>function r(t) &= 1+sin(3\*t)/2; &'r(t)=r(t)


    
            r([0, 0.01, 0.02, 0.03, 0.04, 0.05, 0.06, 0.07, 0.08, 0.09, 
    0.1, 0.11, 0.12, 0.13, 0.14, 0.15, 0.16, 0.17, 0.18, 0.19, 0.2, 0.21, 
    0.2200000000000001, 0.2300000000000001, 0.2400000000000001, 
    0.2500000000000001, 0.2600000000000001, 0.2700000000000001, 
    0.2800000000000001, 0.2900000000000001, 0.3000000000000001, 
    0.3100000000000001, 0.3200000000000001, 0.3300000000000001, 
    0.3400000000000001, 0.3500000000000001, 0.3600000000000002, 
    0.3700000000000002, 0.3800000000000002, 0.3900000000000002, 
    0.4000000000000002, 0.4100000000000002, 0.4200000000000002, 
    0.4300000000000002, 0.4400000000000002, 0.4500000000000002, 
    0.4600000000000002, 0.4700000000000003, 0.4800000000000003, 
    0.4900000000000003, 0.5000000000000002, 0.5100000000000002, 
    0.5200000000000002, 0.5300000000000002, 0.5400000000000003, 
    0.5500000000000003, 0.5600000000000003, 0.5700000000000003, 
    0.5800000000000003, 0.5900000000000003, 0.6000000000000003, 
    0.6100000000000003, 0.6200000000000003, 0.6300000000000003, 
    0.6400000000000003, 0.6500000000000004, 0.6600000000000004, 
    0.6700000000000004, 0.6800000000000004, 0.6900000000000004, 
    0.7000000000000004, 0.7100000000000004, 0.7200000000000004, 
    0.7300000000000004, 0.7400000000000004, 0.7500000000000004, 
    0.7600000000000005, 0.7700000000000005, 0.7800000000000005, 
    0.7900000000000005, 0.8000000000000005, 0.8100000000000005, 
    0.8200000000000005, 0.8300000000000005, 0.8400000000000005, 
    0.8500000000000005, 0.8600000000000005, 0.8700000000000006, 
    0.8800000000000006, 0.8900000000000006, 0.9000000000000006, 
    0.9100000000000006, 0.9200000000000006, 0.9300000000000006, 
    0.9400000000000006, 0.9500000000000006, 0.9600000000000006, 
    0.9700000000000006, 0.9800000000000006, 0.9900000000000007]) = 
    [1, 1.014997750101248, 1.029982003239722, 1.044939274599006, 
    1.05985610364446, 1.0747190662368, 1.089514786712912, 
    1.10422994992305, 1.118851313213567, 1.133365718344415, 
    1.14776010333067, 1.162021514197434, 1.176137116637545, 
    1.190094207561581, 1.203880226529785, 1.217482767055615, 
    1.230889587770742, 1.244088623441454, 1.257067995826556, 
    1.269816024366985, 1.282321236697518, 1.294572378971135, 
    1.306558425986717, 1.318268591110984, 1.329692335985737, 
    1.340819380011667, 1.351639709600205, 1.362143587185071, 
    1.37232155998543, 1.382164468512753, 1.391663454813742, 
    1.400809970441889, 1.409595784150499, 1.41801298930026, 
    1.426054010974682, 1.433711612797009, 1.440978903442474, 
    1.447849342840024, 1.454316748057942, 1.460375298868068, 
    1.466019542983613, 1.471244400965849, 1.476045170795258, 
    1.480417532103036, 1.484357550059133, 1.48786167891333, 
    1.49092676518618, 1.493550050506925, 1.495729174095843, 
    1.49746217488879, 1.498747493302027, 1.499583972635738, 
    1.499970860114983, 1.499907807567145, 1.499394871735262, 
    1.498432514226959, 1.497021601099038, 1.495163402078079, 
    1.492859589417777, 1.490112236394023, 1.486923815439098, 
    1.483297195916649, 1.479235641539457, 1.474742807432315, 
    1.469822736842662, 1.464479857501934, 1.458718977640905, 
    1.4525452816626, 1.44596432547669, 1.438982031499539, 
    1.431604683324436, 1.423838920066784, 1.415691730389341, 
    1.407170446212898, 1.398282736118043, 1.38903659844396, 
    1.379440354090461, 1.369502639029735, 1.359232396534563, 
    1.348638869129968, 1.337731590275575, 1.326520375786132, 
    1.315015314997945, 1.303226761689157, 1.29116532476204, 
    1.278841858695708, 1.26626745377781, 1.253453426124026, 
    1.240411307494323, 1.227152834915152, 1.213689940116914, 
    1.200034738796209, 1.186199519712527, 1.172196733629194, 
    1.158038982108526, 1.143739006171271, 1.129309674830555, 
    1.114763973510631, 1.100114992360884, 1.085375914475572]
    

\>function fx(t) &= r(t)\*cos(t); &'fx(t)=fx(t)


    
            fx([0, 0.01, 0.02, 0.03, 0.04, 0.05, 0.06, 0.07, 0.08, 0.09, 
    0.1, 0.11, 0.12, 0.13, 0.14, 0.15, 0.16, 0.17, 0.18, 0.19, 0.2, 0.21, 
    0.2200000000000001, 0.2300000000000001, 0.2400000000000001, 
    0.2500000000000001, 0.2600000000000001, 0.2700000000000001, 
    0.2800000000000001, 0.2900000000000001, 0.3000000000000001, 
    0.3100000000000001, 0.3200000000000001, 0.3300000000000001, 
    0.3400000000000001, 0.3500000000000001, 0.3600000000000002, 
    0.3700000000000002, 0.3800000000000002, 0.3900000000000002, 
    0.4000000000000002, 0.4100000000000002, 0.4200000000000002, 
    0.4300000000000002, 0.4400000000000002, 0.4500000000000002, 
    0.4600000000000002, 0.4700000000000003, 0.4800000000000003, 
    0.4900000000000003, 0.5000000000000002, 0.5100000000000002, 
    0.5200000000000002, 0.5300000000000002, 0.5400000000000003, 
    0.5500000000000003, 0.5600000000000003, 0.5700000000000003, 
    0.5800000000000003, 0.5900000000000003, 0.6000000000000003, 
    0.6100000000000003, 0.6200000000000003, 0.6300000000000003, 
    0.6400000000000003, 0.6500000000000004, 0.6600000000000004, 
    0.6700000000000004, 0.6800000000000004, 0.6900000000000004, 
    0.7000000000000004, 0.7100000000000004, 0.7200000000000004, 
    0.7300000000000004, 0.7400000000000004, 0.7500000000000004, 
    0.7600000000000005, 0.7700000000000005, 0.7800000000000005, 
    0.7900000000000005, 0.8000000000000005, 0.8100000000000005, 
    0.8200000000000005, 0.8300000000000005, 0.8400000000000005, 
    0.8500000000000005, 0.8600000000000005, 0.8700000000000006, 
    0.8800000000000006, 0.8900000000000006, 0.9000000000000006, 
    0.9100000000000006, 0.9200000000000006, 0.9300000000000006, 
    0.9400000000000006, 0.9500000000000006, 0.9600000000000006, 
    0.9700000000000006, 0.9800000000000006, 0.9900000000000007]) = 
    [1, 1.014947000636657, 1.029776013705529, 1.044469087191079, 
    1.059008331806833, 1.073375947255439, 1.087554248364218, 
    1.101525691055367, 1.11527289811021, 1.128778684687222, 
    1.142026083553954, 1.154998369993414, 1.16767908634602, 
    1.180052066148761, 1.192101457833886, 1.203811747950136, 
    1.215167783870255, 1.226154795949382, 1.236758419099762, 
    1.246964713748154, 1.256760186143285, 1.266131807981756, 
    1.275067035321848, 1.283553826755846, 1.29158066081265, 
    1.29913655256367, 1.306211069406282, 1.312794346000405, 
    1.318877098335118, 1.324450636903608, 1.329506878966172, 
    1.334038359882425, 1.338038243495345, 1.341500331551311, 
    1.344419072141793, 1.346789567153917, 1.348607578718725, 
    1.349869534647481, 1.350572532848044, 1.350714344714907, 
    1.350293417488142, 1.349308875578123, 1.347760520854542, 
    1.345648831899879, 1.342974962229111, 1.339740737479097, 
    1.335948651572729, 1.331601861864506, 1.326704183275865, 
    1.321260081430156, 1.315274664798767, 1.308753675871437, 
    1.301703481365363, 1.294131061489226, 1.286043998279732, 
    1.277450463029762, 1.268359202828647, 1.25877952623647, 
    1.248721288115691, 1.238194873644713, 1.227211181539273, 
    1.215781606508839, 1.203918020976346, 1.191632756090801, 
    1.17893858206338, 1.165848687858719, 1.152376660274093, 
    1.138536462440146, 1.124342411777761, 1.10980915744646, 
    1.094951657320579, 1.079785154530145, 1.064325153604093, 
    1.04858739625406, 1.032587836837555, 1.0163426175398, 
    0.999868043313951, 0.9831805566197906, 0.9662967120012925, 
    0.9492331505436565, 0.932006574250646, 0.9146337203831, 
    0.897131335799599, 0.8795161513401855, 0.8618048562939812, 
    0.8440140729913906, 0.8261603315613344, 0.8082600448937051, 
    0.7903294838468643, 0.7723847527396025, 0.754441765166499, 
    0.7365162201750889, 0.7186235788426429, 0.7007790412897039, 
    0.6829975241668103, 0.6652936386500562, 0.6476816689803099, 
    0.6301755515800127, 0.6127888547805567, 0.595534759192214]
    

\>function fy(t) &= r(t)\*sin(t); &'fy(t)=fy(t)


    
            fy([0, 0.01, 0.02, 0.03, 0.04, 0.05, 0.06, 0.07, 0.08, 0.09, 
    0.1, 0.11, 0.12, 0.13, 0.14, 0.15, 0.16, 0.17, 0.18, 0.19, 0.2, 0.21, 
    0.2200000000000001, 0.2300000000000001, 0.2400000000000001, 
    0.2500000000000001, 0.2600000000000001, 0.2700000000000001, 
    0.2800000000000001, 0.2900000000000001, 0.3000000000000001, 
    0.3100000000000001, 0.3200000000000001, 0.3300000000000001, 
    0.3400000000000001, 0.3500000000000001, 0.3600000000000002, 
    0.3700000000000002, 0.3800000000000002, 0.3900000000000002, 
    0.4000000000000002, 0.4100000000000002, 0.4200000000000002, 
    0.4300000000000002, 0.4400000000000002, 0.4500000000000002, 
    0.4600000000000002, 0.4700000000000003, 0.4800000000000003, 
    0.4900000000000003, 0.5000000000000002, 0.5100000000000002, 
    0.5200000000000002, 0.5300000000000002, 0.5400000000000003, 
    0.5500000000000003, 0.5600000000000003, 0.5700000000000003, 
    0.5800000000000003, 0.5900000000000003, 0.6000000000000003, 
    0.6100000000000003, 0.6200000000000003, 0.6300000000000003, 
    0.6400000000000003, 0.6500000000000004, 0.6600000000000004, 
    0.6700000000000004, 0.6800000000000004, 0.6900000000000004, 
    0.7000000000000004, 0.7100000000000004, 0.7200000000000004, 
    0.7300000000000004, 0.7400000000000004, 0.7500000000000004, 
    0.7600000000000005, 0.7700000000000005, 0.7800000000000005, 
    0.7900000000000005, 0.8000000000000005, 0.8100000000000005, 
    0.8200000000000005, 0.8300000000000005, 0.8400000000000005, 
    0.8500000000000005, 0.8600000000000005, 0.8700000000000006, 
    0.8800000000000006, 0.8900000000000006, 0.9000000000000006, 
    0.9100000000000006, 0.9200000000000006, 0.9300000000000006, 
    0.9400000000000006, 0.9500000000000006, 0.9600000000000006, 
    0.9700000000000006, 0.9800000000000006, 0.9900000000000007]) = 
    [0, 0.01014980833556662, 0.02059826678292271, 0.03134347622283015, 
    0.04238293991838228, 0.05371356612987439, 0.06533167172990376, 
    0.07723298681299934, 0.08941266029246918, 0.1018652664755576, 
    0.1145848126064173, 0.1275647473648353, 0.1407979703071057, 
    0.1542768422339107, 0.1679931964685752, 0.1819383510275811, 
    0.1961031216637831, 0.2104778357613507, 0.2250523470600841, 
    0.2398160511854019, 0.2547579019589912, 0.2698664284638497, 
    0.2851297528362152, 0.3005356087557041, 0.3160713606038417, 
    0.3317240232600813, 0.3474802825033731, 0.3633265159863522, 
    0.3792488147482899, 0.3952330052320643, 0.411264671769591, 
    0.4273291794993832, 0.4434116976792021, 0.4594972233561165, 
    0.4755706053556919, 0.4916165685515136, 0.5076197383757777, 
    0.5235646655312819, 0.5394358508648145, 0.5552177703616642, 
    0.5708949002207642, 0.5864517419698421, 0.6018728475798654, 
    0.6171428445380648, 0.6322464608388652, 0.6471685498521687, 
    0.6618941150286309, 0.6764083344018014, 0.6906965848473219, 
    0.704744466059751, 0.7185378242080237, 0.7320627752310482, 
    0.7453057277355214, 0.7582534054586558, 0.7708928692592016, 
    0.7832115386008901, 0.7951972124932317, 0.8068380898554457, 
    0.8181227892702304, 0.8290403680950348, 0.8395803408995157, 
    0.8497326971989371, 0.8594879184543822, 0.8688369943118147, 
    0.877771438053233, 0.8862833012344233, 0.894365187485098, 
    0.9020102654485477, 0.9092122808393135, 0.91596556759876, 
    0.9222650581299157, 0.9281062925943645, 0.9334854272555032, 
    0.9383992418539865, 0.9428451460027243, 0.9468211845903713, 
    0.9503260421838114, 0.9533590464217597, 0.9559201703932094, 
    0.9580100339960551, 0.9596299042728891, 0.9607816947225576, 
    0.9614679635877484, 0.9616919111204768, 0.9614573758289937, 
    0.9607688297112769, 0.9596313724818526, 0.9580507248003547, 
    0.9560332205117796, 0.9535857979100135, 0.950715990037748, 
    0.9474319140374602, 0.9437422595696462, 0.9396562763159917, 
    0.9351837605866338, 0.9303350410521015, 0.9251209636219332, 
    0.9195528754933222, 0.9136426083945087, 0.9074024610488752]
    

\>function fx(t) &= (1+sin(3\*t)/2)\*cos(t)


    
            [1, 1.014947000636657, 1.029776013705529, 1.044469087191079, 
    1.059008331806832, 1.073375947255439, 1.087554248364218, 
    1.101525691055367, 1.11527289811021, 1.128778684687223, 
    1.142026083553954, 1.154998369993414, 1.16767908634602, 
    1.180052066148761, 1.192101457833886, 1.203811747950136, 
    1.215167783870254, 1.226154795949381, 1.236758419099762, 
    1.246964713748154, 1.256760186143285, 1.266131807981756, 
    1.275067035321848, 1.283553826755846, 1.29158066081265, 
    1.29913655256367, 1.306211069406282, 1.312794346000406, 
    1.318877098335118, 1.324450636903607, 1.329506878966171, 
    1.334038359882425, 1.338038243495345, 1.341500331551312, 
    1.344419072141792, 1.346789567153917, 1.348607578718725, 
    1.349869534647481, 1.350572532848044, 1.350714344714907, 
    1.350293417488142, 1.349308875578123, 1.347760520854542, 
    1.34564883189988, 1.34297496222911, 1.339740737479096, 
    1.335948651572729, 1.331601861864506, 1.326704183275865, 
    1.321260081430156, 1.315274664798767, 1.308753675871437, 
    1.301703481365363, 1.294131061489227, 1.286043998279732, 
    1.277450463029762, 1.268359202828647, 1.25877952623647, 
    1.248721288115691, 1.238194873644712, 1.227211181539272, 
    1.215781606508839, 1.203918020976346, 1.191632756090801, 
    1.17893858206338, 1.16584868785872, 1.152376660274093, 
    1.138536462440146, 1.124342411777761, 1.10980915744646, 
    1.094951657320579, 1.079785154530145, 1.064325153604094, 
    1.04858739625406, 1.032587836837555, 1.0163426175398, 
    0.9998680433139508, 0.9831805566197906, 0.9662967120012922, 
    0.9492331505436569, 0.9320065742506458, 0.9146337203831, 
    0.8971313357995991, 0.8795161513401853, 0.8618048562939813, 
    0.8440140729913905, 0.8261603315613343, 0.8082600448937051, 
    0.7903294838468645, 0.7723847527396028, 0.7544417651664992, 
    0.7365162201750889, 0.7186235788426429, 0.7007790412897039, 
    0.6829975241668103, 0.6652936386500563, 0.6476816689803097, 
    0.6301755515800128, 0.6127888547805568, 0.5955347591922139]
    

\>$integrate(ds(x),x,0,2\*pi) //panjang (keliling) kurva


Maxima gagal melakukan perhitungan eksak integral tersebut.


Berikut kita hitung integralnya secara umerik dengan perintah EMT.


\>integrate("ds(x)",0,2\*pi)


    9.0749467823

Spiral Logaritmik


\>a=0.1; plot2d("exp(a\*x)\*cos(x)","exp(a\*x)\*sin(x)",r=2,xmin=0,xmax=2\*pi):

\>&kill(a) // hapus expresi a


    
                                     done
    

\>function fx(t) &= exp(a\*t)\*cos(t); &'fx(t)=fx(t)


    
            fx([0, 0.01, 0.02, 0.03, 0.04, 0.05, 0.06, 0.07, 0.08, 0.09, 
    0.1, 0.11, 0.12, 0.13, 0.14, 0.15, 0.16, 0.17, 0.18, 0.19, 0.2, 0.21, 
    0.2200000000000001, 0.2300000000000001, 0.2400000000000001, 
    0.2500000000000001, 0.2600000000000001, 0.2700000000000001, 
    0.2800000000000001, 0.2900000000000001, 0.3000000000000001, 
    0.3100000000000001, 0.3200000000000001, 0.3300000000000001, 
    0.3400000000000001, 0.3500000000000001, 0.3600000000000002, 
    0.3700000000000002, 0.3800000000000002, 0.3900000000000002, 
    0.4000000000000002, 0.4100000000000002, 0.4200000000000002, 
    0.4300000000000002, 0.4400000000000002, 0.4500000000000002, 
    0.4600000000000002, 0.4700000000000003, 0.4800000000000003, 
    0.4900000000000003, 0.5000000000000002, 0.5100000000000002, 
    0.5200000000000002, 0.5300000000000002, 0.5400000000000003, 
    0.5500000000000003, 0.5600000000000003, 0.5700000000000003, 
    0.5800000000000003, 0.5900000000000003, 0.6000000000000003, 
    0.6100000000000003, 0.6200000000000003, 0.6300000000000003, 
    0.6400000000000003, 0.6500000000000004, 0.6600000000000004, 
    0.6700000000000004, 0.6800000000000004, 0.6900000000000004, 
    0.7000000000000004, 0.7100000000000004, 0.7200000000000004, 
    0.7300000000000004, 0.7400000000000004, 0.7500000000000004, 
    0.7600000000000005, 0.7700000000000005, 0.7800000000000005, 
    0.7900000000000005, 0.8000000000000005, 0.8100000000000005, 
    0.8200000000000005, 0.8300000000000005, 0.8400000000000005, 
    0.8500000000000005, 0.8600000000000005, 0.8700000000000006, 
    0.8800000000000006, 0.8900000000000006, 0.9000000000000006, 
    0.9100000000000006, 0.9200000000000006, 0.9300000000000006, 
    0.9400000000000006, 0.9500000000000006, 0.9600000000000006, 
    0.9700000000000006, 0.9800000000000006, 0.9900000000000007]) = 
                            0.01 a                      0.02 a
    [1, 0.9999500004166653 E      , 0.9998000066665778 E      , 
                        0.03 a                      0.04 a
    0.9995500337489875 E      , 0.9992001066609779 E      , 
                        0.05 a                      0.06 a
    0.9987502603949663 E      , 0.9982005399352042 E      , 
                        0.07 a                      0.08 a
    0.9975510002532796 E      , 0.9968017063026194 E      , 
                        0.09 a                      0.1 a
    0.9959527330119943 E      , 0.9950041652780258 E     , 
                        0.11 a                      0.12 a
    0.9939560979566968 E      , 0.9928086358538663 E      , 
                        0.13 a                      0.14 a
    0.9915618937147881 E      , 0.9902159962126372 E      , 
                        0.15 a                      0.16 a
    0.9887710779360422 E      , 0.9872272833756269 E      , 
                        0.17 a                      0.18 a
    0.9855847669095608 E      , 0.9838436927881214 E      , 
                        0.19 a                      0.2 a
    0.9820042351172703 E      , 0.9800665778412416 E     , 
                        0.21 a                      0.2200000000000001 a
    0.9780309147241483 E      , 0.9758974493306055 E                    , 
                        0.2300000000000001 a
    0.9736663950053748 E                    , 
                        0.2400000000000001 a
    0.9713379748520296 E                    , 
                        0.2500000000000001 a
    0.9689124217106447 E                    , 
                        0.2600000000000001 a
    0.9663899781345132 E                    , 
                        0.2700000000000001 a
    0.9637708963658905 E                    , 
                        0.2800000000000001 a
    0.9610554383107709 E                    , 
                        0.2900000000000001 a
    0.9582438755126972 E                    , 
                       0.3000000000000001 a
    0.955336489125606 E                    , 
                        0.3100000000000001 a
    0.9523335698857134 E                    , 
                        0.3200000000000001 a
    0.9492354180824408 E                    , 
                        0.3300000000000001 a
    0.9460423435283869 E                    , 
                        0.3400000000000001 a
    0.9427546655283462 E                    , 
                        0.3500000000000001 a
    0.9393727128473789 E                    , 
                        0.3600000000000002 a
    0.9358968236779348 E                    , 
                        0.3700000000000002 a
    0.9323273456060344 E                    , 
                        0.3800000000000002 a
    0.9286646355765101 E                    , 
                       0.3900000000000002 a
    0.924909059857313 E                    , 
                       0.4000000000000002 a
    0.921060994002885 E                    , 
                       0.4100000000000002 a
    0.917120822816605 E                    , 
                        0.4200000000000002 a
    0.9130889403123081 E                    , 
                        0.4300000000000002 a
    0.9089657496748851 E                    , 
                        0.4400000000000002 a
    0.9047516632199634 E                    , 
                        0.4500000000000002 a
    0.9004471023526768 E                    , 
                        0.4600000000000002 a
    0.8960524975255252 E                    , 
                        0.4700000000000003 a
    0.8915682881953289 E                    , 
                       0.4800000000000003 a
    0.886994922779284 E                    , 
                        0.4900000000000003 a
    0.8823328586101213 E                    , 
                        0.5000000000000002 a
    0.8775825618903726 E                    , 
                        0.5100000000000002 a
    0.8727445076457512 E                    , 
                        0.5200000000000002 a
    0.8678191796776498 E                    , 
                        0.5300000000000002 a
    0.8628070705147609 E                    , 
                       0.5400000000000003 a
    0.857708681363824 E                    , 
                        0.5500000000000003 a
    0.8525245220595056 E                    , 
                       0.5600000000000003 a
    0.847255111013416 E                    , 
                        0.5700000000000003 a
    0.8419009751622686 E                    , 
                        0.5800000000000003 a
    0.8364626499151868 E                    , 
                        0.5900000000000003 a
    0.8309406791001633 E                    , 
                        0.6000000000000003 a
    0.8253356149096781 E                    , 
                        0.6100000000000003 a
    0.8196480178454794 E                    , 
                        0.6200000000000003 a
    0.8138784566625338 E                    , 
                        0.6300000000000003 a
    0.8080275083121516 E                    , 
                        0.6400000000000003 a
    0.8020957578842924 E                    , 
                        0.6500000000000004 a
    0.7960837985490556 E                    , 
                        0.6600000000000004 a
    0.7899922314973649 E                    , 
                       0.6700000000000004 a
    0.783821665880849 E                    , 
                        0.6800000000000004 a
    0.7775727187509277 E                    , 
                        0.6900000000000004 a
    0.7712460149971063 E                    , 
                        0.7000000000000004 a
    0.7648421872844882 E                    , 
                        0.7100000000000004 a
    0.7583618759905079 E                    , 
                        0.7200000000000004 a
    0.7518057291408947 E                    , 
                        0.7300000000000004 a
    0.7451744023448701 E                    , 
                        0.7400000000000004 a
    0.7384685587295876 E                    , 
                        0.7500000000000004 a
    0.7316888688738206 E                    , 
                        0.7600000000000005 a
    0.7248360107409049 E                    , 
                        0.7700000000000005 a
    0.7179106696109431 E                    , 
                        0.7800000000000005 a
    0.7109135380122771 E                    , 
                        0.7900000000000005 a
    0.7038453156522357 E                    , 
                       0.8000000000000005 a
    0.696706709347165 E                    , 
                        0.8100000000000005 a
    0.6894984329517466 E                    , 
                        0.8200000000000005 a
    0.6822212072876132 E                    , 
                        0.8300000000000005 a
    0.6748757600712667 E                    , 
                        0.8400000000000005 a
    0.6674628258413078 E                    , 
                        0.8500000000000005 a
    0.6599831458849817 E                    , 
                        0.8600000000000005 a
    0.6524374681640515 E                    , 
                        0.8700000000000006 a
    0.6448265472400008 E                    , 
                        0.8800000000000006 a
    0.6371511441985798 E                    , 
                        0.8900000000000006 a
    0.6294120265736964 E                    , 
                        0.9000000000000006 a
    0.6216099682706641 E                    , 
                        0.9100000000000006 a
    0.6137457494888111 E                    , 
                        0.9200000000000006 a
    0.6058201566434623 E                    , 
                        0.9300000000000006 a
    0.5978339822872978 E                    , 
                        0.9400000000000006 a
    0.5897880250310977 E                    , 
                       0.9500000000000006 a
    0.581683089463883 E                    , 
                        0.9600000000000006 a
    0.5735199860724561 E                    , 
                        0.9700000000000006 a
    0.5652995311603538 E                    , 
                        0.9800000000000006 a
    0.5570225467662168 E                    , 
                       0.9900000000000007 a
    0.548689860581587 E                    ]
    

\>function fy(t) &= exp(a\*t)\*sin(t); &'fy(t)=fy(t)


    
            fy([0, 0.01, 0.02, 0.03, 0.04, 0.05, 0.06, 0.07, 0.08, 0.09, 
    0.1, 0.11, 0.12, 0.13, 0.14, 0.15, 0.16, 0.17, 0.18, 0.19, 0.2, 0.21, 
    0.2200000000000001, 0.2300000000000001, 0.2400000000000001, 
    0.2500000000000001, 0.2600000000000001, 0.2700000000000001, 
    0.2800000000000001, 0.2900000000000001, 0.3000000000000001, 
    0.3100000000000001, 0.3200000000000001, 0.3300000000000001, 
    0.3400000000000001, 0.3500000000000001, 0.3600000000000002, 
    0.3700000000000002, 0.3800000000000002, 0.3900000000000002, 
    0.4000000000000002, 0.4100000000000002, 0.4200000000000002, 
    0.4300000000000002, 0.4400000000000002, 0.4500000000000002, 
    0.4600000000000002, 0.4700000000000003, 0.4800000000000003, 
    0.4900000000000003, 0.5000000000000002, 0.5100000000000002, 
    0.5200000000000002, 0.5300000000000002, 0.5400000000000003, 
    0.5500000000000003, 0.5600000000000003, 0.5700000000000003, 
    0.5800000000000003, 0.5900000000000003, 0.6000000000000003, 
    0.6100000000000003, 0.6200000000000003, 0.6300000000000003, 
    0.6400000000000003, 0.6500000000000004, 0.6600000000000004, 
    0.6700000000000004, 0.6800000000000004, 0.6900000000000004, 
    0.7000000000000004, 0.7100000000000004, 0.7200000000000004, 
    0.7300000000000004, 0.7400000000000004, 0.7500000000000004, 
    0.7600000000000005, 0.7700000000000005, 0.7800000000000005, 
    0.7900000000000005, 0.8000000000000005, 0.8100000000000005, 
    0.8200000000000005, 0.8300000000000005, 0.8400000000000005, 
    0.8500000000000005, 0.8600000000000005, 0.8700000000000006, 
    0.8800000000000006, 0.8900000000000006, 0.9000000000000006, 
    0.9100000000000006, 0.9200000000000006, 0.9300000000000006, 
    0.9400000000000006, 0.9500000000000006, 0.9600000000000006, 
    0.9700000000000006, 0.9800000000000006, 0.9900000000000007]) = 
                              0.01 a                       0.02 a
    [0, 0.009999833334166664 E      , 0.01999866669333308 E      , 
                         0.03 a                       0.04 a
    0.02999550020249566 E      , 0.03998933418663416 E      , 
                         0.05 a                      0.06 a
    0.04997916927067833 E      , 0.0599640064794446 E      , 
                         0.07 a                      0.08 a
    0.06994284733753277 E      , 0.0799146939691727 E      , 
                         0.09 a                       0.1 a
    0.08987854919801104 E      , 0.09983341664682814 E     , 
                        0.11 a                      0.12 a
    0.1097783008371748 E      , 0.1197122072889193 E      , 
                        0.13 a                      0.14 a
    0.1296341426196948 E      , 0.1395431146442365 E      , 
                        0.15 a                     0.16 a
    0.1494381324735992 E      , 0.159318206614246 E      , 
                       0.17 a                      0.18 a
    0.169182349066996 E      , 0.1790295734258242 E      , 
                        0.19 a                      0.2 a
    0.1888588949765006 E      , 0.1986693307950612 E     , 
                        0.21 a                      0.2200000000000001 a
    0.2084598998460996 E      , 0.2182296230808694 E                    , 
                        0.2300000000000001 a
    0.2279775235351885 E                    , 
                        0.2400000000000001 a
    0.2377026264271347 E                    , 
                       0.2500000000000001 a
    0.247403959254523 E                    , 
                        0.2600000000000001 a
    0.2570805518921552 E                    , 
                        0.2700000000000001 a
    0.2667314366888312 E                    , 
                        0.2800000000000001 a
    0.2763556485641138 E                    , 
                        0.2900000000000001 a
    0.2859522251048356 E                    , 
                        0.3000000000000001 a
    0.2955202066613397 E                    , 
                        0.3100000000000001 a
    0.3050586364434436 E                    , 
                        0.3200000000000001 a
    0.3145665606161179 E                    , 
                        0.3300000000000001 a
    0.3240430283948685 E                    , 
                        0.3400000000000001 a
    0.3334870921408145 E                    , 
                        0.3500000000000001 a
    0.3428978074554515 E                    , 
                        0.3600000000000002 a
    0.3522742332750901 E                    , 
                        0.3700000000000002 a
    0.3616154319649622 E                    , 
                        0.3800000000000002 a
    0.3709204694129828 E                    , 
                        0.3900000000000002 a
    0.3801884151231616 E                    , 
                        0.4000000000000002 a
    0.3894183423086507 E                    , 
                        0.4100000000000002 a
    0.3986093279844231 E                    , 
                        0.4200000000000002 a
    0.4077604530595704 E                    , 
                       0.4300000000000002 a
    0.416870802429211 E                    , 
                        0.4400000000000002 a
    0.4259394650659998 E                    , 
                        0.4500000000000002 a
    0.4349655341112304 E                    , 
                      0.4600000000000002 a
    0.44394810696552 E                    , 
                        0.4700000000000003 a
    0.4528862853790685 E                    , 
                        0.4800000000000003 a
    0.4617791755414831 E                    , 
                        0.4900000000000003 a
    0.4706258881711582 E                    , 
                        0.5000000000000002 a
    0.4794255386042032 E                    , 
                        0.5100000000000002 a
    0.4881772468829077 E                    , 
                        0.5200000000000002 a
    0.4968801378437369 E                    , 
                        0.5300000000000002 a
    0.5055333412048472 E                    , 
                        0.5400000000000003 a
    0.5141359916531133 E                    , 
                        0.5500000000000003 a
    0.5226872289306594 E                    , 
                        0.5600000000000003 a
    0.5311861979208836 E                    , 
                        0.5700000000000003 a
    0.5396320487339695 E                    , 
                        0.5800000000000003 a
    0.5480239367918738 E                    , 
                       0.5900000000000003 a
    0.556361022912784 E                    , 
                        0.6000000000000003 a
    0.5646424733950356 E                    , 
                        0.6100000000000003 a
    0.5728674601004815 E                    , 
                        0.6200000000000003 a
    0.5810351605373053 E                    , 
                        0.6300000000000003 a
    0.5891447579422698 E                    , 
                        0.6400000000000003 a
    0.5971954413623923 E                    , 
                        0.6500000000000004 a
    0.6051864057360399 E                    , 
                        0.6600000000000004 a
    0.6131168519734341 E                    , 
                        0.6700000000000004 a
    0.6209859870365599 E                    , 
                        0.6800000000000004 a
    0.6287930240184688 E                    , 
                        0.6900000000000004 a
    0.6365371822219682 E                    , 
                        0.7000000000000004 a
    0.6442176872376913 E                    , 
                       0.7100000000000004 a
    0.651833771021537 E                    , 
                        0.7200000000000004 a
    0.6593846719714734 E                    , 
                        0.7300000000000004 a
    0.6668696350036982 E                    , 
                        0.7400000000000004 a
    0.6742879116281454 E                    , 
                        0.7500000000000004 a
    0.6816387600233345 E                    , 
                        0.7600000000000005 a
    0.6889214451105516 E                    , 
                       0.7700000000000005 a
    0.696135238627357 E                    , 
                        0.7800000000000005 a
    0.7032794192004105 E                    , 
                        0.7900000000000005 a
    0.7103532724176082 E                    , 
                        0.8000000000000005 a
    0.7173560908995231 E                    , 
                        0.8100000000000005 a
    0.7242871743701429 E                    , 
                        0.8200000000000005 a
    0.7311458297268962 E                    , 
                        0.8300000000000005 a
    0.7379313711099631 E                    , 
                        0.8400000000000005 a
    0.7446431199708596 E                    , 
                       0.8500000000000005 a
    0.751280405140293 E                    , 
                        0.8600000000000005 a
    0.7578425628952773 E                    , 
                        0.8700000000000006 a
    0.7643289370255054 E                    , 
                        0.8800000000000006 a
    0.7707388788989696 E                    , 
                        0.8900000000000006 a
    0.7770717475268242 E                    , 
                        0.9000000000000006 a
    0.7833269096274837 E                    , 
                        0.9100000000000006 a
    0.7895037396899508 E                    , 
                        0.9200000000000006 a
    0.7956016200363664 E                    , 
                        0.9300000000000006 a
    0.8016199408837775 E                    , 
                        0.9400000000000006 a
    0.8075581004051147 E                    , 
                        0.9500000000000006 a
    0.8134155047893741 E                    , 
                        0.9600000000000006 a
    0.8191915683009986 E                    , 
                        0.9700000000000006 a
    0.8248857133384504 E                    , 
                        0.9800000000000006 a
    0.8304973704919708 E                    , 
                        0.9900000000000007 a
    0.8360259786005209 E                    ]
    

\>function fx(t) &= (1+sin(3\*t)/2)\*cos(t)


    
            [1, 1.014947000636657, 1.029776013705529, 1.044469087191079, 
    1.059008331806832, 1.073375947255439, 1.087554248364218, 
    1.101525691055367, 1.11527289811021, 1.128778684687223, 
    1.142026083553954, 1.154998369993414, 1.16767908634602, 
    1.180052066148761, 1.192101457833886, 1.203811747950136, 
    1.215167783870254, 1.226154795949381, 1.236758419099762, 
    1.246964713748154, 1.256760186143285, 1.266131807981756, 
    1.275067035321848, 1.283553826755846, 1.29158066081265, 
    1.29913655256367, 1.306211069406282, 1.312794346000406, 
    1.318877098335118, 1.324450636903607, 1.329506878966171, 
    1.334038359882425, 1.338038243495345, 1.341500331551312, 
    1.344419072141792, 1.346789567153917, 1.348607578718725, 
    1.349869534647481, 1.350572532848044, 1.350714344714907, 
    1.350293417488142, 1.349308875578123, 1.347760520854542, 
    1.34564883189988, 1.34297496222911, 1.339740737479096, 
    1.335948651572729, 1.331601861864506, 1.326704183275865, 
    1.321260081430156, 1.315274664798767, 1.308753675871437, 
    1.301703481365363, 1.294131061489227, 1.286043998279732, 
    1.277450463029762, 1.268359202828647, 1.25877952623647, 
    1.248721288115691, 1.238194873644712, 1.227211181539272, 
    1.215781606508839, 1.203918020976346, 1.191632756090801, 
    1.17893858206338, 1.16584868785872, 1.152376660274093, 
    1.138536462440146, 1.124342411777761, 1.10980915744646, 
    1.094951657320579, 1.079785154530145, 1.064325153604094, 
    1.04858739625406, 1.032587836837555, 1.0163426175398, 
    0.9998680433139508, 0.9831805566197906, 0.9662967120012922, 
    0.9492331505436569, 0.9320065742506458, 0.9146337203831, 
    0.8971313357995991, 0.8795161513401853, 0.8618048562939813, 
    0.8440140729913905, 0.8261603315613343, 0.8082600448937051, 
    0.7903294838468645, 0.7723847527396028, 0.7544417651664992, 
    0.7365162201750889, 0.7186235788426429, 0.7007790412897039, 
    0.6829975241668103, 0.6652936386500563, 0.6476816689803097, 
    0.6301755515800128, 0.6127888547805568, 0.5955347591922139]
    

\>S &=integrate(df(t),t,0,2\*%pi); &S // panjang kurva (spiral)


    Maxima said:
    defint: variable of integration cannot be a constant; found errexp1
     -- an error. To debug this try: debugmode(true);
    
    Error in:
    S &amp;=integrate(df(t),t,0,2*%pi); &amp;S // panjang kurva (spiral) ...
                                  ^

\>S(a=0.1) // Panjang kurva untuk a=0.1


    8.78817491636

Soal:


Tunjukkan bahwa keliling lingkaran dengan jari-jari r adalah K=2.pi.r.


Berikut adalah contoh menghitung panjang parabola.


\>plot2d("x^2",xmin=-1,xmax=1):

\>&showev('integrate(sqrt(1+diff(x^2,x)^2),x,-1,1))


    
                 1
                /
                [            2           asinh(2) + 2 sqrt(5)
                I    sqrt(4 x  + 1) dx = --------------------
                ]                                 2
                /
                 - 1
    

\>&float(%)


    
                1.0
               /
               [                2
               I      sqrt(4.0 x  + 1.0) dx = 2.957885715089195
               ]
               /
                - 1.0
    

\>x=-1:0.2:1; y=x^2; plot2d(x,y);  ...  
\>     plot2d(x,y,points=1,style="o#",add=1):


Panjang tersebut dapat dihampiri dengan menggunakan jumlah panjang ruas-ruas garis yang menghubungkan titik-titik pada parabola
tersebut.


\>i=1:cols(x)-1; sum(sqrt((x[i+1]-x[i])^2+(y[i+1]-y[i])^2))


    2.95191957027

Hasilnya mendekati panjang yang dihitung secara eksak. Untuk mendapatkan hampiran yang cukup akurat, jarak antar titik dapat
diperkecil, misalnya 0.1, 0.05, 0.01, dan seterusnya. Cobalah Anda ulangi perhitungannya dengan nilai-nilai tersebut.


## Koordinat Kartesius

Berikut diberikan contoh perhitungan panjang kurva menggunakan koordinat Kartesius. Kita akan hitung panjang kurva dengan
persamaan implisit:


\>z &= x^3+y^3-3\*x\*y; &z


    
                                3            3
                               y  - 3 x y + x
    

\>plot2d(z,r=2,level=0,n=100):


Kita tertarik pada kurva di kuadran pertama.


\>plot2d(z,a=0,b=2,c=0,d=2,level=[-10;0],n=100,contourwidth=3,style="/"):


Kita selesaikan persamaannya untuk x.


\>&z with y=l\*x, sol &= solve(%,x); &sol


    
                              3  3    3        2
                             l  x  + x  - 3 l x
    
    
                                   3 l
                             [x = ------, x = 0]
                                   3
                                  l  + 1
    

Kita gunakan solusi tersebut untuk mendefinisikan fungsi dengan Maxima.


\>function f(l) &= rhs(sol[1]); &'f(l)=f(l)


    
                                        3 l
                                f(l) = ------
                                        3
                                       l  + 1
    

Fungsi tersebut juga dapat digunaka untuk menggambar kurvanya. Ingat, bahwa fungsi tersebut adalah nilai x dan nilai y=l*x, yakni
x=f(l) dan y=l*f(l).


\>plot2d(&f(x),&x\*f(x),xmin=-0.5,xmax=2,a=0,b=2,c=0,d=2,r=1.5):


Elemen panjang kurva adalah:


\>function ds(l) &= ratsimp(sqrt(diff(f(l),l)^2+diff(l\*f(l),l)^2)); &'ds(l)=ds(l)


    
                             8       6       5       3       2
                     sqrt(9 l  + 36 l  - 36 l  - 36 l  + 36 l  + 9)
             ds(l) = ----------------------------------------------
                                 12      9      6      3
                           sqrt(l   + 4 l  + 6 l  + 4 l  + 1)
    

\>&integrate(ds(l),l,0,1)


    
              1
             /          8       6       5       3       2
             [  sqrt(9 l  + 36 l  - 36 l  - 36 l  + 36 l  + 9)
             I  ---------------------------------------------- dl
             ]              12      9      6      3
             /        sqrt(l   + 4 l  + 6 l  + 4 l  + 1)
              0
    

Integral tersebut tidak dapat dihitung secara eksak menggunakan Maxima. Kita hitung integral etrsebut secara numerik dengan Euler.
Karena kurva simetris, kita hitung untuk nilai variabel integrasi dari 0 sampai 1, kemudian hasilnya dikalikan 2. 


\>2\*integrate("ds(x)",0,1)


    4.91748872168

\>2\*romberg(&ds(x),0,1)// perintah Euler lain untuk menghitung nilai hampiran integral yang sama


    4.91748872168

Perhitungan di datas dapat dilakukan untuk sebarang fungsi x dan y dengan mendefinisikan fungsi EMT, misalnya kita beri nama
panjangkurva. Fungsi ini selalu memanggil Maxima untuk menurunkan fungsi yang diberikan.


\>function panjangkurva(fx,fy,a,b) ...


    ds=mxm("sqrt(diff(@fx,x)^2+diff(@fy,x)^2)");
    return romberg(ds,a,b);
    endfunction
</pre>
\>panjangkurva("x","x^2",-1,1) // cek untuk menghitung panjang kurva parabola sebelumnya


    2.95788571509

Bandingkan dengan nilai eksak di atas.


\>2\*panjangkurva(mxm("f(x)"),mxm("x\*f(x)"),0,1) // cek contoh terakhir, bandingkan hasilnya!


    4.91748872168

Kita hitung panjang spiral Archimides berikut ini dengan fungsi tersebut.


\>plot2d("x\*cos(x)","x\*sin(x)",xmin=0,xmax=2\*pi,square=1):

\>panjangkurva("x\*cos(x)","x\*sin(x)",0,2\*pi)


    21.2562941482

Berikut kita definisikan fungsi yang sama namun dengan Maxima, untuk perhitungan eksak.


\>&kill(ds,x,fx,fy)


    
                                     done
    

\>function ds(fx,fy) &&= sqrt(diff(fx,x)^2+diff(fy,x)^2)


    
                               2              2
                      sqrt(diff (fy, x) + diff (fx, x))
    

\>sol &= ds(x\*cos(x),x\*sin(x)); &sol // Kita gunakan untuk menghitung panjang kurva terakhir di atas


    
                                      2                      2
              sqrt((cos(x) - x sin(x))  + (sin(x) + x cos(x)) )
    

\>&sol | trigreduce | expand, &integrate(%,x,0,2\*pi), %()


    
                                       2
                                 sqrt(x  + 1)
    
    
                                                  2
                      asinh(2 pi) + 2 pi sqrt(4 pi  + 1)
                      ----------------------------------
                                      2
    
    21.2562941482

Hasilnya sama dengan perhitungan menggunakan fungsi EMT.


Berikut adalah contoh lain penggunaan fungsi Maxima tersebut.


\>plot2d("3\*x^2-1","3\*x^3-1",xmin=-1/sqrt(3),xmax=1/sqrt(3),square=1):

\>sol &= radcan(ds(3\*x^2-1,3\*x^3-1)); &sol


    
                                          2
                              3 x sqrt(9 x  + 4)
    

\>&showev('integrate(sol,x,0,1/sqrt(3))), &2\*float(%) // panjang kurva di atas


    
                      1
                   -------
                   sqrt(3)
                  /                                  3/2
                  [                  2              7      8
                3 I        x sqrt(9 x  + 4) dx = 3 (---- - --)
                  ]                                  27    27
                  /
                   0
    
    
                  0.5773502691896258
                 /
                 [                               2
             6.0 I                   x sqrt(9.0 x  + 4.0) dx = 
                 ]
                 /
                  0.0
                                                         2.337835372767141
    

## Sikloid

Berikut kita akan menghitung panjang kurva lintasan (sikloid) suatu titik pada lingkaran yang berputar ke kanan pada permukaan
datar. Misalkan jari-jari lingkaran tersebut adalah r. Posisi titik pusat lingkaran pada saat t adalah:


Misalkan posisi titik pada lingkaran tersebut mula-mula (0,0) dan posisinya pada saat t adalah:


Berikut kita plot lintasan tersebut dan beberapa posisi lingkaran ketika t=0, t=pi/2, t=r*pi.


\>x &= r\*(t-sin(t))


    
             [0, 1.66665833335744e-7 r, 1.33330666692022e-6 r, 
    4.499797504338432e-6 r, 1.066581336583994e-5 r, 
    2.083072932167196e-5 r, 3.599352055540239e-5 r, 
    5.71526624672386e-5 r, 8.530603082730626e-5 r, 
    1.214508019889565e-4 r, 1.665833531718508e-4 r, 
    2.216991628251896e-4 r, 2.877927110806339e-4 r, 
    3.658573803051457e-4 r, 4.568853557635201e-4 r, 
    5.618675264007778e-4 r, 6.817933857540259e-4 r, 
    8.176509330039827e-4 r, 9.704265741758145e-4 r, 
    0.001141105023499428 r, 0.001330669204938795 r, 
    0.001540100153900437 r, 0.001770376919130678 r, 
    0.002022476464811601 r, 0.002297373572865413 r, 
    0.002596040745477063 r, 0.002919448107844891 r, 
    0.003268563311168871 r, 0.003644351435886262 r, 
    0.004047774895164447 r, 0.004479793338660443 r, 0.0049413635565565 r, 
    0.005433439383882244 r, 0.005956971605131645 r, 
    0.006512907859185624 r, 0.007102192544548636 r, 
    0.007725766724910044 r, 0.00838456803503801 r, 
    0.009079530587017326 r, 0.009811584876838586 r, 0.0105816576913495 r, 
    0.01139067201557714 r, 0.01223954694042984 r, 0.01312919757078923 r, 
    0.01406053493400045 r, 0.01503446588876983 r, 0.01605189303448024 r, 
    0.01711371462093175 r, 0.01822082445851714 r, 0.01937411182884202 r, 
    0.02057446139579705 r, 0.02182275311709253 r, 0.02311986215626333 r, 
    0.02446665879515308 r, 0.02586400834688696 r, 0.02731277106934082 r, 
    0.02881380207911666 r, 0.03036795126603076 r, 0.03197606320812652 r, 
    0.0336389770872163 r, 0.03535752660496472 r, 0.03713253989951881 r, 
    0.03896483946269502 r, 0.0408552420577305 r, 0.04280455863760801 r, 
    0.04481359426396048 r, 0.04688314802656623 r, 0.04901401296344043 r, 
    0.05120697598153157 r, 0.05346281777803219 r, 0.05578231276230905 r, 
    0.05816622897846346 r, 0.06061532802852698 r, 0.0631303649963022 r, 
    0.06571208837185505 r, 0.06836123997666599 r, 0.07107855488944881 r, 
    0.07386476137264342 r, 0.07672058079958999 r, 0.07964672758239233 r, 
    0.08264390910047736 r, 0.0857128256298576 r, 0.08885417027310427 r, 
    0.09206862889003742 r, 0.09535688002914089 r, 0.0987195948597075 r, 
    0.1021574371047232 r, 0.1056710629744951 r, 0.1092611211010309 r, 
    0.1129282524731764 r, 0.1166730903725168 r, 0.1204962603100498 r, 
    0.1243983799636342 r, 0.1283800591162231 r, 0.1324418995948859 r, 
    0.1365844952106265 r, 0.140808431699002 r, 0.1451142866615502 r, 
    0.1495026295080298 r, 0.1539740213994798 r]
    

\>y &= r\*(1-cos(t))


    
             [0, 4.999958333473664e-5 r, 1.999933334222437e-4 r, 
    4.499662510124569e-4 r, 7.998933390220841e-4 r, 
    0.001249739605033717 r, 0.00179946006479581 r, 
    0.002448999746720415 r, 0.003198293697380561 r, 
    0.004047266988005727 r, 0.004995834721974179 r, 
    0.006043902043303184 r, 0.00719136414613375 r, 0.00843810628521191 r, 
    0.009784003787362772 r, 0.01122892206395776 r, 0.01277271662437307 r, 
    0.01441523309043924 r, 0.01615630721187855 r, 0.01799576488272969 r, 
    0.01993342215875837 r, 0.02196908527585173 r, 0.02410255066939448 r, 
    0.02633360499462523 r, 0.02866202514797045 r, 0.03108757828935527 r, 
    0.03361002186548678 r, 0.03622910363410947 r, 0.03894456168922911 r, 
    0.04175612448730281 r, 0.04466351087439402 r, 0.04766643011428662 r, 
    0.05076458191755917 r, 0.0539576564716131 r, 0.05724533447165381 r, 
    0.06062728715262111 r, 0.06410317632206519 r, 0.06767265439396564 r, 
    0.07133536442348987 r, 0.07509094014268702 r, 0.07893900599711501 r, 
    0.08287917718339499 r, 0.08691105968769186 r, 0.09103425032511492 r, 
    0.09524833678003664 r, 0.09955289764732322 r, 0.1039475024744748 r, 
    0.1084317118046711 r, 0.113005077220716 r, 0.1176671413898787 r, 
    0.1224174381096274 r, 0.1272554923542488 r, 0.1321808203223502 r, 
    0.1371929294852391 r, 0.1422913186361759 r, 0.1474754779404944 r, 
    0.152744888986584 r, 0.1580990248377314 r, 0.1635373500848132 r, 
    0.1690593208998367 r, 0.1746643850903219 r, 0.1803519821545206 r, 
    0.1861215433374662 r, 0.1919724916878484 r, 0.1979042421157076 r, 
    0.2039162014509444 r, 0.2100077685026351 r, 0.216178334119151 r, 
    0.2224272812490723 r, 0.2287539850028937 r, 0.2351578127155118 r, 
    0.2416381240094921 r, 0.2481942708591053 r, 0.2548255976551299 r, 
    0.2615314412704124 r, 0.2683111311261794 r, 0.2751639892590951 r, 
    0.2820893303890569 r, 0.2890864619877229 r, 0.2961546843477643 r, 
    0.3032932906528349 r, 0.3105015670482534 r, 0.3177787927123868 r, 
    0.3251242399287333 r, 0.3325371741586922 r, 0.3400168541150183 r, 
    0.3475625318359485 r, 0.3551734527599992 r, 0.3628488558014202 r, 
    0.3705879734263036 r, 0.3783900317293359 r, 0.3862542505111889 r, 
    0.3941798433565377 r, 0.4021660177127022 r, 0.4102119749689023 r, 
    0.418316910536117 r, 0.4264800139275439 r, 0.4347004688396462 r, 
    0.4429774532337832 r, 0.451310139418413 r]
    

Berikut kita gambar sikloid untuk r=1.


\>t=linspace(0,4\*pi,1000);

\>ex=t-sin(t);

\>ey=1-cos(t);

\>aspect(1);

\>plot2d(ex,ey,a=0,b=4\*pi,c=0,d=2.2):

\>  

\> 

\> 

\>  

\>  

\> 


Berikut dihitung panjang lintasan untuk 1 putaran penuh. (Jangan salah menduga bahwa panjang lintasan 1 putaran penuh sama dengan
keliling lingkaran!)


\>remvalue(x);

\>ex &= x-sin(x);

\>ey &= 1-cos(x);

\>ds &= radcan(sqrt(diff(ex,x)^2+diff(ey,x)^2)); &ds=trigsimp(ds) // elemen panjang kurva sikloid


    
                     2         2
             sqrt(sin (x) + cos (x) - 2 cos(x) + 1) = sqrt(2 - 2 cos(x))
    

\>ds &= trigsimp(ds); &ds


    
                              sqrt(2 - 2 cos(x))
    

\>&showev('integrate(ds,x,0,2\*pi)) // hitung panjang sikloid satu putaran penuh


    
                        2 pi
                       /
                       [
                       I     sqrt(2 - 2 cos(x)) dx = 8
                       ]
                       /
                        0
    

\>integrate(mxm("ds"),0,2\*pi) // hitung secara numerik


    8

\>romberg(mxm("ds"),0,2\*pi) // cara lain hitung secara numerik


    8

Perhatikan, seperti terlihat pada gambar, panjang sikloid lebih besar daripada keliling lingkarannya, yakni:


## Kurvatur (Kelengkungan) Kurva

image: Osculating.png


Aslinya, kelengkungan kurva diferensiabel (yakni, kurva mulus yang tidak lancip) di titik P didefinisikan melalui lingkaran
oskulasi (yaitu, lingkaran yang melalui titik P dan terbaik memperkirakan, paling banyak menyinggung kurva di sekitar P). Pusat
dan radius kelengkungan kurva di P adalah pusat dan radius lingkaran oskulasi. Kelengkungan adalah kebalikan dari radius
kelengkungan:


dengan R adalah radius kelengkungan. (Setiap lingkaran memiliki kelengkungan ini pada setiap titiknya, dapat diartikan, setiap
lingkaran berputar 2pi sejauh 2piR.)


Definisi ini sulit dimanipulasi dan dinyatakan ke dalam rumus untuk kurva umum. Oleh karena itu digunakan definisi lain yang
ekivalen.


## Definisi Kurvatur dengan Fungsi Parametrik Panjang Kurva



Setiap kurva diferensiabel dapat dinyatakan dengan persamaan parametrik terhadap panjang kurva s:


dengan x dan y adalah fungsi riil yang diferensiabel, yang memenuhi:


Ini berarti bahwa vektor singgung


memiliki norm 1 dan merupakan vektor singgung satuan.


Apabila kurvanya memiliki turunan kedua, artinya turunan kedua x dan y ada, maka T'(s) ada. Vektor ini merupakan normal kurva yang
arahnya menuju pusat kurvatur, norm-nya merupakan nilai kurvatur (kelengkungan):


Nilai


disebut jari-jari (radius) kelengkungan kurva.


Bilangan riil


disebut nilai kelengkungan bertanda.


Contoh:


Akan ditentukan kurvatur lingkaran


\>remvalue(t);

\>fx &= r\*cos(u); 

\>fy &=r\*sin(u);

\>&assume(t\>0,r\>0); 

\>ds &= sqrt(diff(fx,u)^2+diff(fy,u)^2); 

\>s &= integrate(ds,u,0,t); 

\>&s


    
                                     r t
    

\>&ds


    
                              2    2       2    2
                        sqrt(r  sin (u) + r  cos (u))
    

\>&kill(s); fx &= r\*cos(s/r); fy &=r\*sin(s/r); // definisi ulang persamaan parametrik terhadap s dengan substitusi t=s/r

\>k &= trigsimp(sqrt(diff(fx,s,2)^2+diff(fy,s,2)^2)); &k // nilai kurvatur lingkaran dengan menggunakan definisi di atas


    
                                      1
                                      -
                                      r
    

Untuk representasi parametrik umum, misalkan


merupakan persamaan parametrik untuk kurva bidang yang terdiferensialkan dua kali. Kurvatur untuk kurva tersebut didefinisikan
sebagai


Selanjutnya, pembilang pada persamaan di atas dapat dicari sebagai berikut.


Jadi, rumus kurvatur untuk kurva parametrik


adalah


Jika kurvanya dinyatakan dengan persamaan parametrik pada koordinat kutub


maka rumus kurvaturnya adalah


(Silakan Anda turunkan rumus tersebut!)


Contoh:


Lingkaran dengan pusat (0,0) dan jari-jari r dapat dinyatakan dengan persamaan parametrik


Nilai kelengkungan lingkaran tersebut adalah


Hasil cocok dengan definisi kurvatur suatu kelengkungan.


Kurva


dapat dinyatakan ke dalam persamaan parametrik


sehingga kurvaturnya adalah


Contoh:


Akan ditentukan kurvatur parabola


\>function f(x) &= a\*x^2+b\*x+c; &y=f(x)


    
             [0, 4.999958333473664e-5 r, 1.999933334222437e-4 r, 
    4.499662510124569e-4 r, 7.998933390220841e-4 r, 
    0.001249739605033717 r, 0.00179946006479581 r, 
    0.002448999746720415 r, 0.003198293697380561 r, 
    0.004047266988005727 r, 0.004995834721974179 r, 
    0.006043902043303184 r, 0.00719136414613375 r, 0.00843810628521191 r, 
    0.009784003787362772 r, 0.01122892206395776 r, 0.01277271662437307 r, 
    0.01441523309043924 r, 0.01615630721187855 r, 0.01799576488272969 r, 
    0.01993342215875837 r, 0.02196908527585173 r, 0.02410255066939448 r, 
    0.02633360499462523 r, 0.02866202514797045 r, 0.03108757828935527 r, 
    0.03361002186548678 r, 0.03622910363410947 r, 0.03894456168922911 r, 
    0.04175612448730281 r, 0.04466351087439402 r, 0.04766643011428662 r, 
    0.05076458191755917 r, 0.0539576564716131 r, 0.05724533447165381 r, 
    0.06062728715262111 r, 0.06410317632206519 r, 0.06767265439396564 r, 
    0.07133536442348987 r, 0.07509094014268702 r, 0.07893900599711501 r, 
    0.08287917718339499 r, 0.08691105968769186 r, 0.09103425032511492 r, 
    0.09524833678003664 r, 0.09955289764732322 r, 0.1039475024744748 r, 
    0.1084317118046711 r, 0.113005077220716 r, 0.1176671413898787 r, 
    0.1224174381096274 r, 0.1272554923542488 r, 0.1321808203223502 r, 
    0.1371929294852391 r, 0.1422913186361759 r, 0.1474754779404944 r, 
    0.152744888986584 r, 0.1580990248377314 r, 0.1635373500848132 r, 
    0.1690593208998367 r, 0.1746643850903219 r, 0.1803519821545206 r, 
    0.1861215433374662 r, 0.1919724916878484 r, 0.1979042421157076 r, 
    0.2039162014509444 r, 0.2100077685026351 r, 0.216178334119151 r, 
    0.2224272812490723 r, 0.2287539850028937 r, 0.2351578127155118 r, 
    0.2416381240094921 r, 0.2481942708591053 r, 0.2548255976551299 r, 
    0.2615314412704124 r, 0.2683111311261794 r, 0.2751639892590951 r, 
    0.2820893303890569 r, 0.2890864619877229 r, 0.2961546843477643 r, 
    0.3032932906528349 r, 0.3105015670482534 r, 0.3177787927123868 r, 
    0.3251242399287333 r, 0.3325371741586922 r, 0.3400168541150183 r, 
    0.3475625318359485 r, 0.3551734527599992 r, 0.3628488558014202 r, 
    0.3705879734263036 r, 0.3783900317293359 r, 0.3862542505111889 r, 
    0.3941798433565377 r, 0.4021660177127022 r, 0.4102119749689023 r, 
    0.418316910536117 r, 0.4264800139275439 r, 0.4347004688396462 r, 
                                                    2
    0.4429774532337832 r, 0.451310139418413 r] = a x  + b x + c
    

\>function k(x) &= (diff(f(x),x,2))/(1+diff(f(x),x)^2)^(3/2); &'k(x)=k(x) // kelengkungan parabola 


    
                                         2 a
                         k(x) = ---------------------
                                            2     3/2
                                ((2 a x + b)  + 1)
    

\>function f(x) &= x^2+x+1; &y=f(x) // akan kita plot kelengkungan parabola untuk a=b=c=1


    
             [0, 4.999958333473664e-5 r, 1.999933334222437e-4 r, 
    4.499662510124569e-4 r, 7.998933390220841e-4 r, 
    0.001249739605033717 r, 0.00179946006479581 r, 
    0.002448999746720415 r, 0.003198293697380561 r, 
    0.004047266988005727 r, 0.004995834721974179 r, 
    0.006043902043303184 r, 0.00719136414613375 r, 0.00843810628521191 r, 
    0.009784003787362772 r, 0.01122892206395776 r, 0.01277271662437307 r, 
    0.01441523309043924 r, 0.01615630721187855 r, 0.01799576488272969 r, 
    0.01993342215875837 r, 0.02196908527585173 r, 0.02410255066939448 r, 
    0.02633360499462523 r, 0.02866202514797045 r, 0.03108757828935527 r, 
    0.03361002186548678 r, 0.03622910363410947 r, 0.03894456168922911 r, 
    0.04175612448730281 r, 0.04466351087439402 r, 0.04766643011428662 r, 
    0.05076458191755917 r, 0.0539576564716131 r, 0.05724533447165381 r, 
    0.06062728715262111 r, 0.06410317632206519 r, 0.06767265439396564 r, 
    0.07133536442348987 r, 0.07509094014268702 r, 0.07893900599711501 r, 
    0.08287917718339499 r, 0.08691105968769186 r, 0.09103425032511492 r, 
    0.09524833678003664 r, 0.09955289764732322 r, 0.1039475024744748 r, 
    0.1084317118046711 r, 0.113005077220716 r, 0.1176671413898787 r, 
    0.1224174381096274 r, 0.1272554923542488 r, 0.1321808203223502 r, 
    0.1371929294852391 r, 0.1422913186361759 r, 0.1474754779404944 r, 
    0.152744888986584 r, 0.1580990248377314 r, 0.1635373500848132 r, 
    0.1690593208998367 r, 0.1746643850903219 r, 0.1803519821545206 r, 
    0.1861215433374662 r, 0.1919724916878484 r, 0.1979042421157076 r, 
    0.2039162014509444 r, 0.2100077685026351 r, 0.216178334119151 r, 
    0.2224272812490723 r, 0.2287539850028937 r, 0.2351578127155118 r, 
    0.2416381240094921 r, 0.2481942708591053 r, 0.2548255976551299 r, 
    0.2615314412704124 r, 0.2683111311261794 r, 0.2751639892590951 r, 
    0.2820893303890569 r, 0.2890864619877229 r, 0.2961546843477643 r, 
    0.3032932906528349 r, 0.3105015670482534 r, 0.3177787927123868 r, 
    0.3251242399287333 r, 0.3325371741586922 r, 0.3400168541150183 r, 
    0.3475625318359485 r, 0.3551734527599992 r, 0.3628488558014202 r, 
    0.3705879734263036 r, 0.3783900317293359 r, 0.3862542505111889 r, 
    0.3941798433565377 r, 0.4021660177127022 r, 0.4102119749689023 r, 
    0.418316910536117 r, 0.4264800139275439 r, 0.4347004688396462 r, 
                                                  2
    0.4429774532337832 r, 0.451310139418413 r] = x  + x + 1
    

\>function k(x) &= (diff(f(x),x,2))/(1+diff(f(x),x)^2)^(3/2); &'k(x)=k(x) // kelengkungan parabola 


    
                                          2
                          k(x) = -------------------
                                           2     3/2
                                 ((2 x + 1)  + 1)
    

Berikut kita gambar parabola tersebut beserta kurva kelengkungan, kurva jari-jari kelengkungan dan salah satu lingkaran oskulasi
di titik puncak parabola. Perhatikan, puncak parabola dan jari-jari lingkaran oskulasi di puncak parabola adalah


sehingga pusat lingkaran oskulasi adalah (-1/2, 5/4).


\>plot2d(["f(x)", "k(x)"],-2,1, color=[blue,red]); plot2d("1/k(x)",-1.5,1,color=green,\>add); ...  
\>   plot2d("-1/2+1/k(-1/2)\*cos(x)","5/4+1/k(-1/2)\*sin(x)",xmin=0,xmax=2pi,\>add,color=blue):


Untuk kurva yang dinyatakan dengan fungsi implisit


dengan turunan-turunan parsial


berlaku


sehingga kurvaturnya adalah


(Silakan Anda turunkan sendiri!)


Contoh 1:


Parabola 


dapat dinyatakan ke dalam persamaan implisit


\>function F(x,y) &=a\*x^2+b\*x+c-y; &F(x,y)


    
                 2               2
             [a x  + b x + c, a x  + b x - 4.999958333473664e-5 r + c, 
       2
    a x  + b x - 1.999933334222437e-4 r + c, 
       2
    a x  + b x - 4.499662510124569e-4 r + c, 
       2
    a x  + b x - 7.998933390220841e-4 r + c, 
       2
    a x  + b x - 0.001249739605033717 r + c, 
       2
    a x  + b x - 0.00179946006479581 r + c, 
       2
    a x  + b x - 0.002448999746720415 r + c, 
       2
    a x  + b x - 0.003198293697380561 r + c, 
       2
    a x  + b x - 0.004047266988005727 r + c, 
       2
    a x  + b x - 0.004995834721974179 r + c, 
       2
    a x  + b x - 0.006043902043303184 r + c, 
       2
    a x  + b x - 0.00719136414613375 r + c, 
       2
    a x  + b x - 0.00843810628521191 r + c, 
       2
    a x  + b x - 0.009784003787362772 r + c, 
       2
    a x  + b x - 0.01122892206395776 r + c, 
       2
    a x  + b x - 0.01277271662437307 r + c, 
       2
    a x  + b x - 0.01441523309043924 r + c, 
       2
    a x  + b x - 0.01615630721187855 r + c, 
       2
    a x  + b x - 0.01799576488272969 r + c, 
       2
    a x  + b x - 0.01993342215875837 r + c, 
       2
    a x  + b x - 0.02196908527585173 r + c, 
       2
    a x  + b x - 0.02410255066939448 r + c, 
       2
    a x  + b x - 0.02633360499462523 r + c, 
       2
    a x  + b x - 0.02866202514797045 r + c, 
       2
    a x  + b x - 0.03108757828935527 r + c, 
       2
    a x  + b x - 0.03361002186548678 r + c, 
       2
    a x  + b x - 0.03622910363410947 r + c, 
       2
    a x  + b x - 0.03894456168922911 r + c, 
       2
    a x  + b x - 0.04175612448730281 r + c, 
       2
    a x  + b x - 0.04466351087439402 r + c, 
       2
    a x  + b x - 0.04766643011428662 r + c, 
       2
    a x  + b x - 0.05076458191755917 r + c, 
       2
    a x  + b x - 0.0539576564716131 r + c, 
       2
    a x  + b x - 0.05724533447165381 r + c, 
       2
    a x  + b x - 0.06062728715262111 r + c, 
       2
    a x  + b x - 0.06410317632206519 r + c, 
       2
    a x  + b x - 0.06767265439396564 r + c, 
       2
    a x  + b x - 0.07133536442348987 r + c, 
       2
    a x  + b x - 0.07509094014268702 r + c, 
       2
    a x  + b x - 0.07893900599711501 r + c, 
       2
    a x  + b x - 0.08287917718339499 r + c, 
       2
    a x  + b x - 0.08691105968769186 r + c, 
       2
    a x  + b x - 0.09103425032511492 r + c, 
       2
    a x  + b x - 0.09524833678003664 r + c, 
       2
    a x  + b x - 0.09955289764732322 r + c, 
       2
    a x  + b x - 0.1039475024744748 r + c, 
       2
    a x  + b x - 0.1084317118046711 r + c, 
       2
    a x  + b x - 0.113005077220716 r + c, 
       2
    a x  + b x - 0.1176671413898787 r + c, 
       2
    a x  + b x - 0.1224174381096274 r + c, 
       2
    a x  + b x - 0.1272554923542488 r + c, 
       2
    a x  + b x - 0.1321808203223502 r + c, 
       2
    a x  + b x - 0.1371929294852391 r + c, 
       2
    a x  + b x - 0.1422913186361759 r + c, 
       2
    a x  + b x - 0.1474754779404944 r + c, 
       2
    a x  + b x - 0.152744888986584 r + c, 
       2
    a x  + b x - 0.1580990248377314 r + c, 
       2
    a x  + b x - 0.1635373500848132 r + c, 
       2
    a x  + b x - 0.1690593208998367 r + c, 
       2
    a x  + b x - 0.1746643850903219 r + c, 
       2
    a x  + b x - 0.1803519821545206 r + c, 
       2
    a x  + b x - 0.1861215433374662 r + c, 
       2
    a x  + b x - 0.1919724916878484 r + c, 
       2
    a x  + b x - 0.1979042421157076 r + c, 
       2
    a x  + b x - 0.2039162014509444 r + c, 
       2
    a x  + b x - 0.2100077685026351 r + c, 
       2
    a x  + b x - 0.216178334119151 r + c, 
       2
    a x  + b x - 0.2224272812490723 r + c, 
       2
    a x  + b x - 0.2287539850028937 r + c, 
       2
    a x  + b x - 0.2351578127155118 r + c, 
       2
    a x  + b x - 0.2416381240094921 r + c, 
       2
    a x  + b x - 0.2481942708591053 r + c, 
       2
    a x  + b x - 0.2548255976551299 r + c, 
       2
    a x  + b x - 0.2615314412704124 r + c, 
       2
    a x  + b x - 0.2683111311261794 r + c, 
       2
    a x  + b x - 0.2751639892590951 r + c, 
       2
    a x  + b x - 0.2820893303890569 r + c, 
       2
    a x  + b x - 0.2890864619877229 r + c, 
       2
    a x  + b x - 0.2961546843477643 r + c, 
       2
    a x  + b x - 0.3032932906528349 r + c, 
       2
    a x  + b x - 0.3105015670482534 r + c, 
       2
    a x  + b x - 0.3177787927123868 r + c, 
       2
    a x  + b x - 0.3251242399287333 r + c, 
       2
    a x  + b x - 0.3325371741586922 r + c, 
       2
    a x  + b x - 0.3400168541150183 r + c, 
       2
    a x  + b x - 0.3475625318359485 r + c, 
       2
    a x  + b x - 0.3551734527599992 r + c, 
       2
    a x  + b x - 0.3628488558014202 r + c, 
       2
    a x  + b x - 0.3705879734263036 r + c, 
       2
    a x  + b x - 0.3783900317293359 r + c, 
       2
    a x  + b x - 0.3862542505111889 r + c, 
       2
    a x  + b x - 0.3941798433565377 r + c, 
       2
    a x  + b x - 0.4021660177127022 r + c, 
       2
    a x  + b x - 0.4102119749689023 r + c, 
       2
    a x  + b x - 0.418316910536117 r + c, 
       2
    a x  + b x - 0.4264800139275439 r + c, 
       2
    a x  + b x - 0.4347004688396462 r + c, 
       2
    a x  + b x - 0.4429774532337832 r + c, 
       2
    a x  + b x - 0.451310139418413 r + c]
    

\>Fx &= diff(F(x,y),x), Fxx &=diff(F(x,y),x,2), Fy &=diff(F(x,y),y), Fxy &=diff(diff(F(x,y),x),y), Fyy &=diff(F(x,y),y,2)  


    
             [2 a x + b, 2 a x + b, 2 a x + b, 2 a x + b, 2 a x + b, 
    2 a x + b, 2 a x + b, 2 a x + b, 2 a x + b, 2 a x + b, 2 a x + b, 
    2 a x + b, 2 a x + b, 2 a x + b, 2 a x + b, 2 a x + b, 2 a x + b, 
    2 a x + b, 2 a x + b, 2 a x + b, 2 a x + b, 2 a x + b, 2 a x + b, 
    2 a x + b, 2 a x + b, 2 a x + b, 2 a x + b, 2 a x + b, 2 a x + b, 
    2 a x + b, 2 a x + b, 2 a x + b, 2 a x + b, 2 a x + b, 2 a x + b, 
    2 a x + b, 2 a x + b, 2 a x + b, 2 a x + b, 2 a x + b, 2 a x + b, 
    2 a x + b, 2 a x + b, 2 a x + b, 2 a x + b, 2 a x + b, 2 a x + b, 
    2 a x + b, 2 a x + b, 2 a x + b, 2 a x + b, 2 a x + b, 2 a x + b, 
    2 a x + b, 2 a x + b, 2 a x + b, 2 a x + b, 2 a x + b, 2 a x + b, 
    2 a x + b, 2 a x + b, 2 a x + b, 2 a x + b, 2 a x + b, 2 a x + b, 
    2 a x + b, 2 a x + b, 2 a x + b, 2 a x + b, 2 a x + b, 2 a x + b, 
    2 a x + b, 2 a x + b, 2 a x + b, 2 a x + b, 2 a x + b, 2 a x + b, 
    2 a x + b, 2 a x + b, 2 a x + b, 2 a x + b, 2 a x + b, 2 a x + b, 
    2 a x + b, 2 a x + b, 2 a x + b, 2 a x + b, 2 a x + b, 2 a x + b, 
    2 a x + b, 2 a x + b, 2 a x + b, 2 a x + b, 2 a x + b, 2 a x + b, 
    2 a x + b, 2 a x + b, 2 a x + b, 2 a x + b, 2 a x + b]
    
    
             [2 a, 2 a, 2 a, 2 a, 2 a, 2 a, 2 a, 2 a, 2 a, 2 a, 2 a, 2 a, 
    2 a, 2 a, 2 a, 2 a, 2 a, 2 a, 2 a, 2 a, 2 a, 2 a, 2 a, 2 a, 2 a, 2 a, 
    2 a, 2 a, 2 a, 2 a, 2 a, 2 a, 2 a, 2 a, 2 a, 2 a, 2 a, 2 a, 2 a, 2 a, 
    2 a, 2 a, 2 a, 2 a, 2 a, 2 a, 2 a, 2 a, 2 a, 2 a, 2 a, 2 a, 2 a, 2 a, 
    2 a, 2 a, 2 a, 2 a, 2 a, 2 a, 2 a, 2 a, 2 a, 2 a, 2 a, 2 a, 2 a, 2 a, 
    2 a, 2 a, 2 a, 2 a, 2 a, 2 a, 2 a, 2 a, 2 a, 2 a, 2 a, 2 a, 2 a, 2 a, 
    2 a, 2 a, 2 a, 2 a, 2 a, 2 a, 2 a, 2 a, 2 a, 2 a, 2 a, 2 a, 2 a, 2 a, 
    2 a, 2 a, 2 a, 2 a]
    
    Maxima said:
    diff: second argument must be a variable; found errexp1
     -- an error. To debug this try: debugmode(true);
    
    Error in:
    ... ),x), Fxx &amp;=diff(F(x,y),x,2), Fy &amp;=diff(F(x,y),y), Fxy &amp;=diff( ...
                                                         ^

\>function k(x) &= (Fy^2\*Fxx-2\*Fx\*Fy\*Fxy+Fx^2\*Fyy)/(Fx^2+Fy^2)^(3/2); &'k(x)=k(x) // kurvatur parabola tersebut


    
                                    2                                2
                     Fyy (2 a x + b)  - 2 Fxy Fy (2 a x + b) + 2 a Fy
             k(x) = [-------------------------------------------------, 
                                              2     2 3/2
                                  ((2 a x + b)  + Fy )
                   2                                2
    Fyy (2 a x + b)  - 2 Fxy Fy (2 a x + b) + 2 a Fy
    -------------------------------------------------, 
                             2     2 3/2
                 ((2 a x + b)  + Fy )
                   2                                2
    Fyy (2 a x + b)  - 2 Fxy Fy (2 a x + b) + 2 a Fy
    -------------------------------------------------, 
                             2     2 3/2
                 ((2 a x + b)  + Fy )
                   2                                2
    Fyy (2 a x + b)  - 2 Fxy Fy (2 a x + b) + 2 a Fy
    -------------------------------------------------, 
                             2     2 3/2
                 ((2 a x + b)  + Fy )
                   2                                2
    Fyy (2 a x + b)  - 2 Fxy Fy (2 a x + b) + 2 a Fy
    -------------------------------------------------, 
                             2     2 3/2
                 ((2 a x + b)  + Fy )
                   2                                2
    Fyy (2 a x + b)  - 2 Fxy Fy (2 a x + b) + 2 a Fy
    -------------------------------------------------, 
                             2     2 3/2
                 ((2 a x + b)  + Fy )
                   2                                2
    Fyy (2 a x + b)  - 2 Fxy Fy (2 a x + b) + 2 a Fy
    -------------------------------------------------, 
                             2     2 3/2
                 ((2 a x + b)  + Fy )
                   2                                2
    Fyy (2 a x + b)  - 2 Fxy Fy (2 a x + b) + 2 a Fy
    -------------------------------------------------, 
                             2     2 3/2
                 ((2 a x + b)  + Fy )
                   2                                2
    Fyy (2 a x + b)  - 2 Fxy Fy (2 a x + b) + 2 a Fy
    -------------------------------------------------, 
                             2     2 3/2
                 ((2 a x + b)  + Fy )
                   2                                2
    Fyy (2 a x + b)  - 2 Fxy Fy (2 a x + b) + 2 a Fy
    -------------------------------------------------, 
                             2     2 3/2
                 ((2 a x + b)  + Fy )
                   2                                2
    Fyy (2 a x + b)  - 2 Fxy Fy (2 a x + b) + 2 a Fy
    -------------------------------------------------, 
                             2     2 3/2
                 ((2 a x + b)  + Fy )
                   2                                2
    Fyy (2 a x + b)  - 2 Fxy Fy (2 a x + b) + 2 a Fy
    -------------------------------------------------, 
                             2     2 3/2
                 ((2 a x + b)  + Fy )
                   2                                2
    Fyy (2 a x + b)  - 2 Fxy Fy (2 a x + b) + 2 a Fy
    -------------------------------------------------, 
                             2     2 3/2
                 ((2 a x + b)  + Fy )
                   2                                2
    Fyy (2 a x + b)  - 2 Fxy Fy (2 a x + b) + 2 a Fy
    -------------------------------------------------, 
                             2     2 3/2
                 ((2 a x + b)  + Fy )
                   2                                2
    Fyy (2 a x + b)  - 2 Fxy Fy (2 a x + b) + 2 a Fy
    -------------------------------------------------, 
                             2     2 3/2
                 ((2 a x + b)  + Fy )
                   2                                2
    Fyy (2 a x + b)  - 2 Fxy Fy (2 a x + b) + 2 a Fy
    -------------------------------------------------, 
                             2     2 3/2
                 ((2 a x + b)  + Fy )
                   2                                2
    Fyy (2 a x + b)  - 2 Fxy Fy (2 a x + b) + 2 a Fy
    -------------------------------------------------, 
                             2     2 3/2
                 ((2 a x + b)  + Fy )
                   2                                2
    Fyy (2 a x + b)  - 2 Fxy Fy (2 a x + b) + 2 a Fy
    -------------------------------------------------, 
                             2     2 3/2
                 ((2 a x + b)  + Fy )
                   2                                2
    Fyy (2 a x + b)  - 2 Fxy Fy (2 a x + b) + 2 a Fy
    -------------------------------------------------, 
                             2     2 3/2
                 ((2 a x + b)  + Fy )
                   2                                2
    Fyy (2 a x + b)  - 2 Fxy Fy (2 a x + b) + 2 a Fy
    -------------------------------------------------, 
                             2     2 3/2
                 ((2 a x + b)  + Fy )
                   2                                2
    Fyy (2 a x + b)  - 2 Fxy Fy (2 a x + b) + 2 a Fy
    -------------------------------------------------, 
                             2     2 3/2
                 ((2 a x + b)  + Fy )
                   2                                2
    Fyy (2 a x + b)  - 2 Fxy Fy (2 a x + b) + 2 a Fy
    -------------------------------------------------, 
                             2     2 3/2
                 ((2 a x + b)  + Fy )
                   2                                2
    Fyy (2 a x + b)  - 2 Fxy Fy (2 a x + b) + 2 a Fy
    -------------------------------------------------, 
                             2     2 3/2
                 ((2 a x + b)  + Fy )
                   2                                2
    Fyy (2 a x + b)  - 2 Fxy Fy (2 a x + b) + 2 a Fy
    -------------------------------------------------, 
                             2     2 3/2
                 ((2 a x + b)  + Fy )
                   2                                2
    Fyy (2 a x + b)  - 2 Fxy Fy (2 a x + b) + 2 a Fy
    -------------------------------------------------, 
                             2     2 3/2
                 ((2 a x + b)  + Fy )
                   2                                2
    Fyy (2 a x + b)  - 2 Fxy Fy (2 a x + b) + 2 a Fy
    -------------------------------------------------, 
                             2     2 3/2
                 ((2 a x + b)  + Fy )
                   2                                2
    Fyy (2 a x + b)  - 2 Fxy Fy (2 a x + b) + 2 a Fy
    -------------------------------------------------, 
                             2     2 3/2
                 ((2 a x + b)  + Fy )
                   2                                2
    Fyy (2 a x + b)  - 2 Fxy Fy (2 a x + b) + 2 a Fy
    -------------------------------------------------, 
                             2     2 3/2
                 ((2 a x + b)  + Fy )
                   2                                2
    Fyy (2 a x + b)  - 2 Fxy Fy (2 a x + b) + 2 a Fy
    -------------------------------------------------, 
                             2     2 3/2
                 ((2 a x + b)  + Fy )
                   2                                2
    Fyy (2 a x + b)  - 2 Fxy Fy (2 a x + b) + 2 a Fy
    -------------------------------------------------, 
                             2     2 3/2
                 ((2 a x + b)  + Fy )
                   2                                2
    Fyy (2 a x + b)  - 2 Fxy Fy (2 a x + b) + 2 a Fy
    -------------------------------------------------, 
                             2     2 3/2
                 ((2 a x + b)  + Fy )
                   2                                2
    Fyy (2 a x + b)  - 2 Fxy Fy (2 a x + b) + 2 a Fy
    -------------------------------------------------, 
                             2     2 3/2
                 ((2 a x + b)  + Fy )
                   2                                2
    Fyy (2 a x + b)  - 2 Fxy Fy (2 a x + b) + 2 a Fy
    -------------------------------------------------, 
                             2     2 3/2
                 ((2 a x + b)  + Fy )
                   2                                2
    Fyy (2 a x + b)  - 2 Fxy Fy (2 a x + b) + 2 a Fy
    -------------------------------------------------, 
                             2     2 3/2
                 ((2 a x + b)  + Fy )
                   2                                2
    Fyy (2 a x + b)  - 2 Fxy Fy (2 a x + b) + 2 a Fy
    -------------------------------------------------, 
                             2     2 3/2
                 ((2 a x + b)  + Fy )
                   2                                2
    Fyy (2 a x + b)  - 2 Fxy Fy (2 a x + b) + 2 a Fy
    -------------------------------------------------, 
                             2     2 3/2
                 ((2 a x + b)  + Fy )
                   2                                2
    Fyy (2 a x + b)  - 2 Fxy Fy (2 a x + b) + 2 a Fy
    -------------------------------------------------, 
                             2     2 3/2
                 ((2 a x + b)  + Fy )
                   2                                2
    Fyy (2 a x + b)  - 2 Fxy Fy (2 a x + b) + 2 a Fy
    -------------------------------------------------, 
                             2     2 3/2
                 ((2 a x + b)  + Fy )
                   2                                2
    Fyy (2 a x + b)  - 2 Fxy Fy (2 a x + b) + 2 a Fy
    -------------------------------------------------, 
                             2     2 3/2
                 ((2 a x + b)  + Fy )
                   2                                2
    Fyy (2 a x + b)  - 2 Fxy Fy (2 a x + b) + 2 a Fy
    -------------------------------------------------, 
                             2     2 3/2
                 ((2 a x + b)  + Fy )
                   2                                2
    Fyy (2 a x + b)  - 2 Fxy Fy (2 a x + b) + 2 a Fy
    -------------------------------------------------, 
                             2     2 3/2
                 ((2 a x + b)  + Fy )
                   2                                2
    Fyy (2 a x + b)  - 2 Fxy Fy (2 a x + b) + 2 a Fy
    -------------------------------------------------, 
                             2     2 3/2
                 ((2 a x + b)  + Fy )
                   2                                2
    Fyy (2 a x + b)  - 2 Fxy Fy (2 a x + b) + 2 a Fy
    -------------------------------------------------, 
                             2     2 3/2
                 ((2 a x + b)  + Fy )
                   2                                2
    Fyy (2 a x + b)  - 2 Fxy Fy (2 a x + b) + 2 a Fy
    -------------------------------------------------, 
                             2     2 3/2
                 ((2 a x + b)  + Fy )
                   2                                2
    Fyy (2 a x + b)  - 2 Fxy Fy (2 a x + b) + 2 a Fy
    -------------------------------------------------, 
                             2     2 3/2
                 ((2 a x + b)  + Fy )
                   2                                2
    Fyy (2 a x + b)  - 2 Fxy Fy (2 a x + b) + 2 a Fy
    -------------------------------------------------, 
                             2     2 3/2
                 ((2 a x + b)  + Fy )
                   2                                2
    Fyy (2 a x + b)  - 2 Fxy Fy (2 a x + b) + 2 a Fy
    -------------------------------------------------, 
                             2     2 3/2
                 ((2 a x + b)  + Fy )
                   2                                2
    Fyy (2 a x + b)  - 2 Fxy Fy (2 a x + b) + 2 a Fy
    -------------------------------------------------, 
                             2     2 3/2
                 ((2 a x + b)  + Fy )
                   2                                2
    Fyy (2 a x + b)  - 2 Fxy Fy (2 a x + b) + 2 a Fy
    -------------------------------------------------, 
                             2     2 3/2
                 ((2 a x + b)  + Fy )
                   2                                2
    Fyy (2 a x + b)  - 2 Fxy Fy (2 a x + b) + 2 a Fy
    -------------------------------------------------, 
                             2     2 3/2
                 ((2 a x + b)  + Fy )
                   2                                2
    Fyy (2 a x + b)  - 2 Fxy Fy (2 a x + b) + 2 a Fy
    -------------------------------------------------, 
                             2     2 3/2
                 ((2 a x + b)  + Fy )
                   2                                2
    Fyy (2 a x + b)  - 2 Fxy Fy (2 a x + b) + 2 a Fy
    -------------------------------------------------, 
                             2     2 3/2
                 ((2 a x + b)  + Fy )
                   2                                2
    Fyy (2 a x + b)  - 2 Fxy Fy (2 a x + b) + 2 a Fy
    -------------------------------------------------, 
                             2     2 3/2
                 ((2 a x + b)  + Fy )
                   2                                2
    Fyy (2 a x + b)  - 2 Fxy Fy (2 a x + b) + 2 a Fy
    -------------------------------------------------, 
                             2     2 3/2
                 ((2 a x + b)  + Fy )
                   2                                2
    Fyy (2 a x + b)  - 2 Fxy Fy (2 a x + b) + 2 a Fy
    -------------------------------------------------, 
                             2     2 3/2
                 ((2 a x + b)  + Fy )
                   2                                2
    Fyy (2 a x + b)  - 2 Fxy Fy (2 a x + b) + 2 a Fy
    -------------------------------------------------, 
                             2     2 3/2
                 ((2 a x + b)  + Fy )
                   2                                2
    Fyy (2 a x + b)  - 2 Fxy Fy (2 a x + b) + 2 a Fy
    -------------------------------------------------, 
                             2     2 3/2
                 ((2 a x + b)  + Fy )
                   2                                2
    Fyy (2 a x + b)  - 2 Fxy Fy (2 a x + b) + 2 a Fy
    -------------------------------------------------, 
                             2     2 3/2
                 ((2 a x + b)  + Fy )
                   2                                2
    Fyy (2 a x + b)  - 2 Fxy Fy (2 a x + b) + 2 a Fy
    -------------------------------------------------, 
                             2     2 3/2
                 ((2 a x + b)  + Fy )
                   2                                2
    Fyy (2 a x + b)  - 2 Fxy Fy (2 a x + b) + 2 a Fy
    -------------------------------------------------, 
                             2     2 3/2
                 ((2 a x + b)  + Fy )
                   2                                2
    Fyy (2 a x + b)  - 2 Fxy Fy (2 a x + b) + 2 a Fy
    -------------------------------------------------, 
                             2     2 3/2
                 ((2 a x + b)  + Fy )
                   2                                2
    Fyy (2 a x + b)  - 2 Fxy Fy (2 a x + b) + 2 a Fy
    -------------------------------------------------, 
                             2     2 3/2
                 ((2 a x + b)  + Fy )
                   2                                2
    Fyy (2 a x + b)  - 2 Fxy Fy (2 a x + b) + 2 a Fy
    -------------------------------------------------, 
                             2     2 3/2
                 ((2 a x + b)  + Fy )
                   2                                2
    Fyy (2 a x + b)  - 2 Fxy Fy (2 a x + b) + 2 a Fy
    -------------------------------------------------, 
                             2     2 3/2
                 ((2 a x + b)  + Fy )
                   2                                2
    Fyy (2 a x + b)  - 2 Fxy Fy (2 a x + b) + 2 a Fy
    -------------------------------------------------, 
                             2     2 3/2
                 ((2 a x + b)  + Fy )
                   2                                2
    Fyy (2 a x + b)  - 2 Fxy Fy (2 a x + b) + 2 a Fy
    -------------------------------------------------, 
                             2     2 3/2
                 ((2 a x + b)  + Fy )
                   2                                2
    Fyy (2 a x + b)  - 2 Fxy Fy (2 a x + b) + 2 a Fy
    -------------------------------------------------, 
                             2     2 3/2
                 ((2 a x + b)  + Fy )
                   2                                2
    Fyy (2 a x + b)  - 2 Fxy Fy (2 a x + b) + 2 a Fy
    -------------------------------------------------, 
                             2     2 3/2
                 ((2 a x + b)  + Fy )
                   2                                2
    Fyy (2 a x + b)  - 2 Fxy Fy (2 a x + b) + 2 a Fy
    -------------------------------------------------, 
                             2     2 3/2
                 ((2 a x + b)  + Fy )
                   2                                2
    Fyy (2 a x + b)  - 2 Fxy Fy (2 a x + b) + 2 a Fy
    -------------------------------------------------, 
                             2     2 3/2
                 ((2 a x + b)  + Fy )
                   2                                2
    Fyy (2 a x + b)  - 2 Fxy Fy (2 a x + b) + 2 a Fy
    -------------------------------------------------, 
                             2     2 3/2
                 ((2 a x + b)  + Fy )
                   2                                2
    Fyy (2 a x + b)  - 2 Fxy Fy (2 a x + b) + 2 a Fy
    -------------------------------------------------, 
                             2     2 3/2
                 ((2 a x + b)  + Fy )
                   2                                2
    Fyy (2 a x + b)  - 2 Fxy Fy (2 a x + b) + 2 a Fy
    -------------------------------------------------, 
                             2     2 3/2
                 ((2 a x + b)  + Fy )
                   2                                2
    Fyy (2 a x + b)  - 2 Fxy Fy (2 a x + b) + 2 a Fy
    -------------------------------------------------, 
                             2     2 3/2
                 ((2 a x + b)  + Fy )
                   2                                2
    Fyy (2 a x + b)  - 2 Fxy Fy (2 a x + b) + 2 a Fy
    -------------------------------------------------, 
                             2     2 3/2
                 ((2 a x + b)  + Fy )
                   2                                2
    Fyy (2 a x + b)  - 2 Fxy Fy (2 a x + b) + 2 a Fy
    -------------------------------------------------, 
                             2     2 3/2
                 ((2 a x + b)  + Fy )
                   2                                2
    Fyy (2 a x + b)  - 2 Fxy Fy (2 a x + b) + 2 a Fy
    -------------------------------------------------, 
                             2     2 3/2
                 ((2 a x + b)  + Fy )
                   2                                2
    Fyy (2 a x + b)  - 2 Fxy Fy (2 a x + b) + 2 a Fy
    -------------------------------------------------, 
                             2     2 3/2
                 ((2 a x + b)  + Fy )
                   2                                2
    Fyy (2 a x + b)  - 2 Fxy Fy (2 a x + b) + 2 a Fy
    -------------------------------------------------, 
                             2     2 3/2
                 ((2 a x + b)  + Fy )
                   2                                2
    Fyy (2 a x + b)  - 2 Fxy Fy (2 a x + b) + 2 a Fy
    -------------------------------------------------, 
                             2     2 3/2
                 ((2 a x + b)  + Fy )
                   2                                2
    Fyy (2 a x + b)  - 2 Fxy Fy (2 a x + b) + 2 a Fy
    -------------------------------------------------, 
                             2     2 3/2
                 ((2 a x + b)  + Fy )
                   2                                2
    Fyy (2 a x + b)  - 2 Fxy Fy (2 a x + b) + 2 a Fy
    -------------------------------------------------, 
                             2     2 3/2
                 ((2 a x + b)  + Fy )
                   2                                2
    Fyy (2 a x + b)  - 2 Fxy Fy (2 a x + b) + 2 a Fy
    -------------------------------------------------, 
                             2     2 3/2
                 ((2 a x + b)  + Fy )
                   2                                2
    Fyy (2 a x + b)  - 2 Fxy Fy (2 a x + b) + 2 a Fy
    -------------------------------------------------, 
                             2     2 3/2
                 ((2 a x + b)  + Fy )
                   2                                2
    Fyy (2 a x + b)  - 2 Fxy Fy (2 a x + b) + 2 a Fy
    -------------------------------------------------, 
                             2     2 3/2
                 ((2 a x + b)  + Fy )
                   2                                2
    Fyy (2 a x + b)  - 2 Fxy Fy (2 a x + b) + 2 a Fy
    -------------------------------------------------, 
                             2     2 3/2
                 ((2 a x + b)  + Fy )
                   2                                2
    Fyy (2 a x + b)  - 2 Fxy Fy (2 a x + b) + 2 a Fy
    -------------------------------------------------, 
                             2     2 3/2
                 ((2 a x + b)  + Fy )
                   2                                2
    Fyy (2 a x + b)  - 2 Fxy Fy (2 a x + b) + 2 a Fy
    -------------------------------------------------, 
                             2     2 3/2
                 ((2 a x + b)  + Fy )
                   2                                2
    Fyy (2 a x + b)  - 2 Fxy Fy (2 a x + b) + 2 a Fy
    -------------------------------------------------, 
                             2     2 3/2
                 ((2 a x + b)  + Fy )
                   2                                2
    Fyy (2 a x + b)  - 2 Fxy Fy (2 a x + b) + 2 a Fy
    -------------------------------------------------, 
                             2     2 3/2
                 ((2 a x + b)  + Fy )
                   2                                2
    Fyy (2 a x + b)  - 2 Fxy Fy (2 a x + b) + 2 a Fy
    -------------------------------------------------, 
                             2     2 3/2
                 ((2 a x + b)  + Fy )
                   2                                2
    Fyy (2 a x + b)  - 2 Fxy Fy (2 a x + b) + 2 a Fy
    -------------------------------------------------, 
                             2     2 3/2
                 ((2 a x + b)  + Fy )
                   2                                2
    Fyy (2 a x + b)  - 2 Fxy Fy (2 a x + b) + 2 a Fy
    -------------------------------------------------, 
                             2     2 3/2
                 ((2 a x + b)  + Fy )
                   2                                2
    Fyy (2 a x + b)  - 2 Fxy Fy (2 a x + b) + 2 a Fy
    -------------------------------------------------, 
                             2     2 3/2
                 ((2 a x + b)  + Fy )
                   2                                2
    Fyy (2 a x + b)  - 2 Fxy Fy (2 a x + b) + 2 a Fy
    -------------------------------------------------, 
                             2     2 3/2
                 ((2 a x + b)  + Fy )
                   2                                2
    Fyy (2 a x + b)  - 2 Fxy Fy (2 a x + b) + 2 a Fy
    -------------------------------------------------, 
                             2     2 3/2
                 ((2 a x + b)  + Fy )
                   2                                2
    Fyy (2 a x + b)  - 2 Fxy Fy (2 a x + b) + 2 a Fy
    -------------------------------------------------, 
                             2     2 3/2
                 ((2 a x + b)  + Fy )
                   2                                2
    Fyy (2 a x + b)  - 2 Fxy Fy (2 a x + b) + 2 a Fy
    -------------------------------------------------, 
                             2     2 3/2
                 ((2 a x + b)  + Fy )
                   2                                2
    Fyy (2 a x + b)  - 2 Fxy Fy (2 a x + b) + 2 a Fy
    -------------------------------------------------, 
                             2     2 3/2
                 ((2 a x + b)  + Fy )
                   2                                2
    Fyy (2 a x + b)  - 2 Fxy Fy (2 a x + b) + 2 a Fy
    -------------------------------------------------]
                             2     2 3/2
                 ((2 a x + b)  + Fy )
    

Hasilnya sama dengan sebelumnya yang menggunakan persamaan parabola biasa.


# Latihan

* 
Bukalah buku Kalkulus.

* 
Cari dan pilih beberapa (paling sedikit 5 fungsi berbeda tipe/bentuk/jenis) fungsi dari buku tersebut, kemudian definisikan di
* EMT pada baris-baris perintah berikut (jika perlu tambahkan lagi).

* 
Untuk setiap fungsi, tentukan anti turunannya (jika ada), hitunglah integral tentu dengan batas-batas yang menarik (Anda
* tentukan sendiri), seperti contoh-contoh tersebut.

* 
Lakukan hal yang sama untuk fungsi-fungsi yang tidak dapat diintegralkan (cari sedikitnya 3 fungsi).

* 
Gambar grafik fungsi dan daerah integrasinya pada sumbu koordinat yang sama.

* 
Gunakan integral tentu untuk mencari luas daerah yang dibatasi oleh dua kurva yang berpotongan di dua titik. (Cari dan gambar
* kedua kurva dan arsir (warnai) daerah yang dibatasi oleh keduanya.)

* 
Gunakan integral tentu untuk menghitung volume benda putar kurva y= f(x) yang diputar mengelilingi sumbu x dari x=a sampai x=b,
* yakni


(Pilih fungsinya dan gambar kurva dan benda putar yang dihasilkan. Anda dapat mencari contoh-contoh bagaimana cara menggambar
benda hasil perputaran suatu kurva.)


- Gunakan integral tentu untuk menghitung panjang kurva y=f(x) dari x=a sampai x=b dengan menggunakan rumus:


(Pilih fungsi dan gambar kurvanya.)


- Apabila fungsi dinyatakan dalam koordinat kutub x=f(r,t), y=g(r,t), r=h(t), x=a bersesuaian dengan t=t0 dan x=b bersesuian
dengan t=t1, maka rumus di atas akan menjadi:


* 
Pilih beberapa kurva menarik (selain lingkaran dan parabola) dari buku  kalkulus. Nyatakan setiap kurva tersebut dalam bentuk:
*   a. koordinat Kartesius (persamaan y=f(x))
*   b. koordinat kutub ( r=r(theta))
*   c. persamaan parametrik x=x(t), y=y(t)
*   d. persamaan implit F(x,y)=0

* 
Tentukan kurvatur masing-masing kurva dengan menggunakan keempat representasi tersebut (hasilnya harus sama).

* 
Gambarlah kurva asli, kurva kurvatur, kurva jari-jari lingkaran oskulasi, dan salah satu lingkaran oskulasinya.


# Barisan dan Deret

(Catatan: bagian ini belum lengkap. Anda dapat membaca contoh-contoh pengguanaan EMT dan
Maxima untuk menghitung limit barisan, rumus jumlah parsial suatu deret, jumlah tak hingga
suatu deret konvergen, dan sebagainya. Anda dapat mengeksplor contoh-contoh di EMT atau
perbagai panduan penggunaan Maxima di software Maxima atau dari Internet.)


Barisan dapat didefinisikan dengan beberapa cara di dalam EMT, di antaranya:


* 
dengan cara yang sama seperti mendefinisikan vektor dengan elemen-elemen beraturan
* (menggunakan titik dua ":");

* 
menggunakan perintah "sequence" dan rumus barisan (suku ke -n);

* 
menggunakan perintah "iterate" atau "niterate";

* 
menggunakan fungsi Maxima "create_list" atau "makelist" untuk menghasilkan barisan
* simbolik;

* 
menggunakan fungsi biasa yang inputnya vektor atau barisan;

* 
menggunakan fungsi rekursif.


EMT menyediakan beberapa perintah (fungsi) terkait barisan, yakni:


* 
sum: menghitung jumlah semua elemen suatu barisan

* 
cumsum: jumlah kumulatif suatu barisan

* 
differences: selisih antar elemen-elemen berturutan


EMT juga dapat digunakan untuk menghitung jumlah deret berhingga maupun deret tak hingga,
dengan menggunakan perintah (fungsi) "sum". Perhitungan dapat dilakukan secara numerik
maupun simbolik dan eksak.


Berikut adalah beberapa contoh perhitungan barisan dan deret menggunakan EMT.


\>1:10 // barisan sederhana


    [1,  2,  3,  4,  5,  6,  7,  8,  9,  10]

\>1:2:30


    [1,  3,  5,  7,  9,  11,  13,  15,  17,  19,  21,  23,  25,  27,  29]

# Iterasi dan Barisan

EMT menyediakan fungsi iterate("g(x)", x0, n) untuk melakukan iterasi


Berikut ini disajikan contoh-contoh penggunaan iterasi dan rekursi dengan EMT. Contoh
pertama menunjukkan pertumbuhan dari nilai awal 1000 dengan laju pertambahan 5%, selama 10
periode.


\>q=1.05; iterate("x\*q",1000,n=10)'


             1000 
             1050 
           1102.5 
          1157.63 
          1215.51 
          1276.28 
           1340.1 
           1407.1 
          1477.46 
          1551.33 
          1628.89 

Contoh berikutnya memperlihatkan bahaya menabung di bank pada masa sekarang! Dengan bunga
tabungan sebesar 6% per tahun atau 0.5% per bulan dipotong pajak 20%, dan biaya administrasi
10000 per bulan, tabungan sebesar 1 juta tanpa diambil selama sekitar 10 tahunan akan habis
diambil oleh bank!


\>r=0.005; plot2d(iterate("(1+0.8\*r)\*x-10000",1000000,n=130)):


Silakan Anda coba-coba, dengan tabungan minimal berapa agar tidak akan habis diambil oleh
bank dengan ketentuan bunga dan biaya administrasi seperti di atas.


Berikut adalah perhitungan minimal tabungan agar aman di bank dengan bunga sebesar r dan
biaya administrasi a, pajak bunga 20%.


\>&solve(0.8\*r\*A-a,A), &% with [r=0.005, a=10] 


    
                                       5 a
                                  [A = ---]
                                       4 r
    
    
                                 [A = 2500.0]
    

Berikut didefinisikan fungsi untuk menghitung saldo tabungan, kemudian dilakukan iterasi.


\>function saldo(x,r,a) := round((1+0.8\*r)\*x-a,2);

\>iterate({{"saldo",0.005,10}},1000,n=6)


    [1000,  994,  987.98,  981.93,  975.86,  969.76,  963.64]

\>iterate({{"saldo",0.005,10}},2000,n=6)


    [2000,  1998,  1995.99,  1993.97,  1991.95,  1989.92,  1987.88]

\>iterate({{"saldo",0.005,10}},2500,n=6)


    [2500,  2500,  2500,  2500,  2500,  2500,  2500]

Tabungan senilai 2,5 juta akan aman dan tidak akan berubah nilai (jika tidak ada penarikan),
sedangkan jika tabungan awal kurang dari 2,5 juta, lama kelamaan akan berkurang meskipun
tidak pernah dilakukan penarikan uang tabungan.


\>iterate({{"saldo",0.005,10}},3000,n=6)


    [3000,  3002,  3004.01,  3006.03,  3008.05,  3010.08,  3012.12]

Tabungan yang lebih dari 2,5 juta baru akan bertambah jika tidak ada penarikan.


Untuk barisan yang lebih kompleks dapat digunakan fungsi "sequence()". Fungsi ini menghitung
nilai-nilai x[n] dari semua nilai sebelumnya, x[1],...,x[n-1] yang diketahui.


Berikut adalah contoh barisan Fibonacci.


\>sequence("x[n-1]+x[n-2]",[1,1],15)


    [1,  1,  2,  3,  5,  8,  13,  21,  34,  55,  89,  144,  233,  377,  610]

Barisan Fibonacci memiliki banyak sifat menarik, salah satunya adalah akar pangkat ke-n suku
ke-n akan konvergen ke pecahan emas:


\>&'(1+sqrt(5))/2=float((1+sqrt(5))/2)


    
                       sqrt(5) + 1
                       ----------- = 1.618033988749895
                            2
    

\>plot2d(sequence("x[n-1]+x[n-2]",[1,1],250)^(1/(1:250))):


Barisan yang sama juga dapat dihasilkan dengan menggunakan loop.


\>x=ones(500); for k=3 to 500; x[k]=x[k-1]+x[k-2]; end;


Rekursi dapat dilakukan dengan menggunakan rumus yang tergantung pada semua elemen
sebelumnya. Pada contoh berikut, elemen ke-n merupakan jumlah (n-1) elemen sebelumnya,
dimulai dengan 1 (elemen ke-1). Jelas, nilai elemen ke-n adalah 2^(n-2), untuk n=2, 4, 5,
....


\>sequence("sum(x)",1,10)


    [1,  1,  2,  4,  8,  16,  32,  64,  128,  256]

Selain menggunakan ekspresi dalam x dan n, kita juga dapat menggunakan fungsi.


Pada contoh berikut, digunakan iterasi


dengan A suatu matriks 2x2, dan setiap x[n] merupakan matriks/vektor 2x1.


\>A=[1,1;1,2]; function suku(x,n) := A.x[,n-1]

\>sequence("suku",[1;1],6)


    Real 2 x 6 matrix
    
                1             2             5            13     ...
                1             3             8            21     ...

Hasil yang sama juga dapat diperoleh dengan menggunakan fungsi perpangkatan matriks
"matrixpower()". Cara ini lebih cepat, karena hanya menggunakan perkalian matriks sebanyak
log_2(n).


\>sequence("matrixpower(A,n).[1;1]",1,6)


    Real 2 x 6 matrix
    
                1             5            13            34     ...
                1             8            21            55     ...

# Spiral Theodorus

image: Spiral_of_Theodorus.png


Spiral Theodorus (spiral segitiga siku-siku) dapat digambar secara rekursif. Rumus
rekursifnya adalah:


yang menghasilkan barisan bilangan kompleks.


\>function g(n) := 1+I/sqrt(n)


Rekursinya dapat dijalankan sebanyak 17 untuk menghasilkan barisan 17 bilangan kompleks,
kemudian digambar bilangan-bilangan kompleksnya.


\>x=sequence("g(n-1)\*x[n-1]",1,17); 

\>plot2d(x,r=3.5):


Selanjutnya dihubungan titik 0 dengan titik-titik kompleks tersebut menggunakan loop.


\>for i=1:cols(x); plot2d([0,x[i]],\>add); end:

\> 


Spiral tersebut juga dapat didefinisikan menggunakan fungsi rekursif, yang tidak memmerlukan
indeks dan bilangan kompleks. Dalam hal ini diigunakan vektor kolom pada bidang.


\>function gstep (v) ...


    w=[-v[2];v[1]];
    return v+w/norm(w);
    endfunction
</pre>
Jika dilakukan iterasi 16 kali dimulai dari [1;0] akan didapatkan matriks yang memuat
vektor-vektor dari setiap iterasi.


\>x=iterate("gstep",[1;0],16); plot2d(x[1],x[2],r=3.5,\>points):


# Kekonvergenan

Terkadang kita ingin melakukan iterasi sampai konvergen. Apabila iterasinya tidak konvergen
setelah ditunggu lama, Anda dapat menghentikannya dengan menekan tombol [ESC].


\>iterate("cos(x)",1) // iterasi x(n+1)=cos(x(n)), dengan x(0)=1.


    0.739085133216

Iterasi tersebut konvergen ke penyelesaian persamaan


Iterasi ini juga dapat dilakukan pada interval, hasilnya adalah barisan interval yang memuat
akar tersebut.


\>hasil := iterate("cos(x)",~1,2~) //iterasi x(n+1)=cos(x(n)), dengan interval awal (1, 2)


    ~0.739085133211,0.7390851332133~

Jika interval hasil tersebut sedikit diperlebar, akan terlihat bahwa interval tersebut
memuat akar persamaan x=cos(x).


\>h=expand(hasil,100), cos(h) << h


    ~0.73908513309,0.73908513333~
    1

Iterasi juga dapat digunakan pada fungsi yang didefinisikan.


\>function f(x) := (x+2/x)/2


Iterasi x(n+1)=f(x(n)) akan konvergen ke akar kuadrat 2.


\>iterate("f",2), sqrt(2)


    1.41421356237
    1.41421356237

Jika pada perintah iterate diberikan tambahan parameter n, maka hasil iterasinya akan
ditampilkan mulai dari iterasi pertama sampai ke-n.


\>iterate("f",2,5)


    [2,  1.5,  1.41667,  1.41422,  1.41421,  1.41421]

Untuk iterasi ini tidak dapat dilakukan terhadap interval.


\>niterate("f",~1,2~,5)


    [ ~1,2~,  ~1,2~,  ~1,2~,  ~1,2~,  ~1,2~,  ~1,2~ ]

Perhatikan, hasil iterasinya sama dengan interval awal. Alasannya adalah perhitungan dengan
interval bersifat terlalu longgar. Untuk meingkatkan perhitungan pada ekspresi dapat
digunakan pembagian intervalnya, menggunakan fungsi ieval().


\>function s(x) := ieval("(x+2/x)/2",x,10)


Selanjutnya dapat dilakukan iterasi hingga diperoleh hasil optimal, dan intervalnya tidak
semakin mengecil. Hasilnya berupa interval yang memuat akar persamaan:


Satu-satunya solusi adalah


\>iterate("s",~1,2~)


    ~1.41421356236,1.41421356239~

Fungsi "iterate()" juga dapat bekerja pada vektor. Berikut adalah contoh fungsi vektor, yang
menghasilkan rata-rata aritmetika dan rata-rata geometri.


Iterasi ke-n disimpan pada vektor kolom x[n].


\>function g(x) := [(x[1]+x[2])/2;sqrt(x[1]\*x[2])]


Iterasi dengan menggunakan fungsi tersebut akan konvergen ke rata-rata aritmetika dan
geometri dari nilai-nilai awal. 


\>iterate("g",[1;5])


          2.60401 
          2.60401 

Hasil tersebut konvergen agak cepat, seperti kita cek sebagai berikut.


\>iterate("g",[1;5],4)


                1             3       2.61803       2.60403       2.60401 
                5       2.23607       2.59002       2.60399       2.60401 

Iterasi pada interval dapat dilakukan dan stabil, namun tidak menunjukkan bahwa limitnya
pada batas-batas yang dihitung.


\>iterate("g",[~1~;~5~],4)


    Interval 2 x 5 matrix
    
    ~0.999999999999999778,1.00000000000000022~     ...
    ~4.99999999999999911,5.00000000000000089~     ...

Iterasi berikut konvergen sangat lambat.


\>iterate("sqrt(x)",2,10)


    [2,  1.41421,  1.18921,  1.09051,  1.04427,  1.0219,  1.01089,
    1.00543,  1.00271,  1.00135,  1.00068]

Kekonvergenan iterasi tersebut dapat dipercepatdengan percepatan Steffenson:


\>steffenson("sqrt(x)",2,10)


    [1.04888,  1.00028,  1,  1]

# Iterasi menggunakan Loop yang ditulis Langsung

Berikut adalah beberapa contoh penggunaan loop untuk melakukan iterasi yang ditulis langsung
pada baris perintah.


\>x=2; repeat x=(x+2/x)/2; until x^2~=2; end; x,


    1.41421356237

Penggabungan matriks menggunakan tanda "|" dapat digunakan untuk menyimpan semua hasil
iterasi.


\>v=[1]; for i=2 to 8; v=v|(v[i-1]\*i); end; v,


    [1,  2,  6,  24,  120,  720,  5040,  40320]

hasil iterasi juga dapat disimpan pada vektor yang sudah ada.


\>v=ones(1,100); for i=2 to cols(v); v[i]=v[i-1]\*i; end; ...  
\>   plot2d(v,logplot=1):

\>A =[0.5,0.2;0.7,0.1]; b=[2;2]; ...  
\>   x=[1;1]; repeat xnew=A.x-b; until all(xnew~=x); x=xnew; end; ...  
\>   x,


         -7.09677 
         -7.74194 

# Iterasi di dalam Fungsi

Fungsi atau program juga dapat menggunakan iterasi dan dapat digunakan untuk melakukan iterasi. Berikut adalah beberapa contoh
iterasi di dalam fungsi.


Contoh berikut adalah suatu fungsi untuk menghitung berapa lama suatu iterasi konvergen. Nilai fungsi tersebut adalah hasil akhir
iterasi dan banyak iterasi sampai konvergen.


\>function map hiter(f$,x0) ...


    x=x0;
    maxiter=0;
    repeat
      xnew=f$(x);
      maxiter=maxiter+1;
      until xnew~=x;
      x=xnew;
    end;
    return maxiter;
    endfunction
</pre>
Misalnya, berikut adalah iterasi untuk mendapatkan hampiran akar kuadrat 2, cukup cepat,
konvergen pada iterasi ke-5, jika dimulai dari hampiran awal 2.


\>hiter("(x+2/x)/2",2)


    5

Karena fungsinya didefinisikan menggunakan "map". maka nilai awalnya dapat berupa vektor.


\>x=1.5:0.1:10; hasil=hiter("(x+2/x)/2",x); ...  
\>     plot2d(x,hasil):


Dari gambar di atas terlihat bahwa kekonvergenan iterasinya semakin lambat, untuk nilai awal
semakin besar, namun penambahnnya tidak kontinu. Kita dapat menemukan kapan maksimum
iterasinya bertambah.


\>hasil[1:10]


    [4,  5,  5,  5,  5,  5,  6,  6,  6,  6]

\>x[nonzeros(differences(hasil))]


    [1.5,  2,  3.4,  6.6]

maksimum iterasi sampai konvergen meningkat pada saat nilai awalnya 1.5, 2, 3.4, dan 6.6.


Contoh berikutnya adalah metode Newton pada polinomial kompleks berderajat 3.


\>p &= x^3-1; newton &= x-p/diff(p,x); &newton


    
                                       3
                                      x  - 1
                                  x - ------
                                          2
                                       3 x
    

Selanjutnya didefinisikan fungsi untuk melakukan iterasi (aslinya 10 kali).


\>function iterasi(f$,x,n=10) ...


    loop 1 to n; x=f$(x); end;
    return x;
    endfunction
</pre>
Kita mulai dengan menentukan titik-titik grid pada bidang kompleksnya.


\>r=1.5; x=linspace(-r,r,501); Z=x+I\*x'; W=iterasi(newton,Z);


Berikut adalah akar-akar polinomial di atas.


\>z=&solve(p)()


    [ -0.5+0.866025i,  -0.5-0.866025i,  1+0i  ]

Untuk menggambar hasil iterasinya, dihitung jarak dari hasil iterasi ke-10 ke masing-masing
akar, kemudian digunakan untuk menghitung warna yang akan digambar, yang menunjukkan limit
untuk masing-masing nilai awal. 


Fungsi plotrgb() menggunakan jendela gambar terkini untuk menggambar warna RGB sebagai
matriks.


\>C=rgb(max(abs(W-z[1]),1),max(abs(W-z[2]),1),max(abs(W-z[3]),1)); ...  
\>     plot2d(none,-r,r,-r,r); plotrgb(C):


# Iterasi Simbolik

Seperti sudah dibahas sebelumnya, untuk menghasilkan barisan ekspresi simbolik dengan Maxima
dapat digunakan fungsi makelist().


\>&powerdisp:true // untuk menampilkan deret pangkat mulai dari suku berpangkat terkecil


    
                                     true
    

\>deret &= makelist(taylor(exp(x),x,0,k),k,1,3); &deret // barisan deret Taylor untuk e^x


    
                                      2           2    3
                                     x           x    x
                     [1 + x, 1 + x + --, 1 + x + -- + --]
                                     2           2    6
    

Untuk mengubah barisan deret tersebut menjadi vektor string di EMT digunakan fungsi
mxm2str(). Selanjutnya, vektor string/ekspresi hasilnya dapat digambar seperti menggambar
vektor eskpresi pada EMT.


\>plot2d("exp(x)",0,3): // plot fungsi aslinya, e^x

\>plot2d(mxm2str("deret"),\>add,color=4:6): // plot ketiga deret taylor hampiran fungsi tersebut


Selain cara di atas dapat juga dengan cara menggunakan indeks pada vektor/list yang
dihasilkan.


\>&deret[3]


    
                                        2    3
                                       x    x
                               1 + x + -- + --
                                       2    6
    

\>plot2d(["exp(x)",&deret[1],&deret[2],&deret[3]],0,3,color=1:4):

\>&sum(sin(k\*x)/k,k,1,5)


    
                       sin(2 x)   sin(3 x)   sin(4 x)   sin(5 x)
              sin(x) + -------- + -------- + -------- + --------
                          2          3          4          5
    

Berikut adalah cara menggambar kurva


\>plot2d(&sum(sin((2\*k+1)\*x)/(2\*k+1),k,0,20),0,2pi):


Hal serupa juga dapat dilakukan dengan menggunakan matriks, misalkan kita akan menggambar
kurva


\>x=linspace(0,2pi,1000); k=1:100; y=sum(sin(k\*x')/k)'; plot2d(x,y):


# Tabel Fungsi

Terdapat cara menarik untuk menghasilkan barisan dengan ekspresi Maxima. Perintah
mxmtable() berguna untuk menampilkan dan menggambar barisan dan menghasilkan barisan sebagai
vektor kolom. 


Sebagai contoh berikut adalah barisan turunan ke-n x^x di x=1.


\>mxmtable("diffat(x^x,x=1,n)","n",1,8,frac=1);


            1 
            2 
            3 
            8 
           10 
           54 
          -42 
          944 

\>&'sum(k, k, 1, n) = factor(ev(sum(k, k, 1, n),simpsum=true)) // simpsum:menghitung deret secara simbolik


    
                              n
                             ====
                             \         n (1 + n)
                              &gt;    k = ---------
                             /             2
                             ====
                             k = 1
    

\>&'sum(1/(3^k+k), k, 0, inf) = factor(ev(sum(1/(3^k+k), k, 0, inf),simpsum=true))


    
                         inf            inf
                         ====           ====
                         \       1      \       1
                          &gt;    ------ =  &gt;    ------
                         /          k   /          k
                         ====  k + 3    ====  k + 3
                         k = 0          k = 0
    

Di sini masih gagal, hasilnya tidak dihitung.


\>&'sum(1/x^2, x, 1, inf)= ev(sum(1/x^2, x, 1, inf),simpsum=true) // ev: menghitung nilai ekspresi


    
                                inf
                                ====         2
                                \     1    pi
                                 &gt;    -- = ---
                                /      2    6
                                ====  x
                                x = 1
    

\>&'sum((-1)^(k-1)/k, k, 1, inf) = factor(ev(sum((-1)^(x-1)/x, x, 1, inf),simpsum=true))


    
                     inf                    inf
                     ====       - 1 + k     ====       x
                     \     (- 1)            \     (- 1)
                      &gt;    ------------ = -  &gt;    ------
                     /          k           /       x
                     ====                   ====
                     k = 1                  x = 1
    

Di sini masih gagal, hasilnya tidak dihitung.


\>&'sum((-1)^k/(2\*k-1), k, 1, inf) = factor(ev(sum((-1)^k/(2\*k-1), k, 1, inf),simpsum=true))


    
                      inf               inf
                      ====        k     ====        k
                      \      (- 1)      \      (- 1)
                       &gt;    --------- =  &gt;    ---------
                      /     - 1 + 2 k   /     - 1 + 2 k
                      ====              ====
                      k = 1             k = 1
    

\>&ev(sum(1/n!, n, 0, inf),simpsum=true)


    
                                   inf
                                   ====
                                   \     1
                                    &gt;    --
                                   /     n!
                                   ====
                                   n = 0
    

Di sini masih gagal, hasilnya tidak dihitung, harusnya hasilnya e.


\>&assume(abs(x)<1); &'sum(a\*x^k, k, 0, inf)=ev(sum(a\*x^k, k, 0, inf),simpsum=true), &forget(abs(x)<1);


    
                                inf
                                ====
                                \      k     a
                              a  &gt;    x  = -----
                                /          1 - x
                                ====
                                k = 0
    

Deret geometri tak hingga, dengan asumsi rasional antara -1 dan 1.


\>&'sum(x^k/k!,k,0,inf)=ev(sum(x^k/k!,k,0,inf),simpsum=true)


    
                             inf        inf
                             ====   k   ====   k
                             \     x    \     x
                              &gt;    -- =  &gt;    --
                             /     k!   /     k!
                             ====       ====
                             k = 0      k = 0
    

\>&limit(sum(x^k/k!,k,0,n),n,inf)


    
                                        n
                                       ====   k
                                       \     x
                              limit     &gt;    --
                              n -&gt; inf /     k!
                                       ====
                                       k = 0
    

\>function d(n) &= sum(1/(k^2-k),k,2,n); &'d(n)=d(n)


    
                                    n
                                   ====
                                   \        1
                            d(n) =  &gt;    --------
                                   /            2
                                   ====  - k + k
                                   k = 2
    

\>&d(10)=ev(d(10),simpsum=true)


    
                              10
                             ====
                             \        1       9
                              &gt;    -------- = --
                             /            2   10
                             ====  - k + k
                             k = 2
    

\>&d(100)=ev(d(100),simpsum=true)


    
                             100
                             ====
                             \        1       99
                              &gt;    -------- = ---
                             /            2   100
                             ====  - k + k
                             k = 2
    

# Deret Taylor

Deret Taylor suatu fungsi f yang diferensiabel sampai tak hingga di sekitar x=a adalah:


\>&'e^x =taylor(exp(x),x,0,10) // deret Taylor e^x di sekitar x=0, sampai suku ke-11


    
                           2    3    4    5     6      7      8        9
              x           x    x    x    x     x      x      x        x
             e  = 1 + x + -- + -- + -- + --- + --- + ---- + ----- + ------
                          2    6    24   120   720   5040   40320   362880
                                                                      10
                                                                     x
                                                                 + -------
                                                                   3628800
    

\>&'log(x)=taylor(log(x),x,1,10)// deret log(x) di sekitar x=1


    
                                     2            3            4
                            (- 1 + x)    (- 1 + x)    (- 1 + x)
             log(x) = - 1 - ---------- + ---------- - ----------
                                2            3            4
                5            6            7            8            9
       (- 1 + x)    (- 1 + x)    (- 1 + x)    (- 1 + x)    (- 1 + x)
     + ---------- - ---------- + ---------- - ---------- + ----------
           5            6            7            8            9
                10
       (- 1 + x)
     - ----------- + x
           10
    

