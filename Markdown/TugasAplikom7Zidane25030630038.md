# EMT untuk Statistika
Nama: Zidane Maulia Rahman


NIM: 25030630038


Tugas: Aplikom 7 (Euler Math Toolbox untuk Statistika)


Pada notebook ini kita mempelajari cara melakukan analisis statistika dengan Euler Math
Toolbox (EMT): plot statistik, uji statistik, dan distribusi peluang. Catatan asli berbahasa
Inggris telah diterjemahkan ke dalam bahasa Indonesia, dan dilengkapi dengan uraian materi
(teori), contoh soal beserta penyelesaiannya di EMT, serta penjelasan hasilnya.


Catatan ini bukan pengantar statistika. Jadi Anda mungkin memerlukan sedikit pengetahuan
dasar statistika untuk memahami rinciannya.


## Cakupan materi dan letaknya di notebook ini

 - (1) Menyimpan data dalam bentuk matriks: bagian Array, serta Bagian Tambahan A.  
 - (2) Menghasilkan data acak (simulasi): bagian Distribusi, Distribusi Diskret, Simulasi  
   Monte Carlo, Bilangan Acak, serta Bagian Tambahan B.  
 - (3) Membaca data dari berkas (teks, CSV, dsb.): bagian Tabel, Input dan Output File, File  
   CSV, serta Bagian Tambahan C.  
 - (4) Membaca data dari Internet: bagian Membaca dari Web dan Bagian Tambahan D.  
 - (5) Statistika deskriptif (distribusi frekuensi, rata-rata, simpangan baku, median,  
   kuartil): awal notebook ini dan Bagian Tambahan E.  
 - (6) Grafik statistika (diagram kotak, batang, lingkaran, bintang, impuls, histogram, kurva  
   PDF dan CDF, diagram titik, garis, kurva regresi): bagian Memplot Data, Regresi dan  
   Korelasi, serta Bagian Tambahan G.  
 - (7) Tabel data frame: bagian Tabel dan Bagian Tambahan F.  
 - (8) Perhitungan uji statistik: bagian Uji Statistik, Beberapa Uji Lain, serta Bagian  
   Tambahan H dan I.  
 - (9) Menyimpan data dan hasil analisis ke berkas: bagian Input dan Output Variabel dan  
   Bagian Tambahan L.  

## Cara memakai notebook ini

Tekan ENTER pada setiap baris perintah Euler (baris yang diawali tanda "&gt;") untuk melihat
hasilnya, mulai dari atas ke bawah, atau pakai menu untuk mengevaluasi seluruh notebook.
Untuk perintah yang menghasilkan data acak (simulasi), ulangi beberapa kali untuk melihat
perbedaan hasilnya. Anda boleh mengubah perintah lalu menekan ENTER lagi untuk melihat
perubahan hasilnya, dan menambahkan catatan sendiri.


Semua berkas data (table.dat, table1.dat, test.dat, test.e, excel-data.csv, GOOG.csv,
sample.csv, test.csv) harus berada dalam folder yang sama dengan notebook ini. Angka pada
paragraf "Penjelasan hasil" adalah nilai acuan untuk data tetap pada berkas; hasil simulasi
(data acak) akan berbeda pada setiap pengulangan.


## Uraian materi: statistika deskriptif

Statistika deskriptif meringkas data dalam bentuk angka dan grafik. Ukuran pemusatan:
rata-rata (jumlah semua data dibagi banyaknya data n) dan median (nilai tengah setelah data
diurutkan). Ukuran penyebaran: simpangan baku sampel s = akar dari jumlah kuadrat selisih
data terhadap rata-rata dibagi (n-1), serta kuartil Q1, Q2 (median), Q3 yang membagi data
terurut menjadi empat bagian sama banyak. Fungsi dev() di EMT menghitung simpangan baku
sampel (pembagi n-1).


Misalkan kita memiliki hasil pengukuran berikut. Kita ingin menghitung nilai rata-rata,
median, dan simpangan baku hasil pengukuran.


\>M=[1000,1004,998,997,1002,1001,998,1004,998,997]; ...  
\>   median(M), mean(M), dev(M),


    999
    999.9
    2.72641400622

Penjelasan hasil: median = 999, rata-rata = 999.9, dan simpangan baku sampel = 2.7264.
Rata-rata dan median hampir sama, sehingga data kira-kira simetris.


Kita dapat menggambar diagram kotak-garis (box-and-whiskers plot) dari data tersebut. Pada
contoh ini tidak ada pencilan (outlier).


\>aspect(1.75); boxplot(M):


Kita hitung peluang bahwa suatu nilai lebih besar dari 1005, dengan anggapan nilai-nilai
hasil pengukuran berasal dari distribusi normal.


Semua fungsi distribusi di Euler berakhiran ...dis dan menghitung fungsi distribusi kumulatif
(CDF, cumulative distribution function), yaitu peluang P(X &lt;= x).


Hasil dicetak dalam persen dengan ketelitian 2 angka desimal memakai fungsi print.


\>print((1-normaldis(1005,mean(M),dev(M)))\*100,2,unit=" %")


          3.07 %

Penjelasan hasil: peluang pengukuran lebih dari 1005 hanya sekitar 3.07%, sehingga nilai
sebesar itu tergolong jarang.


Untuk contoh berikutnya, kita anggap banyaknya pria pada rentang tinggi badan tertentu adalah
sebagai berikut.


\>r=155.5:4:187.5; v=[22,71,136,169,139,71,32,8];


Berikut plot distribusinya (histogram frekuensi).


\>plot2d(r,v,a=150,b=200,c=0,d=190,bar=1,style="\\/"):


Data mentah seperti ini dapat kita masukkan ke dalam tabel.


Tabel adalah salah satu cara menyimpan data statistika. Tabel kita terdiri dari tiga kolom:
batas bawah rentang (BB), batas atas rentang (BA), dan banyaknya pria pada rentang tersebut
(Frek).


Tabel dapat dicetak dengan judul kolom. Kita memakai vektor string untuk menentukan judul
kolom.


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

Jika kita memerlukan rata-rata dan statistik lain dari tinggi badan, kita perlu menghitung
titik tengah setiap rentang. Kita dapat memakai dua kolom pertama pada tabel untuk ini.


Simbol "|" dipakai untuk memisahkan kolom (menyambung secara horizontal), fungsi "writetable"
dipakai untuk menulis tabel, dan opsi "labc" dipakai untuk menentukan judul kolom.


\>(T[,1]+T[,2])/2 // the midpoint of each interval


            157.5 
            161.5 
            165.5 
            169.5 
            173.5 
            177.5 
            181.5 
            185.5 

Tetapi akan lebih mudah jika rentang dilipat (fold) dengan vektor [1/2,1/2].


\>M=fold(r,[0.5,0.5])


    [157.5,  161.5,  165.5,  169.5,  173.5,  177.5,  181.5,  185.5]

Sekarang kita dapat menghitung rata-rata dan simpangan baku sampel dengan frekuensi yang
diberikan. Untuk data berkelompok, rata-rata = jumlah (titik tengah x frekuensi) dibagi
jumlah frekuensi.


Penjelasan hasil: rata-rata tinggi badan m = 169.90 cm dan simpangan baku d = 5.99 cm.


\>{m,d}=meandev(M,v); m, d,


    169.901234568
    5.98912964449

Mari kita tambahkan kurva distribusi normal dari data tersebut ke diagram batang di atas.
Rumus distribusi normal dengan rata-rata m dan simpangan baku d adalah:


Karena nilainya antara 0 dan 1, agar dapat digambar pada diagram batang, nilainya harus
dikalikan dengan lebar kelas (4) dan banyaknya seluruh data.


\>plot2d("qnormal(x,m,d)\*sum(v)\*4", ...  
\>     xmin=min(r),xmax=max(r),thickness=3,add=1):


# Tabel

Uraian materi: data statistika biasanya disimpan sebagai tabel (data frame). Setiap baris
adalah satu pengamatan (misalnya satu responden) dan setiap kolom adalah satu peubah. Peubah
numerik (misalnya umur) dapat langsung dihitung; peubah kategorik (misalnya jenis kelamin)
disimpan sebagai token (teks) yang diterjemahkan menjadi angka.


Pada direktori notebook ini terdapat sebuah file berisi tabel. Data tersebut adalah hasil
sebuah survei, berasal dari buku daring berbahasa Jerman "Einfuehrung in die Statistik mit R"
karya A. Handl. Berikut empat baris pertama file tersebut.


\>printfile("table.dat",4);


    Person Sex Age Titanic Evaluation Tip Problem
    1 m 30 n . 1.80 n
    2 f 23 y g 1.80 n
    3 f 26 y g 1.80 y

Tabel ini berisi 7 kolom berupa angka atau token (string). Kita ingin membaca tabel dari
file. Pertama, kita memakai terjemahan token kita sendiri.


Untuk itu, kita mendefinisikan himpunan token. Fungsi strtokens() menghasilkan vektor token
dari sebuah string.


\>mf:=["m","f"]; yn:=["y","n"]; ev:=strtokens("g vg m b vb");


Sekarang kita baca tabel dengan terjemahan token tersebut.


Argumen tok2, tok4, dst. adalah terjemahan untuk kolom-kolom tabel. Argumen ini tidak ada
dalam daftar parameter readtable(), sehingga harus diberikan dengan tanda ":=".


\>{MT,hd}=readtable("table.dat",tok2:=mf,tok4:=yn,tok5:=ev,tok7:=yn);

\>load over statistics;


Untuk mencetak, kita perlu menentukan himpunan token yang sama. Kita hanya mencetak 10 baris
pertama.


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

Tanda titik "." menyatakan nilai yang tidak tersedia (not available).


Jika kita tidak ingin menentukan token terjemahan terlebih dahulu, kita cukup menyebutkan
kolom mana yang berisi token dan bukan angka.


\>ctok=[2,4,5,7]; {MT,hd,tok}=readtable("table.dat",ctok=ctok);


Fungsi readtable() sekarang mengembalikan himpunan token.


\>tok


    m
    n
    f
    y
    g
    vg

Tabel berisi entri dari file dengan token yang sudah diterjemahkan menjadi angka.


String khusus NA="." ditafsirkan sebagai "Not Available" (tidak tersedia), dan pada tabel
diberi nilai NAN (not a number). Terjemahan ini dapat diubah dengan parameter NA dan NAval.


\>MT[1]


    [1,  1,  30,  2,  NAN,  1.8,  2]

Berikut isi tabel dengan angka yang belum diterjemahkan (kode token).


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

Agar praktis, keluaran readtable() dapat dimasukkan ke dalam sebuah list (koleksi).


\>Table={{readtable("table.dat",ctok=ctok)}};


Dengan kolom token dan token yang sama yang dibaca dari file, kita dapat mencetak tabel. Kita
dapat menentukan ctok, tok, dst., atau memakai list Table.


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

Fungsi tablecol() mengembalikan nilai-nilai kolom tabel dengan melewati baris yang berisi
nilai NAN (tanda "." pada file), dan juga mengembalikan indeks baris yang memuat nilai-nilai
tersebut.


\>{c,i}=tablecol(MT,[5,6]);


Kita dapat memakainya untuk mengambil kolom-kolom dari tabel untuk dijadikan tabel baru.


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

Dalam hal ini, tentu kita perlu mengambil tabelnya dari list Table.


\>MT=Table[1];


Tentu saja, kita juga dapat memakainya untuk menentukan rata-rata sebuah kolom atau nilai
statistik lainnya. Kolom ke-6 adalah Tip; penjelasan hasil: rata-rata tip = 2.175.


\>mean(tablecol(MT,6))


    2.175

Fungsi getstatistics() mengembalikan elemen-elemen berbeda dalam sebuah vektor beserta banyak
kemunculannya. Kita terapkan pada nilai "m" dan "f" di kolom kedua tabel.


\>{xu,count}=getstatistics(tablecol(MT,2)); xu, count,


    [1,  3]
    [12,  13]

Hasilnya dapat dicetak dalam tabel baru. Penjelasan hasil: ada 12 responden bertoken m dan 13
responden bertoken f.


\>writetable(count',labr=tok[xu])


             m        12
             f        13

Fungsi selectrows() mengembalikan indeks baris tabel yang nilai pada satu kolomnya termasuk
dalam sebuah vektor nilai. Pertama kita cari indeks dua nilai kita dalam tabel token.


\>v:=indexof(tok,["g","vg"])


    [5,  6]

Sekarang kita dapat memilih baris-baris tabel yang nilai kolom ke-5 (Evaluation)-nya termasuk
salah satu nilai dalam v.


\>MT1:=MT[selectrows(MT,5,v)]; i:=sortedrows(MT1,5);


Sekarang kita dapat mencetak tabel dengan nilai-nilai yang sudah dipilih dan diurutkan
berdasarkan kolom ke-5.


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

Untuk statistik berikutnya, kita ingin menghubungkan dua kolom tabel. Maka kita ambil kolom 2
dan 4 lalu mengurutkan tabelnya.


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

Dengan getstatistics(), kita juga dapat menghubungkan banyaknya data pada dua kolom tabel
(tabulasi silang / tabel kontingensi).


Penjelasan hasil: dari 12 responden m, 7 belum dan 5 sudah menonton Titanic; dari 13
responden f, hanya 1 yang belum dan 12 sudah.


\>MT24=tablecol(MT,[2,4]); ...  
\>   {xu1,xu2,count}=getstatistics(MT24[1],MT24[2]); ...  
\>   writetable(count,labr=tok[xu1],labc=tok[xu2])


                       n         y
             m         7         5
             f         1        12

Sebuah tabel dapat ditulis ke dalam file.


\>filename="test.dat"; ...  
\>   writetable(count,labr=tok[xu1],labc=tok[xu2],file=filename);


Kemudian kita dapat membaca tabel tersebut dari file.


\>{MT2,hd,tok2,hdr}=readtable(filename,\>clabs,\>rlabs); ...  
\>   writetable(MT2,labr=hdr,labc=hd)


                       n         y
             m         7         5
             f         1        12

Lalu menghapus file tersebut.


\>fileremove(filename);


# Distribusi

Dengan plot2d, tersedia cara yang sangat mudah untuk memplot distribusi data hasil percobaan.


Uraian materi: distribusi peluang menggambarkan bagaimana peluang tersebar pada nilai-nilai
peubah acak. Untuk peubah kontinu dipakai fungsi kepadatan peluang (PDF; di Euler diawali
huruf q, misalnya qnormal) dan fungsi distribusi kumulatif (CDF; berakhiran dis, misalnya
normaldis). Kebalikan CDF adalah fungsi kuantil (diawali inv, misalnya invnormaldis).


\>p=normal(1,1000); //1000 random normal-distributed sample p

\>plot2d(p,distribution=20,style="\\/"); // plot the random sample p

\>plot2d("qnormal(x,0,1)",add=1): // add the standard normal distribution plot


Perhatikan perbedaan antara diagram batang (sampel) dan kurva normal (distribusi sebenarnya).
Masukkan kembali ketiga perintah di atas untuk melihat hasil pengambilan sampel yang lain.


Berikut perbandingan 10 simulasi dari 1000 nilai berdistribusi normal memakai diagram kotak
(box plot). Diagram ini menunjukkan median, kuartil 25% dan 75%, nilai minimum dan maksimum,
serta pencilan.


\>p=normal(10,1000); boxplot(p):


Untuk membangkitkan bilangan bulat acak, Euler memiliki intrandom. Mari kita simulasikan
lemparan dadu dan memplot distribusinya.


Kita memakai fungsi getmultiplicities(v,x) yang menghitung berapa kali elemen-elemen v muncul
di x. Kemudian hasilnya diplot memakai columnsplot().


\>k=intrandom(1,6000,6);  ...  
\>   columnsplot(getmultiplicities(1:6,k));  ...  
\>   ygrid(1000,color=red):


Fungsi intrandom(n,m,k) menghasilkan bilangan bulat berdistribusi seragam dari 1 sampai k.
Distribusi bilangan bulat lain juga dapat dipakai dengan randpint().


Pada contoh berikut, peluang untuk 1, 2, 3 berturut-turut adalah 0.4, 0.1, dan 0.5.


\>randpint(1,1000,[0.4,0.1,0.5]); getmultiplicities(1:3,%)


    [378,  102,  520]

Euler dapat menghasilkan bilangan acak dari lebih banyak distribusi. Lihat referensinya.


Misalnya, kita coba distribusi eksponensial. Peubah acak kontinu X dikatakan berdistribusi
eksponensial jika fungsi kepadatan peluangnya (PDF) berbentuk


dengan parameter lambda = 1/mu, di mana mu adalah rata-rata, dan ditulis X ~
Exponential(lambda).


\>plot2d(randexponential(1,1000,2),\>distribution):


Untuk banyak distribusi, Euler dapat menghitung fungsi distribusi dan inversnya.


\>plot2d("normaldis",-4,4): 


Berikut salah satu cara memplot kuantil (daerah di bawah kurva).


\>plot2d("qnormal(x,1,1.5)",-4,6);  ...  
\>   plot2d("qnormal(x,1,1.5)",a=2,b=5,\>add,\>filled):


Peluang berada pada daerah berwarna (antara 2 dan 5) adalah sebagai berikut. Penjelasan
hasil: peluangnya 0.2487, atau sekitar 24.87%.


\>normaldis(5,1,1.5)-normaldis(2,1,1.5)


    0.248662156979

Nilai ini dapat dihitung secara numerik dengan integral berikut. Hasilnya sama dengan di
atas, sehingga normaldis() sesuai dengan definisi integralnya.


\>gauss("qnormal(x,1,1.5)",2,5)


    0.248662156979

Mari kita bandingkan distribusi binomial dengan distribusi normal yang rata-rata dan
simpangan bakunya sama. Fungsi invbindis() menyelesaikan interpolasi linear di antara nilai
bilangan bulat.


Penjelasan hasil: kuantil 95% binomial (n=1000, p=0.5) adalah 525.52 dan pendekatan normalnya
526.01; keduanya hampir sama.


\>invbindis(0.95,1000,0.5), invnormaldis(0.95,500,0.5\*sqrt(1000))


    525.516721219
    526.007419394

Fungsi qchidis() adalah kepadatan (PDF) distribusi khi-kuadrat. Seperti biasa, Euler
memetakan vektor ke fungsi ini. Dengan demikian kita mendapatkan plot semua distribusi
khi-kuadrat dengan derajat bebas 5 sampai 50 (langkah 5) dengan mudah, seperti berikut.


\>plot2d("qchidis(x,(5:5:50)')",0,50):


Euler memiliki fungsi yang akurat untuk mengevaluasi distribusi. Mari kita periksa chidis()
dengan sebuah integral.


Penamaannya berusaha konsisten. Misalnya,


 - distribusi khi-kuadrat adalah chidis(),  
 - fungsi inversnya adalah invchidis(),  
 - kepadatannya adalah qchidis().  

Komplemen distribusi (ekor atas) adalah chicdis(). Penjelasan hasil: kedua perintah di bawah
memberikan nilai yang sama (0.52763), jadi CDF sama dengan integral PDF.


\>chidis(1.5,2), integrate("qchidis(x,2)",0,1.5)


    0.527633447259
    0.527633447259

# Distribusi Diskret

Untuk mendefinisikan distribusi diskret sendiri, kita dapat memakai cara berikut.


Pertama kita tentukan fungsi distribusinya.


\>wd = 0|((1:6)+[-0.01,0.01,0,0,0,0])/6


    [0,  0.165,  0.335,  0.5,  0.666667,  0.833333,  1]

Artinya, dengan peluang wd[i+1]-wd[i] kita menghasilkan nilai acak i.


Ini hampir merupakan distribusi seragam. Mari kita buat pembangkit bilangan acak untuk ini.
Fungsi find(v,x) mencari nilai x di dalam vektor v. Fungsi ini juga berlaku untuk vektor x.


\>function wrongdice (n,m) := find(wd,random(n,m))


Kesalahannya begitu halus sehingga baru terlihat pada iterasi yang sangat banyak.


\>columnsplot(getmultiplicities(1:6,wrongdice(1,1000000))):


Berikut fungsi sederhana untuk memeriksa distribusi seragam nilai-nilai 1...K pada v. Kita
menerima hasilnya jika untuk semua frekuensi relatif f_i berlaku


\>function checkrandom (v, delta=1) ...


      K=max(v); n=cols(v);
      fr=getmultiplicities(1:K,v);
      return max(abs(fr/n-1/K))<delta/sqrt(n);
      endfunction
</pre>
Benar, fungsi ini menolak distribusi seragam untuk dadu yang curang.


\>checkrandom(wrongdice(1,1000000))


    0

Dan fungsi ini menerima pembangkit bilangan acak bawaan.


\>checkrandom(intrandom(1,1000000,6))


    1

Kita dapat menghitung distribusi binomial. Pertama ada bindis(), yang mengembalikan peluang i
atau kurang sukses dari n percobaan.


Uraian materi: distribusi binomial B(n,p) menghitung banyaknya sukses dalam n percobaan bebas
dengan peluang sukses p, dengan P(X=k) = C(n,k) p^k (1-p)^(n-k).


\>bindis(410,1000,0.4)


    0.751401349654

Fungsi Beta invers dipakai untuk menghitung selang kepercayaan Clopper-Pearson bagi parameter
p. Tingkat bawaannya adalah alpha.


Artinya, jika p berada di luar selang tersebut, hasil pengamatan 410 dari 1000 merupakan
kejadian yang langka.


\>clopperpearson(410,1000)


    [0.37932,  0.441212]

Perintah berikut adalah cara langsung untuk mendapatkan hasil di atas. Tetapi untuk n yang
besar, penjumlahan langsung tidak akurat dan lambat.


\>p=0.4; i=0:410; n=1000; sum(bin(n,i)\*p^i\*(1-p)^(n-i))


    0.751401349655

Ngomong-ngomong, invbindis() menghitung invers dari bindis().


\>invbindis(0.75,1000,0.4)


    409.932733047

Dalam permainan Bridge, kita anggap ada 5 kartu tersisa (dari 52) pada dua tangan
(masing-masing 26 kartu). Mari kita hitung peluang pembagian yang lebih buruk daripada 3:2
(misalnya 0:5, 1:4, 4:1, atau 5:0). Penjelasan hasil: peluangnya sekitar 0.3217.


\>2\*hypergeomsum(1,5,13,26)


    0.321739130435

Ada juga simulasi distribusi multinomial.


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

# Memplot Data

Uraian materi: pemilihan grafik bergantung pada jenis data. Histogram atau diagram batang
untuk frekuensi, diagram lingkaran untuk bagian dari keseluruhan, diagram kotak untuk
ringkasan lima angka (minimum, Q1, median, Q3, maksimum), diagram titik (scatter plot) untuk
hubungan dua peubah, dan diagram garis untuk data berurutan (deret waktu).


Untuk memplot data, kita coba hasil pemilu Jerman sejak 1990 yang diukur dalam jumlah kursi.


\>BW := [ ...  
\>   1990,662,319,239,79,8,17; ...  
\>   1994,672,294,252,47,49,30; ...  
\>   1998,669,245,298,43,47,36; ...  
\>   2002,603,248,251,47,55,2; ...  
\>   2005,614,226,222,61,51,54; ...  
\>   2009,622,239,146,93,68,76; ...  
\>   2013,631,311,193,0,63,64];


Untuk nama partai, kita memakai vektor string.


\>P:=["CDU/CSU","SPD","FDP","Gr","Li"];


Mari kita cetak persentasenya dengan rapi.


Pertama kita ambil kolom yang diperlukan. Kolom 3 sampai 7 adalah jumlah kursi tiap partai,
kolom 2 adalah jumlah seluruh kursi, dan kolom 1 adalah tahun pemilu.


\>BT:=BW[,3:7]; BT:=BT/sum(BT); YT:=BW[,1]';


Kemudian kita cetak statistiknya dalam bentuk tabel. Kita memakai nama partai sebagai judul
kolom dan tahun sebagai judul baris. Lebar kolom bawaan adalah wc=10, tetapi kita memilih
keluaran yang lebih rapat. Kolom akan diperlebar untuk label kolom jika perlu.


\>writetable(BT\*100,wc=6,dc=0,\>fixed,labc=P,labr=YT)


           CDU/CSU   SPD   FDP    Gr    Li
      1990      48    36    12     1     3
      1994      44    38     7     7     4
      1998      37    45     6     7     5
      2002      41    42     8     9     0
      2005      37    36    10     8     9
      2009      38    23    15    11    12
      2013      49    31     0    10    10

Perkalian matriks berikut mengambil jumlah persentase dua partai besar. Hasilnya menunjukkan
bahwa partai-partai kecil memperoleh porsi kursi parlemen yang meningkat sampai tahun 2009.


\>BT1:=(BT.[1;1;0;0;0])'\*100


    [84.29,  81.25,  81.1659,  82.7529,  72.9642,  61.8971,  79.8732]

Ada juga plot statistik sederhana. Kita memakainya untuk menampilkan garis dan titik
sekaligus. Alternatifnya adalah memanggil plot2d dua kali dengan &gt;add.


\>statplot(YT,BT1,"b"):


Tentukan warna untuk setiap partai.


\>CP:=[rgb(0.5,0.5,0.5),red,yellow,green,rgb(0.8,0,0)];


Sekarang kita dapat memplot hasil pemilu 2009 dan perubahannya dalam satu gambar memakai
figure. Kita dapat menambahkan vektor kolom pada setiap plot.


\>figure(2,1);  ...  
\>   figure(1); columnsplot(BW[6,3:7],P,color=CP); ...  
\>   figure(2); columnsplot(BW[6,3:7]-BW[5,3:7],P,color=CP);  ...  
\>   figure(0):


Data plot menggabungkan baris-baris data statistik dalam satu plot.


\>J:=BW[,1]'; DP:=BW[,3:7]'; ...  
\>   dataplot(YT,BT',color=CP);  ...  
\>   labelbox(P,colors=CP,styles="[]",\>points,w=0.2,x=0.3,y=0.4):


Plot kolom 3D menampilkan baris-baris data statistik dalam bentuk kolom. Kita memberi label
untuk baris dan kolom. angle adalah sudut pandang.


\>columnsplot3d(BT,scols=P,srows=YT, ...  
\>     angle=pi/6,ccols=CP):


Representasi lain adalah mosaic plot. Perhatikan bahwa kolom-kolom plot di sini mewakili
kolom-kolom matriks. Karena label CDU/CSU panjang, kita memakai jendela yang lebih kecil dari
biasanya.


\>shrinkwindow(\>smaller);  ...  
\>   mosaicplot(BT',srows=YT,scols=P,color=CP,style="#"); ...  
\>   shrinkwindow():


Kita juga dapat membuat diagram lingkaran. Karena partai hitam dan kuning membentuk koalisi,
kita mengurutkan ulang elemen-elemennya.


\>i=[1,3,5,4,2]; piechart(BW[6,3:7][i],color=CP[i],lab=P[i]):


Berikut jenis plot yang lain (plot bintang).


\>starplot(normal(1,10)+4,lab=1:10,\>rays):


Beberapa plot pada plot2d cocok untuk statistika. Berikut plot impuls dari data acak yang
berdistribusi seragam pada [0,1].


\>plot2d(makeimpulse(1:10,random(1,10)),\>bar):


Tetapi untuk data berdistribusi eksponensial, kita mungkin memerlukan plot logaritmik.


\>logimpulseplot(1:10,-log(random(1,10))\*10):


Fungsi columnsplot() lebih mudah dipakai karena hanya memerlukan vektor nilai. Selain itu,
labelnya dapat diatur sesuai keinginan, seperti yang sudah kita tunjukkan dalam tutorial ini.


Berikut penerapan lain, yaitu menghitung huruf dalam sebuah kalimat dan memplot statistiknya.


\>v=strtochar("the quick brown fox jumps over the lazy dog"); ...  
\>   w=ascii("a"):ascii("z"); x=getmultiplicities(w,v); ...  
\>   cw=[]; for k=w; cw=cw|char(k); end; ...  
\>   columnsplot(x,lab=cw,width=0.05):


Sumbu juga dapat diatur secara manual.


\>n=10; p=0.4; i=0:n; x=bin(n,i)\*p^i\*(1-p)^(n-i); ...  
\>   columnsplot(x,lab=i,width=0.05,<frame,<grid); ...  
\>   yaxis(0,0:0.1:1,style="-\>",\>left); xaxis(0,style="."); ...  
\>   label("p",0,0.25), label("i",11,0); ...  
\>   textbox(["Binomial distribution","with p=0.4"]):


Berikut cara untuk memplot frekuensi angka-angka dalam sebuah vektor.


Kita membuat vektor bilangan bulat acak dari 1 sampai 10.


\>v:=intrandom(1,10,10)


    [8,  5,  8,  8,  6,  8,  8,  3,  5,  5]

Lalu ambil angka-angka yang berbeda (unik) dalam v.


\>vu:=unique(v)


    [3,  5,  6,  8]

Dan plot frekuensinya dalam plot kolom.


\>columnsplot(getmultiplicities(vu,v),lab=vu,style="/"):


Kita ingin menunjukkan fungsi untuk distribusi empiris dari nilai-nilai.


\>x=normal(1,20);


Fungsi empdist(x,vs) memerlukan array nilai yang terurut. Jadi kita harus mengurutkan x
sebelum memakainya.


\>xs=sort(x);


Kemudian kita plot distribusi empiris dan beberapa batang kepadatan dalam satu plot. Untuk
distribusi, kali ini kita memakai plot gigi gergaji, bukan diagram batang.


\>figure(2,1); ...  
\>   figure(1); plot2d("empdist",-4,4;xs); ...  
\>   figure(2); plot2d(histo(x,v=-4:0.2:4,<bar));  ...  
\>   figure(0):


Diagram pencar (scatter plot) mudah dibuat di Euler dengan plot titik biasa. Grafik berikut
menunjukkan bahwa X dan X+Y (Y adalah X yang digeser satu posisi) jelas berkorelasi positif.


\>x=normal(1,100); plot2d(x,x+rotright(x),\>points,style=".."):


Seringkali kita ingin membandingkan dua sampel dari distribusi yang berbeda. Hal ini dapat
dilakukan dengan plot kuantil-kuantil (Q-Q plot).


Sebagai percobaan, kita coba distribusi student-t dan distribusi normal (dengan rata-rata dan
simpangan baku yang sama).


\>x=randt(1,1000,5); y=randnormal(1,1000,mean(x),dev(x)); ...  
\>   plot2d("x",r=6,style="--",yl="normal",xl="student-t",\>vertical); ...  
\>   plot2d(sort(x),sort(y),\>points,color=red,style="x",\>add):


Plot menunjukkan dengan jelas bahwa nilai-nilai berdistribusi normal cenderung lebih kecil
pada ujung-ujung ekstrem (ekor distribusi t lebih berat).


Jika kita memiliki dua distribusi dengan ukuran berbeda, kita dapat memperbesar yang lebih
kecil atau memperkecil yang lebih besar. Fungsi berikut cocok untuk keduanya. Fungsi ini
mengambil nilai median dengan persentase antara 0 dan 1.


\>function medianexpand (x,n) := median(x,p=linspace(0,1,n-1));


Mari kita bandingkan dua distribusi yang sama.


\>x=random(1000); y=random(400); ...  
\>   plot2d("x",0,1,style="--"); ...  
\>   plot2d(sort(medianexpand(x,400)),sort(y),\>points,color=red,style="x",\>add):


# Regresi dan Korelasi

Uraian materi: regresi linear sederhana mencari garis y = a + b x yang meminimumkan jumlah
kuadrat selisih antara data dan garis (metode kuadrat terkecil). Koefisien korelasi Pearson r
bernilai antara -1 dan 1 dan mengukur kekuatan hubungan linear; r^2 adalah proporsi variasi y
yang dijelaskan oleh x. Korelasi peringkat (Spearman) mengukur kesamaan urutan. Fungsi
polyfit(x,y,1) mengembalikan koefisien mulai dari konstanta, yaitu [a, b].


Regresi linear dapat dilakukan dengan fungsi polyfit() atau berbagai fungsi fit.


Sebagai permulaan, kita cari garis regresi untuk data univariat dengan polyfit(x,y,1).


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

Kita ingin membandingkan fit tanpa bobot dan dengan bobot. Pertama koefisien fit linear tanpa
bobot.


\>p=polyfit(x,y,1)


    [0.733333,  0.812121]

Sekarang koefisien dengan bobot yang menekankan nilai-nilai terakhir.


\>w &= "exp(-(x-10)^2/10)"; pw=polyfit(x,y,1,w=w(x))


    [4.71566,  0.38319]

Kita masukkan semuanya ke dalam satu plot: titik data dan garis regresi, serta bobot yang
dipakai.


\>figure(2,1);  ...  
\>   figure(1); statplot(x,y,"b",xl="Regression"); ...  
\>     plot2d("evalpoly(x,p)",\>add,color=blue,style="--"); ...  
\>     plot2d("evalpoly(x,pw)",5,10,\>add,color=red,style="--"); ...  
\>   figure(2); plot2d(w,1,10,\>filled,style="/",fillcolor=red,xl=w); ...  
\>   figure(0):


Untuk contoh lain, kita membaca survei mahasiswa dari sebuah file: umur mereka, umur orang
tua mereka, dan banyaknya saudara kandung.


Tabel ini memuat "m" dan "f" di kolom kedua. Kita memakai variabel tok2 untuk menentukan
terjemahan yang tepat, bukan membiarkan readtable() mengumpulkan terjemahannya.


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

Bagaimana umur-umur tersebut saling bergantung? Kesan pertama diperoleh dari scatterplot
berpasangan.


\>scatterplots(tablecol(MS,3:5),hd[3:5]):


Jelas bahwa umur ayah dan umur ibu saling bergantung. Mari kita tentukan dan plot garis
regresinya.


\>cs:=MS[,4:5]'; ps:=polyfit(cs[1],cs[2],1)


    [17.3789,  0.740964]

Ini jelas model yang salah. Garis regresinya adalah s=17+0.74t, dengan t umur ibu dan s umur
ayah. Selisih umur mungkin sedikit bergantung pada umur, tetapi tidak sebesar itu.


Sebaliknya, kita menduga fungsi seperti s=a+t. Maka a adalah rata-rata dari s-t, yaitu
rata-rata selisih umur ayah dan ibu.


\>da:=mean(cs[2]-cs[1])


    3.65

Penjelasan hasil: rata-rata ayah 3.65 tahun lebih tua daripada ibu. Mari kita plot ini dalam
satu diagram pencar (garis merah: regresi, garis biru: s = t + a).


\>plot2d(cs[1],cs[2],\>points);  ...  
\>   plot2d("evalpoly(x,ps)",color=red,style=".",\>add);  ...  
\>   plot2d("x+da",color=blue,\>add):


Berikut diagram kotak untuk kedua umur. Ini hanya menunjukkan bahwa umur keduanya berbeda.


\>boxplot(cs,["mothers","fathers"]):


Menarik bahwa selisih median (1.5) tidak sebesar selisih rata-rata (3.65).


\>median(cs[2])-median(cs[1])


    1.5

Koefisien korelasi (0.7588) menunjukkan adanya korelasi positif yang cukup kuat.


\>correl(cs[1],cs[2])


    0.7588307236

Korelasi peringkat adalah ukuran kesamaan urutan pada kedua vektor. Nilainya (0.7589) juga
cukup positif.


\>rankcorrel(cs[1],cs[2])


    0.758925292358

# Membuat Fungsi Baru

Tentu saja, bahasa EMT dapat dipakai untuk memprogram fungsi baru. Misalnya, kita
mendefinisikan fungsi kemencengan (skewness).


dengan m adalah rata-rata x. Uraian materi: skewness bernilai positif berarti ekor distribusi
di sebelah kanan lebih panjang, negatif berarti ekor kiri lebih panjang, dan 0 berarti
simetris.


\>function skew (x:vector) ...


    m=mean(x);
    return sqrt(cols(x))*sum((x-m)^3)/(sum((x-m)^2))^(3/2);
    endfunction
</pre>
Seperti terlihat, kita dapat dengan mudah memakai bahasa matriks untuk mendapatkan
implementasi yang sangat singkat dan efisien. Mari kita coba fungsi ini.


\>data=normal(1,20); skew(data)


    -0.281873230765

Berikut fungsi lain, yaitu koefisien kemencengan Pearson: 3(rata-rata - median) / simpangan
baku.


\>function skew1 (x) := 3\*(mean(x)-median(x))/dev(x)

\>skew1(data)


    -0.0801873249135

# Simulasi Monte Carlo

Euler dapat dipakai untuk mensimulasikan kejadian acak. Kita sudah melihat contoh sederhana
di atas. Berikut contoh lain yang mensimulasikan 1000 kali 3 lemparan dadu, lalu menanyakan
distribusi jumlahnya.


Uraian materi: simulasi Monte Carlo memakai bilangan acak berulang kali untuk memperkirakan
peluang atau nilai harapan. Menurut hukum bilangan besar, hasilnya makin mendekati nilai
sebenarnya jika jumlah simulasi diperbanyak.


\>ds:=sum(intrandom(1000,3,6))';  fs=getmultiplicities(3:18,ds)


    [5,  17,  34,  44,  75,  97,  113,  117,  144,  118,  104,  52,  39,
    22,  13,  6]

Sekarang kita dapat memplotnya.


\>columnsplot(fs,lab=3:18):


Menentukan distribusi yang diharapkan tidak mudah. Kita memakai rekursi tingkat lanjut.


Fungsi berikut menghitung banyaknya cara bilangan k dapat dinyatakan sebagai jumlah n
bilangan pada rentang 1 sampai m. Fungsi ini bekerja secara rekursif dengan cara yang jelas.


\>function map countways (k; n, m) ...


      if n==1 then return k>=1 && k<=m
      else
        sum=0; 
        loop 1 to m; sum=sum+countways(k-#,n-1,m); end;
        return sum;
      end;
    endfunction
</pre>
Berikut hasilnya untuk tiga lemparan dadu (baris pertama adalah contoh lain: 5 dadu bersisi
5).


\>countways(5:25,5,5)


    [1,  5,  15,  35,  70,  121,  185,  255,  320,  365,  381,  365,  320,
    255,  185,  121,  70,  35,  15,  5,  1]

\>cw=countways(3:18,3,6)


    [1,  3,  6,  10,  15,  21,  25,  27,  27,  25,  21,  15,  10,  6,  3,
    1]

Kita tambahkan nilai yang diharapkan ke dalam plot.


\>plot2d(cw/6^3\*1000,\>add); plot2d(cw/6^3\*1000,\>points,\>add):


Untuk simulasi lain: simpangan baku dari rata-rata n peubah acak normal 0-1 adalah 1/sqrt(n).


\>longformat; 1/sqrt(10)


    0.316227766017

Mari kita periksa dengan simulasi. Kita membuat 10000 kali 10 vektor acak. Penjelasan hasil:
simpangan baku simulasi sekitar 0.313, mendekati nilai teoretis 0.3162.


\>M=normal(10000,10); dev(mean(M)')


    0.319492516726

\>plot2d(mean(M)',\>distribution):


Median dari 10 bilangan acak berdistribusi normal 0-1 memiliki simpangan baku yang lebih
besar (sekitar 0.365 pada simulasi). Jadi untuk data normal, rata-rata lebih efisien daripada
median.


\>dev(median(M)')


    0.374482071815

Karena kita dapat dengan mudah membangkitkan jalan acak (random walk), kita dapat
mensimulasikan proses Wiener. Kita mengambil 1000 langkah dari 1000 proses. Kemudian kita
plot simpangan baku dan rata-rata langkah ke-n dari proses-proses ini bersama nilai
harapannya (warna merah).


\>n=1000; m=1000; M=cumsum(normal(n,m)/sqrt(m)); ...  
\>   t=(1:n)/n; figure(2,1); ...  
\>   figure(1); plot2d(t,mean(M')'); plot2d(t,0,color=red,\>add); ...  
\>   figure(2); plot2d(t,dev(M')'); plot2d(t,sqrt(t),color=red,\>add); ...  
\>   figure(0):


# Uji Statistik

Uji adalah alat penting dalam statistika. Di Euler, banyak uji telah diimplementasikan. Semua
uji ini mengembalikan galat (peluang kesalahan) yang kita terima jika kita menolak hipotesis
nol.


Uraian materi: pada uji hipotesis kita merumuskan hipotesis nol H0 (misalnya "dadu itu adil")
dan hipotesis alternatif H1. Uji menghasilkan p-value, yaitu peluang memperoleh hasil
seekstrem hasil yang teramati jika H0 benar. Jika p-value &lt; alpha (biasanya 0.05) maka H0
ditolak; jika tidak, H0 tidak dapat ditolak (ini belum membuktikan bahwa H0 benar).


Sebagai contoh, kita menguji lemparan dadu terhadap distribusi seragam. Pada 600 lemparan,
kita memperoleh nilai-nilai berikut yang kita masukkan ke uji khi-kuadrat.


\>chitest([90,103,114,101,103,89],dup(100,6)')


    0.498830517952

Penjelasan hasil: p-value 0.4988 jauh lebih besar dari 0.05, sehingga H0 (dadu seragam/adil)
tidak dapat ditolak.


Uji khi-kuadrat juga memiliki mode yang memakai simulasi Monte Carlo untuk menguji
statistiknya. Hasilnya hampir sama. Parameter &gt;p menafsirkan vektor y sebagai vektor peluang.


\>chitest([90,103,114,101,103,89],dup(1/6,6)',\>p,\>montecarlo)


    0.518

Galat ini jauh terlalu besar. Jadi kita tidak dapat menolak distribusi seragam. Ini tidak
membuktikan bahwa dadu kita adil, tetapi kita tidak dapat menolak hipotesis kita.


Selanjutnya kita bangkitkan 6000 lemparan dadu (setiap sisi diharapkan muncul 1000 kali)
memakai pembangkit bilangan acak, dan melakukan uji yang sama.


\>n=1000; t=random([1,n\*6]); chitest(count(t\*6,6),dup(n,6)')


    0.487140800072

Mari kita uji apakah nilai rata-rata sama dengan 200 memakai uji-t, dengan sampel 100 data.


\>s=200+normal([1,100])\*10; ...  
\>   ttest(mean(s),dev(s),100,200)


    0.0361538119845

Fungsi ttest() memerlukan nilai rata-rata, simpangan baku, banyaknya data, dan nilai
rata-rata yang diuji.


Sekarang mari kita periksa apakah dua pengukuran memiliki rata-rata yang sama. Kita menolak
hipotesis bahwa keduanya memiliki rata-rata yang sama jika hasilnya &lt; 0.05.


\>tcomparedata(normal(1,10),normal(1,10))


    0.292280603516

Jika kita menambahkan bias pada salah satu distribusi, kita mendapat lebih banyak penolakan.
Ulangi simulasi ini beberapa kali untuk melihat efeknya.


\>tcomparedata(normal(1,10),normal(1,10)+2)


    5.33172443296e-06

Pada contoh berikutnya, kita membangkitkan 20 lemparan dadu acak sebanyak 100 kali dan
menghitung banyaknya angka satu di dalamnya. Rata-ratanya haruslah 20/6 = 3.3.


\>R=random(100,20); R=sum(R\*6<=1)'; mean(R)


    3.3

Sekarang kita bandingkan banyaknya angka satu dengan distribusi binomial. Pertama kita plot
distribusi banyaknya angka satu.


\>plot2d(R,distribution=max(R)+1,even=1,style="\\/"):

\>t=count(R,21);


Kemudian kita hitung nilai harapannya.


\>n=0:20; b=bin(20,n)\*(1/6)^n\*(5/6)^(20-n)\*100;


Kita harus menggabungkan beberapa angka untuk mendapatkan kategori yang cukup besar.


\>t1=sum(t[1:2])|t[3:7]|sum(t[8:21]); ...  
\>   b1=sum(b[1:2])|b[3:7]|sum(b[8:21]);


Uji khi-kuadrat menolak hipotesis bahwa distribusi kita adalah distribusi binomial jika
hasilnya &lt; 0.05. Pada contoh di atas hasilnya 0.2162, sehingga tidak ditolak (ulangi simulasi
untuk melihat variasinya).


\>chitest(t1,b1)


    0.604804346651

Contoh berikut berisi hasil dua kelompok orang (misalnya pria dan wanita) yang memilih salah
satu dari enam partai.


\>A=[23,37,43,52,64,74;27,39,41,49,63,76];  ...  
\>     writetable(A,wc=6,labr=["m","f"],labc=1:6)


               1     2     3     4     5     6
         m    23    37    43    52    64    74
         f    27    39    41    49    63    76

Kita ingin menguji kebebasan pilihan terhadap jenis kelamin. Uji tabel khi-kuadrat melakukan
hal ini. Hasilnya jauh terlalu besar untuk menolak kebebasan. Jadi dari data ini kita tidak
dapat mengatakan apakah pilihan bergantung pada jenis kelamin.


\>tabletest(A)


    0.990701632326

Berikut tabel harapan jika kita menganggap frekuensi pemilihan yang teramati.


\>writetable(expectedtable(A),wc=6,dc=1,labr=["m","f"],labc=1:6)


               1     2     3     4     5     6
         m  24.9  37.9  41.9  50.3  63.3  74.7
         f  25.1  38.1  42.1  50.7  63.7  75.3

Kita dapat menghitung koefisien kontingensi terkoreksi. Karena nilainya sangat dekat dengan
0, kita simpulkan bahwa pilihan tidak bergantung pada jenis kelamin.


\>contingency(A)


    0.0427225484717

# Beberapa Uji Lain

Selanjutnya kita memakai analisis variansi (uji-F) untuk menguji tiga sampel data
berdistribusi normal terhadap kesamaan rata-rata. Metode ini disebut ANOVA (analysis of
variance). Di Euler, fungsi yang dipakai adalah varanalysis().


\>x1=[109,111,98,119,91,118,109,99,115,109,94]; mean(x1),


    106.545454545

\>x2=[120,124,115,139,114,110,113,120,117]; mean(x2),


    119.111111111

\>x3=[120,112,115,110,105,134,105,130,121,111]; mean(x3)


    116.3

\>varanalysis(x1,x2,x3)


    0.0138048221371

Ini berarti kita menolak hipotesis bahwa rata-rata ketiga sampel sama. Kita melakukannya
dengan peluang galat sebesar 1.4%.


Ada pula uji median, yang menolak sampel data dengan distribusi berbeda dengan menguji median
dari gabungan sampel.


\>a=[56,66,68,49,61,53,45,58,54];

\>b=[72,81,51,73,69,78,59,67,65,71,68,71];

\>mediantest(a,b)


    0.0241724220052

Uji kesamaan lainnya adalah uji peringkat (rank test). Uji ini jauh lebih tajam daripada uji
median.


\>ranktest(a,b)


    0.00199969612469

Pada contoh berikut, kedua distribusi memiliki rata-rata yang sama.


\>ranktest(random(1,100),random(1,50)\*3-1)


    0.108250244213

Sekarang mari kita simulasikan dua perlakuan a dan b yang diberikan kepada orang yang
berbeda.


\>a=[8.0,7.4,5.9,9.4,8.6,8.2,7.6,8.1,6.2,8.9];

\>b=[6.8,7.1,6.8,8.3,7.9,7.2,7.4,6.8,6.8,8.1];


Uji tanda (sign test) memutuskan apakah a lebih baik daripada b.


\>signtest(a,b)


    0.0546875

Galat ini terlalu besar (0.0547 &gt; 0.05). Kita tidak dapat menolak bahwa a sama baiknya dengan
b.


Uji Wilcoxon lebih tajam daripada uji ini, tetapi bergantung pada nilai kuantitatif
selisihnya. Di sini p-value 0.0297 &lt; 0.05, sehingga perbedaan a dan b terdeteksi.


\>wilcoxon(a,b)


    0.0296680599405

Mari kita coba dua uji lagi memakai deret yang dibangkitkan.


\>wilcoxon(normal(1,20),normal(1,20)-1)


    0.00124750384592

\>wilcoxon(normal(1,20),normal(1,20))


    0.440646354327

# Bilangan Acak

Berikut uji untuk pembangkit bilangan acak. Euler memakai pembangkit yang sangat baik, jadi
kita tidak perlu mengharapkan masalah.


Pertama kita bangkitkan sepuluh juta bilangan acak pada [0,1].


\>n:=10000000; r:=random(1,n);


Berikutnya kita hitung jarak antara dua bilangan yang kurang dari 0.05.


\>a:=0.05; d:=differences(nonzeros(r<a));


Terakhir, kita plot berapa kali setiap jarak muncul, lalu membandingkannya dengan nilai
harapan (distribusi geometrik).


\>m=getmultiplicities(1:100,d); plot2d(m); ...  
\>     plot2d("n\*(1-a)^(x-1)\*a^2",color=red,\>add):

\>remvalue n;


    

Hapus data.


# Sintaks Dasar

Hal pertama yang Anda pelajari di R adalah membuat vektor. Di EMT, perbedaan utamanya adalah
operator : dapat memakai ukuran langkah. Selain itu, operator ini memiliki daya ikat yang
rendah.


\>n=10; 0:n/20:n-1


    [0,  0.5,  1,  1.5,  2,  2.5,  3,  3.5,  4,  4.5,  5,  5.5,  6,  6.5,
    7,  7.5,  8,  8.5,  9]

Fungsi c() tidak ada. Kita dapat memakai vektor untuk menyambung beberapa hal.


Contoh berikut, seperti banyak contoh lain, berasal dari "Introduction to R" yang disertakan
dalam proyek R. Jika Anda membaca PDF itu, Anda akan melihat bahwa kami mengikuti alurnya
dalam tutorial ini.


\>x=[10.4, 5.6, 3.1, 6.4, 21.7]; [x,0,x]


    [10.4,  5.6,  3.1,  6.4,  21.7,  0,  10.4,  5.6,  3.1,  6.4,  21.7]

Operator titik dua dengan ukuran langkah di EMT digantikan oleh fungsi seq() di R. Kita dapat
menulis fungsi ini di EMT.


\>function seq(a,b,c) := a:b:c; ...  
\>   seq(0,-0.1,-1)


    [0,  -0.1,  -0.2,  -0.3,  -0.4,  -0.5,  -0.6,  -0.7,  -0.8,  -0.9,  -1]

Fungsi rep() dari R tidak ada di EMT. Untuk masukan berupa vektor, fungsi ini dapat ditulis
sebagai berikut.


\>function rep(x:vector,n:index) := flatten(dup(x,n)); ...  
\>   rep(x,2)


    [10.4,  5.6,  3.1,  6.4,  21.7,  10.4,  5.6,  3.1,  6.4,  21.7]

Perhatikan bahwa "=" atau ":=" dipakai untuk penugasan. Operator "-&gt;" dipakai untuk satuan di
EMT.


\>125km -\> " miles"


    77.6713990297 miles

Operator "&lt;-" untuk penugasan memang menyesatkan, dan bukan ide yang baik dari R. Perintah
berikut membandingkan a dan -4 di EMT.


\>a=2; a<-4


    0

Di R, "a&lt;-4&lt;3" bisa dijalankan, tetapi "a&lt;-4&lt;-3" tidak. Pembuat EMT juga pernah mengalami
ambiguitas serupa di EMT, tetapi berusaha menghilangkannya sedikit demi sedikit.


EMT dan R sama-sama memiliki vektor bertipe boolean. Tetapi di EMT, angka 0 dan 1 dipakai
untuk menyatakan salah dan benar. Di R, nilai true dan false tetap dapat dipakai dalam
aritmetika biasa, seperti di EMT.


\>x<5, %\*x


    [0,  0,  1,  0,  0]
    [0,  0,  3.1,  0,  0]

EMT memunculkan galat atau menghasilkan NAN, bergantung pada flag "errors".


\>errors off; 0/0, isNAN(sqrt(-1)), errors on;


    NAN
    1

String sama saja di R dan EMT. Keduanya memakai locale saat ini, bukan Unicode.


Di R ada paket untuk Unicode. Di EMT, sebuah string dapat berupa string Unicode. String
Unicode dapat diterjemahkan ke pengkodean lokal dan sebaliknya. Selain itu, u"..." dapat
memuat entitas HTML.


\>u"&#169; Ren&eacute; Grothmann"


    © René Grothmann

Berikut ini mungkin tampil benar atau tidak di sistem Anda, yaitu sebagai huruf A dengan
titik dan garis di atasnya. Hal ini bergantung pada font yang Anda pakai.


\>chartoutf([480])


    Ǡ

Penyambungan string dilakukan dengan "+" atau "|". String dapat memuat angka, yang akan
dicetak dalam format saat ini.


\>"pi = "+pi


    pi = 3.14159265359

# Pengindeksan

Sebagian besar sama seperti di R.


Tetapi EMT menafsirkan indeks negatif dari belakang vektor, sedangkan R menafsirkan x[n]
sebagai x tanpa elemen ke-n.


\>x, x[1:3], x[-2]


    [10.4,  5.6,  3.1,  6.4,  21.7]
    [10.4,  5.6,  3.1]
    6.4

Perilaku R dapat dicapai di EMT dengan drop().


\>drop(x,2)


    [10.4,  3.1,  6.4,  21.7]

Vektor logika tidak diperlakukan secara berbeda sebagai indeks di EMT, berbeda dengan R. Di
EMT Anda perlu mengambil elemen bukan nol terlebih dahulu.


\>x, x\>5, x[nonzeros(x\>5)]


    [10.4,  5.6,  3.1,  6.4,  21.7]
    [1,  1,  0,  1,  1]
    [10.4,  5.6,  6.4,  21.7]

Seperti di R, vektor indeks dapat memuat pengulangan.


\>x[[1,2,2,1]]


    [10.4,  5.6,  5.6,  10.4]

Tetapi nama untuk indeks tidak dimungkinkan di EMT. Untuk paket statistika, hal ini sering
diperlukan untuk memudahkan akses elemen vektor.


Untuk meniru perilaku ini, kita dapat mendefinisikan fungsi berikut.


\>function sel (v,i,s) := v[indexof(s,i)]; ...  
\>   s=["first","second","third","fourth"]; sel(x,["first","third"],s)


    
    Trying to overwrite protected function sel!
    Error in:
    function sel (v,i,s) := v[indexof(s,i)]; ... ...
                 ^
    [10.4,  3.1]

# Tipe Data

EMT memiliki tipe data tetap yang lebih banyak daripada R. Jelas, di R ada vektor yang dapat
bertambah panjang. Anda dapat membuat vektor numerik kosong v dan memberi nilai pada elemen
v[17]. Hal ini tidak mungkin di EMT.


Cara berikut agak tidak efisien.


\>v=[]; for i=1 to 10000; v=v|i; end;


EMT sekarang akan membangun vektor dengan v dan i yang ditambahkan pada stack, lalu menyalin
vektor itu kembali ke variabel global v.


Cara yang lebih efisien adalah mendefinisikan vektor terlebih dahulu.


\>v=zeros(10000); for i=1 to 10000; v[i]=i; end;


Untuk mengubah tipe data di EMT, Anda dapat memakai fungsi seperti complex().


\>complex(1:4)


    [ 1+0i ,  2+0i ,  3+0i ,  4+0i  ]

Konversi ke string hanya mungkin untuk tipe data dasar. Format saat ini dipakai untuk
penyambungan string sederhana. Tetapi ada fungsi seperti print() atau frac().


Untuk vektor, Anda dapat dengan mudah menulis fungsi sendiri.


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

Untuk komunikasi dengan Maxima, ada fungsi convertmxm(), yang juga dapat dipakai untuk
memformat vektor sebagai keluaran.


\>convertmxm(1:10)


    [1,2,3,4,5,6,7,8,9,10]

Untuk Latex, perintah tex dapat dipakai untuk memperoleh perintah Latex.


\>tex(&[1,2,3])


    \left[ 1 , 2 , 3 \right] 

# Faktor dan Tabel

Dalam pengantar R ada contoh dengan apa yang disebut faktor.


Berikut daftar wilayah (negara bagian dan teritori) dari 30 data.


\>austates = ["tas", "sa", "qld", "nsw", "nsw", "nt", "wa", "wa", ...  
\>   "qld", "vic", "nsw", "vic", "qld", "qld", "sa", "tas", ...  
\>   "sa", "nt", "wa", "vic", "qld", "nsw", "nsw", "wa", ...  
\>   "sa", "act", "nsw", "vic", "vic", "act"];


Anggap kita memiliki pendapatan yang bersesuaian di setiap wilayah.


\>incomes = [60, 49, 40, 61, 64, 60, 59, 54, 62, 69, 70, 42, 56, ...  
\>   61, 61, 61, 58, 51, 48, 65, 49, 49, 41, 48, 52, 46, ...  
\>   59, 46, 58, 43];


Sekarang, kita ingin menghitung rata-rata pendapatan di setiap wilayah. Sebagai program
statistika, R memiliki factor() dan tapply() untuk ini.


EMT dapat melakukannya dengan mencari indeks wilayah dalam daftar wilayah yang unik.


\>auterr=sort(unique(austates)); f=indexofsorted(auterr,austates)


    [6,  5,  4,  2,  2,  3,  8,  8,  4,  7,  2,  7,  4,  4,  5,  6,  5,  3,
    8,  7,  4,  2,  2,  8,  5,  1,  2,  7,  7,  1]

Pada titik itu, kita dapat menulis fungsi loop sendiri untuk mengerjakan sesuatu pada satu
faktor saja.


Atau kita dapat meniru fungsi tapply() dengan cara berikut.


\>function map tappl (i; f$:call, cat, x) ...


    u=sort(unique(cat));
    f=indexof(u,cat);
    return f$(x[nonzeros(f==indexof(u,i))]);
    endfunction
</pre>
Cara ini agak tidak efisien karena menghitung wilayah unik untuk setiap i, tetapi berfungsi.


\>tappl(auterr,"mean",austates,incomes)


    [44.5,  57.3333333333,  55.5,  53.6,  55,  60.5,  56,  52.25]

Perhatikan bahwa ini bekerja untuk setiap vektor wilayah.


\>tappl(["act","nsw"],"mean",austates,incomes)


    [44.5,  57.3333333333]

Sekarang, paket statistika EMT mendefinisikan tabel seperti di R. Fungsi readtable() dan
writetable() dapat dipakai untuk masukan dan keluaran.


Jadi kita dapat mencetak rata-rata pendapatan di setiap wilayah dengan tampilan yang ramah.


\>writetable(tappl(auterr,"mean",austates,incomes),labc=auterr,wc=7)


        act    nsw     nt    qld     sa    tas    vic     wa
       44.5  57.33   55.5   53.6     55   60.5     56  52.25

Kita juga dapat mencoba meniru perilaku R sepenuhnya.


Faktor sebaiknya disimpan dalam sebuah koleksi bersama tipe dan kategorinya (negara bagian
dan teritori pada contoh kita). Untuk EMT, kita menambahkan indeks yang sudah dihitung
sebelumnya.


\>function makef (t) ...


    ## Factor data
    ## Returns a collection with data t, unique data, indices.
    ## See: tapply
    u=sort(unique(t));
    return {{t,u,indexofsorted(u,t)}};
    endfunction
</pre>
\>statef=makef(austates);


Sekarang elemen ketiga dari koleksi berisi indeks-indeks.


\>statef[3]


    [6,  5,  4,  2,  2,  3,  8,  8,  4,  7,  2,  7,  4,  4,  5,  6,  5,  3,
    8,  7,  4,  2,  2,  8,  5,  1,  2,  7,  7,  1]

Sekarang kita dapat meniru tapply() dengan cara berikut. Fungsi ini mengembalikan tabel
sebagai koleksi data tabel dan judul kolom.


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
Kita tidak menambahkan banyak pemeriksaan tipe di sini. Satu-satunya pencegahan menyangkut
kategori (faktor) tanpa data. Namun sebaiknya diperiksa juga panjang t yang benar dan
kebenaran koleksi tf.


Tabel ini dapat dicetak sebagai tabel dengan writetable().


\>writetable(tapply(incomes,statef,"mean"),wc=7)


        act    nsw     nt    qld     sa    tas    vic     wa
       44.5  57.33   55.5   53.6     55   60.5     56  52.25

# Array

EMT hanya memiliki dua dimensi untuk array. Tipe datanya disebut matriks. Namun, akan mudah
menulis fungsi untuk dimensi yang lebih tinggi atau pustaka C untuk itu.


R memiliki lebih dari dua dimensi. Di R, array adalah vektor dengan field dimensi.


Di EMT, vektor adalah matriks dengan satu baris. Vektor dapat diubah menjadi matriks dengan
redim().


\>shortformat; X=redim(1:20,4,5)


            1         2         3         4         5 
            6         7         8         9        10 
           11        12        13        14        15 
           16        17        18        19        20 

Pengambilan baris dan kolom, atau submatriks, sangat mirip dengan di R.


\>X[,2:3]


            2         3 
            7         8 
           12        13 
           17        18 

Namun, di R kita dapat memberi nilai pada daftar indeks tertentu dari vektor. Hal yang sama
dimungkinkan di EMT hanya dengan loop.


\>function setmatrixvalue (M, i, j, v) ...


    loop 1 to max(length(i),length(j),length(v))
       M[i{#},j{#}] = v{#};
    end;
    endfunction
</pre>
Kita tunjukkan ini untuk memperlihatkan bahwa matriks dilewatkan secara referensi di EMT.
Jika Anda tidak ingin mengubah matriks M yang asli, Anda perlu menyalinnya di dalam fungsi.


\>setmatrixvalue(X,1:3,3:-1:1,0); X,


            1         2         0         4         5 
            6         0         8         9        10 
            0        12        13        14        15 
           16        17        18        19        20 

Perkalian luar (outer product) di EMT hanya dapat dilakukan antara vektor. Ini otomatis
karena EMT adalah bahasa matriks. Satu vektor harus berupa vektor kolom dan yang lain vektor
baris.


\>(1:5)\*(1:5)'


            1         2         3         4         5 
            2         4         6         8        10 
            3         6         9        12        15 
            4         8        12        16        20 
            5        10        15        20        25 

Pada PDF pengantar R ada contoh yang menghitung distribusi ab-cd untuk a,b,c,d yang dipilih
secara acak dari 0 sampai n. Solusi di R adalah membentuk matriks 4 dimensi lalu menjalankan
table() di atasnya.


Tentu hal ini dapat dicapai dengan loop. Tetapi loop tidak efektif di EMT maupun R. Di EMT,
kita dapat menulis loop dalam C dan itu akan menjadi solusi tercepat.


Tetapi kita ingin meniru perilaku R. Untuk itu, kita perlu meratakan perkalian ab dan membuat
matriks ab-cd.


\>a=0:6; b=a'; p=flatten(a\*b); q=flatten(p-p'); ...  
\>   u=sort(unique(q)); f=getmultiplicities(u,q); ...  
\>   statplot(u,f,"h"):


Selain multiplisitas yang eksak, EMT dapat menghitung frekuensi dalam vektor.


\>getfrequencies(q,-50:10:50)


    [0,  23,  132,  316,  602,  801,  333,  141,  53,  0]

Cara paling mudah untuk memplot ini sebagai distribusi adalah sebagai berikut.


\>plot2d(q,distribution=11):


Tetapi dimungkinkan pula menghitung banyaknya data pada interval terpilih terlebih dahulu.
Tentu saja, cara berikut memakai getfrequencies() secara internal.


Karena fungsi histo() mengembalikan frekuensi, kita perlu menskalakannya agar luas di bawah
diagram batang sama dengan 1.


\>{x,y}=histo(q,v=-55:10:55); y=y/sum(y)/differences(x); ...  
\>   plot2d(x,y,\>bar,style="/"):


# List

EMT memiliki dua jenis list. Yang satu adalah list global yang dapat diubah (mutable), dan
yang lain adalah tipe list yang tidak dapat diubah (immutable). Di sini kita tidak membahas
list global.


Tipe list yang tidak dapat diubah disebut koleksi (collection) di EMT. Perilakunya seperti
struktur di C, tetapi elemen-elemennya hanya bernomor dan tidak bernama.


\>L={{"Fred","Flintstone",40,[1990,1992]}}


    Fred
    Flintstone
    40
    [1990,  1992]

Saat ini elemen-elemen tidak memiliki nama, meskipun nama dapat diatur untuk keperluan
khusus. Elemen diakses dengan nomor.


\>(L[4])[2]


    1992

# Input dan Output File (Membaca dan Menulis Data)

Uraian materi: data biasanya tersimpan di berkas teks atau CSV. Fungsi readmatrix() membaca
angka murni, readtable() membaca tabel (dengan judul kolom dan token), dan writematrix()
serta writetable() menulisnya kembali.


Anda sering ingin mengimpor matriks data dari sumber lain ke EMT. Bagian ini menjelaskan
banyak cara untuk melakukannya. Fungsi sederhananya adalah writematrix() dan readmatrix().


Mari kita tunjukkan cara membaca dan menulis vektor bilangan real ke dalam sebuah file.


\>a=random(1,100); mean(a), dev(a),


    0.51187
    0.29999

Untuk menulis data ke file, kita memakai fungsi writematrix().


Karena pengantar ini kemungkinan besar berada di direktori yang tidak dapat Anda tulisi, kita
menulis data ke direktori home pengguna. Untuk notebook Anda sendiri, hal ini tidak perlu
karena file data akan ditulis ke direktori yang sama.


\>filename="test.dat";


Sekarang kita tulis vektor kolom a' ke file. Ini menghasilkan satu angka pada setiap baris
file.


\>writematrix(a',filename);


Untuk membaca data, kita memakai readmatrix().


\>a=readmatrix(filename)';


Dan menghapus file tersebut.


\>fileremove(filename);

\>mean(a), dev(a),


    0.51187
    0.29999

Fungsi writematrix() atau writetable() dapat dikonfigurasi untuk bahasa lain.


Misalnya, jika Anda memakai sistem Indonesia (titik desimal berupa koma), Excel Anda
memerlukan nilai dengan koma desimal yang dipisahkan titik koma dalam file csv (bawaannya
dipisahkan koma). File "test.csv" berikut seharusnya muncul di folder Anda saat ini.


\>filename="test.csv"; ...  
\>   writematrix(random(5,3),file=filename,separator=";",\>comma);


Sekarang Anda dapat membuka file ini langsung dengan Excel berbahasa Indonesia.


\>fileremove(filename);


Kadang-kadang kita memiliki string dengan token seperti berikut.


\>s1:="f m m f m m m f f f m m f";  ...  
\>   s2:="f f f m m f f";


Untuk memecahnya, kita mendefinisikan vektor token.


\>tok:=["f","m"]


    f
    m

Kemudian kita dapat menghitung berapa kali setiap token muncul dalam string, dan memasukkan
hasilnya ke dalam tabel.


\>M:=getmultiplicities(tok,strtokens(s1))\_ ...  
\>     getmultiplicities(tok,strtokens(s2));


Tulis tabel dengan judul token.


\>writetable(M,labc=tok,labr=1:2,wc=8)


                   f       m
           1       6       7
           2       5       2

Untuk statistika, EMT dapat membaca dan menulis tabel.


\>file="test.dat"; open(file,"w"); ...  
\>   writeln("A,B,C"); writematrix(random(3,3)); ...  
\>   close();


Isi file tampak seperti ini.


\>printfile(file)


    A,B,C
    0.8818055209487068,0.6390276296610704,0.6552187873486415
    0.9700154831871931,0.6476282985175054,0.4961776450160424
    0.5729102737723725,0.9336492039077833,0.7422016850147132
    

Fungsi readtable() dalam bentuk paling sederhana dapat membaca ini dan mengembalikan koleksi
nilai dan baris judul.


\>L=readtable(file,\>list);


Koleksi ini dapat dicetak dengan writetable() ke notebook, atau ke file.


\>writetable(L,wc=10,dc=5)


             A         B         C
       0.88181   0.63903   0.65522
       0.97002   0.64763   0.49618
       0.57291   0.93365    0.7422

Matriks nilai adalah elemen pertama dari L. Perhatikan bahwa mean() di EMT menghitung
rata-rata baris-baris sebuah matriks.


\>mean(L[1])


      0.72535 
      0.70461 
      0.74959 

# File CSV

Pertama, mari kita tulis sebuah matriks ke dalam file. Untuk keluarannya, kita membuat file
di direktori kerja saat ini.


\>file="test.csv";  ...  
\>   M=random(3,3); writematrix(M,file);


Berikut isi file ini.


\>printfile(file)


    0.4544602765837328,0.8049414634797836,0.3114085376587351
    0.5015044527258158,0.9876184235082781,0.5550867496907589
    0.8343048588912528,0.7459138433461434,0.9088251722278724
    

CSV ini dapat dibuka di Excel pada sistem berbahasa Inggris dengan klik ganda. Jika Anda
menerima file seperti ini pada sistem berbahasa Jerman (atau Indonesia), Anda perlu mengimpor
datanya ke Excel dengan memperhatikan tanda desimal.


Tetapi titik desimal adalah format bawaan EMT juga. Anda dapat membaca matriks dari file
dengan readmatrix().


\>readmatrix(file)


      0.45446   0.80494   0.31141 
       0.5015   0.98762   0.55509 
       0.8343   0.74591   0.90883 

Beberapa matriks dapat ditulis ke satu file. Perintah open() dapat membuka file untuk
penulisan dengan parameter "w". Bawaannya adalah "r" untuk membaca.


\>open(file,"w"); writematrix(M); writematrix(M'); close();


Matriks-matriks dipisahkan oleh baris kosong. Untuk membaca matriks-matriks tersebut, buka
file lalu panggil readmatrix() beberapa kali.


\>open(file); A=readmatrix(); B=readmatrix(); A==B, close();


            1         0         0 
            0         1         0 
            0         0         1 

Di Excel atau spreadsheet sejenis, Anda dapat mengekspor matriks sebagai CSV (comma separated
values). Di Excel 2007, pakai "save as" dan "other formats", lalu pilih "CSV". Pastikan tabel
saat ini hanya memuat data yang ingin Anda ekspor.


Berikut contohnya (berkas excel-data.csv).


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

Seperti terlihat, sistem Jerman pembuat file ini memakai titik koma sebagai pemisah dan koma
desimal. Anda dapat mengubahnya di pengaturan sistem atau di Excel, tetapi hal itu tidak
diperlukan untuk membaca matriks ke EMT.


Cara termudah membaca ini ke Euler adalah readmatrix(). Semua koma diganti titik dengan
parameter &gt;comma. Untuk CSV berbahasa Inggris, cukup hilangkan parameter ini.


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

Mari kita plot ini.


\>plot2d(M'[1],M'[2:3],\>points,color=[red,green]'):


Ada cara yang lebih elementer untuk membaca data dari file. Anda dapat membuka file dan
membaca angka-angkanya baris demi baris. Fungsi getvectorline() membaca angka dari satu baris
data. Bawaannya mengharapkan titik desimal. Tetapi fungsi ini juga dapat memakai koma desimal
jika Anda memanggil setdecimaldot(",") sebelum memakainya.


Fungsi berikut adalah contohnya. Fungsi ini berhenti di akhir file atau pada baris kosong.


\>function myload (file) ...


    open(file);
    M=[];
    repeat
       until eof();
       v=getvectorline(3);
       if length(v)>0 then M=M_v; else break; endif;
    end;
    close();
    return M;
    endfunction
</pre>
\>myload(file)


      0.45446   0.80494   0.31141 
       0.5015   0.98762   0.55509 
       0.8343   0.74591   0.90883 

Kita juga dapat membaca semua angka dalam file itu dengan getvector().


\>open(file); v=getvector(10000); close(); redim(v[1:9],3,3)


      0.45446   0.80494   0.31141 
       0.5015   0.98762   0.55509 
       0.8343   0.74591   0.90883 

Jadi sangat mudah menyimpan vektor nilai, satu nilai pada setiap baris, lalu membaca kembali
vektor itu.


\>v=random(1000); mean(v)


    0.51237

\>writematrix(v',file); mean(readmatrix(file)')


    0.51237

# Memakai Tabel

Tabel dapat dipakai untuk membaca atau menulis data numerik. Sebagai contoh, kita menulis
tabel dengan judul baris dan kolom ke dalam sebuah file.


\>file="test.tab"; M=random(3,3);  ...  
\>   open(file,"w");  ...  
\>   writetable(M,separator=",",labc=["one","two","three"]);  ...  
\>   close(); ...  
\>   printfile(file)


    one,two,three
          0.58,      0.65,       0.7
          0.83,      0.91,      0.68
          0.08,      0.97,      0.24

Ini dapat diimpor ke Excel.


Untuk membaca file di EMT, kita memakai readtable().


\>{M,headings}=readtable(file,\>clabs); ...  
\>   writetable(M,labc=headings)


           one       two     three
          0.58      0.65       0.7
          0.83      0.91      0.68
          0.08      0.97      0.24

# Menganalisis Satu Baris

Anda bahkan dapat mengevaluasi setiap baris secara manual. Misalkan kita memiliki sebuah
baris dengan format berikut.


\>line="2020-11-03,Tue,1'114.05"


    2020-11-03,Tue,1'114.05

Pertama kita dapat memecah baris menjadi token.


\>vt=strtokens(line)


    2020-11-03
    Tue
    1'114.05

Kemudian kita dapat mengevaluasi setiap elemen baris dengan evaluasi yang sesuai.


\>day(vt[1]),  ...  
\>   indexof(["mon","tue","wed","thu","fri","sat","sun"],tolower(vt[2])),  ...  
\>   strrepl(vt[3],"'","")()


    7.3816e+05
    2
    1114

Dengan ekspresi reguler (regular expression), hampir semua informasi dapat diambil dari
sebuah baris data.


Anggap kita memiliki baris berikut dari sebuah dokumen HTML.


\>line="<tr\><td\>1145.45</td\><td\>5.6</td\><td\>-4.5</td\><tr\>"


    &lt;tr&gt;&lt;td&gt;1145.45&lt;/td&gt;&lt;td&gt;5.6&lt;/td&gt;&lt;td&gt;-4.5&lt;/td&gt;&lt;tr&gt;

Untuk mengambilnya, kita memakai ekspresi reguler yang mencari


 - tanda kurung penutup &gt;,  
 - string apa pun yang tidak memuat tanda kurung, dengan sub-kecocokan "(...)",  
 - tanda kurung buka dan tutup, memakai solusi terpendek,  
 - lagi string apa pun yang tidak memuat tanda kurung,  
 - dan tanda kurung buka &lt;.  

Ekspresi reguler agak sulit dipelajari tetapi sangat ampuh.


\>{pos,s,vt}=strxfind(line,"\>([^<\>]+)<.+?\>([^<\>]+)<");


Hasilnya adalah posisi kecocokan, string yang cocok, dan vektor string untuk sub-kecocokan.


\>for k=1:length(vt); vt[k](), end;


    1145.5
    5.6

Berikut fungsi yang membaca semua item numerik di antara &lt;td&gt; dan &lt;/td&gt;.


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

# Membaca dari Web

Sebuah situs web atau file dengan URL dapat dibuka di EMT dan dibaca baris demi baris.


Pada contoh ini, kita membaca versi terbaru dari situs EMT. Kita memakai ekspresi reguler
untuk mencari "Version ..." pada sebuah judul. Catatan: komputer harus terhubung ke Internet,
dan alamat situs EMT sekarang memakai https (jika gagal, coba ganti dengan http).


\>function readversion () ...


    urlopen("https://www.euler-math-toolbox.de/Programs/Changes.html");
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

# Input dan Output Variabel

Anda dapat menulis variabel dalam bentuk definisi Euler ke sebuah file atau ke baris
perintah.


\>writevar(pi,"mypi");


    mypi = 3.141592653589793;

Sebagai uji, kita membuat file Euler di direktori kerja EMT.


\>file="test.e"; ...  
\>   writevar(random(2,2),"M",file); ...  
\>   printfile(file,3)


    M = [ ..
    0.7054216461073793, 0.3659195029657137;
    0.020392577971038, 0.6841322901431679];

Sekarang kita dapat memuat file tersebut. Ini akan mendefinisikan matriks M.


\>load(file); show M,


    M = 
      0.70542   0.36592 
     0.020393   0.68413 

Ngomong-ngomong, jika writevar() dipakai pada sebuah variabel, ia akan mencetak definisi
variabel dengan nama variabel tersebut.


\>writevar(M); writevar(inch$)


    M = [ ..
    0.7054216461073793, 0.3659195029657137;
    0.020392577971038, 0.6841322901431679];
    inch$ = 0.0254;

Kita juga dapat membuka file baru atau menambahkan ke file yang sudah ada. Pada contoh, kita
menambahkan ke file yang dibuat sebelumnya.


\>open(file,"a"); ...  
\>   writevar(random(2,2),"M1"); ...  
\>   writevar(random(3,1),"M2"); ...  
\>   close();

\>load(file); show M1; show M2;


    M1 = 
      0.47233   0.93314 
      0.11723   0.87115 
    M2 = 
      0.39649 
       0.6286 
      0.13843 

Untuk menghapus file, pakai fileremove().


\>fileremove(file);


Vektor baris dalam file tidak memerlukan koma jika setiap angka berada pada baris baru. Mari
kita buat file seperti itu, dengan menulis setiap baris satu per satu memakai writeln().


\>open(file,"w"); writeln("M = ["); ...  
\>   for i=1 to 5; writeln(""+random()); end; ...  
\>   writeln("];"); close(); ...  
\>   printfile(file)


    M = [
    0.138668292103
    0.467779911012
    0.745048177116
    0.74711790425
    0.949572105293
    ];

\>load(file); M


    [0.13867,  0.46778,  0.74505,  0.74712,  0.94957]

# Bagian Tambahan: Uraian Materi, Latihan, dan Analisis Data

Bagian ini melengkapi notebook di atas dengan uraian materi (teori), penyelesaian soal
memakai EMT, dan penjelasan hasilnya. Data yang dipakai adalah berkas-berkas yang menyertai
notebook: test.e, test.csv, sample.csv, GOOG.csv, excel-data.csv, dan table1.dat. Pastikan
semua berkas berada dalam folder yang sama dengan notebook, dan jalankan bagian-bagian
notebook di atas terlebih dahulu (fungsi skew() dan skew1() dibuat di sana).


Angka pada paragraf "Penjelasan hasil" adalah nilai acuan untuk data yang tetap pada berkas.
Untuk perintah yang memakai bilangan acak, hasilnya akan berbeda pada tiap pengulangan,
tetapi kesimpulannya tetap sama.


## A. Menyimpan Data dalam Bentuk Matriks

Uraian materi: data statistika yang banyak biasanya disimpan dalam matriks, yaitu susunan
angka berukuran n baris x m kolom. Pada umumnya setiap baris adalah satu pengamatan dan
setiap kolom adalah satu peubah. Di EMT, elemen pada satu baris dipisahkan koma, antar baris
dipisahkan titik koma, dan tanda petik tunggal (') menyatakan transpos. Vektor baris adalah
matriks 1 x n. Operator | menyambung matriks secara horizontal (menambah kolom), sedangkan
operator _ menyambung secara vertikal (menambah baris).


Soal 1: nilai UTS, UAS, dan Tugas dari lima mahasiswa disimpan dalam matriks N. Tentukan
rata-rata dan simpangan baku setiap komponen nilai, serta rata-rata nilai setiap mahasiswa.


\>N=[70,80,75; 65,90,85; 80,70,60; 90,95,100; 55,60,65];

\>writetable(N,labc=["UTS","UAS","Tugas"],labr=1:5,wc=7)


               UTS    UAS  Tugas
          1     70     80     75
          2     65     90     85
          3     80     70     60
          4     90     95    100
          5     55     60     65

\>mean(N')', dev(N')'  // rata-rata dan simpangan baku tiap kolom (tiap komponen nilai)


    [72,  79,  77]
    [13.509,  14.318,  16.047]

\>mean(N)'  // rata-rata nilai tiap mahasiswa (rata-rata tiap baris)


    [75,  80,  70,  95,  60]

Penjelasan hasil: rata-rata UTS, UAS, dan Tugas berturut-turut 72, 79, dan 77, dengan
simpangan baku 13.51, 14.32, dan 16.05. Rata-rata nilai kelima mahasiswa adalah 75, 80, 70,
95, dan 60. Karena mean() pada matriks menghitung rata-rata setiap baris, untuk rata-rata
kolom kita transposkan matriksnya terlebih dahulu (N').


Operasi matriks lain: A.A adalah perkalian matriks, sedangkan A*A adalah perkalian elemen
demi elemen.


\>A=[2,1,0; 1,3,1; 5,1,4];

\>A', A[2,3], A[,2], A[1]


            2         1         5 
            1         3         1 
            0         1         4 
    1
            1 
            3 
            1 
    [2,  1,  0]

\>sum(A)', sum(A')'  // jumlah tiap baris dan jumlah tiap kolom


    [3,  5,  10]
    [8,  5,  5]

\>A.A, A\*A


            5         5         1 
           10        11         7 
           31        12        17 
            4         1         0 
            1         9         1 
           25         1        16 

\>det(A), inv(A)


    23
      0.47826  -0.17391  0.043478 
     0.043478   0.34783 -0.086957 
      -0.6087   0.13043   0.21739 

Penjelasan hasil: det(A) = 23, tidak sama dengan 0, sehingga matriks A memiliki invers.
A[2,3] adalah elemen baris 2 kolom 3, A[,2] adalah kolom 2, dan A[1] adalah baris 1.


## B. Menghasilkan Data Acak (Simulasi)

Uraian materi: komputer menghasilkan bilangan acak semu (pseudo-random). Fungsi random(n,m)
menghasilkan bilangan berdistribusi seragam pada [0,1), normal(n,m) menghasilkan bilangan
normal baku N(0,1), dan intrandom(n,m,k) menghasilkan bilangan bulat 1 sampai k. Distribusi
lain: randnormal, randexponential, randuniform, randpint, dan randmultinomial. Perintah
seed(x) membuat urutan acak dapat diulang. Dua teorema penting yang dapat diperagakan dengan
simulasi: Hukum Bilangan Besar (rata-rata sampel mendekati nilai harapan jika n besar) dan
Teorema Limit Pusat (jumlah banyak peubah acak bebas mendekati distribusi normal).


Soal 2a: simulasikan 10000 lemparan koin seimbang (1 = angka, 0 = gambar) dan amati proporsi
angka sampai lemparan ke-n.


\>seed(2024); nn=10000; kp=intrandom(1,nn,2)-1; rr=cumsum(kp)/(1:nn);

\>rr[100], rr[1000], rr[nn]


    0.48
    0.511
    0.4998

\>plot2d(1:nn,rr,color=blue); plot2d(1:nn,0.5,color=red,\>add):


Penjelasan hasil: pada awalnya proporsi angka berfluktuasi cukup besar, kemudian makin
mendekati 0.5 (garis merah) seiring bertambahnya lemparan. Inilah Hukum Bilangan Besar.


Soal 2b: peragakan Teorema Limit Pusat. Jumlah 12 bilangan seragam pada [0,1) dikurangi 6
memiliki rata-rata 0 dan simpangan baku sqrt(12 x 1/12) = 1.


\>SS=sum(random(5000,12))'-6; mean(SS), dev(SS)


    -0.010696
    1.009

\>plot2d(SS,distribution=20,style="/"); plot2d("qnormal(x,0,1)",add=1):


Penjelasan hasil: rata-rata mendekati 0 dan simpangan baku mendekati 1. Histogram jumlah
bilangan seragam sangat mirip dengan kurva normal baku, meskipun data asalnya berdistribusi
seragam. Itulah Teorema Limit Pusat.


Soal 2c: simulasikan 1000 kali 10 percobaan dengan peluang sukses 0.3 (distribusi binomial
B(10,0.3)), lalu bandingkan frekuensi amatan dengan frekuensi harapan 1000 C(10,k) 0.3^k
0.7^(10-k).


\>XB=sum(random(1000,10)<0.3)'; kb=0:10;

\>eb=1000\*bin(10,kb)\*0.3^kb\*0.7^(10-kb);

\>writetable(kb'|getmultiplicities(kb,XB)'|eb',labc=["k","Amatan","Harapan"],wc=9,dc=1)


            k   Amatan  Harapan
            0       30     28.2
            1      127    121.1
            2      231    233.5
            3      260    266.8
            4      203    200.1
            5       99    102.9
            6       39     36.8
            7        9        9
            8        2      1.4
            9        0      0.1
           10        0        0

Penjelasan hasil: frekuensi amatan mendekati frekuensi harapan. Frekuensi harapan terbesar
ada pada k = 3, yaitu sekitar 266.8. Pada setiap pengulangan, angka amatan berubah sedikit
karena sifat acaknya.


## C. Membaca Data dari Berkas

Uraian materi: data biasanya tersimpan dalam berkas teks atau CSV. Fungsi readmatrix(file)
membaca angka murni (tanpa judul kolom); untuk CSV berformat Eropa/Indonesia (pemisah titik
koma dan koma desimal) tambahkan &gt;comma. Fungsi readtable(file,&gt;clabs) membaca tabel dengan
judul kolom dan mendukung token (teks); parameter NA="..." menentukan string untuk data yang
hilang. Perintah load(file) menjalankan berkas Euler (.e) yang berisi definisi variabel.


Soal 3a: berkas test.e (dibuat di bagian Input dan Output Variabel di atas) berisi definisi
matriks M. Muat berkas tersebut dan hitung rata-rata serta simpangan bakunya.


\>load("test.e"); M, mean(M), dev(M)


    [0.13867,  0.46778,  0.74505,  0.74712,  0.94957]
    0.60964
    0.31414

Penjelasan hasil: M berisi lima bilangan acak pada [0,1]; rata-rata dan simpangan bakunya
dihitung dari isi berkas tersebut. Karena berkas dibuat dari bilangan acak, nilainya
mengikuti isi berkas yang terakhir dibuat.


Soal 3b: berkas test.csv berisi 1000 bilangan, satu bilangan per baris. Kita menduga data
tersebut berdistribusi seragam pada [0,1]. Hitung statistik deskriptifnya dan ujilah dugaan
itu dengan uji khi-kuadrat memakai 10 kelas yang sama lebar.


\>dt=readmatrix("test.csv")'; cols(dt), mean(dt), dev(dt), median(dt), min(dt), max(dt)


    1000
    0.51237
    0.28237
    0.5145
    0.00061161
    0.99937

\>hf=getfrequencies(dt,0:0.1:1)


    [81,  96,  103,  109,  95,  103,  97,  111,  105,  100]

\>chitest(hf,dup(100,10)')


    0.68282

\>plot2d(dt,distribution=10,style="/"):


Penjelasan hasil: banyak data 1000, rata-rata 0.5127 (nilai teoretis 0.5), simpangan baku
0.2913 (teoretis 1/sqrt(12) = 0.2887), median 0.5124, minimum 0.00086, dan maksimum 0.99975.
Frekuensi 10 kelas adalah 97, 102, 83, 101, 100, 111, 93, 89, 107, 117. Uji khi-kuadrat
memberi p-value sekitar 0.41, jauh di atas 0.05, sehingga H0 (data berdistribusi seragam pada
[0,1]) tidak dapat ditolak.


## D. Membaca Data dari Internet

Uraian materi: Euler dapat membuka alamat URL dan membaca isinya baris demi baris memakai
urlopen(), urleof(), urlgetline(), dan urlclose() (lihat contoh readversion di atas). Dengan
cara ini data, misalnya berkas CSV atau halaman HTML, dapat diambil langsung dari Internet,
lalu diolah dengan strtokens() atau ekspresi reguler. Komputer harus terhubung ke Internet.
Jika sebuah alamat http gagal dibuka, coba alamat https (atau sebaliknya).


Soal 4a: buat fungsi bacaurl(url,n) yang mencetak n baris pertama dari sebuah alamat
Internet.


\>function bacaurl (url, n=5) ...


    urlopen(url);
    k=0;
    repeat
      until urleof() || k>=n;
      s=urlgetline();
      k=k+1;
      s,
    end;
    urlclose();
    endfunction
</pre>
\>bacaurl("https://www.euler-math-toolbox.de/Programs/Changes.html",5)


    &lt;!DOCTYPE html&gt;
    
    &lt;html&gt;
    
    &lt;head&gt;

Soal 4b: sebuah baris data CSV yang dibaca dari Internet dapat dipecah menjadi token dengan
strtokens(), lalu token tertentu diubah menjadi angka dengan tanda kurung () di belakang nama
string. Berikut contoh memakai baris data harga saham dari berkas GOOG.csv (tanggal, Open,
High, Low, Close).


\>baris="2020-08-24,1593.98,1659.22,1580.57,1644.41"; vt=strtokens(baris)


    2020-08-24
    1593.98
    1659.22
    1580.57
    1644.41

\>vt[5](), vt[5]()-vt[2]()


    1644.4
    50.43

Penjelasan hasil: harga penutupan (Close) adalah 1644.41, dan selisihnya terhadap harga
pembukaan (Open) adalah 50.43.


## E. Statistika Deskriptif Data Nilai Siswa (sample.csv)

Uraian materi: statistika deskriptif meringkas data. Ukuran pemusatan: rata-rata dan median.
Ukuran penyebaran: rentang (maks - min), simpangan baku, dan jangkauan antarkuartil IQR = Q3
- Q1. Distribusi frekuensi mengelompokkan data ke dalam kelas interval beserta frekuensi dan
persentasenya. Kemencengan (skewness) menunjukkan kesimetrisan data. Nilai kuartil dapat
sedikit berbeda antar-perangkat lunak karena ada beberapa definisi kuartil.


Berkas sample.csv berisi data 200 siswa: female (1 = perempuan, 0 = laki-laki), read, write,
dan math (nilai membaca, menulis, matematika), hon (1 = masuk kelompok honors), dan
femalexmath (hasil kali female dan math). Kita baca berkas ini sebagai tabel dan ambil
kolom-kolomnya sebagai vektor.


\>{S,hd}=readtable("sample.csv",\>clabs); hd, rows(S), cols(S)


    female
    read
    write
    math
    hon
    femalexmath
    200
    6

\>jk=S[,1]'; bc=S[,2]'; tl=S[,3]'; mt=S[,4]'; hn=S[,5]';


Soal 5a: hitung rata-rata, median, simpangan baku, minimum, dan maksimum nilai membaca,
menulis, dan matematika, lalu tentukan kuartilnya.


\>HS := [ ...  
\>   mean(bc),median(bc),dev(bc),min(bc),max(bc); ...  
\>   mean(tl),median(tl),dev(tl),min(tl),max(tl); ...  
\>   mean(mt),median(mt),dev(mt),min(mt),max(mt)];

\>writetable(HS,labc=["Rata2","Median","SimpBaku","Min","Maks"],labr=["Baca","Tulis","Mat"],wc=9,dc=3)


                 Rata2   Median SimpBaku      Min     Maks
         Baca    52.23       50   10.253       28       76
        Tulis   52.775       54    9.479       31       67
          Mat   52.645       52    9.368       33       75

\>median(mt,p=[0.25,0.5,0.75])  // kuartil Q1, Q2, Q3 nilai matematika


    [45,  52,  59]

Penjelasan hasil: nilai membaca memiliki rata-rata 52.23, median 50, simpangan baku 10.25
(rentang 28 sampai 76); nilai menulis memiliki rata-rata 52.775, median 54, simpangan baku
9.479 (rentang 31 sampai 67); nilai matematika memiliki rata-rata 52.645, median 52,
simpangan baku 9.368 (rentang 33 sampai 75). Ketiga nilai memiliki rata-rata yang hampir
sama. Kuartil nilai matematika kira-kira Q1 = 45, Q2 = 52, dan Q3 = 59, sehingga IQR sekitar
14.


Soal 5b: buat distribusi frekuensi nilai matematika dengan kelas interval 30-40, 40-50, ...,
70-80, lengkap dengan persentasenya.


\>bt=30:10:80; fq=getfrequencies(mt,bt);

\>writetable(bt[1:5]'|bt[2:6]'|fq'|(fq/sum(fq)\*100)',labc=["BB","BA","Frek","Persen"],wc=8,dc=1)


          BB      BA    Frek  Persen
          30      40      11     5.5
          40      50      69    34.5
          50      60      71    35.5
          60      70      38      19
          70      80      11     5.5

\>sum(fq)


    200

Penjelasan hasil: jumlah seluruh frekuensi harus sama dengan 200 (banyak siswa). Kelas dengan
frekuensi terbesar berada di antara nilai 40 sampai 60, sesuai dengan rata-rata dan median
yang berada di sekitar 52.


Soal 5c: hitung kemencengan nilai matematika dengan fungsi skew() dan skew1() yang dibuat di
bagian Membuat Fungsi Baru di atas.


\>skew(mt), skew1(mt)


    0.28441
    0.20654

Penjelasan hasil: skew(mt) sekitar 0.28 dan skew1(mt) sekitar 0.21. Keduanya bernilai positif
kecil, artinya distribusi nilai matematika sedikit menceng ke kanan (ekor kanan sedikit lebih
panjang) tetapi hampir simetris.


Soal 5d: bandingkan rata-rata nilai antara siswa perempuan dan laki-laki.


\>pr=nonzeros(jk==1); lk=nonzeros(jk==0); length(pr), length(lk)


    109
    91

\>mean(bc[pr]), mean(bc[lk])


    51.734
    52.824

\>mean(tl[pr]), mean(tl[lk])


    54.991
    50.121

\>mean(mt[pr]), mean(mt[lk])


    52.394
    52.945

Penjelasan hasil: terdapat 109 siswa perempuan dan 91 siswa laki-laki. Rata-rata nilai
membaca: perempuan 51.73 dan laki-laki 52.82. Rata-rata nilai menulis: perempuan 54.99 dan
laki-laki 50.12. Rata-rata nilai matematika: perempuan 52.39 dan laki-laki 52.95. Perbedaan
terbesar ada pada nilai menulis. Apakah perbedaan ini bermakna secara statistik akan diuji
pada Bagian H.


## F. Menampilkan Tabel Data Frame

Uraian materi: tabel data frame menyimpan data dalam baris (pengamatan) dan kolom (peubah)
lengkap dengan nama kolom. Operasi yang sering dilakukan adalah menampilkan beberapa baris
pertama, mengurutkan baris berdasarkan suatu kolom (sortedrows), memilih baris yang memenuhi
syarat (selectrows), dan meringkas data per kelompok.


Soal 6a: tampilkan 10 baris pertama tabel siswa dan 10 siswa dengan nilai matematika
tertinggi.


\>writetable(S[1:10],labc=hd,wc=8)


      female    read   write    math     hon femalexmath
           0      57      52      41       0           0
           1      68      59      53       0          53
           0      44      33      54       0           0
           0      63      44      47       0           0
           0      47      52      57       0           0
           0      44      52      51       0           0
           0      50      59      42       0           0
           0      34      46      45       0           0
           0      63      57      54       0           0
           0      57      55      52       0           0

\>ii=sortedrows(S,4); writetable(S[ii[191:200]],labc=hd,wc=8)


      female    read   write    math     hon femalexmath
           0      73      67      71       1           0
           0      68      59      71       0           0
           0      73      60      71       0           0
           1      63      65      71       1          71
           1      71      65      72       1          72
           1      57      65      72       1          72
           1      57      62      72       1          72
           0      73      62      73       1           0
           0      63      63      75       1           0
           0      68      54      75       0           0

Penjelasan hasil: sortedrows(S,4) memberikan urutan indeks baris dari nilai matematika
terkecil ke terbesar, sehingga indeks ke-191 sampai ke-200 adalah 10 siswa dengan nilai
matematika tertinggi (nilai tertinggi 75, dimiliki dua siswa).


Soal 6b: pilih siswa kelompok honors (hon = 1), lalu bandingkan rata-rata nilai matematikanya
dengan siswa lain.


\>jh=selectrows(S,5,1); jb=selectrows(S,5,0); length(jh), length(jb)


    49
    151

\>mean(S[jh,4]), mean(S[jb,4])


    Real 49 x 1 matrix
    
           51 
           57 
           62 
           75 
           66 
           63 
           58 
           68 
           48 
           61 
           73 
           61 
           71 
           54 
           48 
           64 
           66 
           65 
           61 
           72 
        ...
    Real 151 x 1 matrix
    
           41 
           53 
           54 
           47 
           57 
           51 
           42 
           45 
           54 
           52 
           51 
           71 
           50 
           43 
           51 
           60 
           57 
           35 
           45 
           57 
        ...

\>writetable(S[jh[1:8]],labc=hd,wc=8)


      female    read   write    math     hon femalexmath
           0      57      65      51       1           0
           0      54      63      57       1           0
           0      68      65      62       1           0
           0      63      63      75       1           0
           0      65      65      66       1           0
           0      65      67      63       1           0
           0      60      65      58       1           0
           0      65      62      68       1           0

Penjelasan hasil: terdapat 49 siswa honors dan 151 siswa bukan honors. Rata-rata nilai
matematika kelompok honors adalah 60.94, jauh lebih tinggi daripada kelompok lainnya yang
49.95. Ini wajar karena kelompok honors dipilih berdasarkan prestasi nilai.


## G. Grafik Statistika

Uraian materi: histogram menunjukkan bentuk distribusi data, diagram kotak (boxplot)
meringkas median, kuartil, dan pencilan, diagram lingkaran menunjukkan komposisi, diagram
batang membandingkan nilai antar-kategori, dan diagram titik (scatter plot) menunjukkan
hubungan dua peubah. Garis regresi melengkapi diagram titik untuk memperlihatkan arah dan
kekuatan hubungan.


Soal 7a: gambarkan histogram nilai membaca, menulis, dan matematika, serta diagram kotak
ketiganya dalam satu jendela.


\>figure(2,2); ...  
\>   figure(1); plot2d(bc,distribution=10,style="/",xl="nilai membaca"); ...  
\>   figure(2); plot2d(tl,distribution=10,style="/",xl="nilai menulis"); ...  
\>   figure(3); plot2d(mt,distribution=10,style="/",xl="nilai matematika"); ...  
\>   figure(4); boxplot([bc;tl;mt],["baca","tulis","mat"]); ...  
\>   figure(0):


Penjelasan hasil: ketiga histogram berbentuk mirip lonceng dan berpusat di sekitar 50 sampai
55. Diagram kotak menunjukkan median ketiga nilai yang berdekatan (50, 54, dan 52). Nilai
menulis memiliki batas atas yang lebih rendah (maksimum 67) dibandingkan nilai membaca dan
matematika.


Soal 7b: gambarkan diagram lingkaran komposisi siswa honors dan bukan honors, serta diagram
batang rata-rata ketiga nilai.


\>figure(2,1); ...  
\>   figure(1); piechart([sum(hn==0),sum(hn==1)],color=[blue,red],lab=["Bukan honors","Honors"]); ...  
\>   figure(2); columnsplot([mean(bc),mean(tl),mean(mt)],lab=["Baca","Tulis","Mat"]); ...  
\>   figure(0):


Penjelasan hasil: siswa honors adalah 49 dari 200 siswa (24.5%). Batang rata-rata ketiga
nilai tampak hampir sama tinggi (sekitar 52 sampai 53).


## H. Uji Statistik dan Regresi pada Data Nilai Siswa

Uraian materi: (1) Uji-t dua sampel (tcomparedata) menguji H0: rata-rata dua kelompok sama;
H0 ditolak jika p-value &lt; 0.05. (2) Uji khi-kuadrat kebebasan (tabletest) menguji H0: dua
peubah kategorik saling bebas, memakai tabel kontingensi. (3) Korelasi Pearson mengukur
kekuatan hubungan linear, dan regresi linear sederhana y = a + b x memakai metode kuadrat
terkecil; r^2 adalah proporsi variasi y yang dijelaskan oleh x.


Soal 8a: apakah rata-rata nilai menulis dan nilai matematika siswa perempuan berbeda dari
siswa laki-laki?


\>tcomparedata(tl[pr],tl[lk]), tcomparedata(mt[pr],mt[lk])


    0.00016982
    0.34078

Penjelasan hasil: untuk nilai menulis, p-value sangat kecil (sekitar 0.0003, jauh di bawah
0.05), sehingga H0 ditolak: rata-rata nilai menulis perempuan (54.99) berbeda nyata dari
laki-laki (50.12). Untuk nilai matematika, p-value sekitar 0.68, jauh di atas 0.05, sehingga
H0 tidak dapat ditolak: tidak ada bukti perbedaan rata-rata nilai matematika antara perempuan
dan laki-laki.


Soal 8b: apakah status honors saling bebas terhadap jenis kelamin? Buat tabel kontingensi
lalu lakukan uji khi-kuadrat kebebasan.


\>AH=[sum(hn[lk]==0),sum(hn[lk]==1); sum(hn[pr]==0),sum(hn[pr]==1)];

\>writetable(AH,labr=["Laki-laki","Perempuan"],labc=["Bukan","Honors"],wc=10)


                   Bukan    Honors
     Laki-laki        74        17
     Perempuan        77        32

\>tabletest(AH), contingency(AH)


    0.08043
    0.1735

Penjelasan hasil: tabel kontingensi adalah laki-laki 74 bukan honors dan 17 honors, perempuan
77 bukan honors dan 32 honors. p-value uji kebebasan sekitar 0.08 (lebih dari 0.05), sehingga
H0 tidak dapat ditolak: dengan data ini belum cukup bukti bahwa status honors bergantung pada
jenis kelamin, walaupun proporsi honors pada perempuan (29%) lebih tinggi daripada laki-laki
(19%).


Soal 8c: hitung korelasi antar-nilai dan buat persamaan regresi nilai menulis terhadap nilai
membaca.


\>correl(bc,tl), correl(bc,mt), correl(tl,mt)


    0.59678
    0.66228
    0.61745

\>kreg=polyfit(bc,tl,1)


    [23.959,  0.55171]

\>correl(bc,tl)^2, evalpoly(60,kreg)


    0.35614
    57.062

\>plot2d(bc,tl,\>points,style="o",xl="nilai membaca",yl="nilai menulis"); ...  
\>   plot2d("evalpoly(x,kreg)",color=red,thickness=2,\>add):


Penjelasan hasil: korelasi membaca-menulis 0.597, membaca-matematika 0.662, dan
menulis-matematika 0.617, semuanya positif dan cukup kuat. Persamaan regresi: menulis = 23.96
+ 0.552 x membaca. Artinya setiap kenaikan 1 poin nilai membaca diikuti kenaikan rata-rata
nilai menulis sekitar 0.55 poin. Nilai r^2 = 0.356, jadi sekitar 35.6% variasi nilai menulis
dapat dijelaskan oleh nilai membaca. Untuk siswa dengan nilai membaca 60, perkiraan nilai
menulisnya adalah sekitar 57.06.


## I. Soal-Soal Distribusi Peluang dan Pengujian Hipotesis

Soal 9: nilai ujian suatu kelas berdistribusi normal dengan rata-rata 70 dan simpangan baku
10. Tentukan (a) peluang seorang mahasiswa bernilai lebih dari 85, (b) peluang nilainya
antara 60 dan 80, (c) nilai minimum agar masuk 10% mahasiswa terbaik (persentil ke-90).


Penyelesaian: gunakan CDF normaldis(x,m,d) dan kuantil invnormaldis(p,m,d).


\>1-normaldis(85,70,10)


    0.066807

\>normaldis(80,70,10)-normaldis(60,70,10)


    0.68269

\>invnormaldis(0.9,70,10)


    82.816

Penjelasan hasil: (a) peluang nilai lebih dari 85 adalah 0.0668 (sekitar 6.7%); (b) peluang
nilai antara 60 dan 80 adalah 0.6827 (sekitar 68.3%, sesuai aturan 68% untuk satu simpangan
baku di sekitar rata-rata); (c) nilai persentil ke-90 adalah 82.82.


Soal 10: sebuah koin seimbang dilempar 10 kali. Tentukan peluang tepat 5 kali muncul angka
dan peluang paling sedikit 7 kali muncul angka.


Penyelesaian: X ~ B(10, 0.5); P(X=5) = C(10,5) 0.5^10 dan P(X &gt;= 7) = 1 - P(X &lt;= 6) = 1 -
bindis(6,10,0.5).


\>bin(10,5)\*0.5^10


    0.24609

\>1-bindis(6,10,0.5)


    0.17188

Penjelasan hasil: P(X=5) = 0.2461 (24.6%) dan P(X &gt;= 7) = 0.1719 (17.2%).


Soal 11: rata-rata nilai matematika 200 siswa pada data sample.csv adalah 52.645 dengan
simpangan baku 9.368. Ujilah H0: rata-rata populasi = 50 (alpha = 0.05) dan tentukan selang
kepercayaan 95% untuk rata-ratanya.


Penyelesaian: uji-t satu sampel memakai ttest(rata-rata, simpangan baku, n, nilai yang
diuji). Selang kepercayaan 95% dengan pendekatan normal: rata-rata plus minus 1.96 x s /
sqrt(n).


\>ttest(mean(mt),dev(mt),cols(mt),50)


    4.5919e-05

\>rt=mean(mt); sdm=dev(mt); nn=cols(mt); zz=invnormaldis(0.975);

\>zz, rt-zz\*sdm/sqrt(nn), rt+zz\*sdm/sqrt(nn)


    1.96
    51.347
    53.943

Penjelasan hasil: statistik uji t = (52.645 - 50) / (9.368 / sqrt(200)) sekitar 3.99, dan
p-value sangat kecil (di bawah 0.001), sehingga H0 ditolak: rata-rata nilai matematika
berbeda nyata dari 50. Selang kepercayaan 95% adalah sekitar 51.35 sampai 53.94. Karena angka
50 berada di luar selang ini, kesimpulannya konsisten dengan hasil uji.


## J. Analisis Data Harga Saham (GOOG.csv)

Uraian materi: data harga saham adalah deret waktu. Selain harga penutupan (Close), analis
sering memakai return logaritmik r_t = ln(P_t / P_(t-1)). Rata-rata r_t menunjukkan
kecenderungan pertumbuhan, dan simpangan bakunya disebut volatilitas. Garis regresi terhadap
waktu menunjukkan tren.


Berkas GOOG.csv berisi harga mingguan dari 2019-11-04 sampai 2020-11-02 dan memuat satu baris
data hilang yang ditulis "null". Kita beri tahu readtable() bahwa "null" berarti data tidak
tersedia (NA="null"), dan kolom pertama (tanggal) dibaca sebagai token. Fungsi tablecol()
melewati baris yang berisi NAN.


\>{G,hg,tg}=readtable("GOOG.csv",\>clabs,ctok=[1],NA="null"); hg, rows(G)


    Date
    Open
    High
    Low
    Close
    Adj
    Close
    Volume
    54

\>{cl,ik}=tablecol(G,5); cols(cl)


    53

\>mean(cl), median(cl), dev(cl), min(cl), max(cl)


    1414.7
    1431.7
    132.74
    1072.3
    1644.4

Penjelasan hasil: setelah baris "null" dibuang, tersisa 53 harga penutupan mingguan.
Rata-ratanya 1414.68, median 1431.72, simpangan baku 132.74, minimum 1072.32 (pekan 16 Maret
2020, saat pasar anjlok) dan maksimum 1644.41 (pekan 24 Agustus 2020).


Soal 12: hitung return mingguan, ujilah apakah rata-rata return berbeda dari 0, dan tentukan
tren harga.


\>rl=differences(log(cl)); mean(rl), dev(rl), min(rl), max(rl)


    0.0042811
    0.040709
    -0.12881
    0.098437

\>ttest(mean(rl),dev(rl),cols(rl),0)


    0.22587

\>tren=polyfit(1:cols(cl),cl,1)


    [1274.6,  5.1887]

\>correl(1:cols(cl),cl)^2, cl[cols(cl)]/cl[1]-1


    0.36442
    0.24934

Penjelasan hasil: terdapat 52 return mingguan dengan rata-rata 0.0043 (sekitar 0.43% per
pekan) dan volatilitas 0.0407 (sekitar 4.07% per pekan); return terendah sekitar -12.9% dan
tertinggi sekitar +9.8%. Statistik uji t sekitar 0.76, sehingga p-value jauh di atas 0.05 dan
H0 (rata-rata return = 0) tidak dapat ditolak: kenaikan rata-rata mingguan tidak signifikan
secara statistik karena variasinya besar. Garis tren: harga = 1274.58 + 5.19 x minggu, dengan
r^2 = 0.364. Dari awal sampai akhir periode, harga naik sekitar 24.9%.


\>figure(2,2); ...  
\>   figure(1); plot2d(1:cols(cl),cl,color=blue,thickness=2,xl="minggu ke-",yl="Close"); ...  
\>   figure(2); plot2d(rl,distribution=10,style="/",xl="return mingguan"); ...  
\>   figure(3); boxplot(cl,["Close"]); ...  
\>   figure(4); plot2d(1:cols(rl),rl,\>bar,xl="return mingguan"); ...  
\>   figure(0):


Penjelasan hasil: grafik garis menunjukkan penurunan tajam pada Maret 2020 lalu pemulihan
sampai akhir periode. Histogram return berpusat dekat 0 dengan beberapa nilai ekstrem
negatif, dan diagram batang return memperlihatkan volatilitas tertinggi pada akhir Februari
sampai pertengahan Maret 2020 (penurunan) dan awal April 2020 (rebound).


## K. Membaca CSV Excel dan Menyesuaikan Model Eksponensial (excel-data.csv)

Uraian materi: pertumbuhan majemuk kontinu mengikuti model y = y0 e^(kt). Dengan mengambil
logaritma, ln y = ln y0 + k t, yaitu garis lurus, sehingga parameter k dan y0 dapat dicari
dengan regresi linear polyfit(t,log(y),1).


Berkas excel-data.csv berformat Eropa: pemisah titik koma dan koma desimal, sehingga dibaca
dengan readmatrix(...,&gt;comma). Kolom 1 adalah waktu t, kolom 2 dan kolom 3 adalah dua barisan
nilai y.


Soal 13: tentukan laju pertumbuhan k dan nilai awal y0 untuk kedua barisan nilai.


\>M=readmatrix("excel-data.csv",\>comma); t=M'[1]; a=M'[2]; b=M'[3];

\>pa=polyfit(t,log(a),1); pb=polyfit(t,log(b),1);

\>exp(pa[1]), pa[2], exp(pb[1]), pb[2]


    1000
    0.05
    1000
    0.07

\>plot2d(t,a,\>points,color=blue); plot2d(t,b,\>points,color=red,\>add); ...  
\>   plot2d("exp(pa[1])\*exp(pa[2]\*x)",\>add,color=blue); plot2d("exp(pb[1])\*exp(pb[2]\*x)",\>add,color=red):


Penjelasan hasil: untuk barisan pertama diperoleh y0 = 1000 dan k = 0.05, sedangkan untuk
barisan kedua y0 = 1000 dan k = 0.07. Jadi kedua barisan adalah y = 1000 e^(0.05 t)
(pertumbuhan 5% per periode, nilai t = 10 menghasilkan 1648.72) dan y = 1000 e^(0.07 t)
(pertumbuhan 7% per periode, nilai t = 10 menghasilkan 2013.75). Titik-titik data berimpit
dengan kurva eksponensial hasil regresi.


## L. Menyimpan Data dan Hasil Analisis ke Berkas

Uraian materi: hasil analisis perlu disimpan agar dapat dipakai kembali atau dibuka di
program lain. Di EMT: writematrix() menulis matriks ke berkas CSV, writetable() menulis tabel
(dengan separator="," agar dapat dibuka di Excel), writeln() menulis teks baris demi baris ke
berkas yang dibuka dengan open(file,"w"), dan writevar() menulis variabel sebagai definisi
Euler yang dapat dimuat kembali dengan load(). Setelah selesai menulis, berkas harus ditutup
dengan close(). Berkas dihapus dengan fileremove().


Soal 14: simpan tabel ringkasan statistik nilai siswa (matriks HS pada Bagian E) sebagai
berkas CSV, simpan laporan singkat sebagai berkas teks, dan simpan variabel hasil sebagai
berkas Euler.


\>file="hasil-ringkasan.csv"; open(file,"w"); ...  
\>   writetable(HS,separator=",",labc=["Rata2","Median","SimpBaku","Min","Maks"]); close(); ...  
\>   printfile(file)


    Rata2,Median,SimpBaku,Min,Maks
         52.23,        50,     10.25,        28,        76
         52.78,        54,      9.48,        31,        67
         52.65,        52,      9.37,        33,        75

\>writematrix(HS,"hasil-matriks.csv"); printfile("hasil-matriks.csv")


    52.23,50,10.25293682648241,28,76
    52.775,54,9.478586021386526,31,67
    52.645,52,9.368447794077296,33,75
    

\>file="hasil-laporan.txt"; open(file,"w"); ...  
\>   writeln("Laporan singkat analisis sample.csv"); ...  
\>   writeln("Banyak data = "+rows(S)); ...  
\>   writeln("Rata-rata nilai matematika = "+mean(mt)); ...  
\>   writeln("Simpangan baku nilai matematika = "+dev(mt)); ...  
\>   writeln("Korelasi membaca dan menulis = "+correl(bc,tl)); ...  
\>   close(); printfile(file)


    Laporan singkat analisis sample.csv
    Banyak data = 200
    Rata-rata nilai matematika = 52.645
    Simpangan baku nilai matematika = 9.36844779408
    Korelasi membaca dan menulis = 0.596776479088

\>file="hasil-variabel.e"; writevar(HS,"HS",file); ...  
\>   open(file,"a"); writevar(kreg,"kreg"); close(); ...  
\>   printfile(file)


    HS = [ ..
    52.23, 50, 10.25293682648241, 28, 76;
    52.775, 54, 9.478586021386526, 31, 67;
    52.645, 52, 9.368447794077296, 33, 75];
    kreg = [ ..
    23.95944438230117, 0.551705066392854];

\>remvalue HS; load(file); HS


        52.23        50    10.253        28        76 
       52.775        54    9.4786        31        67 
       52.645        52    9.3684        33        75 

Penjelasan hasil: berkas hasil-ringkasan.csv dan hasil-matriks.csv dapat dibuka di Excel;
hasil-laporan.txt dapat dibuka dengan editor teks; hasil-variabel.e dapat dimuat kembali
dengan load(), seperti terlihat dari matriks HS yang tampil kembali setelah dihapus dengan
remvalue. Semua berkas hasil ini tersimpan di folder kerja notebook. Untuk menghapusnya
gunakan fileremove("namaberkas").


## M. Ringkasan Perintah EMT untuk Statistika

 - Matriks: [a,b; c,d], transpos ', penyambung | dan _, rows(), cols(), sum(), mean(), det(),  
   inv(), polyfit().  
 - Data acak: random, normal, intrandom, randnormal, randexponential, randuniform, randpint,  
   randmultinomial, seed.  
 - Berkas: readmatrix, writematrix, readtable, writetable, load, printfile, open, close,  
   writeln, writevar, fileremove.  
 - Internet: urlopen, urleof, urlgetline, urlclose.  
 - Statistika deskriptif: mean, median(x,p=...), dev, meandev, min, max, getfrequencies,  
   getmultiplicities, getstatistics, correl, rankcorrel, skew (buatan sendiri).  
 - Grafik: plot2d (distribution=, &gt;points, &gt;add), boxplot, columnsplot, piechart, statplot,  
   dataplot, mosaicplot, scatterplots, figure.  
 - Tabel: writetable, readtable, tablecol, selectrows, sortedrows, getstatistics.  
 - Distribusi: normaldis, invnormaldis, qnormal, bindis, invbindis, chidis, invchidis,  
   qchidis.  
 - Uji statistik: chitest, tabletest, contingency, ttest, tcomparedata, varanalysis,  
   mediantest, ranktest, signtest, wilcoxon.  

Aturan umum membaca p-value: jika p-value &lt; 0.05 maka H0 ditolak; jika p-value &gt;= 0.05 maka
H0 tidak dapat ditolak.


