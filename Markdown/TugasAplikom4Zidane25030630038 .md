# Tugas Aplikom 4: Menggambar Plot 3D dengan EMT
* 
Nama: Zidane Maulia Rahman

* 
NIM: 25030630038

* 
Program Studi: Matematika E


Notebook ini membahas cara menggambar kurva dan grafik tiga dimensi (3D) dengan Euler Math Toolbox (EMT). Setiap
subtopik berisi uraian materi, perintah EMT, penjelasan hasil, dan contoh soal beserta penyelesaiannya.


Daftar subtopik:


* 
1. Grafik fungsi dua variabel dalam bentuk ekspresi langsung

* 
2. Grafik fungsi dua variabel yang rumusnya disimpan dalam variabel ekspresi

* 
3. Grafik fungsi dua variabel yang didefinisikan sebagai fungsi numerik

* 
4. Grafik fungsi dua variabel yang didefinisikan sebagai fungsi simbolik

* 
5. Menggambar data x, y, z pada ruang 3D

* 
6. Gambar 3D interaktif dan animasi grafik 3D

* 
7. Fungsi parametrik 3D

* 
8. Fungsi implisit 3D

* 
9. Titik pada ruang 3D

* 
10. Mengatur tampilan, warna, dan sudut pandang

* 
11. Kontur dan bidang kontur

* 
12. Grafik 3D dalam modus anaglif

* 
13. Diagram batang 3D

* 
14. Permukaan benda putar

* 
15. Grafik 3D dengan Povray


Petunjuk: jalankan perintah secara berurutan dari atas dengan menekan ENTER pada setiap baris bertanda "&gt;".


## Pengantar

Plot 3D diperlukan untuk memvisualisasikan fungsi dua variabel. Euler menggambar fungsi tersebut dengan
algoritma pengurutan sehingga bagian yang berada di belakang tersembunyi. Secara umum Euler memakai proyeksi
sentral. Secara bawaan, pandangan berasal dari kuadran x-y positif menuju titik asal. Sudut pandang dan
ketinggian pandang dapat diubah.


Euler dapat menggambar:


* 
permukaan dengan bayangan serta garis atau pita ketinggian,

* 
kumpulan titik,

* 
kurva parametrik,

* 
permukaan implisit.


Teori dasar: grafik fungsi dua variabel f dengan daerah asal D adalah himpunan titik dalam ruang berikut.


Grafik tersebut umumnya berupa permukaan. Perpotongan permukaan dengan bidang tegak x = k atau y = k disebut
jejak (trace), sedangkan perpotongan dengan bidang datar z = k menghasilkan kurva ketinggian.


# 1. Grafik Fungsi Dua Variabel dalam Bentuk Ekspresi Langsung

Perintah utamanya adalah plot3d. Cara termudah ialah menuliskan ekspresi dalam x dan y langsung sebagai string.
Parameter a,b menyatakan rentang x, c,d rentang y, dan r menyatakan persegi simetris di sekitar (0,0).


\>aspect(1.5); plot3d("x^2+sin(y)",-5,5,0,6\*pi):


![images/TugasAplikom4Zidane25030630038%20(4)-001.png](images/TugasAplikom4Zidane25030630038%20(4)-001.png)

Penjelasan hasil: terbentuk permukaan seperti talang bergelombang. Suku x^2 membentuk penampang parabola,
sedangkan sin(y) membuat dasar talang naik turun sebanyak tiga periode pada interval 0 sampai 6 pi.


\>plot3d("x^2+x\*sin(y)",-5,5,0,6\*pi):


![images/TugasAplikom4Zidane25030630038%20(4)-002.png](images/TugasAplikom4Zidane25030630038%20(4)-002.png)

Penjelasan hasil: suku x sin(y) membuat dinding kiri dan kanan bergelombang secara berlawanan, sedangkan dasar
di x=0 tetap lurus.


## Modifikasi: Talang Melengkung Mendatar

Petunjuk pada notebook asli meminta talang bergelombang dimodifikasi agar melingkar, mendatar maupun turun
seperti papan peluncur kolam renang. Idenya: sumbu talang yang semula garis lurus diganti dengan lingkaran
berjari-jari R. Variabel u menyatakan posisi melintang talang dan v menyatakan sudut sepanjang lintasan.


\>u=linspace(-2,2,30); v=linspace(0,3\*pi/2,150)';

\>R=6; X=(R+u)\*cos(v); Y=(R+u)\*sin(v); Z=u^2/4+u\*sin(6\*v)/5;

\>plot3d(X,Y,Z,\>hue,color=orange,<frame,zoom=3.5,height=35\*pi/180):


![images/TugasAplikom4Zidane25030630038%20(4)-003.png](images/TugasAplikom4Zidane25030630038%20(4)-003.png)

Penjelasan hasil: talang membentuk busur tiga perempat lingkaran pada bidang mendatar dan dindingnya tetap
bergelombang.


## Modifikasi: Papan Peluncur Spiral Turun

Agar talang turun, tambahkan suku yang berkurang secara linear terhadap v. Konstanta h menentukan laju
penurunan.


\>v=linspace(0,4\*pi,300)'; h=0.8;

\>X=(R+u)\*cos(v); Y=(R+u)\*sin(v); Z=u^2/4+u\*sin(6\*v)/5-h\*v;

\>plot3d(X,Y,Z,\>hue,color=cyan,<frame,zoom=3.5,height=25\*pi/180):


![images/TugasAplikom4Zidane25030630038%20(4)-004.png](images/TugasAplikom4Zidane25030630038%20(4)-004.png)

Penjelasan hasil: terbentuk spiral dua putaran yang menurun. Penurunan tiap putaran sebesar 2 pi h, sekitar 5,03
satuan, sehingga lintasan atas dan bawah tidak saling menembus.


## Fungsi Dua Variabel dan Pengaturan Grid

Grafik fungsi dapat dibuat dari ekspresi dalam x dan y, nama fungsi dua variabel, atau matriks data. Bawaannya
berupa jaring terisi dengan warna berbeda pada kedua sisi. Permukaan dibentuk dari 40x40 persegi panjang dengan
10 garis grid.


* 
n=40 atau n=[40,40]: banyaknya subinterval pada tiap arah

* 
grid=10 atau grid=[10,10]: banyaknya garis grid pada tiap arah


\>plot3d("x^2+y^2"):


![images/TugasAplikom4Zidane25030630038%20(4)-005.png](images/TugasAplikom4Zidane25030630038%20(4)-005.png)

Penjelasan hasil: tampak paraboloid yang terbuka ke atas dengan titik minimum di (0,0,0).


\>plot3d("x^2+y^2",r=2,n=80,grid=20):


![images/TugasAplikom4Zidane25030630038%20(4)-006.png](images/TugasAplikom4Zidane25030630038%20(4)-006.png)

Penjelasan hasil: dengan n=80 permukaan lebih halus dan dengan grid=20 garis jaring lebih rapat.


## Contoh Soal 1 (Trigonometri)

Soal: gambarlah permukaan berikut, lalu tentukan nilai maksimum dan periodenya.


Penyelesaian: karena nilai sinus dan kosinus berada pada [-1,1], nilai maksimum z adalah 1 dan minimumnya -1.
Periodenya 2 pi pada arah x maupun y.


\>plot3d("sin(x)\*cos(y)",r=2\*pi,n=80,\>spectral,fscale=1,zoom=3):


![images/TugasAplikom4Zidane25030630038%20(4)-007.png](images/TugasAplikom4Zidane25030630038%20(4)-007.png)

Penjelasan hasil: permukaan tampak seperti susunan bukit dan lembah yang berselang-seling secara teratur, sesuai
sifat periodik fungsi trigonometri.


# 2. Grafik Fungsi Dua Variabel yang Rumusnya Disimpan dalam Variabel Ekspresi

Rumus dapat disimpan sebagai string dalam variabel. Cara ini memudahkan pemakaian ulang rumus yang sama untuk
berbagai tampilan. Variabel ekspresi dikirim ke plot3d tanpa tanda kutip.


\>ekspr1="x^2-y^2";

\>plot3d(ekspr1,r=2):


![images/TugasAplikom4Zidane25030630038%20(4)-008.png](images/TugasAplikom4Zidane25030630038%20(4)-008.png)

Penjelasan hasil: terbentuk paraboloid hiperbolik atau permukaan pelana. Pada arah x permukaan naik, pada arah y
permukaan turun.


\>plot3d(ekspr1,r=2,\>spectral,\>contour,angle=30\*pi/180):


![images/TugasAplikom4Zidane25030630038%20(4)-009.png](images/TugasAplikom4Zidane25030630038%20(4)-009.png)

Penjelasan hasil: rumus yang sama ditampilkan dengan warna spektral dan garis kontur berbentuk hiperbola.


\>ekspr2="exp(-(x^2+y^2)/5)";

\>plot3d(ekspr2,r=10,n=80,fscale=4,scale=1.2,frame=3):


![images/TugasAplikom4Zidane25030630038%20(4)-010.png](images/TugasAplikom4Zidane25030630038%20(4)-010.png)

Penjelasan hasil: tampak satu puncak berbentuk lonceng di titik asal yang cepat mendekati nol ketika menjauh.


## Contoh Soal 2 (Kalkulus: Titik Kritis)

Soal: tentukan dan klasifikasikan titik kritis fungsi berikut, lalu gambarkan.


Penyelesaian: turunan parsialnya adalah


sehingga titik kritisnya (1,0) dan (-1,0). Determinan Hesse adalah D = 12x. Di (1,0), D positif dan turunan
kedua terhadap x positif, jadi terjadi minimum lokal dengan nilai -2. Di (-1,0), D negatif, jadi terjadi titik
pelana dengan nilai fungsi 2.


\>ekspr3="x^3-3\*x+y^2";

\>plot3d(ekspr3,a=-2,b=2,c=-2,d=2,\>spectral,\>contour,n=80,angle=30\*pi/180):


![images/TugasAplikom4Zidane25030630038%20(4)-011.png](images/TugasAplikom4Zidane25030630038%20(4)-011.png)

Penjelasan hasil: di sekitar x=1 tampak cekungan (minimum lokal), sedangkan di sekitar x=-1 permukaan berbentuk
pelana.


# 3. Grafik Fungsi Dua Variabel yang Didefinisikan sebagai Fungsi Numerik

Fungsi numerik didefinisikan dengan tanda := dan dapat digambar dengan menuliskan namanya sebagai string.


\>function fn(x,y) := x\*exp(-x^2-y^2)

\>fn(1,0)


    0.367879441171

Penjelasan hasil: nilai fungsi di (1,0) adalah e^(-1), sekitar 0,3679.


\>plot3d("fn",r=2,n=60,\>hue,color=green):


![images/TugasAplikom4Zidane25030630038%20(4)-012.png](images/TugasAplikom4Zidane25030630038%20(4)-012.png)

Penjelasan hasil: terdapat satu puncak pada x positif dan satu lembah pada x negatif.


Fungsi juga dapat memiliki parameter tambahan. Nilai parameter dapat ditulis langsung pada pemanggilan fungsi di
dalam ekspresi, misalnya k = 2.


\>function gk(x,y,k) := sin(k\*sqrt(x^2+y^2))

\>plot3d("gk(x,y,2)",r=pi,n=80,\>hue):


![images/TugasAplikom4Zidane25030630038%20(4)-013.png](images/TugasAplikom4Zidane25030630038%20(4)-013.png)

Penjelasan hasil: tampak gelombang melingkar. Semakin besar k, semakin rapat gelombangnya.


Fungsi satu variabel dapat dipakai untuk membentuk permukaan simetris putar, misalnya dengan plot polar.
Parameter polar=true menggambar permukaan pada daerah lingkaran, sedangkan fungsinya tetap ditulis dalam x dan
y.


\>plot3d("1/(x^2+y^2+1)",r=5,\>polar,fscale=2,\>hue,n=100,zoom=4,\>contour,color=blue):


![images/TugasAplikom4Zidane25030630038%20(4)-014.png](images/TugasAplikom4Zidane25030630038%20(4)-014.png)

Penjelasan hasil: terbentuk puncak simetris di atas daerah lingkaran berjari-jari 5.


\>function fr1(r) := exp(-r/2)\*cos(r); ...  
\>   plot3d("fr1(x^2+y^2)",\>polar,scale=[1,1,0.4],r=pi,frame=3,zoom=4):


![images/TugasAplikom4Zidane25030630038%20(4)-015.png](images/TugasAplikom4Zidane25030630038%20(4)-015.png)

Penjelasan hasil: terbentuk gelombang melingkar teredam, tinggi di pusat dan mengecil ke arah tepi.


# 4. Grafik Fungsi Dua Variabel yang Didefinisikan sebagai Fungsi Simbolik

Fungsi simbolik didefinisikan dengan tanda &amp;= sehingga dikenal oleh Maxima. Fungsi ini dapat diturunkan atau
diintegralkan secara simbolik, lalu digambar.


\>function Fs(x,y) &= x^2\*y-y^3/3; $Fs(x,y)


$$x^2\,y-\frac{y^3}{3}$$\>plot3d("Fs(x,y)",r=2,\>spectral,\>contour):


![images/TugasAplikom4Zidane25030630038%20(4)-017.png](images/TugasAplikom4Zidane25030630038%20(4)-017.png)

Penjelasan hasil: terbentuk permukaan pelana monyet (monkey saddle) dengan tiga arah naik dan tiga arah turun.


\>function Fsx(x,y) &= diff(Fs(x,y),x); $Fsx(x,y)


$$2\,x\,y$$\>plot3d("Fsx(x,y)",r=2,\>hue,color=orange):


![images/TugasAplikom4Zidane25030630038%20(4)-019.png](images/TugasAplikom4Zidane25030630038%20(4)-019.png)

Penjelasan hasil: grafik turunan parsial terhadap x, yaitu 2xy, berbentuk pelana. Nilai nol terjadi pada sumbu x
dan sumbu y.


## Contoh Soal 3 (Kalkulus: Volume dengan Integral Lipat Dua)

Soal: hitung volume benda di bawah permukaan berikut pada daerah persegi satuan, lalu gambarkan permukaannya.


Penyelesaian: integral dalam menghasilkan 11/3 - y^2. Integral luar menghasilkan V = 11/3 - 1/3 = 10/3.


\>function Fv(x,y) &= 4-x^2-y^2;

\>&integrate(integrate(Fv(x,y),x,0,1),y,0,1)


    
                                      10
                                      --
                                      3
    

\>plot3d("Fv(x,y)",a=0,b=1,c=0,d=1,\>hue,color=yellow,angle=30\*pi/180):


![images/TugasAplikom4Zidane25030630038%20(4)-020.png](images/TugasAplikom4Zidane25030630038%20(4)-020.png)

Penjelasan hasil: Maxima memberikan 10/3. Grafik menunjukkan atap melengkung yang tertinggi di (0,0) dengan z=4
dan terendah di (1,1) dengan z=2.


Pemeriksaan numerik dengan metode titik tengah:


\>n=200; h=1/n; xm=((1:n)-0.5)\*h; ym=xm';

\>sum(sum(4-xm^2-ym^2)')\*h^2


    3.3333375

Penjelasan hasil: nilai numeriknya mendekati 3,3333 sehingga cocok dengan hasil simbolik.


# 5. Menggambar Data x, y, z pada Ruang 3D

Seperti plot2d, plot3d dapat menerima data. Untuk objek 3D diperlukan matriks nilai x, y, dan z. Dalam bahasa
matriks EMT, vektor baris untuk x dan vektor kolom untuk y menghasilkan matriks nilai pada titik-titik grid.


\>t=-1:0.1:1; s=(-1:0.1:1)'; plot3d(t,s,t\*s,grid=10):


![images/TugasAplikom4Zidane25030630038%20(4)-021.png](images/TugasAplikom4Zidane25030630038%20(4)-021.png)

Penjelasan hasil: data z = ts membentuk permukaan pelana.


\>plot3d(t\*s,t,s,angle=180\*pi/180,grid=10):


![images/TugasAplikom4Zidane25030630038%20(4)-022.png](images/TugasAplikom4Zidane25030630038%20(4)-022.png)

Penjelasan hasil: permukaan yang sama diputar peran sumbunya sehingga menjadi grafik x = yz.


Contoh data hasil pengukuran: suhu (derajat Celsius) pada 5x5 titik sebuah pelat.


\>xd=0:4; yd=(0:4)';

\>Td=[25,27,30,27,25;27,32,38,32,27;30,38,50,38,30;27,32,38,32,27;25,27,30,27,25];

\>plot3d(xd,yd,Td,\>zscale,\>hue,color=red,angle=30\*pi/180):


![images/TugasAplikom4Zidane25030630038%20(4)-023.png](images/TugasAplikom4Zidane25030630038%20(4)-023.png)

Penjelasan hasil: suhu tertinggi 50 derajat berada di pusat pelat (2,2) dan menurun secara simetris ke tepi.


Matriks data besar dapat diskalakan dengan &gt;zscale, ditambah faktor skala masing-masing sumbu.


\>i=1:20; j=i'; ...  
\>   plot3d(i\*j^2+100\*normal(20,20),\>zscale,scale=[1,1,1.5],angle=-40\*pi/180,zoom=1.8):


![images/TugasAplikom4Zidane25030630038%20(4)-024.png](images/TugasAplikom4Zidane25030630038%20(4)-024.png)

Penjelasan hasil: tampak permukaan data yang naik tajam mengikuti i j^2 dengan gangguan acak. Hasilnya berbeda
setiap dijalankan.


Permukaan data juga dapat dipisahkan menjadi beberapa bagian dengan parameter disconnect.


\>x=-1:0.1:1; y=x'; z=x+y; ...  
\>   plot3d(x,y,z,disconnect=2:2:20):


![images/TugasAplikom4Zidane25030630038%20(4)-025.png](images/TugasAplikom4Zidane25030630038%20(4)-025.png)

Penjelasan hasil: bidang z = x + y terpotong menjadi pita-pita terpisah.


# 6. Gambar 3D Interaktif dan Animasi Grafik 3D

## Plot Interaktif

Dengan parameter &gt;user pengguna dapat berinteraksi dengan gambar memakai tombol berikut.


* 
panah kiri, kanan, atas, bawah: memutar sudut pandang

* 
+ dan -: memperbesar atau memperkecil

* 
a: menghasilkan anaglif

* 
l: mengaktifkan pemutaran sumber cahaya

* 
spasi: kembali ke tampilan awal

* 
return: mengakhiri interaksi


\>plot3d("exp(-x^2+y^2)",\>user, ...  
\>     title="Putar dengan tombol panah (tekan return untuk selesai)"):


![images/TugasAplikom4Zidane25030630038%20(4)-026.png](images/TugasAplikom4Zidane25030630038%20(4)-026.png)

Penjelasan hasil: permukaan dapat diputar langsung. Fungsi turun cepat pada arah x dan naik cepat pada arah y.


\>plot3d("exp(-(x^2+y^2)/5)",r=10,n=80,fscale=4,scale=1.2,frame=3,\>user):


![images/TugasAplikom4Zidane25030630038%20(4)-027.png](images/TugasAplikom4Zidane25030630038%20(4)-027.png)

Penjelasan hasil: puncak berbentuk lonceng dapat diamati dari berbagai arah.


## Animasi Rotasi

Euler dapat menghitung beberapa bingkai lebih dahulu. Fungsi rotate mengubah sudut pandang, menggambar ulang
plot, lalu memutar animasinya. Tekan sembarang tombol untuk menghentikan.


\>function testplot () := plot3d("x^2+y^3"); ...  
\>   rotate("testplot"); testplot():


![images/TugasAplikom4Zidane25030630038%20(4)-028.png](images/TugasAplikom4Zidane25030630038%20(4)-028.png)

Penjelasan hasil: permukaan berputar sehingga bentuknya terlihat dari semua sisi.


## Animasi Gelombang Buatan Sendiri

Animasi juga dapat dibuat dengan perulangan. Pada setiap langkah fase gelombang digeser.


\>function animgelombang () ...


      x=-3:0.15:3; y=x';
      for k=1:40;
        p=2*pi*k/20;
        plot3d(x,y,cos(2*sqrt(x^2+y^2)-p)/2,>hue,color=blue);
        wait(0.05);
      end;
    endfunction
</pre>
\>animgelombang():


![images/TugasAplikom4Zidane25030630038%20(4)-029.png](images/TugasAplikom4Zidane25030630038%20(4)-029.png)

Penjelasan hasil: gelombang tampak merambat keluar dari pusat, seperti riak air. Dua periode animasi
ditampilkan.


# 7. Fungsi Parametrik 3D

Kurva ruang dinyatakan dengan satu parameter, sedangkan permukaan parametrik memakai dua parameter.


## Kurva Parametrik

Untuk kurva, titik-titiknya dihitung lebih dahulu lalu digambar dengan parameter &gt;wire.


\>t=linspace(0,8pi,500); ...  
\>   plot3d(sin(t),cos(t),t/10,\>wire,zoom=3):


![images/TugasAplikom4Zidane25030630038%20(4)-030.png](images/TugasAplikom4Zidane25030630038%20(4)-030.png)

Penjelasan hasil: terbentuk heliks sebanyak empat putaran.


\>t=linspace(0,4pi,1000); plot3d(cos(t),sin(t),t/2pi,\>wire, ...  
\>   linewidth=3,wirecolor=blue):


![images/TugasAplikom4Zidane25030630038%20(4)-031.png](images/TugasAplikom4Zidane25030630038%20(4)-031.png)

Penjelasan hasil: heliks dua putaran digambar tebal berwarna biru.


\>X=cumsum(normal(3,100)); ...  
\>   plot3d(X[1],X[2],X[3],\>wire):


![images/TugasAplikom4Zidane25030630038%20(4)-032.png](images/TugasAplikom4Zidane25030630038%20(4)-032.png)

Penjelasan hasil: tampak lintasan acak (random walk) dalam ruang.


## Permukaan Parametrik: Bola

\>t=linspace(0,2pi,180); s=linspace(-pi/2,pi/2,90)'; ...  
\>   x=cos(s)\*cos(t); y=cos(s)\*sin(t); z=sin(s); ...  
\>   plot3d(x,y,z,\>hue,color=blue,<frame,grid=[10,20], ...  
\>   values=s,contourcolor=red,level=[90-24;90-22]\*pi/180, ...  
\>   scale=1.4,height=50\*pi/180):


![images/TugasAplikom4Zidane25030630038%20(4)-033.png](images/TugasAplikom4Zidane25030630038%20(4)-033.png)

Penjelasan hasil: terbentuk bola satuan dengan pita merah yang menandai daerah dekat kutub.


## Bola Terdistorsi

Jari-jari bola dikalikan faktor berikut.


\>t=linspace(0,2pi,320); s=linspace(-pi/2,pi/2,160)'; ...  
\>   d=1+0.2\*(cos(4\*t)+cos(8\*s)); ...  
\>   plot3d(cos(t)\*cos(s)\*d,sin(t)\*cos(s)\*d,sin(s)\*d,hue=1, ...  
\>     light=[1,0,1],frame=0,zoom=5):


![images/TugasAplikom4Zidane25030630038%20(4)-034.png](images/TugasAplikom4Zidane25030630038%20(4)-034.png)

Penjelasan hasil: bola menjadi bergelombang dengan tonjolan teratur.


## Pita Mobius

\>u=linspace(-1,1,10); v=linspace(0,2\*pi,50)'; ...  
\>   X=(3+u\*cos(v/2))\*cos(v); Y=(3+u\*cos(v/2))\*sin(v); Z=u\*sin(v/2); ...  
\>   plot3d(X,Y,Z,\>hue,<frame,scale=2.3):


![images/TugasAplikom4Zidane25030630038%20(4)-035.png](images/TugasAplikom4Zidane25030630038%20(4)-035.png)

Penjelasan hasil: terbentuk pita Mobius, yaitu permukaan yang hanya memiliki satu sisi karena dipuntir setengah
putaran.


## Tiga Fungsi Sekaligus

\>plot3d("x","x^2+y^2","y",r=2,zoom=3.5,frame=3):


![images/TugasAplikom4Zidane25030630038%20(4)-036.png](images/TugasAplikom4Zidane25030630038%20(4)-036.png)

Penjelasan hasil: tiga ekspresi dipakai sebagai koordinat x, y, z sehingga paraboloid membuka ke arah sumbu y.


## Contoh Soal 4 (Geometri: Torus)

Soal: gambarlah torus dengan R=3 dan r=1, kemudian hitung luas permukaannya.


Penyelesaian: luas permukaan torus adalah


\>t=linspace(0,2pi,100); s=linspace(0,2pi,50)';

\>plot3d((3+cos(s))\*cos(t),(3+cos(s))\*sin(t),sin(s),\>hue,color=green,<frame,zoom=3.5,height=35\*pi/180):


![images/TugasAplikom4Zidane25030630038%20(4)-037.png](images/TugasAplikom4Zidane25030630038%20(4)-037.png)

\>4\*pi^2\*3\*1


    118.435252813

Penjelasan hasil: tampak bentuk seperti donat, dan luas permukaannya sekitar 118,44 satuan luas.


# 8. Fungsi Implisit 3D

Permukaan implisit adalah himpunan titik yang memenuhi persamaan berikut.


EMT menggambarnya melalui irisan-irisan yang sejajar bidang koordinat.


* 
implicit=1: irisan sejajar bidang y-z

* 
implicit=2: irisan sejajar bidang x-z

* 
implicit=4: irisan sejajar bidang x-y


Nilai-nilai tersebut dapat dijumlahkan.


\>plot3d("x^2+y^3+z\*y-1",r=5,implicit=3):


![images/TugasAplikom4Zidane25030630038%20(4)-038.png](images/TugasAplikom4Zidane25030630038%20(4)-038.png)

Penjelasan hasil: permukaan M tampak melalui irisan pada dua arah.


Contoh berikut adalah hasil kali tiga permukaan. Pada notebook asli perintah ini menimbulkan galat karena
konstanta diberi nama c dan d, yang juga merupakan nama parameter rentang pada plot3d. Perbaikannya, nilai
konstanta 1 ditulis langsung.


\>plot3d("((x^2+y^2-1)^2+(z^2-1)^2)\*((y^2+z^2-1)^2+(x^2-1)^2)\*((z^2+x^2-1)^2+(y^2-1)^2)-1",r=2,<frame,\>implicit):


![images/TugasAplikom4Zidane25030630038%20(4)-039.png](images/TugasAplikom4Zidane25030630038%20(4)-039.png)

Penjelasan hasil: terbentuk permukaan rumit yang simetris terhadap ketiga sumbu.


\>plot3d("x^2+y^2+4\*x\*z+z^3",\>implicit,r=2,zoom=2.5):


![images/TugasAplikom4Zidane25030630038%20(4)-040.png](images/TugasAplikom4Zidane25030630038%20(4)-040.png)

Penjelasan hasil: tampak permukaan implisit berderajat tiga.


## Contoh Soal 5 (Geometri Analitik: Hiperboloida)

Soal: gambarlah hiperboloida satu daun berikut.


Penyelesaian: irisan pada z = k berupa lingkaran berjari-jari akar dari 1 + k^2. Jari-jari terkecil adalah 1
pada z = 0.


\>plot3d("x^2+y^2-z^2-1",r=3,implicit=3,zoom=3):


![images/TugasAplikom4Zidane25030630038%20(4)-041.png](images/TugasAplikom4Zidane25030630038%20(4)-041.png)

Penjelasan hasil: permukaan menyempit di tengah dan melebar ke atas serta ke bawah.


## Contoh Soal 6 (Aljabar Linear: Tiga Bidang)

Soal: tentukan titik potong tiga bidang berikut.


Penyelesaian: sistem diselesaikan sebagai persamaan matriks.


\>A3=[1,1,1;2,-1,1;1,2,-1]; b3=[6;3;2];

\>A3\\b3


                1 
                2 
                3 

\>plot3d("(x+y+z-6)\*(2\*x-y+z-3)\*(x+2\*y-z-2)",r=4,implicit=3,angle=30\*pi/180):


![images/TugasAplikom4Zidane25030630038%20(4)-042.png](images/TugasAplikom4Zidane25030630038%20(4)-042.png)

Penjelasan hasil: solusinya x=1, y=2, z=3. Ketiga bidang pada gambar berpotongan di satu titik tersebut,
sehingga sistem mempunyai solusi tunggal.


# 9. Titik pada Ruang 3D

Untuk menggambar titik diperlukan tiga vektor koordinat. Gaya titik sama seperti pada plot2d dengan points=true.


\>n=500;  ...  
\>   plot3d(normal(1,n),normal(1,n),normal(1,n),points=true,style="."):


![images/TugasAplikom4Zidane25030630038%20(4)-043.png](images/TugasAplikom4Zidane25030630038%20(4)-043.png)

Penjelasan hasil: tampak awan titik berdistribusi normal yang memusat di sekitar titik asal.


\>t=linspace(0,4pi,60); ...  
\>   plot3d(cos(t),sin(t),t/(4pi),\>points,style="o",color=red,zoom=3):


![images/TugasAplikom4Zidane25030630038%20(4)-044.png](images/TugasAplikom4Zidane25030630038%20(4)-044.png)

Penjelasan hasil: titik-titik tersusun mengikuti lintasan heliks.


## Contoh Soal 7 (Vektor: Jarak Dua Titik)

Soal: hitung jarak titik P(1,2,3) dan Q(4,6,15), lalu gambarkan ruas garisnya.


\>P=[1,2,3]; Q=[4,6,15];

\>norm(Q-P)


    13

\>w=linspace(0,1,25); G=P'+(Q-P)'\*w;

\>plot3d(G[1],G[2],G[3],\>points,style="o",color=blue):


![images/TugasAplikom4Zidane25030630038%20(4)-045.png](images/TugasAplikom4Zidane25030630038%20(4)-045.png)

Penjelasan hasil: jaraknya 13 satuan. Titik-titik pada gambar membentuk ruas garis dari P ke Q.


# 10. Mengatur Tampilan, Warna, dan Sudut Pandang

## Skala dan Bingkai

* 
fscale: menskalakan nilai fungsi

* 
scale: bilangan atau vektor untuk menskalakan arah x dan y

* 
frame: jenis bingkai (bawaan 1)


## Sudut Pandang

* 
distance: jarak pandang ke gambar

* 
zoom: nilai pembesaran

* 
angle: sudut terhadap sumbu y negatif dalam radian

* 
height: ketinggian pandang dalam radian


Nilai bawaan dapat dilihat dengan fungsi view().


\>view


    [5,  2.6,  2,  0.4]

Penjelasan hasil: ditampilkan nilai distance, zoom, angle, dan height.


Jarak yang lebih dekat memerlukan zoom yang lebih kecil, efeknya mirip lensa sudut lebar. Pada contoh berikut
gambar dilihat dari arah samping dengan ketinggian nol.


\>plot3d("x^2+y",distance=3,zoom=1,angle=pi/2,height=0):


![images/TugasAplikom4Zidane25030630038%20(4)-046.png](images/TugasAplikom4Zidane25030630038%20(4)-046.png)

Penjelasan hasil: permukaan terlihat dari samping sehingga label salah satu sumbu tersembunyi.


Pandangan selalu tertuju ke pusat kubus plot. Pusat dapat dipindahkan dengan parameter center.


\>plot3d("x^4+y^2",a=0,b=1,c=-1,d=1,angle=-20\*pi/180,height=20\*pi/180, ...  
\>     center=[0.4,0,0],zoom=5):


![images/TugasAplikom4Zidane25030630038%20(4)-047.png](images/TugasAplikom4Zidane25030630038%20(4)-047.png)

Penjelasan hasil: gambar diperbesar dan pusat pandang bergeser ke arah x positif.


Plot diskalakan agar muat dalam kubus satuan. Jika dimatikan dengan &lt;scale, jarak, zoom, dan pusat harus diatur
sendiri.


\>plot3d("5\*exp(-x^2-y^2)",r=2,<fscale,<scale,distance=13,height=50\*pi/180, ...  
\>     center=[0,0,-2],frame=3):


![images/TugasAplikom4Zidane25030630038%20(4)-048.png](images/TugasAplikom4Zidane25030630038%20(4)-048.png)

Penjelasan hasil: tinggi puncak 5 ditampilkan dengan perbandingan asli.


## Warna, Cahaya, dan Transparansi

* 
&gt;hue: bayangan cahaya sebagai pengganti jaring

* 
&gt;spectral atau spectral=1 sampai 9: skema warna spektral

* 
color: warna atau skema warna

* 
light: arah sumber cahaya

* 
amb: cahaya sekitar antara 0 dan 1


\>figure(3,3); ...  
\>   for i=1:9;  ...  
\>     figure(i); plot3d("x^2+y^2",spectral=i,\>contour,\>cp,<frame,zoom=4);  ...  
\>   end; ...  
\>   figure(0):


![images/TugasAplikom4Zidane25030630038%20(4)-049.png](images/TugasAplikom4Zidane25030630038%20(4)-049.png)

Penjelasan hasil: sembilan skema warna spektral ditampilkan berdampingan untuk dibandingkan.


\>plot3d("-x^2-y^2",hue=true,light=[0,1,1],amb=0,user=true, ...  
\>     title="Tekan l dan tombol panah (return untuk selesai)"):


![images/TugasAplikom4Zidane25030630038%20(4)-050.png](images/TugasAplikom4Zidane25030630038%20(4)-050.png)

Penjelasan hasil: arah cahaya dapat diubah sehingga bagian terang dan gelap berpindah. EMT tidak menghitung
bayangan jatuh, untuk itu diperlukan Povray.


\>plot3d("-x^2-y^2",color=rgb(0.2,0.2,0),hue=true,frame=false, ...  
\>     zoom=3,contourcolor=red,level=-2:0.1:1,dl=0.01):


![images/TugasAplikom4Zidane25030630038%20(4)-051.png](images/TugasAplikom4Zidane25030630038%20(4)-051.png)

Penjelasan hasil: permukaan berwarna gelap dengan garis ketinggian merah.


\>plot3d("x^2/(x^2+y^2+1)",color=0,hue=true,grid=10):


![images/TugasAplikom4Zidane25030630038%20(4)-052.png](images/TugasAplikom4Zidane25030630038%20(4)-052.png)

Penjelasan hasil: warna 0 memberikan efek pelangi.


\>plot3d("x^2+y^2",\>transparent,grid=10,wirecolor=red):


![images/TugasAplikom4Zidane25030630038%20(4)-053.png](images/TugasAplikom4Zidane25030630038%20(4)-053.png)

Penjelasan hasil: permukaan transparan sehingga jaring merah di bagian belakang tetap terlihat.


# 11. Kontur dan Bidang Kontur Permukaan 3D

Kurva ketinggian (kontur) dari f pada tingkat k adalah himpunan berikut.


Kontur yang rapat menandakan permukaan yang curam. Vektor gradien selalu tegak lurus terhadap kurva ketinggian.


* 
&gt;contour: menggambar garis kontur otomatis

* 
level: vektor nilai ketinggian

* 
&gt;cp: menampilkan bidang kontur di bawah permukaan

* 
cpcolor dan cpdelta: warna dan jarak bidang kontur


\>plot3d("exp(-x^2-y^2)",r=2,n=100,level="thin", ...  
\>    \>contour,\>spectral,fscale=1,scale=1.1,angle=45\*pi/180,height=20\*pi/180):


![images/TugasAplikom4Zidane25030630038%20(4)-054.png](images/TugasAplikom4Zidane25030630038%20(4)-054.png)

Penjelasan hasil: kontur berupa lingkaran sepusat pada puncak berbentuk lonceng.


\>plot3d("exp(x\*y)",angle=100\*pi/180,\>contour,color=green):


![images/TugasAplikom4Zidane25030630038%20(4)-055.png](images/TugasAplikom4Zidane25030630038%20(4)-055.png)

Penjelasan hasil: garis kontur berbentuk hiperbola karena xy konstan.


\>plot3d("x^2+y^2",\>spectral,\>contour,n=100):


![images/TugasAplikom4Zidane25030630038%20(4)-056.png](images/TugasAplikom4Zidane25030630038%20(4)-056.png)

Penjelasan hasil: kontur berupa lingkaran, ditampilkan halus karena n=100.


\>plot3d("x^2-y^2",0,5,0,5,level=-1:0.1:1,color=redgreen):


![images/TugasAplikom4Zidane25030630038%20(4)-057.png](images/TugasAplikom4Zidane25030630038%20(4)-057.png)

Penjelasan hasil: hanya ketinggian antara -1 dan 1 yang diberi garis tipis.


\>plot3d("x^2+y^3",level=[-0.1,0.9;0,1], ...  
\>     \>spectral,angle=30\*pi/180,grid=10,contourcolor=gray):


![images/TugasAplikom4Zidane25030630038%20(4)-058.png](images/TugasAplikom4Zidane25030630038%20(4)-058.png)

Penjelasan hasil: level berbentuk matriks menghasilkan dua pita ketinggian, dengan batas tiap pita dibaca per
kolom.


Contoh berikut menggambar himpunan penyelesaian persamaan berikut.


\>plot3d("x^y-y^x",level=0,a=0,b=6,c=0,d=6,contourcolor=red,n=100):


![images/TugasAplikom4Zidane25030630038%20(4)-059.png](images/TugasAplikom4Zidane25030630038%20(4)-059.png)

Penjelasan hasil: garis merah terdiri atas garis y = x dan sebuah kurva lain yang melalui titik (2,4) dan (4,2).


\>plot3d("x^2+y^4",\>cp,cpcolor=green,cpdelta=0.2):


![images/TugasAplikom4Zidane25030630038%20(4)-060.png](images/TugasAplikom4Zidane25030630038%20(4)-060.png)

Penjelasan hasil: bidang kontur hijau muncul di bawah permukaan.


\>figure(2,2); ...  
\>   expr="y^3-x^2"; ...  
\>   figure(1);  ...  
\>     plot3d(expr,<frame,\>cp,cpcolor=spectral); ...  
\>   figure(2);  ...  
\>     plot3d(expr,<frame,\>spectral,grid=10,cp=2); ...  
\>   figure(3);  ...  
\>     plot3d(expr,<frame,\>contour,color=gray,nc=5,cp=3,cpcolor=greenred); ...  
\>   figure(4);  ...  
\>     plot3d(expr,<frame,\>hue,grid=10,\>transparent,\>cp,cpcolor=gray); ...  
\>   figure(0):


![images/TugasAplikom4Zidane25030630038%20(4)-061.png](images/TugasAplikom4Zidane25030630038%20(4)-061.png)

Penjelasan hasil: satu fungsi ditampilkan dengan empat gaya kontur yang berbeda.


## Menggambar Bidang Kontur Secara Manual

\>x=-1:0.02:1.1; y=x'; z=x^2-y^4;

\>function myplotk (x,y,z) ...  
\>  
<pre class="udf">      zoom(2);
      wi=fullwindow();
      plotcontourplane(x,y,z,level="auto",<scale);
      plot3d(x,y,z,>hue,<scale,>add,color=white,level="thin");
      window(wi);
      reset();
    endfunction
</pre>
\>myplotk(x,y,z):


![images/TugasAplikom4Zidane25030630038%20(4)-062.png](images/TugasAplikom4Zidane25030630038%20(4)-062.png)

Penjelasan hasil: permukaan putih digambar di atas bidang konturnya.


## Contoh Soal 8 (Kalkulus: Bidang Singgung)

Soal: tentukan bidang singgung permukaan berikut di titik (0.5, 0.5, 0.25).


Penyelesaian: turunan parsialnya f_x = x dan f_y = y, keduanya bernilai 0.5 di titik tersebut. Jadi persamaan
bidang singgungnya


\>function myplot ...


      y=-1:0.01:1; x=(-1:0.01:1)';
      plot3d(x,y,0.5*x+0.5*y-0.25,<scale,<frame,>hue, ..
        hues=0.5,>contour,color=orange);
      h=holding(1);
      plot3d(x,y,(x^2+y^2)/2,<scale,<frame,>contour,>hue);
      holding(h);
    endfunction
</pre>
\>framedplot("myplot",[-1,1,-1,1,-1.3,1.1],height=10\*pi/180,angle=-30\*pi/180,zoom=2.5):


![images/TugasAplikom4Zidane25030630038%20(4)-063.png](images/TugasAplikom4Zidane25030630038%20(4)-063.png)

Penjelasan hasil: bidang jingga menyentuh paraboloid di titik (0.5, 0.5, 0.25).


# 12. Grafik 3D dalam Modus Anaglif

Anaglif menggabungkan dua gambar berwarna merah dan sian dari dua posisi mata sehingga timbul kesan kedalaman.
Gunakan kacamata merah/sian untuk melihatnya. Cukup tambahkan parameter &gt;anaglyph.


\>plot3d("x^2+y^3",\>anaglyph,\>contour,angle=30\*pi/180):


![images/TugasAplikom4Zidane25030630038%20(4)-064.png](images/TugasAplikom4Zidane25030630038%20(4)-064.png)

Penjelasan hasil: dengan kacamata, permukaan kubik tampak timbul.


\>X=cumsum(normal(3,100)); ...  
\>   plot3d(X[1],X[2],X[3],\>anaglyph,\>wire):


![images/TugasAplikom4Zidane25030630038%20(4)-065.png](images/TugasAplikom4Zidane25030630038%20(4)-065.png)

Penjelasan hasil: kedalaman lintasan acak lebih mudah dibedakan.


\>u=linspace(-1,1,10); v=linspace(0,2\*pi,50)'; ...  
\>   X=(3+u\*cos(v/2))\*cos(v); Y=(3+u\*cos(v/2))\*sin(v); Z=u\*sin(v/2); ...  
\>   plot3d(X,Y,Z,\>anaglyph,<frame,\>wire,scale=2.3):


![images/TugasAplikom4Zidane25030630038%20(4)-066.png](images/TugasAplikom4Zidane25030630038%20(4)-066.png)

Penjelasan hasil: rangka pita Mobius tampak tiga dimensi.


\>u:=linspace(-pi,pi,160); v:=linspace(-pi,pi,400)';  ...  
\>   x:=(4\*(1+.25\*sin(3\*v))+cos(u))\*cos(2\*v); ...  
\>   y:=(4\*(1+.25\*sin(3\*v))+cos(u))\*sin(2\*v); ...  
\>   z:=sin(u)+2\*cos(3\*v); ...  
\>   plot3d(x,y,z,frame=0,scale=1.5,hue=1,light=[1,0,-1],zoom=2.8,\>anaglyph):


![images/TugasAplikom4Zidane25030630038%20(4)-067.png](images/TugasAplikom4Zidane25030630038%20(4)-067.png)

Penjelasan hasil: terbentuk simpul tabung yang saling melilit dan tampak sangat jelas kedalamannya.


# 13. Diagram Batang 3D

Untuk diagram batang diperlukan:


* 
x: vektor baris dengan n+1 elemen

* 
y: vektor kolom dengan n+1 elemen

* 
z: matriks nxn berisi nilai


Nilai x dan y digeser setengah lebar agar batang berpusat pada titik data.


\>x=-1:0.1:1; y=x'; z=x^2+y^2; ...  
\>   xa=(x|1.1)-0.05; ya=(y\_1.1)-0.05; ...  
\>   plot3d(xa,ya,z,bar=true):


![images/TugasAplikom4Zidane25030630038%20(4)-068.png](images/TugasAplikom4Zidane25030630038%20(4)-068.png)

Penjelasan hasil: batang-batang membentuk pola paraboloid.


\>Z=intrandom(5,100,6); v=zeros(5,6); ...  
\>   loop 1 to 5; v[#]=getmultiplicities(1:6,Z[#]); end; ...  
\>   columnsplot3d(v',scols=1:5,ccols=[1:5]):


![images/TugasAplikom4Zidane25030630038%20(4)-069.png](images/TugasAplikom4Zidane25030630038%20(4)-069.png)

Penjelasan hasil: diagram menunjukkan frekuensi mata dadu 1 sampai 6 pada lima percobaan, masing-masing 100
lemparan.


## Contoh Soal 9 (Peluang)

Soal: dua dadu dilempar. Gambarkan banyaknya cara memperoleh pasangan (i,j) setelah 3600 lemparan simulasi.


\>D=intrandom(2,3600,6); F=zeros(6,6);

\>loop 1 to 3600; F[D[1,#],D[2,#]]=F[D[1,#],D[2,#]]+1; end;

\>xb=0.5:1:6.5; yb=xb';

\>plot3d(xb,yb,F,bar=true,\>zscale):


![images/TugasAplikom4Zidane25030630038%20(4)-070.png](images/TugasAplikom4Zidane25030630038%20(4)-070.png)

Penjelasan hasil: tinggi semua batang berada di sekitar 100, karena setiap pasangan berpeluang 1/36 dan 3600/36
= 100.


# 14. Permukaan Benda Putar

Jika kurva y = f(x) diputar mengelilingi sumbu x, diperoleh permukaan benda putar dengan volume


Pada plot3d tersedia parameter rotate.


* 
rotate=1: diputar terhadap sumbu x

* 
rotate=2: diputar terhadap sumbu z


\>plot3d("x^2+1",a=-1,b=1,rotate=1,grid=5):


![images/TugasAplikom4Zidane25030630038%20(4)-071.png](images/TugasAplikom4Zidane25030630038%20(4)-071.png)

Penjelasan hasil: parabola diputar terhadap sumbu x sehingga berbentuk seperti gulungan yang menyempit di
tengah.


\>plot3d("x^2+1",a=-1,b=1,rotate=2,grid=5):


![images/TugasAplikom4Zidane25030630038%20(4)-072.png](images/TugasAplikom4Zidane25030630038%20(4)-072.png)

Penjelasan hasil: kurva yang sama diputar terhadap sumbu z sehingga berbentuk mangkuk.


\>plot3d("sqrt(25-x^2)",a=0,b=5,rotate=1):


![images/TugasAplikom4Zidane25030630038%20(4)-073.png](images/TugasAplikom4Zidane25030630038%20(4)-073.png)

Penjelasan hasil: seperempat lingkaran yang diputar menghasilkan setengah bola berjari-jari 5.


\>plot3d("x\*sin(x)",a=0,b=6pi,rotate=2):


![images/TugasAplikom4Zidane25030630038%20(4)-074.png](images/TugasAplikom4Zidane25030630038%20(4)-074.png)

Penjelasan hasil: terbentuk gelombang melingkar dengan amplitudo membesar ke arah luar.


## Contoh Soal 10 (Kalkulus: Volume Benda Putar)

Soal: daerah di bawah kurva berikut diputar terhadap sumbu x. Tentukan volumenya.


Penyelesaian:


\>integrate("pi\*x",0,4)


    25.1327412287

\>plot3d("sqrt(x)",a=0,b=4,rotate=1,\>hue,color=orange):


![images/TugasAplikom4Zidane25030630038%20(4)-075.png](images/TugasAplikom4Zidane25030630038%20(4)-075.png)

Penjelasan hasil: volumenya sekitar 25,13 satuan volume dan bentuknya paraboloida putar.


## Memutar Kurva Berbentuk Hati

\>plot2d("(x^2+y^2-1)^3-x^2\*y^3",r=1.3, ...  
\>   style="#",color=red,<outline, ...  
\>   level=[-2;0],n=100):


![images/TugasAplikom4Zidane25030630038%20(4)-076.png](images/TugasAplikom4Zidane25030630038%20(4)-076.png)

Penjelasan hasil: tampak daerah berbentuk hati.


\>ekspresi &= (x^2+y^2-1)^3-x^2\*y^3; $ekspresi


$$\left(y^2+x^2-1\right)^3-x^2\,y^3$$Kurva hati akan diputar terhadap sumbu y. Persamaannya adalah


lalu digunakan koordinat polar


\>function fr(r,a) &= ekspresi with [x=r\*cos(a),y=r\*sin(a)] | trigreduce; $fr(r,a)


$$\left(r^2-1\right)^3+\frac{\left(\sin \left(5\,a\right)-\sin \left(
 3\,a\right)-2\,\sin a\right)\,r^5}{16}$$Fungsi numerik berikut mencari r jika sudut a diketahui dengan metode bagi dua.


\>function map fhati(a) := bisect("fr",0,2;a);

\>t=linspace(-pi/2,pi/2,100); r=fhati(t);  ...  
\>   s=linspace(pi,2pi,100)'; ...  
\>   plot3d(r\*cos(t)\*sin(s),r\*cos(t)\*cos(s),r\*sin(t), ...  
\>   \>hue,<frame,color=red,zoom=4,amb=0,max=0.7,grid=12,height=50\*pi/180):


![images/TugasAplikom4Zidane25030630038%20(4)-079.png](images/TugasAplikom4Zidane25030630038%20(4)-079.png)

Penjelasan hasil: diperoleh permukaan benda putar berbentuk hati (setengah putaran) berwarna merah.


Gambar berikut memutar bangun hati terhadap sumbu z dalam bentuk fungsi implisit.


\>function fhati3(x,y,z) ...


    r=x^2+y^2;
    return (r+z^2-1)^3-r*z^3;
    endfunction
</pre>
\>plot3d("fhati3(x,y,z)", ...  
\>   xmin=0,xmax=1.2,ymin=-1.2,ymax=1.2,zmin=-1.2,zmax=1.4, ...  
\>   implicit=1,angle=-30\*pi/180,zoom=2.5,n=[10,100,60],\>anaglyph):


![images/TugasAplikom4Zidane25030630038%20(4)-080.png](images/TugasAplikom4Zidane25030630038%20(4)-080.png)

Penjelasan hasil: tampak belahan benda hati tiga dimensi dalam modus anaglif.


# 15. Grafik 3D dengan Povray di EMT

Dengan berkas povray.e, Euler dapat membuat berkas Povray yang menghasilkan gambar dengan penelusuran sinar (ray
tracing). Povray harus dipasang dari http://www.povray.org/. Fungsi pov3d serupa dengan plot3d. Untuk menyusun
adegan sendiri, mulai dengan povstart(), tulis objek dengan writeln(), lalu akhiri dengan povend().


Perintah load povray wajib dijalankan lebih dahulu. Tanpa itu akan muncul pesan "Function povstart not found".
Sesuaikan juga lokasi pvengine.exe dengan komputer yang dipakai.


\>load povray;

\>defaultpovray="C:\\Program Files\\POV-Ray\\v3.7\\bin\\pvengine.exe"


    C:\Program Files\POV-Ray\v3.7\bin\pvengine.exe

## Plot Fungsi

\>plot3d("x^2+y^2",zoom=2):


![images/TugasAplikom4Zidane25030630038%20(4)-081.png](images/TugasAplikom4Zidane25030630038%20(4)-081.png)

\>pov3d("x^2+y^2",zoom=3);


![images/TugasAplikom4Zidane25030630038%20(4)-082.png](images/TugasAplikom4Zidane25030630038%20(4)-082.png)

Penjelasan hasil: paraboloid yang sama tampil lebih halus dengan pencahayaan dan bayangan pada versi Povray.


\>pov3d("x^2+y^3",axiscolor=red,angle=-45\*pi/180,\>anaglyph, ...  
\>     look=povlook(cyan,0.2),level=-1:0.5:1,zoom=3.8);


![images/TugasAplikom4Zidane25030630038%20(4)-083.png](images/TugasAplikom4Zidane25030630038%20(4)-083.png)

Penjelasan hasil: permukaan sian transparan dengan garis ketinggian dalam modus anaglif.


Himpunan titik di bidang kompleks dengan hasil kali jarak ke 1 dan -1 sama dengan 1 (lemniskat):


\>pov3d("((x-1)^2+y^2)\*((x+1)^2+y^2)/40",r=2, ...  
\>     angle=-120\*pi/180,level=1/40,dlevel=0.005,light=[-1,1,1],height=10\*pi/180,n=50, ...  
\>     <fscale,zoom=3.8);


![images/TugasAplikom4Zidane25030630038%20(4)-084.png](images/TugasAplikom4Zidane25030630038%20(4)-084.png)

Penjelasan hasil: garis ketinggian pada permukaan membentuk angka delapan.


## Plot dengan Koordinat

\>function fp(x) := x^3-x+1; ...  
\>   x=-1:0.01:1; t=linspace(0,2pi,50)'; ...  
\>   Z=x; X=cos(t)\*fp(x); Y=sin(t)\*fp(x); ...  
\>   pov3d(X,Y,Z,angle=40\*pi/180,look=povlook(red,0.1),height=50\*pi/180,axis=0,zoom=4,light=[10,5,15]);


![images/TugasAplikom4Zidane25030630038%20(4)-085.png](images/TugasAplikom4Zidane25030630038%20(4)-085.png)

Penjelasan hasil: grafik fungsi kubik diputar terhadap sumbu z menjadi benda putar seperti vas.


\>r=linspace(0,1,80); phi=linspace(0,2pi,80)'; ...  
\>   x=r\*cos(phi); y=r\*sin(phi); z=exp(-5\*r)\*cos(8\*pi\*r)/3;  ...  
\>   pov3d(x,y,z,zoom=6,axis=0,height=30\*pi/180,add=povsphere([0.5,0,0.25],0.15,povlook(red)), ...  
\>     w=500,h=300);


![images/TugasAplikom4Zidane25030630038%20(4)-086.png](images/TugasAplikom4Zidane25030630038%20(4)-086.png)

Penjelasan hasil: gelombang teredam dengan sebuah bola merah di atasnya.


## Vektor Normal

Bayangan halus diperoleh dengan memberikan vektor normal, yaitu hasil kali silang turunan terhadap x dan y.


\>Fz &= x^2\*y^3


    
                                     2  3
                                    x  y
    

\>dx &= diff([x,y,Fz],x); dy &= diff([x,y,Fz],y);

\>NV &= crossproduct(dx,dy); NX &= NV[1]; NY &= NV[2]; NZ &= NV[3]; NV,


    
                                   3       2  2
                           [- 2 x y , - 3 x  y , 1]
    

\>x=-1:0.5:1; y=x';

\>pov3d(x,y,Fz(x,y),angle=10\*pi/180, ...  
\>     xv=NX(x,y),yv=NY(x,y),zv=NZ(x,y),<shadow);


![images/TugasAplikom4Zidane25030630038%20(4)-087.png](images/TugasAplikom4Zidane25030630038%20(4)-087.png)

Penjelasan hasil: hanya dengan 25 titik permukaan sudah tampak halus.


## Simpul Trefoil

\>XT &= ((4+sin(3\*y))+cos(x))\*cos(2\*y); ...  
\>   YT &= ((4+sin(3\*y))+cos(x))\*sin(2\*y); ...  
\>   ZT &= sin(x)+2\*cos(3\*y);

\>dx &= diff([XT,YT,ZT],x); dy &= diff([XT,YT,ZT],y);

\>dn &= crossproduct(dx,dy);

\>x:=linspace(-%pi,%pi,40); y:=linspace(-%pi,%pi,100)';

\>pov3d(XT(x,y),YT(x,y),ZT(x,y),\>anaglyph,axis=0,zoom=5,w=450,h=350, ...  
\>     <shadow,look=povlook(blue), ...  
\>     xv=&"dn[1]"(x,y), yv=&"dn[2]"(x,y), zv=&"dn[3]"(x,y));


![images/TugasAplikom4Zidane25030630038%20(4)-088.png](images/TugasAplikom4Zidane25030630038%20(4)-088.png)

Penjelasan hasil: terbentuk simpul trefoil biru yang halus.


## Grid dan Kurva

\>povstart(zoom=4); ...  
\>   x=-1:0.5:1; r=1-(x+1)^2/6; ...  
\>   t=((0:30:360)\*pi/180)'; y=r\*cos(t); z=r\*sin(t); ...  
\>   writeln(povgrid(x,y,z,d=0.02,dballs=0.05)); ...  
\>   povend();


![images/TugasAplikom4Zidane25030630038%20(4)-089.png](images/TugasAplikom4Zidane25030630038%20(4)-089.png)

Penjelasan hasil: tampak rangka permukaan putar berupa batang dan bola kecil.


\>povstart(center=[0,0,1],zoom=3.6); ...  
\>   t=linspace(0,2,1000); r=exp(-t); ...  
\>   x=cos(2\*pi\*10\*t)\*r; y=sin(2\*pi\*10\*t)\*r; z=t; ...  
\>   writeln(povgrid(x,y,z,povlook(red))); ...  
\>   writeAxis(0,2,axis=3); ...  
\>   povend();


![images/TugasAplikom4Zidane25030630038%20(4)-090.png](images/TugasAplikom4Zidane25030630038%20(4)-090.png)

Penjelasan hasil: spiral merah yang jari-jarinya mengecil ke atas.


## Objek Povray

Objek Povray disimpan sebagai string di Euler. Fungsi povlook() mengatur warna, transparansi, dan hasil akhir
permukaan.


\>povstart(zoom=4);

\>c1=povcylinder(-povx,povx,1,povlook(red)); ...  
\>   c2=povcylinder(-povy,povy,1,povlook(yellow)); ...  
\>   c3=povcylinder(-povz,povz,1,povlook(blue));

\>c2


    cylinder { &lt;0,0,-1&gt;, &lt;0,0,1&gt;, 1
     texture { pigment { color rgb &lt;0.941176,0.941176,0.392157&gt; }  } 
     finish { ambient 0.2 } 
     }

\>povlook(rgb(0.1,0.2,0.3),0.1,0.5)


     texture { pigment { color rgbf &lt;0.101961,0.2,0.301961,0.1&gt; }  } 
     finish { ambient 0.5 } 
    

\>writeln(povintersection([c1,c2,c3]));

\>povend;


![images/TugasAplikom4Zidane25030630038%20(4)-091.png](images/TugasAplikom4Zidane25030630038%20(4)-091.png)

Penjelasan hasil: terlihat irisan tiga silinder yang saling tegak lurus (benda Steinmetz).


## Fraktal Rekursif

\>function onebox(x,y,z,d) := povbox([x,y,z],[x+d,y+d,z+d],povlook());

\>function fractal (x,y,z,h,n) ...  
\>  
<pre class="udf">     if n==1 then writeln(onebox(x,y,z,h));
     else
       h=h/3;
       fractal(x,y,z,h,n-1);
       fractal(x+2*h,y,z,h,n-1);
       fractal(x,y+2*h,z,h,n-1);
       fractal(x,y,z+2*h,h,n-1);
       fractal(x+2*h,y+2*h,z,h,n-1);
       fractal(x+2*h,y,z+2*h,h,n-1);
       fractal(x,y+2*h,z+2*h,h,n-1);
       fractal(x+2*h,y+2*h,z+2*h,h,n-1);
       fractal(x+h,y+h,z+h,h,n-1);
     endif;
    endfunction
</pre>
\>povstart(fade=10,<shadow);

\>fractal(-1,-1,-1,2,4);

\>povend();


![images/TugasAplikom4Zidane25030630038%20(4)-092.png](images/TugasAplikom4Zidane25030630038%20(4)-092.png)

Penjelasan hasil: terbentuk fraktal kubus. Setiap kubus diganti sembilan kubus yang berukuran sepertiganya.


## Selisih Objek (CSG)

\>povstart(light=[5,-5,5],fade=10);

\>povdefine("mycube",povbox(-1,1));

\>c1=povobject("mycube",povlook(red));

\>c2=povobject("mycube",povlook(yellow),translate=[1,1,1], ...  
\>     rotate=xrotate(10\*pi/180)+yrotate(10\*pi/180), scale=1.2);

\>writeln(povdifference(c1,c2));

\>writeAxis(-1.2,1.2,axis=1); ...  
\>   writeAxis(-1.2,1.2,axis=2); ...  
\>   writeAxis(-1.2,1.2,axis=4); ...  
\>   povend();


![images/TugasAplikom4Zidane25030630038%20(4)-093.png](images/TugasAplikom4Zidane25030630038%20(4)-093.png)

Penjelasan hasil: kubus merah terpotong di salah satu sudutnya oleh kubus kuning.


## Fungsi Implisit dengan Povray

Sintaks fungsi implisit Povray berbeda: pangkat ditulis dengan pow dan ekspresi Euler atau Maxima tidak dapat
dipakai. Pada notebook asli terjadi galat karena variabel c dan d milik Euler tidak dikenal Povray.
Perbaikannya, nilai 0.1 ditulis langsung di dalam string.


\>povstart(angle=70\*pi/180,height=50\*pi/180,zoom=4);

\>writeln(povsurface("(pow(pow(x,2)+pow(y,2)-0.01,2)+pow(pow(z,2)-1,2))\*(pow(pow(y,2)+pow(z,2)-0.01,2)+pow(pow(x,2)-1,2))\*(pow(pow(z,2)+pow(x,2)-0.01,2)+pow(pow(y,2)-1,2))-0.1",povlook(red))); ...  
\>   povend();


![images/TugasAplikom4Zidane25030630038%20(4)-094.png](images/TugasAplikom4Zidane25030630038%20(4)-094.png)

Penjelasan hasil: tampak permukaan implisit simetris berwarna merah.


\>povstart(angle=25\*pi/180,height=10\*pi/180); 

\>writeln(povsurface("pow(x,2)+pow(y,2)\*pow(z,2)-1",povlook(blue),povbox(-2,2,""))); ...  
\>   povend();


![images/TugasAplikom4Zidane25030630038%20(4)-095.png](images/TugasAplikom4Zidane25030630038%20(4)-095.png)

Penjelasan hasil: permukaan biru dibatasi oleh kotak dari -2 sampai 2.


\>povstart(angle=70\*pi/180,height=50\*pi/180,zoom=4);

\>writeln(povsurface("pow(x,2)\*y-pow(y,3)-pow(z,2)",povlook(green))); ...  
\>   writeAxes(); ...  
\>   povend();


![images/TugasAplikom4Zidane25030630038%20(4)-096.png](images/TugasAplikom4Zidane25030630038%20(4)-096.png)

Penjelasan hasil: permukaan hijau digambar beserta sumbu koordinat.


## Objek Mesh

Contoh ini memaksimumkan xy dengan syarat x + y = 1 dan memperlihatkan persinggungan garis ketinggian.


Penyelesaian: dengan y = 1 - x diperoleh x(1-x), yang maksimum di x = 0.5 dengan nilai 0.25.


\>povstart(angle=-10\*pi/180,center=[0.5,0.5,0.5],zoom=7);

\>x=0:0.02:1; y=x'; z=x\*y; vx=-y; vy=-x; vz=1;

\>mesh=povtriangles(x,y,z,"",vx,vy,vz);

\>cl=povdisc([0.5,0.5,0],[1,1,0],2); ...  
\>   ll=povdisc([0,0,1/4],[0,0,1],2);

\>writeln(povdifference(mesh,povunion([cl,ll]),povlook(green)));

\>writeln(povintersection([mesh,cl],povlook(red))); ...  
\>   writeln(povintersection([mesh,ll],povlook(gray)));

\>writeln(povpoint([1/2,1/2,1/4],povlook(gray),size=2\*defaultpointsize));

\>writeAxes(0,1,0,1,0,1,d=0.015); ...  
\>   povend();


![images/TugasAplikom4Zidane25030630038%20(4)-097.png](images/TugasAplikom4Zidane25030630038%20(4)-097.png)

Penjelasan hasil: kurva kendala (merah) menyinggung garis ketinggian (abu-abu) tepat di titik maksimum.


## Anaglif dengan Povray

Untuk anaglif, Povray dijalankan dua kali dari posisi kamera berbeda.


\>pov3d("-exp(-x^2-y^2)/2",r=2,height=45\*pi/180,\>anaglyph, ...  
\>     center=[0,0,0.5],zoom=3.5);


![images/TugasAplikom4Zidane25030630038%20(4)-098.png](images/TugasAplikom4Zidane25030630038%20(4)-098.png)

Penjelasan hasil: lembah berbentuk lonceng tampak timbul dengan kacamata.


Jika adegan terdiri atas beberapa objek, pembuatannya dimasukkan ke dalam fungsi, lalu dipanggil dengan
povanaglyph().


\>function myscene ...


      s=povsphere(povc,1);
      cl=povcylinder(-povz,povz,0.5);
      clx=povobject(cl,rotate=xrotate(90*pi/180));
      cly=povobject(cl,rotate=yrotate(90*pi/180));
      c=povbox([-1,-1,0],1);
      un=povunion([cl,clx,cly,c]);
      obj=povdifference(s,un,povlook(red));
      writeln(obj);
      writeAxes();
    endfunction
</pre>
\>povanaglyph("myscene",zoom=4.5);


![images/TugasAplikom4Zidane25030630038%20(4)-099.png](images/TugasAplikom4Zidane25030630038%20(4)-099.png)

Penjelasan hasil: bola merah berlubang tampak tiga dimensi.


## Objek Buatan Sendiri

Pengguna dapat membuat objek sendiri, contohnya torus.


\>function povdonat (r1,r2,look="") ...


      return "torus {"+r1+","+r2+look+"}";
    endfunction
</pre>
\>t1=povdonat(0.8,0.2)


    torus {0.8,0.2}

\>t2=povobject(t1,rotate=xrotate(90\*pi/180),translate=[0.8,0,0])


    object { torus {0.8,0.2}
     rotate 90 *x 
     translate &lt;0.8,0,0&gt;
     }

\>povstart(center=[0.4,0,0],angle=0\*pi/180,zoom=3.8,aspect=1.5); ...  
\>   writeln(povobject(t1,povlook(green,phong=1))); ...  
\>   writeln(povobject(t2,povlook(green,phong=1))); ...  
\>   povend(h=320,w=480);


![images/TugasAplikom4Zidane25030630038%20(4)-100.png](images/TugasAplikom4Zidane25030630038%20(4)-100.png)

Penjelasan hasil: dua torus hijau saling terkait seperti mata rantai. Jika terjadi kesalahan, gunakan
povend(&lt;exit) agar jendela Povray tetap terbuka dan pesannya terbaca.


## Contoh Soal 11 (Program Linear)

Soal: selesaikan masalah berikut.


\>A=[10,8,4;5,6,8;6,3,2;9,5,6];

\>b=[10,10,10,10]';

\>c=[1,1,1];

\>x=simplex(A,b,c,\>max,\>check)'


    [0,  1,  0.5]

Penyelesaian: metode simpleks memberikan x = (0, 1, 0.5) dengan nilai optimum 1.5.


\>function oneplane (a,b,look="") ...


      return povplane(a,b,look)
    endfunction
</pre>
\>function adm (A, b, r, look="") ...


      ol=[];
      loop 1 to rows(A); ol=ol|oneplane(A[#],b[#]); end;
      ol=ol|povbox([0,0,0],[r,r,r]);
      return povintersection(ol,look);
    endfunction
</pre>
\>povstart(angle=120\*pi/180,center=[0.5,0.5,0.5],zoom=3.5); ...  
\>   writeln(adm(A,b,2,povlook(green,0.4))); ...  
\>   writeAxes(0,1.3,0,1.6,0,1.5); ...  
\>   writeln(povintersection([povsphere(x,0.5),povplane(c,c.x')], ...  
\>     povlook(red,0.9))); ...  
\>   writeln(povarrow(x,c\*0.5,povlook(red))); ...  
\>   writeln(povtext("Linear Problem",[0,0.2,1.3],size=0.05,rotate=5\*pi/180)); ...  
\>   povend();


![images/TugasAplikom4Zidane25030630038%20(4)-101.png](images/TugasAplikom4Zidane25030630038%20(4)-101.png)

Penjelasan hasil: daerah layak berwarna hijau, dan panah merah pada titik optimum menunjukkan arah naiknya
fungsi tujuan.


## Contoh Soal 12 (Geometri: Kurva Viviani)

Soal: gambarlah perpotongan bola dan silinder berikut.


Penyelesaian: parametrisasi kurva potongnya adalah


\>povstart(angle=30\*pi/180,height=20\*pi/180,zoom=3,center=[0,0,0]);

\>t=linspace(0,4pi,500);

\>writeln(povsphere([0,0,0],2,povlook(blue,0.7)));

\>writeln(povgrid(1+cos(t),sin(t),2\*sin(t/2),povlook(red),d=0.05));

\>writeAxes(-2.5,2.5,-2.5,2.5,-2.5,2.5);

\>povend();


![images/TugasAplikom4Zidane25030630038%20(4)-102.png](images/TugasAplikom4Zidane25030630038%20(4)-102.png)

Penjelasan hasil: kurva merah berbentuk angka delapan terletak pada permukaan bola. Ini dapat dibuktikan karena
jumlah kuadrat koordinatnya selalu 4.


# Kesimpulan

* 
plot3d dapat menggambar fungsi dari ekspresi langsung, variabel ekspresi, fungsi numerik, fungsi simbolik, maupun matriks data.

* 
Kurva dan permukaan parametrik, fungsi implisit, titik, diagram batang, dan benda putar dapat digambar dengan parameter yang sesuai.

* 
Tampilan diatur dengan sudut pandang, warna, cahaya, kontur, serta modus anaglif.

* 
Povray menghasilkan gambar 3D yang lebih realistis.


# Referensi Bacaan

* 
Dokumentasi dan notebook tutorial Plot 3D Euler Math Toolbox.

* 
Stewart, J. Calculus: Early Transcendentals (bab fungsi beberapa variabel, turunan parsial, dan integral lipat).

* 
Purcell, E. J., Varberg, D., dan Rigdon, S. E. Kalkulus (bab geometri dalam ruang dan turunan fungsi dua peubah).


