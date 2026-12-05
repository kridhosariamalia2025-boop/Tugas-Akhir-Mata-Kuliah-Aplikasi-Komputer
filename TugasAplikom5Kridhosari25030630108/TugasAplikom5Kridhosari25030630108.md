# TugasAplikom5Kridhosari25030630108
# Menggambar Plot 3D dengan EMT

Ini adalah pengantar tentang plot 3D di Euler. Kita membutuhkan plot
3D untuk memvisualisasikan fungsi dari dua variabel. 


Euler menggambar fungsi seperti ini menggunakan algoritma pengurutan
untuk menyembunyikan bagian di latar belakang. Secara umum, Euler
menggunakan proyeksi sentral. Default adalah dari kuadran x-y positif
menuju titik asal x=y=z=0, tetapi sudut=0° mengarah ke arah sumbu y.
Sudut pandang dan tinggi dapat diubah. 


Euler bisa merencanakan 


-permukaan dengan garis pewarnaan dan garis datar atau rentang level, 


-awan titik, 


-kurva parametrik, 


-permukaan implisit. 


Plot 3D dari sebuah fungsi menggunakan plot3d. Cara termudah adalah
dengan plot ekspresi dalam x dan y. Parameter r mengatur rentang plot
sekitar (0,0). 


\>aspect(1.5); plot3d("x^2+sin(y)",r=pi): 


![images/TugasAplikom5Kridhosari25030630108-001.png](images/TugasAplikom5Kridhosari25030630108-001.png)

Memoodifikasi agar gambar ”talang bergelombang” tersebut tidak lurus
melainkan me-lengkung/melingkar, baik melingkar secara mendatar maupun
melingkar turun/naik (seperti papan peluncur pada kolam renang  


Perintah 1: Plot menampilkan permukaan z=f(x,y); parameter mengatur
rentang, resolusi, sudut, pencahayaan, dan kontur. 


\>aspect(1.5); plot3d("x^2+sin(y)",-5,5,0,6\*pi):


![images/TugasAplikom5Kridhosari25030630108-002.png](images/TugasAplikom5Kridhosari25030630108-002.png)

Perintah 2: Plot menampilkan permukaan z=f(x,y); parameter mengatur
rentang, resolusi, sudut, pencahayaan, dan kontur.


\>plot3d("x^2+x\*sin(y)",-5,5,0,6\*pi):


![images/TugasAplikom5Kridhosari25030630108-003.png](images/TugasAplikom5Kridhosari25030630108-003.png)

Silakan lakukan modifikasi agar gambar "talang bergelombang" tersebut
tidak lurus melainkan melengkung/melingkar, baik melingkar secara
mendatar maupun melingkar turun/naik (seperti papan peluncur pada
kolam renang. Temukan rumusnya.


# Functions of two Variables

Untuk grafik sebuah fungsi, gunakan 


* 
a simple expression in x and y,

* 
the name of a function of two variablesl

* 
or data matrices.


Default adalah grid kawat terisi dengan warna berbeda di kedua sisi.
Perlu dicatat bahwa jumlah interval grid default adalah 10, tetapi
plot menggunakan jumlah default 40x40 persegi panjang untuk membangun
permukaan. Ini dapat diubah. 


* 
n=40, n=[40,40]: number of grid lines in each direction

* 
grid=10, grid=[10,10]: number of grid lines in each direction.


Kami menggunakan default n=40 dan grid=10.


\>plot3d("x^2+y^2"):


![images/TugasAplikom5Kridhosari25030630108-004.png](images/TugasAplikom5Kridhosari25030630108-004.png)

Interaksi pengguna memungkinkan dengan parameter &gt;pengguna. Pengguna
dapat menekan tombol-tombol berikut. 


* 
kiri, kanan, atas, bawah: putar sudut pandang 

* 
+,-: perbesar atau perbesar 

* 
J: Menghasilkan Anaglyph (lihat di bawah) 

* 
L: Toggle memutar sumber cahaya (lihat di bawah) 

* 
spasi: reset ke default 

* 
return: Akhir Interaksi 


\>plot3d("exp(-x^2+y^2)",\>user, ...  
\>     title="Turn with the vector keys (press return to finish)"):


![images/TugasAplikom5Kridhosari25030630108-005.png](images/TugasAplikom5Kridhosari25030630108-005.png)

Rentang plot untuk fungsi dapat ditentukan dengan 


* 
a,b: the x-range

* 
c,d: the y-range

* 
r: sebuah kuadrat simetris mengelilingi (0,0). 

* 
n:  jumlah subinterval untuk plot. 


Ada beberapa parameter untuk menskalakan fungsi atau mengubah tampilan
grafik. 


fscale: menyesuaikan dengan nilai fungsi (default adalah &lt;fscale). 


Skala: Jumlah atau vektor 1x2 untuk diskalakan ke arah x dan y. 


Frame: jenis frame (default 1). 


\>plot3d("exp(-(x^2+y^2)/5)",r=10,n=80,fscale=4,scale=1.2,frame=3,\>user):


![images/TugasAplikom5Kridhosari25030630108-006.png](images/TugasAplikom5Kridhosari25030630108-006.png)

Pandangan dapat diubah dengan berbagai cara. 


* 
Jarak: jarak pandang ke plot. - Zoom: nilai zoom. 

* 
Sudut: sudut terhadap sumbu negatif y dalam radian. 

* 
Tinggi: Tinggi tampilan dalam radian


Nilai default dapat diperiksa atau diubah dengan fungsi view(). Fungsi
ini mengembalikan parameter sesuai urutan di atas.


\>view


    [5,  2.6,  2,  0.4]

Jarak yang lebih dekat membutuhkan zoom yang lebih sedikit. Efeknya
lebih mirip lensa sudut lebar. 


Dalam contoh berikut, sudut=0 dan tinggi=0 melihat dari sumbu y
negatif. Label sumbu untuk y tersembunyi dalam kasus ini. 


\>plot3d("x^2+y",distance=3,zoom=2,angle=0,height=0):


![images/TugasAplikom5Kridhosari25030630108-007.png](images/TugasAplikom5Kridhosari25030630108-007.png)

Plot selalu melihat ke tengah kubus plot. Anda dapat memindahkan pusat
dengan parameter tengah


\>plot3d("x^4+y^2",a=0,b=1,c=-1,d=1,angle=-20°,height=20°, ...  
\>     center=[0.4,0,0],zoom=5):


![images/TugasAplikom5Kridhosari25030630108-008.png](images/TugasAplikom5Kridhosari25030630108-008.png)

Plot diskalakan agar muat dalam kubus satuan untuk dilihat. Jadi tidak
perlu mengubah jarak atau zoom tergantung pada ukuran plot. Namun,
label merujuk pada ukuran sebenarnya. 


Jika Anda mematikan ini dengan scale=false, Anda harus memastikan plot
tetap muat ke jendela plotting, dengan mengubah jarak pandang atau
zoom, dan memindahkan pusatnya. 


\>plot3d("5\*exp(-x^2-y^2)",r=2,<fscale,<scale,distance=13,height=50°, ...  
\>     center=[0,0,-2],frame=3):


![images/TugasAplikom5Kridhosari25030630108-009.png](images/TugasAplikom5Kridhosari25030630108-009.png)

Plot polar juga tersedia. Parameter polar=true menggambar plot polar.
Fungsi harus tetap merupakan fungsi dari x dan y. Parameter "fscale"
menskala fungsi dengan skala sendiri. Jika tidak, fungsi akan
diskalakan agar muat ke dalam kubus. 


\>plot3d("1/(x^2+y^2+1)",r=5,\>polar, ...  
\>   fscale=2,\>hue,n=100,zoom=4,\>contour,color=blue):


![images/TugasAplikom5Kridhosari25030630108-010.png](images/TugasAplikom5Kridhosari25030630108-010.png)

\>function f(r) := exp(-r/2)\*cos(r); ...  
\>   plot3d("f(x^2+y^2)",\>polar,scale=[1,1,0.4],r=pi,frame=3,zoom=4):


![images/TugasAplikom5Kridhosari25030630108-011.png](images/TugasAplikom5Kridhosari25030630108-011.png)

The parameter rotate rotates a function in x around the x-axis.


* 
rotate=1: Uses the x-axis

* 
rotate=2: Uses the z-axis


\>plot3d("x^2+1",a=-1,b=1,rotate=true,grid=5):


![images/TugasAplikom5Kridhosari25030630108-012.png](images/TugasAplikom5Kridhosari25030630108-012.png)

\>plot3d("x^2+1",a=-1,b=1,rotate=2,grid=5):


![images/TugasAplikom5Kridhosari25030630108-013.png](images/TugasAplikom5Kridhosari25030630108-013.png)

\>plot3d("sqrt(25-x^2)",a=0,b=5,rotate=1):


![images/TugasAplikom5Kridhosari25030630108-014.png](images/TugasAplikom5Kridhosari25030630108-014.png)

\>plot3d("x\*sin(x)",a=0,b=6pi,rotate=2):


![images/TugasAplikom5Kridhosari25030630108-015.png](images/TugasAplikom5Kridhosari25030630108-015.png)

Here is a plot with three functions.


\>plot3d("x","x^2+y^2","y",r=2,zoom=3.5,frame=3):


![images/TugasAplikom5Kridhosari25030630108-016.png](images/TugasAplikom5Kridhosari25030630108-016.png)

# Contour Plots

Untuk plot, Euler menambahkan garis grid. Sebagai gantinya,
memungkinkan menggunakan garis datar dan hue satu warna atau rona
berwarna spektral. Euler dapat menggambar ketinggian fungsi pada plot
dengan bayangan. Dalam semua plot 3D, Euler dapat menghasilkan anaglif
merah/sian. 


* 
&gt;hue: Mengaktifkan bayangan cahaya menggantikan kabel. 

* 
&gt;kontur: Memplot garis kontur otomatis pada plot. 

* 
level=... (atau level): Vektor nilai untuk garis kontur. 


Default-nya adalah level="auto", yang secara otomatis menghitung
beberapa garis level. Seperti yang Anda lihat di plot, level-level
tersebut sebenarnya adalah rentang level. 


Gaya default dapat diubah. Untuk plot kontur berikut, kita menggunakan
grid yang lebih halus untuk 100x100 titik, menskalakan fungsi dan
plot, serta menggunakan sudut pandang yang berbeda.


\>plot3d("exp(-x^2-y^2)",r=2,n=100,level="thin", ...  
\>    \>contour,\>spectral,fscale=1,scale=1.1,angle=45°,height=20°):


![images/TugasAplikom5Kridhosari25030630108-017.png](images/TugasAplikom5Kridhosari25030630108-017.png)

\>plot3d("exp(x\*y)",angle=100°,\>contour,color=green):


![images/TugasAplikom5Kridhosari25030630108-018.png](images/TugasAplikom5Kridhosari25030630108-018.png)

Bayangan default menggunakan warna abu-abu. Namun rentang warna
spektral juga tersedia. 


* 
&gt;spektral: Menggunakan skema spektral default 

* 
color=...: Menggunakan warna khusus atau skema spektral 


Untuk plot berikut, kita menggunakan skema spektral default dan
menambah jumlah titik untuk mendapatkan tampilan yang sangat halus. 


\>plot3d("x^2+y^2",\>spectral,\>contour,n=100):


![images/TugasAplikom5Kridhosari25030630108-019.png](images/TugasAplikom5Kridhosari25030630108-019.png)

Alih-alih garis level otomatis, kita juga dapat mengatur nilai garis
level. Ini akan menghasilkan garis level tipis alih-alih rentang
level. 


\>plot3d("x^2-y^2",0,5,0,5,level=-1:0.1:1,color=redgreen):


![images/TugasAplikom5Kridhosari25030630108-020.png](images/TugasAplikom5Kridhosari25030630108-020.png)

\>plot3d("x^2-y^2",0,1,0,1,angle=220°,level=-1:0.2:1,color=redgreen):


![images/TugasAplikom5Kridhosari25030630108-021.png](images/TugasAplikom5Kridhosari25030630108-021.png)

Pada plot berikut, kita menggunakan dua pita tingkat yang sangat luas
dari -0,1 hingga 1, dan dari 0,9 hingga 1. Ini dimasukkan sebagai
matriks dengan batas tingkat sebagai kolom. 


Selain itu, kami menumpangkan grid dengan 10 interval di setiap arah. 


\>plot3d("x^2+y^3",level=[-0.1,0.9;0,1], ...  
\>     \>spectral,angle=30°,grid=10,contourcolor=gray):


![images/TugasAplikom5Kridhosari25030630108-022.png](images/TugasAplikom5Kridhosari25030630108-022.png)

Dalam contoh berikut, kita plot himpunan, di mana 


$$f(x,y) = x^y-y^x = 0$$Kami menggunakan satu garis tipis untuk garis datar. 


\>plot3d("x^y-y^x",level=0,a=0,b=6,c=0,d=6,contourcolor=red,n=100):


![images/TugasAplikom5Kridhosari25030630108-024.png](images/TugasAplikom5Kridhosari25030630108-024.png)

Dimungkinkan untuk menampilkan bidang kontur di bawah plot. Warna dan
jarak ke plot dapat ditentukan.


\>plot3d("x^2+y^4",\>cp,cpcolor=green,cpdelta=0.2):


![images/TugasAplikom5Kridhosari25030630108-025.png](images/TugasAplikom5Kridhosari25030630108-025.png)

Berikut beberapa gaya tambahan. Kami selalu mematikan bingkai, dan
menggunakan berbagai skema warna untuk plot dan grid. 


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


![images/TugasAplikom5Kridhosari25030630108-026.png](images/TugasAplikom5Kridhosari25030630108-026.png)

Ada beberapa skema spektral lain, bernomor dari 1 sampai 9. Tapi Anda
juga bisa menggunakan color=value, di mana value 


* 
spektral: untuk rentang dari biru hingga merah 

* 
Putih: untuk rentang yang lebih redup 

* 
yellowblue, purplegreen, blueyellow, greenred 

* 
blueyellow, purplegreen, yellowblue, grrenred 


\>figure(3,3); ...  
\>   for i=1:9;  ...  
\>     figure(i); plot3d("x^2+y^2",spectral=i,\>contour,\>cp,<frame,zoom=4);  ...  
\>   end; ...  
\>   figure(0):


![images/TugasAplikom5Kridhosari25030630108-027.png](images/TugasAplikom5Kridhosari25030630108-027.png)

Sumber cahaya dapat diubah dengan l dan tombol kursor selama interaksi
pengguna. Sumber cahaya juga dapat diatur dengan parameter. 


* 
cahaya: arah untuk cahaya 

* 
amb: cahaya sekitar antara 0 dan 1 


Perlu dicatat bahwa program tidak membuat perbedaan antara sisi plot.
Tidak ada bayangan. Untuk ini Anda membutuhkan Povray.


\>plot3d("-x^2-y^2", ...  
\>     hue=true,light=[0,1,1],amb=0,user=true, ...  
\>     title="Press l and cursor keys (return to exit)"):


![images/TugasAplikom5Kridhosari25030630108-028.png](images/TugasAplikom5Kridhosari25030630108-028.png)

Parameter warna mengubah warna permukaan. Warna garis level juga dapat
diubah. 


\>plot3d("-x^2-y^2",color=rgb(0.2,0.2,0),hue=true,frame=false, ...  
\>     zoom=3,contourcolor=red,level=-2:0.1:1,dl=0.01):


![images/TugasAplikom5Kridhosari25030630108-029.png](images/TugasAplikom5Kridhosari25030630108-029.png)

Warna 0 memberikan efek pelangi khusus. 


\>plot3d("x^2/(x^2+y^2+1)",color=0,hue=true,grid=10):


![images/TugasAplikom5Kridhosari25030630108-030.png](images/TugasAplikom5Kridhosari25030630108-030.png)

Permukaannya juga bisa transparan. 


\>plot3d("x^2+y^2",\>transparent,grid=10,wirecolor=red):


![images/TugasAplikom5Kridhosari25030630108-031.png](images/TugasAplikom5Kridhosari25030630108-031.png)

# Implicit Plots

Ada juga plot implisit dalam tiga dimensi. Euler menghasilkan potongan
melalui objek. Fitur plot3d mencakup plot implisit. Plot ini
menunjukkan himpunan nol dari sebuah fungsi dalam tiga variabel.


Solusi dari


$$f(x,y,z) = 0$$dapat divisualisasikan dalam potongan yang sejajar dengan bidang x-y-,
x-z-, dan y-z.


* 
implisit=1: potong sejajar dengan bidang y-z

* 
implisit=2: potong sejajar dengan bidang x-z

* 
implisit=4: potong sejajar dengan bidang x-y


Tambahkan nilai-nilai ini, jika Anda mau. Dalam contoh kita plot


$$M = \{ (x,y,z) : x^2+y^3+zy=1 \}$$\>plot3d("x^2+y^3+z\*y-1",r=5,implicit=3):


![images/TugasAplikom5Kridhosari25030630108-034.png](images/TugasAplikom5Kridhosari25030630108-034.png)

\>c=1; d=1;

\>plot3d("((x^2+y^2-c^2)^2+(z^2-1)^2)\*((y^2+z^2-c^2)^2+(x^2-1)^2)\*((z^2+x^2-c^2)^2+(y^2-1)^2)-d",r=2,<frame,\>implicit,\>user): 


![images/TugasAplikom5Kridhosari25030630108-035.png](images/TugasAplikom5Kridhosari25030630108-035.png)

\>plot3d("x^2+y^2+4\*x\*z+z^3",\>implicit,r=2,zoom=2.5):


![images/TugasAplikom5Kridhosari25030630108-036.png](images/TugasAplikom5Kridhosari25030630108-036.png)

# Plotting 3D Data

Sama seperti plot2d, plot3d menerima data. Untuk objek 3D, Anda perlu
menyediakan matriks nilai x-, y-, dan z, atau tiga fungsi atau
ekspresi fx(x,y), fy(x,y), fz(x,y).


$$\gamma(t,s) = (x(t,s),y(t,s),z(t,s))$$Karena x,y,z adalah matriks, kita asumsikan bahwa (t,s) berjalan
melalui grid persegi. Akibatnya, Anda dapat memetakan gambar persegi
panjang di ruang. 


Anda dapat menggunakan bahasa matriks Euler untuk menghasilkan
koordinat secara efektif. 


Dalam contoh berikut, kita menggunakan vektor dengan nilai t dan
vektor kolom dengan nilai s untuk memparameterkan permukaan bola.
Dalam gambar kita dapat menandai wilayah, dalam kasus kita wilayah
polar.


\>t=linspace(0,2pi,180); s=linspace(-pi/2,pi/2,90)'; ...  
\>   x=cos(s)\*cos(t); y=cos(s)\*sin(t); z=sin(s); ...  
\>   plot3d(x,y,z,\>hue, ...  
\>   color=blue,<frame,grid=[10,20], ...  
\>   values=s,contourcolor=red,level=[90°-24°;90°-22°], ...  
\>   scale=1.4,height=50°):


![images/TugasAplikom5Kridhosari25030630108-038.png](images/TugasAplikom5Kridhosari25030630108-038.png)

Berikut adalah contohnya, yaitu graf dari sebuah fungsi.


\>t=-1:0.1:1; s=(-1:0.1:1)'; plot3d(t,s,t\*s,grid=10):


![images/TugasAplikom5Kridhosari25030630108-039.png](images/TugasAplikom5Kridhosari25030630108-039.png)

Namun, kita bisa membuat berbagai jenis permukaan. Di sini adalah
permukaan yang sama sebagai fungsi


$$x = y \, z$$\>plot3d(t\*s,t,s,angle=180°,grid=10):


![images/TugasAplikom5Kridhosari25030630108-041.png](images/TugasAplikom5Kridhosari25030630108-041.png)

Dengan usaha lebih, kami dapat menghasilkan banyak permukaan. 


Dalam contoh berikut kita membuat tampilan berwarna dari bola yang
terdistorsi. Koordinat biasa untuk bola adalah 


$$\gamma(t,s) = (\cos(t)\cos(s),\sin(t)\sin(s),\cos(s))$$dengan


$$0 \le t \le 2\pi, \quad \frac{-\pi}{2} \le s \le \frac{\pi}{2}.$$We distored this with a factor


$$d(t,s) = \frac{\cos(4t)+\cos(8s)}{4}.$$\>t=linspace(0,2pi,320); s=linspace(-pi/2,pi/2,160)'; ...  
\>   d=1+0.2\*(cos(4\*t)+cos(8\*s)); ...  
\>   plot3d(cos(t)\*cos(s)\*d,sin(t)\*cos(s)\*d,sin(s)\*d,hue=1, ...  
\>     light=[1,0,1],frame=0,zoom=5):


![images/TugasAplikom5Kridhosari25030630108-045.png](images/TugasAplikom5Kridhosari25030630108-045.png)

Tentu saja, awan titik juga mungkin. Untuk memplot data titik di
ruang, kita membutuhkan tiga vektor untuk koordinat titik-titik
tersebut.




Gaya-gayanya sama seperti plot2d dengan point=true;


\>n=500;  ...  
\>     plot3d(normal(1,n),normal(1,n),normal(1,n),points=true,style="."):


![images/TugasAplikom5Kridhosari25030630108-046.png](images/TugasAplikom5Kridhosari25030630108-046.png)

Juga memungkinkan untuk memplot kurva dalam 3D. Dalam kasus ini, lebih
mudah untuk menghitung titik-titik kurva terlebih dahulu. Untuk kurva
di bidang kita menggunakan urutan koordinat dan parameter wire=true. 


\>t=linspace(0,8pi,500); ...  
\>   plot3d(sin(t),cos(t),t/10,\>wire,zoom=3):


![images/TugasAplikom5Kridhosari25030630108-047.png](images/TugasAplikom5Kridhosari25030630108-047.png)

\>t=linspace(0,4pi,1000); plot3d(cos(t),sin(t),t/2pi,\>wire, ...  
\>   linewidth=3,wirecolor=blue):


![images/TugasAplikom5Kridhosari25030630108-048.png](images/TugasAplikom5Kridhosari25030630108-048.png)

\>X=cumsum(normal(3,100)); ...  
\>    plot3d(X[1],X[2],X[3],\>anaglyph,\>wire):


![images/TugasAplikom5Kridhosari25030630108-049.png](images/TugasAplikom5Kridhosari25030630108-049.png)

EMT juga bisa membuat plot dalam mode anaglyph. Untuk melihat plot
seperti itu, Anda membutuhkan kacamata merah/sian. 


\> plot3d("x^2+y^3",\>anaglyph,\>contour,angle=30°):


![images/TugasAplikom5Kridhosari25030630108-050.png](images/TugasAplikom5Kridhosari25030630108-050.png)

Seringkali, skema warna spektral digunakan untuk plot. Ini menekankan
tinggi fungsi. 


\>plot3d("x^2\*y^3-y",\>spectral,\>contour,zoom=3.2):


![images/TugasAplikom5Kridhosari25030630108-051.png](images/TugasAplikom5Kridhosari25030630108-051.png)

Euler juga dapat memetakan permukaan yang diparameterkan, ketika
parameternya adalah nilai x-, y-, dan z dari citra grid persegi
panjang di ruang tersebut. 


Untuk demo berikut, kita mengatur parameter u- dan v-, serta
menghasilkan koordinat ruang dari parameter tersebut. 


\>u=linspace(-1,1,10); v=linspace(0,2\*pi,50)'; ...  
\>   X=(3+u\*cos(v/2))\*cos(v); Y=(3+u\*cos(v/2))\*sin(v); Z=u\*sin(v/2); ...  
\>   plot3d(X,Y,Z,\>anaglyph,<frame,\>wire,scale=2.3):


![images/TugasAplikom5Kridhosari25030630108-052.png](images/TugasAplikom5Kridhosari25030630108-052.png)

Ini contoh yang lebih rumit, yang sangat megah dengan kacamata
merah/sian. 


\>u:=linspace(-pi,pi,160); v:=linspace(-pi,pi,400)';  ...  
\>   x:=(4\*(1+.25\*sin(3\*v))+cos(u))\*cos(2\*v); ...  
\>   y:=(4\*(1+.25\*sin(3\*v))+cos(u))\*sin(2\*v); ...  
\>    z=sin(u)+2\*cos(3\*v); ...  
\>   plot3d(x,y,z,frame=0,scale=1.5,hue=1,light=[1,0,-1],zoom=2.8,\>anaglyph):


![images/TugasAplikom5Kridhosari25030630108-053.png](images/TugasAplikom5Kridhosari25030630108-053.png)

# Statistical Plots

Plot bar juga memungkinkan. Untuk ini, kami harus menyediakan 


* 
x: vektor baris dengan n+1 elemen 

* 
y: vektor kolom dengan n+1 elemen 

* 
Z: matriks nilai NXN. 


Z bisa lebih besar, tetapi hanya nilai nxn yang akan digunakan. 


Dalam contoh ini, kita pertama-tama menghitung nilai-nilai tersebut.
Kemudian kita sesuaikan x dan y, sehingga vektor-vektor tersebut
berpusat pada nilai yang digunakan.


\>x=-1:0.1:1; y=x'; z=x^2+y^2; ...  
\>   xa=(x|1.1)-0.05; ya=(y\_1.1)-0.05; ...  
\>   plot3d(xa,ya,z,bar=true):


![images/TugasAplikom5Kridhosari25030630108-054.png](images/TugasAplikom5Kridhosari25030630108-054.png)

Plot permukaan dapat dibagi menjadi dua atau lebih bagian. 


\>x=-1:0.1:1; y=x'; z=x+y; d=zeros(size(x)); ...  
\>   plot3d(x,y,z,disconnect=2:2:20):


![images/TugasAplikom5Kridhosari25030630108-055.png](images/TugasAplikom5Kridhosari25030630108-055.png)

Jika memuat atau menghasilkan matriks data M dari sebuah file dan
perlu memplotnya dalam 3D, Anda dapat menskala matriks ke [-1,1]
dengan scale(M), atau menskala matriks dengan &gt;zscale. Ini dapat
dikombinasikan dengan faktor skala individual yang diterapkan secara
tambahan. 


\>i=1:20; j=i'; ...  
\>   plot3d(i\*j^2+100\*normal(20,20),\>zscale,scale=[1,1,1.5],angle=-40°,zoom=1.8):


![images/TugasAplikom5Kridhosari25030630108-056.png](images/TugasAplikom5Kridhosari25030630108-056.png)

\>Z=intrandom(5,100,6); v=zeros(5,6); ...  
\>   loop 1 to 5; v[#]=getmultiplicities(1:6,Z[#]); end; ...  
\>   columnsplot3d(v',scols=1:5,ccols=[1:5]):


![images/TugasAplikom5Kridhosari25030630108-057.png](images/TugasAplikom5Kridhosari25030630108-057.png)

# Permukaan Benda Putar

\>plot2d("(x^2+y^2-1)^3-x^2\*y^3",r=1.3, ...  
\>   style="#",color=red,<outline, ...  
\>   level=[-2;0],n=100):


![images/TugasAplikom5Kridhosari25030630108-058.png](images/TugasAplikom5Kridhosari25030630108-058.png)

\>ekspresi &= (x^2+y^2-1)^3-x^2\*y^3; $ekspresi


$$\left(y^2+x^2-1\right)^3-x^2\,y^3$$Kita ingin memutar kurva hati mengelilingi sumbu y. Berikut adalah
ekspresi yang mendefinisikan hati:


$$f(x,y)=(x^2+y^2-1)^3-x^2.y^3.$$S2elanjutnya kita mulai


$$x=r.cos(a),\quad y=r.sin(a).$$\>function fr(r,a) &= ekspresi with [x=r\*cos(a),y=r\*sin(a)] | trigreduce; $fr(r,a)


$$\left(r^2-1\right)^3+\frac{\left(\sin \left(5\,a\right)-\sin \left(  3\,a\right)-2\,\sin a\right)\,r^5}{16}$$Ini memungkinkan untuk mendefinisikan fungsi numerik, yang
menyelesaikan untuk r, jika a diberikan. Dengan fungsi tersebut kita
dapat memplot jantung yang diputar sebagai permukaan parametrik. 


\>function map f(a) := bisect("fr",0,2;a); ...  
\>   t=linspace(-pi/2,pi/2,100); r=f(t);  ...  
\>   s=linspace(pi,2pi,100)'; ...  
\>   plot3d(r\*cos(t)\*sin(s),r\*cos(t)\*cos(s),r\*sin(t), ...  
\>   \>hue,<frame,color=red,zoom=4,amb=0,max=0.7,grid=12,height=50°):


![images/TugasAplikom5Kridhosari25030630108-063.png](images/TugasAplikom5Kridhosari25030630108-063.png)

Berikut adalah plot 3D dari gambar di atas yang diputar di sekitar
sumbu z. Kita mendefinisikan fungsi yang menggambarkan objek.


\>function f(x,y,z) ...


    r=x^2+y^2;
    return (r+z^2-1)^3-r*z^3;
     endfunction
</pre>
\>plot3d("f(x,y,z)", ...  
\>   xmin=0,xmax=1.2,ymin=-1.2,ymax=1.2,zmin=-1.2,zmax=1.4, ...  
\>   implicit=1,angle=-30°,zoom=2.5,n=[10,100,60],\>anaglyph):


![images/TugasAplikom5Kridhosari25030630108-064.png](images/TugasAplikom5Kridhosari25030630108-064.png)

# Special 3D Plots

Fungsi plot3d memang menyenangkan untuk dimiliki, tetapi tidak
memenuhi semua kebutuhan. Selain rutinitas yang lebih dasar, Anda juga
bisa mendapatkan plot berbingkai dari objek apa pun yang Anda suka. 


Meskipun Euler bukan program 3D, ia dapat menggabungkan beberapa objek
dasar. Kami mencoba memvisualisasikan paraboloid dan tangennya. 


\>function myplot ...


      y=-1:0.01:1; x=(-1:0.01:1)';
      plot3d(x,y,0.2*(x-0.1)/2,<scale,<frame,>hue, ..
        hues=0.5,>contour,color=orange);
      h=holding(1);
      plot3d(x,y,(x^2+y^2)/2,<scale,<frame,>contour,>hue);
      holding(h);
    endfunction
</pre>
Sekarang framedplot() menyediakan frame, dan mengatur tampilan. 


\>framedplot("myplot",[-1,1,-1,1,0,1],height=0,angle=-30°, ...  
\>     center=[0,0,-0.7],zoom=3):


![images/TugasAplikom5Kridhosari25030630108-065.png](images/TugasAplikom5Kridhosari25030630108-065.png)

\>framedplot("myplot",[0.1,1,0,1,0,1],angle=-45°, ... 

\>center=[0,0,-0.7],zoom=6):


![images/TugasAplikom5Kridhosari25030630108-066.png](images/TugasAplikom5Kridhosari25030630108-066.png)

Dengan cara yang sama, Anda dapat memplot bidang kontur secara manual.
Perlu dicatat bahwa plot3d() secara default mengatur jendela ke
fullwindow(), tetapi plotcontourplane() mengasumsikan hal tersebut.


\>x=-1:0.02:1.1; y=x'; z=x^2-y^4;

\>function myplot (x,y,z) ...  
\>  
<pre class="udf">      zoom(2);
      wi=fullwindow();
      plotcontourplane(x,y,z,level="auto",<scale);
      plot3d(x,y,z,>hue,<scale,>add,color=white,level="thin");
      window(wi);
      reset();
    endfunction
</pre>
\>myplot(x,y,z):


![images/TugasAplikom5Kridhosari25030630108-067.png](images/TugasAplikom5Kridhosari25030630108-067.png)

# Animation

Euler dapat menggunakan frame untuk menghitung animasi terlebih
dahulu.




Salah satu fungsi yang menggunakan teknik ini adalah rotate. Fungsi
ini dapat mengubah sudut pandang dan menggambar ulang plot 3D. Fungsi
ini memanggil addpage() untuk setiap plot baru. Akhirnya, ia
menganimasikan plot-plot tersebut. 


Silakan pelajari sumber rotasi untuk melihat lebih banyak detail.


\>function testplot () := plot3d("x^2+y^3"); ...  
\>   rotate("testplot"); testplot():


![images/TugasAplikom5Kridhosari25030630108-068.png](images/TugasAplikom5Kridhosari25030630108-068.png)

# Menggambar Povray

Dengan bantuan file Euler povray.e, Euler dapat menghasilkan file
Povray. Hasilnya sangat menarik untuk dilihat.


Anda perlu menginstal Povray (32bit or 64bit)dari
  <a href="http://www.povray.org/, dan memasukkan sub-direktori "bin" Povray ke dalam path lingkungan, atau mengatur variabel "defaultpovray" dengan jalur penuh yang mengarah ke "pvengine.exe".">http://www.povray.org/, dan memasukkan sub-direktori "bin" Povray ke dalam path lingkungan, atau mengatur variabel "defaultpovray" dengan jalur penuh yang mengarah ke "pvengine.exe".</a>


Antarmuka Povray dari Euler menghasilkan file Povray di direktori
utama pengguna, dan memanggil Povray untuk mengurai file-file
tersebut. Nama file default adalah current.pov, dan direktori default
adalah eulerhome(), biasanya c:\Users\Username\Euler. Povray
menghasilkan file PNG, yang dapat dimuat oleh Euler ke dalam buku
catatan. Untuk membersihkan file-file ini, gunakan povclear()


Fungsi pov3d memiliki semangat yang sama dengan plot3d. Fungsi ini
dapat menghasilkan grafik dari fungsi f(x,y), atau permukaan dengan
koordinat X,Y,Z dalam matriks, termasuk garis level opsional. Fungsi
ini memulai raytracer secara otomatis, dan memuat adegan ke dalam
Euler notebook. 


Selain pov3d(), ada banyak fungsi yang menghasilkan objek Povray.
Fungsi-fungsi ini mengembalikan string yang berisi kode Povray untuk
objek-objek tersebut. Untuk menggunakan fungsi-fungsi ini, mulai file
Povray dengan povstart(). Kemudian gunakan writeln(...) untuk menulis
objek ke file scene. Terakhir, akhiri file dengan povend(). Secara
default, raytracer akan dimulai, dan PNG akan dimasukkan ke dalam
notebook Euler. 


Fungsi objek memiliki parameter yang disebut "look", yang membutuhkan
string dengan kode Povray untuk tekstur dan finishing objek. Fungsi
povlook() dapat digunakan untuk menghasilkan string ini. Memiliki
parameter untuk warna, transparansi, Phong Shading, dan lain-lain. 


Perlu dicatat bahwa Povray universe memiliki sistem koordinat lain.
Antarmuka ini menerjemahkan semua koordinat ke sistem Povray. Jadi
Anda bisa terus berpikir dalam sistem koordinat Euler dengan z
menunjuk vertikal ke atas, sumbu dan x,y,z dalam arti kanan. 


Anda perlu memuat file povray.


\>load povray;


Make sure, the Povray bin directory is in the path. If it is not edit
the following variable so that it contains the path to the povray
executable.


\>defaultpovray="C:\\Users\\kridh\\Euler\\bin\\pvengine64.exe"


    C:\Users\kridh\Euler\bin\pvengine64.exe

For a first impression, we plot a simple function. The following
command generates a povray file in your user directory, and runs
Povray for ray tracing this file.


If you start the following command, the Povray GUI should open, run
the file, and close automatically. Due to security reasons, you will
be asked, if you want to allow the exe file to run. You can press
cancel to stop further questions. You may have to press OK in the
Povray window to acknowledge the start-up dialog of Povray.


\>plot3d("x^2+y^2",zoom=2):


![images/TugasAplikom5Kridhosari25030630108-069.png](images/TugasAplikom5Kridhosari25030630108-069.png)

\>pov3d("x^2+y^2",zoom=3);


![images/TugasAplikom5Kridhosari25030630108-070.png](images/TugasAplikom5Kridhosari25030630108-070.png)

We can make the function transparent and add another finish. We can
also add level lines to the function plot.


\>pov3d("x^2+y^3",axiscolor=red,angle=-45°,\>anaglyph, ...  
\>    look=povlook(cyan,0.2),level=-1:0.5:1,zoom=3.8);


![images/TugasAplikom5Kridhosari25030630108-071.png](images/TugasAplikom5Kridhosari25030630108-071.png)

\>pov3d("x^2+y^3",axiscolor=red,angle=20°, ... 

\> look=povlook(blue,0.2),level=-1:0.5:1,zoom=3.8); 


![images/TugasAplikom5Kridhosari25030630108-072.png](images/TugasAplikom5Kridhosari25030630108-072.png)

\> 


Kadang-kadang perlu mencegah skala fungsi, dan melakukan skala fungsi
secara manual. 


Kita plot himpunan titik di bidang kompleks, di mana hasil kali jarak
ke 1 dan -1 sama dengan 1.


\>pov3d("((x-1)^2+y^2)\*((x+1)^2+y^2)/40",r=2, ...  
\>     angle=-120°,level=1/40,dlevel=0.005,light=[-1,1,1],height=10°,n=50, ...  
\>     <fscale,zoom=3.8);


![images/TugasAplikom5Kridhosari25030630108-073.png](images/TugasAplikom5Kridhosari25030630108-073.png)

\>pov3d("((x-1)^2+y^2)\*((x+1)^2+y^2)/40",r=1.5, ... 

\> angle=-120°,level=1/40,dlevel=0.005,light=[-1,1,1],height=45°,n=50, ... 

\> <fscale,zoom=3.8); 


![images/TugasAplikom5Kridhosari25030630108-074.png](images/TugasAplikom5Kridhosari25030630108-074.png)

# Plotting with Coordinates

Alih-alih fungsi, kita dapat memetakan dengan koordinat. Seperti dalam
plot3d, kita membutuhkan tiga matriks untuk mendefinisikan objek. 


Dalam contoh kita memutar sebuah fungsi di sekitar sumbu z. 


\>function f(x) := x^3-x+1; ...  
\>   x=-1:0.01:1; t=linspace(0,2pi,50)'; ...  
\>   Z=x; X=cos(t)\*f(x); Y=sin(t)\*f(x); ...  
\>   pov3d(X,Y,Z,angle=40°,look=povlook(red,0.1),height=50°,axis=0,zoom=4,light=[10,5,15]);


![images/TugasAplikom5Kridhosari25030630108-075.png](images/TugasAplikom5Kridhosari25030630108-075.png)

Dalam contoh berikut, kita memplot gelombang yang diredam. Kita
menghasilkan gelombang dengan bahasa matriks Euler. 


Kita juga menunjukkan bagaimana objek tambahan dapat ditambahkan ke
adegan pov3d. Untuk pembuatan objek, lihat contoh berikut. Perlu
dicatat bahwa plot3d menskalakan plot, sehingga sesuai dengan kubus
satuan.


\>r=linspace(0,1,80); phi=linspace(0,2pi,80)'; ...  
\>   x=r\*cos(phi); y=r\*sin(phi); z=exp(-5\*r)\*cos(8\*pi\*r)/3;  ...  
\>   pov3d(x,y,z,zoom=6,axis=0,height=30°,add=povsphere([0.5,0,0.25],0.15,povlook(red)), ...  
\>     w=500,h=300);


![images/TugasAplikom5Kridhosari25030630108-076.png](images/TugasAplikom5Kridhosari25030630108-076.png)

Dengan metode bayangan canggih Povray, sangat sedikit titik yang dapat
menghasilkan permukaan yang sangat halus. Hanya di batas dan bayangan
trik ini bisa menjadi jelas. 


Untuk ini, kita perlu menambahkan vektor normal di setiap titik
matriks. 


\>Z &= x^2\*y^3


    
                                     2  3
                                    x  y
    

Persamaan permukaan adalah [x,y,Z]. Kita hitung dua turunan x dan y
dari ini dan mengambil produk silang sebagai normal. 


\>dx &= diff([x,y,Z],x); dy &= diff([x,y,Z],y);


Kita mendefinisikan normal sebagai hasil kali silang dari
turunan-turunan ini, dan mendefinisikan fungsi koordinat.


\>N &= crossproduct(dx,dy); NX &= N[1]; NY &= N[2]; NZ &= N[3]; N,


    
                                   3       2  2
                           [- 2 x y , - 3 x  y , 1]
    

Kami hanya menggunakan 25 poin. 


\>x=-1:0.5:1; y=x';

\>pov3d(x,y,Z(x,y),angle=10°, ...  
\>     xv=NX(x,y),yv=NY(x,y),zv=NZ(x,y),<shadow);


![images/TugasAplikom5Kridhosari25030630108-077.png](images/TugasAplikom5Kridhosari25030630108-077.png)

Berikut adalah simpul Trefoil yang dibuat oleh A. Busser dalam Povray.
Ada versi yang lebih baik dari ini dalam contoh-contoh tersebut. 


  <a href="Examples\Trefoil Knot.html">Trefoil Knot</a>  

Untuk melihat dengan baik dengan tidak terlalu banyak titik, kita
tambahkan vektor normal di sini. Kita menggunakan Maxima untuk
menghitung normal bagi kita. Pertama, tiga fungsi untuk koordinat
sebagai ekspresi simbolik. 


\>X &= ((4+sin(3\*y))+cos(x))\*cos(2\*y); ...  
\>   Y &= ((4+sin(3\*y))+cos(x))\*sin(2\*y); ...  
\>   Z &= sin(x)+2\*cos(3\*y);


Kemudian dua vektor turunan ke x dan y. 


\>dx &= diff([X,Y,Z],x); dy &= diff([X,Y,Z],y);


Sekarang normal, yang merupakan hasil kali silang dari kedua turunan
tersebut. 


\>dn &= crossproduct(dx,dy);


Sekarang kami mengevaluasi semua ini secara numerik.


\>x:=linspace(-%pi,%pi,40); y:=linspace(-%pi,%pi,100)';


Vektor normal adalah evaluasi dari ekspresi simbolik dn[i] untuk
i=1,2,3. Sintaks untuk ini adalah &amp;"expresssion"(parameter). Ini
adalah alternatif dari metode pada contoh sebelumnya, di mana kita
mendefinisikan ekspresi simbolik NX, NY, NZ terlebih dahulu. 


\>pov3d(X(x,y),Y(x,y),Z(x,y),\>anaglyph,axis=0,zoom=5,w=450,h=350, ...  
\>     <shadow,look=povlook(blue), ...  
\>     xv=&"dn[1]"(x,y), yv=&"dn[2]"(x,y), zv=&"dn[3]"(x,y));


![images/TugasAplikom5Kridhosari25030630108-078.png](images/TugasAplikom5Kridhosari25030630108-078.png)

Kita juga bisa menghasilkan grid dalam 3D. 


\>povstart(zoom=4); ...  
\>   x=-1:0.5:1; r=1-(x+1)^2/6; ...  
\>   t=(0°:30°:360°)'; y=r\*cos(t); z=r\*sin(t); ...  
\>   writeln(povgrid(x,y,z,d=0.02,dballs=0.05)); ...  
\>   povend();


![images/TugasAplikom5Kridhosari25030630108-079.png](images/TugasAplikom5Kridhosari25030630108-079.png)

Dengan povgrid(), kurva dimungkinkan. 


\>povstart(center=[0,0,1],zoom=3.6); ...  
\>   t=linspace(0,2,1000); r=exp(-t); ...  
\>   x=cos(2\*pi\*10\*t)\*r; y=sin(2\*pi\*10\*t)\*r; z=t; ...  
\>   writeln(povgrid(x,y,z,povlook(red))); ...  
\>   writeAxis(0,2,axis=3); ...  
\>   povend();


![images/TugasAplikom5Kridhosari25030630108-080.png](images/TugasAplikom5Kridhosari25030630108-080.png)

# Povray Objects

Di atas, kami menggunakan pov3d untuk memplot permukaan. Antarmuka
povray di Euler juga dapat menghasilkan objek Povray. Objek-objek ini
disimpan sebagai string di Euler, dan perlu ditulis ke file Povray.




Kita mulai output dengan povstart(). 


\>povstart(zoom=4);


Pertama kita mendefinisikan tiga silinder, dan menyimpannya dalam
string di Euler. 


Fungsi povx() dll. hanya mengembalikan vektor [1,0,0], yang dapat
digunakan sebagai gantinya.


\>c1=povcylinder(-povx,povx,1,povlook(red)); ...  
\>   c2=povcylinder(-povy,povy,1,povlook(yellow)); ...  
\>   c3=povcylinder(-povz,povz,1,povlook(blue)); ...  
\>  
String tersebut mengandung kode Povray, yang tidak perlu kita pahami
pada titik itu.


\>c2


    cylinder { &lt;0,0,-1&gt;, &lt;0,0,1&gt;, 1
     texture { pigment { color rgb &lt;0.941176,0.941176,0.392157&gt; }  } 
     finish { ambient 0.2 } 
     }

Seperti yang Anda lihat, kami menambahkan tekstur pada objek dalam
tiga warna berbeda. 


Hal itu dilakukan oleh povlook(), yang mengembalikan string dengan
kode Povray yang relevan. Kita bisa menggunakan warna Euler default,
atau mendefinisikan warna kita sendiri. Kita juga bisa menambahkan
transparansi, atau mengubah cahaya sekitar. 


\>povlook(rgb(0.1,0.2,0.3),0.1,0.5)


     texture { pigment { color rgbf &lt;0.101961,0.2,0.301961,0.1&gt; }  } 
     finish { ambient 0.5 } 
    

Sekarang kita mendefinisikan objek intersection, dan menulis hasilnya
ke file. 


\>writeln(povintersection([c1,c2,c3]));


Perpotongan tiga silinder sulit divisualisasikan, jika Anda belum
pernah melihatnya sebelumnya.


\>povend;


![images/TugasAplikom5Kridhosari25030630108-081.png](images/TugasAplikom5Kridhosari25030630108-081.png)

Fungsi-fungsi berikut menghasilkan fraktal secara rekursif. 


Fungsi pertama menunjukkan bagaimana Euler menangani objek Povray
sederhana. Fungsi povbox() mengembalikan string, berisi koordinat
kotak, tekstur, dan finish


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


![images/TugasAplikom5Kridhosari25030630108-082.png](images/TugasAplikom5Kridhosari25030630108-082.png)

Perbedaan memungkinkan pemutusan satu objek dari objek lain. Seperti
persimpangan, ada bagian dari objek CSG di Povray. 


\>povstart(light=[5,-5,5],fade=10);


Untuk demonstrasi ini, kita mendefinisikan sebuah objek dalam Povray,
bukan menggunakan string di Euler. Definisi langsung ditulis ke file.




Koordinat kotak -1 hanya berarti [-1,-1,-1]. 


\>povdefine("mycube",povbox(-1,1));


Kita dapat menggunakan objek ini di povobject(), yang mengembalikan
string seperti biasa.


\>c1=povobject("mycube",povlook(red));


Kita menghasilkan kubus kedua, lalu memutar dan mengukurannya sedikit.


\>c2=povobject("mycube",povlook(yellow),translate=[1,1,1], ...  
\>     rotate=xrotate(10°)+yrotate(10°), scale=1.2);


Kemudian kita ambil perbedaan dari kedua objek tersebut.


\>writeln(povdifference(c1,c2));


Sekarang tambahkan tiga sumbu.


\>writeAxis(-1.2,1.2,axis=1); ...  
\>   writeAxis(-1.2,1.2,axis=2); ...  
\>   writeAxis(-1.2,1.2,axis=4); ...  
\>   povend();


![images/TugasAplikom5Kridhosari25030630108-083.png](images/TugasAplikom5Kridhosari25030630108-083.png)

# Implicit Functions

Povray dapat memplot himpunan di mana f(x,y,z)=0, sama seperti
parameter implisit dalam plot3d. Namun, hasilnya terlihat jauh lebih
baik. 


Sintaks untuk fungsi-fungsi tersebut sedikit berbeda. Anda tidak dapat
menggunakan output dari ekspresi Maxima atau Euler. 


$$((x^2+y^2-c^2)^2+(z^2-1)^2)*((y^2+z^2-c^2)^2+(x^2-1)^2)*((z^2+x^2-c^2)^2+(y^2-1)^2)=d$$\>load povray;

\>defaultpovray="C:\\Users\\kridh\\Euler\\bin\\pvengine64.exe"


    C:\Users\kridh\Euler\bin\pvengine64.exe

\>\\povstart(angle=70°,height=50°,zoom=4);


    Syntax error in expression, or unfinished expression!
    Error in:
    \povstart(angle=70°,height=50°,zoom=4); ...
    ^

\>c=0.1; d=0.1; ...  
\>   writeln(povsurface("pow(x,2)+pow(y,2)-pow(c,2),2)+pow(pow(z,2)-1,2))\*(pow(pow(y,2)+pow(z,2)-pow(c,2),2)+pow(pow(x,2)-1,2))\*(pow(pow(z,2)+pow(x,2)-pow(c,2),2)+pow(pow(y,2)-1,2))-d",povlook(red))); ...  
\>  
\>povend();


    object {
    isosurface {
    function { pow(x,2)+pow(y,2)-pow(c,2),2)+pow(pow(z,2)-1,2))*(pow(pow(y,2)+pow(z,2)-pow(c,2),2)+pow(pow(x,2)-1,2))*(pow(pow(z,2)+pow(x,2)-pow(c,2),2)+pow(pow(y,2)-1,2))-d }
    max_gradient 5
    open
    contained_by { box { &lt;-1,-1,-1&gt;, &lt;1,1,1&gt;
     } }
     texture { pigment { color rgb &lt;0.564706,0.0627451,0.0627451&gt; }  } 
     finish { ambient 0.2 } 
    }}
    object {
    isosurface {
    function { pow(x,2)+pow(y,2)-pow(c,2),2)+pow(pow(z,2)-1,2))*(pow(pow(y,2)+pow(z,2)-pow(c,2),2)+pow(pow(x,2)-1,2))*(pow(pow(z,2)+pow(x,2)-pow(c,2),2)+pow(pow(y,2)-1,2))-d }
    max_gradient 5
    open
    contained_by { box { &lt;-1,-1,-1&gt;, &lt;1,1,1&gt;
     } }
     texture { pigment { color rgb &lt;0.564706,0.0627451,0.0627451&gt; }  } 
     finish { ambient 0.2 } 
    }}
    object {
    isosurface {
    function { pow(x,2)+pow(y,2)-pow(c,2),2)+pow(pow(z,2)-1,2))*(pow(pow(y,2)+pow(z,2)-pow(c,2),2)+pow(pow(x,2)-1,2))*(pow(pow(z,2)+pow(x,2)-pow(c,2),2)+pow(pow(y,2)-1,2))-d }
    max_gradient 5
    open
    contained_by { box { &lt;-1,-1,-1&gt;, &lt;1,1,1&gt;
     } }
     texture { pigment { color rgb &lt;0.564706,0.0627451,0.0627451&gt; }  } 
     finish { ambient 0.2 } 
    }}
    object {
    isosurface {
    function { pow(x,2)+pow(y,2)-pow(c,2),2)+pow(pow(z,2)-1,2))*(pow(pow(y,2)+pow(z,2)-pow(c,2),2)+pow(pow(x,2)-1,2))*(pow(pow(z,2)+pow(x,2)-pow(c,2),2)+pow(pow(y,2)-1,2))-d }
    max_gradient 5
    open
    contained_by { box { &lt;-1,-1,-1&gt;, &lt;1,1,1&gt;
     } }
     texture { pigment { color rgb &lt;0.564706,0.0627451,0.0627451&gt; }  } 
     finish { ambient 0.2 } 
    }}

![images/TugasAplikom5Kridhosari25030630108-085.png](images/TugasAplikom5Kridhosari25030630108-085.png)

\>povstart(angle=25°,height=10°); 

\>writeln(povsurface("pow(x,2)+pow(y,2)\*pow(z,2)-1",povlook(blue),povbox(-2,2,"")));

\>povend();


![images/TugasAplikom5Kridhosari25030630108-086.png](images/TugasAplikom5Kridhosari25030630108-086.png)

\>povstart(angle=70°,height=50°,zoom=4);


Create the implicit surface. Note the different syntax in the
expression.


\>writeln(povsurface("pow(x,2)\*y-pow(y,3)-pow(z,2)",povlook(green))); ...  
\>   writeAxes(); ...  
\>   povend();


![images/TugasAplikom5Kridhosari25030630108-087.png](images/TugasAplikom5Kridhosari25030630108-087.png)

# Mesh Object

Dalam contoh ini, kami menunjukkan cara membuat objek mesh, dan
menggambarnya dengan informasi tambahan. 


Kami suka memaksimalkan xy dalam kondisi x+y=1 dan menunjukkan
sentuhan tangensial dari garis level.


\>povstart(angle=-10°,center=[0.5,0.5,0.5],zoom=7);


Kita tidak dapat menyimpan objek dalam string seperti sebelumnya,
karena terlalu besar. Jadi kita mendefinisikan objek dalam file Povray
menggunakan declare. Fungsi povtriangle() melakukan ini secara
otomatis. Fungsi ini dapat menerima vektor normal seperti pov3d(). 


Berikut ini mendefinisikan objek mesh, dan langsung menulisnya ke
dalam file. 


\>x=0:0.02:1; y=x'; z=x\*y; vx=-y; vy=-x; vz=1;

\>mesh=povtriangles(x,y,z,"",vx,vy,vz);


Sekarang kita mendefinisikan dua cakram, yang akan dipotong dengan
permukaan. 


\>cl=povdisc([0.5,0.5,0],[1,1,0],2); ...  
\>   ll=povdisc([0,0,1/4],[0,0,1],2);


Tulis permukaan dikurangi dua cakram. 


\>writeln(povdifference(mesh,povunion([cl,ll]),povlook(green)));


Tulis dua persimpangan. 


\>writeln(povintersection([mesh,cl],povlook(red))); ...  
\>   writeln(povintersection([mesh,ll],povlook(gray)));


Tulis satu titik maksimal. 


\>writeln(povpoint([1/2,1/2,1/4],povlook(gray),size=2\*defaultpointsize));


Tambahkan sumbu dan selesaikan.


\>writeAxes(0,1,0,1,0,1,d=0.015); ...  
\>   povend();


![images/TugasAplikom5Kridhosari25030630108-088.png](images/TugasAplikom5Kridhosari25030630108-088.png)

# Anaglyphs in Povray

Untuk menghasilkan anaglifnya untuk kacamata merah/sian, Povray harus
berjalan dua kali dari posisi kamera yang berbeda. Ia menghasilkan dua
file Povray dan dua file PNG, yang dimuat dengan fungsi
loadanaglyph().




Tentu saja, Anda membutuhkan kacamata merah/sian untuk melihat contoh 


berikut dengan benar. 


Fungsi pov3d() memiliki saklar sederhana untuk 


menghasilkan anaglyph. 


\>pov3d("-exp(-x^2-y^2)/2",r=2,height=45°,\>anaglyph, ...  
\>     center=[0,0,0.5],zoom=3.5);


![images/TugasAplikom5Kridhosari25030630108-089.png](images/TugasAplikom5Kridhosari25030630108-089.png)

Jika Anda membuat scene dengan objek, Anda perlu memasukkan generasi
scene ke dalam fungsi, dan menjalankannya dua kali dengan nilai
berbeda untuk parameter anaglyph.


\>function myscene ...


      s=povsphere(povc,1);
      cl=povcylinder(-povz,povz,0.5);
      clx=povobject(cl,rotate=xrotate(90°));
      cly=povobject(cl,rotate=yrotate(90°));
      c=povbox([-1,-1,0],1);
      un=povunion([cl,clx,cly,c]);
      obj=povdifference(s,un,povlook(red));
      writeln(obj);
      writeAxes();
    endfunction
</pre>
The function povanaglyph() does all this. The parameters are like in
povstart() and povend() combined.


\>povanaglyph("myscene",zoom=4.5);


![images/TugasAplikom5Kridhosari25030630108-090.png](images/TugasAplikom5Kridhosari25030630108-090.png)

\>load povray;

\>defaultpovray="C:\\Users\\kridh\\Euler\\bin\\pvengine64.exe"


    C:\Users\kridh\Euler\bin\pvengine64.exe

# Defining own Objects

Antarmuka povray Euler berisi banyak objek. Tapi Anda tidak terbatas
pada objek-objek tersebut. Anda bisa membuat objek sendiri, yang
menggabungkan objek lain, atau benar-benar objek baru. 


Kita mendemonstrasikan sebuah torus. Perintah Povray untuk ini adalah
"torus". Jadi kita mengembalikan string dengan perintah ini dan
parameternya. Perlu dicatat bahwa torus selalu berada di pusat asal. 


\>function povdonat (r1,r2,look="") ...


      return "torus {"+r1+","+r2+look+"}";
    endfunction
</pre>
Ini adalah torus pertama kita. 


\>t1=povdonat(0.8,0.2)


    torus {0.8,0.2}

Mari kita gunakan objek ini untuk membuat torus kedua, yang
diterjemahkan dan diputar.


\>t2=povobject(t1,rotate=xrotate(90°),translate=[0.8,0,0])


    object { torus {0.8,0.2}
     rotate 90 *x 
     translate &lt;0.8,0,0&gt;
     }

Sekarang kita tempatkan benda-benda ini ke dalam sebuah adegan. Untuk
penampilan, kita gunakan Phong Shading. 


\>povstart(center=[0.4,0,0],angle=0°,zoom=3.8,aspect=1.5); ...  
\>   writeln(povobject(t1,povlook(green,phong=1))); ...  
\>   writeln(povobject(t2,povlook(green,phong=1))); ...  
\>  
 &gt;povend();  

memanggil program Povray. Namun, jika terjadi kesalahan, error
tersebut tidak ditampilkan. Oleh karena itu, Anda harus menggunakan 


 &gt;povend(&lt;exit);  

jika ada yang tidak berhasil. Ini akan membuat jendela Povray terbuka.


\>povend(h=320,w=480);


![images/TugasAplikom5Kridhosari25030630108-091.png](images/TugasAplikom5Kridhosari25030630108-091.png)

Berikut adalah contoh yang lebih rumit. Kami menyelesaikan 


$$Ax \le b, \quad x \ge 0, \quad c.x \to \text{Max.}$$dan menunjukkan titik-titik yang layak serta optimum dalam plot 


\>A=[10,8,4;5,6,8;6,3,2;9,5,6];

\>b=[10,10,10,10]';

\>c=[1,1,1];


Pertama, mari kita periksa apakah contoh ini memiliki solusi sama
sekali.


\>x=simplex(A,b,c,\>max,\>check)'


    [0,  1,  0.5]

Ya, memang begitu. 


Selanjutnya kita definisikan dua objek. Yang pertama adalah bidang


$$a \cdot x \le b$$\>function oneplane (a,b,look="") ...


      return povplane(a,b,look)
    endfunction
</pre>
Kemudian kita mendefinisikan irisan semua ruang setengah dan sebuah
kubus. 


\>function adm (A, b, r, look="") ...


      ol=[];
      loop 1 to rows(A); ol=ol|oneplane(A[#],b[#]); end;
      ol=ol|povbox([0,0,0],[r,r,r]);
      return povintersection(ol,look);
    endfunction
</pre>
Sekarang kita bisa merencanakan adegannya. 


\>povstart(angle=120°,center=[0.5,0.5,0.5],zoom=3.5); ...  
\>   writeln(adm(A,b,2,povlook(green,0.4))); ...  
\>   writeAxes(0,1.3,0,1.6,0,1.5); ...  
\>  
Berikut adalah lingkaran di sekitar optimum. 


\>writeln(povintersection([povsphere(x,0.5),povplane(c,c.x')], ...  
\>     povlook(red,0.9)));


Dan kesalahan arah optimum. 


\>writeln(povarrow(x,c\*0.5,povlook(red)));


We add text to the screen. Text is just a 3D object. We need to place
and turn it according to our view.


\> writeln(povtext("Linear Problem",[0,0.2,1.3],size=0.05,rotate=5°)); ...  
\>   povend();


![images/TugasAplikom5Kridhosari25030630108-094.png](images/TugasAplikom5Kridhosari25030630108-094.png)

# More Examples

You can find some more examples for Povray in Euler in the following
files.


  <a href="Examples/Dandelin Spheres.html">Examples/Dandelin Spheres</a>  

  <a href="Examples/Donat Math.html">Examples/Donat Math</a>  

  <a href="Examples/Trefoil Knot.html">Examples/Trefoil Knot</a>  

  <a href="Examples/Optimization by Affine Scaling.html">Examples/Optimization by Affine Scaling</a>  

# Latihan Tambahan 

## Contoh 1 (Kalkulus): Paraboloid Terbuka Ke Bawah  

Soal: Gambarkan permukaan fungsi berikut pada domain 


$$-3 <= x,y <= 3 \cdot z = 4 - x^2 - y^2 $$

Penyelesaian EMT: 


\>plot3d("4-x^2-y^2",a=-3,b=3,c=-3,d=3,n=80,\>spectral,\>contour): 


![images/TugasAplikom5Kridhosari25030630108-096.png](images/TugasAplikom5Kridhosari25030630108-096.png)

Catatan hasil: Permukaan berbentuk paraboloid melingkar yang terbuka
ke bawah. Titik puncaknya berada di (0,0,4), karena nilai maksimum
fungsi terjadi saat x=0 dan y=0. Ketika jarak dari titik asal pada
bidang xy membesar, nilai z semakin kecil. 


## Contoh 2 (Trigonometri): Permukaan Gelombang 

Soal: Gambarkan permukaan fungsi trigonometri berikut pada 


$$0 <= x,y <= 2\pi \cdot z = sin(x) + cos(y) $$

Penyelesaian EMT: 


\>plot3d("sin(x)+cos(y)",0,2pi,0,2pi,n=100,\>spectral,\>contour): 


![images/TugasAplikom5Kridhosari25030630108-098.png](images/TugasAplikom5Kridhosari25030630108-098.png)

Catatan hasil: Permukaan bergelombang dan periodik pada kedua arah.
Komponen sin(x) menghasilkan gelombang sepanjang sumbu x, sedangkan
cos(y) menghasilkan gelombang sepanjang sumbu y. Nilai fungsi berada
antara -2 dan 2.


## Contoh 3 (Aljabar): Permukaan Bola

Soal: Visualisasikan permukaan bola berpusat di titik asal dengan
jari-jari 3.


$$x^2 + y^2 + z^2 = 9$$Penyelesaian EMT (permukaan implisit):


\>plot3d("x^2+y^2+z^2-9",r=3,implicit=7,zoom=3): 


![images/TugasAplikom5Kridhosari25030630108-100.png](images/TugasAplikom5Kridhosari25030630108-100.png)

Catatan hasil: Himpunan solusi membentuk bola berjari-jari 3 dan
berpusat di (0,0,0). Persamaan ditulis sebagai F(x,y,z)=0 sehingga
digunakan mode implicit. Nilai 7 menggabungkan arah pemotongan 1, 2,
dan 4 menurut dokumentasi EMT. 


## Contoh 4 (Kalkulus): Permukaan Pelana 

Soal: Gambarkan grafik fungsi 


$$z=x^2-y^2 $$

pada domain 


$$-2 <= x,y <= 2 \cdot z = x2 - y2 $$Penyelesaian EMT:


\>plot3d("x^2-y^2",-2,2,-2,2,n=80,\>spectral,\>contour): 


![images/TugasAplikom5Kridhosari25030630108-103.png](images/TugasAplikom5Kridhosari25030630108-103.png)

Catatan hasil: Permukaan berbentuk pelana (paraboloid hiperbolik).
Sepanjang sumbu x, penampangnya membuka ke atas, sedangkan sepanjang
sumbu y penampangnya membuka ke bawah. Titik (0,0,0) merupakan titik
pelana, bukan maksimum atau minimum lokal.


## Contoh 5 (Geometri Analitik): Kerucut

Gambarkan permukaan kerucut yang memenuhi


$$z^2=x^2+y^2$$

pada rentang koordinat -2 sampai 


$$2 \cdot z^2 = x^2 + y^2$$Penyelesaian EMT:


\>plot3d("z^2-x^2-y^2",r=2,implicit=7,zoom=3): 


![images/TugasAplikom5Kridhosari25030630108-106.png](images/TugasAplikom5Kridhosari25030630108-106.png)

Catatan hasil: Permukaan terdiri atas dua bagian kerucut yang bertemu
di titik puncak (0,0,0). Bagian atas memiliki z positif dan bagian
bawah memiliki z negatif.


