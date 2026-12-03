# Visualisasi dan Perhitungan Geometri dengan EMT
NAMA : Zidane Maulia Rahman


NIM : 25030630038


MATA KULIAH : Aplikasi Komputer (SMT60309)


KEGIATAN BELAJAR : Pekan 11-12, Visualisasi dan Perhitungan Geometri dengan EMT


Notebook ini membahas visualisasi (menggambar objek-objek geometri) dan perhitungan
geometri (analitik) dengan Euler Math Toolbox (EMT). Catatan berbahasa Inggris pada
notebook asli sudah diterjemahkan ke bahasa Indonesia. Pada setiap contoh ditambahkan
uraian materi (teori) dan ringkasan hasil. Latihan yang ada di notebook dikerjakan
dengan EMT, dan ditambahkan bagian tambahan berisi soal-soal geometri beserta
penyelesaian dan penjelasan hasilnya.


Hal-hal yang dipelajari dan dikerjakan:


1. Memanggil program geometry.e untuk menggunakan perintah-perintah atau fungsi-fungsi
geometri.


2. Mengatur luas bidang koordinat untuk menggambar objek-objek geometri.


3. Menggambar titik, ruas garis, garis, segi banyak, lingkaran, ellips, parabola,
hiperbola, dan objek geometri lainnya.


4. Menentukan titik tengah suatu ruas garis, titik potong dua garis, titik potong
garis dan lingkaran, serta titik potong dua lingkaran.


5. Menentukan persamaan garis yang melalui dua titik, garis sumbu suatu ruas garis,
garis bagi sudut, garis berat suatu segitiga, dan sebagainya.


6. Menentukan titik pusat dan jari-jari suatu lingkaran.


7. Menentukan persamaan lingkaran yang melalui tiga titik.


8. Menentukan titik pusat dan jari-jari lingkaran luar dan lingkaran dalam suatu
segitiga.


9. Menentukan persamaan dan menggambar parabola yang diketahui titik fokus dan garis
arahnya.


10. Menentukan persamaan dan menggambar ellips yang diketahui kedua titik fokusnya.


11. Melakukan berbagai perhitungan geometris, seperti jarak dua titik (panjang ruas
garis), luas segitiga, keliling segitiga, luas lingkaran, keliling lingkaran, dan
sebagainya.


Letak masing-masing topik di notebook ini: topik 1 dan 2 pada bagian Fungsi-fungsi
Geometri dan Contoh 1; topik 3 pada Contoh 1 dan Tambahan A; topik 4 dan 5 pada Contoh
1, Contoh 2, dan Tambahan B; topik 6, 7, dan 8 pada Contoh 1, Contoh 4, dan Tambahan
C; topik 9 pada Contoh 4 dan Tambahan D; topik 10 pada Contoh 3 dan Tambahan E; topik
11 pada Contoh 1, Contoh 3, Contoh 5, dan Tambahan F. Jawaban Latihan berada di bawah
soal Latihan masing-masing.


Cara menggunakan notebook: arahkan kursor ke setiap baris perintah yang diawali tanda
"&gt;" lalu tekan ENTER, urut mulai dari atas. Jika perintah diakhiri tanda titik dua
(:), gambar langsung disisipkan di notebook. Anda boleh mengubah perintah dan menekan
ENTER lagi untuk melihat perubahan hasilnya.


Catatan penting: EMT hanya mengingat fungsi geometri selama sesi berjalan. Jika notebook
ditutup lalu dibuka kembali, jalankan dulu perintah "load geometry" (tekan ENTER pada
perintah tersebut) sebelum menjalankan perintah lain. Setiap contoh di bawah juga
memuat geometry.e di awalnya agar tidak terjadi galat "Function ... not found".


Euler menyediakan beberapa fungsi untuk melakukan visualisasi dan perhitungan geometri, baik
secara numerik maupun analitik (seperti biasanya tentunya, menggunakan Maxima).
Fungsi-fungsi untuk visualisasi dan perhitungan geometri tersebut disimpan di dalam file
program "geometry.e", sehingga file tersebut harus dipanggil sebelum menggunakan
fungsi-fungsi atau perintah-perintah untuk geometri.


\>load geometry


    Numerical and symbolic geometry.

## Fungsi-fungsi Geometri

Fungsi-fungsi untuk Menggambar Objek Geometri:


  defaultd:=textheight()*1.5: nilai asli untuk parameter d  
  setPlotRange(x1,x2,y1,y2): menentukan rentang x dan y pada bidang koordinat  
  setPlotRange(r): pusat bidang koordinat (0,0) dan batas-batas sumbu-x dan y adalah -r sd r  
  plotPoint (P, "P"): menggambar titik P dan diberi label "P"  
  plotSegment (A,B, "AB", d): menggambar ruas garis AB, diberi label "AB" sejauh d  
  plotLine (g, "g", d): menggambar garis g diberi label "g" sejauh d  
  plotCircle (c,"c",v,d): Menggambar lingkaran c dan diberi label "c"  
  plotLabel (label, P, V, d): menuliskan label pada posisi P  

Fungsi-fungsi Geometri Analitik (numerik maupun simbolik):


  turn(v, phi): memutar vektor v sejauh phi  
  turnLeft(v):   memutar vektor v ke kiri  
  turnRight(v):  memutar vektor v ke kanan  
  normalize(v): normal vektor v  
  crossProduct(v, w): hasil kali silang vektorv dan w.  
  lineThrough(A, B): garis melalui A dan B, hasilnya [a,b,c] sdh. ax+by=c.  
  lineWithDirection(A,v): garis melalui A searah vektor v  
  getLineDirection(g): vektor arah (gradien) garis g  
  getNormal(g): vektor normal (tegak lurus) garis g  
  getPointOnLine(g):  titik pada garis g  
  perpendicular(A, g):  garis melalui A tegak lurus garis g  
  parallel (A, g):  garis melalui A sejajar garis g  
  lineIntersection(g, h):  titik potong garis g dan h  
  projectToLine(A, g):   proyeksi titik A pada garis g  
  distance(A, B):  jarak titik A dan B  
  distanceSquared(A, B):  kuadrat jarak A dan B  
  quadrance(A, B): kuadrat jarak A dan B  
  areaTriangle(A, B, C):  luas segitiga ABC  
  computeAngle(A, B, C):   besar sudut &lt;ABC  
  angleBisector(A, B, C): garis bagi sudut &lt;ABC  
  circleWithCenter (A, r): lingkaran dengan pusat A dan jari-jari r  
  getCircleCenter(c):  pusat lingkaran c  
  getCircleRadius(c):  jari-jari lingkaran c  
  circleThrough(A,B,C):  lingkaran melalui A, B, C  
  middlePerpendicular(A, B): titik tengah AB  
  lineCircleIntersections(g, c): titik potong garis g dan lingkaran c  
  circleCircleIntersections (c1, c2):  titik potong lingkaran c1 dan c2  
  planeThrough(A, B, C):  bidang melalui titik A, B, C  

Fungsi-fungsi Khusus Untuk Geometri Simbolik:


  getLineEquation (g,x,y): persamaan garis g dinyatakan dalam x dan y  
  getHesseForm (g,x,y,A): bentuk Hesse garis g dinyatakan dalam x dan y dengan titik A pada  
  sisi positif (kanan/atas) garis  
  quad(A,B): kuadrat jarak AB  
  spread(a,b,c): Spread segitiga dengan panjang sisi-sisi a,b,c, yakni sin(alpha)^2 dengan  
  alpha sudut yang menghadap sisi a.  
  crosslaw(a,b,c,sa): persamaan 3 quads dan 1 spread pada segitiga dengan panjang sisi a, b, c.  
  triplespread(sa,sb,sc): persamaan 3 spread sa,sb,sc yang membentuk suatu segitiga  
  doublespread(sa): Spread sudut rangkap Spread 2*phi, dengan sa=sin(phi)^2 spread a.  

## Contoh 1: Luas, Lingkaran Luar, Lingkaran Dalam Segitiga

## Uraian Materi

Pada geometri analitik bidang, objek-objek geometri dinyatakan dengan koordinat.
Sebuah titik P = (x,y) dinyatakan sebagai vektor [x,y]. Konsep-konsep dasar yang
dipakai pada Contoh 1 adalah sebagai berikut.


* 
Garis dengan persamaan ax + by = c disimpan sebagai vektor [a,b,c] oleh geometry.e.
* Dua garis tegak lurus jika hasil kali gradiennya -1, dan garis yang tegak lurus garis
* g melalui titik A disebut garis tegak lurus dari A ke g. Titik potongnya dengan g
* adalah proyeksi A pada g.

* 
Jarak dua titik A = (x1,y1) dan B = (x2,y2) adalah d(A,B) = akar((x2-x1)^2 +
* (y2-y1)^2).

* 
Luas segitiga ABC dengan rumus determinan: L = (1/2) |x1(y2-y3) + x2(y3-y1) +
* x3(y1-y2)|.

* 
Lingkaran luar segitiga melalui ketiga titik sudutnya. Pusatnya adalah titik potong
* ketiga garis sumbu sisi, dan jari-jarinya R = abc/(4L).

* 
Lingkaran dalam segitiga menyinggung ketiga sisi. Pusatnya adalah titik potong
* ketiga garis bagi sudut, dan jari-jarinya r = L/s dengan s = (a+b+c)/2 adalah setengah
* keliling.


Untuk menggambar objek-objek geometri, langkah pertama adalah menentukan rentang sumbu-sumbu
koordinat. Semua objek geometri akan digambar pada satu bidang koordinat, sampai didefinisikan
bidang koordinat yang baru.
Pastikan geometry.e sudah dimuat sebelum memakai fungsi-fungsi geometri. Perintah
load geometry aman dijalankan ulang kapan saja. Jika belum dimuat, EMT menampilkan
galat "Function ... not found".


\>load geometry;

\>setPlotRange(-0.5,2.5,-0.5,2.5); // mendefinisikan bidang koordinat baru 


Sekarang tentukan tiga titik dan gambarlah titik-titik tersebut.


\>A=[1,0]; plotPoint(A,"A"); // definisi dan gambar tiga titik

\>B=[0,1]; plotPoint(B,"B");

\>C=[2,2]; plotPoint(C,"C");


Kemudian gambar tiga ruas garis.


\>plotSegment(A,B,"c"); // c=AB

\>plotSegment(B,C,"a"); // a=BC

\>plotSegment(A,C,"b"); // b=AC


Fungsi-fungsi geometri mencakup fungsi untuk membuat garis dan lingkaran. Format garis
adalah [a,b,c], yang menyatakan garis dengan persamaan ax+by=c.


\>lineThrough(B,C) // garis yang melalui B dan C


    [-1,  2,  2]

Hitung garis yang tegak lurus BC dan melalui A.


\>h=perpendicular(A,lineThrough(B,C)); // garis h tegak lurus BC melalui A


Kemudian cari titik potongnya dengan BC.


\>D=lineIntersection(h,lineThrough(B,C)); // D adalah titik potong h dan BC


Gambar titik potong tersebut.


\>plotPoint(D,value=1); // koordinat D ditampilkan

\>aspect(1); plotSegment(A,D): // tampilkan semua gambar hasil plot...()


![images/TugasAplikom6Zidane25030630038-001.png](images/TugasAplikom6Zidane25030630038-001.png)

Hitung luas ABC:


\>norm(A-D)\*norm(B-C)/2 // AD=norm(A-D), BC=norm(B-C)


    1.5

Bandingkan dengan rumus determinan.


\>areaTriangle(A,B,C) // hitung luas segitiga langsung dengan fungsi


    1.5

Cara lain menghitung luas segitiga ABC:


\>distance(A,D)\*distance(B,C)/2


    1.5

Besar sudut di titik C.


\>degprint(computeAngle(B,C,A))


    36°52'11.63''

Sekarang gambar lingkaran luar segitiga.


\>c=circleThrough(A,B,C); // lingkaran luar segitiga ABC

\>R=getCircleRadius(c); // jari2 lingkaran luar 

\>O=getCircleCenter(c); // titik pusat lingkaran c 

\>plotPoint(O,"O"); // gambar titik "O"

\>plotCircle(c,"Lingkaran luar segitiga ABC"):


![images/TugasAplikom6Zidane25030630038-002.png](images/TugasAplikom6Zidane25030630038-002.png)

Tampilkan koordinat titik pusat dan jari-jari lingkaran luar.


\>O, R


    [1.16667,  1.16667]
    1.17851130198

Sekarang akan digambar lingkaran dalam segitiga ABC. Titik pusat lingkaran dalam adalah
titik potong garis-garis bagi sudut.


\>l=angleBisector(A,C,B); // garis bagi <ACB

\>g=angleBisector(C,A,B); // garis bagi <CAB

\>P=lineIntersection(l,g) // titik potong kedua garis bagi sudut


    [0.86038,  0.86038]

Tambahkan semuanya ke dalam gambar.


\>color(5); plotLine(l); plotLine(g); color(1); // gambar kedua garis bagi sudut

\>plotPoint(P,"P"); // gambar titik potongnya

\>r=norm(P-projectToLine(P,lineThrough(A,B))) // jari-jari lingkaran dalam


    0.509653732104

\>plotCircle(circleWithCenter(P,r),"Lingkaran dalam segitiga ABC"): // gambar lingkaran dalam


![images/TugasAplikom6Zidane25030630038-003.png](images/TugasAplikom6Zidane25030630038-003.png)

## Latihan

1. Tentukan ketiga titik singgung lingkaran dalam dengan sisi-sisi segitiga ABC.


2. Gambar segitiga dengan titik-titik sudut ketiga titik singgung tersebut. Merupakan segitiga apakah itu?


3. Hitung luas segitiga tersebut.


4. Tunjukkan bahwa garis bagi sudut yang ke tiga juga melalui titik pusat lingkaran dalam.


5. Gambar jari-jari lingkaran dalam.


6. Hitung luas lingkaran luar dan luas lingkaran dalam segitiga ABC. Adakah hubungan antara luas kedua lingkaran tersebut
dengan luas segitiga ABC?


## Jawaban Latihan Contoh 1

Segitiga yang dipakai tetap A(1,0), B(0,1), C(2,2). Pertama gambar ulang segitiga,
lingkaran luar, dan lingkaran dalamnya sebagai dasar untuk semua jawaban latihan. P
adalah pusat lingkaran dalam, r jari-jarinya, O pusat lingkaran luar, dan R
jari-jarinya.


\>setPlotRange(-0.5,2.5,-0.5,2.5); aspect(1); ...  
\>   A=[1,0]; B=[0,1]; C=[2,2]; ...  
\>   plotPoint(A,"A"); plotPoint(B,"B"); plotPoint(C,"C"); ...  
\>   plotSegment(A,B,""); plotSegment(B,C,""); plotSegment(C,A,""); ...  
\>   cLuar=circleThrough(A,B,C); R=getCircleRadius(cLuar); O=getCircleCenter(cLuar); ...  
\>   P=lineIntersection(angleBisector(A,C,B),angleBisector(C,A,B)); ...  
\>   r=norm(P-projectToLine(P,lineThrough(A,B))); ...  
\>   plotCircle(cLuar,""); plotCircle(circleWithCenter(P,r),""); plotPoint(O,"O"); plotPoint(P,"P");


## Latihan 1: Titik singgung lingkaran dalam dengan sisi-sisi segitiga ABC

Titik singgung adalah kaki garis tegak lurus dari pusat lingkaran dalam P ke setiap
sisi, sehingga dapat dihitung dengan projectToLine.


\>T1=projectToLine(P,lineThrough(A,B)) // titik singgung pada sisi AB


    [0.5,  0.5]

\>T2=projectToLine(P,lineThrough(B,C)) // titik singgung pada sisi BC


    [0.632456,  1.31623]

\>T3=projectToLine(P,lineThrough(C,A)) // titik singgung pada sisi CA


    [1.31623,  0.632456]

Penjelasan hasil: titik-titik singgungnya adalah T1 = (0.5, 0.5), T2 = (0.6325,
1.3162), dan T3 = (1.3162, 0.6325). Ketiganya berjarak r = 0.5097 dari P.


## Latihan 2: Segitiga dengan titik-titik sudut titik singgung

\>plotPoint(T1,"T1"); plotPoint(T2,"T2"); plotPoint(T3,"T3"); ...  
\>   color(3); plotSegment(T1,T2,""); plotSegment(T2,T3,""); plotSegment(T3,T1,""); color(1):


![images/TugasAplikom6Zidane25030630038-004.png](images/TugasAplikom6Zidane25030630038-004.png)

\>distance(T1,T2), distance(T2,T3), distance(T3,T1) // panjang sisi-sisinya


    0.826905214631
    0.966999966873
    0.826905214631

Penjelasan hasil: sisi-sisinya 0.8269, 0.9670, dan 0.8269, sehingga dua sisinya sama
panjang. Segitiga ini disebut segitiga kontak (segitiga singgung), dan di sini
berbentuk segitiga sama kaki dengan T1 sebagai titik puncak. Hal ini wajar karena
segitiga ABC sendiri sama kaki (CA = CB = akar(5)), sehingga garis bagi sudut C adalah
sumbu simetri seluruh gambar.


## Latihan 3: Luas segitiga kontak

\>abs(areaTriangle(T1,T2,T3)) // luas segitiga T1T2T3


    0.324341649025

Penjelasan hasil: luasnya 0.3243 satuan luas. Nilai mutlak diperlukan karena
areaTriangle memberi nilai bertanda yang bergantung pada arah urutan titik.


## Latihan 4: Garis bagi sudut ketiga melalui pusat lingkaran dalam

Pusat P diperoleh dari garis bagi sudut C dan sudut A. Kita periksa bahwa garis bagi
sudut B juga melalui P: substitusi P ke persamaan garis ax + by = c harus menghasilkan
nol.


\>m=angleBisector(A,B,C); color(4); plotLine(m,""); color(1):


![images/TugasAplikom6Zidane25030630038-005.png](images/TugasAplikom6Zidane25030630038-005.png)

\>m[1]\*P[1]+m[2]\*P[2]-m[3] // bernilai 0 jika P pada garis m


    0

Penjelasan hasil: hasilnya 0 (atau mendekati 0 dalam galat pembulatan, misalnya
1e-16), sehingga ketiga garis bagi sudut bertemu di satu titik, yaitu P. Ini sesuai
teorema bahwa ketiga garis bagi sudut segitiga konkuren di pusat lingkaran dalam.


## Latihan 5: Jari-jari lingkaran dalam

\>color(5); plotSegment(P,T1,""); plotSegment(P,T2,""); plotSegment(P,T3,""); color(1):


![images/TugasAplikom6Zidane25030630038-006.png](images/TugasAplikom6Zidane25030630038-006.png)

Penjelasan hasil: ketiga ruas garis hijau dari P ke T1, T2, T3 adalah jari-jari
lingkaran dalam, masing-masing tegak lurus sisi segitiga dan sama panjang 0.5097.


## Latihan 6: Luas lingkaran luar dan luas lingkaran dalam

\>L=abs(areaTriangle(A,B,C)); aa=distance(B,C); bb=distance(C,A); cc0=distance(A,B); s=(aa+bb+cc0)/2;

\>pi\*R^2, pi\*r^2 // luas lingkaran luar dan lingkaran dalam


    4.36332312999
    0.81601903655

\>r\*s, L, aa\*bb\*cc0/(4\*R) // L = r.s = abc/(4R)


    1.5
    1.5
    1.5

\>R/r, norm(O-P)^2, R\*(R-2\*r) // R \>= 2r dan OI^2 = R(R-2r) (rumus Euler)


    2.31237647787
    0.187623522129
    0.187623522129

Penjelasan hasil: luas lingkaran luar pi R^2 = 4.3633 dan luas lingkaran dalam pi r^2
= 0.8160, dengan perbandingan (R/r)^2 = 5.3471. Hubungan dengan luas segitiga L = 1.5:
L = r s = 1.5 dan L = abc/(4R) = 1.5. Selain itu R/r = 2.3124 yang lebih dari 2
(ketaksamaan Euler R &gt;= 2r), dan jarak OI memenuhi OI^2 = R(R - 2r) = 0.1876.


# Contoh 2: Geometri Simbolik

## Uraian Materi

Dengan Maxima, perhitungan geometri dapat dilakukan secara simbolik sehingga hasilnya
eksak (dalam bentuk pecahan dan akar) dan bahkan berlaku untuk koordinat umum seperti
(x1,y1). Variabel simbolik didefinisikan dengan operator &amp;= dan hasilnya dapat
ditampilkan dalam bentuk LaTeX dengan awalan $. Fungsi getLineEquation dan
getCircleEquation mengubah representasi [a,b,c] menjadi persamaan dalam x dan y. Hasil
numerik dapat diperoleh kembali dengan mengevaluasi variabel simbolik, misalnya P().


Dua garis dengan gradien m1 dan m2 saling tegak lurus jika dan hanya jika m1 m2 = -1.
Garis sumbu ruas garis AB adalah tempat kedudukan titik-titik yang berjarak sama ke A
dan ke B, sehingga garis ini melalui titik tengah AB dan tegak lurus AB.


Kita dapat menghitung geometri secara eksak dan simbolik dengan Maxima.


File geometry.e menyediakan fungsi-fungsi yang sama (dan lebih banyak) di Maxima.
Namun, sekarang kita dapat melakukan perhitungan simbolik.


\>load geometry;

\>A &= [1,0]; B &= [0,1]; C &= [2,2]; // menentukan tiga titik A, B, C


Fungsi-fungsi untuk garis dan lingkaran bekerja sama seperti fungsi-fungsi Euler,
tetapi menghasilkan perhitungan simbolik.


\>c &= lineThrough(B,C) // c=BC


    
                                 [- 1, 2, 2]
    

Kita dapat dengan mudah memperoleh persamaan suatu garis.


\>$getLineEquation(c,x,y), $solve(%,y) | expand // persamaan garis c


$$2\,y-x=2$$$$\left[ y=\frac{x}{2}+1 \right] $$\>$getLineEquation(lineThrough([x1,y1],[x2,y2]),x,y), $solve(%,y) // persamaan garis melalui(x1, y1) dan (x2, y2)


$$x\,\left({\it y_1}-{\it y_2}\right)+\left({\it x_2}-{\it x_1}
 \right)\,y={\it x_1}\,\left({\it y_1}-{\it y_2}\right)+\left(
 {\it x_2}-{\it x_1}\right)\,{\it y_1}$$$$\left[ y=\frac{-\left({\it x_1}-x\right)\,{\it y_2}-\left(x-
 {\it x_2}\right)\,{\it y_1}}{{\it x_2}-{\it x_1}} \right] $$\>$getLineEquation(lineThrough(A,[x1,y1]),x,y) // persamaan garis melalui A dan (x1, y1)


$$\left({\it x_1}-1\right)\,y-x\,{\it y_1}=-{\it y_1}$$\>h &= perpendicular(A,lineThrough(B,C)) // h melalui A tegak lurus BC


    
                                  [2, 1, 2]
    

\>Q &= lineIntersection(c,h) // Q titik potong garis c=BC dan h


    
                                     2  6
                                    [-, -]
                                     5  5
    

\>$projectToLine(A,lineThrough(B,C)) // proyeksi A pada BC


$$\left[ \frac{2}{5} , \frac{6}{5} \right] $$\>$distance(A,Q) // jarak AQ


$$\frac{3}{\sqrt{5}}$$\>cc &= circleThrough(A,B,C); $cc // (titik pusat dan jari-jari) lingkaran melalui A, B, C


$$\left[ \frac{7}{6} , \frac{7}{6} , \frac{5}{3\,\sqrt{2}} \right] $$\>r&=getCircleRadius(cc); $r , $float(r) // tampilkan nilai jari-jari


$$\frac{5}{3\,\sqrt{2}}$$$$1.178511301977579$$\>$computeAngle(A,C,B) // nilai <ACB


$$\arccos \left(\frac{4}{5}\right)$$\>$solve(getLineEquation(angleBisector(A,C,B),x,y),y)[1] // persamaan garis bagi <ACB


$$y=x$$\>P &= lineIntersection(angleBisector(A,C,B),angleBisector(C,B,A)); $P // titik potong 2 garis bagi sudut


$$\left[ \frac{\sqrt{2}\,\sqrt{5}+2}{6} , \frac{\sqrt{2}\,\sqrt{5}+2
 }{6} \right] $$\>P() // hasilnya sama dengan perhitungan sebelumnya


    [0.86038,  0.86038]

## Titik Potong Garis dan Lingkaran

Tentu saja, kita juga dapat memotongkan garis dengan lingkaran, dan lingkaran dengan
lingkaran.


\>A &:= [1,0]; c=circleWithCenter(A,4);

\>B &:= [1,2]; C &:= [2,1]; l=lineThrough(B,C);

\>setPlotRange(5); plotCircle(c); plotLine(l);


Titik potong suatu garis dengan lingkaran menghasilkan dua titik dan banyaknya titik
potong.


\>{P1,P2,f}=lineCircleIntersections(l,c);

\>P1, P2, f


    [4.64575,  -1.64575]
    [-0.645751,  3.64575]
    2

\>plotPoint(P1); plotPoint(P2):


![images/TugasAplikom6Zidane25030630038-020.png](images/TugasAplikom6Zidane25030630038-020.png)

Hal yang sama dilakukan di Maxima.


\>c &= circleWithCenter(A,4) // lingkaran dengan pusat A jari-jari 4


    
                                  [1, 0, 4]
    

\>l &= lineThrough(B,C) // garis l melalui B dan C


    
                                  [1, 1, 3]
    

\>$lineCircleIntersections(l,c) | radcan, // titik potong lingkaran c dan garis l


$$\left[ \left[ \sqrt{7}+2 , 1-\sqrt{7} \right]  , \left[ 2-\sqrt{7}
  , \sqrt{7}+1 \right]  \right] $$Akan ditunjukkan bahwa sudut-sudut yang menghadap busur yang sama adalah sama besar.


\>C=A+normalize([-2,-3])\*4; plotPoint(C); plotSegment(P1,C); plotSegment(P2,C);

\>degprint(computeAngle(P1,C,P2))


    69°17'42.68''

\>C=A+normalize([-4,-3])\*4; plotPoint(C); plotSegment(P1,C); plotSegment(P2,C);

\>degprint(computeAngle(P1,C,P2))


    69°17'42.68''

\>insimg;


![images/TugasAplikom6Zidane25030630038-022.png](images/TugasAplikom6Zidane25030630038-022.png)

## Garis Sumbu

Berikut adalah langkah-langkah menggambar garis sumbu ruas garis AB:


1. Gambar lingkaran dengan pusat A melalui B.


2. Gambar lingkaran dengan pusat B melalui A.


3. Tarik garis melalui kedua titik potong kedua lingkaran tersebut. Garis ini merupakan
garis sumbu (melalui titik tengah dan tegak lurus) AB.


\>A=[2,2]; B=[-1,-2];

\>c1=circleWithCenter(A,distance(A,B));

\>c2=circleWithCenter(B,distance(A,B));

\>{P1,P2,f}=circleCircleIntersections(c1,c2);

\>l=lineThrough(P1,P2);

\>setPlotRange(5); plotCircle(c1); plotCircle(c2);

\>plotPoint(A); plotPoint(B); plotSegment(A,B); plotLine(l):


![images/TugasAplikom6Zidane25030630038-023.png](images/TugasAplikom6Zidane25030630038-023.png)

Selanjutnya, kita lakukan hal yang sama di Maxima dengan koordinat umum.


\>A &= [a1,a2]; B &= [b1,b2];

\>c1 &= circleWithCenter(A,distance(A,B));

\>c2 &= circleWithCenter(B,distance(A,B));

\>P &= circleCircleIntersections(c1,c2); P1 &= P[1]; P2 &= P[2];


Persamaan titik-titik potongnya cukup rumit. Namun kita dapat menyederhanakannya jika
diselesaikan untuk y.


\>g &= getLineEquation(lineThrough(P1,P2),x,y);

\>$solve(g,y)


$$\left[ y=\frac{-\left(2\,{\it b_1}-2\,{\it a_1}\right)\,x+{\it b_2}
 ^2+{\it b_1}^2-{\it a_2}^2-{\it a_1}^2}{2\,{\it b_2}-2\,{\it a_2}}
  \right] $$Hasil ini memang sama dengan garis sumbu yang dihitung dengan cara yang sama sekali
berbeda.


\>$solve(getLineEquation(middlePerpendicular(A,B),x,y),y)


$$\left[ y=\frac{-\left(2\,{\it b_1}-2\,{\it a_1}\right)\,x+{\it b_2}
 ^2+{\it b_1}^2-{\it a_2}^2-{\it a_1}^2}{2\,{\it b_2}-2\,{\it a_2}}
  \right] $$\>h &=getLineEquation(lineThrough(A,B),x,y);

\>$solve(h,y)


$$\left[ y=\frac{\left({\it b_2}-{\it a_2}\right)\,x-{\it a_1}\,
 {\it b_2}+{\it a_2}\,{\it b_1}}{{\it b_1}-{\it a_1}} \right] $$Perhatikan hasil kali gradien garis g dan h adalah:


Artinya kedua garis tegak lurus.


## Ringkasan Hasil

Pada Contoh 2, perhitungan yang sama dengan Contoh 1 dilakukan secara simbolik.
Hasilnya eksak: garis BC adalah -x + 2y = 2 atau y = x/2 + 1, kaki garis tinggi dari A
adalah (2/5, 6/5) dengan jarak AQ = 3/akar(5), pusat lingkaran luar (7/6, 7/6) dengan
jari-jari 5/(3 akar(2)) kira-kira 1.1785, dan pusat lingkaran dalam sama dengan hasil
numerik (0.8604, 0.8604). Garis sumbu AB yang dibentuk dari dua lingkaran berpotongan
terbukti sama dengan garis sumbu hasil fungsi middlePerpendicular, dan hasil kali
gradiennya dengan garis AB adalah -1 sehingga tegak lurus.


# Contoh 3: Rumus Heron

## Uraian Materi

Rumus Heron menyatakan luas segitiga dari panjang sisi-sisinya saja. Jika s adalah
setengah keliling, maka


Rumus ini diturunkan dengan menempatkan C di (0,0), B di (a,0), dan A di (x,y). Luas
segitiga adalah (1/2) a y dengan y diperoleh dari sistem x^2 + y^2 = b^2 dan (x-a)^2 +
y^2 = c^2. Beberapa fakta lain yang dibuktikan pada contoh ini: tempat kedudukan titik
C dengan b + c = d konstan adalah sebuah ellips dengan fokus A dan B; di antara semua
segitiga dengan keliling tetap, luas maksimum dicapai oleh segitiga sama sisi; dan
jari-jari lingkaran luar memenuhi aturan sinus a/sin(alpha) = 2R.


Rumus Heron menyatakan bahwa luas segitiga dengan panjang sisi-sisi a, b dan c adalah:


atau bisa ditulis dalam bentuk lain:


Untuk membuktikan hal ini kita misalkan C(0,0), B(a,0) dan A(x,y), b=AC, c=AB. Luas segitiga
ABC adalah


Nilai y didapat dengan menyelesaikan sistem persamaan:


\>load geometry;


Hapus nilai simbolik sisa dari Contoh 2 (misalnya c = garis BC) agar tidak mengganggu
perhitungan di bawah, yang memakai a, b, c, x, y sebagai variabel bebas.


\>&remvalue(a,b,c,x,y,sol,ysol);

\>setPlotRange(-1,10,-1,8); plotPoint([0,0], "C(0,0)"); plotPoint([5.5,0], "B(a,0)");  ...  
\>    plotPoint([7.5,6], "A(x,y)");

\>plotSegment([0,0],[5.5,0], "a",25); plotSegment([5.5,0],[7.5,6],"c",15);  ...  
\>   plotSegment([0,0],[7.5,6],"b",25); 

\>plotSegment([7.5,6],[7.5,0],"t=y",25):


![images/TugasAplikom6Zidane25030630038-027.png](images/TugasAplikom6Zidane25030630038-027.png)

\>&assume(a\>0); sol &= solve([x^2+y^2=b^2,(x-a)^2+y^2=c^2],[x,y])


    
                     2    2    2
                  - c  + b  + a
            [[x = --------------, y = 
                       2 a
              4      2  2      2  2    4      2  2    4
      sqrt(- c  + 2 b  c  + 2 a  c  - b  + 2 a  b  - a )
    - --------------------------------------------------], 
                             2 a
            2    2    2
         - c  + b  + a
    [x = --------------, y = 
              2 a
            4      2  2      2  2    4      2  2    4
    sqrt(- c  + 2 b  c  + 2 a  c  - b  + 2 a  b  - a )
    --------------------------------------------------]]
                           2 a
    

Ambil solusi untuk y.


\>ysol &= y with sol[2][2]; $'y=sqrt(factor(ysol^2))


$$y=\frac{\sqrt{\left(-c+b+a\right)\,\left(c-b+a\right)\,\left(c+b-a
 \right)\,\left(c+b+a\right)}}{2\,a}$$Kita memperoleh rumus Heron.
Fungsi ini diberi nama Heron (bukan H) agar tidak bentrok dengan titik tinggi H pada Contoh 4.


\>function Heron(a,b,c) &= sqrt(factor((ysol\*a/2)^2)); $'Heron(a,b,c)=Heron(a,b,c)


$${\it Heron}\left(a , b , c\right)=\frac{\sqrt{\left(-c+b+a\right)\,
 \left(c-b+a\right)\,\left(c+b-a\right)\,\left(c+b+a\right)}}{4}$$\>$'Luas=Heron(2,5,6) // luas segitiga dengan panjang sisi-sisi 2, 5, 6


$${\it Luas}=\frac{3\,\sqrt{39}}{4}$$Tentu saja, setiap segitiga siku-siku adalah kasus yang sudah terkenal.


\>Heron(3,4,5) //luas segitiga siku-siku dengan panjang sisi 3, 4, 5


    6

Jelas juga bahwa ini adalah segitiga dengan luas maksimum untuk dua sisi 3 dan 4.


\>aspect (1.5); plot2d(&Heron(3,4,x),1,7): // Kurva luas segitiga dengan panjang sisi 3, 4, x (1<= x <=7)


![images/TugasAplikom6Zidane25030630038-031.png](images/TugasAplikom6Zidane25030630038-031.png)

Kasus umumnya juga dapat dikerjakan.


\>$solve(diff(Heron(a,b,c)^2,c)=0,c)


$$\left[ c=-\sqrt{b^2+a^2} , c=\sqrt{b^2+a^2} , c=0 \right] $$Sekarang kita cari himpunan semua titik yang memenuhi b+c=d untuk suatu konstanta d.
Sudah diketahui bahwa himpunan ini berupa ellips.


\>s1 &= subst(d-c,b,sol[2]); $s1


$$\left[ x=\frac{\left(d-c\right)^2-c^2+a^2}{2\,a} , y=\frac{\sqrt{-
 \left(d-c\right)^4+2\,c^2\,\left(d-c\right)^2+2\,a^2\,\left(d-c
 \right)^2-c^4+2\,a^2\,c^2-a^4}}{2\,a} \right] $$Dan jadikan fungsi dari hasil ini.


\>function fx(a,c,d) &= rhs(s1[1]); $fx(a,c,d), function fy(a,c,d) &= rhs(s1[2]); $fy(a,c,d)


$$\frac{\left(d-c\right)^2-c^2+a^2}{2\,a}$$$$\frac{\sqrt{-\left(d-c\right)^4+2\,c^2\,\left(d-c\right)^2+2\,a^2\,
 \left(d-c\right)^2-c^4+2\,a^2\,c^2-a^4}}{2\,a}$$Sekarang kita dapat menggambar himpunan tersebut. Sisi b berubah dari 1 sampai 4.
Sudah diketahui bahwa kita memperoleh sebuah ellips.


\>aspect(1); plot2d(&fx(3,x,5),&fy(3,x,5),xmin=1,xmax=4,square=1):


![images/TugasAplikom6Zidane25030630038-036.png](images/TugasAplikom6Zidane25030630038-036.png)

Kita dapat memeriksa persamaan umum ellips ini, yaitu


dengan (xm,ym) adalah titik pusat, dan u dan v adalah setengah sumbu-sumbunya.


\>$ratsimp((fx(a,c,d)-a/2)^2/u^2+fy(a,c,d)^2/v^2 with [u=d/2,v=sqrt(d^2-a^2)/2])


$$1$$Kita melihat bahwa tinggi, dan dengan demikian luas segitiga, maksimum untuk x=0. Jadi
luas segitiga dengan a+b+c=d maksimum jika segitiga tersebut sama sisi. Kita ingin
menurunkannya secara analitik.


\>eqns &= [diff(Heron(a,b,d-(a+b))^2,a)=0,diff(Heron(a,b,d-(a+b))^2,b)=0]; $eqns


$$\left[ \frac{d\,\left(d-2\,a\right)\,\left(d-2\,b\right)}{8}-\frac{
 \left(-d+2\,b+2\,a\right)\,d\,\left(d-2\,b\right)}{8}=0 , \frac{d\,
 \left(d-2\,a\right)\,\left(d-2\,b\right)}{8}-\frac{\left(-d+2\,b+2\,
 a\right)\,d\,\left(d-2\,a\right)}{8}=0 \right] $$Kita memperoleh beberapa minimum, yang berkaitan dengan segitiga yang salah satu
sisinya 0, dan solusi a=b=c=d/3.


\>$solve(eqns,[a,b])


$$\left[ \left[ a=\frac{d}{3} , b=\frac{d}{3} \right]  , \left[ a=0
  , b=\frac{d}{2} \right]  , \left[ a=\frac{d}{2} , b=0 \right]  , 
 \left[ a=\frac{d}{2} , b=\frac{d}{2} \right]  \right] $$Ada juga metode Lagrange, yaitu memaksimumkan Heron(a,b,c)^2 terhadap kendala a+b+c=d.


\>&solve([diff(Heron(a,b,c)^2,a)=la,diff(Heron(a,b,c)^2,b)=la, ...  
\>      diff(Heron(a,b,c)^2,c)=la,a+b+c=d],[a,b,c,la])


    
                         d      d
            [[a = 0, b = -, c = -, la = 0], 
                         2      2
         d             d                d      d
    [a = -, b = 0, c = -, la = 0], [a = -, b = -, c = 0, la = 0], 
         2             2                2      2
                                3
         d      d      d       d
    [a = -, b = -, c = -, la = ---]]
         3      3      3       108
    

Kita dapat membuat gambar dari situasi ini.


Pertama tentukan titik-titik di Maxima.


\>A &= at([x,y],sol[2]); $A


$$\left[ \frac{-c^2+b^2+a^2}{2\,a} , \frac{\sqrt{-c^4+2\,b^2\,c^2+2\,
 a^2\,c^2-b^4+2\,a^2\,b^2-a^4}}{2\,a} \right] $$\>B &= [0,0]; $B, C &= [a,0]; $C


$$\left[ 0 , 0 \right] $$$$\left[ a , 0 \right] $$Kemudian tentukan rentang gambar dan gambarlah titik-titiknya.


\>setPlotRange(0,5,-2,3); ...  
\>   a=4; b=3; c=2; ...  
\>   plotPoint(mxmeval("B"),"B"); plotPoint(mxmeval("C"),"C"); ...  
\>   plotPoint(mxmeval("A"),"A"):


![images/TugasAplikom6Zidane25030630038-043.png](images/TugasAplikom6Zidane25030630038-043.png)

Gambar ruas-ruas garisnya.


\>plotSegment(mxmeval("A"),mxmeval("C")); ...  
\>   plotSegment(mxmeval("B"),mxmeval("C")); ...  
\>   plotSegment(mxmeval("B"),mxmeval("A")):


![images/TugasAplikom6Zidane25030630038-044.png](images/TugasAplikom6Zidane25030630038-044.png)

Hitung garis sumbu di Maxima.


\>h &= middlePerpendicular(A,B); g &= middlePerpendicular(B,C);


Dan pusat lingkaran luar.


\>U &= lineIntersection(h,g);


Kita memperoleh rumus jari-jari lingkaran luar.


\>&assume(a\>0,b\>0,c\>0); $distance(U,B) | radcan


$$\frac{i\,a\,b\,c}{\sqrt{c-b-a}\,\sqrt{c-b+a}\,\sqrt{c+b-a}\,\sqrt{c
 +b+a}}$$Tambahkan ini ke gambar.


\>plotPoint(U()); ...  
\>   plotCircle(circleWithCenter(mxmeval("U"),mxmeval("distance(U,C)"))):


![images/TugasAplikom6Zidane25030630038-046.png](images/TugasAplikom6Zidane25030630038-046.png)

Dengan geometri, kita turunkan rumus sederhana


untuk jari-jari lingkaran luar. Kita dapat memeriksa kebenarannya dengan Maxima.
Maxima hanya akan memfaktorkannya jika dikuadratkan.


\>$c^2/sin(computeAngle(A,B,C))^2  | factor


$$-\frac{4\,a^2\,b^2\,c^2}{\left(c-b-a\right)\,\left(c-b+a\right)\,
 \left(c+b-a\right)\,\left(c+b+a\right)}$$## Ringkasan Hasil

Pada Contoh 3 diperoleh rumus Heron L = akar((a+b+c)(-a+b+c)(a-b+c)(a+b-c))/4,
misalnya luas segitiga sisi 2, 5, 6 adalah 3 akar(39)/4 dan segitiga siku-siku 3, 4, 5
berluas 6. Pada keliling tetap, luas maksimum dicapai jika a = b = c = d/3 (segitiga
sama sisi). Tempat kedudukan titik A untuk b + c = d konstan berupa ellips, dan
jari-jari lingkaran luar memenuhi a/sin(alpha) = 2R.


# Contoh 4: Garis Euler dan Parabola

## Uraian Materi

Pada setiap segitiga yang bukan sama sisi, titik berat G, pusat lingkaran luar O, dan
titik tinggi (ortosentrum) H terletak pada satu garis, yaitu garis Euler. Titik berat
membagi ruas OH dengan perbandingan OG : GH = 1 : 2, sehingga MH = 2 MO dengan M = G.
Titik berat dihitung dengan rata-rata koordinat titik sudut:


Parabola didefinisikan sebagai tempat kedudukan titik-titik yang berjarak sama ke
sebuah titik tetap (fokus) dan ke sebuah garis tetap (garis arah atau direktriks).
Bentuk Hesse suatu garis memberikan jarak berarah titik ke garis tersebut, sehingga
persamaan parabola dapat dituliskan sebagai selisih jarak ke garis dan jarak ke fokus
sama dengan nol.


Garis Euler adalah garis yang ditentukan dari sembarang segitiga yang bukan segitiga
sama sisi. Garis ini merupakan garis pusat segitiga, yang melalui beberapa titik
penting segitiga, termasuk titik tinggi (ortosentrum), titik pusat lingkaran luar,
titik berat, titik Exeter, dan titik pusat lingkaran sembilan titik segitiga.


Sebagai demonstrasi, kita hitung dan gambar garis Euler pada suatu segitiga.


Pertama, kita definisikan titik-titik sudut segitiga di Euler. Kita memakai definisi
yang tampak pada ekspresi simbolik.


\>load geometry;

\>A::=[-1,-1]; B::=[2,0]; C::=[1,2];


Untuk menggambar objek geometri, kita siapkan area gambar dan menambahkan titik-titik
ke dalamnya. Semua gambar objek geometri ditambahkan ke gambar yang sedang aktif.


\>setPlotRange(3); plotPoint(A,"A"); plotPoint(B,"B"); plotPoint(C,"C");


Kita juga dapat menambahkan sisi-sisi segitiga.


\>plotSegment(A,B,""); plotSegment(B,C,""); plotSegment(C,A,""):


![images/TugasAplikom6Zidane25030630038-048.png](images/TugasAplikom6Zidane25030630038-048.png)

Berikut luas segitiga dengan rumus determinan. Tentu saja, kita harus mengambil nilai
mutlak dari hasil ini.


\>$areaTriangle(A,B,C)


$$-\frac{7}{2}$$Kita dapat menghitung koefisien sisi c.


\>c &= lineThrough(A,B)


    
                                [- 1, 3, - 2]
    

Dan juga memperoleh rumus untuk garis ini.


\>$getLineEquation(c,x,y)


$$3\,y-x=-2$$Untuk bentuk Hesse, kita perlu menentukan sebuah titik sehingga titik tersebut berada
di sisi positif bentuk Hesse. Memasukkan titik tersebut menghasilkan jarak positif ke
garis.


\>$getHesseForm(c,x,y,C), $at(%,[x=C[1],y=C[2]])


$$\frac{3\,y-x+2}{\sqrt{10}}$$$$\frac{7}{\sqrt{10}}$$Sekarang kita hitung lingkaran luar segitiga ABC.


\>LL &= circleThrough(A,B,C); $getCircleEquation(LL,x,y)


$$\left(y-\frac{5}{14}\right)^2+\left(x-\frac{3}{14}\right)^2=\frac{
 325}{98}$$\>O &= getCircleCenter(LL); $O


$$\left[ \frac{3}{14} , \frac{5}{14} \right] $$Gambar lingkaran dan pusatnya. Cu dan U bersifat simbolik. Kita evaluasi
ekspresi-ekspresi ini untuk Euler.


\>plotCircle(LL()); plotPoint(O(),"O"):


![images/TugasAplikom6Zidane25030630038-055.png](images/TugasAplikom6Zidane25030630038-055.png)

Kita dapat menghitung titik potong garis-garis tinggi pada ABC (ortosentrum) secara
numerik dengan perintah berikut.


\>H &= lineIntersection(perpendicular(A,lineThrough(C,B)),...  
\>     perpendicular(B,lineThrough(A,C))); $H


$$\left[ \frac{11}{7} , \frac{2}{7} \right] $$Sekarang kita dapat menghitung garis Euler segitiga.


\>el &= lineThrough(H,O); $getLineEquation(el,x,y)


$$-\frac{19\,y}{14}-\frac{x}{14}=-\frac{1}{2}$$Tambahkan ke gambar.


\>plotPoint(H(),"H"); plotLine(el(),"Garis Euler"):


![images/TugasAplikom6Zidane25030630038-058.png](images/TugasAplikom6Zidane25030630038-058.png)

Titik berat seharusnya berada pada garis ini.


\>M &= (A+B+C)/3; $getLineEquation(el,x,y) with [x=M[1],y=M[2]]


$$-\frac{1}{2}=-\frac{1}{2}$$\>plotPoint(M(),"M"): // titik berat


![images/TugasAplikom6Zidane25030630038-060.png](images/TugasAplikom6Zidane25030630038-060.png)

Teori menyatakan MH=2*MO. Kita perlu menyederhanakan dengan radcan untuk
memperolehnya.


\>$distance(M,H)/distance(M,O)|radcan


$$2$$Fungsi-fungsi ini juga mencakup fungsi untuk sudut.


\>$computeAngle(A,C,B), degprint(%())


$$\arccos \left(\frac{4}{\sqrt{5}\,\sqrt{13}}\right)$$    60°15'18.43''

Persamaan untuk titik pusat lingkaran dalam tidak terlalu sederhana.


\>Q &= lineIntersection(angleBisector(A,C,B),angleBisector(C,B,A))|radcan; $Q


$$\left[ \frac{\left(2^{\frac{3}{2}}+1\right)\,\sqrt{5}\,\sqrt{13}-15
 \,\sqrt{2}+3}{14} , \frac{\left(\sqrt{2}-3\right)\,\sqrt{5}\,\sqrt{
 13}+5\,2^{\frac{3}{2}}+5}{14} \right] $$Mari kita hitung juga ekspresi untuk jari-jari lingkaran dalam.


\>r &= distance(Q,projectToLine(Q,lineThrough(A,B)))|ratsimp; $r


$$\frac{\sqrt{\left(-41\,\sqrt{2}-31\right)\,\sqrt{5}\,\sqrt{13}+115
 \,\sqrt{2}+614}}{7\,\sqrt{2}}$$\>LD &=  circleWithCenter(Q,r); // Lingkaran dalam


Tambahkan ini ke gambar.


\>color(5); plotCircle(LD()):


![images/TugasAplikom6Zidane25030630038-065.png](images/TugasAplikom6Zidane25030630038-065.png)

## Parabola

Selanjutnya akan dicari persamaan tempat kedudukan titik-titik yang berjarak sama ke titik C
dan ke garis AB.


\>p &= getHesseForm(lineThrough(A,B),x,y,C)-distance([x,y],C); $p='0


$$\frac{3\,y-x+2}{\sqrt{10}}-\sqrt{\left(2-y\right)^2+\left(1-x
 \right)^2}=0$$Persamaan tersebut dapat digambar menjadi satu dengan gambar sebelumnya.


\>plot2d(p,level=0,add=1,contourcolor=6):


![images/TugasAplikom6Zidane25030630038-067.png](images/TugasAplikom6Zidane25030630038-067.png)

Ini seharusnya berupa suatu fungsi, tetapi penyelesai bawaan Maxima hanya dapat
menemukan solusinya jika persamaan dikuadratkan. Akibatnya, kita memperoleh solusi
palsu.


\>akar &= solve(getHesseForm(lineThrough(A,B),x,y,C)^2-distance([x,y],C)^2,y)


    
            [y = - 3 x - sqrt(70) sqrt(9 - 2 x) + 26, 
                                  y = - 3 x + sqrt(70) sqrt(9 - 2 x) + 26]
    

Solusi pertama adalah


maxima: akar[1]


Menambahkan solusi pertama ke gambar menunjukkan bahwa itulah lintasan yang kita cari.
Teori menyatakan bahwa kurva itu adalah parabola yang diputar.


\>plot2d(&rhs(akar[1]),add=1):


![images/TugasAplikom6Zidane25030630038-068.png](images/TugasAplikom6Zidane25030630038-068.png)

\>function kurva(x) &= rhs(akar[1]); $'kurva(x)= kurva(x)// fungsi yang mendefinisikan kurva di atas


$${\it kurva}\left(x\right)=-3\,x-\sqrt{70}\,\sqrt{9-2\,x}+26$$\>T &=[-1, kurva(-1)]; // ambil sebarang titik pada kurva tersebut

\>dTC &= distance(T,C); $fullratsimp(dTC), $float(%) // jarak T ke C


$$\sqrt{1503-54\,\sqrt{11}\,\sqrt{70}}$$$$2.135605779339061$$\>U &= projectToLine(T,lineThrough(A,B)); $U // proyeksi T pada garis AB 


$$\left[ \frac{80-3\,\sqrt{11}\,\sqrt{70}}{10} , \frac{20-\sqrt{11}\,
 \sqrt{70}}{10} \right] $$\>dU2AB &= distance(T,U); $fullratsimp(dU2AB), $float(%) // jarak T ke AB


$$\sqrt{1503-54\,\sqrt{11}\,\sqrt{70}}$$$$2.135605779339061$$Ternyata jarak T ke C sama dengan jarak T ke AB. Coba Anda pilih titik T yang lain dan
ulangi perhitungan-perhitungan di atas untuk menunjukkan bahwa hasilnya juga sama.


## Ringkasan Hasil

Pada Contoh 4, untuk segitiga A(-1,-1), B(2,0), C(1,2) diperoleh titik tinggi H =
(11/7, 2/7), pusat lingkaran luar O = (3/14, 5/14), dan titik berat M = (2/3, 1/3).
Ketiganya segaris pada garis Euler dengan MH = 2 MO. Titik-titik yang berjarak sama ke
titik C dan garis AB membentuk sebuah parabola (yang diputar), dan titik T pada kurva
tersebut memiliki jarak 2.1356 ke C dan ke garis AB.


# Contoh 5: Trigonometri Rasional

## Uraian Materi

Trigonometri rasional (N.J. Wildberger) mengganti jarak dengan quadrance dan sudut
dengan spread, sehingga perhitungan dapat dilakukan secara rasional tanpa fungsi
trigonometri.


* 
Quadrance dua titik adalah kuadrat jaraknya: Q(A,B) = (x2-x1)^2 + (y2-y1)^2.

* 
Spread dua garis adalah kuadrat sinus sudut di antara keduanya: s = sin^2(theta).
* Nilainya 0 untuk garis sejajar dan 1 untuk garis tegak lurus.

* 
Hukum silang (cross law): (a + b - c)^2 = 4ab(1 - sc) menggantikan hukum kosinus.

* 
Aturan triple spread: (sa + sb + sc)^2 = 2(sa^2 + sb^2 + sc^2) + 4 sa sb sc.

* 
Hukum spread: a/sa = b/sb = c/sc menggantikan aturan sinus.


Ini terinspirasi dari sebuah ceramah N.J. Wildberger. Dalam bukunya "Divine
Proportions", Wildberger mengusulkan untuk mengganti pengertian klasik jarak dan sudut
dengan quadrance dan spread. Dengan keduanya, memang mungkin menghindari fungsi
trigonometri pada banyak contoh, dan tetap "rasional".


Berikut ini diperkenalkan konsep-konsepnya dan diselesaikan beberapa masalah. Di sini
dipakai perhitungan simbolik Maxima, yang menyembunyikan keunggulan utama trigonometri
rasional, yaitu perhitungannya dapat dilakukan hanya dengan kertas dan pensil. Anda
dipersilakan memeriksa hasilnya tanpa komputer.


Intinya, perhitungan rasional simbolik sering menghasilkan hasil yang sederhana.
Sebaliknya, trigonometri klasik menghasilkan hasil trigonometri yang rumit, yang hanya
dapat dievaluasi sebagai hampiran numerik.


\>load geometry;


Hapus nilai simbolik sisa dari contoh sebelumnya (misalnya cc = lingkaran luar dan
r = jari-jari) agar rumus hukum silang di bawah tetap berbentuk umum.


\>&remvalue(a,b,c,r,x,y,aa,bb,cc,saa,sa,sb,sc,ha);


Untuk pengenalan pertama, kita memakai segitiga siku-siku dengan perbandingan Mesir
yang terkenal, yaitu 3, 4, dan 5. Perintah-perintah berikut adalah perintah Euler
untuk menggambar geometri bidang yang terdapat dalam file Euler "geometry.e".


\>C&:=[0,0]; A&:=[4,0]; B&:=[0,3]; ...  
\>   setPlotRange(-1,5,-1,5); ...  
\>   plotPoint(A,"A"); plotPoint(B,"B"); plotPoint(C,"C"); ...  
\>   plotSegment(B,A,"c"); plotSegment(A,C,"b"); plotSegment(C,B,"a"); ...  
\>   insimg(30);


![images/TugasAplikom6Zidane25030630038-075.png](images/TugasAplikom6Zidane25030630038-075.png)

Tentu saja,


dengan wa adalah sudut di A. Cara biasa untuk menghitung sudut ini adalah mengambil
invers fungsi sinus. Hasilnya adalah sudut yang sulit "dicerna", yang hanya dapat
dicetak secara hampiran.


\>wa := arcsin(3/5); degprint(wa)


    36°52'11.63''

Trigonometri rasional berusaha menghindari hal ini.


Pengertian pertama pada trigonometri rasional adalah quadrance, yang menggantikan
jarak. Sebenarnya, quadrance hanyalah kuadrat jarak. Berikut ini a, b, dan c
menyatakan quadrance sisi-sisi segitiga.


Teorema Pythagoras menjadi sederhana: a+b=c.


\>a &= 3^2; b &= 4^2; c &= 5^2; &a+b=c


    
                                   25 = 25
    

Pengertian kedua pada trigonometri rasional adalah spread. Spread mengukur besarnya
bukaan antara dua garis. Nilainya 0 jika kedua garis sejajar dan 1 jika kedua garis
tegak lurus. Spread adalah kuadrat sinus sudut antara kedua garis.


Spread garis AB dan AC pada gambar di atas didefinisikan sebagai


dengan a dan c adalah quadrance dari sembarang segitiga siku-siku yang salah satu
titik sudutnya di A.


\>sa &= a/c; $sa


$$\frac{9}{25}$$Tentu saja ini lebih mudah dihitung daripada sudutnya. Namun sifat bahwa sudut dapat
dijumlahkan dengan mudah menjadi hilang.


Tentu saja, kita dapat mengubah nilai hampiran sudut wa menjadi spread, dan
mencetaknya sebagai pecahan.


\>fracprint(sin(wa)^2)


    9/25

Hukum kosinus pada trigonometri klasik diterjemahkan menjadi "hukum silang" (cross
law) berikut.


Di sini a, b, dan c adalah quadrance sisi-sisi segitiga, dan sa adalah spread pada
titik sudut A. Sisi a, seperti biasa, berhadapan dengan titik sudut A.


Hukum-hukum ini telah diimplementasikan dalam file geometry.e yang kita muat ke dalam
Euler.


\>$crosslaw(aa,bb,cc,saa)


$$\left({\it cc}+{\it bb}-{\it aa}\right)^2=4\,{\it bb}\,{\it cc}\,
 \left(1-{\it saa}\right)$$Pada kasus kita diperoleh


\>$crosslaw(a,b,c,sa)


$$1024=1024$$Mari kita pakai hukum silang ini untuk mencari spread di A. Untuk itu kita buat hukum
silang untuk quadrance a, b, dan c, lalu menyelesaikannya untuk spread sa yang belum
diketahui.


Anda dapat melakukannya dengan mudah secara manual, tetapi di sini dipakai Maxima.
Tentu saja kita memperoleh hasil yang sudah kita miliki.


\>$crosslaw(a,b,c,x), $solve(%,x)


$$1024=1600\,\left(1-x\right)$$$$\left[ x=\frac{9}{25} \right] $$Kita sudah mengetahui hal ini. Definisi spread merupakan kasus khusus hukum silang.


Kita juga dapat menyelesaikannya untuk a,b,c umum. Hasilnya adalah rumus yang
menghitung spread suatu sudut segitiga jika diketahui quadrance ketiga sisinya.


\>$solve(crosslaw(aa,bb,cc,x),x)


$$\left[ x=\frac{-{\it cc}^2-\left(-2\,{\it bb}-2\,{\it aa}\right)\,
 {\it cc}-{\it bb}^2+2\,{\it aa}\,{\it bb}-{\it aa}^2}{4\,{\it bb}\,
 {\it cc}} \right] $$Kita dapat membuat fungsi dari hasil ini. Fungsi seperti itu sudah didefinisikan dalam
file geometry.e milik Euler.


\>$spread(a,b,c)


$$\frac{9}{25}$$Sebagai contoh, kita dapat memakainya untuk menghitung sudut segitiga dengan sisi-sisi


Hasilnya rasional, yang tidak mudah diperoleh jika memakai trigonometri klasik.


\>$spread(a,a,4\*a/7)


$$\frac{6}{7}$$Ini adalah besar sudutnya dalam derajat.


\>degprint(arcsin(sqrt(6/7)))


    67°47'32.44''

## Contoh Lain yang Lebih Rumit

Sekarang, mari kita coba contoh yang lebih rumit.


Kita tentukan tiga titik sudut segitiga sebagai berikut.


\>A&:=[1,2]; B&:=[4,3]; C&:=[0,4]; ...  
\>   setPlotRange(-1,5,1,7); ...  
\>   plotPoint(A,"A"); plotPoint(B,"B"); plotPoint(C,"C"); ...  
\>   plotSegment(B,A,"c"); plotSegment(A,C,"b"); plotSegment(C,B,"a"); ...  
\>   insimg;


![images/TugasAplikom6Zidane25030630038-084.png](images/TugasAplikom6Zidane25030630038-084.png)

Dengan Pythagoras, mudah menghitung jarak antara dua titik. Pertama dipakai fungsi
distance dari file Euler untuk geometri. Fungsi distance memakai geometri klasik.


\>$distance(A,B)


$$\sqrt{10}$$Euler juga memuat fungsi untuk quadrance antara dua titik.


Pada contoh berikut, karena c+b tidak sama dengan a, segitiga tersebut bukan segitiga
siku-siku.


\>c &= quad(A,B); $c, b &= quad(A,C); $b, a &= quad(B,C); $a,


$$10$$$$5$$$$17$$Pertama, mari hitung sudut secara tradisional. Fungsi computeAngle memakai cara biasa
berdasarkan hasil kali titik dua vektor. Hasilnya berupa hampiran bilangan desimal.


\>wb &= computeAngle(A,B,C); $wb, $(wb/pi\*180)()


$$\arccos \left(\frac{11}{\sqrt{10}\,\sqrt{17}}\right)$$    32.4711922908

Dengan kertas dan pensil, kita dapat melakukan hal yang sama dengan hukum silang. Kita
masukkan quadrance a, b, dan c ke dalam hukum silang dan menyelesaikannya untuk x.


\>$crosslaw(a,b,c,x), $solve(%,x), //(b+c-a)^=4b.c(1-x)


$$4=200\,\left(1-x\right)$$$$\left[ x=\frac{49}{50} \right] $$Itulah yang dilakukan fungsi spread yang didefinisikan dalam "geometry.e".


\>sb &= spread(b,a,c); $sb


$$\frac{49}{170}$$Maxima memperoleh hasil yang sama memakai trigonometri biasa, jika kita memaksanya.
Maxima menyederhanakan suku sin(arccos(...)) menjadi hasil pecahan. Kebanyakan
mahasiswa tidak dapat melakukannya.


\>$sin(computeAngle(A,B,C))^2


$$\frac{49}{170}$$Setelah kita memiliki spread di B, kita dapat menghitung tinggi ha pada sisi a. Ingat
bahwa


menurut definisi.


\>ha &= c\*sb; $ha


$$\frac{49}{17}$$Gambar berikut dibuat dengan program geometri C.a.R., yang dapat menggambar quadrance
dan spread.


image: (20) Rational_Geometry_CaR.png


Menurut definisi, panjang ha adalah akar kuadrat dari quadrance-nya.


\>$sqrt(ha)


$$\frac{7}{\sqrt{17}}$$Sekarang kita dapat menghitung luas segitiga. Jangan lupa bahwa kita bekerja dengan
quadrance!


\>$sqrt(ha)\*sqrt(a)/2


$$\frac{7}{2}$$Rumus determinan yang biasa menghasilkan hasil yang sama.


\>$areaTriangle(B,A,C)


$$\frac{7}{2}$$## Rumus Heron

Sekarang, mari kita selesaikan masalah ini secara umum!


\>&remvalue(a,b,c,sb,ha);


Pertama kita hitung spread di B untuk segitiga dengan sisi a, b, dan c. Kemudian kita
hitung kuadrat luas ("quadrea"?), memfaktorkannya dengan Maxima, dan kita memperoleh
rumus Heron yang terkenal.


Harus diakui, ini sulit dilakukan dengan kertas dan pensil.


\>$spread(b^2,c^2,a^2), $factor(%\*c^2\*a^2/4)


$$\frac{-c^4-\left(-2\,b^2-2\,a^2\right)\,c^2-b^4+2\,a^2\,b^2-a^4}{4
 \,a^2\,c^2}$$$$\frac{\left(-c+b+a\right)\,\left(c-b+a\right)\,\left(c+b-a\right)\,
 \left(c+b+a\right)}{16}$$## Aturan Triple Spread

Kelemahan spread adalah spread tidak lagi dijumlahkan sederhana seperti sudut.


Namun, ketiga spread suatu segitiga memenuhi aturan "triple spread" berikut.


\>&remvalue(sa,sb,sc); $triplespread(sa,sb,sc)


$$\left({\it sc}+{\it sb}+{\it sa}\right)^2=2\,\left({\it sc}^2+
 {\it sb}^2+{\it sa}^2\right)+4\,{\it sa}\,{\it sb}\,{\it sc}$$Aturan ini berlaku untuk sembarang tiga sudut yang berjumlah 180°.


Karena spread dari


sama besar, aturan triple spread juga berlaku jika


Karena spread sudut negatif sama dengan spread sudut positif, aturan triple spread
juga berlaku jika


Sebagai contoh, kita dapat menghitung spread sudut 60°. Nilainya 3/4. Persamaannya
memiliki solusi kedua, yaitu semua spread bernilai 0.


\>$solve(triplespread(x,x,x),x)


$$\left[ x=\frac{3}{4} , x=0 \right] $$Spread sudut 90° jelas bernilai 1. Jika dua sudut berjumlah 90°, spread keduanya
memenuhi persamaan triple spread dengan a, b, 1. Dengan perhitungan berikut kita
memperoleh a+b=1.


\>$triplespread(x,y,1), $solve(%,x)


$$\left(y+x+1\right)^2=2\,\left(y^2+x^2+1\right)+4\,x\,y$$$$\left[ x=1-y \right] $$Karena spread 180°-t sama dengan spread t, rumus triple spread juga berlaku jika satu
sudut adalah jumlah atau selisih dua sudut lainnya.


Jadi kita dapat mencari spread sudut rangkap. Perhatikan bahwa lagi-lagi ada dua
solusi. Kita jadikan ini sebuah fungsi.


\>$solve(triplespread(a,a,x),x), function doublespread(a) &= factor(rhs(%[1]))


$$\left[ x=4\,a-4\,a^2 , x=0 \right] $$    
                                - 4 (a - 1) a
    

## Garis Bagi Sudut

Ini adalah situasi yang sudah kita kenal.


\>C&:=[0,0]; A&:=[4,0]; B&:=[0,3]; ...  
\>   setPlotRange(-1,5,-1,5); ...  
\>   plotPoint(A,"A"); plotPoint(B,"B"); plotPoint(C,"C"); ...  
\>   plotSegment(B,A,"c"); plotSegment(A,C,"b"); plotSegment(C,B,"a"); ...  
\>   insimg;


![images/TugasAplikom6Zidane25030630038-105.png](images/TugasAplikom6Zidane25030630038-105.png)

Mari kita hitung panjang garis bagi sudut di A. Kita ingin menyelesaikannya untuk a,
b, c umum.


\>&remvalue(a,b,c);


Jadi pertama kita hitung spread sudut yang dibagi dua di A dengan rumus triple spread.


Masalah pada rumus ini muncul lagi: ada dua solusi. Kita harus memilih yang benar.
Solusi lainnya berkaitan dengan sudut bagi 180°-wa.


\>$triplespread(x,x,a/(a+b)), $solve(%,x), sa2 &= rhs(%[1]); $sa2


$$\left(2\,x+\frac{a}{b+a}\right)^2=2\,\left(2\,x^2+\frac{a^2}{\left(
 b+a\right)^2}\right)+\frac{4\,a\,x^2}{b+a}$$$$\left[ x=\frac{-\sqrt{b}\,\sqrt{b+a}+b+a}{2\,b+2\,a} , x=\frac{
 \sqrt{b}\,\sqrt{b+a}+b+a}{2\,b+2\,a} \right] $$$$\frac{-\sqrt{b}\,\sqrt{b+a}+b+a}{2\,b+2\,a}$$Mari kita periksa untuk segitiga siku-siku Mesir.


\>$sa2 with [a=3^2,b=4^2]


$$\frac{1}{10}$$Kita dapat mencetak sudut tersebut di Euler, setelah mengubah spread ke radian.


\>wa2 := arcsin(sqrt(1/10)); degprint(wa2)


    18°26'5.82''

Titik P adalah titik potong garis bagi sudut dengan sumbu y.


\>P := [0,tan(wa2)\*4]


    [0,  1.33333]

\>plotPoint(P,"P"); plotSegment(A,P):


![images/TugasAplikom6Zidane25030630038-110.png](images/TugasAplikom6Zidane25030630038-110.png)

Mari kita periksa sudut-sudutnya pada contoh khusus kita.


\>computeAngle(C,A,P), computeAngle(P,A,B)


    0.321750554397
    0.321750554397

Sekarang kita hitung panjang garis bagi AP.


Kita memakai aturan sinus pada segitiga APC. Aturan ini menyatakan bahwa


berlaku pada sembarang segitiga. Jika dikuadratkan, aturan ini diterjemahkan menjadi
apa yang disebut "hukum spread"


dengan a, b, c menyatakan quadrance.


Karena spread CPA adalah 1-sa2, kita memperoleh bisa/1=b/(1-sa2) dan dapat menghitung
bisa (quadrance garis bagi sudut).


\>&factor(ratsimp(b/(1-sa2))); bisa &= %; $bisa


$$\frac{2\,b\,\left(b+a\right)}{\sqrt{b}\,\sqrt{b+a}+b+a}$$Mari kita periksa rumus ini untuk nilai-nilai Mesir kita.


\>sqrt(mxmeval("at(bisa,[a=3^2,b=4^2])")), distance(A,P)


    4.21637021356
    4.21637021356

Kita juga dapat menghitung P dengan rumus spread.


\>py&=factor(ratsimp(sa2\*bisa)); $py


$$-\frac{b\,\left(\sqrt{b}\,\sqrt{b+a}-b-a\right)}{\sqrt{b}\,\sqrt{b+
 a}+b+a}$$Nilainya sama dengan yang kita peroleh dengan rumus trigonometri.


\>sqrt(mxmeval("at(py,[a=3^2,b=4^2])"))


    1.33333333333

## Sudut Busur (Chord Angle)

Perhatikan situasi berikut.


\>setPlotRange(1.2); ...  
\>   color(1); plotCircle(circleWithCenter([0,0],1)); ...  
\>   A:=[cos(1),sin(1)]; B:=[cos(2),sin(2)]; C:=[cos(6),sin(6)]; ...  
\>   plotPoint(A,"A"); plotPoint(B,"B"); plotPoint(C,"C"); ...  
\>   color(3); plotSegment(A,B,"c"); plotSegment(A,C,"b"); plotSegment(C,B,"a"); ...  
\>   color(1); O:=[0,0];  plotPoint(O,"0"); ...  
\>   plotSegment(A,O); plotSegment(B,O); plotSegment(C,O,"r"); ...  
\>   insimg;


![images/TugasAplikom6Zidane25030630038-113.png](images/TugasAplikom6Zidane25030630038-113.png)

Kita dapat memakai Maxima untuk menyelesaikan rumus triple spread untuk sudut-sudut di
pusat O terhadap r. Dengan demikian kita memperoleh rumus kuadrat jari-jari lingkaran
luar dalam quadrance sisi-sisinya.


Kali ini, Maxima menghasilkan beberapa nol kompleks, yang kita abaikan.


\>&remvalue(a,b,c,r); // hapus nilai-nilai sebelumnya untuk perhitungan baru

\>rabc &= rhs(solve(triplespread(spread(b,r,r),spread(a,r,r),spread(c,r,r)),r)[4]); $rabc


$$-\frac{a\,b\,c}{c^2-2\,b\,c+a\,\left(-2\,c-2\,b\right)+b^2+a^2}$$Kita dapat menjadikannya fungsi Euler.


\>function periradius(a,b,c) &= rabc;


Mari kita periksa hasilnya untuk titik A, B, C kita.


\>a:=quadrance(B,C); b:=quadrance(A,C); c:=quadrance(A,B);


Jari-jarinya memang 1.


\>periradius(a,b,c)


    1

Kenyataannya, spread CBA hanya bergantung pada b dan c. Inilah teorema sudut busur
(chord angle theorem).


\>$spread(b,a,c)\*rabc | ratsimp


$$\frac{b}{4}$$Pada kenyataannya spread tersebut adalah b/(4r), dan kita lihat bahwa sudut busur dari
tali busur b adalah setengah sudut pusat.


\>$doublespread(b/(4\*r))-spread(b,r,r) | ratsimp


$$0$$## Ringkasan Hasil

Pada Contoh 5, segitiga siku-siku 3-4-5 memiliki quadrance 9, 16, 25 yang memenuhi a +
b = c, dan spread di A adalah 9/25. Hukum silang dan fungsi spread menghasilkan nilai
yang sama tanpa trigonometri: untuk segitiga A(1,2), B(4,3), C(0,4) diperoleh spread
di B sebesar 49/170, tinggi ha dengan quadrance 49/17, dan luas 7/2. Rumus Heron
muncul kembali dari perhitungan spread, aturan triple spread memberi spread 60 derajat
sebesar 3/4 dan rumus spread sudut rangkap 4a(1 - a), dan teorema sudut busur
menunjukkan bahwa spread sudut keliling adalah b/(4r).


# Contoh 6: Jarak Minimal pada Bidang

## Uraian Materi

Contoh ini mempelajari titik M pada bidang yang meminimumkan jumlah jarak ke beberapa
titik tetap. Untuk satu titik A, fungsi MA bernilai minimum 0 di A dan kurva
tingkatnya berupa lingkaran. Untuk dua titik A dan B, fungsi MA + MB bernilai minimum
AB pada seluruh ruas AB dan kurva tingkatnya berupa ellips dengan fokus A dan B. Untuk
tiga titik, titik minimum adalah titik Fermat (titik Torricelli): jika semua sudut
segitiga kurang dari 120 derajat maka titik tersebut berada di dalam segitiga dan
melihat ketiga sisi dengan sudut 120 derajat; jika ada sudut yang 120 derajat atau
lebih maka titik minimumnya adalah titik sudut tersebut.


## Catatan Pendahuluan

Fungsi yang memetakan titik M pada bidang ke jarak AM antara titik tetap A dan M
memiliki garis tingkat yang cukup sederhana: lingkaran-lingkaran berpusat di A.


\>&remvalue();

\>A=[-1,-1];

\>function d1(x,y):=sqrt((x-A[1])^2+(y-A[2])^2)

\>fcontour("d1",xmin=-2,xmax=0,ymin=-2,ymax=0,hue=1, ...  
\>   title="Jika tampak ellips, atur jendela menjadi persegi"):


![images/TugasAplikom6Zidane25030630038-117.png](images/TugasAplikom6Zidane25030630038-117.png)

dan grafiknya juga cukup sederhana: bagian atas sebuah kerucut:


\>plot3d("d1",xmin=-2,xmax=0,ymin=-2,ymax=0):


![images/TugasAplikom6Zidane25030630038-118.png](images/TugasAplikom6Zidane25030630038-118.png)

Tentu saja nilai minimum 0 dicapai di A.


## Dua Titik

Sekarang kita lihat fungsi MA+MB dengan A dan B dua titik tetap. Sudah diketahui bahwa
kurva tingkatnya adalah ellips dengan titik-titik fokus A dan B; kecuali nilai minimum
AB yang bernilai konstan pada ruas garis [AB]:


\>B=[1,-1];

\>function d2(x,y):=d1(x,y)+sqrt((x-B[1])^2+(y-B[2])^2)

\>fcontour("d2",xmin=-2,xmax=2,ymin=-3,ymax=1,hue=1):


![images/TugasAplikom6Zidane25030630038-119.png](images/TugasAplikom6Zidane25030630038-119.png)

Grafiknya lebih menarik:


\>plot3d("d2",xmin=-2,xmax=2,ymin=-3,ymax=1):


![images/TugasAplikom6Zidane25030630038-120.png](images/TugasAplikom6Zidane25030630038-120.png)

Pembatasan pada garis (AB) lebih terkenal:


\>plot2d("abs(x+1)+abs(x-1)",xmin=-3,xmax=3):


![images/TugasAplikom6Zidane25030630038-121.png](images/TugasAplikom6Zidane25030630038-121.png)

## Tiga Titik

Sekarang persoalannya menjadi kurang sederhana: agak kurang diketahui bahwa MA+MB+MC
mencapai minimum di satu titik pada bidang, tetapi menentukannya tidak sederhana:


1) Jika salah satu sudut segitiga ABC lebih dari 120° (misalnya di A), maka minimum
dicapai tepat di titik tersebut (yaitu AB+AC).


Contoh:


\>C=[-4,1];

\>function d3(x,y):=d2(x,y)+sqrt((x-C[1])^2+(y-C[2])^2)

\>plot3d("d3",xmin=-5,xmax=3,ymin=-4,ymax=4);

\>insimg;


![images/TugasAplikom6Zidane25030630038-122.png](images/TugasAplikom6Zidane25030630038-122.png)

\>fcontour("d3",xmin=-4,xmax=1,ymin=-2,ymax=2,hue=1,title="Minimum berada di titik A");

\>P=(A\_B\_C\_A)'; plot2d(P[1],P[2],add=1,color=12);

\>insimg;


![images/TugasAplikom6Zidane25030630038-123.png](images/TugasAplikom6Zidane25030630038-123.png)

2) Tetapi jika semua sudut segitiga ABC kurang dari 120°, minimum berada di sebuah
titik F di bagian dalam segitiga, yaitu satu-satunya titik yang melihat sisi-sisi ABC
dengan sudut yang sama (masing-masing 120°):


\>C=[-0.5,1];

\>plot3d("d3",xmin=-2,xmax=2,ymin=-2,ymax=2):


![images/TugasAplikom6Zidane25030630038-124.png](images/TugasAplikom6Zidane25030630038-124.png)

\>fcontour("d3",xmin=-2,xmax=2,ymin=-2,ymax=2,hue=1,title="Titik Fermat");

\>P=(A\_B\_C\_A)'; plot2d(P[1],P[2],add=1,color=12);

\>insimg;


![images/TugasAplikom6Zidane25030630038-125.png](images/TugasAplikom6Zidane25030630038-125.png)

Merupakan kegiatan yang menarik untuk mewujudkan gambar di atas dengan software
geometri; misalnya, ada software yang ditulis dengan Java yang memiliki perintah
"garis kontur"...


Semua hal di atas ditemukan oleh seorang hakim Prancis bernama Pierre de Fermat; ia
menulis surat kepada para amatir lain seperti pastor Marin Mersenne dan Blaise Pascal
yang bekerja pada urusan pajak penghasilan. Jadi titik tunggal F sehingga FA+FB+FC
minimum disebut titik Fermat segitiga. Namun tampaknya beberapa tahun sebelumnya,
orang Italia Torricelli telah menemukan titik ini sebelum Fermat! Bagaimanapun,
tradisinya adalah menyebut titik ini F...


## Empat Titik

Langkah berikutnya adalah menambahkan titik keempat D dan mencoba meminimumkan
MA+MB+MC+MD; misalkan Anda operator TV kabel dan ingin mencari di lahan mana antena
harus dipasang agar dapat melayani empat desa dengan panjang kabel sesedikit mungkin!


\>D=[1,1];

\>function d4(x,y):=d3(x,y)+sqrt((x-D[1])^2+(y-D[2])^2)

\>plot3d("d4",xmin=-1.5,xmax=1.5,ymin=-1.5,ymax=1.5):


![images/TugasAplikom6Zidane25030630038-126.png](images/TugasAplikom6Zidane25030630038-126.png)

\>fcontour("d4",xmin=-1.5,xmax=1.5,ymin=-1.5,ymax=1.5,hue=1);

\>P=(A\_B\_C\_D)'; plot2d(P[1],P[2],points=1,add=1,color=12);

\>insimg;


![images/TugasAplikom6Zidane25030630038-127.png](images/TugasAplikom6Zidane25030630038-127.png)

Masih ada nilai minimum dan nilainya dicapai bukan di titik sudut A, B, C, maupun D:


\>function f(x):=d4(x[1],x[2])

\>neldermin("f",[0.2,0.2])


    [0.142858,  0.142857]

Tampaknya pada kasus ini, koordinat titik optimum berupa bilangan rasional atau hampir
rasional...


Sekarang jika ABCD adalah persegi, kita harapkan titik optimum adalah pusat ABCD:


\>C=[-1,1];

\>plot3d("d4",xmin=-1,xmax=1,ymin=-1,ymax=1):


![images/TugasAplikom6Zidane25030630038-128.png](images/TugasAplikom6Zidane25030630038-128.png)

\>fcontour("d4",xmin=-1.5,xmax=1.5,ymin=-1.5,ymax=1.5,hue=1);

\>P=(A\_B\_C\_D)'; plot2d(P[1],P[2],add=1,color=12,points=1);

\>insimg;


![images/TugasAplikom6Zidane25030630038-129.png](images/TugasAplikom6Zidane25030630038-129.png)

## Ringkasan Hasil

Pada Contoh 6, kurva tingkat jumlah jarak MA+MB berupa ellips dengan fokus A dan B,
sedangkan untuk tiga titik minimumnya berada di titik sudut yang sudutnya lebih dari
120 derajat atau di titik Fermat yang melihat ketiga sisi dengan sudut 120 derajat.
Untuk empat titik pada letak umum, minimum berada di dalam (hasil neldermin sekitar
(0.1429, 0.1429)), dan jika ABCD adalah persegi titik optimumnya adalah pusat persegi.


# Contoh 7: Bola Dandelin dengan Povray

## Uraian Materi

Bola Dandelin adalah bola-bola yang menyinggung sebuah kerucut dan sebuah bidang yang
memotong kerucut. Jika bidang memotong kerucut membentuk ellips, ada dua bola yang
menyinggung bidang di titik F1 dan F2, dan kedua titik itu adalah fokus ellips. Untuk
setiap titik P pada ellips, jumlah jarak PF1 + PF2 konstan, yaitu sama dengan panjang
busur generator kerucut di antara dua lingkaran persinggungan bola dengan kerucut.
Pada contoh ini jari-jari kedua bola dicari dengan geometri bidang: pusat bola berada
pada sumbu kerucut dan berjarak sama ke dua garis pembentuk kerucut dan ke garis
irisan bidang.


Anda dapat menjalankan demonstrasi ini jika Povray sudah terpasang dan pvengine.exe
ada di path program.


Pertama kita hitung jari-jari bola-bola.


Jika Anda melihat gambar di bawah, tampak bahwa kita memerlukan dua lingkaran yang
menyinggung dua garis pembentuk kerucut, dan satu garis yang membentuk bidang yang
memotong kerucut.


Untuk ini kita memakai file geometry.e milik Euler.


\>load geometry;


Pertama dua garis yang membentuk kerucut.


\>g1 &= lineThrough([0,0],[1,a])


    
                                 [- a, 1, 0]
    

\>g2 &= lineThrough([0,0],[-1,a])


    
                                [- a, - 1, 0]
    

Kemudian garis ketiga.


\>g &= lineThrough([-1,0],[1,1])


    
                                 [- 1, 2, 1]
    

Kita gambar semuanya sejauh ini.


\>setPlotRange(-1,1,0,2);

\>color(black); plotLine(g(),"")

\>a:=2; color(blue); plotLine(g1(),""), plotLine(g2(),""):


![images/TugasAplikom6Zidane25030630038-130.png](images/TugasAplikom6Zidane25030630038-130.png)

Sekarang kita ambil sebuah titik umum pada sumbu y.


\>P &= [0,u]


    
                                    [0, u]
    

Hitung jaraknya ke g1.


\>dg1 &= distance(P,projectToLine(P,g1)); $dg1


$$\sqrt{\left(\frac{a^2\,u}{a^2+1}-u\right)^2+\frac{a^2\,u^2}{\left(a
 ^2+1\right)^2}}$$Hitung jaraknya ke g.


\>d &= distance(P,projectToLine(P,g)); $d


$$\sqrt{\left(\frac{u+2}{5}-u\right)^2+\frac{\left(2\,u-1\right)^2}{
 25}}$$Dan cari pusat kedua lingkaran, yaitu saat jarak-jaraknya sama.


\>sol &= solve(dg1^2=d^2,u); $sol


$$\left[ u=\frac{-\sqrt{5}\,\sqrt{a^2+1}+2\,a^2+2}{4\,a^2-1} , u=
 \frac{\sqrt{5}\,\sqrt{a^2+1}+2\,a^2+2}{4\,a^2-1} \right] $$Ada dua solusi.


Kita evaluasi solusi-solusi simbolik tersebut, dan temukan kedua pusat dan kedua
jaraknya.


\>u := sol()


    [0.333333,  1]

\>dd := d()


    [0.149071,  0.447214]

Gambar lingkaran-lingkaran ke dalam gambar.


\>color(red);

\>plotCircle(circleWithCenter([0,u[1]],dd[1]),"");

\>plotCircle(circleWithCenter([0,u[2]],dd[2]),"");

\>insimg;


![images/TugasAplikom6Zidane25030630038-134.png](images/TugasAplikom6Zidane25030630038-134.png)

## Menggambar dengan Povray

Catatan: bagian Povray hanya dapat dijalankan jika POV-Ray 3.7 sudah terpasang dan jalur
pada defaultpovray di bawah sesuai dengan lokasi pvengine.exe di komputer Anda. Jika
belum terpasang, bagian ini boleh dilewati karena gambar bidang di atas sudah cukup.


Selanjutnya kita gambar semuanya dengan Povray. Perhatikan bahwa Anda dapat mengubah
perintah apa pun pada rangkaian perintah Povray berikut, dan menjalankan ulang semua
perintah dengan Shift-Return.


Pertama kita muat fungsi-fungsi povray.


\>load povray;

\>defaultpovray="C:\\Program Files\\POV-Ray\\v3.7\\bin\\pvengine.exe"


    C:\Program Files\POV-Ray\v3.7\bin\pvengine.exe

Kita atur pemandangan (scene) dengan semestinya.


\>povstart(zoom=11,center=[0,0,0.5],height=10°,angle=140°);


Berikutnya kita tuliskan kedua bola ke berkas Povray.


\>writeln(povsphere([0,0,u[1]],dd[1],povlook(red)));

\>writeln(povsphere([0,0,u[2]],dd[2],povlook(red)));


Dan kerucutnya, transparan.


\>writeln(povcone([0,0,0],0,[0,0,a],1,povlook(lightgray,1)));


Kita buat sebuah bidang yang dibatasi oleh kerucut.


\>gp=g();

\>pc=povcone([0,0,0],0,[0,0,a],1,"");

\>vp=[gp[1],0,gp[2]]; dp=gp[3];

\>writeln(povplane(vp,dp,povlook(blue,0.5),pc));


Sekarang kita buat dua titik pada lingkaran, yaitu tempat bola-bola menyinggung
kerucut.


\>function turnz(v) := return [-v[2],v[1],v[3]]

\>P1=projectToLine([0,u[1]],g1()); P1=turnz([P1[1],0,P1[2]]);

\>writeln(povpoint(P1,povlook(yellow)));

\>P2=projectToLine([0,u[2]],g1()); P2=turnz([P2[1],0,P2[2]]);

\>writeln(povpoint(P2,povlook(yellow)));


Kemudian kita buat dua titik tempat bola-bola menyinggung bidang. Kedua titik ini
adalah titik-titik fokus ellips.


\>P3=projectToLine([0,u[1]],g()); P3=[P3[1],0,P3[2]];

\>writeln(povpoint(P3,povlook(yellow)));

\>P4=projectToLine([0,u[2]],g()); P4=[P4[1],0,P4[2]];

\>writeln(povpoint(P4,povlook(yellow)));


Berikutnya kita hitung titik potong P1P2 dengan bidang.


\>t1=scalp(vp,P1)-dp; t2=scalp(vp,P2)-dp; P5=P1+t1/(t1-t2)\*(P2-P1);

\>writeln(povpoint(P5,povlook(yellow)));


Kita hubungkan titik-titik dengan ruas garis.


\>writeln(povsegment(P1,P2,povlook(yellow)));

\>writeln(povsegment(P5,P3,povlook(yellow)));

\>writeln(povsegment(P5,P4,povlook(yellow)));


Sekarang kita buat pita abu-abu, yaitu tempat bola-bola menyinggung kerucut.


\>pcw=povcone([0,0,0],0,[0,0,a],1.01);

\>pc1=povcylinder([0,0,P1[3]-defaultpointsize/2],[0,0,P1[3]+defaultpointsize/2],1);

\>writeln(povintersection([pcw,pc1],povlook(gray)));

\>pc2=povcylinder([0,0,P2[3]-defaultpointsize/2],[0,0,P2[3]+defaultpointsize/2],1);

\>writeln(povintersection([pcw,pc2],povlook(gray)));


Jalankan program Povray.


\>povend();


![images/TugasAplikom6Zidane25030630038-135.png](images/TugasAplikom6Zidane25030630038-135.png)

Untuk memperoleh anaglif dari gambar ini, kita perlu memasukkan semuanya ke dalam
fungsi scene. Fungsi ini akan dipakai dua kali nanti.


\>function scene () ...


    global a,u,dd,g,g1,defaultpointsize;
    writeln(povsphere([0,0,u[1]],dd[1],povlook(red)));
    writeln(povsphere([0,0,u[2]],dd[2],povlook(red)));
    writeln(povcone([0,0,0],0,[0,0,a],1,povlook(lightgray,1)));
    gp=g();
    pc=povcone([0,0,0],0,[0,0,a],1,"");
    vp=[gp[1],0,gp[2]]; dp=gp[3];
    writeln(povplane(vp,dp,povlook(blue,0.5),pc));
    P1=projectToLine([0,u[1]],g1()); P1=turnz([P1[1],0,P1[2]]);
    writeln(povpoint(P1,povlook(yellow)));
    P2=projectToLine([0,u[2]],g1()); P2=turnz([P2[1],0,P2[2]]);
    writeln(povpoint(P2,povlook(yellow)));
    P3=projectToLine([0,u[1]],g()); P3=[P3[1],0,P3[2]];
    writeln(povpoint(P3,povlook(yellow)));
    P4=projectToLine([0,u[2]],g()); P4=[P4[1],0,P4[2]];
    writeln(povpoint(P4,povlook(yellow)));
    t1=scalp(vp,P1)-dp; t2=scalp(vp,P2)-dp; P5=P1+t1/(t1-t2)*(P2-P1);
    writeln(povpoint(P5,povlook(yellow)));
    writeln(povsegment(P1,P2,povlook(yellow)));
    writeln(povsegment(P5,P3,povlook(yellow)));
    writeln(povsegment(P5,P4,povlook(yellow)));
    pcw=povcone([0,0,0],0,[0,0,a],1.01);
    pc1=povcylinder([0,0,P1[3]-defaultpointsize/2],[0,0,P1[3]+defaultpointsize/2],1);
    writeln(povintersection([pcw,pc1],povlook(gray)));
    pc2=povcylinder([0,0,P2[3]-defaultpointsize/2],[0,0,P2[3]+defaultpointsize/2],1);
    writeln(povintersection([pcw,pc2],povlook(gray)));
    endfunction
</pre>
Anda memerlukan kacamata merah/sian untuk menikmati efek berikut.


\>povanaglyph("scene",zoom=11,center=[0,0,0.5],height=10°,angle=140°);


![images/TugasAplikom6Zidane25030630038-136.png](images/TugasAplikom6Zidane25030630038-136.png)

## Ringkasan Hasil

Pada Contoh 7, jari-jari kedua bola Dandelin diperoleh dari persamaan jarak yang sama
ke dua garis pembentuk kerucut dan ke garis irisan. Untuk kerucut dengan a = 2
diperoleh pusat bola pada (0, 1/3) dan (0, 1) dengan jari-jari 0.1491 dan 0.4472.
Gambar Povray memperlihatkan kedua bola menyinggung kerucut dan bidang, dengan
titik-titik singgung pada bidang sebagai fokus ellips.


# Contoh 8: Geometri Bumi

## Uraian Materi

Pada permukaan bola, jarak terpendek dua titik diukur sepanjang lingkaran besar (great
circle). Jika dua titik memiliki lintang phi1, phi2 dan selisih bujur delta, jaraknya
pada bola berjari-jari R adalah


Jumlah sudut segitiga bola lebih dari 180 derajat. Selisihnya disebut ekses sferis E =
A + B + C - pi, dan luas segitiga bola adalah L = E R^2. Posisi geografis dinyatakan
dengan lintang dan bujur dalam radian (utara dan timur positif), dan arah (heading)
diukur dari utara. Karena lintasan terpendek mengikuti lingkaran besar, arah kompas
harus terus disesuaikan sepanjang perjalanan.


Pada notebook ini, kita ingin melakukan perhitungan pada bola. Fungsi-fungsinya
terdapat dalam file "spherical.e" yang ikut terpasang bersama EMT. Kita perlu memuat file tersebut
lebih dulu.


\>load spherical;


Untuk memasukkan posisi geografis, kita memakai vektor dengan dua koordinat dalam
radian (utara dan timur, nilai negatif untuk selatan dan barat). Berikut koordinat
Kampus FMIPA UNY.


\>FMIPA=[rad(-7,-46.467),rad(110,23.05)]


    [-0.13569,  1.92657]

Anda dapat mencetak posisi ini dengan sposprint (spherical position print).


\>sposprint(FMIPA) // posisi garis lintang dan garis bujur FMIPA UNY


    S 7°46.467' E 110°23.050'

Mari kita tambahkan dua kota lagi, Solo dan Semarang.


\>Solo=[rad(-7,-34.333),rad(110,49.683)]; Semarang=[rad(-6,-59.05),rad(110,24.533)];

\>sposprint(Solo), sposprint(Semarang),


    S 7°34.333' E 110°49.683'
    S 6°59.050' E 110°24.533'

Pertama kita hitung vektor dari satu titik ke titik lain pada bola ideal. Vektor ini
berbentuk [arah,jarak] dalam radian. Untuk menghitung jarak di bumi, kita kalikan
dengan jari-jari bumi pada lintang 7°.


\>br=svector(FMIPA,Solo); degprint(br[1]), br[2]\*rearth(7°)-\>" km", // perkiraan jarak FMIPA-Solo


    65°20'26.60''
    53.8945384608 km

Ini adalah hampiran yang baik. Rutin-rutin berikut memakai hampiran yang lebih baik
lagi. Pada jarak sependek ini hasilnya hampir sama.


\>esdist(FMIPA,Semarang)-\>" km", // perkiraan jarak FMIPA-Semarang


    88.0114026318 km

Ada fungsi untuk arah (heading) yang memperhitungkan bentuk bumi yang elips. Sekali
lagi, kita cetak dengan cara yang lebih lanjut.


\>sdegprint(esdir(FMIPA,Solo))


         65.34°

Jumlah sudut suatu segitiga pada bola melebihi 180°.


\>asum=sangle(Solo,FMIPA,Semarang)+sangle(FMIPA,Solo,Semarang)+sangle(FMIPA,Semarang,Solo); degprint(asum)


    180°0'10.77''

Hal ini dapat dipakai untuk menghitung luas segitiga. Catatan: untuk segitiga kecil,
hasilnya tidak akurat karena galat pengurangan pada asum-pi.


\>(asum-pi)\*rearth(7°)^2-\>" km^2", // perkiraan luas segitiga FMIPA-Solo-Semarang


    2123.67056312 km^2

Ada fungsi untuk ini, yang memakai lintang rata-rata segitiga untuk menghitung
jari-jari bumi, dan menangani galat pembulatan untuk segitiga yang sangat kecil.


\>esarea(Solo,FMIPA,Semarang)-\>" km^2", //perkiraan yang sama dengan fungsi esarea()


    2123.64310526 km^2

Kita juga dapat menambahkan vektor ke posisi. Sebuah vektor memuat arah dan jarak,
keduanya dalam radian. Untuk memperoleh vektor kita pakai svector. Untuk menambahkan
vektor ke suatu posisi kita pakai saddvector.


\>v=svector(FMIPA,Solo); sposprint(saddvector(FMIPA,v)), sposprint(Solo),


    S 7°34.333' E 110°49.683'
    S 7°34.333' E 110°49.683'

Fungsi-fungsi ini mengasumsikan bola ideal. Hal yang sama pada bumi.


\>sposprint(esadd(FMIPA,esdir(FMIPA,Solo),esdist(FMIPA,Solo))), sposprint(Solo),


    S 7°34.333' E 110°49.683'
    S 7°34.333' E 110°49.683'

Mari kita beralih ke contoh yang lebih besar, Tugu Jogja dan Monas Jakarta
(menggunakan Google Earth untuk mencari koordinatnya).


\>Tugu=[-7.7833°,110.3661°]; Monas=[-6.175°,106.811944°];

\>sposprint(Tugu), sposprint(Monas)


    S 7°46.998' E 110°21.966'
    S 6°10.500' E 106°48.717'

Menurut Google Earth, jaraknya 429,66 km. Kita memperoleh hampiran yang baik.


\>esdist(Tugu,Monas)-\>" km", // perkiraan jarak Tugu Jogja - Monas Jakarta


    431.565659488 km

Arahnya sama dengan yang dihitung di Google Earth.


\>degprint(esdir(Tugu,Monas))


    294°17'2.85''

Namun, kita tidak lagi memperoleh posisi tujuan yang tepat jika kita menambahkan arah
dan jarak ke posisi awal. Hal ini karena kita tidak menghitung fungsi invers secara
eksak, melainkan memakai hampiran jari-jari bumi sepanjang lintasan.


\>sposprint(esadd(Tugu,esdir(Tugu,Monas),esdist(Tugu,Monas)))


    S 6°10.500' E 106°48.717'

Galatnya tidak besar.


\>sposprint(Monas),


    S 6°10.500' E 106°48.717'

Tentu saja, kita tidak dapat berlayar dengan arah yang sama dari satu tujuan ke tujuan
lain jika ingin menempuh lintasan terpendek. Bayangkan Anda terbang ke arah timur laut
dari sembarang titik di bumi. Maka Anda akan berputar spiral menuju kutub utara.
Lingkaran besar tidak mengikuti arah yang konstan!


Perhitungan berikut menunjukkan bahwa kita jauh meleset dari tujuan yang benar jika
memakai arah yang sama sepanjang perjalanan.


\>dist=esdist(Tugu,Monas); hd=esdir(Tugu,Monas);


Sekarang kita tambahkan 10 kali sepersepuluh jarak, memakai arah ke Monas yang kita
peroleh di Tugu.


\>p=Tugu; loop 1 to 10; p=esadd(p,hd,dist/10); end;


Hasilnya jauh meleset.


\>sposprint(p), skmprint(esdist(p,Monas))


    S 6°11.250' E 106°48.372'
         1.529km

Sebagai contoh lain, mari ambil dua titik di bumi pada lintang yang sama.


\>P1=[30°,10°]; P2=[30°,50°];


Lintasan terpendek dari P1 ke P2 bukanlah lingkaran lintang 30°, melainkan lintasan
yang lebih pendek yang dimulai 10° lebih ke utara di P1.


\>sdegprint(esdir(P1,P2))


         79.69°

Tetapi jika kita mengikuti pembacaan kompas ini, kita akan berputar spiral ke kutub
utara! Jadi kita harus menyesuaikan arah sepanjang perjalanan. Untuk keperluan kasar,
kita sesuaikan setiap 1/10 jarak total.


\>p=P1;  dist=esdist(P1,P2); ...  
\>     loop 1 to 10; dir=esdir(p,P2); sdegprint(dir), p=esadd(p,dir,dist/10); end;


         79.69°
         81.67°
         83.71°
         85.78°
         87.89°
         90.00°
         92.12°
         94.22°
         96.29°
         98.33°

Jaraknya tidak tepat, karena kita menambahkan sedikit galat jika mengikuti arah yang
sama terlalu lama.


\>skmprint(esdist(p,P2))


         0.203km

Kita memperoleh hampiran yang baik jika kita menyesuaikan arah setiap 1/100 jarak
total dari Tugu ke Monas.


\>p=Tugu; dist=esdist(Tugu,Monas); ...  
\>     loop 1 to 100; p=esadd(p,esdir(p,Monas),dist/100); end;

\>skmprint(esdist(p,Monas))


         0.000km

Untuk keperluan navigasi, kita dapat memperoleh barisan posisi GPS sepanjang lingkaran
besar ke Monas dengan fungsi navigate.


\>load spherical; v=navigate(Tugu,Monas,10); ...  
\>     loop 1 to rows(v); sposprint(v[#]), end;


    S 7°46.998' E 110°21.966'
    S 7°37.422' E 110°0.573'
    S 7°27.829' E 109°39.196'
    S 7°18.219' E 109°17.834'
    S 7°8.592' E 108°56.488'
    S 6°58.948' E 108°35.157'
    S 6°49.289' E 108°13.841'
    S 6°39.614' E 107°52.539'
    S 6°29.924' E 107°31.251'
    S 6°20.219' E 107°9.977'
    S 6°10.500' E 106°48.717'

Kita tulis sebuah fungsi yang menggambar bumi, kedua posisi, dan posisi-posisi di
antaranya.


\>function testplot ...


    useglobal;
    plotearth;
    plotpos(Tugu,"Tugu Jogja"); plotpos(Monas,"Monas");
    plotposline(v);
    endfunction
</pre>
Sekarang gambar semuanya.


\>plot3d("testplot",angle=25, height=6,\>own,\>user,zoom=4):


![images/TugasAplikom6Zidane25030630038-137.png](images/TugasAplikom6Zidane25030630038-137.png)

Atau pakai plot3d untuk memperoleh tampilan anaglif. Ini tampak sangat bagus dengan
kacamata merah/sian.


\>plot3d("testplot",angle=25,height=6,distance=5,own=1,anaglyph=1,zoom=4):


![images/TugasAplikom6Zidane25030630038-138.png](images/TugasAplikom6Zidane25030630038-138.png)

## Ringkasan Hasil

Pada Contoh 8, jarak FMIPA UNY ke Solo kira-kira 53.89 km, ke Semarang 88.01 km, dan
jarak Tugu Jogja ke Monas Jakarta kira-kira 431.57 km (Google Earth: 429.66 km).
Jumlah sudut segitiga FMIPA-Solo-Semarang melebihi 180 derajat sebesar kira-kira 10.77
detik busur sehingga luasnya kira-kira 2123.6 km persegi. Lintasan terpendek mengikuti
lingkaran besar sehingga arah kompas harus terus disesuaikan sepanjang perjalanan.


# Tambahan: Teori dan Soal-soal Geometri dengan EMT

Bagian ini melengkapi topik-topik pada petunjuk tugas yang belum tercakup pada
contoh-contoh di atas, yaitu menggambar segi banyak, ellips, parabola, dan hiperbola;
titik tengah, garis berat, dan garis tinggi; lingkaran melalui tiga titik; parabola
dengan fokus dan garis arah; ellips dan hiperbola dengan dua fokus; serta perhitungan
geometris. Setiap bagian terdiri atas uraian materi, penyelesaian soal dengan EMT, dan
penjelasan hasilnya. Seluruh perintah memakai fungsi dari geometry.e.


\>load geometry; color(1);


## Tambahan A. Menggambar Segi Banyak, Lingkaran, Ellips, Parabola, dan Hiperbola

## Uraian Materi

Segi banyak (poligon) digambar dengan menghubungkan titik-titik sudutnya secara
berurutan, dan titik terakhir dihubungkan kembali ke titik pertama. Segi-n beraturan
mempunyai n titik sudut pada lingkaran luar berjari-jari r dan berpusat di O, dengan
sudut pusat 2pi/n antara dua titik sudut berurutan. Luas poligon dengan titik sudut
(x_i, y_i) dihitung dengan rumus sepatu (Gauss). Kurva-kurva kerucut (konik)
dinyatakan dengan persamaan implisit f(x,y) = 0:


* 
lingkaran: (x-a)^2 + (y-b)^2 = r^2

* 
ellips: x^2/p^2 + y^2/q^2 = 1

* 
parabola: y = x^2/(4f), dengan fokus (0,f) dan garis arah y = -f

* 
hiperbola: x^2/p^2 - y^2/q^2 = 1


## Soal A.1 (Segi Lima Sembarang: Gambar, Keliling, dan Luas)

Penyelesaian: koordinat dimasukkan dalam vektor x dan y. Titik pertama diulang di
akhir agar poligon tertutup. Keliling adalah jumlah panjang sisi-sisinya, dan luas
dihitung dengan rumus sepatu.


\>x=[0,4,5,2,-1]; y=[0,0,3,5,3]; ...  
\>   setPlotRange(-2,6,-1,6); aspect(1); ...  
\>   plot2d(x|x[1],y|y[1],add=1,color=3); ...  
\>   plotPoint([0,0],"A"); plotPoint([4,0],"B"); plotPoint([5,3],"C"); ...  
\>   plotPoint([2,5],"D"); plotPoint([-1,3],"E"):


![images/TugasAplikom6Zidane25030630038-139.png](images/TugasAplikom6Zidane25030630038-139.png)

\>xs=x[2:5]|x[1]; ys=y[2:5]|y[1]; ...  
\>   keliling=sum(sqrt((xs-x)^2+(ys-y)^2)) // jumlah panjang sisi


    17.5356578713

\>luas=0.5\*abs(sum(x\*ys-xs\*y)) // rumus sepatu


    21

Penjelasan hasil: segi lima digambar dengan garis hijau tertutup melalui kelima titik.
Keliling = 4 + 2 akar(10) + 2 akar(13) kira-kira 17.5357 dan luas = 21 satuan luas.


## Soal A.2 (Segi Enam Beraturan dan Lingkaran Luarnya)

Penyelesaian: titik sudutnya (r cos t, r sin t) dengan t = 0, 2pi/6, ..., 2pi. Karena
n genap, dua titik sudut berada di kanan dan kiri pusat. Panjang sisi segi enam
beraturan sama dengan r.


\>n=6; r=3; t=(0:n)\*2\*pi/n; ...  
\>   setPlotRange(4.5); aspect(1); ...  
\>   plotCircle(circleWithCenter([0,0],r),"Lingkaran luar"); ...  
\>   plot2d(r\*cos(t),r\*sin(t),add=1,color=3); plotPoint([0,0],"O"):


![images/TugasAplikom6Zidane25030630038-140.png](images/TugasAplikom6Zidane25030630038-140.png)

Penjelasan hasil: tampak segi enam beraturan berwarna hijau yang semua titik sudutnya
terletak pada lingkaran luar berjari-jari 3, dan sisi-sisinya sama panjang 3.


## Soal A.3 (Lingkaran, Ellips, Parabola, dan Hiperbola dalam Satu Bidang)

Penyelesaian: setiap persamaan diubah menjadi f(x,y) = 0 dan digambar sebagai kurva
tingkat nol dengan plot2d(..., level=0). Persamaan pertama adalah ellips (setengah
sumbu 5 dan 4), kedua parabola (terbuka ke atas dengan puncak di titik asal), dan
ketiga hiperbola (memotong sumbu x di x = 3 dan x = -3).


\>setPlotRange(-9,9,-7,9); aspect(1); ...  
\>   plot2d("x^2/25+y^2/16-1",level=0,add=1,contourcolor=red); ...  
\>   plot2d("x^2/8-y",level=0,add=1,contourcolor=blue); ...  
\>   plot2d("x^2/9-y^2/16-1",level=0,add=1,contourcolor=green); ...  
\>   plotPoint([0,0],"O"):


![images/TugasAplikom6Zidane25030630038-141.png](images/TugasAplikom6Zidane25030630038-141.png)

Penjelasan hasil: kurva merah adalah ellips tertutup, kurva biru adalah parabola yang
terbuka ke atas, dan kurva hijau adalah hiperbola dengan dua cabang di kiri dan kanan.
Ketiga kurva berbagi pusat atau puncak di sekitar titik asal.


## Tambahan B. Titik Tengah, Garis Berat, Garis Tinggi, dan Garis Sumbu

## Uraian Materi

* 
Titik tengah ruas AB adalah M = (A + B)/2.

* 
Garis berat (median) adalah ruas garis dari titik sudut ke titik tengah sisi di
* hadapannya. Ketiga garis berat bertemu di titik berat G = (A + B + C)/3, dan G membagi
* setiap garis berat dengan perbandingan 2 : 1 dari titik sudut.

* 
Garis tinggi adalah garis dari titik sudut yang tegak lurus sisi di hadapannya.
* Ketiga garis tinggi bertemu di titik tinggi (ortosentrum) H.

* 
Garis sumbu sisi adalah garis yang melalui titik tengah sisi dan tegak lurus sisi
* tersebut. Ketiga garis sumbu bertemu di pusat lingkaran luar O.

* 
Garis bagi sudut membagi sudut menjadi dua bagian sama besar. Menurut teorema garis
* bagi, garis bagi sudut A memotong BC di D dengan BD : DC = AB : AC.


## Soal B.1 (Garis Berat dan Titik Berat)

\>setPlotRange(-1,7,-1,6); aspect(1); ...  
\>   A=[0,0]; B=[6,0]; C=[2,5]; ...  
\>   plotPoint(A,"A"); plotPoint(B,"B"); plotPoint(C,"C"); ...  
\>   plotSegment(A,B,""); plotSegment(B,C,""); plotSegment(C,A,""):


![images/TugasAplikom6Zidane25030630038-142.png](images/TugasAplikom6Zidane25030630038-142.png)

\>Ma=(B+C)/2, Mb=(A+C)/2, Mc=(A+B)/2 // titik tengah sisi BC, AC, AB


    [4,  2.5]
    [1,  2.5]
    [3,  0]

\>plotPoint(Ma,"Ma"); plotPoint(Mb,"Mb"); plotPoint(Mc,"Mc"); ...  
\>   color(5); plotSegment(A,Ma,""); plotSegment(B,Mb,""); plotSegment(C,Mc,""); color(1); ...  
\>   G=lineIntersection(lineThrough(A,Ma),lineThrough(B,Mb)) // titik berat


    [2.66667,  1.66667]

\>plotPoint(G,"G"):


![images/TugasAplikom6Zidane25030630038-143.png](images/TugasAplikom6Zidane25030630038-143.png)

\>(A+B+C)/3 // rumus rata-rata koordinat


    [2.66667,  1.66667]

\>distance(A,G)/distance(G,Ma) // perbandingan AG : GMa


    2

\>l3=lineThrough(C,Mc); l3[1]\*G[1]+l3[2]\*G[2]-l3[3] // G juga pada garis berat dari C (hasil 0)


    0

Penjelasan hasil: titik tengah sisi adalah Ma = (4, 2.5), Mb = (1, 2.5), dan Mc = (3,
0). Titik potong dua garis berat G = (2.6667, 1.6667) sama dengan rata-rata koordinat
(8/3, 5/3). Perbandingan AG : GMa = 2, sehingga G membagi garis berat 2 : 1, dan G
juga terletak pada garis berat ketiga (sisa 0).


## Soal B.2 (Garis Tinggi, Garis Sumbu, dan Garis Euler)

\>setPlotRange(-2,8,-3,7); aspect(1); ...  
\>   A=[0,0]; B=[6,0]; C=[2,5]; G=(A+B+C)/3; ...  
\>   plotPoint(A,"A"); plotPoint(B,"B"); plotPoint(C,"C"); ...  
\>   plotSegment(A,B,""); plotSegment(B,C,""); plotSegment(C,A,""); ...  
\>   color(5); plotLine(perpendicular(A,lineThrough(B,C)),""); ...  
\>   plotLine(perpendicular(B,lineThrough(A,C)),""); ...  
\>   plotLine(perpendicular(C,lineThrough(A,B)),""); color(1); ...  
\>   H=lineIntersection(perpendicular(A,lineThrough(B,C)),perpendicular(B,lineThrough(A,C))); ...  
\>   cc=circleThrough(A,B,C); O=getCircleCenter(cc); R=getCircleRadius(cc); ...  
\>   plotCircle(cc,""); plotPoint(H,"H"); plotPoint(O,"O"); plotPoint(G,"G"); ...  
\>   color(3); plotLine(lineThrough(O,H),"Garis Euler"); color(1):


![images/TugasAplikom6Zidane25030630038-144.png](images/TugasAplikom6Zidane25030630038-144.png)

\>H, O, R, G


    [2,  1.6]
    [3,  1.7]
    3.44818792991
    [2.66667,  1.66667]

\>H-(3\*G-2\*O) // vektor nol berarti H = 3G - 2O (H, G, O segaris, OG:GH = 1:2)


    [0,  0]

Penjelasan hasil: titik tinggi H = (2, 1.6), pusat lingkaran luar O = (3, 1.7) dengan
jari-jari R = 3.4482, dan titik berat G = (2.6667, 1.6667). Hasil H - (3G - 2O) adalah
vektor nol, sehingga H = 3G - 2O. Artinya H, G, O segaris dan G membagi OH dengan
perbandingan OG : GH = 1 : 2, sesuai teorema garis Euler. Garis-garis hijau pada
gambar adalah ketiga garis tinggi yang bertemu di H.


## Soal B.3 (Teorema Garis Bagi Sudut)

\>D=lineIntersection(angleBisector(B,A,C),lineThrough(B,C)) // kaki garis bagi sudut A pada BC


    [3.89199,  2.63501]

\>distance(B,D)/distance(D,C), distance(A,B)/distance(A,C)


    1.11417202906
    1.11417202906

\>plotPoint(D,"D"); color(5); plotSegment(A,D,""); color(1):


![images/TugasAplikom6Zidane25030630038-145.png](images/TugasAplikom6Zidane25030630038-145.png)

Penjelasan hasil: D = (3.8920, 2.6350), dan kedua perbandingan bernilai 1.1142. Jadi
BD : DC = AB : AC, sesuai teorema garis bagi.


## Tambahan C. Pusat dan Jari-jari Lingkaran, Lingkaran Melalui Tiga Titik, Lingkaran Luar dan Dalam

## Uraian Materi

Persamaan lingkaran berpusat di M(a,b) dengan jari-jari r adalah (x-a)^2 + (y-b)^2 =
r^2. Bentuk umumnya x^2 + y^2 + Dx + Ey + F = 0 dengan pusat (-D/2, -E/2) dan
jari-jari akar(D^2/4 + E^2/4 - F). Tiga titik yang tidak segaris menentukan tepat satu
lingkaran, yaitu lingkaran luar segitiga yang titik sudutnya ketiga titik tersebut;
pusatnya adalah titik potong garis sumbu. Pada segitiga siku-siku, pusat lingkaran
luar berada di titik tengah hipotenusa. Hubungan Euler antara lingkaran luar dan
lingkaran dalam adalah OI^2 = R(R - 2r).


## Soal C.1 (Lingkaran Luar dan Dalam Segitiga Siku-siku 3-4-5)

\>setPlotRange(-1,5,-1,4); aspect(1); ...  
\>   A=[0,0]; B=[4,0]; C=[0,3]; ...  
\>   plotPoint(A,"A"); plotPoint(B,"B"); plotPoint(C,"C"); ...  
\>   plotSegment(A,B,""); plotSegment(B,C,""); plotSegment(C,A,""); ...  
\>   cL=circleThrough(A,B,C); O=getCircleCenter(cL); R=getCircleRadius(cL); ...  
\>   plotPoint(O,"O"); plotCircle(cL,"Lingkaran luar"); ...  
\>   P=lineIntersection(angleBisector(A,C,B),angleBisector(C,A,B)); ...  
\>   r=norm(P-projectToLine(P,lineThrough(A,B))); ...  
\>   plotPoint(P,"I"); plotCircle(circleWithCenter(P,r),"Lingkaran dalam"):


![images/TugasAplikom6Zidane25030630038-146.png](images/TugasAplikom6Zidane25030630038-146.png)

\>O, R, P, r


    [2,  1.5]
    2.5
    [1,  1]
    1

\>norm(O-P)^2, R\*(R-2\*r) // hubungan Euler OI^2 = R(R-2r)


    1.25
    1.25

Penjelasan hasil: pusat lingkaran luar O = (2, 1.5) adalah titik tengah hipotenusa BC
dengan jari-jari R = 2.5 (setengah hipotenusa 5). Pusat lingkaran dalam I = (1, 1)
dengan jari-jari r = 1 (r = (3 + 4 - 5)/2). Nilai OI^2 = 1.25 sama dengan R(R - 2r) =
2.5 x 0.5 = 1.25, sehingga hubungan Euler terpenuhi.


## Soal C.2 (Persamaan Lingkaran Melalui Tiga Titik)

\>cs &= circleThrough([0,0],[4,0],[0,3]); $getCircleEquation(cs,x,y)


$$\left(y-\frac{3}{2}\right)^2+\left(x-2\right)^2=\frac{25}{4}$$Penjelasan hasil: Maxima menghasilkan (y - 3/2)^2 + (x - 2)^2 = 25/4, yaitu lingkaran
berpusat di (2, 3/2) dengan jari-jari 5/2, sama dengan hasil numerik pada Soal C.1.


## Soal C.3 (Pusat dan Jari-jari dari Persamaan Umum)

Penyelesaian: dengan D = -6, E = 4, F = -12 diperoleh pusat (-D/2, -E/2) = (3, -2) dan
jari-jari akar(9 + 4 + 12) = 5. Hal ini sama dengan melengkapkan kuadrat: (x - 3)^2 +
(y + 2)^2 = 25.


\>D0=-6; E0=4; F0=-12; ...  
\>   pusat=[-D0/2,-E0/2], jari=sqrt(D0^2/4+E0^2/4-F0)


    [3,  -2]
    5

\>setPlotRange(-4,10,-8,6); aspect(1); ...  
\>   plotPoint(pusat,"M"); plotCircle(circleWithCenter(pusat,jari),"x^2+y^2-6x+4y-12=0"):


![images/TugasAplikom6Zidane25030630038-148.png](images/TugasAplikom6Zidane25030630038-148.png)

Penjelasan hasil: EMT menampilkan pusat [3, -2] dan jari-jari 5. Gambar memperlihatkan
lingkaran berjari-jari 5 yang berpusat di titik M(3,-2), melalui titik (8,-2) di kanan
dan (3,3) di atas.


## Tambahan D. Parabola dengan Fokus dan Garis Arah

## Uraian Materi

Parabola adalah tempat kedudukan titik-titik P(x,y) yang jaraknya ke titik fokus F
sama dengan jaraknya ke garis arah (direktriks) g. Untuk fokus F(0,f) dan garis arah y
= -f, kondisi akar(x^2 + (y-f)^2) = |y + f| dikuadratkan menghasilkan x^2 = 4fy.
Puncak parabola berada di tengah antara fokus dan garis arah, dan sumbu simetrinya
tegak lurus garis arah melalui fokus.


## Soal D.1 (Parabola dengan Fokus F(0,2) dan Garis Arah y = -2)

\>$solve(x^2+(y-2)^2=(y+2)^2,y) // jarak ke F = jarak ke garis arah


$$\left[ y=\frac{x^2}{8} \right] $$\>setPlotRange(-8,8,-4,9); aspect(1); ...  
\>   F=[0,2]; plotPoint(F,"F"); plotLine(lineThrough([0,-2],[1,-2]),"Garis arah y=-2"); ...  
\>   plot2d("x^2/8",add=1,color=blue); ...  
\>   T=[4,2]; plotPoint(T,"T"); plotSegment(T,F,""); plotSegment(T,[4,-2],""); plotPoint([4,-2],"T'"):


![images/TugasAplikom6Zidane25030630038-150.png](images/TugasAplikom6Zidane25030630038-150.png)

\>distance(T,F), abs(T[2]-(-2)) // jarak T ke F = jarak T ke garis arah


    4
    4

Penjelasan hasil: Maxima menghasilkan y = x^2/8, yaitu parabola x^2 = 8y dengan f = 2.
Gambar menunjukkan parabola biru terbuka ke atas dengan puncak (0,0) di tengah antara
fokus F dan garis arah. Untuk T(4,2): jarak ke F adalah 4 dan jarak ke garis arah
adalah |2 + 2| = 4, sehingga sama besar.


## Soal D.2 (Parabola dengan Fokus F(2,1) dan Garis Arah x = -2)

Penyelesaian: kondisi (x-2)^2 + (y-1)^2 = (x+2)^2 memberikan (y-1)^2 = 8x, yaitu
parabola yang terbuka ke kanan dengan puncak (0,1). Persamaan ini digambar sebagai
kurva tingkat nol dari f(x,y) = (x-2)^2 + (y-1)^2 - (x+2)^2.


\>$solve((x-2)^2+(y-1)^2=(x+2)^2,x)


$$\left[ x=\frac{y^2-2\,y+1}{8} \right] $$\>setPlotRange(-4,10,-6,8); aspect(1); ...  
\>   plotPoint([2,1],"F"); plotLine(lineThrough([-2,0],[-2,1]),"Garis arah x=-2"); ...  
\>   plot2d("(x-2)^2+(y-1)^2-(x+2)^2",level=0,add=1,contourcolor=red):


![images/TugasAplikom6Zidane25030630038-152.png](images/TugasAplikom6Zidane25030630038-152.png)

Penjelasan hasil: Maxima menghasilkan x = (y - 1)^2/8. Gambar memperlihatkan parabola
merah yang terbuka ke kanan, melalui puncak (0,1) yang berada di tengah antara F(2,1)
dan garis arah x = -2.


## Tambahan E. Ellips dan Hiperbola dengan Dua Fokus

## Uraian Materi

Ellips dengan fokus P dan Q adalah tempat kedudukan titik-titik yang jumlah jaraknya
ke P dan Q konstan, yaitu 2a. Dengan jarak fokus 2c, setengah sumbu pendeknya b =
akar(a^2 - c^2), eksentrisitasnya e = c/a, dan luasnya pi a b. Hiperbola dengan fokus
P dan Q adalah tempat kedudukan titik-titik yang selisih mutlak jaraknya ke P dan Q
konstan, yaitu 2a, dengan b = akar(c^2 - a^2), e = c/a &gt; 1, dan garis asimtot yang
melalui pusat.


## Soal E.1 (Ellips dengan Fokus (-3,0) dan (3,0), Jumlah Jarak 10)

\>setPlotRange(-8,8,-6,6); aspect(1); ...  
\>   P=[-3,0]; Q=[3,0]; plotPoint(P,"F1"); plotPoint(Q,"F2"); ...  
\>   function jml(x,y) := sqrt((x-P[1])^2+(y-P[2])^2)+sqrt((x-Q[1])^2+(y-Q[2])^2)

\>plot2d("jml(x,y)-10",level=0,add=1,contourcolor=red); ...  
\>   T=[0,4]; plotPoint(T,"T"); plotSegment(T,P,""); plotSegment(T,Q,""):


![images/TugasAplikom6Zidane25030630038-153.png](images/TugasAplikom6Zidane25030630038-153.png)

\>distance(T,P)+distance(T,Q) // = 10 = 2a


    10

\>a=5; cf=3; b=sqrt(a^2-cf^2), cf/a, pi\*a\*b // b, eksentrisitas, luas


    4
    0.6
    62.8318530718

Penjelasan hasil: kurva merah berbentuk ellips dengan pusat (0,0). Jumlah jarak titik
T(0,4) ke kedua fokus adalah 5 + 5 = 10. Diperoleh a = 5, b = 4, e = 3/5 = 0.6, dan
luas pi a b = 62.8319 (20 pi). Persamaan ellipsnya x^2/25 + y^2/16 = 1.


## Soal E.2 (Ellips dengan Fokus Miring)

Penyelesaian: pusat ellips adalah titik tengah fokus M = (1,3). Jarak kedua fokus =
akar(36 + 16) = akar(52), sehingga c = akar(13) = 3.6056, b = akar(25 - 13) = akar(12)
= 3.4641, e = 0.7211, dan luas = 5 x 3.4641 x pi = 54.414. Sumbu ellips miring
mengikuti garis PQ.


\>P=[-2,1]; Q=[4,5]; ...  
\>   setPlotRange(-8,10,-5,11); aspect(1); ...  
\>   plotPoint(P,"F1"); plotPoint(Q,"F2"); M=(P+Q)/2; plotPoint(M,"M"); ...  
\>   plot2d("jml(x,y)-10",level=0,add=1,contourcolor=blue); ...  
\>   plotLine(lineThrough(P,Q),""):


![images/TugasAplikom6Zidane25030630038-154.png](images/TugasAplikom6Zidane25030630038-154.png)

\>cf=distance(P,Q)/2, b=sqrt(25-cf^2), cf/5, pi\*5\*b


    3.60555127546
    3.46410161514
    0.721110255093
    54.413980927

Penjelasan hasil: EMT menampilkan c = 3.6056, b = 3.4641, e = 0.7211, dan luas 54.414.
Gambar menunjukkan ellips biru yang miring sehingga sumbu panjangnya berimpit dengan
garis lurus yang melalui kedua fokus.


## Soal E.3 (Hiperbola dengan Fokus (-5,0) dan (5,0), Selisih Jarak 6)

Penyelesaian: 2a = 6 sehingga a = 3, c = 5, b = akar(25 - 9) = 4, dan e = 5/3.
Persamaannya x^2/9 - y^2/16 = 1 dengan asimtot y = pm (4/3)x yang melalui titik asal
dan titik (3,4) serta (3,-4).


\>P=[-5,0]; Q=[5,0]; ...  
\>   function selisih(x,y) := abs(sqrt((x-P[1])^2+(y-P[2])^2)-sqrt((x-Q[1])^2+(y-Q[2])^2))

\>setPlotRange(-10,10,-8,8); aspect(1); ...  
\>   plotPoint(P,"F1"); plotPoint(Q,"F2"); ...  
\>   plot2d("selisih(x,y)-6",level=0,add=1,contourcolor=green); ...  
\>   color(5); plotLine(lineThrough([0,0],[3,4]),""); plotLine(lineThrough([0,0],[3,-4]),""); color(1):


![images/TugasAplikom6Zidane25030630038-155.png](images/TugasAplikom6Zidane25030630038-155.png)

\>T=[5,16/3]; distance(T,P)-distance(T,Q) // = 6 = 2a


    6

\>sqrt(5^2-3^2), 5/3 // b dan e


    4
    1.66666666667

Penjelasan hasil: kurva hijau terdiri atas dua cabang (kanan dan kiri) yang mendekati
kedua garis asimtot hijau. Untuk T(5, 16/3) yang terletak pada hiperbola, selisih
jaraknya ke P dan Q adalah 6 = 2a. EMT juga menampilkan b = 4 dan e = 5/3 = 1.6667.


## Tambahan F. Perhitungan Geometris: Jarak, Luas, Keliling, dan Sudut

## Uraian Materi

Beberapa rumus perhitungan geometris yang sering dipakai: jarak dua titik d =
akar((x2-x1)^2 + (y2-y1)^2); keliling segitiga K = a + b + c; luas segitiga L =
akar(s(s-a)(s-b)(s-c)) (Heron) atau dengan determinan; luas dan keliling lingkaran pi
r^2 dan 2 pi r; jarak titik P ke garis ax + by = c adalah |a x_P + b y_P - c|/akar(a^2
+ b^2); dan sudut antara dua sisi dari hasil kali titik dua vektor.


## Soal F.1 (Segitiga Sama Kaki dengan Lingkaran Luar dan Dalam)

\>A=[1,1]; B=[7,1]; C=[4,5]; ...  
\>   aa=distance(B,C); bb=distance(C,A); cc0=distance(A,B); ...  
\>   aa, bb, cc0 // panjang sisi


    5
    5
    6

\>keliling=aa+bb+cc0


    16

\>luas=abs(areaTriangle(A,B,C)) // rumus determinan


    12

\>s=keliling/2; sqrt(s\*(s-aa)\*(s-bb)\*(s-cc0)) // rumus Heron


    12

\>R=aa\*bb\*cc0/(4\*luas), r=luas/s // jari-jari lingkaran luar dan dalam


    3.125
    1.5

\>pi\*R^2, 2\*pi\*R // luas dan keliling lingkaran luar


    30.6796157577
    19.6349540849

\>pi\*r^2, 2\*pi\*r // luas dan keliling lingkaran dalam


    7.06858347058
    9.42477796077

\>degprint(computeAngle(B,A,C)) // besar sudut A


    53°7'48.37''

Penjelasan hasil: sisi-sisinya 5, 5, 6 (segitiga sama kaki), keliling 16, dan luas 12
baik dengan rumus determinan maupun Heron. Jari-jari lingkaran luar R = 3.125 dan
lingkaran dalam r = 1.5. Luas dan keliling lingkaran luar adalah 30.6796 dan 19.6350,
sedangkan lingkaran dalam 7.0686 dan 9.4248. Sudut A kira-kira 53 derajat 7 menit 48
detik (53.1301 derajat).


## Soal F.2 (Jarak Titik ke Garis)

\>g=[3,4,12]; P=[1,5]; ...  
\>   distance(P,projectToLine(P,g)) // jarak P ke garis g


    2.2

\>abs(3\*1+4\*5-12)/sqrt(3^2+4^2) // rumus jarak titik ke garis


    2.2

Penjelasan hasil: kedua cara menghasilkan 2.2. Jarak titik ke garis adalah jarak ke
kaki garis tegak lurusnya (proyeksi P pada garis), dan rumus |3 + 20 - 12|/5 = 11/5 =
2.2 memberikan hasil yang sama.


# Latihan

1. Gambarlah segi-n beraturan jika diketahui titik pusat O, n, dan jarak titik pusat ke
titik-titik sudut segi-n tersebut (jari-jari lingkaran luar segi-n), r.


Petunjuk:


* 
Besar sudut pusat yang menghadap masing-masing sisi segi-n adalah (360/n).

* 
Titik-titik sudut segi-n merupakan perpotongan lingkaran luar segi-n dan garis-garis yang
* melalui pusat dan saling membentuk sudut sebesar kelipatan (360/n).

* 
Untuk n ganjil, pilih salah satu titik sudut adalah di atas.

* 
Untuk n genap, pilih 2 titik di kanan dan kiri lurus dengan titik pusat.

* 
Anda dapat menggambar segi-3, 4, 5, 6, 7, dst beraturan.


2. Gambarlah suatu parabola yang melalui 3 titik yang diketahui.


Petunjuk:


- Misalkan persamaan parabolanya y= ax^2+bx+c.


- Substitusikan koordinat titik-titik yang diketahui ke persamaan tersebut.


- Selesaikan SPL yang terbentuk untuk mendapatkan nilai-nilai a, b, c.


3. Gambarlah suatu segi-4 yang diketahui keempat titik sudutnya, misalnya A, B, C, D.


   - Tentukan apakah segi-4 tersebut merupakan segi-4 garis singgung (sisinya-sisintya
merupakan garis singgung lingkaran yang sama yakni lingkaran dalam segi-4 tersebut).


   - Suatu segi-4 merupakan segi-4 garis singgung apabila keempat garis bagi sudutnya
bertemu di satu titik.


   - Jika segi-4 tersebut merupakan segi-4 garis singgung, gambar lingkaran dalamnya.


   - Tunjukkan bahwa syarat suatu segi-4 merupakan segi-4 garis singgung apabila hasil kali
panjang sisi-sisi yang berhadapan sama.


4. Gambarlah suatu ellips jika diketahui kedua titik fokusnya, misalnya P dan Q. Ingat
ellips dengan fokus P dan Q adalah tempat kedudukan titik-titik yang jumlah jarak ke P dan
ke Q selalu sama (konstan).


5. Gambarlah suatu hiperbola jika diketahui kedua titik fokusnya, misalnya P dan Q. Ingat
ellips dengan fokus P dan Q adalah tempat kedudukan titik-titik yang selisih jarak ke P dan
ke Q selalu sama (konstan).


## Jawaban Latihan Akhir

Berikut jawaban lima soal Latihan di atas, semuanya dikerjakan dengan EMT dan fungsi
dari geometry.e. Variabel titik pusat segi-n dinamai O, dan titik pusat lingkaran
dalam segi-4 dinamai Ip karena huruf I dipakai EMT sebagai satuan imajiner.


## Latihan 1: Segi-n beraturan jika diketahui pusat O, n, dan jari-jari lingkaran luar r

Titik-titik sudut segi-n beraturan adalah (O1 + r cos t_k, O2 + r sin t_k) dengan t_k
= t0 + 2 pi k/n, k = 0, ..., n. Untuk n ganjil dipilih satu titik sudut di atas (t0 =
pi/2), dan untuk n genap dua titik sudut di kanan dan kiri pusat (t0 = 0). Fungsi
segiN mengembalikan matriks 2 x (n+1) berisi koordinat x pada baris pertama dan
koordinat y pada baris kedua, dengan titik terakhir sama dengan titik pertama sehingga
poligon tertutup.


\>load geometry;

\>function segiN (O,r,n) ...  
\>  
<pre class="udf">      t=(mod(n,2)==1)*pi/2+(0:n)*2*pi/n;
      return [O[1]+r*cos(t); O[2]+r*sin(t)];
    endfunction
</pre>
\>setPlotRange(4); aspect(1); P=segiN([0,0],3,3); ...  
\>   plotCircle(circleWithCenter([0,0],3),"Segi-3 beraturan, r=3"); ...  
\>   plot2d(P[1],P[2],add=1,color=3); plotPoint([0,0],"O"):


![images/TugasAplikom6Zidane25030630038-156.png](images/TugasAplikom6Zidane25030630038-156.png)

\>setPlotRange(4); aspect(1); P=segiN([0,0],3,4); ...  
\>   plotCircle(circleWithCenter([0,0],3),"Segi-4 beraturan, r=3"); ...  
\>   plot2d(P[1],P[2],add=1,color=3); plotPoint([0,0],"O"):


![images/TugasAplikom6Zidane25030630038-157.png](images/TugasAplikom6Zidane25030630038-157.png)

\>setPlotRange(4); aspect(1); P=segiN([0,0],3,5); ...  
\>   plotCircle(circleWithCenter([0,0],3),"Segi-5 beraturan, r=3"); ...  
\>   plot2d(P[1],P[2],add=1,color=3); plotPoint([0,0],"O"):


![images/TugasAplikom6Zidane25030630038-158.png](images/TugasAplikom6Zidane25030630038-158.png)

\>setPlotRange(4); aspect(1); P=segiN([0,0],3,6); ...  
\>   plotCircle(circleWithCenter([0,0],3),"Segi-6 beraturan, r=3"); ...  
\>   plot2d(P[1],P[2],add=1,color=3); plotPoint([0,0],"O"):


![images/TugasAplikom6Zidane25030630038-159.png](images/TugasAplikom6Zidane25030630038-159.png)

\>setPlotRange(4); aspect(1); P=segiN([0,0],3,7); ...  
\>   plotCircle(circleWithCenter([0,0],3),"Segi-7 beraturan, r=3"); ...  
\>   plot2d(P[1],P[2],add=1,color=3); plotPoint([0,0],"O"):


![images/TugasAplikom6Zidane25030630038-160.png](images/TugasAplikom6Zidane25030630038-160.png)

\>n=[3,4,5,6,7]; 2\*3\*sin(pi/n) // panjang sisi


    [5.19615,  4.24264,  3.52671,  3,  2.6033]

\>n/2\*3^2\*sin(2\*pi/n) // luas segi-n beraturan, r = 3


    [11.6913,  18,  21.3988,  23.3827,  24.6277]

Penjelasan hasil: lima gambar menunjukkan segitiga sama sisi, persegi (tampak seperti
belah ketupat tegak karena titik sudutnya di atas dan bawah untuk n genap, titik di
kanan dan kiri), segi lima, segi enam, dan segi tujuh beraturan, semuanya terletak
pada lingkaran luar berjari-jari 3. Panjang sisi 2 r sin(pi/n) = 5.1962; 4.2426;
3.5267; 3.0000; 2.6033, dan luas (n/2) r^2 sin(2pi/n) = 11.6913; 18.0000; 21.3988;
23.3827; 24.6277. Makin banyak sisinya, luas makin mendekati luas lingkaran pi r^2 =
28.2743.


## Latihan 2: Parabola melalui tiga titik yang diketahui

Misalkan titik-titiknya A(-1,3), B(1,-1), C(3,3) dan persamaan parabola y = ax^2 + bx
+ c. Substitusi koordinat ketiga titik memberikan sistem persamaan linear tiga
variabel (a, b, c):


\>A=[-1,3]; B=[1,-1]; C=[3,3]; ...  
\>   M=[A[1]^2,A[1],1; B[1]^2,B[1],1; C[1]^2,C[1],1]; yv=[A[2];B[2];C[2]]; ...  
\>   abc=M\\yv // menyelesaikan SPL untuk koefisien a, b, c


                1 
               -2 
                0 

\>pa=abc[1]; pb=abc[2]; pc=abc[3]; ...  
\>   setPlotRange(-3,5,-3,6); aspect(1); ...  
\>   plotPoint(A,"A"); plotPoint(B,"B"); plotPoint(C,"C"); ...  
\>   plot2d("pa\*x^2+pb\*x+pc",add=1,color=blue):


![images/TugasAplikom6Zidane25030630038-161.png](images/TugasAplikom6Zidane25030630038-161.png)

\>-pb/(2\*pa), pc-pb^2/(4\*pa) // titik puncak


    1
    -1

Penjelasan hasil: penyelesaian SPL adalah a = 1, b = -2, c = 0, sehingga parabolanya y
= x^2 - 2x = (x - 1)^2 - 1. Parabola biru melalui ketiga titik A, B, C. Titik
puncaknya (1, -1) yang ternyata berimpit dengan titik B.


## Latihan 3: Segi-4 garis singgung

Segi-4 ABCD adalah segi-4 garis singgung jika ada lingkaran dalam yang menyinggung
keempat sisinya. Syarat: keempat garis bagi sudutnya bertemu di satu titik. Menurut
teorema Pitot, syarat ini setara dengan AB + CD = BC + DA, karena dari setiap titik
sudut dua garis singgung ke lingkaran dalam sama panjang: jika panjangnya p, q, r, s
pada titik sudut A, B, C, D, maka AB + CD = p + q + r + s = BC + DA.


Contoh 1: layang-layang A(0,0), B(4,3), C(8,0), D(4,-1).


\>A=[0,0]; B=[4,3]; C=[8,0]; D=[4,-1]; ...  
\>   distance(A,B)+distance(C,D), distance(B,C)+distance(D,A) // syarat Pitot


    9.12310562562
    9.12310562562

\>l1=angleBisector(D,A,B); l2=angleBisector(A,B,C); ...  
\>   l3=angleBisector(B,C,D); l4=angleBisector(C,D,A); ...  
\>   Ip=lineIntersection(l1,l2) // titik potong garis bagi sudut A dan B


    [4,  0.807764]

\>l3[1]\*Ip[1]+l3[2]\*Ip[2]-l3[3], l4[1]\*Ip[1]+l4[2]\*Ip[2]-l4[3] // keduanya 0


    0
    0

\>rI=norm(Ip-projectToLine(Ip,lineThrough(A,B)))


    1.75378874876

\>distance(Ip,projectToLine(Ip,lineThrough(B,C))), distance(Ip,projectToLine(Ip,lineThrough(C,D))), distance(Ip,projectToLine(Ip,lineThrough(D,A)))


    1.75378874876
    1.75378874876
    1.75378874876

\>setPlotRange(-1,9,-3,5); aspect(1); ...  
\>   plotPoint(A,"A"); plotPoint(B,"B"); plotPoint(C,"C"); plotPoint(D,"D"); ...  
\>   plotSegment(A,B,""); plotSegment(B,C,""); plotSegment(C,D,""); plotSegment(D,A,""); ...  
\>   color(5); plotLine(l1,""); plotLine(l2,""); plotLine(l3,""); plotLine(l4,""); color(1); ...  
\>   plotPoint(Ip,"I"); plotCircle(circleWithCenter(Ip,rI),"Lingkaran dalam"):


![images/TugasAplikom6Zidane25030630038-162.png](images/TugasAplikom6Zidane25030630038-162.png)

Penjelasan hasil: AB + CD = 5 + akar(17) = 9.1231 dan BC + DA = 5 + akar(17) = 9.1231,
sehingga syarat Pitot terpenuhi. Garis bagi sudut A dan B bertemu di Ip = (4, 0.8078),
dan hasil substitusi Ip ke garis bagi sudut C dan D adalah 0, sehingga keempat garis
bagi sudut konkuren. Jari-jari lingkaran dalam rI = 1.7538, dan jarak Ip ke keempat
sisi sama besar. Jadi ABCD adalah segi-4 garis singgung dan lingkaran dalamnya
tergambar menyinggung keempat sisi.


Contoh 2 (pembanding): segi-4 A(0,0), B(5,0), C(6,3), D(0,4).


\>A=[0,0]; B=[5,0]; C=[6,3]; D=[0,4]; ...  
\>   distance(A,B)+distance(C,D), distance(B,C)+distance(D,A) // syarat Pitot


    11.0827625303
    7.16227766017

\>l1=angleBisector(D,A,B); l2=angleBisector(A,B,C); ...  
\>   l3=angleBisector(B,C,D); l4=angleBisector(C,D,A); ...  
\>   Ip=lineIntersection(l1,l2); ...  
\>   l3[1]\*Ip[1]+l3[2]\*Ip[2]-l3[3], l4[1]\*Ip[1]+l4[2]\*Ip[2]-l4[3]


    -6.2256673933
    11.8720681336

Penjelasan hasil: AB + CD = 11.0828 sedangkan BC + DA = 7.1623, tidak sama. Garis bagi
sudut C dan D tidak melalui titik potong garis bagi sudut A dan B (hasil substitusinya
jauh dari 0), sehingga keempat garis bagi sudut tidak konkuren. Jadi segi-4 ini bukan
segi-4 garis singgung dan tidak mempunyai lingkaran dalam, sesuai teorema Pitot.


## Latihan 4: Ellips jika diketahui kedua titik fokusnya

Ellips dengan fokus P dan Q adalah tempat kedudukan titik X dengan |XP| + |XQ| = s
konstan, dengan s &gt; |PQ|. Fungsi jml(x,y) menghitung jumlah jarak titik (x,y) ke kedua
fokus, kemudian kurva jml(x,y) = s digambar sebagai kurva tingkat. Sebagai contoh
P(1,-2), Q(5,2), dan s = 9.


\>function jml(x,y) := sqrt((x-P[1])^2+(y-P[2])^2)+sqrt((x-Q[1])^2+(y-Q[2])^2)

\>P=[1,-2]; Q=[5,2]; s=9; ...  
\>   setPlotRange(-3,9,-6,6); aspect(1); ...  
\>   plotPoint(P,"P"); plotPoint(Q,"Q"); plotPoint((P+Q)/2,"M"); ...  
\>   plot2d("jml(x,y)-s",level=0,add=1,contourcolor=red); ...  
\>   plotLine(lineThrough(P,Q),""):


![images/TugasAplikom6Zidane25030630038-163.png](images/TugasAplikom6Zidane25030630038-163.png)

\>cf=distance(P,Q)/2, a=s/2, b=sqrt(a^2-cf^2), cf/a, pi\*a\*b


    2.82842712475
    4.5
    3.5
    0.628539361055
    49.480084294

Penjelasan hasil: ellips merah berpusat di M = (3,0) dengan sumbu panjang sepanjang
garis PQ. Diperoleh c = 2.8284, a = 4.5, b = 3.5, eksentrisitas e = 0.6285, dan luas
pi a b = 49.4801.


## Latihan 5: Hiperbola jika diketahui kedua titik fokusnya

Hiperbola dengan fokus P dan Q adalah tempat kedudukan titik X dengan selisih mutlak
jarak ||XP| - |XQ|| = s konstan, dengan s &lt; |PQ|. Contoh: P(-4,1), Q(4,1), dan s = 6.
Pusat hiperbola M = (0,1), a = 3, c = 4, b = akar(c^2 - a^2) = akar(7), dan asimtotnya
melalui M dengan gradien pm b/a.


\>function selisih(x,y) := abs(sqrt((x-P[1])^2+(y-P[2])^2)-sqrt((x-Q[1])^2+(y-Q[2])^2))

\>P=[-4,1]; Q=[4,1]; s=6; ...  
\>   setPlotRange(-10,10,-8,10); aspect(1); ...  
\>   plotPoint(P,"P"); plotPoint(Q,"Q"); plotPoint((P+Q)/2,"M"); ...  
\>   plot2d("selisih(x,y)-s",level=0,add=1,contourcolor=green); ...  
\>   color(5); plotLine(lineThrough([0,1],[3,1+sqrt(7)]),""); ...  
\>   plotLine(lineThrough([0,1],[3,1-sqrt(7)]),""); color(1):


![images/TugasAplikom6Zidane25030630038-164.png](images/TugasAplikom6Zidane25030630038-164.png)

\>T=[6,1+sqrt(21)]; distance(T,P)-distance(T,Q) // = 6 = s


    6

\>cf=distance(P,Q)/2, a=s/2, b=sqrt(cf^2-a^2), cf/a


    4
    3
    2.64575131106
    1.33333333333

Penjelasan hasil: hiperbola hijau berpusat di (0,1) dengan dua cabang yang mendekati
dua garis asimtot hijau dengan gradien pm akar(7)/3 = pm 0.8819. Titik T(6, 1 +
akar(21)) berada pada hiperbola dengan |TP| = 11 dan |TQ| = 5 sehingga selisihnya 6.
Diperoleh c = 4, a = 3, b = 2.6458, dan eksentrisitas e = 4/3 = 1.3333. Persamaannya
x^2/9 - (y - 1)^2/7 = 1.


# Kesimpulan

Notebook ini memperlihatkan bahwa EMT, dengan fungsi-fungsi pada geometry.e dan
Maxima, dapat dipakai untuk menggambar objek-objek geometri dan menghitung
besaran-besarannya secara numerik maupun simbolik. Ringkasan hasil akhir dari Latihan
dan soal-soal yang dikerjakan adalah sebagai berikut.


## Rangkuman Konsep

* 
Fungsi geometry.e dimuat dengan load geometry; bidang koordinat diatur dengan
* setPlotRange; objek digambar dengan plotPoint, plotSegment, plotLine, plotCircle,
* serta plot2d(..., level=0, add=1) untuk kurva implisit.

* 
Garis disimpan sebagai [a,b,c] (ax + by = c). Fungsi lineThrough, perpendicular,
* parallel, angleBisector, middlePerpendicular, lineIntersection, dan projectToLine
* dipakai untuk konstruksi garis dan titik potong.

* 
Lingkaran dibuat dengan circleWithCenter dan circleThrough, dan diperiksa dengan
* getCircleCenter, getCircleRadius, getCircleEquation, serta lineCircleIntersections dan
* circleCircleIntersections.

* 
Ellips, parabola, dan hiperbola digambar sebagai himpunan titik yang memenuhi sifat
* jarak (jumlah jarak ke dua fokus konstan, selisih jarak konstan, atau jarak ke fokus
* sama dengan jarak ke garis arah).

* 
Perhitungan geometris dilakukan dengan distance, areaTriangle, computeAngle, rumus
* Heron, quadrance dan spread, serta fungsi pada spherical.e untuk geometri bumi.


## Hasil Akhir Latihan dan Soal

* 
Latihan Contoh 1 (segitiga A(1,0), B(0,1), C(2,2)): titik singgung lingkaran dalam
* T1 = (0.5, 0.5), T2 = (0.6325, 1.3162), T3 = (1.3162, 0.6325); segitiga kontak
* berbentuk segitiga sama kaki dengan sisi 0.8269, 0.9670, 0.8269 dan luas 0.3243; garis
* bagi sudut ketiga melalui pusat lingkaran dalam; jari-jari lingkaran dalam 0.5097 dan
* lingkaran luar 1.1785 dengan luas 0.8160 dan 4.3633; berlaku L = r s = abc/(4R) = 1.5
* dan OI^2 = R(R - 2r).

* 
Soal A.1: segi lima ABCDE memiliki keliling 17.5357 dan luas 21.

* 
Soal A.2: segi enam beraturan berjari-jari luar 3 memiliki sisi 3.

* 
Soal A.3: x^2/25 + y^2/16 = 1 adalah ellips, y = x^2/8 adalah parabola, dan x^2/9 -
* y^2/16 = 1 adalah hiperbola.

* 
Soal B.1: titik berat G = (8/3, 5/3) membagi garis berat dengan perbandingan 2 : 1.

* 
Soal B.2: H = (2, 1.6), O = (3, 1.7), R = 3.4482, dan H = 3G - 2O sehingga H, G, O
* segaris (garis Euler) dengan OG : GH = 1 : 2.

* 
Soal B.3: BD : DC = AB : AC = 1.1142 (teorema garis bagi sudut).

* 
Soal C.1: segitiga 3-4-5 memiliki O = (2, 1.5), R = 2.5, I = (1, 1), r = 1, dan
* OI^2 = R(R - 2r) = 1.25.

* 
Soal C.2: persamaan lingkaran melalui (0,0), (4,0), (0,3) adalah (x - 2)^2 + (y -
* 3/2)^2 = 25/4.

* 
Soal C.3: x^2 + y^2 - 6x + 4y - 12 = 0 berpusat di (3, -2) dengan jari-jari 5.

* 
Soal D.1: parabola dengan fokus (0,2) dan garis arah y = -2 adalah y = x^2/8.

* 
Soal D.2: parabola dengan fokus (2,1) dan garis arah x = -2 adalah (y - 1)^2 = 8x.

* 
Soal E.1: ellips dengan fokus (pm 3, 0) dan jumlah jarak 10 adalah x^2/25 + y^2/16
* = 1 dengan e = 0.6 dan luas 62.8319.

* 
Soal E.2: ellips dengan fokus (-2,1) dan (4,5) dan jumlah jarak 10 memiliki b =
* 3.4641, e = 0.7211, dan luas 54.414.

* 
Soal E.3: hiperbola dengan fokus (pm 5, 0) dan selisih jarak 6 adalah x^2/9 -
* y^2/16 = 1 dengan asimtot y = pm (4/3)x dan e = 5/3.

* 
Soal F.1: segitiga A(1,1), B(7,1), C(4,5) memiliki sisi 5, 5, 6, keliling 16, luas
* 12, R = 3.125, r = 1.5, dan sudut A = 53.1301 derajat.

* 
Soal F.2: jarak titik P(1,5) ke garis 3x + 4y = 12 adalah 2.2.

* 
Latihan Akhir 1: segi-n beraturan digambar dengan fungsi segiN; panjang sisi 2 r
* sin(pi/n) dan luas (n/2) r^2 sin(2pi/n).

* 
Latihan Akhir 2: parabola melalui A(-1,3), B(1,-1), C(3,3) adalah y = x^2 - 2x
* dengan puncak (1, -1).

* 
Latihan Akhir 3: layang-layang A(0,0), B(4,3), C(8,0), D(4,-1) adalah segi-4 garis
* singgung (AB + CD = BC + DA = 9.1231) dengan jari-jari lingkaran dalam 1.7538,
* sedangkan segi-4 A(0,0), B(5,0), C(6,3), D(0,4) bukan segi-4 garis singgung (11.0828
* tidak sama dengan 7.1623).

* 
Latihan Akhir 4: ellips dengan fokus (1,-2), (5,2), dan jumlah jarak 9 memiliki a =
* 4.5, b = 3.5, e = 0.6285, dan luas 49.4801.

* 
Latihan Akhir 5: hiperbola dengan fokus (-4,1), (4,1), dan selisih jarak 6 memiliki
* a = 3, b = 2.6458, e = 4/3, dan persamaan x^2/9 - (y - 1)^2/7 = 1.


