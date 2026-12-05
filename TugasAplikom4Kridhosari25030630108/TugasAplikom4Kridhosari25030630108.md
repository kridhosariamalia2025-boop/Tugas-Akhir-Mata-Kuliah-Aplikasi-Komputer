# Menggambar Grafik 2D dengan EMT
Notebook ini menjelaskan tentang cara menggambar berbagaikurva dan
grafik 2D dengan software EMT. EMT menyediakan fungsi plot2d() untuk
menggambar berbagai kurva dan grafik dua dimensi (2D).


## Basic Plots

Ada fungsi plot yang sangat dasar. Ada koordinat layar, yang selalu
berkisar dari 0 hingga 1024 di setiap sumbu, tidak peduli apakah layar
berbentuk persegi atau tidak. Ada koordinat plot, yang dapat diatur
dengan setplot(). Pemetaan antar koordinat tergantung pada jendela
plot saat ini. Misalnya, shrinkwindow() default menyisakan ruang untuk
label sumbu dan judul plot. 


Dalam contoh ini, kita hanya menggambar beberapa garis acak dengan
berbagai warna. Untuk detail tentang fungsi-fungsi ini, pelajari
fungsi inti EMT. 


\>clg; // clear screen

\>window(0,0,1024,1024); // use all of the window

\>setplot(0,1,0,1); // set plot coordinates

\>hold on; // start overwrite mode

\>n=100; X=random(n,2); Y=random(n,2);  // get random points

\>colors=rgb(random(n),random(n),random(n)); // get random colors

\>loop 1 to n; color(colors[#]); plot(X[#],Y[#]); end; // plot

\>hold off; // end overwrite mode

\>insimg; // insert to notebook


![images/TugasAplikom4Kridhosari25030630108-001.png](images/TugasAplikom4Kridhosari25030630108-001.png)

\>reset;


Perlu untuk menahan grafik, karena perintah plot() akan membersihkan
jendela plot.


Untuk membersihkan semua yang telah kami lakukan, kami menggunakan
reset(). 


Untuk menampilkan gambar hasil plot di layar notebook, perintah
plot2d() dapat diakhiri dengan titik dua (:). Cara lain adalah
perintah plot2d() diakhiri dengan titik koma (;), kemudian menggunakan
perintah insimg() untuk menampilkan gambar hasil plot.


Sebagai contoh lain, kita menggambar plot sebagai inset di plot lain.
Ini dilakukan dengan mendefinisikan jendela plot yang lebih kecil.
Perlu dicatat bahwa jendela ini tidak menyediakan ruang untuk label
sumbu di luar jendela plot. Kita harus menambahkan margin sesuai
kebutuhan. Perlu dicatat bahwa kita menyimpan dan mengembalikan
jendela penuh, dan menahan plot saat ini saat kita plot inset. 


\>plot2d("x^3-x");

\>xw=200; yw=100; ww=300; hw=300;

\>ow=window();

\>window(xw,yw,xw+ww,yw+hw);

\>hold on;

\>barclear(xw-50,yw-10,ww+60,ww+60);

\>plot2d("x^4-x",grid=6):


![images/TugasAplikom4Kridhosari25030630108-002.png](images/TugasAplikom4Kridhosari25030630108-002.png)

\>hold off;

\>window(ow);


Plot dengan beberapa figur dicapai dengan cara yang sama. Ada fungsi
utility figure() untuk ini.


## Plot Aspect

Plot default menggunakan jendela plot persegi. Anda dapat mengubahnya
dengan fungsi aspect(). Jangan lupa untuk mereset aspek nanti. Anda
juga dapat mengubah default ini di menu dengan "Set Aspect" ke rasio
aspek tertentu atau ke ukuran jendela grafik saat ini. 


Tapi Anda juga bisa mengubahnya untuk satu plot. Untuk ini, ukuran
area plot saat ini diubah, dan jendela diatur agar label memiliki
ruang yang cukup.


\>aspect(2); // rasio panjang dan lebar 2:1

\>plot2d(["sin(x)","cos(x)"],0,2pi):


![images/TugasAplikom4Kridhosari25030630108-003.png](images/TugasAplikom4Kridhosari25030630108-003.png)

\>aspect();

\>reset;


Fungsi reset() mengembalikan default plot termasuk rasio aspek. 


# 2D Plots in Euler

EMT Math Toolbox memiliki plot dalam 2D, baik untuk data maupun
fungsi. EMT menggunakan fungsi plot2d. 


Fungsi ini dapat memplot fungsi dan data. 


Dimungkinkan untuk memetakan di Maxima menggunakan Gnuplot atau di 


Python menggunakan Math Plot Lib. Euler dapat memetakan plot 2D dari 


- ekspresi


- functions, variables, or parameterized curves,


- vectors of x-y-values,


- clouds of points in the plane,


- implicit curves with levels or level regions.


- Complex function


Gaya plot mencakup berbagai gaya untuk garis dan titik, plot bar, dan
plot berarwah. 


# Plot Ekspresi atau Variabel

A single expression in "x" (e.g. "4*x^2") or the name of a function
Satu ekspresi dalam "x" (misalnya "4*x^2") atau nama sebuah fungsi
(misalnya "f") menghasilkan grafik dari fungsi tersebut. 


Berikut adalah contoh paling dasar, yang menggunakan rentang default
dan mengatur rentang y yang tepat agar sesuai dengan plot fungsi. 


Catatan: Jika Anda mengakhiri baris perintah dengan titik dua ":",
plot akan dimasukkan ke dalam jendela teks. Jika tidak, tekan TAB
untuk melihat plot jika jendela plot tertutup. 


\>plot2d("x^2"):


![images/TugasAplikom4Kridhosari25030630108-004.png](images/TugasAplikom4Kridhosari25030630108-004.png)

\>aspect(1.5); plot2d("x^3-x"):


![images/TugasAplikom4Kridhosari25030630108-005.png](images/TugasAplikom4Kridhosari25030630108-005.png)

\>a:=5.6; plot2d("exp(-a\*x^2)/a"); insimg(30); // menampilkan gambar hasil plot setinggi 25 baris


![images/TugasAplikom4Kridhosari25030630108-006.png](images/TugasAplikom4Kridhosari25030630108-006.png)

Dari beberapa contoh sebelumnya Anda dapat melihat bahwa aslinya
gambar plot menggunakan sumbu X dengan rentang nilai dari -2 sampai
dengan 2. Untuk mengubah rentang nilai X dan Y, Anda dapat menambahkan
nilai-nilai batas X (dan Y) di belakang ekspresi yang digambar. 


Rentang plot diatur dengan parameter yang ditetapkan berikut 


* 
a,b: x-range (default -2,2)

* 
c,d: y-range (default: scale with values)

* 
r: alternatively a radius around the plot center

* 
cx,cy: the coordinates of the plot center (default 0,0)


\>plot2d("x^3-x",-1,2):


![images/TugasAplikom4Kridhosari25030630108-007.png](images/TugasAplikom4Kridhosari25030630108-007.png)

\>plot2d("sin(x)",-2\*pi,2\*pi): // plot sin(x) pada interval [-2pi, 2pi]


![images/TugasAplikom4Kridhosari25030630108-008.png](images/TugasAplikom4Kridhosari25030630108-008.png)

\>plot2d("cos(x)","sin(3\*x)",xmin=0,xmax=2pi):


![images/TugasAplikom4Kridhosari25030630108-009.png](images/TugasAplikom4Kridhosari25030630108-009.png)

Alternatif untuk titik dua adalah perintah insigg(baris), yang
menyisipkan plot yang menempati sejumlah baris teks tertentu.


Di opsi, plot dapat diatur agar muncul 


* 
in a separate resizable window,

* 
in the notebook window.


Lebih banyak gaya bisa dicapai dengan perintah plot tertentu. 


Bagaimanapun, tekan tombol tabulator untuk melihat plot, jika
tersembunyi.


Untuk membagi jendela menjadi beberapa plot, gunakan perintah
figure(). Dalam contoh, kita memplot x^1 menjadi x^4 menjadi 4 bagian
jendela. Figure(0) mengatur ulang jendela default.


\>reset;

\>figure(2,2); ...  
\>   for n=1 to 4; figure(n); plot2d("x^"+n); end; ...  
\>   figure(0):


![images/TugasAplikom4Kridhosari25030630108-010.png](images/TugasAplikom4Kridhosari25030630108-010.png)

Di plot2d(), tersedia gaya alternatif dengan grid=x. Untuk gambaran
umum, kami menampilkan berbagai gaya grid dalam satu gambar (lihat di
bawah untuk perintah figure(). Gaya grid=0 tidak termasuk. Tidak
menampilkan grid dan tidak ada frame.


\>figure(3,3); ...  
\>   for k=1:9; figure(k); plot2d("x^3-x",-2,1,grid=k); end; ...  
\>   figure(0):


![images/TugasAplikom4Kridhosari25030630108-011.png](images/TugasAplikom4Kridhosari25030630108-011.png)

Jika argumen pada `plot2d()` berupa sebuah ekspresi yang diikuti oleh
empat bilangan, maka keempat bilangan tersebut menentukan rentang
sumbu x dan sumbu y pada grafik.


Sebagai alternatif, nilai a, b, c, dan d dapat ditentukan sebagai
parameter yang diberi nilai, seperti `a=...`, dan seterusnya.


Pada contoh berikut, kita mengubah gaya kisi (grid), menambahkan
label, serta menggunakan label vertikal pada sumbu y.


\>aspect(1.5); plot2d("sin(x)",0,2pi,-1.2,1.2,grid=3,xl="x",yl="sin(x)"):


![images/TugasAplikom4Kridhosari25030630108-012.png](images/TugasAplikom4Kridhosari25030630108-012.png)

\>plot2d("sin(x)+cos(2\*x)",0,4pi):


![images/TugasAplikom4Kridhosari25030630108-013.png](images/TugasAplikom4Kridhosari25030630108-013.png)

Gambar yang dihasilkan dengan memasukkan plot ke jendela teks disimpan
di direktori yang sama dengan buku catatan, secara default dalam
subdirektori bernama "images". Gambar ini juga digunakan oleh ekspor
HTML. 


Anda cukup menandai gambar apa pun dan menyalinnya ke clipboard dengan
Ctrl-C. Tentu saja, Anda juga dapat mengekspor grafik saat ini dengan
fungsi di menu File. 


Fungsi atau ekspresi dalam plot2d dievaluasi secara adaptif. Untuk
kecepatan lebih, matikan plot adaptif dengan &lt;adaptif dan tentukan
jumlah subinterval dengan n=... Ini seharusnya diperlukan hanya dalam 


kasus yang jarang. 


\>plot2d("sign(x)\*exp(-x^2)",-1,1,<adaptive,n=10000):


![images/TugasAplikom4Kridhosari25030630108-014.png](images/TugasAplikom4Kridhosari25030630108-014.png)

\>plot2d("x^x",r=1.2,cx=1,cy=1):


![images/TugasAplikom4Kridhosari25030630108-015.png](images/TugasAplikom4Kridhosari25030630108-015.png)

Perlu dicatat bahwa x^x tidak didefinisikan untuk x&lt;=0. Fungsi plot2d
menangkap kesalahan ini, dan mulai memaparkan segera setelah fungsi
didefinisikan. Ini berlaku untuk semua fungsi yang mengembalikan NAN
di luar rentang definisinya. 


\>plot2d("log(x)",-0.1,2):


![images/TugasAplikom4Kridhosari25030630108-016.png](images/TugasAplikom4Kridhosari25030630108-016.png)

Parameter square=true (atau &gt;square) secara otomatis memilih rentang y
sehingga hasilnya adalah jendela plot persegi. Perlu dicatat bahwa
secara default, Euler menggunakan spasi persegi di dalam jendela plot.


\>plot2d("x^3-x",\>square):


![images/TugasAplikom4Kridhosari25030630108-017.png](images/TugasAplikom4Kridhosari25030630108-017.png)

\>plot2d(''integrate("sin(x)\*exp(-x^2)",0,x)'',0,2): // plot integral


![images/TugasAplikom4Kridhosari25030630108-018.png](images/TugasAplikom4Kridhosari25030630108-018.png)

Jika Anda membutuhkan ruang lebih untuk label sumbu y, gunakan
perintah `shrinkwindow()` dengan parameter `smaller` yang lebih kecil,
atau tetapkan nilai positif untuk parameter `"smaller"` pada
`plot2d()`.


\>plot2d("gamma(x)",1,10,yl="y-values",smaller=6,<vertical):


![images/TugasAplikom4Kridhosari25030630108-019.png](images/TugasAplikom4Kridhosari25030630108-019.png)

Ekspresi simbolik juga dapat digunakan, karena disimpan sebagai
ekspresi string sederhana. 


\>x=linspace(0,2pi,1000); plot2d(sin(5x),cos(7x)):


![images/TugasAplikom4Kridhosari25030630108-020.png](images/TugasAplikom4Kridhosari25030630108-020.png)

\>a:=5.6; expr &= exp(-a\*x^2)/a; // define expression

\>plot2d(expr,-2,2): // plot from -2 to 2


![images/TugasAplikom4Kridhosari25030630108-021.png](images/TugasAplikom4Kridhosari25030630108-021.png)

\>plot2d(expr,r=1,thickness=2): // plot in a square around (0,0)


![images/TugasAplikom4Kridhosari25030630108-022.png](images/TugasAplikom4Kridhosari25030630108-022.png)

\>plot2d(&diff(expr,x),\>add,style="--",color=red): // add another plot


![images/TugasAplikom4Kridhosari25030630108-023.png](images/TugasAplikom4Kridhosari25030630108-023.png)

\>plot2d(&diff(expr,x,2),a=-2,b=2,c=-2,d=1): // plot in rectangle


![images/TugasAplikom4Kridhosari25030630108-024.png](images/TugasAplikom4Kridhosari25030630108-024.png)

\>plot2d(&diff(expr,x),a=-2,b=2,\>square): // keep plot square


![images/TugasAplikom4Kridhosari25030630108-025.png](images/TugasAplikom4Kridhosari25030630108-025.png)

\>plot2d("x^2",0,1,steps=1,color=red,n=10):


![images/TugasAplikom4Kridhosari25030630108-026.png](images/TugasAplikom4Kridhosari25030630108-026.png)

\>plot2d("x^2",\>add,steps=2,color=blue,n=10):


![images/TugasAplikom4Kridhosari25030630108-027.png](images/TugasAplikom4Kridhosari25030630108-027.png)

# Fungsi dalam satu Parameter

Fungsi plotting terpenting untuk plot planar adalah plot2d(). Fungsi
ini diimplementasikan dalam bahasa Euler dalam file "plot.e", yang
dimuat di awal program.




Berikut beberapa contoh menggunakan fungsi. Seperti biasa dalam EMT,
fungsi yang bekerja untuk fungsi lain atau ex-presi, Anda dapat
mengirimkan parameter tambahan (selain x) yang bukan variabel global
ke fungsi dengan parameter titik koma atau dengan koleksi panggilan. 


\>function f(x,a) := x^2/a+a\*x^2-x; // define a function

\>a=0.3; plot2d("f",0,1;a): // plot with a=0.3


![images/TugasAplikom4Kridhosari25030630108-028.png](images/TugasAplikom4Kridhosari25030630108-028.png)

\>plot2d("f",0,1;0.4): // plot with a=0.4


![images/TugasAplikom4Kridhosari25030630108-029.png](images/TugasAplikom4Kridhosari25030630108-029.png)

\>plot2d({{"f",0.2}},0,1): // plot with a=0.2


![images/TugasAplikom4Kridhosari25030630108-030.png](images/TugasAplikom4Kridhosari25030630108-030.png)

\>plot2d({{"f(x,b)",b=0.1}},0,1): // plot with 0.1


![images/TugasAplikom4Kridhosari25030630108-031.png](images/TugasAplikom4Kridhosari25030630108-031.png)

\>function f(x) := x^3-x; ...  
\>   plot2d("f",r=1):


![images/TugasAplikom4Kridhosari25030630108-032.png](images/TugasAplikom4Kridhosari25030630108-032.png)

Berikut adalah ringkasan fungsi yang diterima 


* 
Ekspresi atau ekspresi simbolik dalam x 

* 
fungsi atau fungsi simbolik dengan nama "f" 

* 
fungsi simbolik hanya dengan nama f 


Fungsi plot2d() juga menerima fungsi simbolik. Untuk fungsi simbolik,
nama saja sudah berfungsi.


\>function f(x) &= diff(x^x,x)


    
                                x
                               x  (log(x) + 1)
    

\>plot2d(f,0,2):


![images/TugasAplikom4Kridhosari25030630108-033.png](images/TugasAplikom4Kridhosari25030630108-033.png)

Tentu saja, untuk ekspresi atau ekspresi simbolik, nama variabel sudah
cukup untuk memplotkannya.


\>expr &= sin(x)\*exp(-x)


    
                                  - x
                                 E    sin(x)
    

\>plot2d(expr,0,3pi):


![images/TugasAplikom4Kridhosari25030630108-034.png](images/TugasAplikom4Kridhosari25030630108-034.png)

\>function f(x) &= x^x;

\>plot2d(f,r=1,cx=1,cy=1,color=blue,thickness=2);

\>plot2d(&diff(f(x),x),\>add,color=red,style="-.-"):


![images/TugasAplikom4Kridhosari25030630108-035.png](images/TugasAplikom4Kridhosari25030630108-035.png)

For the line style there are various options.


* 
style="...". Select from "-", "--", "-.", ".", ".-.", "-.-".

* 
color: See below for colors.

* 
thickness: Default is 1.


Colors can be selected as one of the default colors, or as an RGB
color.


* 
0..15: the default color indices.

* 
color constants: white, black, red, green, blue, cyan, olive,
* lightgray, gray, darkgray, orange, lightgreen, turquoise, lightblue,
* lightorange, yellow

* 
rgb(red,green,blue): parameters are reals in [0,1].


\>plot2d("exp(-x^2)",r=2,color=red,thickness=3,style="--"):


![images/TugasAplikom4Kridhosari25030630108-036.png](images/TugasAplikom4Kridhosari25030630108-036.png)

Here is a view of the predefined colors of EMT.


\>aspect(2); columnsplot(ones(1,16),lab=0:15,grid=0,color=0:15):


![images/TugasAplikom4Kridhosari25030630108-037.png](images/TugasAplikom4Kridhosari25030630108-037.png)

Tapi kamu bisa pakai warna apa saja. 


\>columnsplot(ones(1,16),grid=0,color=rgb(0,0,linspace(0,1,15))):


![images/TugasAplikom4Kridhosari25030630108-038.png](images/TugasAplikom4Kridhosari25030630108-038.png)

# Menggambar Beberapa Kurva pada bidang koordinat yang sama

Memplot lebih dari satu fungsi (beberapa fungsi) ke dalam satu jendela
dapat dilakukan dengan berbagai cara. Salah satu methos menggunakan
&gt;add untuk beberapa panggilan plot2d secara keseluruhan, kecuali
panggilan pertama. Kita sudah menggunakan fitur ini dalam contoh di
atas. 


\>aspect(); plot2d("cos(x)",r=2,grid=6); plot2d("x",style=".",\>add):


![images/TugasAplikom4Kridhosari25030630108-039.png](images/TugasAplikom4Kridhosari25030630108-039.png)

\>aspect(1.5); plot2d("sin(x)",0,2pi); plot2d("cos(x)",color=blue,style="--",\>add):


![images/TugasAplikom4Kridhosari25030630108-040.png](images/TugasAplikom4Kridhosari25030630108-040.png)

Salah satu kegunaan &gt;add adalah untuk menambahkan titik pada kurva.


\>plot2d("sin(x)",0,pi); plot2d(2,sin(2),\>points,\>add):


![images/TugasAplikom4Kridhosari25030630108-041.png](images/TugasAplikom4Kridhosari25030630108-041.png)

Kita menambahkan titik perpotongan dengan label (di posisi "cl" untuk
tengah kiri), dan memasukkan hasilnya ke dalam buku catatan. Kita juga
menambahkan judul ke plot. 


\>plot2d(["cos(x)","x"],r=1.1,cx=0.5,cy=0.5, ...  
\>     color=[black,blue],style=["-","."], ...  
\>     grid=1);

\>x0=solve("cos(x)-x",1);  ...  
\>     plot2d(x0,x0,\>points,\>add,title="Intersection Demo");  ...  
\>     label("cos(x) = x",x0,x0,pos="cl",offset=20):


![images/TugasAplikom4Kridhosari25030630108-042.png](images/TugasAplikom4Kridhosari25030630108-042.png)

Dalam demo berikut, kita memplot fungsi sinc(x)=sin(x)/x dan ekspansi
Taylor ke-8 dan ke-16. Kita menghitung ekspansi ini menggunakan Maxima
melalui ekspresi simbolik. 


Plot ini dilakukan dengan perintah multi-baris berikut dengan tiga
panggilan ke plot2d(). Plot kedua dan ketiga memiliki set flag &gt;add,
yang membuat plot menggunakan rentang sebelumnya. 


Kami menambahkan kotak label yang menjelaskan fungsi-fungsi tersebut. 


\>$taylor(sin(x)/x,x,0,4)


$$\frac{x^4}{120}-\frac{x^2}{6}+1$$\>plot2d("sinc(x)",0,4pi,color=green,thickness=2); ...  
\>     plot2d(&taylor(sin(x)/x,x,0,8),\>add,color=blue,style="--"); ...  
\>     plot2d(&taylor(sin(x)/x,x,0,16),\>add,color=red,style="-.-"); ...  
\>     labelbox(["sinc","T8","T16"],styles=["-","--","-.-"], ...  
\>       colors=[black,blue,red]):


![images/TugasAplikom4Kridhosari25030630108-044.png](images/TugasAplikom4Kridhosari25030630108-044.png)

Dalam contoh berikut, kita menghasilkan Polinomial Bernstein. 


$$B_i(x) = \binom{n}{i} x^i (1-x)^{n-i}$$\>plot2d("(1-x)^10",0,1); // plot first function

\>for i=1 to 10; plot2d("bin(10,i)\*x^i\*(1-x)^(10-i)",\>add); end;

\>insimg;


![images/TugasAplikom4Kridhosari25030630108-046.png](images/TugasAplikom4Kridhosari25030630108-046.png)

Metode kedua menggunakan sepasang matriks nilai x dan matriks nilai y
dengan ukuran yang sama. 


Kita menghasilkan matriks nilai dengan satu Polinomial Bernstein di
setiap baris. Untuk ini, kita cukup menggunakan vektor kolom i.
Lihatlah pengantar tentang bahasa matriks untuk mempelajari lebih
detail.


\>x=linspace(0,1,500);

\>n=10; k=(0:n)'; // n is row vector, k is column vector

\>y=bin(n,k)\*x^k\*(1-x)^(n-k); // y is a matrix then

\>plot2d(x,y):


![images/TugasAplikom4Kridhosari25030630108-047.png](images/TugasAplikom4Kridhosari25030630108-047.png)

Perlu dicatat bahwa parameter warna bisa berupa vektor. Maka setiap
warna digunakan untuk setiap baris matriks. 


\>x=linspace(0,1,200); y=x^(1:10)'; plot2d(x,y,color=1:10):


![images/TugasAplikom4Kridhosari25030630108-048.png](images/TugasAplikom4Kridhosari25030630108-048.png)

Metode lain adalah menggunakan vektor ekspresi (string). Anda kemudian
dapat menggunakan array warna, array gaya, dan array ketebalan dengan
panjang yang sama. 


\>plot2d(["sin(x)","cos(x)"],0,2pi,color=4:5): 


![images/TugasAplikom4Kridhosari25030630108-049.png](images/TugasAplikom4Kridhosari25030630108-049.png)

\>plot2d(["sin(x)","cos(x)"],0,2pi): // plot vector of expressions


![images/TugasAplikom4Kridhosari25030630108-050.png](images/TugasAplikom4Kridhosari25030630108-050.png)

Kita dapat mendapatkan vektor seperti itu dari Maxima menggunakan
makelist() dan mxm2str().


\>v &= makelist(binomial(10,i)\*x^i\*(1-x)^(10-i),i,0,10) // make list


    
                   10            9              8  2             7  3
           [(1 - x)  , 10 (1 - x)  x, 45 (1 - x)  x , 120 (1 - x)  x , 
               6  4             5  5             4  6             3  7
    210 (1 - x)  x , 252 (1 - x)  x , 210 (1 - x)  x , 120 (1 - x)  x , 
              2  8              9   10
    45 (1 - x)  x , 10 (1 - x) x , x  ]
    

\>mxm2str(v) // get a vector of strings from the symbolic vector


    (1-x)^10
    10*(1-x)^9*x
    45*(1-x)^8*x^2
    120*(1-x)^7*x^3
    210*(1-x)^6*x^4
    252*(1-x)^5*x^5
    210*(1-x)^4*x^6
    120*(1-x)^3*x^7
    45*(1-x)^2*x^8
    10*(1-x)*x^9
    x^10

\>plot2d(mxm2str(v),0,1): // plot functions


![images/TugasAplikom4Kridhosari25030630108-051.png](images/TugasAplikom4Kridhosari25030630108-051.png)

Alternatif lain adalah menggunakan bahasa matriks Euler. 


Jika sebuah ekspresi menghasilkan matriks fungsi, dengan satu fungsi
di setiap baris, semua fungsi ini akan diplot menjadi satu plot. 


Untuk ini, gunakan vektor parameter dalam bentuk vektor kolom. Jika
array warna ditambahkan, maka akan digunakan untuk setiap baris plot. 


\>n=(1:10)'; plot2d("x^n",0,1,color=1:10):


![images/TugasAplikom4Kridhosari25030630108-052.png](images/TugasAplikom4Kridhosari25030630108-052.png)

Ekspresi dan fungsi satu baris dapat melihat variabel global. 


Jika Anda tidak dapat menggunakan variabel global, Anda perlu
menggunakan fungsi dengan parameter tambahan, dan melewatkan parameter
ini sebagai parameter titik koma. 


Hati-hati, untuk menempatkan semua parameter yang ditugaskan di akhir
perintah plot2d. Dalam contoh kita berikan a=5 ke fungsi f, yang kita
plot dari -10 ke 10.


\>function f(x,a) := 1/a\*exp(-x^2/a); ...  
\>   plot2d("f",-10,10;5,thickness=2,title="a=5"):


![images/TugasAplikom4Kridhosari25030630108-053.png](images/TugasAplikom4Kridhosari25030630108-053.png)

Sebagai alternatif, gunakan koleksi dengan nama fungsi dan semua
parameter tambahan. Daftar khusus ini disebut koleksi panggilan, dan
itu adalah cara yang lebih disukai untuk meneruskan argumen ke fungsi
yang juga diteruskan sebagai argumen ke fungsi lain. 


Dalam contoh berikut, kita menggunakan loop untuk memetakan beberapa
fungsi (lihat tutorial tentang pemrograman untuk loop). 


\>plot2d({{"f",1}},-10,10); ...  
\>   for a=2:10; plot2d({{"f",a}},\>add); end:


![images/TugasAplikom4Kridhosari25030630108-054.png](images/TugasAplikom4Kridhosari25030630108-054.png)

Kita dapat mencapai hasil yang sama dengan cara berikut menggunakan
bahasa matriks EMT. Setiap baris matriks f(x,a) adalah satu fungsi.
Selain itu, kita dapat mengatur warna untuk setiap baris matriks. Klik
dua kali pada fungsi getspectral() untuk penjelasan. 


\>x=-10:0.01:10; a=(1:10)'; plot2d(x,f(x,a),color=getspectral(a/10)):


![images/TugasAplikom4Kridhosari25030630108-055.png](images/TugasAplikom4Kridhosari25030630108-055.png)

Dekorasi sederhana bisa 


* 
judul dengan title="..." 

* 
label x dan y dengan xl="...", yl="..." 

* 
label teks lain dengan label("...",x,y) 


Perintah label akan diplot ke plot saat ini pada koordinat plot (x,y).
Perintah ini dapat mengambil argumen posisi. 


\>plot2d("x^3-x",-1,2,title="y=x^3-x",yl="y",xl="x"):


![images/TugasAplikom4Kridhosari25030630108-056.png](images/TugasAplikom4Kridhosari25030630108-056.png)

\>expr := "log(x)/x"; ...  
\>     plot2d(expr,0.5,5,title="y="+expr,xl="x",yl="y"); ...  
\>     label("(1,0)",1,0); label("Max",E,expr(E),pos="lc"):


![images/TugasAplikom4Kridhosari25030630108-057.png](images/TugasAplikom4Kridhosari25030630108-057.png)

Ada juga fungsi labelbox(), yang dapat menampilkan fungsi dan teks.
Fungsi ini mengambil vektor string dan warna, satu item untuk setiap
fungsi


\>function f(x) &= x^2\*exp(-x^2);  ...  
\>   plot2d(&f(x),a=-3,b=3,c=-1,d=1);  ...  
\>   plot2d(&diff(f(x),x),\>add,color=blue,style="--"); ...  
\>   labelbox(["function","derivative"],styles=["-","--"], ...  
\>      colors=[black,blue],w=0.4):


![images/TugasAplikom4Kridhosari25030630108-058.png](images/TugasAplikom4Kridhosari25030630108-058.png)

Kotak ditempatkan di kanan atas secara default, tetapi &gt;kiri
menjangkar di kiri atas. Anda dapat memindahkannya ke tempat mana pun
yang Anda inginkan. Posisi jangkar adalah sudut kanan atas kotak, dan
angkanya adalah pecahan dari ukuran jendela grafik. Lebarnya otomatis.


Untuk plot titik, kotak label juga berfungsi. Tambahkan parameter
&gt;titik, atau vektor bendera, satu untuk setiap label. 


Dalam contoh berikut, hanya ada satu fungsi. Jadi kita dapat
menggunakan string alih-alih vektor string. Kita mengatur warna teks
menjadi hitam untuk contoh ini. 


\>n=10; plot2d(0:n,bin(n,0:n),\>addpoints); ...  
\>   labelbox("Binomials",styles="[]",\>points,x=0.1,y=0.1, ...  
\>   tcolor=black,\>left):


![images/TugasAplikom4Kridhosari25030630108-059.png](images/TugasAplikom4Kridhosari25030630108-059.png)

Gaya plot ini juga tersedia di statplot(). Seperti pada plot2d(),
warna dapat diatur untuk setiap baris plot. 


Ada lebih banyak plot khusus untuk tujuan statistik (lihat tutorial
tentang statistik).


\>statplot(1:10,random(2,10),color=[red,blue]):


![images/TugasAplikom4Kridhosari25030630108-060.png](images/TugasAplikom4Kridhosari25030630108-060.png)

Fitur serupa adalah fungsi textbox().




Lebar secara default adalah lebar maksimal baris teks. Namun juga
dapat diatur oleh pengguna


\>function f(x) &= exp(-x)\*sin(2\*pi\*x); ...  
\>   plot2d("f(x)",0,2pi); ...  
\>   textbox(latex("\\text{Example of a damped oscillation}\\ f(x)=e^{-x}sin(2\\pi x)"),w=0.85):


![images/TugasAplikom4Kridhosari25030630108-061.png](images/TugasAplikom4Kridhosari25030630108-061.png)

Label teks, judul, kotak label, dan teks lain dapat berisi string
Unicode (lihat sintaks EMT untuk informasi lebih lanjut tentang string
Unicode). 


\>plot2d("x^3-x",title=u"x &rarr; x&sup3; - x"):


![images/TugasAplikom4Kridhosari25030630108-062.png](images/TugasAplikom4Kridhosari25030630108-062.png)

Label pada sumbu x dan y dapat bersifat vertikal, begitu juga sumbu.


\>plot2d("sinc(x)",0,2pi,xl="x",yl=u"x &rarr; sinc(x)",\>vertical):


![images/TugasAplikom4Kridhosari25030630108-063.png](images/TugasAplikom4Kridhosari25030630108-063.png)

## LaTeX

Anda juga bisa memplot rumus LaTeX jika sudah menginstal sistem LaTeX.
Saya merekomendasikan MiKTeX. Jalur ke biner "latex" dan "dvipng"
harus berada di path sistem, atau Anda harus mengatur LaTeX di menu
opsi. 


Perlu dicatat, bahwa mem-parsing LaTeX lambat. Jika Anda ingin
menggunakan LaTeX dalam plot animasi, Anda harus memanggil latex()
sebelum loop sekali dan menggunakan hasilnya (gambar dalam matriks
RGB). 


Dalam plot berikut, kita menggunakan LaTeX untuk label x dan y, label,
kotak label, dan judul plot


\>plot2d("exp(-x)\*sin(x)/x",a=0,b=2pi,c=0,d=1,grid=6,color=blue, ...  
\>     title=latex("\\text{Function $\\Phi$}"), ...  
\>     xl=latex("\\phi"),yl=latex("\\Phi(\\phi)")); ...  
\>   textbox( ...  
\>     latex("\\Phi(\\phi) = e^{-\\phi} \\frac{\\sin(\\phi)}{\\phi}"),x=0.8,y=0.5); ...  
\>   label(latex("\\Phi",color=blue),1,0.4):


![images/TugasAplikom4Kridhosari25030630108-064.png](images/TugasAplikom4Kridhosari25030630108-064.png)

Seringkali, kita menginginkan jarak non-konformal dan label teks pada
sumbu x. Kita dapat menggunakan xaxis() dan yaxis() seperti yang akan
kita tunjukkan nanti. 


Cara termudah adalah membuat plot kosong dengan frame menggunakan
grid=4, lalu menambahkan grid dengan ygrid() dan xgrid(). Dalam contoh
berikut, kita menggunakan tiga string LaTeX untuk label pada sumbu x
dengan xtick(). 


\>plot2d("sinc(x)",0,2pi,grid=4,<ticks); ...  
\>   ygrid(-2:0.5:2,grid=6); ...  
\>   xgrid([0:2]\*pi,<ticks,grid=6);  ...  
\>   xtick([0,pi,2pi],["0","\\pi","2\\pi"],\>latex):


![images/TugasAplikom4Kridhosari25030630108-065.png](images/TugasAplikom4Kridhosari25030630108-065.png)

Tentu saja, fungsi juga dapat digunakan. 


\>function map f(x) ...


    if x>0 then return x^4
    else return x^2
    endif
    endfunction
</pre>
Parameter "map" membantu menggunakan fungsi untuk vektor. 


Untuk plot, tidak diperlukan. Namun untuk menunjukkan bahwa 


vektorisasi berguna, kita menambahkan beberapa titik kunci ke plot 


pada x=-1, x=0, dan x=1. 


Dalam plot berikut, kami juga memasukkan beberapa kode LaTeX. 


Kami menggunakannya untuk dua label dan kotak teks. Tentu saja, 


Anda hanya dapat menggunakan LaTeX jika Anda sudah menginstal 


LaTeX dengan benar. 


\>plot2d("f",-1,1,xl="x",yl="f(x)",grid=6);  ...  
\>   plot2d([-1,0,1],f([-1,0,1]),\>points,\>add); ...  
\>   label(latex("x^3"),0.72,f(0.72)); ...  
\>   label(latex("x^2"),-0.52,f(-0.52),pos="ll"); ...  
\>   textbox( ...  
\>     latex("f(x)=\\begin{cases} x^3 & x\>0 \\\\ x^2 & x \\le 0\\end{cases}"), ...  
\>     x=0.7,y=0.2):


![images/TugasAplikom4Kridhosari25030630108-066.png](images/TugasAplikom4Kridhosari25030630108-066.png)

## User Interaction

Saat memplot fungsi atau ekspresi, parameter &gt;user memungkinkan
pengguna untuk memperbesar dan menggeser plot dengan tombol kursor
atau mouse. Pengguna dapat


* 
perbesar dengan + atau - 

* 
memindahkan plot dengan tombol kursor 

* 
pilih jendela plot dengan mouse 

* 
Reset tampilan dengan ruang 

* 
keluar dengan kembali 


Tombol spasi akan mengatur ulang plot ke jendela plot asli. 


Saat memplot data, bendera &gt;user hanya akan menunggu penekanan tombol.


\>plot2d({{"x^3-a\*x",a=1}},\>user,title="Press any key!"):


![images/TugasAplikom4Kridhosari25030630108-067.png](images/TugasAplikom4Kridhosari25030630108-067.png)

\>plot2d("exp(x)\*sin(x)",user=true, ...  
\>     title="+/- or cursor keys (return to exit)"):


![images/TugasAplikom4Kridhosari25030630108-068.png](images/TugasAplikom4Kridhosari25030630108-068.png)

Berikut ini menunjukkan cara interaksi pengguna yang maju (lihat
tutorial tentang pemrograman untuk detailnya). 


Fungsi bawaan mousedrag() menunggu event mouse atau keyboard. Fungsi
ini melaporkan mouse turun, mouse dipindahkan atau mouse up, dan
penekanan tombol. Fungsi dragpoints() memanfaatkan ini, dan
memungkinkan pengguna menyeret titik mana pun dalam plot. 


Kita membutuhkan fungsi plot terlebih dahulu. Sebagai contoh, kita
interpolasi 5 titik dengan polinomial. Fungsi tersebut harus diplot ke
area plot tetap.


\>function plotf(xp,yp,select) ...


      d=interp(xp,yp);
      plot2d("interpval(xp,d,x)";d,xp,r=2);
      plot2d(xp,yp,>points,>add);
      if select>0 then
        plot2d(xp[select],yp[select],color=red,>points,>add);
      endif;
      title("Drag one point, or press space or return!");
    endfunction
</pre>
Perhatikan parameter titik koma dalam plot2d (d dan xp), yang
diteruskan ke evaluasi fungsi interp(). Tanpa ini, kita harus menulis
fungsi plotinterp() terlebih dahulu, mengakses nilai-nilai secara
global. 


Sekarang kita menghasilkan beberapa nilai acak, dan membiarkan
pengguna menyeret titik-titik tersebut.


\>t=-1:0.5:1; dragpoints("plotf",t,random(size(t))-0.5):


![images/TugasAplikom4Kridhosari25030630108-069.png](images/TugasAplikom4Kridhosari25030630108-069.png)

Ada juga fungsi yang memetakan fungsi lain tergantung pada vektor
parameter, dan memungkinkan pengguna menyesuaikan parameter tersebut.


Pertama kita butuh fungsi plot.


\>function plotf([a,b]) := plot2d("exp(a\*x)\*cos(2pi\*b\*x)",0,2pi;a,b);


Kemudian kita membutuhkan nama untuk parameter, nilai awal, dan
matriks rentang nx2, opsional garis judul. Ada slider interaktif, yang
dapat menetapkan nilai oleh pengguna. Fungsi dragvalues() menyediakan
ini. 


\>dragvalues("plotf",["a","b"],[-1,2],[[-2,2];[1,10]], ...  
\>     heading="Drag these values:",hcolor=black):


![images/TugasAplikom4Kridhosari25030630108-070.png](images/TugasAplikom4Kridhosari25030630108-070.png)

Dimungkinkan untuk membatasi nilai yang diseret hanya pada bilangan
bulat. Sebagai contoh, kita menulis fungsi plot, yang memplot
polinomial Taylor dengan derajat n ke fungsi kosinus. 


\>function plotf(n) ...


    plot2d("cos(x)",0,2pi,>square,grid=6);
    plot2d(&"taylor(cos(x),x,0,@n)",color=blue,>add);
    textbox("Taylor polynomial of degree "+n,0.1,0.02,style="t",>left);
    endfunction
</pre>
Sekarang kita biarkan derajat n bervariasi dari 0 hingga 20 dalam 20
stop. Hasil dragvalues() digunakan untuk memplot sketsa dengan n ini,
dan untuk menyisipkan plot ke dalam buku catatan.


\>nd=dragvalues("plotf","degree",2,[0,20],20,y=0.8, ...  
\>      heading="Drag the value:"); ...  
\>   plotf(nd):


![images/TugasAplikom4Kridhosari25030630108-071.png](images/TugasAplikom4Kridhosari25030630108-071.png)

Berikut adalah demonstrasi sederhana dari fungsi tersebut. Pengguna
dapat menggambar di atas jendela plot, meninggalkan jejak titik. 


\>function dragtest ...


      plot2d(none,r=1,title="Drag with the mouse, or press any key!");
      start=0;
      repeat
        {flag,m,time}=mousedrag();
        if flag==0 then return; endif;
        if flag==2 then
          hold on; mark(m[1],m[2]); hold off;
        endif;
      end
    endfunction
</pre>
\>dragtest // lihat hasilnya dan cobalah lakukan!


## Styles of 2D Plots

Secara default, EMT menghitung tick sumbu otomatis dan menambahkan
label pada setiap tick. Ini dapat diubah dengan parameter grid. Gaya
default sumbu dan label dapat dimodifikasi. Selain itu, label dan
judul dapat ditambahkan secara manual. Untuk mengatur ulang ke gaya
default, gunakan reset(). 


\>aspect();

\>figure(3,4); ...  
\>    figure(1); plot2d("x^3-x",grid=0); ... // no grid, frame or axis

\> figure(2); plot2d("x^3-x",grid=1); ... // x-y-axis

\> figure(3); plot2d("x^3-x",grid=2); ... // default ticks

\> figure(4); plot2d("x^3-x",grid=3); ... // x-y- axis with labels inside

\> figure(5); plot2d("x^3-x",grid=4); ... // no ticks, only labels

\> figure(6); plot2d("x^3-x",grid=5); ... // default, but no margin

\> figure(7); plot2d("x^3-x",grid=6); ... // axes only

\> figure(8); plot2d("x^3-x",grid=7); ... // axes only, ticks at axis

\> figure(9); plot2d("x^3-x",grid=8); ... // axes only, finer ticks at axis

\> figure(10); plot2d("x^3-x",grid=9); ... // default, small ticks inside

\> figure(11); plot2d("x^3-x",grid=10); ...// no ticks, axes only

\> figure(0):


![images/TugasAplikom4Kridhosari25030630108-072.png](images/TugasAplikom4Kridhosari25030630108-072.png)

Parameter &lt;frame mematikan frame, dan framecolor=blue mengatur frame
menjadi warna biru. 


Jika Anda ingin tick sendiri, Anda bisa menggunakan style=0, dan
menambahkan semuanya nanti. 


\>aspect(1.5); 

\>plot2d("x^3-x",grid=0); // plot

\>frame; xgrid([-1,0,1]); ygrid(0): // add frame and grid


![images/TugasAplikom4Kridhosari25030630108-073.png](images/TugasAplikom4Kridhosari25030630108-073.png)

Untuk judul plot dan label sumbu, lihat contoh berikut. 


\>plot2d("exp(x)",-1,1);

\>textcolor(black); // set the text color to black

\>title(latex("y=e^x")); // title above the plot

\>xlabel(latex("x")); // "x" for x-axis

\>ylabel(latex("y"),\>vertical); // vertical "y" for y-axis

\>label(latex("(0,1)"),0,1,color=blue): // label a point


![images/TugasAplikom4Kridhosari25030630108-074.png](images/TugasAplikom4Kridhosari25030630108-074.png)

Sumbu dapat digambar secara terpisah dengan xaxis() dan yaxis(). 


\>plot2d("x^3-x",<grid,<frame);

\>xaxis(0,xx=-2:1,style="-\>"); yaxis(0,yy=-5:5,style="-\>"):


![images/TugasAplikom4Kridhosari25030630108-075.png](images/TugasAplikom4Kridhosari25030630108-075.png)

Teks pada plot dapat diatur dengan label(). Dalam contoh berikut, "lc"
berarti pusat bawah. Teks ini mengatur posisi label relatif terhadap
koordinat plot. 


\>function f(x) &= x^3-x


    
                                     3
                                    x  - x
    

\>plot2d(f,-1,1,\>square);

\>x0=fmin(f,0,1); // compute point of minimum

\>label("Rel. Min.",x0,f(x0),pos="lc"): // add a label there


![images/TugasAplikom4Kridhosari25030630108-076.png](images/TugasAplikom4Kridhosari25030630108-076.png)

There are also text boxes.


\>plot2d(&f(x),-1,1,-2,2); // function

\>plot2d(&diff(f(x),x),\>add,style="--",color=red); // derivative

\>labelbox(["f","f'"],["-","--"],[black,red]): // label box


![images/TugasAplikom4Kridhosari25030630108-077.png](images/TugasAplikom4Kridhosari25030630108-077.png)

\>plot2d(["exp(x)","1+x"],color=[black,blue],style=["-","-.-"]):


![images/TugasAplikom4Kridhosari25030630108-078.png](images/TugasAplikom4Kridhosari25030630108-078.png)

\>gridstyle("-\>",color=gray,textcolor=gray,framecolor=gray);  ...  
\>    plot2d("x^3-x",grid=1);   ...  
\>    settitle("y=x^3-x",color=black); ...  
\>    label("x",2,0,pos="bc",color=gray);  ...  
\>    label("y",0,6,pos="cl",color=gray); ...  
\>    reset():


![images/TugasAplikom4Kridhosari25030630108-079.png](images/TugasAplikom4Kridhosari25030630108-079.png)

Untuk kontrol yang lebih baik, sumbu x dan sumbu y dapat dilakukan
secara manual. 


Perintah fullwindow() memperluas jendela plot karena kita tidak lagi
membutuhkan place untuk label di luar jendela plot. Gunakan
shrinkwindow() atau reset() untuk mengatur ulang ke default. 


\>fullwindow; ...  
\>    gridstyle(color=darkgray,textcolor=darkgray); ...  
\>    plot2d(["2^x","1","2^(-x)"],a=-2,b=2,c=0,d=4,<grid,color=4:6,<frame); ...  
\>    xaxis(0,-2:1,style="-\>"); xaxis(0,2,"x",<axis); ...  
\>    yaxis(0,4,"y",style="-\>"); ...  
\>    yaxis(-2,1:4,\>left); ...  
\>    yaxis(2,2^(-2:2),style=".",<left); ...  
\>    labelbox(["2^x","1","2^-x"],colors=4:6,x=0.8,y=0.2); ...  
\>    reset:


![images/TugasAplikom4Kridhosari25030630108-080.png](images/TugasAplikom4Kridhosari25030630108-080.png)

Berikut adalah contoh lain, di mana string Unicode digunakan dan sumbu
di luar area plot.


\>aspect(1.5); 

\>plot2d(["sin(x)","cos(x)"],0,2pi,color=[red,green],<grid,<frame); ...  
\>    xaxis(-1.1,(0:2)\*pi,xt=["0",u"&pi;",u"2&pi;"],style="-",\>ticks,\>zero);  ...  
\>    xgrid((0:0.5:2)\*pi,<ticks); ...  
\>    yaxis(-0.1\*pi,-1:0.2:1,style="-",\>zero,\>grid); ...  
\>    labelbox(["sin","cos"],colors=[red,green],x=0.5,y=0.2,\>left); ...  
\>    xlabel(u"&phi;"); ylabel(u"f(&phi;)"):


![images/TugasAplikom4Kridhosari25030630108-081.png](images/TugasAplikom4Kridhosari25030630108-081.png)

# Plotting 2D Data

Jika x dan y adalah vektor data, data ini akan digunakan sebagai
koordinat x dan y dari sebuah kurva. Dalam kasus ini, a, b, c, dan d,
atau jari-jari r dapat ditentukan, atau jendela plot akan menyesuaikan
secara otomatis dengan data. Sebagai alternatif, &gt;kuadrat dapat diatur
untuk mempertahankan rasio aspek kuadrat.




Memplot ekspresi hanyalah singkatan untuk plot data. Untuk plot data,
Anda membutuhkan satu atau lebih baris nilai x, dan satu atau lebih
baris nilai y. Dari rentang dan nilai x, fungsi plot2d akan menghitung
data untuk diplot, secara default dengan evaluasi adaptif fungsi.
Untuk plot titik gunakan "&gt;points", untuk garis campuran dan titik
gunakan "&gt;addpoints". 


Tapi Anda bisa memasukkan data langsung. 


* 
Gunakan vektor baris untuk x dan y untuk satu fungsi. 

* 
Matriks untuk x dan y diplot baris demi baris. 


Berikut adalah contoh dengan satu baris 


untuk x dan y.


\>x=-10:0.1:10; y=exp(-x^2)\*x; plot2d(x,y):


![images/TugasAplikom4Kridhosari25030630108-082.png](images/TugasAplikom4Kridhosari25030630108-082.png)

Data juga dapat diplot sebagai titik. Gunakan point=true untuk ini.
Plot bekerja seperti poligon, tetapi hanya menggambar sudut-sudutnya. 


* 
style="...": Pilih dari "[]", "&lt;&gt;", "o", ".", "..", "+", "*", "[]",
* "&lt;&gt;", "o", "..", "", "|". 


Untuk memplot himpunan titik, gunakan &gt;titik. Jika warna adalah vektor
warna, setiap titik mendapatkan warna yang berbeda. Untuk matriks
koordinat dan vektor kolom, warna berlaku untuk baris matriks. 


Parameter &gt;addpoints menambahkan titik ke segmen garis untuk plot data


\>xdata=[1,1.5,2.5,3,4]; ydata=[3,3.1,2.8,2.9,2.7]; // data

\>plot2d(xdata,ydata,a=0.5,b=4.5,c=2.5,d=3.5,style="."); // lines

\>plot2d(xdata,ydata,\>points,\>add,style="o"): // add points


![images/TugasAplikom4Kridhosari25030630108-083.png](images/TugasAplikom4Kridhosari25030630108-083.png)

\>p=polyfit(xdata,ydata,1); // get regression line

\>plot2d("polyval(p,x)",\>add,color=red): // add plot of line


![images/TugasAplikom4Kridhosari25030630108-084.png](images/TugasAplikom4Kridhosari25030630108-084.png)

# Menggambar Daerah Yang Dibatasi Kurva

Plot data sebenarnya adalah poligon. Kita juga bisa memplot kurva atau
kurva terisi. 


* 
filled=true mengisi plot. 

* 
style="...": Pilih dari "", "/", "\", "\/". 

* 
fillcolor: Lihat di atas untuk warna yang tersedia. 


Warna isi ditentukan oleh argumen "fillcolor", dan pada &lt;outline
opsional mencegah menggambar batas untuk semua gaya kecuali yang
default. 


\>t=linspace(0,2pi,1000); // parameter for curve

\>x=sin(t)\*exp(t/pi); y=cos(t)\*exp(t/pi); // x(t) and y(t)

\>figure(1,2); aspect(16/9)

\>figure(1); plot2d(x,y,r=10); // plot curve

\>figure(2); plot2d(x,y,r=10,\>filled,style="/",fillcolor=red); // fill curve

\>figure(0):


![images/TugasAplikom4Kridhosari25030630108-085.png](images/TugasAplikom4Kridhosari25030630108-085.png)

Dalam contoh berikut kita memplot elips yang terisi dan dua heksagon
terisi menggunakan kurva tertutup dengan 6 titik dengan gaya pengisian
yang berbeda. 


\>x=linspace(0,2pi,1000); plot2d(sin(x),cos(x)\*0.5,r=1,\>filled,style="/"):


![images/TugasAplikom4Kridhosari25030630108-086.png](images/TugasAplikom4Kridhosari25030630108-086.png)

\>t=linspace(0,2pi,6); ...  
\>   plot2d(cos(t),sin(t),\>filled,style="/",fillcolor=red,r=1.2):


![images/TugasAplikom4Kridhosari25030630108-087.png](images/TugasAplikom4Kridhosari25030630108-087.png)

\>t=linspace(0,2pi,6); plot2d(cos(t),sin(t),\>filled,style="#"):


![images/TugasAplikom4Kridhosari25030630108-088.png](images/TugasAplikom4Kridhosari25030630108-088.png)

Contoh lain adalah septagon, yang kita buat dengan 7 titik pada
lingkaran satuan. 


\>t=linspace(0,2pi,7);  ...  
\>    plot2d(cos(t),sin(t),r=1,\>filled,style="/",fillcolor=red):


![images/TugasAplikom4Kridhosari25030630108-089.png](images/TugasAplikom4Kridhosari25030630108-089.png)

Berikut adalah himpunan nilai maksimal dari empat kondisi linear yang
kurang dari atau sama dengan 3. Ini adalah A[k].v&lt;=3 untuk semua baris
A. Untuk mendapatkan sudut yang bagus, kita menggunakan n yang relatif
besar. 


\>A=[2,1;1,2;-1,0;0,-1];

\>function f(x,y) := max([x,y].A');

\>plot2d("f",r=4,level=[0;3],color=green,n=111):


![images/TugasAplikom4Kridhosari25030630108-090.png](images/TugasAplikom4Kridhosari25030630108-090.png)

Inti dari bahasa matriks adalah memungkinkan pembuatan tabel fungsi
dengan mudah. 


\>t=linspace(0,2pi,1000); x=cos(3\*t); y=sin(4\*t);


Sekarang kita memiliki vektor x dan y dari nilai. plot2d() dapat
memplot nilai-nilai ini sebagai kurva yang menghubungkan titik-titik
tersebut. Plot dapat diisi. Dalam kasus ini menghasilkan hasil yang
bagus berkat aturan winding, yang digunakan untuk isian. 


\>plot2d(x,y,<grid,<frame,\>filled):


![images/TugasAplikom4Kridhosari25030630108-091.png](images/TugasAplikom4Kridhosari25030630108-091.png)

Vektor interval diplot terhadap nilai x sebagai wilayah terisi antara
nilai bawah dan atas interval.




Ini bisa berguna untuk memplot kesalahan dalam perhitungan. Namun juga
dapat digunakan untuk memplot kesalahan statistik. 


\>t=0:0.1:1; ...  
\>    plot2d(t,interval(t-random(size(t)),t+random(size(t))),style="|");  ...  
\>    plot2d(t,t,add=true):


![images/TugasAplikom4Kridhosari25030630108-092.png](images/TugasAplikom4Kridhosari25030630108-092.png)

Jika x adalah vektor yang diurutkan, dan y adalah vektor interval,
maka plot2d akan memplot rentang terisi interval di bidang tersebut.
Gaya isi sama dengan gaya poligon. 


\>t=-1:0.01:1; x=~t-0.01,t+0.01~; y=x^3-x;

\>plot2d(t,y):


![images/TugasAplikom4Kridhosari25030630108-093.png](images/TugasAplikom4Kridhosari25030630108-093.png)

Dimungkinkan untuk mengisi wilayah nilai untuk fungsi tertentu. Untuk
ini, level harus berupa matriks 2xn. Baris pertama adalah batas bawah
dan baris kedua berisi batas atas. 


\>expr := "2\*x^2+x\*y+3\*y^4+y"; // define an expression f(x,y)

\>plot2d(expr,level=[0;1],style="-",color=blue): // 0 <= f(x,y) <= 1


![images/TugasAplikom4Kridhosari25030630108-094.png](images/TugasAplikom4Kridhosari25030630108-094.png)

Kita juga dapat mengisi rentang nilai seperti 


$$-1 \le (x^2+y^2)^2-x^2+y^2 \le 0.$$\>plot2d("(x^2+y^2)^2-x^2+y^2",r=1.2,level=[-1;0],style="/"):


![images/TugasAplikom4Kridhosari25030630108-096.png](images/TugasAplikom4Kridhosari25030630108-096.png)

\>plot2d("cos(x)","sin(x)^3",xmin=0,xmax=2pi,\>filled,style="/"):


![images/TugasAplikom4Kridhosari25030630108-097.png](images/TugasAplikom4Kridhosari25030630108-097.png)

# Grafik Fungsi Parametrik

Nilai-x tidak perlu diurutkan. (x,y) hanya menggambarkan sebuah kurva.
Jika x diurutkan, kurva tersebut adalah grafik dari sebuah fungsi. 


Dalam contoh berikut, kita plot spiral 


$$\gamma(t) = t \cdot (\cos(2\pi t),\sin(2\pi t))$$Kita harus menggunakan banyak titik untuk tampilan halus atau fungsi
adaptive() untuk mengevaluasi ekspresi (lihat fungsi adaptive() untuk
detail lebih lanjut). 


\>t=linspace(0,1,1000); ...  
\>   plot2d(t\*cos(2\*pi\*t),t\*sin(2\*pi\*t),r=1):


![images/TugasAplikom4Kridhosari25030630108-099.png](images/TugasAplikom4Kridhosari25030630108-099.png)

Alternatively, it is possible to use two expressions for curves. The
following plots the same curve as above.


\>plot2d("x\*cos(2\*pi\*x)","x\*sin(2\*pi\*x)",xmin=0,xmax=1,r=1):


![images/TugasAplikom4Kridhosari25030630108-100.png](images/TugasAplikom4Kridhosari25030630108-100.png)

\>t=linspace(0,1,1000); r=exp(-t); x=r\*cos(2pi\*t); y=r\*sin(2pi\*t);

\>plot2d(x,y,r=1):


![images/TugasAplikom4Kridhosari25030630108-101.png](images/TugasAplikom4Kridhosari25030630108-101.png)

Dalam contoh berikutnya, kita plot kurva 


$$\gamma(t) = (r(t) \cos(t), r(t) \sin(t))$$dengan


$$r(t) = 1 + \dfrac{\sin(3t)}{2}.$$\>t=linspace(0,2pi,1000); r=1+sin(3\*t)/2; x=r\*cos(t); y=r\*sin(t); ...  
\>   plot2d(x,y,\>filled,fillcolor=red,style="/",r=1.5):


![images/TugasAplikom4Kridhosari25030630108-104.png](images/TugasAplikom4Kridhosari25030630108-104.png)

# Menggambar Grafik Bilangan Kompleks

Array angka kompleks juga dapat dipetakan. Kemudian titik-titik grid
akan dihubungkan. Jika sejumlah garis grid ditentukan (atau vektor 1x2
garis grid) dalam argumen cgrid hanya garis grid tersebut yang 


terlihat. 


Matriks bilangan kompleks akan secara otomatis diplot sebagai grid di
bidang kompleks. 


Pada contoh berikut, kita plot citra lingkaran satuan di bawah fungsi
eksponensial. Parameter cgrid menyembunyikan beberapa kurva grid. 


\>aspect(); r=linspace(0,1,50); a=linspace(0,2pi,80)'; z=r\*exp(I\*a);...  
\>   plot2d(z,a=-1.25,b=1.25,c=-1.25,d=1.25,cgrid=10):


![images/TugasAplikom4Kridhosari25030630108-105.png](images/TugasAplikom4Kridhosari25030630108-105.png)

\>aspect(1.25); r=linspace(0,1,50); a=linspace(0,2pi,200)'; z=r\*exp(I\*a);

\>plot2d(exp(z),cgrid=[40,10]):


![images/TugasAplikom4Kridhosari25030630108-106.png](images/TugasAplikom4Kridhosari25030630108-106.png)

\>r=linspace(0,1,10); a=linspace(0,2pi,40)'; z=r\*exp(I\*a);

\>plot2d(exp(z),\>points,\>add):


![images/TugasAplikom4Kridhosari25030630108-107.png](images/TugasAplikom4Kridhosari25030630108-107.png)

Vektor bilangan kompleks secara otomatis diplot sebagai kurva di
bidang kompleks dengan bagian nyata dan bagian imajiner. 


Dalam contoh ini, kita memplot lingkaran satuan dengan 


$$\gamma(t) = e^{it}$$\>t=linspace(0,2pi,1000); ...  
\>   plot2d(exp(I\*t)+exp(4\*I\*t),r=2):


![images/TugasAplikom4Kridhosari25030630108-109.png](images/TugasAplikom4Kridhosari25030630108-109.png)

# Statistical Plots

Ada banyak fungsi yang dikhususkan pada plot statistik. Salah satu
plot yang sering digunakan adalah plot kolom. 


Jumlah kumulatif dari nilai terdistribusi normal 0-1 menghasilkan walk
acak. 


\>plot2d(cumsum(randnormal(1,1000))):


![images/TugasAplikom4Kridhosari25030630108-110.png](images/TugasAplikom4Kridhosari25030630108-110.png)

Menggunakan dua baris menunjukkan jalan dalam dua dimensi. 


\>X=cumsum(randnormal(2,1000)); plot2d(X[1],X[2]):


![images/TugasAplikom4Kridhosari25030630108-111.png](images/TugasAplikom4Kridhosari25030630108-111.png)

\>columnsplot(cumsum(random(10)),style="/",color=blue):


![images/TugasAplikom4Kridhosari25030630108-112.png](images/TugasAplikom4Kridhosari25030630108-112.png)

Ia juga dapat menampilkan string sebagai label. 


\>months=["Jan","Feb","Mar","Apr","May","Jun", ...  
\>     "Jul","Aug","Sep","Oct","Nov","Dec"];

\>values=[10,12,12,18,22,28,30,26,22,18,12,8];

\>columnsplot(values,lab=months,color=red,style="-");

\>title("Temperature"):


![images/TugasAplikom4Kridhosari25030630108-113.png](images/TugasAplikom4Kridhosari25030630108-113.png)

\>k=0:10;

\>plot2d(k,bin(10,k),\>bar):


![images/TugasAplikom4Kridhosari25030630108-114.png](images/TugasAplikom4Kridhosari25030630108-114.png)

\>plot2d(k,bin(10,k)); plot2d(k,bin(10,k),\>points,\>add):


![images/TugasAplikom4Kridhosari25030630108-115.png](images/TugasAplikom4Kridhosari25030630108-115.png)

\>plot2d(normal(1000),normal(1000),\>points,grid=6,style=".."):


![images/TugasAplikom4Kridhosari25030630108-116.png](images/TugasAplikom4Kridhosari25030630108-116.png)

\>plot2d(normal(1,1000),\>distribution,style="O"):


![images/TugasAplikom4Kridhosari25030630108-117.png](images/TugasAplikom4Kridhosari25030630108-117.png)

\>plot2d("qnormal",0,5;2.5,0.5,\>filled):


![images/TugasAplikom4Kridhosari25030630108-118.png](images/TugasAplikom4Kridhosari25030630108-118.png)

Untuk memplot distribusi statistik eksperimental, Anda dapat
menggunakan distribusi=n dengan plot2d.


\>w=randexponential(1,1000); // exponential distribution

\>plot2d(w,\>distribution): // or distribution=n with n intervals


![images/TugasAplikom4Kridhosari25030630108-119.png](images/TugasAplikom4Kridhosari25030630108-119.png)

Atau Anda dapat menghitung distribusi dari data dan memplot hasilnya
dengan &gt;bar di plot3d, atau dengan plot kolom. 


\>w=normal(1000); // 0-1-normal distribution

\>{x,y}=histo(w,10,v=[-6,-4,-2,-1,0,1,2,4,6]); // interval bounds v

\>plot2d(x,y,\>bar):


![images/TugasAplikom4Kridhosari25030630108-120.png](images/TugasAplikom4Kridhosari25030630108-120.png)

Fungsi statplot() mengatur gaya dengan string sederhana. 


\>statplot(1:10,cumsum(random(10)),"b"):


![images/TugasAplikom4Kridhosari25030630108-121.png](images/TugasAplikom4Kridhosari25030630108-121.png)

\>n=10; i=0:n; ...  
\>   plot2d(i,bin(n,i)/2^n,a=0,b=10,c=0,d=0.3); ...  
\>   plot2d(i,bin(n,i)/2^n,points=true,style="ow",add=true,color=blue):


![images/TugasAplikom4Kridhosari25030630108-122.png](images/TugasAplikom4Kridhosari25030630108-122.png)

Selain itu, data dapat diplot sebagai bar. Dalam kasus ini, x harus
diurutkan dan satu elemen yang lebih panjang dari y. Bar-bar akan
membentang dari x[i] hingga x[i+1] dengan nilai y[i]. Jika x memiliki
ukuran yang sama dengan y, maka akan diperluas oleh satu elemen dengan
jarak terakhir. 


Gaya isi dapat digunakan seperti di atas. 


\>n=10; k=bin(n,0:n); ...  
\>   plot2d(-0.5:n+0.5,k,bar=true,fillcolor=lightgray):


![images/TugasAplikom4Kridhosari25030630108-123.png](images/TugasAplikom4Kridhosari25030630108-123.png)

Data untuk plot batang (bar=1) dan histogram (histogram=1) dapat
secara eksplisit diberikan dalam xv dan yv, atau dapat dihitung dari
distribusi empiris dalam xv dengan &gt;distribusi (atau distribusi=n).
Histogram nilai xv akan dihitung secara otomatis dengan &gt;histogram.
Jika &gt;genap ditentukan, nilai xv akan dihitung dalam interval bilangan
bulat. 


\>plot2d(normal(10000),distribution=50):


![images/TugasAplikom4Kridhosari25030630108-124.png](images/TugasAplikom4Kridhosari25030630108-124.png)

\>k=0:10; m=bin(10,k); x=(0:11)-0.5; plot2d(x,m,\>bar):


![images/TugasAplikom4Kridhosari25030630108-125.png](images/TugasAplikom4Kridhosari25030630108-125.png)

\>columnsplot(m,k):


![images/TugasAplikom4Kridhosari25030630108-126.png](images/TugasAplikom4Kridhosari25030630108-126.png)

\>plot2d(random(600)\*6,histogram=6):


![images/TugasAplikom4Kridhosari25030630108-127.png](images/TugasAplikom4Kridhosari25030630108-127.png)

Untuk distribusi, terdapat parameter distribution=n, yang secara
otomatis menghitung nilai dan mencetak distribusi relatif dengan n
sub-interval. 


\>plot2d(normal(1,1000),distribution=10,style="\\/"):


![images/TugasAplikom4Kridhosari25030630108-128.png](images/TugasAplikom4Kridhosari25030630108-128.png)

Dengan parameter even=true, ini akan menggunakan interval bilangan
bulat. 


\>plot2d(intrandom(1,1000,10),distribution=10,even=true):


![images/TugasAplikom4Kridhosari25030630108-129.png](images/TugasAplikom4Kridhosari25030630108-129.png)

Perlu dicatat bahwa ada banyak plot statistik, yang mungkin berguna.
Lihat tutorial tentang statistik. 


\>columnsplot(getmultiplicities(1:6,intrandom(1,6000,6))):


![images/TugasAplikom4Kridhosari25030630108-130.png](images/TugasAplikom4Kridhosari25030630108-130.png)

\>plot2d(normal(1,1000),\>distribution); ...  
\>     plot2d("qnormal(x)",color=red,thickness=2,\>add):


![images/TugasAplikom4Kridhosari25030630108-131.png](images/TugasAplikom4Kridhosari25030630108-131.png)

Ada juga banyak plot khusus untuk statistik. Boxplot menunjukkan
kuartil dari distribusi ini dan banyak outlier. Secara definisi,
outlier dalam boxplot adalah data yang melebihi 1,5 kali rentang
tengah 50% dari plot. 


\>M=normal(5,1000); boxplot(quartiles(M)):


![images/TugasAplikom4Kridhosari25030630108-132.png](images/TugasAplikom4Kridhosari25030630108-132.png)

# Implicit Functions

Plot implisit menunjukkan garis level yang menyelesaikan f(x,y)=level,
di mana "level" bisa berupa satu nilai atau vektor nilai. Jika
level="auto", akan ada garis level nc, yang akan menyebar merata
antara minimum dan maksimum fungsi. Warna yang lebih gelap atau lebih
terang dapat ditambahkan dengan &gt;hue untuk menunjukkan nilai fungsi.
Untuk fungsi implisit, xv harus merupakan fungsi atau ekspresi dari
parameter x dan y, atau, sebagai alternatif, xv dapat berupa matriks
nilai. 


Euler dapat menandai garis level 


$$f(x,y) = c$$dari fungsi apapun.




Untuk menggambar himpunan f(x,y)=c untuk satu atau lebih konstanta c,
Anda dapat menggunakan plot2d() dengan plot implisitnya di bidang.
Parameter untuk c adalah level=c, di mana c dapat berupa vektor garis
level. Selain itu, skema warna dapat digambar di latar belakang untuk
menunjukkan nilai fungsi untuk setiap titik dalam plot. Parameter "n"
menentukan kehalusan plot. 


\>aspect(1.5); 

\>plot2d("x^2+y^2-x\*y-x",r=1.5,level=0,contourcolor=red):


![images/TugasAplikom4Kridhosari25030630108-134.png](images/TugasAplikom4Kridhosari25030630108-134.png)

\>expr := "2\*x^2+x\*y+3\*y^4+y"; // define an expression f(x,y)

\>plot2d(expr,level=0): // Solutions of f(x,y)=0


![images/TugasAplikom4Kridhosari25030630108-135.png](images/TugasAplikom4Kridhosari25030630108-135.png)

\>plot2d(expr,level=0:0.5:20,\>hue,contourcolor=white,n=200): // nice


![images/TugasAplikom4Kridhosari25030630108-136.png](images/TugasAplikom4Kridhosari25030630108-136.png)

\>plot2d(expr,level=0:0.5:20,\>hue,\>spectral,n=200,grid=4): // nicer


![images/TugasAplikom4Kridhosari25030630108-137.png](images/TugasAplikom4Kridhosari25030630108-137.png)

ni juga berlaku untuk plot data. Tapi Anda harus menentukan 


rentang untuk label sumbu. 


\>x=-2:0.05:1; y=x'; z=expr(x,y);

\>plot2d(z,level=0,a=-1,b=2,c=-2,d=1,\>hue):


![images/TugasAplikom4Kridhosari25030630108-138.png](images/TugasAplikom4Kridhosari25030630108-138.png)

\>plot2d("x^3-y^2",\>contour,\>hue,\>spectral):


![images/TugasAplikom4Kridhosari25030630108-139.png](images/TugasAplikom4Kridhosari25030630108-139.png)

\>plot2d("x^3-y^2",level=0,contourwidth=3,\>add,contourcolor=red):


![images/TugasAplikom4Kridhosari25030630108-140.png](images/TugasAplikom4Kridhosari25030630108-140.png)

\>z=z+normal(size(z))\*0.2;

\>plot2d(z,level=0.5,a=-1,b=2,c=-2,d=1):


![images/TugasAplikom4Kridhosari25030630108-141.png](images/TugasAplikom4Kridhosari25030630108-141.png)

\>plot2d(expr,level=[0:0.2:5;0.05:0.2:5.05],color=lightgray):


![images/TugasAplikom4Kridhosari25030630108-142.png](images/TugasAplikom4Kridhosari25030630108-142.png)

\>plot2d("x^2+y^3+x\*y",level=1,r=4,n=100):


![images/TugasAplikom4Kridhosari25030630108-143.png](images/TugasAplikom4Kridhosari25030630108-143.png)

\>plot2d("x^2+2\*y^2-x\*y",level=0:0.1:10,n=100,contourcolor=white,\>hue):


![images/TugasAplikom4Kridhosari25030630108-144.png](images/TugasAplikom4Kridhosari25030630108-144.png)

Juga memungkinkan untuk mengisi set tersebut 


$$a \le f(x,y) \le b$$dengan rentang level.




Dimungkinkan untuk mengisi wilayah nilai untuk fungsi tertentu. Untuk
ini, level harus berupa matriks 2xn. Baris pertama adalah batas bawah
dan baris kedua berisi batas atas. 


\>plot2d(expr,level=[0;1],style="-",color=blue): // 0 <= f(x,y) <= 1


![images/TugasAplikom4Kridhosari25030630108-146.png](images/TugasAplikom4Kridhosari25030630108-146.png)

Plot implisit juga dapat menunjukkan rentang tingkat. Maka level harus
berupa matriks 2xn interval level, di mana baris pertama berisi awal
dan baris kedua berisi akhir setiap interval. Sebagai alternatif,
vektor baris sederhana dapat digunakan untuk level, dan parameter dl
memperluas nilai level ke interval.


\>plot2d("x^4+y^4",r=1.5,level=[0;1],color=blue,style="/"):


![images/TugasAplikom4Kridhosari25030630108-147.png](images/TugasAplikom4Kridhosari25030630108-147.png)

\>plot2d("x^2+y^3+x\*y",level=[0,2,4;1,3,5],style="/",r=2,n=100):


![images/TugasAplikom4Kridhosari25030630108-148.png](images/TugasAplikom4Kridhosari25030630108-148.png)

\>plot2d("x^2+y^3+x\*y",level=-10:20,r=2,style="-",dl=0.1,n=100):


![images/TugasAplikom4Kridhosari25030630108-149.png](images/TugasAplikom4Kridhosari25030630108-149.png)

\>plot2d("sin(x)\*cos(y)",r=pi,\>hue,\>levels,n=100):


![images/TugasAplikom4Kridhosari25030630108-150.png](images/TugasAplikom4Kridhosari25030630108-150.png)

Juga memungkinkan untuk menandai suatu wilayah 


$$a \le f(x,y) \le b.$$Ini dilakukan dengan menambahkan level yang terdiri dari dua baris. 


\>plot2d("(x^2+y^2-1)^3-x^2\*y^3",r=1.3, ...  
\>     style="#",color=red,<outline, ...  
\>     level=[-2;0],n=100):


![images/TugasAplikom4Kridhosari25030630108-152.png](images/TugasAplikom4Kridhosari25030630108-152.png)

Dimungkinkan untuk menentukan tingkat tertentu. Misalnya, kita dapat
memetakan solusi dari sebuah persamaan seperti 


$$x^3-xy+x^2y^2=6$$\>plot2d("x^3-x\*y+x^2\*y^2",r=6,level=1,n=100):


![images/TugasAplikom4Kridhosari25030630108-154.png](images/TugasAplikom4Kridhosari25030630108-154.png)

\>function starplot1 (v, style="/", color=green, lab=none) ...


      if !holding() then clg; endif;
      w=window(); window(0,0,1024,1024);
      h=holding(1);
      r=max(abs(v))*1.2;
      setplot(-r,r,-r,r);
      n=cols(v); t=linspace(0,2pi,n);
      v=v|v[1]; c=v*cos(t); s=v*sin(t);
      cl=barcolor(color); st=barstyle(style);
      loop 1 to n
        polygon([0,c[#],c[#+1]],[0,s[#],s[#+1]],1);
        if lab!=none then
          rlab=v[#]+r*0.1;
          {col,row}=toscreen(cos(t[#])*rlab,sin(t[#])*rlab);
          ctext(""+lab[#],col,row-textheight()/2);
        endif;
      end;
      barcolor(cl); barstyle(st);
      holding(h);
      window(w);
    endfunction
</pre>
Tidak ada grid atau centang sumbu di sini. Selain itu, kami
menggunakan jendela penuh untuk plot. 


Kami memanggil reset sebelum menguji plot ini untuk mengembalikan
default grafis. Ini tidak perlu jika Anda yakin plot Anda berfungsi.


\>reset; starplot1(normal(1,10)+5,color=red,lab=1:10):


![images/TugasAplikom4Kridhosari25030630108-155.png](images/TugasAplikom4Kridhosari25030630108-155.png)

Kadang-kadang, Anda mungkin ingin merencanakan sesuatu yang plot2d
tidak bisa lakukan, tapi hampir. 


Dalam fungsi berikut, kita melakukan plot impuls logaritma. Plot2D
dapat melakukan plot logaritma, tetapi tidak untuk batang impuls. 


\>function logimpulseplot1 (x,y) ...


      {x0,y0}=makeimpulse(x,log(y)/log(10));
      plot2d(x0,y0,>bar,grid=0);
      h=holding(1);
      frame();
      xgrid(ticks(x));
      p=plot();
      for i=-10 to 10;
        if i<=p[4] and i>=p[3] then
           ygrid(i,yt="10^"+i);
        endif;
      end;
      holding(h);
    endfunction
</pre>
Mari kita uji dengan nilai yang terdistribusi secara eksponensial. 


\>aspect(1.5); x=1:10; y=-log(random(size(x)))\*200; ...  
\>   logimpulseplot1(x,y):


![images/TugasAplikom4Kridhosari25030630108-156.png](images/TugasAplikom4Kridhosari25030630108-156.png)

Mari kita animasikan kurva 2D menggunakan plot langsung. Perintah
plot(x,y) hanya memetakan kurva ke dalam jendela plot.
setplot(a,b,c,d) mengatur jendela ini. 


Fungsi wait(0) memaksa plot muncul di jendela grafik. Jika tidak,
penggambaran ulang terjadi dalam interval waktu yang jarang. 


\>function animliss (n,m) ...


    t=linspace(0,2pi,500);
    f=0;
    c=framecolor(0);
    l=linewidth(2);
    setplot(-1,1,-1,1);
    repeat
      clg;
      plot(sin(n*t),cos(m*t+f));
      wait(0);
      if testkey() then break; endif;
      f=f+0.02;
    end;
    framecolor(c);
    linewidth(l);
    endfunction
</pre>
Tekan tombol apa saja untuk menghentikan animasi ini. 


\>animliss(2,3); // lihat hasilnya, jika sudah puas, tekan ENTER


# Logarithmic Plots

EMT menggunakan parameter "logplot" untuk skala logaritmik. 


Plot logaritma dapat diplot menggunakan skala logaritma dalam y dengan
logplot=1, atau menggunakan skala logaritma dalam x dan y dengan
logplot=2, atau dalam x dengan logplot=3. 


 - logplot=1: y-logarithmic  
 - logplot=2: x-y-logarithmic  
 - logplot=3: x-logarithmic  

\>plot2d("exp(x^3-x)\*x^2",1,5,logplot=1):


![images/TugasAplikom4Kridhosari25030630108-157.png](images/TugasAplikom4Kridhosari25030630108-157.png)

\>plot2d("exp(x+sin(x))",0,100,logplot=1):


![images/TugasAplikom4Kridhosari25030630108-158.png](images/TugasAplikom4Kridhosari25030630108-158.png)

\>plot2d("exp(x+sin(x))",10,100,logplot=2):


![images/TugasAplikom4Kridhosari25030630108-159.png](images/TugasAplikom4Kridhosari25030630108-159.png)

\>plot2d("gamma(x)",1,10,logplot=1):


![images/TugasAplikom4Kridhosari25030630108-160.png](images/TugasAplikom4Kridhosari25030630108-160.png)

\>plot2d("log(x\*(2+sin(x/100)))",10,1000,logplot=3):


![images/TugasAplikom4Kridhosari25030630108-161.png](images/TugasAplikom4Kridhosari25030630108-161.png)

This does also work with data plots.


\>x=10^(1:20); y=x^2-x;

\>plot2d(x,y,logplot=2):


![images/TugasAplikom4Kridhosari25030630108-162.png](images/TugasAplikom4Kridhosari25030630108-162.png)

# Latihan Soal Plot 2D dengan EMT

Bagian ini menyajikan delapan contoh soal matematika beserta langkah
penyelesaiannya melalui pembuatan grafik dua dimensi (2D). 


## Soal 1_Grafik Fungsi Kuadrat (Parabola) 

Gambarkan kurva f(x) = x² - 4x + 3. Tentukan titik potong sumbu-X,
titik potong sumbuY, dan titik puncak, kemudian tandai titik-titik
tersebut pada grafik.




Mendefinisikan fungsi dan memfaktorkan Fungsi disimpan sebagai
ekspresi simbolik expr, kemudian difaktorkan untuk membantu memperoleh
akar. 


\>expr &= x^2-4\*x+3;

\>$&factor(expr) 


$$\left(x-3\right)\,\left(x-1\right)$$Titik potong sumbu-X diperoleh dengan menyelesaikan persamaan expr =
0. 


\>$&solve(expr=0,x) 


$$\left[ x=3 , x=1 \right] $$Titik stasioner diperoleh dengan menyelesaikan turunan pertama sama
dengan nol. Nilai y dihitung dengan memasukkan x0 ke fungsi.  


\>$&diff(expr,x) 


$$2\,x-4$$\>x0=solve(&diff(expr,x),1); 

\>y0=expr(x0) 


    -1

Titik potong sumbu-Y diperoleh dengan substitusi x = 0. 


\>$&expr with x=0


$$3$$Kurva digambar pada interval -1 sampai 5. Titik akar, titik potong
sumbu-Y, dan titik puncak ditambahkan sebagai titik merah. 


\>plot2d(expr,-1,5,title="f(x)=x^2-4\*x+3",xl="x",yl="f(x)",grid=6);

\>plot2d([1,3,0,x0],[0,0,3,y0],\>points,\>add,color=red); 

\>label("Puncak",x0,y0,pos="lc"); 

\>label("(1,0)",1,0,pos="bc"); 

\>label("(3,0)",3,0,pos="bc"); 

\>label("(0,3)",0,3,pos="lc"): 


![images/TugasAplikom4Kridhosari25030630108-167.png](images/TugasAplikom4Kridhosari25030630108-167.png)

Grafik berbentuk parabola terbuka ke atas karena koefisien x² positif.
Kurva memotong sumbu-X di (1,0) dan (3,0), memotong sumbu-Y di (0,3),
serta memiliki titik minimum di (2,-1). 


## Soal 2_Grafik Fungsi Polinomial Kubik 

Gambarkan kurva f(x) = x³ - 3x. Tentukan titik potong sumbu-X dan
titik stasioner, kemudian tandai pada grafik. 


Mendefinisikan fungsi dan memfaktorkan 


Faktorisasi membantu menentukan akar-akar fungsi. 


\>expr &= x^3-3\*x; 

\>$&factor(expr) 


$$x\,\left(x^2-3\right)$$\>$&solve(expr=0,x)


$$\left[ x=-\sqrt{3} , x=\sqrt{3} , x=0 \right] $$\>$&diff(expr,x)


$$3\,x^2-3$$\>x1=solve(&diff(expr,x),-1);

\>y1=expr(x1);

\>x2=solve(&diff(expr,x),1);

\>y2=expr(x2);

\>x1, y1


    -1
    2

\>x2, y2


    1
    -2

\>plot2d(expr,-2.5,2.5,-5,5,title="f(x)=x^3-3\*x",xl="x",yl="f(x)",grid=6);

\>plot2d([-sqrt(3),0,sqrt(3),x1,x2],[0,0,0,y1,y2],\>points,\>add,color=red);

\>label("Maksimum lokal",x1,y1,pos="lc");

\>label("Minimum lokal",x2,y2,pos="rc"):


![images/TugasAplikom4Kridhosari25030630108-171.png](images/TugasAplikom4Kridhosari25030630108-171.png)

Mendefinisikan Kurva berbentuk kubik menyerupai huruf S. Grafik
memotong sumbu-X di tiga titik. Titik (-1,2) merupakan maksimum lokal,
sedangkan (1,-2) merupakan minimum lokal. 


## Soal 3_Grafik Fungsi Sinus 



Gambarkan grafik f(x) = sin(x) pada interval 0 = x = 2p. Tentukan
titik potong sumbu-X, nilai maksimum, dan nilai minimum.  


Fungsi sinus merupakan fungsi periodik dengan periode 2p dan amplitudo
1. Nilainya berada pada interval -1 sampai 1. 


\>expr &= sin(x);

\>$&expr


$$\sin x$$\>$&solve(expr=0,x)


$$\left[ x=0 \right] $$\>$&diff(expr,x)


$$\cos x$$\>$&solve(cos(x)=0,x)


$$\left[ x=\frac{\pi}{2} \right] $$\>plot2d(expr,0,2\*pi,-1.2,1.2,title="f(x)=sin(x)",xl="x",yl="f(x)",grid=6,color=blue,thickness=2);

\>plot2d([0,pi,2\*pi,pi/2,3\*pi/2],[0,0,0,1,-1],\>points,\>add,color=red);

\>label("Maksimum",pi/2,1,pos="tc");

\>label("Minimum",3\*pi/2,-1,pos="bc"):


![images/TugasAplikom4Kridhosari25030630108-176.png](images/TugasAplikom4Kridhosari25030630108-176.png)

Titik potong sumbu-X: (0,0), (\pi,0), dan (2\pi,0). Nilai maksimum 1
terjadi pada x = \pi/2, sedangkan nilai minimum -1 terjadi pada x =
3\pi/2. 


Analisis hasil grafik 


Grafik membentuk gelombang sinus satu periode penuh. Kurva dimulai
dari (0,0), naik ke maksimum, turun melewati (\pi,0), mencapai
minimum, lalu kembali ke (2\pi,0). 


## Soal 4_ Grafik Fungsi Trigonometri Gabungan 

Gambarkan f(x) = sin(x) + cos(2x) pada interval 0 = x = 2\pi. Tentukan
titik-titik stasionernya. Penjumlahan fungsi trigonometri menghasilkan
gelombang gabungan. Titik stasioner dapat diperoleh dengan
menyelesaikan turunan pertama sama dengan nol.


\>expr &= sin(x)+cos(2\*x);

\>$&expr


$$\cos \left(2\,x\right)+\sin x$$\>$&diff(expr,x)


$$\cos x-2\,\sin \left(2\,x\right)$$\>x1=asin(1/4); x2=pi/2; x3=pi-asin(1/4); x4=3\*pi/2;

\>plot2d(expr,0,2\*pi,-2,2,title="f(x)=sin(x)+cos(2\*x)",xl="x",yl="f(x)",grid=6,color=blue,thickness=2):


![images/TugasAplikom4Kridhosari25030630108-179.png](images/TugasAplikom4Kridhosari25030630108-179.png)

Hasil perhitungan 


Turunan pertama adalah f'(x) = cos(x) - 2sin(2x). Dengan identitas
sin(2x) = 2sin(x)cos(x), persamaan stasioner dapat ditulis cos(x)(1 -
4sin(x)) = 0. Solusi pada interval [0,2p] diperoleh dari cos(x) = 0
atau sin(x) = 1/4. 


Analisis hasil grafik 


Grafik merupakan gelombang gabungan, bukan gelombang sinus sederhana.
Bentuknya dipengaruhi oleh penjumlahan sin(x) yang berperiode 2p dan
cos(2x) yang berperiode p. Perubahan arah kurva terjadi pada
titik-titik stasioner. 


## Soal 5_ Grafik Fungsi Eksponensial 

Gambarkan f(x) = e^(-x) pada interval -2 = x = 5. Tentukan turunan
pertama dan jelaskan grafik. 




Fungsi eksponensial dengan basis e memiliki turunan d(e^u)/dx = e^u
u'. Turunan dapat digunakan untuk menentukan sifat naik atau turun.




Gunakan exp(-x) untuk menyatakan e pangkat -x pada EMT. 


\>expr &= exp(-x);

\>$&expr


$$e^ {- x }$$\>$&diff(expr,x)


$$-e^ {- x }$$\>$&expr with x=0


$$1$$\>plot2d(expr,-2,5,-0.2,8,title="f(x)=exp(-x)",xl="x",yl="f(x)",grid=6,color=green,thickness=2);

\>plot2d(0,1,\>points,\>add,color=red);

\>label("(0,1)",0,1,pos="lc"):


![images/TugasAplikom4Kridhosari25030630108-183.png](images/TugasAplikom4Kridhosari25030630108-183.png)

Hasil perhitungan


Turunan pertama f'(x) = -e^(-x). Karena e^(-x) selalu positif, turunan
selalu negatif. Selain itu, f(0) = 1.


Analisis hasil grafik


Grafik merupakan kurva eksponensial menurun. Grafik melewati (0,1),
bernilai positif untuk semua x, dan semakin mendekati sumbu-X ketika x
membesar. Sumbu-X merupakan asimtot horizontal.


## Soal 6_ Grafik Fungsi Eksponensial dan Turunannya

Diketahui fungsi eksponensial:


$$f(x)=e^{-x^2}$$Tentukan turunan pertama dan turunan kedua dari fungsi tersebut.
Kemudian, gambarkan grafik fungsi f(x) dan turunan pertamanya pada
interval -2 &lt;= x &lt;= 2 menggunakan Maxima.


Fungsi eksponensial ini memiliki bentuk grafik menyerupai lonceng yang
simetris terhadap sumbu y. Turunannya dapat digunakan untuk melihat
perubahan nilai fungsi pada setiap interval.


\>function f(x) &= exp(-x^2)


    
                                        2
                                     - x
                                    E
    

\>&diff(f(x),x)


    
                                           2
                                        - x
                                 - 2 x E
    

\>&diff(f(x),x,2)


    
                                      2         2
                                2  - x       - x
                             4 x  E     - 2 E
    

\>plot2d(f,-2,2)

\>plot2d(&diff(f(x),x),\>add,color=red,style="--"):


![images/TugasAplikom4Kridhosari25030630108-185.png](images/TugasAplikom4Kridhosari25030630108-185.png)

Analisis Hasil Perhitungan 


Turunan pertama fungsi adalah f'(x)=-2xe^{-x^2}, sedangkan turunan
keduanya adalah f''(x)=(4x^22)e^{-x^2}.




Analisis Hasil Grafik 


Grafik fungsi (f(x)=e^{-x^2} membentuk kurva menyerupai lonceng dengan
titik maksimum di x=0, yaitu sebesar 1. Sementara itu, grafik turunan
pertamanya menunjukkan bahwa fungsi meningkat ketika (x&lt;0) dan menurun
ketika (x&gt;0). Kedua grafik berpotongan pada titik (x=0), yang
merupakan titik stasioner fungsi awal.


## Soal 7_ Grafik Kurva Parametrik (Kurva Lissajous) 

Gambarkan kurva parametrik yang dinyatakan oleh persamaan x = sin(8t)
dan y = cos(7t) pada interval 0 &lt;= t &lt;= 2\pi. Buatlah grafik kurva
tersebut menggunakan Maxima dengan tampilan biasa dan tampilan 


berwarna. 


Kurva Lissajous merupakan kurva yang terbentuk dari perpaduan dua
fungsi trigonometri dengan frekuensi berbeda. Bentuk grafik
dipengaruhi oleh perbandingan frekuensi dan hubungan antara kedua
fungsi tersebut.


\>t=linspace(0,2\*pi,500);

\>x=sin(5\*t);

\>y=cos(7\*t);

\>plot2d(x,y):


![images/TugasAplikom4Kridhosari25030630108-186.png](images/TugasAplikom4Kridhosari25030630108-186.png)

\>plot2d(x,y,\>filled,fillcolor=red,style="/",r=1.5):


![images/TugasAplikom4Kridhosari25030630108-187.png](images/TugasAplikom4Kridhosari25030630108-187.png)

Hasil Perhitungan 


Persamaan parametrik yang digunakan adalah: 


dengan 0 = ?? = 2??. 


$$x=sin(8t) $$$$y=cos(7t)$$

dengan


$$0<=t<=2\pi $$Analisis Hasil Grafik 


Grafik menghasilkan pola kurva tertutup yang saling berpotongan dan
membentuk beberapa lengkungan simetris. Pola tersebut terbentuk karena
adanya perbedaan frekuensi antara fungsi sinus dan kosinus, yaitu 8
dan 7. Seluruh kurva berada dalam rentang koordinat 


$$(-1\leq x\leq 1) dan (-1\leq y\leq 1). $$# Rujukan Lengkap Fungsi plot2d()

  function plot2d (xv, yv, btest, a, b, c, d, xmin, xmax, r, n,  ..  
  logplot, grid, frame, framecolor, square, color, thickness, style, ..  
  auto, add, user, delta, points, addpoints, pointstyle, bar, histogram,  ..  
  distribution, even, steps, own, adaptive, hue, level, contour,  ..  
  nc, filled, fillcolor, outline, title, xl, yl, maps, contourcolor, ..  
  contourwidth, ticks, margin, clipping, cx, cy, insimg, spectral,  ..  
  cgrid, vertical, smaller, dl, niveau, levels)  

Multipurpose plot function for plots in the plane (2D plots). This function can do
plots of functions of one variables, data plots, curves in the plane, bar plots, grids
of complex numbers, and implicit plots of functions of two variables.


Parameters




x,y       : equations, functions or data vectors


a,b,c,d   : Plot area (default a=-2,b=2)


r         : if r is set, then a=cx-r, b=cx+r, c=cy-r, d=cy+r


            r can be a vector [rx,ry] or a vector [rx1,rx2,ry1,ry2].


xmin,xmax : range of the parameter for curves


auto      : Determine y-range automatically (default)


square    : if true, try to keep square x-y-ranges


n         : number of intervals (default is adaptive)


grid      : 0 = no grid and labels,


            1 = axis only,


            2 = normal grid (see below for the number of grid lines)


            3 = inside axis


            4 = no grid


            5 = full grid including margin


            6 = ticks at the frame


            7 = axis only


            8 = axis only, sub-ticks


frame     : 0 = no frame


framecolor: color of the frame and the grid


margin    : number between 0 and 0.4 for the margin around the plot


color     : Color of curves. If this is a vector of colors,


            it will be used for each row of a matrix of plots. In the case of


            point plots, it should be a column vector. If a row vector or a


            full matrix of colors is used for point plots, it will be used for


            each data point.


thickness : line thickness for curves


            This value can be smaller than 1 for very thin lines.


style     : Plot style for lines, markers, and fills.


            For points use


            "[]", "&lt;&gt;", ".", "..", "...",


            "*", "+", "|", "-", "o"


            "[]#", "&lt;&gt;#", "o#" (filled shapes)


            "[]w", "&lt;&gt;w", "ow" (non-transparent)


            For lines use


            "-", "--", "-.", ".", ".-.", "-.-", "-&gt;"


            For filled polygons or bar plots use


            "#", "#O", "O", "/", "\", "\/",


            "+", "|", "-", "t"


points    : plot single points instead of line segments


addpoints : if true, plots line segments and points


add       : add the plot to the existing plot


user      : enable user interaction for functions


delta     : step size for user interaction


bar       : bar plot (x are the interval bounds, y the interval values)


histogram : plots the frequencies of x in n subintervals


distribution=n : plots the distribution of x with n subintervals


even      : use inter values for automatic histograms.


steps     : plots the function as a step function (steps=1,2)


adaptive  : use adaptive plots (n is the minimal number of steps)


level     : plot level lines of an implicit function of two variables


outline   : draws boundary of level ranges.




If the level value is a 2xn matrix, ranges of levels will be drawn


in the color using the given fill style. If outline is true, it


will be drawn in the contour color. Using this feature, regions of


f(x,y) between limits can be marked.




hue       : add hue color to the level plot to indicate the function


            value


contour   : Use level plot with automatic levels


nc        : number of automatic level lines


title     : plot title (default "")


xl, yl    : labels for the x- and y-axis


smaller   : if &gt;0, there will be more space to the left for labels.


vertical  :


  Turns vertical labels on or off. This changes the global variable


  verticallabels locally for one plot. The value 1 sets only vertical


  text, the value 2 uses vertical numerical labels on the y axis.


filled    : fill the plot of a curve


fillcolor : fill color for bar and filled curves


outline   : boundary for filled polygons


logplot   : set logarithmic plots


            1 = logplot in y,


            2 = logplot in xy,


            3 = logplot in x


own       :


  A string, which points to an own plot routine. With &gt;user, you get


  the same user interaction as in plot2d. The range will be set


  before each call to your function.


maps      : map expressions (0 is faster), functions are always mapped.


contourcolor : color of contour lines


contourwidth : width of contour lines


clipping  : toggles the clipping (default is true)


title     :


  This can be used to describe the plot. The title will appear above


  the plot. Moreover, a label for the x and y axis can be added with


  xl="string" or yl="string". Other labels can be added with the


  functions label() or labelbox(). The title can be a unicode


  string or an image of a Latex formula.


cgrid     :


  Determines the number of grid lines for plots of complex grids.


  Should be a divisor of the the matrix size minus 1 (number of


  subintervals). cgrid can be a vector [cx,cy].


Overview


The function can plot


* 
expressions, call collections or functions of one variable,

* 
parametric curves,

* 
x data against y data,

* 
implicit functions,

* 
bar plots,

* 
complex grids,

* 
polygons.


If a function or expression for xv is given, plot2d() will compute


values in the given range using the function or expression. The


expression must be an expression in the variable x. The range must


be defined in the parameters a and b unless the default range


[-2,2] should be used. The y-range will be computed automatically,


unless c and d are specified, or a radius r, which yields the range


[-r,r] for x and y. For plots of functions, plot2d will use an


adaptive evaluation of the function by default. To speed up the


plot for complicated functions, switch this off with &lt;adaptive, and


optionally decrease the number of intervals n. Moreover, plot2d()


will by default use mapping. I.e., it will compute the plot element


for element. If your expression or your functions can handle a


vector x, you can switch that off with &lt;maps for faster evaluation.


Note that adaptive plots are always computed element for element. 


If functions or expressions for both xv and for yv are specified,


plot2d() will compute a curve with the xv values as x-coordinates


and the yv values as y-coordinates. In this case, a range should be


defined for the parameter using xmin, xmax. Expressions contained


in strings must always be expressions in the parameter variable x.


