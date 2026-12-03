# Kalkulus dengan EMT
Materi Kalkulus mencakup di antaranya:


* 
Fungsi (fungsi aljabar, trigonometri, eksponensial, logaritma,
* komposisi fungsi)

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

* 
Fungsi Multivariabel (grafik, turunan parsial, integral lipat, dan
* aplikasinya).


EMT (bersama Maxima) dapat digunakan untuk melakukan semua perhitungan
di dalam kalkulus, baik secara numerik maupun analitik (eksak).


Pada notebook ini setiap bab disusun dengan urutan: (1) uraian materi
(teori), (2) penyelesaian soal dengan EMT, dan (3) penjelasan hasil.
Contoh-contoh bawaan notebook tetap dipertahankan, dan setiap bagian
"Latihan" dilengkapi penyelesaiannya. Perintah yang ditambahkan dapat
dijalankan dengan menekan ENTER pada barisnya.


Daftar Isi: 1. Fungsi


    1.1 Uraian Materi


    1.2 Mendefinisikan Fungsi


    1.3 Latihan Fungsi


2. Limit Fungsi


    2.1 Uraian Materi


    2.2 Menghitung Limit


    2.3 Latihan Limit


3. Turunan Fungsi


    3.1 Uraian Materi


    3.2 Menentukan Turunan Fungsi


    3.3 Latihan Turunan Fungsi


4. Integral Tak Tentu


    4.1 Uraian Materi


    4.2 Menghitung Integral Tak Tentu


    4.3 Contoh Soal dari Buku Kalkulus


    4.4 Latihan Integral Tak Tentu


5. Integral Tentu dan Aplikasinya


    5.1 Uraian Materi


    5.2 Menghitung Integral Tentu


    5.3 Aplikasi Integral Tentu


    5.4 Panjang Kurva


    5.5 Koordinat Kartesius


    5.6 Sikloid


    5.7 Kurvatur (Kelengkungan) Kurva


    5.8 Definisi Kurvatur dengan Fungsi Parametrik Panjang Kurva


    5.9 Latihan Integral Tentu dan Aplikasinya


6. Barisan dan Deret


    6.1 Uraian Materi


    6.2 Barisan dan Deret di EMT


    6.3 Iterasi dan Barisan


    6.4 Spiral Theodorus


    6.5 Kekonvergenan


    6.6 Iterasi menggunakan Loop yang ditulis Langsung


    6.7 Iterasi di dalam Fungsi


    6.8 Iterasi Simbolik


    6.9 Tabel Fungsi


    6.10 Deret Taylor


    6.11 Latihan Barisan dan Deret


7. Fungsi Multivariabel


    7.1 Uraian Materi


    7.2 Grafik Fungsi Dua Variabel


    7.3 Turunan Parsial


    7.4 Integral Lipat Dua


    7.5 Aplikasi


    7.6 Latihan Fungsi Multivariabel


## 1. Fungsi

*** 1.1 Uraian Materi


Fungsi adalah aturan yang memadankan setiap anggota himpunan A (daerah
asal atau domain) dengan tepat satu anggota himpunan B (daerah kawan
atau kodomain). Jika f memadankan x dengan y, ditulis y=f(x). Himpunan
semua nilai y yang dihasilkan disebut daerah hasil (range). Kurva
(grafik) fungsi adalah himpunan semua titik (x,f(x)) pada bidang
koordinat.


$$f:A\to B,\quad y=f(x),\quad \text{Grafik}(f)=\{(x,f(x)) : x\in D_f\}$$Jenis-jenis fungsi yang dibahas pada kalkulus antara lain: - Fungsi
aljabar: polinomial (misalnya x^3-3x+1), rasional (hasil bagi dua
polinomial, misalnya (x^2-1)/(x-2)), dan fungsi akar (misalnya
sqrt(x+4)).


- Fungsi trigonometri: sin x, cos x, tan x, dan seterusnya. Fungsi ini
periodik.


- Fungsi eksponensial: a^x atau e^x, selalu bernilai positif dan
monoton.


- Fungsi logaritma: log_a x atau ln x, merupakan invers fungsi
eksponensial, terdefinisi untuk x&gt;0.


- Komposisi fungsi: (f o g)(x) = f(g(x)). Domainnya adalah semua x di
domain g sehingga g(x) berada di domain f.


Sifat-sifat fungsi yang penting: fungsi genap (f(-x)=f(x), grafiknya
simetris terhadap sumbu y), fungsi ganjil (f(-x)=-f(x), grafiknya
simetris terhadap titik asal), fungsi naik/turun (monoton), fungsi
periodik (f(x+T)=f(x)), dan fungsi invers (ada jika fungsinya
satu-satu).


$$(f\circ g)(x)=f(g(x)),\qquad f(f^{-1}(x))=x,\qquad f(-x)=\begin{cases} f(x) & \text{genap}\\ -f(x) & \text{ganjil}\end{cases}$$*** 1.2 Mendefinisikan Fungsi


Terdapat beberapa cara mendefinisikan fungsi pada EMT, yakni:


* 
Menggunakan format nama_fungsi := rumus fungsi (untuk fungsi
* numerik),

* 
Menggunakan format nama_fungsi &amp;= rumus fungsi (untuk fungsi
* simbolik, namun dapat dihitung secara numerik),

* 
Menggunakan format nama_fungsi &amp;&amp;= rumus fungsi (untuk fungsi
* simbolik murni, tidak dapat dihitung langsung),

* 
Fungsi sebagai program EMT.


Setiap format harus diawali dengan perintah function (bukan sebagai
ekspresi).


Berikut adalah adalah beberapa contoh cara mendefinisikan fungsi:


$$f(x)=2x^2+e^{\sin(x)}.$$\>function f(x) := 2\*x^2+exp(sin(x)) // fungsi numerik

\>f(0), f(1), f(pi)


    1
    4.31977682472
    20.7392088022

\>f(a) // tidak dapat dihitung nilainya


    Variable or function a not found.
    Error in:
    f(a) // tidak dapat dihitung nilainya ...
       ^

Hasil: EMT menampilkan pesan kesalahan karena variabel a belum diberi
nilai, sehingga f(a) tidak dapat dihitung oleh fungsi numerik. Gunakan
fungsi simbolik (format &amp;=) jika ingin menghitung f(a). Silakan Anda
plot kurva fungsi di atas!


\>aspect(1.5); plot2d("f(x)",-3,3):


![images/TugasAplikom5Zidane25030630038-004.png](images/TugasAplikom5Zidane25030630038-004.png)

Kurva f(x)=2x^2+e^{sin x} berbentuk seperti parabola yang sedikit
bergelombang karena faktor e^{sin x} berosilasi antara 1/e dan e.
Nilai minimumnya terjadi di sekitar x=0.


Berikutnya kita definisikan fungsi:


$$g(x)=\frac{\sqrt{x^2-3x}}{x+1}.$$\>function g(x) := sqrt(x^2-3\*x)/(x+1)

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

Hasil: EMT menampilkan pesan kesalahan perhitungan bilangan riil, karena untuk x=1 nilai x^2-3x = -2 negatif sehingga
akar kuadratnya adalah bilangan kompleks. Fungsi numerik EMT hanya bekerja pada bilangan riil. Daerah asal g adalah
x&lt;=0 atau x&gt;=3 (dan x tidak sama dengan -1).
Silakan Anda plot kurva fungsi di atas!


\>plot2d("g(x)",-10,10):


![images/TugasAplikom5Zidane25030630038-006.png](images/TugasAplikom5Zidane25030630038-006.png)

Kurva g hanya ada untuk x&lt;=0 atau x&gt;=3 (di antara 0 dan 3 nilai di dalam akar negatif), dan terputus di x=-1 yang
merupakan asimtot tegak. Untuk x menuju tak hingga, g(x) mendekati 1.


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


\>function u(x) := g(f(x))

\>plot2d("h(x)",3,12); plot2d("u(x)",3,12,\>add,color=red):


![images/TugasAplikom5Zidane25030630038-007.png](images/TugasAplikom5Zidane25030630038-007.png)

\>plot2d(["f(x)","g(x)"],-5,10,color=[blue,red]):


![images/TugasAplikom5Zidane25030630038-008.png](images/TugasAplikom5Zidane25030630038-008.png)

Kurva biru adalah h(x)=f(g(x)) dan kurva merah adalah u(x)=g(f(x)). Keduanya berbeda, sehingga komposisi fungsi tidak
bersifat komutatif. Grafik terakhir menunjukkan f (biru) dan g (merah) pada satu bidang koordinat.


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


![images/TugasAplikom5Zidane25030630038-009.png](images/TugasAplikom5Zidane25030630038-009.png)

\>function f(x) &= 2\*E^x // fungsi simbolik


    
                                        x
                                     2 E
    

\>$f(a) // nilai fungsi secara simbolik


$$2\,e^{a}$$\>f(E) // nilai fungsi berupa bilangan desimal


    30.308524483

\>$f(E), $float(%)


$$2\,e^{e}$$$$30.30852448295852$$\>function g(x) &= 3\*x+1


    
                                   3 x + 1
    

\>function h(x) &= f(g(x)) // komposisi fungsi


    
                                     3 x + 1
                                  2 E
    

\>plot2d("h(x)",-1,1):


![images/TugasAplikom5Zidane25030630038-013.png](images/TugasAplikom5Zidane25030630038-013.png)

*** 1.3 Latihan Fungsi


Bukalah buku Kalkulus. Cari dan pilih beberapa (paling sedikit 5 fungsi berbeda
tipe/bentuk/jenis) fungsi dari buku tersebut, kemudian definisikan fungsi-fungsi tersebut dan
komposisinya di EMT pada baris-baris perintah berikut (jika perlu tambahkan lagi). Untuk setiap
fungsi, hitung beberapa nilainya, baik untuk satu nilai maupun vektor. Gambar grafik
fungsi-fungsi tersebut dan komposisi-komposisi 2 fungsi.


Juga, carilah fungsi beberapa (dua) variabel. Lakukan hal sama seperti di atas.


Penyelesaian. Dipilih 6 fungsi dengan jenis berbeda seperti yang lazim ditemui pada buku Kalkulus:


\>function p(x) := x^3-3\*x+1

\>function q(x) := (x^2-1)/(x-2)

\>function r(x) := sin(2\*x)+cos(x)

\>function s(x) := exp(-x^2)

\>function t(x) := log(x^2+1)

\>function u(x) := sqrt(x+4)

\>p(2), q(3), r(pi/2), s(1), t(2), u(5)


    3
    8
    0
    0.367879441171
    1.60943791243
    3

Nilai r(pi/2) seharusnya sama dengan 0, tetapi EMT menampilkan 1.8e-16 akibat galat pembulatan bilangan desimal
(karena pi hanya hampiran). Nilai sekecil ini dapat dianggap 0.


Nilai untuk vektor (beberapa nilai sekaligus):


\>p(-2:2)


    [-1,  3,  1,  -1,  3]

\>q(3:7)


    [8,  7.5,  8,  8.75,  9.6]

\>t(0:5)


    [0,  0.693147,  1.60944,  2.30259,  2.83321,  3.2581]

Komposisi dua fungsi, misalnya u(t(x)) = sqrt(ln(x^2+1)+4) dan p(s(x)):


\>function ut(x) := u(t(x))

\>function ps(x) := p(s(x))

\>ut(0:3)


    [2,  2.16637,  2.36843,  2.51049]

\>ut(2), ps(1)


    2.36842519671
    -0.0538512551465

Grafik masing-masing fungsi dan komposisi dua fungsi:


\>aspect(1.5); plot2d("p(x)",-2.5,2.5):


![images/TugasAplikom5Zidane25030630038-014.png](images/TugasAplikom5Zidane25030630038-014.png)

\>plot2d("r(x)",-2\*pi,2\*pi):


![images/TugasAplikom5Zidane25030630038-015.png](images/TugasAplikom5Zidane25030630038-015.png)

\>plot2d(["s(x)","t(x)"],-3,3,color=[blue,red]):


![images/TugasAplikom5Zidane25030630038-016.png](images/TugasAplikom5Zidane25030630038-016.png)

\>plot2d(["t(x)","u(x)","ut(x)"],-3,3,color=[blue,red,green]):


![images/TugasAplikom5Zidane25030630038-017.png](images/TugasAplikom5Zidane25030630038-017.png)

Grafik p memiliki satu maksimum lokal dan satu minimum lokal (kurva
pangkat tiga), r berperiode 2 pi, s berbentuk lonceng, dan t simetris
terhadap sumbu y (fungsi genap) dan mencapai minimum 0 di x=0. Kurva
hijau (ut) berada di atas kurva merah u, karena nilai t(x)&gt;=0.


Fungsi dua variabel. Dipilih f(x,y)=x^2+y^2-xy dan
g(x,y)=sin(x)cos(y). Komposisinya, misalnya f(g(x,y), y), juga dapat
dihitung.


\>function f2(x,y) := x^2+y^2-x\*y

\>function g2(x,y) := sin(x)\*cos(y)

\>f2(1,2), f2(0,0), f2(2,-1)


    3
    0
    7

\>g2(pi/2,0), g2(0,1), f2(g2(pi/2,0),g2(0,1))


    1
    0
    1

\>plot3d("x^2+y^2-x\*y",r=2):


![images/TugasAplikom5Zidane25030630038-018.png](images/TugasAplikom5Zidane25030630038-018.png)

\>plot3d("sin(x)\*cos(y)",r=pi):


![images/TugasAplikom5Zidane25030630038-019.png](images/TugasAplikom5Zidane25030630038-019.png)

Grafik f2 berupa permukaan seperti mangkuk (paraboloid eliptik) dengan
titik terendah di (0,0), sedangkan g2 berupa permukaan bergelombang
dengan nilai antara -1 dan 1.


## 2. Limit Fungsi

*** 2.1 Uraian Materi


Limit fungsi f di titik a adalah nilai yang didekati f(x) ketika x
mendekati a (tetapi x tidak sama dengan a). Secara formal (definisi
epsilon-delta), limit f(x) untuk x menuju a sama dengan L jika untuk
setiap epsilon&gt;0 ada delta&gt;0 sehingga |f(x)-L|&lt;epsilon bilamana
0&lt;|x-a|&lt;delta.


Limit kiri (x menuju a dari kiri, ditulis x menuju a-) dan limit kanan
(x menuju a+) dapat dihitung terpisah. Limit ada jika dan hanya jika
limit kiri dan limit kanan ada dan sama. Pada EMT/Maxima, limit kiri
dihitung dengan opsi minus dan limit kanan dengan opsi plus.


Sifat-sifat limit (jika limit f dan g ada): limit jumlah sama dengan
jumlah limit, limit hasil kali sama dengan hasil kali limit, limit
hasil bagi sama dengan hasil bagi limit (penyebut limitnya tidak nol),
dan limit pangkat/akar dapat dimasukkan ke dalam fungsi. Untuk bentuk
tak tentu 0/0 dilakukan penyederhanaan (faktorisasi, merasionalkan
akar) atau digunakan limit-limit khusus:


Limit di tak hingga menyatakan perilaku fungsi untuk x sangat besar
(asimtot datar), sedangkan limit tak hingga menyatakan nilai fungsi
yang membesar tanpa batas (asimtot tegak). Fungsi f kontinu di a jika
limit f(x) untuk x menuju a sama dengan f(a).


*** 2.2 Menghitung Limit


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


\>$showev('limit(sqrt(x^2-3\*x)/(x+1),x,inf))


$$\lim_{x\rightarrow \infty }{\frac{\sqrt{x^2-3\,x}}{x+1}}=1$$\>$limit((x^3-13\*x^2+51\*x-63)/(x^3-4\*x^2-3\*x+18),x,3)


$$-\frac{4}{5}$$maxima: 'limit((x^3-13*x^2+51*x-63)/(x^3-4*x^2-3*x+18),x,3)=limit((x^3-13*x^2+51*x-63)/(x^3-4*x^2-3*x+18),x,3)


Fungsi tersebut diskontinu di titik x=3. Berikut adalah grafik
fungsinya.


\>aspect(1.5); plot2d("(x^3-13\*x^2+51\*x-63)/(x^3-4\*x^2-3\*x+18)",0,4); plot2d(3,-4/5,\>points,style="ow",\>add):


![images/TugasAplikom5Zidane25030630038-022.png](images/TugasAplikom5Zidane25030630038-022.png)

\>$limit(2\*x\*sin(x)/(1-cos(x)),x,0)


$$4$$maxima: 'limit(2*x*sin(x)/(1-cos(x)),x,0)=limit(2*x*sin(x)/(1-cos(x)),x,0)


Fungsi tersebut diskontinu di titik x=0. Berikut adalah grafik
fungsinya.


\>plot2d("2\*x\*sin(x)/(1-cos(x))",-pi,pi); plot2d(0,4,\>points,style="ow",\>add):


![images/TugasAplikom5Zidane25030630038-024.png](images/TugasAplikom5Zidane25030630038-024.png)

\>$limit(cot(7\*h)/cot(5\*h),h,0)


$$\frac{5}{7}$$maxima: showev('limit(cot(7*h)/cot(5*h),h,0))


Fungsi tersebut juga diskontinu (karena tidak terdefinisi) di x=0.
Berikut adalah grafiknya.


\>plot2d("cot(7\*x)/cot(5\*x)",-0.001,0.001); plot2d(0,5/7,\>points,style="ow",\>add):


![images/TugasAplikom5Zidane25030630038-026.png](images/TugasAplikom5Zidane25030630038-026.png)

\>$showev('limit(((x/8)^(1/3)-1)/(x-8),x,8))


$$\lim_{x\rightarrow 8}{\frac{\frac{x^{\frac{1}{3}}}{2}-1}{x-8}}=
 \frac{1}{24}$$Tunjukkan limit tersebut dengan grafik, seperti contoh-contoh
sebelumnya.


\>plot2d("((x/8)^(1/3)-1)/(x-8)",4,12); plot2d(8,1/24,\>points,style="ow",\>add):


![images/TugasAplikom5Zidane25030630038-028.png](images/TugasAplikom5Zidane25030630038-028.png)

Titik putih menunjukkan nilai limit di x=8, yaitu 1/24. Fungsi tidak
terdefinisi di titik itu, tetapi grafik mendekati nilai tersebut dari
kedua sisi.


\>$showev('limit(1/(2\*x-1),x,0))


$$\lim_{x\rightarrow 0}{\frac{1}{2\,x-1}}=-1$$Tunjukkan limit tersebut dengan grafik, seperti contoh-contoh
sebelumnya.


\>plot2d("1/(2\*x-1)",-2,0.4); plot2d(0,-1,\>points,style="ow",\>add):


![images/TugasAplikom5Zidane25030630038-030.png](images/TugasAplikom5Zidane25030630038-030.png)

Titik putih menunjukkan nilai limit di x=0, yaitu -1. Fungsi tidak
terdefinisi di titik itu, tetapi grafik mendekati nilai tersebut dari
kedua sisi.


\>$showev('limit((x^2-3\*x-10)/(x-5),x,5))


$$\lim_{x\rightarrow 5}{\frac{x^2-3\,x-10}{x-5}}=7$$Tunjukkan limit tersebut dengan grafik, seperti contoh-contoh
sebelumnya.


\>plot2d("(x^2-3\*x-10)/(x-5)",0,10); plot2d(5,7,\>points,style="ow",\>add):


![images/TugasAplikom5Zidane25030630038-032.png](images/TugasAplikom5Zidane25030630038-032.png)

Titik putih menunjukkan nilai limit di x=5, yaitu 7. Fungsi tidak
terdefinisi di titik itu, tetapi grafik mendekati nilai tersebut dari
kedua sisi.


\>$showev('limit(sqrt(x^2+x)-x,x,inf))


$$\lim_{x\rightarrow \infty }{\sqrt{x^2+x}-x}=\frac{1}{2}$$Tunjukkan limit tersebut dengan grafik, seperti contoh-contoh
sebelumnya.


\>plot2d("sqrt(x^2+x)-x",1,50); plot2d("0\*x+0.5",1,50,\>add,color=red):


![images/TugasAplikom5Zidane25030630038-034.png](images/TugasAplikom5Zidane25030630038-034.png)

Grafik mendekati garis merah y=1/2 untuk x membesar, sesuai nilai
limitnya.


\>$showev('limit(abs(x-1)/(x-1),x,1,minus))


$$\lim_{x\uparrow 1}{\frac{\left| x-1\right| }{x-1}}=-1$$Hitung limit di atas untuk x menuju 1 dari kanan.


Tunjukkan limit tersebut dengan grafik, seperti contoh-contoh
sebelumnya.


\>$showev('limit(abs(x-1)/(x-1),x,1,plus))


$$\lim_{x\downarrow 1}{\frac{\left| x-1\right| }{x-1}}=1$$\>plot2d("abs(x-1)/(x-1)",0,2,-2,2); plot2d(1,-1,\>points,style="ow",\>add); plot2d(1,1,\>points,style="ow",\>add):


![images/TugasAplikom5Zidane25030630038-037.png](images/TugasAplikom5Zidane25030630038-037.png)

Untuk x&gt;1 nilai |x-1|/(x-1)=1, sedangkan untuk x&lt;1 nilainya -1. Limit
kiri (-1) tidak sama dengan limit kanan (1), sehingga limit dua sisi
di x=1 tidak ada.


\>$showev('limit(sin(x)/x,x,0))


$$\lim_{x\rightarrow 0}{\frac{\sin x}{x}}=1$$\>plot2d("sin(x)/x",-pi,pi); plot2d(0,1,\>points,style="ow",\>add):


![images/TugasAplikom5Zidane25030630038-039.png](images/TugasAplikom5Zidane25030630038-039.png)

\>$showev('limit(sin(x^3)/x,x,0))


$$\lim_{x\rightarrow 0}{\frac{\sin x^3}{x}}=0$$Tunjukkan limit tersebut dengan grafik, seperti contoh-contoh
sebelumnya.


\>plot2d("sin(x^3)/x",-2,2); plot2d(0,0,\>points,style="ow",\>add):


![images/TugasAplikom5Zidane25030630038-041.png](images/TugasAplikom5Zidane25030630038-041.png)

Titik putih menunjukkan nilai limit di x=0, yaitu 0. Fungsi tidak
terdefinisi di titik itu, tetapi grafik mendekati nilai tersebut dari
kedua sisi.


\>$showev('limit(log(x), x, minf))


$$\lim_{x\rightarrow  -\infty }{\log x}={\it infinity}$$\>$showev('limit((-2)^x,x, inf))


$$\lim_{x\rightarrow \infty }{\left(-2\right)^{x}}={\it infinity}$$\>$showev('limit(t-sqrt(2-t),t,2,minus))


$$\lim_{t\uparrow 2}{t-\sqrt{2-t}}=2$$\>$showev('limit(t-sqrt(2-t),t,2,plus))


$$\lim_{t\downarrow 2}{t-\sqrt{2-t}}=2$$\>$showev('limit(t-sqrt(2-t),t,5,plus)) // Perhatikan hasilnya


$$\lim_{t\downarrow 5}{t-\sqrt{2-t}}=5-\sqrt{3}\,i$$\>plot2d("x-sqrt(2-x)",0,2):


![images/TugasAplikom5Zidane25030630038-047.png](images/TugasAplikom5Zidane25030630038-047.png)

\>$showev('limit((x^2-9)/(2\*x^2-5\*x-3),x,3))


$$\lim_{x\rightarrow 3}{\frac{x^2-9}{2\,x^2-5\,x-3}}=\frac{6}{7}$$Tunjukkan limit tersebut dengan grafik, seperti contoh-contoh
sebelumnya.


\>plot2d("(x^2-9)/(2\*x^2-5\*x-3)",0,6); plot2d(3,6/7,\>points,style="ow",\>add):


![images/TugasAplikom5Zidane25030630038-049.png](images/TugasAplikom5Zidane25030630038-049.png)

Titik putih menunjukkan nilai limit di x=3, yaitu 6/7. Fungsi tidak
terdefinisi di titik itu, tetapi grafik mendekati nilai tersebut dari
kedua sisi.


\>$showev('limit((1-cos(x))/x,x,0))


$$\lim_{x\rightarrow 0}{\frac{1-\cos x}{x}}=0$$Tunjukkan limit tersebut dengan grafik, seperti contoh-contoh
sebelumnya.


\>plot2d("(1-cos(x))/x",-pi,pi); plot2d(0,0,\>points,style="ow",\>add):


![images/TugasAplikom5Zidane25030630038-051.png](images/TugasAplikom5Zidane25030630038-051.png)

Titik putih menunjukkan nilai limit di x=0, yaitu 0. Fungsi tidak
terdefinisi di titik itu, tetapi grafik mendekati nilai tersebut dari
kedua sisi.


\>$showev('limit((x^2+abs(x))/(x^2-abs(x)),x,0))


$$\lim_{x\rightarrow 0}{\frac{\left| x\right| +x^2}{x^2-\left| x
 \right| }}=-1$$Tunjukkan limit tersebut dengan grafik, seperti contoh-contoh
sebelumnya.


\>plot2d("(x^2+abs(x))/(x^2-abs(x))",-0.9,0.9); plot2d(0,-1,\>points,style="ow",\>add):


![images/TugasAplikom5Zidane25030630038-053.png](images/TugasAplikom5Zidane25030630038-053.png)

Titik putih menunjukkan nilai limit di x=0, yaitu -1. Fungsi tidak
terdefinisi di titik itu, tetapi grafik mendekati nilai tersebut dari
kedua sisi.


\>$showev('limit((1+1/x)^x,x,inf))


$$\lim_{x\rightarrow \infty }{\left(\frac{1}{x}+1\right)^{x}}=e$$\>plot2d("(1+1/x)^x",0,1000):


![images/TugasAplikom5Zidane25030630038-055.png](images/TugasAplikom5Zidane25030630038-055.png)

\>$showev('limit((1+k/x)^x,x,inf))


$$\lim_{x\rightarrow \infty }{\left(\frac{k}{x}+1\right)^{x}}=e^{k}$$\>$showev('limit((1+x)^(1/x),x,0))


$$\lim_{x\rightarrow 0}{\left(x+1\right)^{\frac{1}{x}}}=e$$Tunjukkan limit tersebut dengan grafik, seperti contoh-contoh
sebelumnya.


\>plot2d("(1+x)^(1/x)",-0.9,3); plot2d(0,E,\>points,style="ow",\>add):


![images/TugasAplikom5Zidane25030630038-058.png](images/TugasAplikom5Zidane25030630038-058.png)

Titik putih menunjukkan nilai limit di x=0, yaitu E. Fungsi tidak
terdefinisi di titik itu, tetapi grafik mendekati nilai tersebut dari
kedua sisi.


\>$showev('limit((x/(x+k))^x,x,inf))


$$\lim_{x\rightarrow \infty }{\left(\frac{x}{x+k}\right)^{x}}=e^ {- k
  }$$\>$showev('limit((E^x-E^2)/(x-2),x,2))


$$\lim_{x\rightarrow 2}{\frac{e^{x}-e^2}{x-2}}=e^2$$Tunjukkan limit tersebut dengan grafik, seperti contoh-contoh
sebelumnya.


\>plot2d("(E^x-E^2)/(x-2)",0,4); plot2d(2,E^2,\>points,style="ow",\>add):


![images/TugasAplikom5Zidane25030630038-061.png](images/TugasAplikom5Zidane25030630038-061.png)

Titik putih menunjukkan nilai limit di x=2, yaitu E^2. Fungsi tidak
terdefinisi di titik itu, tetapi grafik mendekati nilai tersebut dari
kedua sisi.


\>$showev('limit(sin(1/x),x,0))


$$\lim_{x\rightarrow 0}{\sin \left(\frac{1}{x}\right)}={\it ind}$$\>$showev('limit(sin(1/x),x,inf))


$$\lim_{x\rightarrow \infty }{\sin \left(\frac{1}{x}\right)}=0$$\>plot2d("sin(1/x)",-0.001,0.001):


![images/TugasAplikom5Zidane25030630038-064.png](images/TugasAplikom5Zidane25030630038-064.png)

*** 2.3 Latihan Limit


Bukalah buku Kalkulus. Cari dan pilih beberapa (paling sedikit 5
fungsi berbeda tipe/bentuk/jenis) fungsi dari buku tersebut, kemudian
definisikan di EMT pada baris-baris perintah berikut (jika perlu
tambahkan lagi). Untuk setiap fungsi, hitung nilai limit fungsi
tersebut di beberapa nilai dan di tak hingga. Gambar grafik fungsi
tersebut untuk mengkonfirmasi nilai-nilai limit tersebut.


Penyelesaian. Dipilih beberapa limit dengan bentuk berbeda dari buku
Kalkulus.


Soal 1:


\>$showev('limit((x^2-4)/(x-2),x,2))


$$\lim_{x\rightarrow 2}{\frac{x^2-4}{x-2}}=4$$\>function f(x) := (x^2-4)/(x-2)

\>f(2+[0.1,0.01,0.001])


    [4.1,  4.01,  4.001]

\>plot2d("(x^2-4)/(x-2)",0,4); plot2d(2,4,\>points,style="ow",\>add):


![images/TugasAplikom5Zidane25030630038-066.png](images/TugasAplikom5Zidane25030630038-066.png)

Penjelasan: bentuk langsung adalah 0/0. Setelah difaktorkan,
(x^2-4)/(x-2)=x+2 untuk x tidak sama dengan 2, sehingga limitnya 4.
Tabel nilai di dekat x=2 juga mendekati 4, dan grafiknya berupa garis
y=x+2 dengan satu titik bolong di (2,4).


Soal 2 (limit di tak hingga):


\>$showev('limit((3\*x^2+2\*x)/(x^2+1),x,inf))


$$\lim_{x\rightarrow \infty }{\frac{3\,x^2+2\,x}{x^2+1}}=3$$\>plot2d("(3\*x^2+2\*x)/(x^2+1)",0,50); plot2d("0\*x+3",0,50,\>add,color=red):


![images/TugasAplikom5Zidane25030630038-068.png](images/TugasAplikom5Zidane25030630038-068.png)

Penjelasan: pembilang dan penyebut dibagi x^2 sehingga limitnya 3/1=3.
Grafik mendekati garis y=3 (asimtot datar) untuk x membesar.


Soal 3 (limit trigonometri):


\>$showev('limit((1-cos(2\*x))/x^2,x,0))


$$\lim_{x\rightarrow 0}{\frac{1-\cos \left(2\,x\right)}{x^2}}=2$$\>plot2d("(1-cos(2\*x))/x^2",-3,3); plot2d(0,2,\>points,style="ow",\>add):


![images/TugasAplikom5Zidane25030630038-070.png](images/TugasAplikom5Zidane25030630038-070.png)

Penjelasan: karena 1-cos 2x = 2 sin^2 x, limitnya sama dengan 2 kali
(sin x/x)^2 yang menuju 2.


Soal 4 (merasionalkan akar):


\>$showev('limit((sqrt(x+9)-3)/x,x,0))


$$\lim_{x\rightarrow 0}{\frac{\sqrt{x+9}-3}{x}}=\frac{1}{6}$$\>function k(x) := (sqrt(x+9)-3)/x

\>k([0.1,0.01,0.001,-0.001])


    [0.166206,  0.16662,  0.166662,  0.166671]

Penjelasan: dengan mengalikan sekawan (sqrt(x+9)+3) diperoleh
x/(x(sqrt(x+9)+3)) = 1/(sqrt(x+9)+3), yang menuju 1/6=0.16667. Tabel
nilai mendekati 0.16667 dari kiri dan kanan.


Soal 5 (limit tak hingga dan limit sepihak):


\>$showev('limit(log(x)/x,x,inf))


$$\lim_{x\rightarrow \infty }{\frac{\log x}{x}}=0$$\>$showev('limit(1/x,x,0,plus))


$$\lim_{x\downarrow 0}{\frac{1}{x}}=\infty $$\>$showev('limit(1/x,x,0,minus))


$$\lim_{x\uparrow 0}{\frac{1}{x}}= -\infty $$\>$showev('limit(1/x,x,0))


$$\lim_{x\rightarrow 0}{\frac{1}{x}}={\it infinity}$$Penjelasan: fungsi logaritma tumbuh jauh lebih lambat daripada x,
sehingga ln x/x menuju 0. Untuk 1/x, limit kanan adalah tak hingga
positif dan limit kiri tak hingga negatif; karena berbeda, limit dua
sisi di 0 tidak ada (Maxima menampilkan "und").


Soal 6 (teorema apit):


\>$showev('limit(x\*sin(1/x),x,0))


$$\lim_{x\rightarrow 0}{\sin \left(\frac{1}{x}\right)\,x}=0$$\>plot2d("x\*sin(1/x)",-0.3,0.3,n=2000); plot2d(["x","-x"],-0.3,0.3,color=red,\>add):


![images/TugasAplikom5Zidane25030630038-077.png](images/TugasAplikom5Zidane25030630038-077.png)

Penjelasan: karena -|x| &lt;= x sin(1/x) &lt;= |x| dan keduanya menuju 0,
maka menurut teorema apit limitnya 0. Pada grafik, kurva berosilasi di
antara dua garis merah y=x dan y=-x.


## 3. Turunan Fungsi

*** 3.1 Uraian Materi


Turunan fungsi f di titik x didefinisikan sebagai limit hasil bagi
selisih. Secara geometris f'(x) adalah kemiringan garis singgung kurva
y=f(x) di titik (x,f(x)), dan secara fisis menyatakan laju perubahan
sesaat.


Aturan-aturan dasar turunan:


Aplikasi turunan: persamaan garis singgung y-f(a)=f'(a)(x-a),
menentukan fungsi naik/turun (f'&gt;0 naik, f'&lt;0 turun), titik kritis
(f'(x)=0), nilai ekstrem lokal (uji turunan pertama atau kedua),
kecekungan (f''&gt;0 cekung ke atas), dan masalah optimasi.


*** 3.2 Menentukan Turunan Fungsi


Definisi turunan:


Berikut adalah contoh-contoh menentukan turunan fungsi dengan
menggunakan definisi turunan (limit).


\>$showev('limit(((x+h)^2-x^2)/h,h,0)) // turunan x^2


$$\lim_{h\rightarrow 0}{\frac{\left(x+h\right)^2-x^2}{h}}=2\,x$$\>p &= expand((x+h)^2-x^2)|simplify; $p //pembilang dijabarkan dan disederhanakan


$$2\,h\,x+h^2$$\>q &=ratsimp(p/h); $q // ekspresi yang akan dihitung limitnya disederhanakan


$$2\,x+h$$\>$limit(q,h,0) // nilai limit sebagai turunan


$$2\,x$$\>$showev('limit(((x+h)^n-x^n)/h,h,0)) // turunan x^n


$$\lim_{h\rightarrow 0}{\frac{\left(x+h\right)^{n}-x^{n}}{h}}=n\,x^{n
 -1}$$Mengapa hasilnya seperti itu? Tuliskan atau tunjukkan bahwa hasil
limit tersebut benar, sehingga benar turunan fungsinya benar.  Tulis
penjelasan Anda di komentar ini.


Sebagai petunjuk, ekspansikan (x+h)^n dengan menggunakan teorema
binomial.


Penjelasan: menurut teorema binomial, (x+h)^n = x^n + n x^(n-1) h +
C(n,2) x^(n-2) h^2 + ... + h^n. Dikurangi x^n dan dibagi h, diperoleh
n x^(n-1) + C(n,2) x^(n-2) h + ... + h^(n-1). Untuk h menuju 0, semua
suku yang memuat h hilang sehingga tersisa n x^(n-1). Ini adalah
turunan x^n.


\>$showev('limit((sin(x+h)-sin(x))/h,h,0)) // turunan sin(x)


$$\lim_{h\rightarrow 0}{\frac{\sin \left(x+h\right)-\sin x}{h}}=\cos 
 x$$Mengapa hasilnya seperti itu? Tuliskan atau tunjukkan bahwa hasil
limit tersebut


benar, sehingga benar turunan fungsinya benar.  Tulis penjelasan Anda
di komentar ini.


Sebagai petunjuk, ekspansikan sin(x+h) dengan menggunakan rumus jumlah
dua sudut.


Penjelasan: dengan rumus jumlah dua sudut, sin(x+h)=sin x cos h + cos
x sin h. Maka hasil baginya adalah sin x (cos h - 1)/h + cos x (sin
h)/h. Karena limit (cos h - 1)/h = 0 dan limit (sin h)/h = 1 untuk h
menuju 0, hasilnya cos x.


\>$showev('limit((log(x+h)-log(x))/h,h,0)) // turunan log(x)


$$\lim_{h\rightarrow 0}{\frac{\log \left(x+h\right)-\log x}{h}}=
 \frac{1}{x}$$Mengapa hasilnya seperti itu? Tuliskan atau tunjukkan bahwa hasil
limit tersebut


benar, sehingga benar turunan fungsinya benar.  Tulis penjelasan Anda
di komentar ini.


Sebagai petunjuk, gunakan sifat-sifat logaritma dan hasil limit pada
bagian sebelumnya di atas.


Penjelasan: dengan sifat logaritma, (ln(x+h)-ln x)/h = (1/h) ln(1+h/x)
= (1/x) ln[(1+h/x)^(x/h)]. Karena limit (1+u)^(1/u) = e untuk u menuju
0, dengan u=h/x diperoleh (1/x) ln e = 1/x.


\>$showev('limit((1/(x+h)-1/x)/h,h,0)) // turunan 1/x


$$\lim_{h\rightarrow 0}{\frac{\frac{1}{x+h}-\frac{1}{x}}{h}}=-\frac{1
 }{x^2}$$\>$showev('limit((E^(x+h)-E^x)/h,h,0)) // turunan f(x)=e^x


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
    $showev('limit((E^(x+h)-E^x)/h,h,0)) // turunan f(x)=e^x ...
                                         ^

Hasil: Maxima menanyakan apakah x bilangan bulat dan perhitungan limit
gagal, sehingga tidak ada hasil yang ditampilkan. Maxima bermasalah
dengan limit:


Oleh karena itu diperlukan trik khusus agar hasilnya benar.


\>$showev('limit((E^h-1)/h,h,0))


$$\lim_{h\rightarrow 0}{\frac{e^{h}-1}{h}}=1$$\>$showev('factor(E^(x+h)-E^x))


$${\it factor}\left(e^{x+h}-e^{x}\right)=\left(e^{h}-1\right)\,e^{x}$$\>$showev('limit(factor((E^(x+h)-E^x)/h),h,0)) // turunan f(x)=e^x


$$\left(\lim_{h\rightarrow 0}{\frac{e^{h}-1}{h}}\right)\,e^{x}=e^{x}$$\>function f(x) &= x^x


    
                                       x
                                      x
    

\>$showev('limit(f(x),x,0))


$$\lim_{x\rightarrow 0}{x^{x}}=1$$Silakan Anda gambar kurva


\>plot2d("x^x",0,3):


![images/TugasAplikom5Zidane25030630038-090.png](images/TugasAplikom5Zidane25030630038-090.png)

Kurva y=x^x (x&gt;0) turun dari 1 (limit di x=0) sampai minimum di x=1/e
(nilainya sekitar 0.692), kemudian naik dengan cepat.


\>$showev('limit((f(x+h)-f(x))/h,h,0)) // turunan f(x)=x^x


$$\lim_{h\rightarrow 0}{\frac{\left(x+h\right)^{x+h}-x^{x}}{h}}=
 {\it infinity}$$Di sini Maxima juga bermasalah terkait limit:


Dalam hal ini diperlukan asumsi nilai x.


\>&assume(x\>0); $showev('limit((f(x+h)-f(x))/h,h,0)) // turunan f(x)=x^x


$$\lim_{h\rightarrow 0}{\frac{\left(x+h\right)^{x+h}-x^{x}}{h}}=x^{x}
 \,\left(\log x+1\right)$$Mengapa hasilnya seperti itu? Tuliskan atau tunjukkan bahwa hasil
limit tersebut benar, sehingga benar turunan fungsinya benar. Tulis
penjelasan Anda di komentar ini.


Penjelasan: untuk x&gt;0, x^x = e^(x ln x). Dengan aturan rantai dan
aturan hasil kali, turunannya adalah e^(x ln x) kali (ln x + x/x) =
x^x (ln x + 1). Asumsi x&gt;0 diperlukan karena ln x hanya terdefinisi
untuk x&gt;0; tanpa asumsi, Maxima tidak dapat menentukan hasil limitnya.


\>&forget(x\>0) // jangan lupa, lupakan asumsi untuk kembali ke semula


    
                                   [x &gt; 0]
    

\>&forget(x<0)


    
                                   [x &lt; 0]
    

\>&facts()


    
                                      []
    

\>$showev('limit((asin(x+h)-asin(x))/h,h,0)) // turunan arcsin(x)


$$\lim_{h\rightarrow 0}{\frac{\arcsin \left(x+h\right)-\arcsin x}{h}}=
 \frac{1}{\sqrt{1-x^2}}$$Mengapa hasilnya seperti itu? Tuliskan atau tunjukkan bahwa hasil
limit tersebut benar, sehingga benar turunan fungsinya benar. Tulis
penjelasan Anda di komentar ini.


Penjelasan: misalkan y=arcsin x, sehingga sin y = x dengan y di
[-pi/2, pi/2]. Diturunkan secara implisit terhadap x: cos y y' = 1,
jadi y' = 1/cos y. Pada selang tersebut cos y &gt;= 0, sehingga cos y =
sqrt(1-sin^2 y) = sqrt(1-x^2). Jadi turunannya 1/sqrt(1-x^2).


\>$showev('limit((tan(x+h)-tan(x))/h,h,0)) // turunan tan(x)


$$\lim_{h\rightarrow 0}{\frac{\tan \left(x+h\right)-\tan x}{h}}=
 \frac{1}{\cos ^2x}$$Mengapa hasilnya seperti itu? Tuliskan atau tunjukkan bahwa hasil
limit tersebut benar, sehingga benar turunan fungsinya benar. Tulis
penjelasan Anda di komentar ini.


Penjelasan: tan x = sin x/cos x. Dengan aturan hasil bagi, turunannya
(cos x cos x + sin x sin x)/cos^2 x = 1/cos^2 x = sec^2 x, karena
sin^2 x + cos^2 x = 1.


\>function f(x) &= sinh(x) // definisikan f(x)=sinh(x)


    
                                   sinh(x)
    

\>function df(x) &= limit((f(x+h)-f(x))/h,h,0); $df(x) // df(x) = f'(x)


$$\frac{e^ {- x }\,\left(e^{2\,x}+1\right)}{2}$$Hasilnya adalah cosh(x), karena


\>plot2d(["f(x)","df(x)"],-pi,pi,color=[blue,red]):


![images/TugasAplikom5Zidane25030630038-096.png](images/TugasAplikom5Zidane25030630038-096.png)

\>function f(x) &= sin(3\*x^5+7)^2


    
                                   2    5
                                sin (3 x  + 7)
    

\>diff(f,3), diffc(f,3)


    1198.32948904
    1198.72863721

Apakah perbedaan diff dan diffc? Jawaban: diff menghitung turunan
secara numerik dengan rumus beda hingga (selisih nilai fungsi pada
titik-titik yang sangat berdekatan), sehingga hasilnya hanya hampiran
dan dapat kurang akurat untuk fungsi yang berosilasi cepat seperti di
atas (1198.329). diffc menghitung turunan dengan metode langkah
kompleks yang lebih teliti, sehingga hasilnya (1198.72863721) sama
dengan nilai eksak yang dihitung secara simbolik di bawah ini
(1198.728637211748).


\>$showev('diff(f(x),x))


$$\frac{d}{d\,x}\,\sin ^2\left(3\,x^5+7\right)=30\,x^4\,\cos \left(3
 \,x^5+7\right)\,\sin \left(3\,x^5+7\right)$$\>$% with x=3


$${\it \%at}\left(\frac{d}{d\,x}\,\sin ^2\left(3\,x^5+7\right) , x=3
 \right)=2430\,\cos 736\,\sin 736$$\>$float(%)


$${\it \%at}\left(\frac{d^{1.0}}{d\,x^{1.0}}\,\sin ^2\left(3.0\,x^5+
 7.0\right) , x=3.0\right)=1198.728637211748$$\>plot2d(f,0,3.1):


![images/TugasAplikom5Zidane25030630038-100.png](images/TugasAplikom5Zidane25030630038-100.png)

\>function f(x) &=5\*cos(2\*x)-2\*x\*sin(2\*x) // mendifinisikan fungsi f


    
                          5 cos(2 x) - 2 x sin(2 x)
    

\>function df(x) &=diff(f(x),x) // fd(x) = f'(x)


    
                         - 12 sin(2 x) - 4 x cos(2 x)
    

\>$'f(1)=f(1), $float(f(1)), $'f(2)=f(2), $float(f(2)) // nilai f(1) dan f(2)


$$f\left(1\right)=5\,\cos 2-2\,\sin 2$$$$-3.899329036387075$$$$f\left(2\right)=5\,\cos 4-4\,\sin 4$$$$-0.2410081230863468$$\>xp=solve("df(x)",1,2,0) // solusi f'(x)=0 pada interval [1, 2]


    1.35822987384

\>df(xp), f(xp) // cek bahwa f'(xp)=0 dan nilai ekstrim di titik tersebut


    0
    -5.67530133759

\>plot2d(["f(x)","df(x)"],0,2\*pi,color=[blue,red]): //grafik fungsi dan turunannya


![images/TugasAplikom5Zidane25030630038-105.png](images/TugasAplikom5Zidane25030630038-105.png)

Perhatikan titik-titik "puncak" grafik y=f(x) dan nilai turunan pada
saat grafik fungsinya mencapai titik "puncak" tersebut. *** 3.3
Latihan Turunan Fungsi


Bukalah buku Kalkulus. Cari dan pilih beberapa (paling sedikit 5
fungsi berbeda tipe/bentuk/jenis) fungsi dari buku tersebut, kemudian
definisikan di EMT pada baris-baris perintah berikut (jika perlu
tambahkan lagi). Untuk setiap fungsi, tentukan turunannya dengan
menggunakan definisi turunan (limit), menggunakan perintah diff, dan
secara manual (langkah demi langkah yang dihitung dengan Maxima)
seperti contoh-contoh di atas. Gambar grafik fungsi asli dan fungsi
turunannya pada sumbu koordinat yang sama.


Penyelesaian. Dipilih 6 fungsi dengan bentuk berbeda. Untuk setiap
fungsi ditentukan turunannya dengan definisi (limit), dengan perintah
diff, dan secara manual langkah demi langkah.


Soal 1 (polinomial):


\>function f(x) &= x^4-3\*x^2+2\*x


    
                                4      2
                               x  - 3 x  + 2 x
    

\>$showev('limit((f(x+h)-f(x))/h,h,0))


$$\lim_{h\rightarrow 0}{\frac{\left(x+h\right)^4-3\,\left(x+h\right)^
 2-x^4+3\,x^2+2\,\left(x+h\right)-2\,x}{h}}=4\,x^3-6\,x+2$$\>function df(x) &= diff(f(x),x); $df(x)


$$4\,x^3-6\,x+2$$\>plot2d(["f(x)","df(x)"],-2,2,color=[blue,red]):


![images/TugasAplikom5Zidane25030630038-108.png](images/TugasAplikom5Zidane25030630038-108.png)

Penjelasan: dari definisi limit diperoleh hasil yang sama dengan
perintah diff, yaitu 4x^3-6x+2 (aturan pangkat: turunan setiap suku).
Pada grafik, titik-titik puncak kurva biru (f) berada tepat di mana
kurva merah (f') memotong sumbu x, yaitu di titik kritis f'(x)=0.


Soal 2 (hasil bagi):


\>function f(x) &= (x^2+1)/(x-1); $f(x)


$$\frac{x^2+1}{x-1}$$\>function df(x) &= diff(f(x),x); $factor(df(x))


$$\frac{x^2-2\,x-1}{\left(x-1\right)^2}$$\>plot2d(["f(x)","df(x)"],-3,5,-15,15,color=[blue,red]):


![images/TugasAplikom5Zidane25030630038-111.png](images/TugasAplikom5Zidane25030630038-111.png)

Penjelasan: dengan aturan hasil bagi, f'=(2x(x-1)-(x^2+1))/(x-1)^2 =
(x^2-2x-1)/(x-1)^2. Fungsi ini memiliki asimtot tegak di x=1, dan
titik kritis di x=1+sqrt(2) dan x=1-sqrt(2).


Soal 3 (hasil kali, langkah manual):


\>function f(x) &= exp(x)\*sin(x)


    
                                   x
                                  E  sin(x)
    

\>a &= diff(exp(x),x)\*sin(x); b &= exp(x)\*diff(sin(x),x); $a+b, $factor(a+b)


$$e^{x}\,\sin x+e^{x}\,\cos x$$$$e^{x}\,\left(\sin x+\cos x\right)$$\>function df(x) &= diff(f(x),x); $df(x)


$$e^{x}\,\sin x+e^{x}\,\cos x$$Penjelasan: aturan hasil kali (fg)'=f'g+fg' dengan f=e^x dan g=sin x
memberikan e^x sin x + e^x cos x. Langkah manual (variabel a dan b di
atas) dan hasil perintah diff sama.


Soal 4 (aturan rantai):


\>function f(x) &= log(x^2+1)


    
                                      2
                                 log(x  + 1)
    

\>&diff(f(x),x)


    
                                     2 x
                                    ------
                                     2
                                    x  + 1
    

\>$showev('limit((f(x+h)-f(x))/h,h,0))


$$\lim_{h\rightarrow 0}{\frac{\log \left(\left(x+h\right)^2+1\right)-
 \log \left(x^2+1\right)}{h}}=\frac{2\,x}{x^2+1}$$Penjelasan: dengan aturan rantai, turunan ln(u) adalah u'/u dengan
u=x^2+1, sehingga hasilnya 2x/(x^2+1).


Soal 5 (akar):


\>function f(x) &= sqrt(1+x^2)


    
                                       2
                                 sqrt(x  + 1)
    

\>function df(x) &= diff(f(x),x); $df(x)


$$\frac{x}{\sqrt{x^2+1}}$$Penjelasan: aturan rantai pada akar memberikan (1/(2 sqrt(1+x^2)))
kali 2x. Nilai turunan selalu bernilai antara -1 dan 1, sehingga kurva
f mulus dan cenderung berbentuk garis miring untuk |x| besar.


Soal 6 (hasil kali, eksponensial) dan nilai ekstremnya:


\>function f(x) &= x\*exp(-x)


    
                                       - x
                                    x E
    

\>function df(x) &= diff(f(x),x); $factor(df(x))


$$\left(1-x\right)\,e^ {- x }$$\>$solve(df(x)=0,x)


$$\left[ x=1 \right] $$\>function d2f(x) &= diff(f(x),x,2); $d2f(1), $f(1)


$$-e^ {- 1 }$$$$e^ {- 1 }$$\>xp=solve("df(x)",0.5), f(xp)


    1
    0.367879441171

\>plot2d(["f(x)","df(x)"],0,5,color=[blue,red]):


![images/TugasAplikom5Zidane25030630038-121.png](images/TugasAplikom5Zidane25030630038-121.png)

Penjelasan: f'(x)=0 hanya di x=1. Karena f''(1)&lt;0, titik tersebut
adalah maksimum lokal dengan nilai f(1)=1/e=0.3679. Pada grafik, kurva
biru mencapai puncak di x=1 saat kurva merah memotong sumbu x dari
positif ke negatif.


## 4. Integral Tak Tentu

*** 4.1 Uraian Materi


Fungsi F disebut antiturunan (antiderivatif) dari f jika F'(x)=f(x).
Himpunan semua antiturunan f disebut integral tak tentu f, ditulis
dengan tanda integral. Karena turunan konstanta adalah nol,
antiturunan suatu fungsi tidak tunggal: jika F antiturunan f maka
F(x)+C juga, untuk sebarang konstanta C. Kurva-kurva y=F(x)+C adalah
kurva-kurva yang sejajar (hasil pergeseran vertikal).


Sifat-sifat dan rumus-rumus dasar integral tak tentu:


Teknik integrasi: (1) substitusi, yaitu mengubah variabel u=g(x)
sehingga integral f(g(x))g'(x)dx menjadi integral f(u)du; (2) integral
parsial, yaitu integral u dv = uv - integral v du; (3) pecahan parsial
untuk fungsi rasional; (4) substitusi trigonometri untuk bentuk akar.
Pada EMT semuanya dilakukan oleh Maxima dengan perintah integrate.
Perhatikan bahwa Maxima tidak menuliskan konstanta C, dan menuliskan
log(x) untuk ln|x|.


*** 4.2 Menghitung Integral Tak Tentu


EMT dapat digunakan untuk menghitung integral, baik integral tak tentu
maupun integral tentu. Untuk integral tak tentu (simbolik) sudah tentu
EMT menggunakan Maxima, sedangkan untuk perhitungan integral tentu EMT
sudah menyediakan beberapa fungsi yang mengimplementasikan algoritma
kuadratur (perhitungan integral tentu menggunakan metode numerik).


Pada notebook ini akan ditunjukkan perhitungan integral tentu dengan
menggunakan Teorema Dasar Kalkulus:


Fungsi untuk menentukan integral adalah integrate. Fungsi ini dapat
digunakan untuk menentukan, baik integral tentu maupun tak tentu (jika
fungsinya memiliki antiderivatif). Untuk perhitungan integral tentu
fungsi integrate menggunakan metode numerik (kecuali fungsinya tidak
integrabel, kita tidak akan menggunakan metode ini).


\>$showev('integrate(x^n,x))


    Answering "Is n equal to -1?" with "no"

$$\int {x^{n}}{\;dx}=\frac{x^{n+1}}{n+1}$$Catatan: Maxima menanyakan apakah n = -1, dan dijawab "tidak" secara
otomatis oleh EMT (rumus berlaku untuk n tidak sama dengan -1).


\>$showev('integrate(1/(1+x),x))


$$\int {\frac{1}{x+1}}{\;dx}=\log \left(x+1\right)$$\>$showev('integrate(1/(1+x^2),x))


$$\int {\frac{1}{x^2+1}}{\;dx}=\arctan x$$\>$showev('integrate(1/sqrt(1-x^2),x))


$$\int {\frac{1}{\sqrt{1-x^2}}}{\;dx}=\arcsin x$$*** 4.3 Contoh Soal dari Buku Kalkulus


Berikut contoh-contoh soal integral tak tentu yang bertipe sama dengan
soal-soal pada buku Kalkulus (misalnya buku Purcell dan buku Stewart).
Setiap soal ditulis dalam format LaTeX, diselesaikan dengan EMT,
kemudian hasilnya dijelaskan. Untuk memeriksa hasil, antiturunan F
diturunkan kembali dan harus kembali ke fungsi semula.


Soal 1 (polinomial):


\>$showev('integrate(3\*x^2-2\*x+5,x))


$$\int {3\,x^2-2\,x+5}{\;dx}=x^3-x^2+5\,x$$Penjelasan: setiap suku diintegralkan dengan rumus pangkat. Hasil EMT
tidak memuat konstanta C, jadi hasil lengkapnya adalah x^3-x^2+5x+C.


\>plot2d(["x^3-x^2+5\*x-4","x^3-x^2+5\*x","x^3-x^2+5\*x+4"],-2,2,color=[red,blue,green]):


![images/TugasAplikom5Zidane25030630038-127.png](images/TugasAplikom5Zidane25030630038-127.png)

Ketiga kurva di atas adalah antiturunan dengan C=-4, 0, 4.
Kurva-kurvanya identik bentuknya dan hanya bergeser vertikal, dan di
setiap x kemiringannya sama, yaitu 3x^2-2x+5.


\>function f(x) &= 3\*x^2-2\*x+5; function F(x) &= integrate(f(x),x); F(1)-F(0), integrate("3\*x^2-2\*x+5",0,1)


    5
    5

\>plot2d(["f(x)","F(x)"],-2,2,color=[red,blue]):


![images/TugasAplikom5Zidane25030630038-128.png](images/TugasAplikom5Zidane25030630038-128.png)

Nilai F(1)-F(0) sama dengan integral tentu dari 0 sampai 1, yaitu 5,
sesuai Teorema Dasar Kalkulus. Pada grafik, kurva merah f adalah
kemiringan kurva biru F.


Soal 2 (substitusi):


\>$showev('integrate(2\*x\*(x^2+1)^5,x))


$$2\,\int {x\,\left(x^2+1\right)^5}{\;dx}=\frac{\left(x^2+1\right)^6
 }{6}$$Penjelasan: dengan substitusi u=x^2+1, du=2x dx, integralnya menjadi
integral u^5 du = u^6/6. Maxima menampilkan hasil dalam bentuk yang
sudah dijabarkan, yang sama dengan ini sampai pada suatu konstanta.


Soal 3 (integral parsial):


\>F &= integrate(x\*exp(x),x); $F, $ratsimp(diff(F,x))


$$\left(x-1\right)\,e^{x}$$$$x\,e^{x}$$Penjelasan: dengan u=x dan dv=e^x dx diperoleh x e^x - integral e^x dx
= (x-1)e^x. Hasil turunannya x e^x kembali ke fungsi semula, sehingga
hasil integralnya benar.


Soal 4 (integral parsial dua kali):


\>$showev('integrate(exp(x)\*sin(x),x))


$$\int {e^{x}\,\sin x}{\;dx}=\frac{e^{x}\,\left(\sin x-\cos x\right)
 }{2}$$Penjelasan: integral parsial dilakukan dua kali sehingga integral
semula muncul kembali di ruas kanan; persamaannya diselesaikan untuk
integral tersebut dan menghasilkan e^x (sin x - cos x)/2.


Soal 5 (pecahan parsial):


\>$showev('integrate(1/(x^2-1),x))


$$\int {\frac{1}{x^2-1}}{\;dx}=\frac{\log \left(x-1\right)}{2}-\frac{
 \log \left(x+1\right)}{2}$$Penjelasan: 1/(x^2-1) = (1/2)(1/(x-1) - 1/(x+1)), kemudian setiap suku
diintegralkan. Maxima menuliskan log(x-1) tanpa tanda mutlak.


Soal 6 (substitusi trigonometri):


\>$showev('integrate(sqrt(1-x^2),x))


$$\int {\sqrt{1-x^2}}{\;dx}=\frac{\arcsin x}{2}+\frac{x\,\sqrt{1-x^2}
 }{2}$$Penjelasan: dengan substitusi x = sin t diperoleh integral cos^2 t dt
= (t+sin t cos t)/2, yang jika dikembalikan ke x menghasilkan rumus di
atas. Hasil ini adalah luas daerah setengah lingkaran satuan (untuk
integral tentu dari -1 sampai 1 nilainya pi/2).


Soal 7 (logaritma):


\>$showev('integrate(log(x),x))


$$\int {\log x}{\;dx}=x\,\log x-x$$Penjelasan: integral parsial dengan u=ln x dan dv=dx menghasilkan x ln
x - integral dx = x ln x - x.


*** 4.4 Latihan Integral Tak Tentu


Latihan: pilih sedikitnya 5 fungsi berbeda jenis dari buku Kalkulus,
tentukan antiturunannya, periksa dengan menurunkan hasilnya, dan
gambar kurva fungsi beserta antiturunannya. Berikut penyelesaiannya
untuk 5 fungsi.


\>function a(x) &= sin(x)\*cos(x); $integrate(a(x),x)


$$-\frac{\cos ^2x}{2}$$\>function b(x) &= x/(x^2+1); $integrate(b(x),x)


$$\frac{\log \left(x^2+1\right)}{2}$$\>function c(x) &= 1/sqrt(x)+x^(3/2); $integrate(c(x),x)


$$\frac{2\,x^{\frac{5}{2}}}{5}+2\,\sqrt{x}$$\>function d(x) &= tan(x); $integrate(d(x),x)


$$\log \sec x$$\>function e(x) &= x^2\*exp(-x); $integrate(e(x),x)


$$\left(-x^2-2\,x-2\right)\,e^ {- x }$$\>&ratsimp(diff(integrate(e(x),x),x))


    
                                    2  - x
                                   x  E
    

\>plot2d(["a(x)","sin(x)^2/2"],0,2\*pi,color=[red,blue]):


![images/TugasAplikom5Zidane25030630038-141.png](images/TugasAplikom5Zidane25030630038-141.png)

Penjelasan: setiap hasil diperiksa dengan menurunkan kembali antiturunannya (contoh terakhir menghasilkan x^2 e^{-x}).
Pada grafik, kurva merah a(x)=sin x cos x bernilai nol tepat di titik puncak dan lembah kurva biru sin^2(x)/2, karena
a adalah kemiringan kurva biru.


## 5. Integral Tentu dan Aplikasinya

*** 5.1 Uraian Materi


Integral tentu f pada selang [a,b] didefinisikan sebagai limit jumlah Riemann: selang [a,b] dibagi menjadi n bagian
dengan lebar dx=(b-a)/n, kemudian dijumlahkan luas persegi panjang dengan tinggi f pada titik-titik sampel. Integral
tentu menyatakan luas daerah bertanda di antara kurva dan sumbu x.


Sifat-sifat integral tentu: bersifat linear, aditif terhadap selang, nilainya berganti tanda jika batas ditukar, dan
nilainya nol jika batas atas sama dengan batas bawah. Teorema Dasar Kalkulus menghubungkan integral dengan turunan:


Aplikasi integral tentu: luas daerah di antara dua kurva, volume benda putar (metode cakram), panjang kurva, kerja,
massa, dan pusat massa:


*** 5.2 Menghitung Integral Tentu


\>$showev('integrate(sin(x),x,0,pi))


$$\int_{0}^{\pi}{\sin x\;dx}=2$$\>plot2d("sin(x)",0,2\*pi):


![images/TugasAplikom5Zidane25030630038-143.png](images/TugasAplikom5Zidane25030630038-143.png)

\>$showev('integrate(sin(x),x,a,b))


$$\int_{e^{x}\,\sin x}^{e^{x}\,\cos x}{\sin x\;dx}=\cos \left(e^{x}\,
 \sin x\right)-\cos \left(e^{x}\,\cos x\right)$$\>$showev('integrate(x^n,x,a,b))


    Answering "Is n positive, negative or zero?" with "positive"

$$\int_{e^{x}\,\sin x}^{e^{x}\,\cos x}{x^{n}\;dx}=\frac{e^{n\,x+x}\,
 \left(\cos x\right)^{n+1}}{n+1}-\frac{e^{n\,x+x}\,\left(\sin x
 \right)^{n+1}}{n+1}$$Catatan: Maxima menanyakan tanda n, dan dijawab "positif" secara otomatis oleh EMT.


\>$showev('integrate(x^2\*sqrt(2\*x+1),x))


$$\int {x^2\,\sqrt{2\,x+1}}{\;dx}=\frac{\left(2\,x+1\right)^{\frac{7
 }{2}}}{28}-\frac{\left(2\,x+1\right)^{\frac{5}{2}}}{10}+\frac{\left(
 2\,x+1\right)^{\frac{3}{2}}}{12}$$\>$showev('integrate(x^2\*sqrt(2\*x+1),x,0,2))


$$\int_{0}^{2}{x^2\,\sqrt{2\,x+1}\;dx}=\frac{2\,5^{\frac{5}{2}}}{21}-
 \frac{2}{105}$$\>$ratsimp(%)


$$\int_{0}^{2}{x^2\,\sqrt{2\,x+1}\;dx}=\frac{2\,5^{\frac{7}{2}}-2}{
 105}$$\>$showev('integrate((sin(sqrt(x)+a)\*E^sqrt(x))/sqrt(x),x,0,pi^2))


$$\int_{0}^{\pi^2}{\frac{e^{\sqrt{x}}\,\sin \left(e^{x}\,\sin x+
 \sqrt{x}\right)}{\sqrt{x}}\;dx}=\int_{0}^{\pi^2}{\frac{e^{\sqrt{x}}
 \,\sin \left(e^{x}\,\sin x+\sqrt{x}\right)}{\sqrt{x}}\;dx}$$\>$factor(%)


$$\int_{0}^{\pi^2}{\frac{e^{\sqrt{x}}\,\sin \left(e^{x}\,\sin x+
 \sqrt{x}\right)}{\sqrt{x}}\;dx}=\int_{0}^{\pi^2}{\frac{e^{\sqrt{x}}
 \,\sin \left(e^{x}\,\sin x+\sqrt{x}\right)}{\sqrt{x}}\;dx}$$\>function map f(x) &= E^(-x^2)


    
                                        2
                                     - x
                                    E
    

\>$showev('integrate(f(x),x))


$$\int {e^ {- x^2 }}{\;dx}=\frac{\sqrt{\pi}\,\mathrm{erf}\left(x
 \right)}{2}$$Fungsi f tidak memiliki antiturunan, integralnya masih memuat integral lain.


Kita tidak dapat menggunakan teorema Dasar kalkulus untuk menghitung integral tentu fungsi tersebut jika semua batasnya berhingga.
Dalam hal ini dapat digunakan metode numerik (rumus kuadratur).


Misalkan kita akan menghitung:


maxima: 'integrate(f(x),x,0,pi)


\>x=0:0.1:pi-0.1; plot2d(x,f(x+0.1),\>bar); plot2d("f(x)",0,pi,\>add):


![images/TugasAplikom5Zidane25030630038-152.png](images/TugasAplikom5Zidane25030630038-152.png)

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


\>x=0:0.001:pi-0.001; 0.001\*sum(f(x+0.001))


    0.885719054393

Dengan lebar subinterval 0.001 diperoleh 0.88572, lebih mendekati nilai sebenarnya (sqrt(pi)/2 dikalikan erf(pi) =
0.88622) dibandingkan hasil 0.83622 untuk lebar 0.1. Semakin kecil lebar subinterval, jumlah luas persegi panjang
semakin mendekati nilai integralnya.


Meskipun Maxima tidak dapat menghitung integral tentu fungsi tersebut untuk
batas-batas yang berhingga, namun integral tersebut dapat dihitung secara eksak jika
batas-batasnya tak hingga. Ini adalah salah satu keajaiban di dalam matematika, yang
terbatas tidak dapat dihitung secara eksak, namun yang tak hingga malah dapat
dihitung secara eksak.


\>$showev('integrate(f(x),x,0,inf))


$$\int_{0}^{\infty }{e^ {- x^2 }\;dx}=\frac{\sqrt{\pi}}{2}$$Tunjukkan kebenaran hasil di atas!
Jawaban: misalkan I adalah nilai integralnya. Maka I^2 = integral dari 0 sampai tak hingga e^{-x^2} dx dikalikan
integral e^{-y^2} dy, yaitu integral ganda e^{-(x^2+y^2)} pada kuadran pertama. Dengan koordinat kutub (x^2+y^2=r^2,
dx dy = r dr dt) diperoleh integral dari 0 sampai pi/2 dt dikalikan integral dari 0 sampai tak hingga r e^{-r^2} dr =
(pi/2)(1/2) = pi/4. Jadi I = sqrt(pi)/2.


\>sqrt(pi)/2


    0.886226925453

Berikut adalah contoh lain fungsi yang tidak memiliki antiderivatif, sehingga integral tentunya hanya
dapat dihitung dengan metode numerik.


\>function f(x) &= x^x


    
                                       x
                                      x
    

\>$showev('integrate(f(x),x,0,1))


$$\int_{0}^{1}{x^{x}\;dx}=\int_{0}^{1}{x^{x}\;dx}$$\>x=0:0.1:1-0.01; plot2d(x,f(x+0.01),\>bar); plot2d("f(x)",0,1,\>add):


![images/TugasAplikom5Zidane25030630038-155.png](images/TugasAplikom5Zidane25030630038-155.png)

Maxima gagal menghitung integral tentu tersebut secara langsung menggunakan perintah
integrate. Berikut kita lakukan seperti contoh sebelumnya untuk mendapat hasil atau
pendekatan nilai integral tentu tersebut.


\>t &= makelist(a,a,0,1-0.01,0.01);

\>fx &= makelist(f(t[i]+0.01),i,1,length(t));


maxima: 'integrate(f(x),x,0,1) = 0.01*sum(fx[i],i,1,length(fx))


Apakah hasil tersebut cukup baik? perhatikan gambarnya.


\>integrate("x^x",0,1)


    0.783430510712

Jawaban: nilai sebenarnya adalah 0.78343051, sedangkan hampiran jumlah persegi panjang dengan lebar 0.01 adalah
0.78349359. Selisihnya sekitar 6.3e-5 (galat relatif sekitar 0.008 persen), sehingga hampiran tersebut cukup baik.
Pada gambar, persegi-persegi panjang hampir menutup seluruh daerah di bawah kurva.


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
    

\>$showev('integrate(x\*exp(-x),x,0,1)) // Integral tentu (eksak)


$$\int_{0}^{1}{x\,e^ {- x }\;dx}=1-2\,e^ {- 1 }$$*** 5.3 Aplikasi Integral Tentu


\>plot2d("x^3-x",-0.1,1.1); plot2d("-x^2",\>add);  ...  
\>   b=solve("x^3-x+x^2",0.5); x=linspace(0,b,200); xi=flipx(x); ...  
\>   plot2d(x|xi,x^3-x|-xi^2,\>filled,style="|",fillcolor=1,\>add): // Plot daerah antara 2 kurva


![images/TugasAplikom5Zidane25030630038-157.png](images/TugasAplikom5Zidane25030630038-157.png)

\>a=solve("x^3-x+x^2",0), b=solve("x^3-x+x^2",1) // absis titik-titik potong kedua kurva


    0
    0.61803398875

\>integrate("(-x^2)-(x^3-x)",a,b) // luas daerah yang diarsir


    0.0758191713542

Hasil tersebut akan kita bandingkan dengan perhitungan secara analitik.


\>a &= solve((-x^2)-(x^3-x),x); $a // menentukan absis titik potong kedua kurva secara eksak


$$\left[ x=\frac{-\sqrt{5}-1}{2} , x=\frac{\sqrt{5}-1}{2} , x=0
  \right] $$\>$showev('integrate(-x^2-x^3+x,x,0,(sqrt(5)-1)/2)) // Nilai integral secara eksak


$$\int_{0}^{\frac{\sqrt{5}-1}{2}}{-x^3-x^2+x\;dx}=\frac{13-5^{\frac{3
 }{2}}}{24}$$\>$float(%)


$$\int_{0.0}^{0.6180339887498949}{-1.0\,x^3-1.0\,x^2+x\;dx}=
 0.07581917135421037$$Penjelasan: kedua kurva berpotongan di x=0 dan x=(sqrt(5)-1)/2=0.618. Di antara kedua titik potong, kurva y=-x^2
berada di atas y=x^3-x, sehingga luas daerah yang diarsir adalah integral selisihnya. Hasil numerik (0.0758191713542)
sama dengan hasil eksak (13-5^(3/2))/24 = 0.07581917135421.
*** 5.4 Panjang Kurva


Hitunglah panjang kurva berikut ini dan luas daerah di dalam kurva tersebut.


dengan


\>t=linspace(0,2pi,1000); r=1+sin(3\*t)/2; x=r\*cos(t); y=r\*sin(t); ...  
\>   plot2d(x,y,\>filled,fillcolor=red,style="/",r=1.5): // Kita gambar kurvanya terlebih dahulu


![images/TugasAplikom5Zidane25030630038-161.png](images/TugasAplikom5Zidane25030630038-161.png)

\>function r(t) &= 1+sin(3\*t)/2; $'r(t)=r(t)


$$r\left(\left[ 0 , 0.01 , 0.02 , 0.03 , 0.04 , 0.05 , 0.06 , 0.07 , 
 0.08 , 0.09 , 0.1 , 0.11 , 0.12 , 0.13 , 0.14 , 0.15 , 0.16 , 0.17
  , 0.18 , 0.19 , 0.2 , 0.21 , 0.2200000000000001 , 
 0.2300000000000001 , 0.2400000000000001 , 0.2500000000000001 , 
 0.2600000000000001 , 0.2700000000000001 , 0.2800000000000001 , 
 0.2900000000000001 , 0.3000000000000001 , 0.3100000000000001 , 
 0.3200000000000001 , 0.3300000000000001 , 0.3400000000000001 , 
 0.3500000000000001 , 0.3600000000000002 , 0.3700000000000002 , 
 0.3800000000000002 , 0.3900000000000002 , 0.4000000000000002 , 
 0.4100000000000002 , 0.4200000000000002 , 0.4300000000000002 , 
 0.4400000000000002 , 0.4500000000000002 , 0.4600000000000002 , 
 0.4700000000000003 , 0.4800000000000003 , 0.4900000000000003 , 
 0.5000000000000002 , 0.5100000000000002 , 0.5200000000000002 , 
 0.5300000000000002 , 0.5400000000000003 , 0.5500000000000003 , 
 0.5600000000000003 , 0.5700000000000003 , 0.5800000000000003 , 
 0.5900000000000003 , 0.6000000000000003 , 0.6100000000000003 , 
 0.6200000000000003 , 0.6300000000000003 , 0.6400000000000003 , 
 0.6500000000000004 , 0.6600000000000004 , 0.6700000000000004 , 
 0.6800000000000004 , 0.6900000000000004 , 0.7000000000000004 , 
 0.7100000000000004 , 0.7200000000000004 , 0.7300000000000004 , 
 0.7400000000000004 , 0.7500000000000004 , 0.7600000000000005 , 
 0.7700000000000005 , 0.7800000000000005 , 0.7900000000000005 , 
 0.8000000000000005 , 0.8100000000000005 , 0.8200000000000005 , 
 0.8300000000000005 , 0.8400000000000005 , 0.8500000000000005 , 
 0.8600000000000005 , 0.8700000000000006 , 0.8800000000000006 , 
 0.8900000000000006 , 0.9000000000000006 , 0.9100000000000006 , 
 0.9200000000000006 , 0.9300000000000006 , 0.9400000000000006 , 
 0.9500000000000006 , 0.9600000000000006 , 0.9700000000000006 , 
 0.9800000000000006 , 0.9900000000000007 \right] \right)=\left[ 1 , 
 1.014997750101248 , 1.029982003239722 , 1.044939274599006 , 
 1.05985610364446 , 1.0747190662368 , 1.089514786712912 , 
 1.10422994992305 , 1.118851313213567 , 1.133365718344415 , 
 1.14776010333067 , 1.162021514197434 , 1.176137116637545 , 
 1.190094207561581 , 1.203880226529785 , 1.217482767055615 , 
 1.230889587770742 , 1.244088623441454 , 1.257067995826556 , 
 1.269816024366985 , 1.282321236697518 , 1.294572378971135 , 
 1.306558425986717 , 1.318268591110984 , 1.329692335985737 , 
 1.340819380011667 , 1.351639709600205 , 1.362143587185071 , 
 1.37232155998543 , 1.382164468512753 , 1.391663454813742 , 
 1.400809970441889 , 1.409595784150499 , 1.41801298930026 , 
 1.426054010974682 , 1.433711612797009 , 1.440978903442474 , 
 1.447849342840024 , 1.454316748057942 , 1.460375298868068 , 
 1.466019542983613 , 1.471244400965849 , 1.476045170795258 , 
 1.480417532103036 , 1.484357550059133 , 1.48786167891333 , 
 1.49092676518618 , 1.493550050506925 , 1.495729174095843 , 
 1.49746217488879 , 1.498747493302027 , 1.499583972635738 , 
 1.499970860114983 , 1.499907807567145 , 1.499394871735262 , 
 1.498432514226959 , 1.497021601099038 , 1.495163402078079 , 
 1.492859589417777 , 1.490112236394023 , 1.486923815439098 , 
 1.483297195916649 , 1.479235641539457 , 1.474742807432315 , 
 1.469822736842662 , 1.464479857501934 , 1.458718977640905 , 
 1.4525452816626 , 1.44596432547669 , 1.438982031499539 , 
 1.431604683324436 , 1.423838920066784 , 1.415691730389341 , 
 1.407170446212898 , 1.398282736118043 , 1.38903659844396 , 
 1.379440354090461 , 1.369502639029735 , 1.359232396534563 , 
 1.348638869129968 , 1.337731590275575 , 1.326520375786132 , 
 1.315015314997945 , 1.303226761689157 , 1.29116532476204 , 
 1.278841858695708 , 1.26626745377781 , 1.253453426124026 , 
 1.240411307494323 , 1.227152834915152 , 1.213689940116914 , 
 1.200034738796209 , 1.186199519712527 , 1.172196733629194 , 
 1.158038982108526 , 1.143739006171271 , 1.129309674830555 , 
 1.114763973510631 , 1.100114992360884 , 1.085375914475572 \right] $$\>function fx(t) &= r(t)\*cos(t); $'fx(t)=fx(t)


$${\it fx}\left(\left[ 0 , 0.01 , 0.02 , 0.03 , 0.04 , 0.05 , 0.06 , 
 0.07 , 0.08 , 0.09 , 0.1 , 0.11 , 0.12 , 0.13 , 0.14 , 0.15 , 0.16
  , 0.17 , 0.18 , 0.19 , 0.2 , 0.21 , 0.2200000000000001 , 
 0.2300000000000001 , 0.2400000000000001 , 0.2500000000000001 , 
 0.2600000000000001 , 0.2700000000000001 , 0.2800000000000001 , 
 0.2900000000000001 , 0.3000000000000001 , 0.3100000000000001 , 
 0.3200000000000001 , 0.3300000000000001 , 0.3400000000000001 , 
 0.3500000000000001 , 0.3600000000000002 , 0.3700000000000002 , 
 0.3800000000000002 , 0.3900000000000002 , 0.4000000000000002 , 
 0.4100000000000002 , 0.4200000000000002 , 0.4300000000000002 , 
 0.4400000000000002 , 0.4500000000000002 , 0.4600000000000002 , 
 0.4700000000000003 , 0.4800000000000003 , 0.4900000000000003 , 
 0.5000000000000002 , 0.5100000000000002 , 0.5200000000000002 , 
 0.5300000000000002 , 0.5400000000000003 , 0.5500000000000003 , 
 0.5600000000000003 , 0.5700000000000003 , 0.5800000000000003 , 
 0.5900000000000003 , 0.6000000000000003 , 0.6100000000000003 , 
 0.6200000000000003 , 0.6300000000000003 , 0.6400000000000003 , 
 0.6500000000000004 , 0.6600000000000004 , 0.6700000000000004 , 
 0.6800000000000004 , 0.6900000000000004 , 0.7000000000000004 , 
 0.7100000000000004 , 0.7200000000000004 , 0.7300000000000004 , 
 0.7400000000000004 , 0.7500000000000004 , 0.7600000000000005 , 
 0.7700000000000005 , 0.7800000000000005 , 0.7900000000000005 , 
 0.8000000000000005 , 0.8100000000000005 , 0.8200000000000005 , 
 0.8300000000000005 , 0.8400000000000005 , 0.8500000000000005 , 
 0.8600000000000005 , 0.8700000000000006 , 0.8800000000000006 , 
 0.8900000000000006 , 0.9000000000000006 , 0.9100000000000006 , 
 0.9200000000000006 , 0.9300000000000006 , 0.9400000000000006 , 
 0.9500000000000006 , 0.9600000000000006 , 0.9700000000000006 , 
 0.9800000000000006 , 0.9900000000000007 \right] \right)=\left[ 1 , 
 1.014947000636657 , 1.029776013705529 , 1.044469087191079 , 
 1.059008331806833 , 1.073375947255439 , 1.087554248364218 , 
 1.101525691055367 , 1.11527289811021 , 1.128778684687222 , 
 1.142026083553954 , 1.154998369993414 , 1.16767908634602 , 
 1.180052066148761 , 1.192101457833886 , 1.203811747950136 , 
 1.215167783870255 , 1.226154795949382 , 1.236758419099762 , 
 1.246964713748154 , 1.256760186143285 , 1.266131807981756 , 
 1.275067035321848 , 1.283553826755846 , 1.29158066081265 , 
 1.29913655256367 , 1.306211069406282 , 1.312794346000405 , 
 1.318877098335118 , 1.324450636903608 , 1.329506878966172 , 
 1.334038359882425 , 1.338038243495345 , 1.341500331551311 , 
 1.344419072141793 , 1.346789567153917 , 1.348607578718725 , 
 1.349869534647481 , 1.350572532848044 , 1.350714344714907 , 
 1.350293417488142 , 1.349308875578123 , 1.347760520854542 , 
 1.345648831899879 , 1.342974962229111 , 1.339740737479097 , 
 1.335948651572729 , 1.331601861864506 , 1.326704183275865 , 
 1.321260081430156 , 1.315274664798767 , 1.308753675871437 , 
 1.301703481365363 , 1.294131061489226 , 1.286043998279732 , 
 1.277450463029762 , 1.268359202828647 , 1.25877952623647 , 
 1.248721288115691 , 1.238194873644713 , 1.227211181539273 , 
 1.215781606508839 , 1.203918020976346 , 1.191632756090801 , 
 1.17893858206338 , 1.165848687858719 , 1.152376660274093 , 
 1.138536462440146 , 1.124342411777761 , 1.10980915744646 , 
 1.094951657320579 , 1.079785154530145 , 1.064325153604093 , 
 1.04858739625406 , 1.032587836837555 , 1.0163426175398 , 
 0.999868043313951 , 0.9831805566197906 , 0.9662967120012925 , 
 0.9492331505436565 , 0.932006574250646 , 0.9146337203831 , 
 0.897131335799599 , 0.8795161513401855 , 0.8618048562939812 , 
 0.8440140729913906 , 0.8261603315613344 , 0.8082600448937051 , 
 0.7903294838468643 , 0.7723847527396025 , 0.754441765166499 , 
 0.7365162201750889 , 0.7186235788426429 , 0.7007790412897039 , 
 0.6829975241668103 , 0.6652936386500562 , 0.6476816689803099 , 
 0.6301755515800127 , 0.6127888547805567 , 0.595534759192214 \right] $$\>function fy(t) &= r(t)\*sin(t); $'fy(t)=fy(t)


$${\it fy}\left(\left[ 0 , 0.01 , 0.02 , 0.03 , 0.04 , 0.05 , 0.06 , 
 0.07 , 0.08 , 0.09 , 0.1 , 0.11 , 0.12 , 0.13 , 0.14 , 0.15 , 0.16
  , 0.17 , 0.18 , 0.19 , 0.2 , 0.21 , 0.2200000000000001 , 
 0.2300000000000001 , 0.2400000000000001 , 0.2500000000000001 , 
 0.2600000000000001 , 0.2700000000000001 , 0.2800000000000001 , 
 0.2900000000000001 , 0.3000000000000001 , 0.3100000000000001 , 
 0.3200000000000001 , 0.3300000000000001 , 0.3400000000000001 , 
 0.3500000000000001 , 0.3600000000000002 , 0.3700000000000002 , 
 0.3800000000000002 , 0.3900000000000002 , 0.4000000000000002 , 
 0.4100000000000002 , 0.4200000000000002 , 0.4300000000000002 , 
 0.4400000000000002 , 0.4500000000000002 , 0.4600000000000002 , 
 0.4700000000000003 , 0.4800000000000003 , 0.4900000000000003 , 
 0.5000000000000002 , 0.5100000000000002 , 0.5200000000000002 , 
 0.5300000000000002 , 0.5400000000000003 , 0.5500000000000003 , 
 0.5600000000000003 , 0.5700000000000003 , 0.5800000000000003 , 
 0.5900000000000003 , 0.6000000000000003 , 0.6100000000000003 , 
 0.6200000000000003 , 0.6300000000000003 , 0.6400000000000003 , 
 0.6500000000000004 , 0.6600000000000004 , 0.6700000000000004 , 
 0.6800000000000004 , 0.6900000000000004 , 0.7000000000000004 , 
 0.7100000000000004 , 0.7200000000000004 , 0.7300000000000004 , 
 0.7400000000000004 , 0.7500000000000004 , 0.7600000000000005 , 
 0.7700000000000005 , 0.7800000000000005 , 0.7900000000000005 , 
 0.8000000000000005 , 0.8100000000000005 , 0.8200000000000005 , 
 0.8300000000000005 , 0.8400000000000005 , 0.8500000000000005 , 
 0.8600000000000005 , 0.8700000000000006 , 0.8800000000000006 , 
 0.8900000000000006 , 0.9000000000000006 , 0.9100000000000006 , 
 0.9200000000000006 , 0.9300000000000006 , 0.9400000000000006 , 
 0.9500000000000006 , 0.9600000000000006 , 0.9700000000000006 , 
 0.9800000000000006 , 0.9900000000000007 \right] \right)=\left[ 0 , 
 0.01014980833556662 , 0.02059826678292271 , 0.03134347622283015 , 
 0.04238293991838228 , 0.05371356612987439 , 0.06533167172990376 , 
 0.07723298681299934 , 0.08941266029246918 , 0.1018652664755576 , 
 0.1145848126064173 , 0.1275647473648353 , 0.1407979703071057 , 
 0.1542768422339107 , 0.1679931964685752 , 0.1819383510275811 , 
 0.1961031216637831 , 0.2104778357613507 , 0.2250523470600841 , 
 0.2398160511854019 , 0.2547579019589912 , 0.2698664284638497 , 
 0.2851297528362152 , 0.3005356087557041 , 0.3160713606038417 , 
 0.3317240232600813 , 0.3474802825033731 , 0.3633265159863522 , 
 0.3792488147482899 , 0.3952330052320643 , 0.411264671769591 , 
 0.4273291794993832 , 0.4434116976792021 , 0.4594972233561165 , 
 0.4755706053556919 , 0.4916165685515136 , 0.5076197383757777 , 
 0.5235646655312819 , 0.5394358508648145 , 0.5552177703616642 , 
 0.5708949002207642 , 0.5864517419698421 , 0.6018728475798654 , 
 0.6171428445380648 , 0.6322464608388652 , 0.6471685498521687 , 
 0.6618941150286309 , 0.6764083344018014 , 0.6906965848473219 , 
 0.704744466059751 , 0.7185378242080237 , 0.7320627752310482 , 
 0.7453057277355214 , 0.7582534054586558 , 0.7708928692592016 , 
 0.7832115386008901 , 0.7951972124932317 , 0.8068380898554457 , 
 0.8181227892702304 , 0.8290403680950348 , 0.8395803408995157 , 
 0.8497326971989371 , 0.8594879184543822 , 0.8688369943118147 , 
 0.877771438053233 , 0.8862833012344233 , 0.894365187485098 , 
 0.9020102654485477 , 0.9092122808393135 , 0.91596556759876 , 
 0.9222650581299157 , 0.9281062925943645 , 0.9334854272555032 , 
 0.9383992418539865 , 0.9428451460027243 , 0.9468211845903713 , 
 0.9503260421838114 , 0.9533590464217597 , 0.9559201703932094 , 
 0.9580100339960551 , 0.9596299042728891 , 0.9607816947225576 , 
 0.9614679635877484 , 0.9616919111204768 , 0.9614573758289937 , 
 0.9607688297112769 , 0.9596313724818526 , 0.9580507248003547 , 
 0.9560332205117796 , 0.9535857979100135 , 0.950715990037748 , 
 0.9474319140374602 , 0.9437422595696462 , 0.9396562763159917 , 
 0.9351837605866338 , 0.9303350410521015 , 0.9251209636219332 , 
 0.9195528754933222 , 0.9136426083945087 , 0.9074024610488752
  \right] $$\>function ds(t) &= trigreduce(radcan(sqrt(diff(fx(t),t)^2+diff(fy(t),t)^2))); $'ds(t)=ds(t)


    Maxima said:
    diff: second argument must be a variable; found errexp1
     -- an error. To debug this try: debugmode(true);
    
    Error in:
    ... e(radcan(sqrt(diff(fx(t),t)^2+diff(fy(t),t)^2))); $'ds(t)=ds(t ...
                                                         ^

\>$integrate(ds(x),x,0,2\*pi) //panjang (keliling) kurva


$$\int_{0}^{2\,\pi}{{\it ds}\left(x\right)\;dx}$$Maxima gagal melakukan perhitungan eksak integral tersebut.


Berikut kita hitung integralnya secara umerik dengan perintah EMT.


\>integrate("ds(x)",0,2\*pi)


    Function ds not found.
    Try list ... to find functions!
    Error in expression: ds(x)
    %mapexpression1:
        return expr(x,args());
    Error in map.
    %evalexpression:
        if maps then return %mapexpression1(x,f$;args());
    gauss:
        if maps then y=%evalexpression(f$,a+h-(h*xn)',maps;args());
    adaptivegauss:
        t1=gauss(f$,c,c+h;args(),=maps);
    Try "trace errors" to inspect local variables after errors.
    integrate:
        return adaptivegauss(f$,a,b,eps*1000;args(),=maps);

Spiral Logaritmik


\>a=0.1; plot2d("exp(a\*x)\*cos(x)","exp(a\*x)\*sin(x)",r=2,xmin=0,xmax=2\*pi):


![images/TugasAplikom5Zidane25030630038-166.png](images/TugasAplikom5Zidane25030630038-166.png)

\>&kill(a,u,fx,fy,df) // hapus a, lalu bersihkan nama yang akan didefinisikan ulang


    
                                     done
    

\>function fx(u) &= exp(a\*u)\*cos(u); $'fx(u)=fx(u)


$${\it fx}\left(u\right)=e^{a\,u}\,\cos u$$\>function fy(u) &= exp(a\*u)\*sin(u); $'fy(u)=fy(u)


$${\it fy}\left(u\right)=e^{a\,u}\,\sin u$$\>function df(u) &= trigreduce(radcan(sqrt(diff(fx(u),u)^2+diff(fy(u),u)^2))); $'df(u)=df(u)


$${\it df}\left(u\right)=\sqrt{a^2+1}\,e^{a\,u}$$\>S &=integrate(df(u),u,0,2\*%pi); $S // panjang kurva (spiral)


$$\sqrt{a^2+1}\,\left(\frac{e^{2\,\pi\,a}}{a}-\frac{1}{a}\right)$$\>S(a=0.1) // Panjang kurva untuk a=0.1


    8.78817491636

Soal:


Tunjukkan bahwa keliling lingkaran dengan jari-jari r adalah K=2.pi.r.


Jawaban: lingkaran berjari-jari R dinyatakan dengan x=R cos t, y=R sin t, 0&lt;=t&lt;=2 pi. Elemen panjang kurva adalah ds =
sqrt(x'^2+y'^2) dt = R dt, sehingga kelilingnya adalah integral dari 0 sampai 2 pi R dt = 2 pi R.


\>&kill(R,u,dsl); &assume(R\>0); dsl &= radcan(trigsimp(sqrt(diff(R\*cos(u),u)^2+diff(R\*sin(u),u)^2))); $dsl


$$R$$\>$integrate(dsl,u,0,2\*%pi)


$$2\,\pi\,R$$\>&forget(R\>0)


    
                                   [R &gt; 0]
    

Berikut adalah contoh menghitung panjang parabola.


\>plot2d("x^2",xmin=-1,xmax=1):


![images/TugasAplikom5Zidane25030630038-173.png](images/TugasAplikom5Zidane25030630038-173.png)

\>$showev('integrate(sqrt(1+diff(x^2,x)^2),x,-1,1))


$$\int_{-1}^{1}{\sqrt{4\,x^2+1}\;dx}=\frac{{\rm asinh}\; 2+2\,\sqrt{5
 }}{2}$$\>$float(%)


$$\int_{-1.0}^{1.0}{\sqrt{4.0\,x^2+1.0}\;dx}=2.957885715089195$$\>x=-1:0.2:1; y=x^2; plot2d(x,y);  ...  
\>     plot2d(x,y,points=1,style="o#",add=1):


![images/TugasAplikom5Zidane25030630038-176.png](images/TugasAplikom5Zidane25030630038-176.png)

Panjang tersebut dapat dihampiri dengan menggunakan jumlah panjang ruas-ruas garis yang menghubungkan titik-titik pada parabola
tersebut.


\>i=1:cols(x)-1; sum(sqrt((x[i+1]-x[i])^2+(y[i+1]-y[i])^2))


    2.95191957027

Hasilnya mendekati panjang yang dihitung secara eksak. Untuk mendapatkan hampiran yang cukup akurat, jarak antar titik dapat
diperkecil, misalnya 0.1, 0.05, 0.01, dan seterusnya. Cobalah Anda ulangi perhitungannya dengan nilai-nilai tersebut.


\>x=-1:0.1:1; y=x^2; i=1:cols(x)-1; sum(sqrt((x[i+1]-x[i])^2+(y[i+1]-y[i])^2))


    2.95639479497

\>x=-1:0.05:1; y=x^2; i=1:cols(x)-1; sum(sqrt((x[i+1]-x[i])^2+(y[i+1]-y[i])^2))


    2.95751302406

\>x=-1:0.01:1; y=x^2; i=1:cols(x)-1; sum(sqrt((x[i+1]-x[i])^2+(y[i+1]-y[i])^2))


    2.95787080795

Hasilnya (2.9564, 2.9575, 2.9579) semakin mendekati nilai eksak 2.95788571509 saat jarak antar titik diperkecil,
karena poligon yang terbentuk semakin menyerupai kurva parabola.


*** 5.5 Koordinat Kartesius


Berikut diberikan contoh perhitungan panjang kurva menggunakan koordinat Kartesius. Kita akan hitung panjang kurva dengan
persamaan implisit:


\>z &= x^3+y^3-3\*x\*y; $z


$$y^3-3\,x\,y+x^3$$\>plot2d(z,r=2,level=0,n=100):


![images/TugasAplikom5Zidane25030630038-178.png](images/TugasAplikom5Zidane25030630038-178.png)

Kita tertarik pada kurva di kuadran pertama.


\>plot2d(z,a=0,b=2,c=0,d=2,level=[-10;0],n=100,contourwidth=3,style="/"):


![images/TugasAplikom5Zidane25030630038-179.png](images/TugasAplikom5Zidane25030630038-179.png)

Kita selesaikan persamaannya untuk x.


\>$z with y=l\*x, sol &= solve(%,x); $sol


$$l^3\,x^3+x^3-3\,l\,x^2$$$$\left[ x=\frac{3\,l}{l^3+1} , x=0 \right] $$Kita gunakan solusi tersebut untuk mendefinisikan fungsi dengan Maxima.


\>function f(l) &= rhs(sol[1]); $'f(l)=f(l)


$$f\left(l\right)=\frac{3\,l}{l^3+1}$$Fungsi tersebut juga dapat digunaka untuk menggambar kurvanya. Ingat, bahwa fungsi tersebut adalah nilai x dan nilai y=l*x, yakni
x=f(l) dan y=l*f(l).


\>plot2d(&f(x),&x\*f(x),xmin=-0.5,xmax=2,a=0,b=2,c=0,d=2,r=1.5):


![images/TugasAplikom5Zidane25030630038-183.png](images/TugasAplikom5Zidane25030630038-183.png)

Elemen panjang kurva adalah:


\>function ds(l) &= ratsimp(sqrt(diff(f(l),l)^2+diff(l\*f(l),l)^2)); $'ds(l)=ds(l)


$${\it ds}\left(l\right)=\frac{\sqrt{9\,l^8+36\,l^6-36\,l^5-36\,l^3+
 36\,l^2+9}}{\sqrt{l^{12}+4\,l^9+6\,l^6+4\,l^3+1}}$$\>$integrate(ds(l),l,0,1)


$$\int_{0}^{1}{\frac{\sqrt{9\,l^8+36\,l^6-36\,l^5-36\,l^3+36\,l^2+9}
 }{\sqrt{l^{12}+4\,l^9+6\,l^6+4\,l^3+1}}\;dl}$$Integral tersebut tidak dapat dihitung secara eksak menggunakan Maxima. Kita hitung integral etrsebut secara numerik dengan Euler.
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


![images/TugasAplikom5Zidane25030630038-186.png](images/TugasAplikom5Zidane25030630038-186.png)

\>panjangkurva("x\*cos(x)","x\*sin(x)",0,2\*pi)


    21.2562941482

Berikut kita definisikan fungsi yang sama namun dengan Maxima, untuk perhitungan eksak.


\>&kill(ds,x,fx,fy)


    
                                     done
    

\>function ds(fx,fy) &&= sqrt(diff(fx,x)^2+diff(fy,x)^2)


    
                               2              2
                      sqrt(diff (fy, x) + diff (fx, x))
    

\>sol &= ds(x\*cos(x),x\*sin(x)); $sol // Kita gunakan untuk menghitung panjang kurva terakhir di atas


$$\sqrt{\left(\cos x-x\,\sin x\right)^2+\left(\sin x+x\,\cos x\right)
 ^2}$$\>$sol | trigreduce | expand, $integrate(%,x,0,2\*pi), %()


$$\sqrt{x^2+1}$$$$\frac{{\rm asinh}\; \left(2\,\pi\right)+2\,\pi\,\sqrt{4\,\pi^2+1}}{
 2}$$    21.2562941482

Hasilnya sama dengan perhitungan menggunakan fungsi EMT.


Berikut adalah contoh lain penggunaan fungsi Maxima tersebut.


\>plot2d("3\*x^2-1","3\*x^3-1",xmin=-1/sqrt(3),xmax=1/sqrt(3),square=1):


![images/TugasAplikom5Zidane25030630038-190.png](images/TugasAplikom5Zidane25030630038-190.png)

\>sol &= radcan(ds(3\*x^2-1,3\*x^3-1)); $sol


$$3\,x\,\sqrt{9\,x^2+4}$$\>$showev('integrate(sol,x,0,1/sqrt(3))), $2\*float(%) // panjang kurva di atas


$$3\,\int_{0}^{\frac{1}{\sqrt{3}}}{x\,\sqrt{9\,x^2+4}\;dx}=3\,\left(
 \frac{7^{\frac{3}{2}}}{27}-\frac{8}{27}\right)$$$$6.0\,\int_{0.0}^{0.5773502691896258}{x\,\sqrt{9.0\,x^2+4.0}\;dx}=
 2.337835372767141$$*** 5.6 Sikloid


Berikut kita akan menghitung panjang kurva lintasan (sikloid) suatu titik pada lingkaran yang berputar ke kanan pada permukaan
datar. Misalkan jari-jari lingkaran tersebut adalah r. Posisi titik pusat lingkaran pada saat t adalah:


Misalkan posisi titik pada lingkaran tersebut mula-mula (0,0) dan posisinya pada saat t adalah:


Berikut kita plot lintasan tersebut dan beberapa posisi lingkaran ketika t=0, t=pi/2, t=r*pi.


\>&kill(x,y,t,u,r,ds,ex,ey) // x dan t harus bebas, kalau tidak diff(...,x) error


    
                                     done
    

\>xs &= r\*(u-sin(u))


    
                                r (u - sin(u))
    

\>ys &= r\*(1-cos(u))


    
                                r (1 - cos(u))
    

Berikut kita gambar sikloid untuk r=1.


\>ex &= x-sin(x); ey &= 1-cos(x); aspect(1);

\>plot2d(ex,ey,xmin=0,xmax=4pi,square=1); ...  
\>     plot2d("2+cos(x)","1+sin(x)",xmin=0,xmax=2pi,\>add,color=blue); ...  
\>     plot2d([2,ex(2)],[1,ey(2)],color=red,\>add); ...  
\>     plot2d(ex(2),ey(2),\>points,\>add,color=red); ...  
\>     plot2d("2pi+cos(x)","1+sin(x)",xmin=0,xmax=2pi,\>add,color=blue); ...  
\>     plot2d([2pi,ex(2pi)],[1,ey(2pi)],color=red,\>add);  ...  
\>     plot2d(ex(2pi),ey(2pi),\>points,\>add,color=red):


![images/TugasAplikom5Zidane25030630038-194.png](images/TugasAplikom5Zidane25030630038-194.png)

Berikut dihitung panjang lintasan untuk 1 putaran penuh. (Jangan salah menduga bahwa panjang lintasan 1 putaran penuh sama dengan
keliling lingkaran!)


\>ds &= radcan(sqrt(diff(ex,x)^2+diff(ey,x)^2)); $ds=trigsimp(ds) // elemen panjang kurva sikloid


$$\sqrt{\sin ^2x+\cos ^2x-2\,\cos x+1}=\sqrt{2-2\,\cos x}$$\>ds &= trigsimp(ds); $ds


$$\sqrt{2-2\,\cos x}$$\>$showev('integrate(ds,x,0,2\*pi)) // hitung panjang sikloid satu putaran penuh


$$\int_{0}^{2\,\pi}{\sqrt{2-2\,\cos x}\;dx}=8$$\>integrate(mxm("ds"),0,2\*pi) // hitung secara numerik


    8

\>romberg(mxm("ds"),0,2\*pi) // cara lain hitung secara numerik


    8

Perhatikan, seperti terlihat pada gambar, panjang sikloid lebih besar daripada keliling lingkarannya, yakni:


*** 5.7 Kurvatur (Kelengkungan) Kurva


image: Osculating.png


Aslinya, kelengkungan kurva diferensiabel (yakni, kurva mulus yang tidak lancip) di titik P didefinisikan melalui lingkaran
oskulasi (yaitu, lingkaran yang melalui titik P dan terbaik memperkirakan, paling banyak menyinggung kurva di sekitar P). Pusat
dan radius kelengkungan kurva di P adalah pusat dan radius lingkaran oskulasi. Kelengkungan adalah kebalikan dari radius
kelengkungan:


dengan R adalah radius kelengkungan. (Setiap lingkaran memiliki kelengkungan ini pada setiap titiknya, dapat diartikan, setiap
lingkaran berputar 2pi sejauh 2piR.)


Definisi ini sulit dimanipulasi dan dinyatakan ke dalam rumus untuk kurva umum. Oleh karena itu digunakan definisi lain yang
ekivalen.


*** 5.8 Definisi Kurvatur dengan Fungsi Parametrik Panjang Kurva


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


\>&kill(s,u,r,cx,cy,kl); cx &= r\*cos(u); cy &=r\*sin(u);

\>&assume(u\>0,r\>0); s &=integrate(sqrt(diff(cx,u)^2+diff(cy,u)^2),u,0,u); s // elemen panjang kurva, panjang busur lingkaran (s)


    
                                     r u
    

\>&kill(s); cx &= r\*cos(s/r); cy &=r\*sin(s/r); // definisi ulang persamaan parametrik terhadap s dengan substitusi u=s/r

\>kl &= trigsimp(sqrt(diff(cx,s,2)^2+diff(cy,s,2)^2)); &forget(u\>0); &forget(r\>0); $kl // nilai kurvatur lingkaran dengan menggunakan definisi di atas


$$\frac{1}{r}$$Untuk representasi parametrik umum, misalkan


merupakan persamaan parametrik untuk kurva bidang yang terdiferensialkan dua kali. Kurvatur untuk kurva tersebut didefinisikan
sebagai


Selanjutnya, pembilang pada persamaan di atas dapat dicari sebagai berikut.


Jadi, rumus kurvatur untuk kurva parametrik


adalah


Jika kurvanya dinyatakan dengan persamaan parametrik pada koordinat kutub


maka rumus kurvaturnya adalah


(Silakan Anda turunkan rumus tersebut!)
Catatan: penyebut yang benar pada rumus di atas adalah (r(t)^2 + r'(t)^2)^(3/2). Penurunan: dari x=r cos t, y=r sin t
diperoleh x'=r' cos t - r sin t, y'=r' sin t + r cos t, sehingga x'^2+y'^2 = r^2+r'^2. Selanjutnya x'y''-x''y' = r^2 +
2r'^2 - r r''. Dengan rumus kurvatur untuk persamaan parametrik, diperoleh rumus kurvatur pada koordinat kutub.


Contoh:


Lingkaran dengan pusat (0,0) dan jari-jari r dapat dinyatakan dengan persamaan parametrik


Nilai kelengkungan lingkaran tersebut adalah


Hasil cocok dengan definisi kurvatur suatu kelengkungan.
Kurva


dapat dinyatakan ke dalam persamaan parametrik


sehingga kurvaturnya adalah


Contoh:


Akan ditentukan kurvatur parabola


\>function f(x) &= a\*x^2+b\*x+c; $y=f(x)


$$y=x\,e^{x}\,\cos x+a\,x^2+c$$\>function k(x) &= (diff(f(x),x,2))/(1+diff(f(x),x)^2)^(3/2); $'k(x)=k(x) // kelengkungan parabola 


$$k\left(x\right)=\frac{-2\,x\,e^{x}\,\sin x-2\,e^{x}\,\sin x+2\,e^{x
 }\,\cos x+2\,a}{\left(\left(-x\,e^{x}\,\sin x+x\,e^{x}\,\cos x+e^{x}
 \,\cos x+2\,a\,x\right)^2+1\right)^{\frac{3}{2}}}$$\>function f(x) &= x^2+x+1; $y=f(x) // akan kita plot kelengkungan parabola untuk a=b=c=1


$$y=x^2+x+1$$\>function k(x) &= (diff(f(x),x,2))/(1+diff(f(x),x)^2)^(3/2); $'k(x)=k(x) // kelengkungan parabola 


$$k\left(x\right)=\frac{2}{\left(\left(2\,x+1\right)^2+1\right)^{
 \frac{3}{2}}}$$Berikut kita gambar parabola tersebut beserta kurva kelengkungan, kurva jari-jari kelengkungan dan salah satu lingkaran oskulasi
di titik puncak parabola. Perhatikan, puncak parabola dan jari-jari lingkaran oskulasi di puncak parabola adalah


sehingga pusat lingkaran oskulasi adalah (-1/2, 5/4).


\>plot2d(["f(x)", "k(x)"],-2,1, color=[blue,red]); plot2d("1/k(x)",-1.5,1,color=green,\>add); ...  
\>   plot2d("-1/2+1/k(-1/2)\*cos(x)","5/4+1/k(-1/2)\*sin(x)",xmin=0,xmax=2pi,\>add,color=blue):


![images/TugasAplikom5Zidane25030630038-203.png](images/TugasAplikom5Zidane25030630038-203.png)

Untuk kurva yang dinyatakan dengan fungsi implisit


dengan turunan-turunan parsial


berlaku


sehingga kurvaturnya adalah


(Silakan Anda turunkan sendiri!)
Penurunan: dari F(x,y)=0 diperoleh y'=-F_x/F_y. Turunan kedua y'' diperoleh dengan menurunkan y' sekali lagi (dengan
aturan rantai pada x dan y): y'' = -(F_y^2 F_xx - 2 F_x F_y F_xy + F_x^2 F_yy)/F_y^3. Dengan rumus kurvatur
y''/(1+y'^2)^(3/2) dan 1+y'^2 = (F_x^2+F_y^2)/F_y^2, diperoleh rumus di atas, sampai pada tanda (tanda bergantung pada
orientasi kurva).


Contoh 1:


Parabola 


dapat dinyatakan ke dalam persamaan implisit


\>function F(x,y) &=a\*x^2+b\*x+c-y; $F(x,y)


$$-y+x\,e^{x}\,\cos x+a\,x^2+c$$\>Fx &= diff(F(x,y),x), Fxx &=diff(F(x,y),x,2), Fy &=diff(F(x,y),y), Fxy &=diff(diff(F(x,y),x),y), Fyy &=diff(F(x,y),y,2)  


    
                    x             x           x
               - x E  sin(x) + x E  cos(x) + E  cos(x) + 2 a x
    
    
                     x             x             x
              - 2 x E  sin(x) - 2 E  sin(x) + 2 E  cos(x) + 2 a
    
    
                                     - 1
    
    
                                      0
    
    
                                      0
    

\>function k(x) &= (Fy^2\*Fxx-2\*Fx\*Fy\*Fxy+Fx^2\*Fyy)/(Fx^2+Fy^2)^(3/2); $'k(x)=k(x) // kurvatur parabola tersebut


$$k\left(x\right)=\frac{-2\,x\,e^{x}\,\sin x-2\,e^{x}\,\sin x+2\,e^{x
 }\,\cos x+2\,a}{\left(\left(-x\,e^{x}\,\sin x+x\,e^{x}\,\cos x+e^{x}
 \,\cos x+2\,a\,x\right)^2+1\right)^{\frac{3}{2}}}$$Hasilnya sama dengan sebelumnya yang menggunakan persamaan parabola biasa.
*** 5.9 Latihan Integral Tentu dan Aplikasinya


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


Penyelesaian.


(a) Lima fungsi dengan integral tentu pada batas-batas pilihan. Antiturunan dicari dengan Maxima, kemudian diperiksa
dengan hasil numerik EMT.


\>&kill(x,y,t,u,r,k,s,n) // pastikan variabel simbolik masih bebas


    
                                     done
    

\>$showev('integrate(x^3-2\*x+1,x,0,2))


$$\int_{0}^{2}{x^3-2\,x+1\;dx}=2$$\>$showev('integrate(sin(x)\*cos(x),x,0,%pi/2))


$$\int_{0}^{\frac{\pi}{2}}{\cos x\,\sin x\;dx}=\frac{1}{2}$$\>$showev('integrate(log(x),x,1,%e))


$$\int_{1}^{e}{\log x\;dx}=1$$\>$showev('integrate(x\*exp(x^2),x,0,1))


$$\int_{0}^{1}{x\,e^{x^2}\;dx}=\frac{e}{2}-\frac{1}{2}$$\>$showev('integrate(1/(1+x^2),x,0,1))


$$\int_{0}^{1}{\frac{1}{x^2+1}\;dx}=\frac{\pi}{4}$$\>integrate("x^3-2\*x+1",0,2)


    2

\>integrate("sin(x)\*cos(x)",0,pi/2)


    0.5

\>integrate("log(x)",1,exp(1))


    1

\>integrate("x\*exp(x^2)",0,1)


    0.85914091423

\>integrate("1/(1+x^2)",0,1)


    0.785398163397

Penjelasan: hasil numerik sama dengan hasil eksak. Misalnya integral x e^(x^2) dari 0 sampai 1 memberikan (e-1)/2 =
0.85914, dan integral 1/(1+x^2) dari 0 sampai 1 memberikan arctan 1 - arctan 0 = pi/4 = 0.7854.


(b) Fungsi yang tidak memiliki antiturunan berbentuk fungsi elementer, sehingga integral tentunya dihitung secara
numerik:


\>integrate("exp(x^2)",0,1)


    1.46265174591

\>integrate("sin(x^2)",0,2)


    0.804776489344

\>integrate("sqrt(1+x^4)",0,1)


    1.08942941322

\>romberg("exp(x^2)",0,1)


    1.46265174591

\>plot2d("exp(x^2)",-0.2,1.2); x=linspace(0,1,100); xi=flipx(x); plot2d(x|xi,exp(x^2)|0\*xi,\>filled,style="/",fillcolor=3,\>add):


![images/TugasAplikom5Zidane25030630038-211.png](images/TugasAplikom5Zidane25030630038-211.png)

Penjelasan: integral-integral tersebut tidak dapat diselesaikan dengan Teorema Dasar Kalkulus secara elementer, namun
nilainya dapat dihitung dengan metode kuadratur (perintah integrate dan romberg memberikan hasil yang sama). Daerah
yang diarsir pada gambar adalah daerah yang luasnya sama dengan nilai integral e^(x^2) dari 0 sampai 1.


(c) Luas daerah yang dibatasi dua kurva yang berpotongan di dua titik: parabola y=x^2 dan garis y=2x+3.


\>&solve(x^2=2\*x+3,x)


    
                               [x = 3, x = - 1]
    

\>integrate("(2\*x+3)-x^2",-1,3)


    10.6666666667

\>plot2d("x^2",-1.5,3.5); plot2d("2\*x+3",\>add); x=linspace(-1,3,200); xi=flipx(x); plot2d(x|xi,x^2|(2\*xi+3),\>filled,style="/",fillcolor=3,\>add):


![images/TugasAplikom5Zidane25030630038-212.png](images/TugasAplikom5Zidane25030630038-212.png)

Penjelasan: titik potong kedua kurva adalah x=-1 dan x=3. Pada selang tersebut garis berada di atas parabola, sehingga
luas daerah arsiran adalah integral selisih (garis dikurangi parabola), yaitu 32/3.


(d) Volume benda putar. Kurva y=sqrt(x), 0&lt;=x&lt;=4, diputar mengelilingi sumbu x:


\>$showev('integrate(%pi\*x,x,0,4))


$$\pi\,\int_{0}^{4}{x\;dx}=8\,\pi$$\>pi\*integrate("x",0,4)


    25.1327412287

\>x=linspace(0,4,40)'; t=linspace(0,2\*pi,60); X=x+0\*t; Y=sqrt(x)\*cos(t); Z=sqrt(x)\*sin(t); plot3d(X,Y,Z):


![images/TugasAplikom5Zidane25030630038-214.png](images/TugasAplikom5Zidane25030630038-214.png)

Penjelasan: setiap irisan tegak lurus sumbu x berupa cakram berjari-jari sqrt(x), sehingga luasnya pi x. Jumlah volume
semua cakram adalah 8 pi = 25.13. Gambar berupa permukaan benda putar yang terbentuk (paraboloid).


\>pi\*integrate("(x^2+1)^2",0,1)


    5.8643062867

(e) Panjang kurva y=f(x) dari x=a sampai x=b. Dipilih f(x)=x^(3/2) pada [0,4] dan f(x)=cosh x pada [0,1]:


\>$showev('integrate(sqrt(1+diff(x^(3/2),x)^2),x,0,4))


$$\int_{0}^{4}{\sqrt{\frac{9\,x}{4}+1}\;dx}=\frac{8\,10^{\frac{3}{2}}
 }{27}-\frac{8}{27}$$\>integrate("sqrt(1+9\*x/4)",0,4)


    9.07341528939

\>integrate("sqrt(1+sinh(x)^2)",0,1), sinh(1)


    1.17520119364
    1.17520119364

\>plot2d("x^(3/2)",0,4):


![images/TugasAplikom5Zidane25030630038-216.png](images/TugasAplikom5Zidane25030630038-216.png)

Penjelasan: untuk f(x)=x^(3/2), f'(x)=(3/2) sqrt(x). Integralnya dapat dihitung eksak dan nilainya 9.0734. Untuk
f(x)=cosh x, 1+sinh^2 x = cosh^2 x sehingga panjang kurvanya adalah sinh 1 = 1.1752 (hasil numerik sama).


(f) Panjang kurva dalam koordinat kutub: kardioid r=1+cos t. Dengan x=r cos t, y=r sin t:


\>plot2d("(1+cos(x))\*cos(x)","(1+cos(x))\*sin(x)",xmin=0,xmax=2\*pi,square=1):


![images/TugasAplikom5Zidane25030630038-217.png](images/TugasAplikom5Zidane25030630038-217.png)

\>integrate("sqrt((1+cos(x))^2+sin(x)^2)",0,2\*pi)


    8

Penjelasan: karena 2+2cos t = 4cos^2(t/2), panjang kardioid adalah 4 kali integral |cos(t/2)| dari 0 sampai 2 pi,
yaitu 8.


(g) Kurvatur. Dipilih elips (bukan lingkaran atau parabola) dan dinyatakan dengan empat representasi:


\>&kill(u,xe,ye,kt,rpol,kp) // bersihkan nama lama


    
                                     done
    

\>xe &= 2\*cos(u); ye &= sin(u);

\>kt &= trigsimp((diff(xe,u)\*diff(ye,u,2)-diff(xe,u,2)\*diff(ye,u))/(diff(xe,u)^2+diff(ye,u)^2)^(3/2)); $kt


$$-\frac{2}{\sqrt{4-3\,\cos ^2u}\,\left(3\,\cos ^2u-4\right)}$$\>kt(u=0), kt(u=pi/2)


    2
    0.25

\>function F(x,y) &= x^2/4+y^2-1


    
                                       2
                                  2   x
                                 y  + -- - 1
                                      4
    

\>Fx &= diff(F(x,y),x); Fy &= diff(F(x,y),y); Fxx &= diff(F(x,y),x,2); Fyy &= diff(F(x,y),y,2); Fxy &= diff(diff(F(x,y),x),y);

\>ki &= (Fy^2\*Fxx-2\*Fx\*Fy\*Fxy+Fx^2\*Fyy)/(Fx^2+Fy^2)^(3/2);

\>ki(x=2,y=0), ki(x=0,y=1)


    2
    0.25

\>function yk(x) &= sqrt(1-x^2/4); kk &= diff(yk(x),x,2)/(1+diff(yk(x),x)^2)^(3/2); kk(x=0)


    -0.25

\>function rpol(u) &= 1/sqrt(cos(u)^2/4+sin(u)^2) // nama rk dihindari: bentrok dengan fungsi bawaan Maxima


    
                                      1
                           -----------------------
                                             2
                                   2      cos (u)
                           sqrt(sin (u) + -------)
                                             4
    

\>kp &= (rpol(u)^2+2\*diff(rpol(u),u)^2-rpol(u)\*diff(rpol(u),u,2))/(rpol(u)^2+diff(rpol(u),u)^2)^(3/2);

\>kp(u=0), kp(u=pi/2)


    2
    0.25

Penjelasan: keempat representasi memberikan nilai kurvatur yang sama: 2 di titik (2,0) (ujung sumbu panjang, kurva
paling melengkung) dan 1/4 di titik (0,1) (ujung sumbu pendek). Pada representasi Kartesius nilainya -0.25 karena di
(0,1) kurva cekung ke bawah (y''&lt;0); besar kelengkungannya tetap 1/4. Jari-jari lingkaran oskulasi di (0,1) adalah
R=1/(1/4)=4 dengan pusat (0,-3).


\>plot2d("2\*cos(x)","sin(x)",xmin=0,xmax=2\*pi,square=1,r=5); plot2d("4\*cos(x)","-3+4\*sin(x)",xmin=0,xmax=2\*pi,\>add,color=red):


![images/TugasAplikom5Zidane25030630038-219.png](images/TugasAplikom5Zidane25030630038-219.png)

\>plot2d(["2/(4\*sin(x)^2+cos(x)^2)^(3/2)","(4\*sin(x)^2+cos(x)^2)^(3/2)/2"],0,2\*pi,color=[green,red]):


![images/TugasAplikom5Zidane25030630038-220.png](images/TugasAplikom5Zidane25030630038-220.png)

Gambar pertama menunjukkan elips (hitam) dan lingkaran oskulasinya di titik (0,1) (merah) yang menyinggung elips
dengan baik di sekitar titik tersebut. Gambar kedua menunjukkan kurva kurvatur (hijau) dan kurva jari-jari
kelengkungan (merah) terhadap t: kurvatur maksimum 2 di t=0 dan t=pi, serta minimum 1/4 di t=pi/2 dan t=3pi/2.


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
* 6. Barisan dan Deret


*** 6.1 Uraian Materi


Barisan adalah fungsi yang daerah asalnya bilangan asli, ditulis a_1, a_2, a_3, ... atau (a_n). Barisan konvergen ke L
jika a_n mendekati L untuk n menuju tak hingga; jika tidak, barisan divergen. Barisan monoton dan terbatas selalu
konvergen.


Deret adalah jumlah suku-suku barisan. Jumlah parsial ke-n adalah S_n = a_1+...+a_n. Deret konvergen jika barisan
jumlah parsial (S_n) konvergen, dan jumlah deret adalah limitnya. Syarat perlu kekonvergenan: a_n menuju 0 (jika
tidak, deret pasti divergen).


Deret dan uji kekonvergenan yang penting:
- Deret geometri: jumlah a r^k (k mulai 0) konvergen ke a/(1-r) jika |r|&lt;1, dan divergen jika |r|&gt;=1.


- Deret harmonik jumlah 1/k divergen; deret-p jumlah 1/k^p konvergen jika p&gt;1 dan divergen jika p&lt;=1.


- Uji rasio: jika limit |a_(k+1)/a_k| = rho, deret konvergen untuk rho&lt;1 dan divergen untuk rho&gt;1.


- Uji deret selang-seling (Leibniz): jika a_k turun menuju 0, maka jumlah (-1)^k a_k konvergen.


- Deret teleskopik: suku-suku yang berurutan saling menghapus sehingga jumlah parsialnya dapat dicari dengan mudah.


Deret Taylor menyatakan fungsi sebagai deret pangkat di sekitar titik a, yang menghampiri fungsi dengan polinomial.
Deret Taylor di sekitar a=0 disebut deret Maclaurin.


*** 6.2 Barisan dan Deret di EMT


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

*** 6.3 Iterasi dan Barisan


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


![images/TugasAplikom5Zidane25030630038-221.png](images/TugasAplikom5Zidane25030630038-221.png)

Silakan Anda coba-coba, dengan tabungan minimal berapa agar tidak akan habis diambil oleh
bank dengan ketentuan bunga dan biaya administrasi seperti di atas.


Berikut adalah perhitungan minimal tabungan agar aman di bank dengan bunga sebesar r dan
biaya administrasi a, pajak bunga 20%.


\>$solve(0.8\*r\*A-a,A), $% with [r=0.005, a=10] 


$$\left[ A=\frac{5\,a}{4\,r} \right] $$$$\left[ A=2500.0 \right] $$Berikut didefinisikan fungsi untuk menghitung saldo tabungan, kemudian dilakukan iterasi.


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


\>$'(1+sqrt(5))/2=float((1+sqrt(5))/2)


$$\frac{\sqrt{5}+1}{2}=1.618033988749895$$\>plot2d(sequence("x[n-1]+x[n-2]",[1,1],250)^(1/(1:250))):


![images/TugasAplikom5Zidane25030630038-225.png](images/TugasAplikom5Zidane25030630038-225.png)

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

*** 6.4 Spiral Theodorus


image: Spiral_of_Theodorus.png


Spiral Theodorus (spiral segitiga siku-siku) dapat digambar secara rekursif. Rumus
rekursifnya adalah:


yang menghasilkan barisan bilangan kompleks.


\>function g(n) := 1+I/sqrt(n)


Rekursinya dapat dijalankan sebanyak 17 untuk menghasilkan barisan 17 bilangan kompleks,
kemudian digambar bilangan-bilangan kompleksnya.


\>x=sequence("g(n-1)\*x[n-1]",1,17); plot2d(x,r=3.5); textbox(latex("Spiral\\ Theodorus"),0.4):


![images/TugasAplikom5Zidane25030630038-226.png](images/TugasAplikom5Zidane25030630038-226.png)

Selanjutnya dihubungan titik 0 dengan titik-titik kompleks tersebut menggunakan loop.


\>for i=1:cols(x); plot2d([0,x[i]],\>add); end:


![images/TugasAplikom5Zidane25030630038-227.png](images/TugasAplikom5Zidane25030630038-227.png)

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


![images/TugasAplikom5Zidane25030630038-228.png](images/TugasAplikom5Zidane25030630038-228.png)

*** 6.5 Kekonvergenan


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

*** 6.6 Iterasi menggunakan Loop yang ditulis Langsung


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
\>   plot2d(v,logplot=1); textbox(latex(&log(n)),x=0.5):


![images/TugasAplikom5Zidane25030630038-229.png](images/TugasAplikom5Zidane25030630038-229.png)

\>A =[0.5,0.2;0.7,0.1]; b=[2;2]; ...  
\>   x=[1;1]; repeat xnew=A.x-b; until all(xnew~=x); x=xnew; end; ...  
\>   x,


         -7.09677 
         -7.74194 

*** 6.7 Iterasi di dalam Fungsi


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


![images/TugasAplikom5Zidane25030630038-230.png](images/TugasAplikom5Zidane25030630038-230.png)

Dari gambar di atas terlihat bahwa kekonvergenan iterasinya semakin lambat, untuk nilai awal
semakin besar, namun penambahnnya tidak kontinu. Kita dapat menemukan kapan maksimum
iterasinya bertambah.


\>hasil[1:10]


    [4,  5,  5,  5,  5,  5,  6,  6,  6,  6]

\>x[nonzeros(differences(hasil))]


    [1.5,  2,  3.4,  6.6]

maksimum iterasi sampai konvergen meningkat pada saat nilai awalnya 1.5, 2, 3.4, dan 6.6.


Contoh berikutnya adalah metode Newton pada polinomial kompleks berderajat 3.


\>p &= x^3-1; newton &= x-p/diff(p,x); $newton


$$x-\frac{x^3-1}{3\,x^2}$$Selanjutnya didefinisikan fungsi untuk melakukan iterasi (aslinya 10 kali).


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


![images/TugasAplikom5Zidane25030630038-232.png](images/TugasAplikom5Zidane25030630038-232.png)

*** 6.8 Iterasi Simbolik


Seperti sudah dibahas sebelumnya, untuk menghasilkan barisan ekspresi simbolik dengan Maxima
dapat digunakan fungsi makelist().


\>&powerdisp:true // untuk menampilkan deret pangkat mulai dari suku berpangkat terkecil


    
                                     true
    

\>deret &= makelist(taylor(exp(x),x,0,k),k,1,3); $deret // barisan deret Taylor untuk e^x


$$\left[ 1+x , 1+x+\frac{x^2}{2} , 1+x+\frac{x^2}{2}+\frac{x^3}{6}
  \right] $$Untuk mengubah barisan deret tersebut menjadi vektor string di EMT digunakan fungsi
mxm2str(). Selanjutnya, vektor string/ekspresi hasilnya dapat digambar seperti menggambar
vektor eskpresi pada EMT.


\>plot2d("exp(x)",0,3); // plot fungsi aslinya, e^x

\>plot2d(mxm2str("deret"),\>add,color=4:6): // plot ketiga deret taylor hampiran fungsi tersebut


![images/TugasAplikom5Zidane25030630038-234.png](images/TugasAplikom5Zidane25030630038-234.png)

Selain cara di atas dapat juga dengan cara menggunakan indeks pada vektor/list yang
dihasilkan.


\>$deret[3]


$$1+x+\frac{x^2}{2}+\frac{x^3}{6}$$\>plot2d(["exp(x)",&deret[1],&deret[2],&deret[3]],0,3,color=1:4):


![images/TugasAplikom5Zidane25030630038-236.png](images/TugasAplikom5Zidane25030630038-236.png)

\>$sum(sin(k\*x)/k,k,1,5)


$$\sin x+\frac{\sin \left(2\,x\right)}{2}+\frac{\sin \left(3\,x
 \right)}{3}+\frac{\sin \left(4\,x\right)}{4}+\frac{\sin \left(5\,x
 \right)}{5}$$Berikut adalah cara menggambar kurva


\>plot2d(&sum(sin((2\*k+1)\*x)/(2\*k+1),k,0,20),0,2pi):


![images/TugasAplikom5Zidane25030630038-238.png](images/TugasAplikom5Zidane25030630038-238.png)

Hal serupa juga dapat dilakukan dengan menggunakan matriks, misalkan kita akan menggambar
kurva


\>x=linspace(0,2pi,1000); k=1:100; y=sum(sin(k\*x')/k)'; plot2d(x,y):


![images/TugasAplikom5Zidane25030630038-239.png](images/TugasAplikom5Zidane25030630038-239.png)

*** 6.9 Tabel Fungsi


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

![images/TugasAplikom5Zidane25030630038-240.png](images/TugasAplikom5Zidane25030630038-240.png)

\>$'sum(k, k, 1, n) = factor(ev(sum(k, k, 1, n),simpsum=true)) // simpsum:menghitung deret secara simbolik


$$\sum_{k=1}^{n}{k}=\frac{n\,\left(1+n\right)}{2}$$\>$'sum(1/(3^k+k), k, 0, inf) = factor(ev(sum(1/(3^k+k), k, 0, inf),simpsum=true))


$$\sum_{k=0}^{\infty }{\frac{1}{k+3^{k}}}=\sum_{k=0}^{\infty }{\frac{
 1}{k+3^{k}}}$$Di sini masih gagal, hasilnya tidak dihitung.


\>$'sum(1/x^2, x, 1, inf)= ev(sum(1/x^2, x, 1, inf),simpsum=true) // ev: menghitung nilai ekspresi


$$\sum_{x=1}^{\infty }{\frac{1}{x^2}}=\frac{\pi^2}{6}$$\>$'sum((-1)^(k-1)/k, k, 1, inf) = factor(ev(sum((-1)^(x-1)/x, x, 1, inf),simpsum=true))


$$\sum_{k=1}^{\infty }{\frac{\left(-1\right)^{-1+k}}{k}}=-\sum_{x=1
 }^{\infty }{\frac{\left(-1\right)^{x}}{x}}$$Di sini masih gagal, hasilnya tidak dihitung.


\>$'sum((-1)^k/(2\*k-1), k, 1, inf) = factor(ev(sum((-1)^k/(2\*k-1), k, 1, inf),simpsum=true))


$$\sum_{k=1}^{\infty }{\frac{\left(-1\right)^{k}}{-1+2\,k}}=\sum_{k=1
 }^{\infty }{\frac{\left(-1\right)^{k}}{-1+2\,k}}$$\>$ev(sum(1/n!, n, 0, inf),simpsum=true)


$$\sum_{n=0}^{\infty }{\frac{1}{n!}}$$Di sini masih gagal, hasilnya tidak dihitung, harusnya hasilnya e.


\>&assume(abs(x)<1); $'sum(a\*x^k, k, 0, inf)=ev(sum(a\*x^k, k, 0, inf),simpsum=true), &forget(abs(x)<1);


$$a\,\sum_{k=0}^{\infty }{x^{k}}=\frac{a}{1-x}$$Deret geometri tak hingga, dengan asumsi rasional antara -1 dan 1.


\>$'sum(x^k/k!,k,0,inf)=ev(sum(x^k/k!,k,0,inf),simpsum=true)


$$\sum_{k=0}^{\infty }{\frac{x^{k}}{k!}}=\sum_{k=0}^{\infty }{\frac{x
 ^{k}}{k!}}$$\>$limit(sum(x^k/k!,k,0,n),n,inf)


$$\lim_{n\rightarrow \infty }{\sum_{k=0}^{n}{\frac{x^{k}}{k!}}}$$\>function d(n) &= sum(1/(k^2-k),k,2,n); $'d(n)=d(n)


$$d\left(n\right)=\sum_{k=2}^{n}{\frac{1}{-k+k^2}}$$\>$d(10)=ev(d(10),simpsum=true)


$$\sum_{k=2}^{10}{\frac{1}{-k+k^2}}=\frac{9}{10}$$\>$d(100)=ev(d(100),simpsum=true)


$$\sum_{k=2}^{100}{\frac{1}{-k+k^2}}=\frac{99}{100}$$*** 6.10 Deret Taylor


Deret Taylor suatu fungsi f yang diferensiabel sampai tak hingga di sekitar x=a adalah:


\>$'e^x =taylor(exp(x),x,0,10) // deret Taylor e^x di sekitar x=0, sampai suku ke-11


$$e^{x}=1+x+\frac{x^2}{2}+\frac{x^3}{6}+\frac{x^4}{24}+\frac{x^5}{120
 }+\frac{x^6}{720}+\frac{x^7}{5040}+\frac{x^8}{40320}+\frac{x^9}{
 362880}+\frac{x^{10}}{3628800}$$\>$'log(x)=taylor(log(x),x,1,10)// deret log(x) di sekitar x=1


$$\log x=-1-\frac{\left(-1+x\right)^2}{2}+\frac{\left(-1+x\right)^3}{
 3}-\frac{\left(-1+x\right)^4}{4}+\frac{\left(-1+x\right)^5}{5}-
 \frac{\left(-1+x\right)^6}{6}+\frac{\left(-1+x\right)^7}{7}-\frac{
 \left(-1+x\right)^8}{8}+\frac{\left(-1+x\right)^9}{9}-\frac{\left(-1
 +x\right)^{10}}{10}+x$$*** 6.11 Latihan Barisan dan Deret


Soal-soal berikut bertipe sama dengan soal pada buku Kalkulus. Setiap soal ditulis dalam LaTeX, diselesaikan dengan
EMT, dan hasilnya dijelaskan.


Soal 1 (limit barisan):


\>&kill(n,k,x) // pastikan variabel simbolik masih bebas


    
                                     done
    

\>$showev('limit((3\*n^2+1)/(n^2+2\*n),n,inf))


$$\lim_{n\rightarrow \infty }{\frac{1+3\,n^2}{2\,n+n^2}}=3$$\>$showev('limit((1+2/n)^n,n,inf))


$$\lim_{n\rightarrow \infty }{\left(1+\frac{2}{n}\right)^{n}}=e^2$$\>$showev('limit(n^(1/n),n,inf))


$$\lim_{n\rightarrow \infty }{n^{\frac{1}{n}}}=1$$\>$showev('limit(sin(n)/n,n,inf))


$$\lim_{n\rightarrow \infty }{\frac{\sin n}{n}}=0$$\>n=[10,100,1000,10000]; (3\*n^2+1)/(n^2+2\*n)


    [2.50833,  2.94127,  2.99401,  2.9994]

\>(1+2/n)^n


    [6.19174,  7.24465,  7.37431,  7.38758]

\>exp(2)


    7.38905609893

\>n^(1/n)


    [1.25893,  1.04713,  1.00693,  1.00092]

\>sin(n)/n


    [-0.0544021,  -0.00506366,  0.00082688,  -3.05614e-05]

Penjelasan: nilai-nilai suku barisan untuk n yang semakin besar mendekati nilai limit hasil Maxima: a_n menuju 3
(pangkat tertinggi pembilang dan penyebut sama), b_n menuju e^2=7.389 (bentuk limit (1+k/n)^n = e^k), c_n menuju 1,
dan d_n menuju 0 karena |sin n|&lt;=1 dibagi n yang membesar.


Soal 2 (deret geometri dan jumlahnya):


\>$'sum((1/2)^k,k,0,inf)=ev(sum((1/2)^k,k,0,inf),simpsum=true)


$$\sum_{k=0}^{\infty }{\frac{1}{2^{k}}}=2$$\>$'sum((1/3)^k,k,0,inf)=ev(sum((1/3)^k,k,0,inf),simpsum=true)


$$\sum_{k=0}^{\infty }{\frac{1}{3^{k}}}=\frac{3}{2}$$\>k=0:60; sum(0.5^k)


    2

\>sum((1/3)^k)


    1.5

Penjelasan: dengan rumus a/(1-r), jumlahnya adalah 1/(1-1/2)=2 dan 1/(1-1/3)=3/2. Jumlah 61 suku pertama secara
numerik sudah sama dengan nilai tersebut (dalam ketelitian EMT).


Soal 3 (deret teleskopik):


\>k=1:100; sum(1/(k\*(k+1))), 100/101


    0.990099009901
    0.990099009901

\>plot2d(cumsum(1/(k\*(k+1)))):


![images/TugasAplikom5Zidane25030630038-261.png](images/TugasAplikom5Zidane25030630038-261.png)

Penjelasan: jumlah parsial ke-100 sama dengan 100/101, sesuai rumus. Karena n/(n+1) menuju 1, jumlah deretnya adalah
1. Grafik jumlah parsial naik dan mendatar mendekati 1.


Soal 4 (deret harmonik, deret-p, dan deret selang-seling):


\>k=1:1000; sum(1/k), sum(1/k^2), pi^2/6, sum((-1)^(k-1)/k), log(2)


    7.48547086055
    1.64393456668
    1.64493406685
    0.69264743056
    0.69314718056

\>plot2d(cumsum(1/k)):


![images/TugasAplikom5Zidane25030630038-262.png](images/TugasAplikom5Zidane25030630038-262.png)

Penjelasan: jumlah 1000 suku pertama deret harmonik adalah 7.485, dan terus bertambah tanpa batas (sekitar ln n +
0.5772), sehingga deret divergen. Deret 1/k^2 (p=2&gt;1) konvergen ke pi^2/6=1.6449, dan jumlah 1000 suku sudah
mendekatinya. Deret selang-seling (-1)^(k-1)/k konvergen ke ln 2 = 0.6931 (uji Leibniz).


Soal 5 (uji rasio):


\>$showev('limit(2/(k+1),k,inf))


$$2\,\left(\lim_{k\rightarrow \infty }{\frac{1}{1+k}}\right)=0$$\>&float(sum(2^k/k!,k,0,20))


    
                              7.389056098930605
    

Penjelasan: limit rasio suku berurutan adalah 0, yang kurang dari 1, sehingga deret konvergen menurut uji rasio.
Jumlahnya adalah e^2=7.389 (deret Taylor e^x di x=2); penjumlahan 21 suku pertama pada Maxima sudah memberikan nilai
tersebut.


Soal 6 (deret Taylor dan hampiran fungsi):


\>$'sin(x)=taylor(sin(x),x,0,7)


$$\sin x=x-\frac{x^3}{6}+\frac{x^5}{120}-\frac{x^7}{5040}$$\>&kill(x,k); tsin &= makelist(taylor(sin(x),x,0,2\*k+1),k,1,4); $tsin


$$\left[ x-\frac{x^3}{6} , x-\frac{x^3}{6}+\frac{x^5}{120} , x-\frac{
 x^3}{6}+\frac{x^5}{120}-\frac{x^7}{5040} , x-\frac{x^3}{6}+\frac{x^5
 }{120}-\frac{x^7}{5040}+\frac{x^9}{362880} \right] $$\>plot2d("sin(x)",-2\*pi,2\*pi,-2,2); plot2d(mxm2str("tsin"),\>add,color=4:7):


![images/TugasAplikom5Zidane25030630038-266.png](images/TugasAplikom5Zidane25030630038-266.png)

\>x=1; x-x^3/6+x^5/120-x^7/5040, sin(1)


    0.841468253968
    0.841470984808

Penjelasan: semakin banyak suku yang diambil, polinomial Taylor semakin menghampiri sin x pada selang yang semakin
lebar di sekitar 0; di luar selang itu polinomial menyimpang tajam. Di x=1 hampiran dengan 4 suku (0.8414683) sudah
sangat dekat dengan sin 1 = 0.8414710 (galat sekitar 3e-6).


## 7. Fungsi Multivariabel

*** 7.1 Uraian Materi


Fungsi dua variabel f memadankan setiap pasangan (x,y) di suatu daerah D pada bidang dengan satu bilangan z=f(x,y).
Grafiknya adalah permukaan di ruang tiga dimensi, dan kurva kontur (kurva tingkat) f(x,y)=c adalah irisan permukaan
dengan bidang mendatar z=c. Limit dan kekontinuan didefinisikan serupa dengan fungsi satu variabel, tetapi limitnya
harus sama untuk semua lintasan menuju titik tersebut.


Turunan parsial terhadap x adalah turunan f terhadap x dengan y dianggap konstan, dan sebaliknya. Gradien adalah
vektor turunan-turunan parsial yang menunjuk ke arah kenaikan tercepat dan tegak lurus terhadap kurva kontur. Bidang
singgung di (a,b) mendekati permukaan di sekitar titik tersebut.


Titik kritis adalah titik di mana f_x=f_y=0. Dengan uji turunan kedua, dihitung D = f_xx f_yy - (f_xy)^2: jika D&gt;0 dan
f_xx&gt;0 titiknya minimum lokal; jika D&gt;0 dan f_xx&lt;0 maksimum lokal; jika D&lt;0 titik pelana; jika D=0 ujinya tidak
menentukan.


Integral lipat dua dari f pada daerah R adalah limit jumlah Riemann dua dimensi, yang menyatakan volume di bawah
permukaan z=f(x,y) di atas R (jika f&gt;=0). Menurut teorema Fubini, integral lipat dua dihitung sebagai integral
berulang. Untuk daerah berbentuk lingkaran dipakai koordinat kutub dengan dA = r dr dt.


*** 7.2 Grafik Fungsi Dua Variabel


Soal: gambarlah grafik permukaan dan kurva kontur fungsi berikut.


\>plot3d("x^2+y^2",r=2):


![images/TugasAplikom5Zidane25030630038-267.png](images/TugasAplikom5Zidane25030630038-267.png)

\>plot3d("x^3+y^3-3\*x\*y",r=2):


![images/TugasAplikom5Zidane25030630038-268.png](images/TugasAplikom5Zidane25030630038-268.png)

\>z &= x^3+y^3-3\*x\*y; plot2d(z,r=2,level=[-2;-1;0;1;2;3],n=100):


    Second parameter of contour must be a vector!
    datacontour:
        contour(Z,level); 
    fcontour:
        contourcolor,contourwidth,style,outline,frame);
    Try "trace errors" to inspect local variables after errors.
    plot2d:
        =style,=outline,=frame);

Penjelasan: f berupa paraboloid (mangkuk) dengan titik terendah di titik asal dan kurva kontur berupa lingkaran-
lingkaran sepusat. Permukaan g memiliki lembah di sekitar (1,1) dan pelana di (0,0); kurva kontur bernilai 0 (daun
Descartes) memotong dirinya sendiri di titik asal, yang menandai titik pelana.


*** 7.3 Turunan Parsial


Soal: untuk g(x,y)=x^3+y^3-3xy, tentukan turunan parsial pertama dan kedua, titik kritis, dan jenisnya.


\>&kill(x,y,gx,gy,gxx,gyy,gxy,Dis) // pastikan x,y bebas


    
                                     done
    

\>function g(x,y) &= x^3+y^3-3\*x\*y


    
                                3            3
                               x  - 3 x y + y
    

\>gx &= diff(g(x,y),x); gy &= diff(g(x,y),y); &gx, &gy


    
                                     2
                                  3 x  - 3 y
    
    
                                            2
                                 - 3 x + 3 y
    

\>gxx &= diff(g(x,y),x,2); gyy &= diff(g(x,y),y,2); gxy &= diff(diff(g(x,y),x),y); &gxx, &gyy, &gxy


    
                                     6 x
    
    
                                     6 y
    
    
                                     - 3
    

\>&solve([gx=0,gy=0],[x,y])


    
                  - 1 - sqrt(3) I      - 1 + sqrt(3) I
            [[x = ---------------, y = ---------------], 
                         2                    2
         - 1 + sqrt(3) I      - 1 - sqrt(3) I
    [x = ---------------, y = ---------------], [x = 1, y = 1], 
                2                    2
    [x = 0, y = 0]]
    

\>Dis &= gxx\*gyy-gxy^2; Dis(x=0,y=0), Dis(x=1,y=1), gxx(x=1), g(1,1)


    -9
    27
    6
    -1

Penjelasan: Maxima juga memberikan dua solusi kompleks (akar pangkat tiga satuan) yang tidak dipakai; hanya (0,0) dan
(1,1) yang real. Di (0,0), D=-9&lt;0, jadi titik pelana. Di (1,1), D=27&gt;0 dan g_xx=6&gt;0, jadi minimum lokal dengan nilai
g(1,1)=-1. Ini cocok dengan gambar permukaan pada bagian 7.2.


Bidang singgung dan gradien untuk f(x,y)=x^2+y^2 di titik (1,1):


\>function f(x,y) &= x^2+y^2


    
                                    2    2
                                   x  + y
    

\>fx1 &= diff(f(x,y),x); fy1 &= diff(f(x,y),y); fx1(x=1,y=1), fy1(x=1,y=1), f(1,1)


    2
    2
    2

Penjelasan: gradien (2,2) di (1,1) menunjuk ke arah kenaikan tercepat (menjauhi titik asal). Bidang singgungnya adalah
z=2x+2y-2, yang menyinggung paraboloid di (1,1,2).


Contoh limit fungsi dua variabel yang tidak ada:


\>function h(x,y) := x\*y/(x^2+y^2)

\>h(0.001,0.001), h(0.001,0)


    0.5
    0

Penjelasan: sepanjang garis y=x nilainya selalu 1/2, sedangkan sepanjang sumbu x nilainya 0. Karena nilai limit
bergantung pada lintasan, limit tersebut tidak ada.


*** 7.4 Integral Lipat Dua


Soal 1: hitung integral lipat dua pada persegi panjang [0,1] x [0,2].


\>&integrate(integrate(x\*y+x^2,y,0,2),x,0,1)


    
                                      5
                                      -
                                      3
    

Penjelasan: integral dalam dihitung terlebih dahulu terhadap y (x dianggap konstan), kemudian hasilnya diintegralkan
terhadap x. Hasil Maxima adalah 5/3 = 1.6667.


Soal 2: daerah bukan persegi panjang, yaitu 0&lt;=y&lt;=x, 0&lt;=x&lt;=1. Hasilnya harus sama jika urutan integrasi ditukar
(0&lt;=y&lt;=1, y&lt;=x&lt;=1).


\>&integrate(integrate(x^2+y^2,y,0,x),x,0,1)


    
                                      1
                                      -
                                      3
    

\>&integrate(integrate(x^2+y^2,x,y,1),y,0,1)


    
                                      1
                                      -
                                      3
    

Penjelasan: kedua urutan integrasi memberikan 1/3, sesuai teorema Fubini. Daerahnya adalah segitiga dengan titik sudut
(0,0), (1,0), dan (1,1).


Soal 3: integral lipat dua pada daerah yang dibatasi dua kurva, y=x^2 dan y=x:


\>&integrate(integrate(x\*y,y,x^2,x),x,0,1)


    
                                      1
                                      --
                                      24
    

\>1/24


    0.0416666666667

Penjelasan: titik potong kedua kurva adalah x=0 dan x=1, dan pada selang itu y=x berada di atas y=x^2. Integral
dalamnya (x(x^2-x^4)/2) diintegralkan terhadap x dari 0 sampai 1 dan hasilnya 1/24.


*** 7.5 Aplikasi


Aplikasi 1 (volume): tentukan volume di bawah permukaan z=4-x^2-y^2 dan di atas persegi [0,1] x [0,1].


\>&integrate(integrate(4-x^2-y^2,y,0,1),x,0,1)


    
                                      10
                                      --
                                      3
    

\>10/3


    3.33333333333

Aplikasi 2 (koordinat kutub): volume benda di bawah paraboloid z=4-x^2-y^2 dan di atas bidang xy (daerah x^2+y^2&lt;=4).


\>&kill(r,u); &integrate(integrate((4-r^2)\*r,r,0,2),u,0,2\*%pi)


    
                                     8 pi
    

\>8\*pi


    25.1327412287

\>plot3d("4-x^2-y^2",r=2):


![images/TugasAplikom5Zidane25030630038-269.png](images/TugasAplikom5Zidane25030630038-269.png)

Penjelasan: pada koordinat kutub, dA = r dr dt dan daerahnya menjadi persegi panjang 0&lt;=r&lt;=2, 0&lt;=t&lt;=2 pi. Volumenya 8
pi = 25.13. Dengan koordinat Kartesius perhitungannya jauh lebih rumit.


Aplikasi 3 (massa lamina): lamina berbentuk persegi satuan dengan kepadatan massa (x+y) satuan massa per satuan luas.


\>&integrate(integrate(x+y,y,0,1),x,0,1)


    
                                      1
    

Penjelasan: massa lamina adalah integral lipat dua dari fungsi kepadatan pada daerah lamina, hasilnya 1 satuan massa.


*** 7.6 Latihan Fungsi Multivariabel


Latihan 1: tentukan titik ekstrem fungsi


\>function f(x,y) &= x^2+x\*y+y^2-3\*x-6\*y


    
                                  2                2
                         - 3 x + x  - 6 y + x y + y
    

\>&solve([diff(f(x,y),x)=0,diff(f(x,y),y)=0],[x,y])


    
                               [[x = 0, y = 3]]
    

\>f(0,3)


    -9

Penjelasan: sistem persamaan linear dari turunan-turunan parsial memberikan satu titik kritis (0,3). Karena D=3&gt;0 dan
f_xx=2&gt;0, titik tersebut adalah minimum lokal (sekaligus minimum global karena f berbentuk mangkuk) dengan nilai -9.


Latihan 2: volume belahan bola jari-jari 1, yaitu volume di bawah z = sqrt(1-x^2-y^2) di atas cakram satuan:


\>&kill(r,u); &integrate(integrate(sqrt(1-r^2)\*r,r,0,1),u,0,2\*%pi)


    
                                     2 pi
                                     ----
                                      3
    

\>2\*pi/3


    2.09439510239

\>plot3d("sqrt(1-x^2-y^2)",r=1):


    Illegal value NAN in : operator.
    ticks:
        res=(round(a/tick1,0):round(b/tick1,0))*tick1;
    %frametick:
        ti=ticks(h1,h2,n=2);
    %frameticks:
        %frametick(of[5],of[6],f[1],f[4],f[5],f[1],f[4],f[6],xz,yz,zz ...
    framedsolid:
        %frameticks(frame,sframe,xlabel,ylabel,zlabel,fr); 
    f3dplot:
        cplevel=cplevel,cpdelta=cpdelta);
    Try "trace errors" to inspect local variables after errors.
    plot3d:
        =cp,=cplevel,=cpcolor,=cpdelta);

Penjelasan: volume belahan bola berjari-jari R adalah (2/3) pi R^3, untuk R=1 sama dengan 2 pi/3 = 2.0944, sesuai
hasil integral lipat dua dalam koordinat kutub.


Latihan 3 (untuk dikerjakan lebih lanjut): carilah fungsi dua variabel lain dari buku Kalkulus, gambarlah grafik dan
kurva kontur, tentukan titik kritis dan jenisnya, serta hitung integral lipat dua pada suatu daerah.


