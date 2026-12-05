# Visualisasi dan Perhitungan Geometri dengan EMT
Euler menyediakan beberapa fungsi untuk melakukan visualisasi dan perhitungan geometri, baik
secara numerik maupun analitik (seperti biasanya tentunya, menggunakan Maxima).
Fungsi-fungsi untuk visualisasi dan perhitungan geometeri tersebut disimpan di dalam file
program "geometry.e", sehingga file tersebut harus dipanggil sebelum menggunakan
fungsi-fungsi atau perintah-perintah untuk geometri.


\>load geometry


    Numerical and symbolic geometry.

## Fungsi-fungsi Geometri

Fungsi-fungsi untuk Menggambar Objek Geometri:


  defaultd:=textheight()*1.5: nilai asli untuk parameter d  
  setPlotrange(x1,x2,y1,y2): menentukan rentang x dan y pada bidang koordinat  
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
  lineCircleIntersections(g, c): titik potong garis g dan lingkran c  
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
  triplespread(sa,sb,sc): persamaan 3 spread sa,sb,sc yang memebntuk suatu segitiga  
  doublespread(sa): Spread sudut rangkap Spread 2*phi, dengan sa=sin(phi)^2 spread a.  

## Contoh 1: Luas, Lingkaran Luar, Lingkaran Dalam Segitiga

Untuk menggambar objek-objek geometri, langkah pertama adalah menentukan rentang sumbu-sumbu
koordinat. Semua objek geometri akan digambar pada satu bidang koordinat, sampai didefinisikan
bidang koordinat yang baru.


\>setPlotRange(-0.5,2.5,-0.5,2.5); // mendefinisikan bidang koordinat baru 


Sekarang tentukan tiga titik, lalu gambarkan ketiganya.


\>A=[1,0]; plotPoint(A,"A"); // definisi dan gambar tiga titik

\>B=[0,1]; plotPoint(B,"B");

\>C=[2,2]; plotPoint(C,"C");


Selanjutnya, gambarkan ketiga ruas garis tersebut.


\>plotSegment(A,B,"c"); // c=AB

\>plotSegment(B,C,"a"); // a=BC

\>plotSegment(A,C,"b"); // b=AC


Fungsi-fungsi geometri mencakup fungsi untuk membuat garis dan
lingkaran.


Format garis adalah `[a,b,c]`, yang menyatakan persamaan garis
\\(ax+by=c\\).


\>lineThrough(B,C) // garis yang melalui B dan C


    [-1,  2,  2]

Gambarkan garis yang tegak lurus terhadap BC dan melalui titik A.


\>h=perpendicular(A,lineThrough(B,C)); // garis h tegak lurus BC melalui A


Tentukan titik potong garis tersebut dengan BC.


\>D=lineIntersection(h,lineThrough(B,C)); // D adalah titik potong h dan BC


Gambarkan itu


\>plotPoint(D,value=1); // koordinat D ditampilkan

\>aspect(1); plotSegment(A,D): // tampilkan semua gambar hasil plot...()


![images/TugasAplikom7Kridhosari25030630108-001.png](images/TugasAplikom7Kridhosari25030630108-001.png)

Hitung luas ABC:


\>norm(A-D)\*norm(B-C)/2 // AD=norm(A-D), BC=norm(B-C)


    1.5

Bandingkan dengan rumus determinan.


\>areaTriangle(A,B,C) // hitung luas segitiga langusng dengan fungsi


    1.5

Cara lain menghitung luas segitigas ABC:


\>distance(A,D)\*distance(B,C)/2


    1.5

Sudut di titik C.


\>degprint(computeAngle(B,C,A))


    36°52'11.63''

Sekarang gambarkan lingkaran luar segitiga (lingkaran yang melalui
ketiga titik sudut segitiga).


\>c=circleThrough(A,B,C); // lingkaran luar segitiga ABC

\>R=getCircleRadius(c); // jari2 lingkaran luar 

\>O=getCircleCenter(c); // titik pusat lingkaran c 

\>plotPoint(O,"O"); // gambar titik "O"

\>plotCircle(c,"Lingkaran luar segitiga ABC"):


![images/TugasAplikom7Kridhosari25030630108-002.png](images/TugasAplikom7Kridhosari25030630108-002.png)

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


![images/TugasAplikom7Kridhosari25030630108-003.png](images/TugasAplikom7Kridhosari25030630108-003.png)

## Latihan

1. Tentukan ketiga titik singgung lingkaran dalam dengan sisi-sisi
segitiga ABC.


2. Gambar segitiga dengan titik-titik sudut ketiga titik singgung
tersebut. Merupakan segitiga apakah itu?


3. Hitung luas segitiga tersebut.


4. Tunjukkan bahwa garis bagi sudut yang ke tiga juga melalui titik
pusat lingkaran dalam.


5. Gambar jari-jari lingkaran dalam.


6. Hitung luas lingkaran luar dan luas lingkaran dalam segitiga ABC.
Adakah hubungan antara luas kedua lingkaran tersebut dengan luas
segitiga ABC?


# Contoh 2: Geometri Smbolik

Kita dapat melakukan perhitungan geometri secara eksak dan simbolis
menggunakan Maxima.


erkas geometry.e menyediakan fungsi-fungsi yang sama (dan lebih banyak
lagi) di Maxima. Namun, kita dapat menggunakan perhitungan simbolis
sekarang.


\>A &= [1,0]; B &= [0,1]; C &= [2,2]; // menentukan tiga titik A, B, C


Fungsi untuk garis dan lingkaran bekerja sama seperti fungsi Euler,
tetapi menyediakan perhitungan simbolis.


\>c &= lineThrough(B,C) // c=BC


    
                                 [- 1, 2, 2]
    

Kita dapat memperoleh persamaan garis dengan mudah.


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

## Perpotongan Garis dan Lingkaran

Tentu saja, kita juga dapat mencari titik potong antara garis dan
lingkaran, serta antara dua lingkaran.


\>A &:= [1,0]; c=circleWithCenter(A,4);

\>B &:= [1,2]; C &:= [2,1]; l=lineThrough(B,C);

\>setPlotRange(5); plotCircle(c); plotLine(l);


Perpotongan antara sebuah garis dan lingkaran menghasilkan dua titik
serta jumlah titik potongnya.


\>{P1,P2,f}=lineCircleIntersections(l,c);

\>P1, P2, f


    [4.64575,  -1.64575]
    [-0.645751,  3.64575]
    2

\>plotPoint(P1); plotPoint(P2):


![images/TugasAplikom7Kridhosari25030630108-017.png](images/TugasAplikom7Kridhosari25030630108-017.png)

The same in Maxima.


\>c &= circleWithCenter(A,4) // lingkaran dengan pusat A jari-jari 4


    
                                  [1, 0, 4]
    

\>l &= lineThrough(B,C) // garis l melalui B dan C


    
                                  [1, 1, 3]
    

\>$lineCircleIntersections(l,c) | radcan, // titik potong lingkaran c dan garis l


$$\left[ \left[ \sqrt{7}+2 , 1-\sqrt{7} \right]  , \left[ 2-\sqrt{7}
  , \sqrt{7}+1 \right]  \right] $$Akan ditunjukkan bahwa sudut-sudut yang menghadap bsuusr yang sama adalah sama besar.


\>C=A+normalize([-2,-3])\*4; plotPoint(C); plotSegment(P1,C); plotSegment(P2,C);

\>degprint(computeAngle(P1,C,P2))


    69°17'42.68''

\>C=A+normalize([-4,-3])\*4; plotPoint(C); plotSegment(P1,C); plotSegment(P2,C);

\>degprint(computeAngle(P1,C,P2))


    69°17'42.68''

\>insimg;


![images/TugasAplikom7Kridhosari25030630108-019.png](images/TugasAplikom7Kridhosari25030630108-019.png)

## Garis Sumbu

Berikut adalah langkah-langkah menggambar garis sumbu ruas garis AB:


1. Gambar lingkaran dengan pusat A melalui B.


2. Gambar lingkaran dengan pusat B melalui A.


3. Tarik garis melallui kedua titik potong kedua lingkaran tersebut. Garis ini merupakan
garis sumbu (melalui titik tengah dan tegak lurus) AB.


\>A=[2,2]; B=[-1,-2];

\>c1=circleWithCenter(A,distance(A,B));

\>c2=circleWithCenter(B,distance(A,B));

\>{P1,P2,f}=circleCircleIntersections(c1,c2);

\>l=lineThrough(P1,P2);

\>setPlotRange(5); plotCircle(c1); plotCircle(c2);

\>plotPoint(A); plotPoint(B); plotSegment(A,B); plotLine(l):


![images/TugasAplikom7Kridhosari25030630108-020.png](images/TugasAplikom7Kridhosari25030630108-020.png)

Selanjutnya, kita melakukan hal yang sama di Maxima dengan menggunakan
koordinat umum.


\>A &= [a1,a2]; B &= [b1,b2];

\>c1 &= circleWithCenter(A,distance(A,B));

\>c2 &= circleWithCenter(B,distance(A,B));

\>P &= circleCircleIntersections(c1,c2); P1 &= P[1]; P2 &= P[2];


Persamaan-persamaan untuk titik potongnya cukup rumit. Namun, kita
dapat menyederhanakannya dengan menyelesaikan persamaan terhadap y.


\>g &= getLineEquation(lineThrough(P1,P2),x,y);

\>$solve(g,y)


$$\left[ y=\frac{-\left(2\,{\it b_1}-2\,{\it a_1}\right)\,x+{\it b_2}
 ^2+{\it b_1}^2-{\it a_2}^2-{\it a_1}^2}{2\,{\it b_2}-2\,{\it a_2}}
  \right] $$Hasil ini memang sama dengan garis sumbu tegak lurus, yang dihitung
dengan cara yang sepenuhnya berbeda.


\>$solve(getLineEquation(middlePerpendicular(A,B),x,y),y)


$$\left[ y=\frac{-\left(2\,{\it b_1}-2\,{\it a_1}\right)\,x+{\it b_2}
 ^2+{\it b_1}^2-{\it a_2}^2-{\it a_1}^2}{2\,{\it b_2}-2\,{\it a_2}}
  \right] $$\>h &=getLineEquation(lineThrough(A,B),x,y);

\>$solve(h,y)


$$\left[ y=\frac{\left({\it b_2}-{\it a_2}\right)\,x-{\it a_1}\,
 {\it b_2}+{\it a_2}\,{\it b_1}}{{\it b_1}-{\it a_1}} \right] $$Perhatikan hasil kali gradien garis g dan h adalah:


$$\frac{-(b_1-a_1)}{(b_2-a_2)}\times \frac{(b_2-a_2)}{(b_1-a_1)} = -1.$$Artinya kedua garis tegak lurus.


\>&remvalue(a,b,c,d,la);


# Contoh 3: Rumus Heron

Rumus Heron menyatakan bahwa luas segitiga dengan panjang sisi-sisi a,
b dan c adalah:


$$L = \sqrt{s(s-a)(s-b)(s-c)}\quad \text{ dengan } s=(a+b+c)/2,$$atau bisa ditulis dalam bentuk lain:


$$L = \frac{1}{4}\sqrt{(a+b+c)(b+c-a)(a+c-b)(a+b-c)}$$Untuk membuktikan hal ini kita misalkan C(0,0), B(a,0) dan A(x,y),
b=AC, c=AB. Luas segitiga ABC adalah


$$L_{\triangle ABC}=\frac{1}{2}a\times y.$$Nilai y didapat dengan menyelesaikan sistem persamaan:


$$x^2+y^2=b^2, \quad (x-a)^2+y^2=c^2.$$\>setPlotRange(-1,10,-1,8); plotPoint([0,0], "C(0,0)"); plotPoint([5.5,0], "B(a,0)");  ...  
\>    plotPoint([7.5,6], "A(x,y)");

\>plotSegment([0,0],[5.5,0], "a",25); plotSegment([5.5,0],[7.5,6],"c",15);  ...  
\>   plotSegment([0,0],[7.5,6],"b",25); 

\>plotSegment([7.5,6],[7.5,0],"t=y",25):


![images/TugasAplikom7Kridhosari25030630108-029.png](images/TugasAplikom7Kridhosari25030630108-029.png)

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
 \right)\,\left(c+b+a\right)}}{2\,a}$$Kita memperoleh Rumus Heron.


\>function H(a,b,c) &= sqrt(factor((ysol\*a/2)^2)); $'H(a,b,c)=H(a,b,c)


$$H\left(a , b , c\right)=\frac{\sqrt{\left(-c+b+a\right)\,\left(c-b+
 a\right)\,\left(c+b-a\right)\,\left(c+b+a\right)}}{4}$$\>$'Luas=H(2,5,6) // luas segitiga dengan panjang sisi-sisi 2, 5, 6


$${\it Luas}=\frac{3\,\sqrt{39}}{4}$$Tentu saja, setiap segitiga siku-siku merupakan kasus yang sudah
dikenal luas.


\>H(3,4,5) //luas segitiga siku-siku dengan panjang sisi 3, 4, 5


    6

Dan juga jelas bahwa segitiga ini memiliki luas maksimum dengan
panjang dua sisinya 3 dan 4.


\>aspect (1.5); plot2d(&H(3,4,x),1,7): // Kurva luas segitiga sengan panjang sisi 3, 4, x (1<= x <=7)


![images/TugasAplikom7Kridhosari25030630108-033.png](images/TugasAplikom7Kridhosari25030630108-033.png)

The general case works too.


\>$solve(diff(H(a,b,c)^2,c)=0,c)


$$\left[ c=-\sqrt{b^2+a^2} , c=\sqrt{b^2+a^2} , c=0 \right] $$Sekarang, mari kita cari himpunan semua titik yang memenuhi (b+c=d)
untuk suatu konstanta (d). Bentuk ini dikenal sebagai elips.


\>s1 &= subst(d-c,b,sol[2]); $s1


$$\left[ x=\frac{\left(d-c\right)^2-c^2+a^2}{2\,a} , y=\frac{\sqrt{-
 \left(d-c\right)^4+2\,c^2\,\left(d-c\right)^2+2\,a^2\,\left(d-c
 \right)^2-c^4+2\,a^2\,c^2-a^4}}{2\,a} \right] $$Buat fungsi-fungsi dari persamaan ini


\>function fx(a,c,d) &= rhs(s1[1]); $fx(a,c,d), function fy(a,c,d) &= rhs(s1[2]); $fy(a,c,d)


$$\frac{\left(d-c\right)^2-c^2+a^2}{2\,a}$$$$\frac{\sqrt{-\left(d-c\right)^4+2\,c^2\,\left(d-c\right)^2+2\,a^2\,
 \left(d-c\right)^2-c^4+2\,a^2\,c^2-a^4}}{2\,a}$$Sekarang kita dapat menggambarkan himpunan titik tersebut. Nilai b
bervariasi dari 1 hingga 4. Seperti yang telah diketahui,


kita akan memperoleh sebuah elips.


\>aspect(1); plot2d(&fx(3,x,5),&fy(3,x,5),xmin=1,xmax=4,square=1):


![images/TugasAplikom7Kridhosari25030630108-038.png](images/TugasAplikom7Kridhosari25030630108-038.png)

Kita dapat memeriksa persamaan umum elips ini, yaitu:


$$\frac{(x-x_m)^2}{u^2}+\frac{(y-y_m)}{v^2}=1,$$dengan (xm,ym) sebagai pusat elips, sedangkan u dan v adalah setengah
sumbunya.


\>$ratsimp((fx(a,c,d)-a/2)^2/u^2+fy(a,c,d)^2/v^2 with [u=d/2,v=sqrt(d^2-a^2)/2])


$$1$$Kita melihat bahwa tinggi segitiga, dan dengan demikian luasnya,
mencapai nilai maksimum ketika x = 0. Jadi, luas segitiga dengan
jumlah panjang sisi a + b + c = d akan maksimum jika segitiga tersebut
merupakan segitiga sama sisi. Selanjutnya, kita ingin membuktikan hal
ini secara analitis.


\>eqns &= [diff(H(a,b,d-(a+b))^2,a)=0,diff(H(a,b,d-(a+b))^2,b)=0]; $eqns


$$\left[ \frac{d\,\left(d-2\,a\right)\,\left(d-2\,b\right)}{8}-\frac{
 \left(-d+2\,b+2\,a\right)\,d\,\left(d-2\,b\right)}{8}=0 , \frac{d\,
 \left(d-2\,a\right)\,\left(d-2\,b\right)}{8}-\frac{\left(-d+2\,b+2\,
 a\right)\,d\,\left(d-2\,a\right)}{8}=0 \right] $$Kita memperoleh beberapa nilai minimum, yang berkaitan dengan segitiga
yang memiliki salah satu sisi sepanjang 0, serta solusi a = b = c =
d/3.


\>$solve(eqns,[a,b])


$$\left[ \left[ a=\frac{d}{3} , b=\frac{d}{3} \right]  , \left[ a=0
  , b=\frac{d}{2} \right]  , \left[ a=\frac{d}{2} , b=0 \right]  , 
 \left[ a=\frac{d}{2} , b=\frac{d}{2} \right]  \right] $$Ada juga metode Lagrange, yaitu memaksimumkan H(a,b,c)² dengan kendala
a + b + c = d.


\>&solve([diff(H(a,b,c)^2,a)=la,diff(H(a,b,c)^2,b)=la, ...  
\>      diff(H(a,b,c)^2,c)=la,a+b+c=d],[a,b,c,la])


    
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
    

Kita dapat membuat grafik dari situasi ini.


Pertama, tentukan titik-titiknya di Maxima.


\>A &= at([x,y],sol[2]); $A


$$\left[ \frac{-c^2+b^2+a^2}{2\,a} , \frac{\sqrt{-c^4+2\,b^2\,c^2+2\,
 a^2\,c^2-b^4+2\,a^2\,b^2-a^4}}{2\,a} \right] $$\>B &= [0,0]; $B, C &= [a,0]; $C


$$\left[ 0 , 0 \right] $$$$\left[ a , 0 \right] $$Kemudian, tentukan rentang grafik, lalu gambarkan titik-titik
tersebut.


\>setPlotRange(0,5,-2,3); ...  
\>   a=4; b=3; c=2; Bplot=[0,0]; Cplot=[a,0];

\>xplot=(a^2+b^2-c^2)/(2\*a); Aplot=[xplot,sqrt(b^2-xplot^2)];

\>plotPoint(Bplot,"B"); plotPoint(Cplot,"C"); plotPoint(Aplot,"A"):


![images/TugasAplikom7Kridhosari25030630108-046.png](images/TugasAplikom7Kridhosari25030630108-046.png)

Gambarkan ruas-ruas garis tersebut.


\>plotSegment(Aplot,Cplot); plotSegment(Bplot,Cplot); plotSegment(Bplot,Aplot):


![images/TugasAplikom7Kridhosari25030630108-047.png](images/TugasAplikom7Kridhosari25030630108-047.png)

\>hPlot=middlePerpendicular(Aplot,Bplot); gPlot=middlePerpendicular(Bplot,Cplot);

\>Uplot=lineIntersection(hPlot,gPlot);

\>plotPoint(Uplot); plotCircle(circleWithCenter(Uplot,distance(Uplot,Cplot))):


![images/TugasAplikom7Kridhosari25030630108-048.png](images/TugasAplikom7Kridhosari25030630108-048.png)

Hitung garis sumbu tegak lurus di Maxima.


\>h &= middlePerpendicular(A,B); g &= middlePerpendicular(B,C);


Dan titik pusat lingkaran.


\>U &= lineIntersection(h,g);


Kita memperoleh rumus untuk jari-jari lingkaran luar segitiga.


\>&assume(a\>0,b\>0,c\>0); $distance(U,B) | radcan


$$\frac{i\,a\,b\,c}{\sqrt{c-b-a}\,\sqrt{c-b+a}\,\sqrt{c+b-a}\,\sqrt{c
 +b+a}}$$\>load geometry


    Numerical and symbolic geometry.

Mari kita tambahkan ini ke dalam gambar.


\>plotPoint(Uplot); plotCircle(circleWithCenter(Uplot,distance(Uplot,Cplot))):plotPoint(U()); ...  
\>   plotCircle(circleWithCenter(mxmeval("U"),mxmeval("distance(U,C)"))):


    The : allows only real arguments!
    Error in:
    ... nter(Uplot,distance(Uplot,Cplot))):plotPoint(U()); plotCircle( ...
                                                         ^

Dengan menggunakan geometri, kita memperoleh rumus sederhana untuk
menentukan jari-jari lingkaran luar:


$$\frac{a}{\sin(\alpha)}=2r$$Kita dapat memeriksa apakah rumus ini benar menggunakan Maxima. Maxima
hanya akan memfaktorkan bentuk tersebut jika kita menguadratkannya
terlebih dahulu.


\>$c^2/sin(computeAngle(A,B,C))^2  | factor


$$-\frac{4\,a^2\,b^2\,c^2}{\left(c-b-a\right)\,\left(c-b+a\right)\,
 \left(c+b-a\right)\,\left(c+b+a\right)}$$# Contoh 4: Garis Euler dan Parabola

Garis Euler adalah garis yang ditentukan oleh setiap segitiga yang
bukan segitiga sama sisi. Garis ini merupakan salah satu garis
istimewa segitiga dan melewati beberapa titik penting yang ditentukan
oleh segitiga tersebut, termasuk titik tinggi (ortosenter), titik
pusat lingkaran luar (sirkumcenter), titik berat (centroid), titik
Exeter, dan pusat lingkaran sembilan titik segitiga.


Sebagai demonstrasi, kita akan menghitung dan menggambarkan garis
Euler pada sebuah segitiga.


Pertama, kita tentukan titik-titik sudut segitiga di Euler. Kita
menggunakan suatu definisi yang dapat ditampilkan dalam bentuk
ekspresi simbolis.


\>A::=[-1,-1]; B::=[2,0]; C::=[1,2];


Untuk menggambarkan objek-objek geometri, kita perlu menyiapkan area
gambar (plot area), lalu menambahkan titik-titik ke dalamnya. Semua
objek geometri yang digambarkan akan ditambahkan ke plot yang sedang
aktif.


\>setPlotRange(3); plotPoint(A,"A"); plotPoint(B,"B"); plotPoint(C,"C");


Kita juga dapat menambahkan sisi-sisi segitiga tersebut.


\>plotSegment(A,B,""); plotSegment(B,C,""); plotSegment(C,A,""):


![images/TugasAplikom7Kridhosari25030630108-052.png](images/TugasAplikom7Kridhosari25030630108-052.png)

Berikut adalah luas segitiga yang dihitung menggunakan rumus
determinan. Tentu saja, kita harus mengambil nilai mutlak dari hasil
tersebut.


\>$areaTriangle(A,B,C)


$$-\frac{7}{2}$$Kita dapat menghitung koefisien-koefisien dari sisi c.


\>c &= lineThrough(A,B)


    
                                [- 1, 3, - 2]
    

Dan kita juga memperoleh rumus untuk garis ini.


\>$getLineEquation(c,x,y)


$$3\,y-x=-2$$Untuk bentuk Hesse, kita perlu menentukan sebuah titik yang berada di
sisi positif dari bentuk Hesse tersebut. Dengan memasukkan titik itu
ke dalam persamaan, kita memperoleh jarak positif terhadap garis.


\>$getHesseForm(c,x,y,C), $at(%,[x=C[1],y=C[2]])


$$\frac{3\,y-x+2}{\sqrt{10}}$$$$\frac{7}{\sqrt{10}}$$Sekarang kita menghitung lingkaran luar segitiga ABC.


\>LL &= circleThrough(A,B,C); $getCircleEquation(LL,x,y)


$$\left(y-\frac{5}{14}\right)^2+\left(x-\frac{3}{14}\right)^2=\frac{
 325}{98}$$\>O &= getCircleCenter(LL); $O


$$\left[ \frac{3}{14} , \frac{5}{14} \right] $$Plot the circle and its center. Cu and U are symbolic. We evaluate
these expressions for Euler.


\>plotCircle(LL()); plotPoint(O(),"O"):


![images/TugasAplikom7Kridhosari25030630108-059.png](images/TugasAplikom7Kridhosari25030630108-059.png)

Kita dapat menghitung titik potong ketiga garis tinggi pada segitiga
ABC (yaitu ortosenter) secara numerik menggunakan perintah berikut.


\>H &= lineIntersection(perpendicular(A,lineThrough(C,B)),...  
\>     perpendicular(B,lineThrough(A,C))); $H


$$\left[ \frac{11}{7} , \frac{2}{7} \right] $$Sekarang kita dapat menghitung garis Euler dari segitiga tersebut.


\>el &= lineThrough(H,O); $getLineEquation(el,x,y)


$$-\frac{19\,y}{14}-\frac{x}{14}=-\frac{1}{2}$$Add it to our plot.


\>plotPoint(H(),"H"); plotLine(el(),"Garis Euler"):


![images/TugasAplikom7Kridhosari25030630108-062.png](images/TugasAplikom7Kridhosari25030630108-062.png)

The gravitational center should be on this line.


\>M &= (A+B+C)/3; $getLineEquation(el,x,y) with [x=M[1],y=M[2]]


$$-\frac{1}{2}=-\frac{1}{2}$$\>plotPoint(M(),"M"): // titik berat


![images/TugasAplikom7Kridhosari25030630108-064.png](images/TugasAplikom7Kridhosari25030630108-064.png)

Teori menyatakan bahwa MH = 2*MO. Kita perlu menyederhanakannya
menggunakan fungsi `radcan` untuk memperoleh hasil tersebut.


\>$distance(M,H)/distance(M,O)|radcan


$$2$$Fungsi-fungsi tersebut juga mencakup fungsi untuk menghitung sudut.


\>$computeAngle(A,C,B), degprint(%())


$$\arccos \left(\frac{4}{\sqrt{5}\,\sqrt{13}}\right)$$    60°15'18.43''

Persamaan untuk menentukan titik pusat lingkaran dalam tidak terlalu
sederhana.


\>Q &= lineIntersection(angleBisector(A,C,B),angleBisector(C,B,A))|radcan; $Q


$$\left[ \frac{\left(2^{\frac{3}{2}}+1\right)\,\sqrt{5}\,\sqrt{13}-15
 \,\sqrt{2}+3}{14} , \frac{\left(\sqrt{2}-3\right)\,\sqrt{5}\,\sqrt{
 13}+5\,2^{\frac{3}{2}}+5}{14} \right] $$Sekarang, mari kita hitung juga rumus untuk jari-jari lingkaran dalam
segitiga.


\>r &= distance(Q,projectToLine(Q,lineThrough(A,B)))|ratsimp; $r


$$\frac{\sqrt{\left(-41\,\sqrt{2}-31\right)\,\sqrt{5}\,\sqrt{13}+115
 \,\sqrt{2}+614}}{7\,\sqrt{2}}$$\>LD &=  circleWithCenter(Q,r); // Lingkaran dalam


Let us add this to the plot.


\>color(5); plotCircle(LD()):


![images/TugasAplikom7Kridhosari25030630108-069.png](images/TugasAplikom7Kridhosari25030630108-069.png)

## Parabola

Selanjutnya akan dicari persamaan tempat kedudukan titik-titik yang berjarak sama ke titik C
dan ke garis AB.


\>p &= getHesseForm(lineThrough(A,B),x,y,C)-distance([x,y],C); $p='0


$$\frac{3\,y-x+2}{\sqrt{10}}-\sqrt{\left(2-y\right)^2+\left(1-x
 \right)^2}=0$$Persamaan tersebut dapat digambar menjadi satu dengan gambar sebelumnya.


\>plot2d(p,level=0,add=1,contourcolor=6):


![images/TugasAplikom7Kridhosari25030630108-071.png](images/TugasAplikom7Kridhosari25030630108-071.png)

Ini seharusnya merupakan suatu fungsi, tetapi solver bawaan Maxima
hanya dapat menemukan solusinya jika persamaan tersebut dikuadratkan.
Akibatnya, kita memperoleh solusi palsu.


\>akar &= solve(getHesseForm(lineThrough(A,B),x,y,C)^2-distance([x,y],C)^2,y)


    
            [y = - 3 x - sqrt(70) sqrt(9 - 2 x) + 26, 
                                  y = - 3 x + sqrt(70) sqrt(9 - 2 x) + 26]
    

Solusi pertama adalah:


$$y=-3\,x-\sqrt{70}\,\sqrt{9-2\,x}+26$$Dengan menambahkan solusi pertama tersebut ke dalam gambar, kita dapat
melihat bahwa solusi itu memang merupakan lintasan yang kita cari.
Menurut teori, kurva tersebut berbentuk parabola yang telah diputar.


\>plot2d(&rhs(akar[1]),add=1):


![images/TugasAplikom7Kridhosari25030630108-073.png](images/TugasAplikom7Kridhosari25030630108-073.png)

\>function g(x) &= rhs(akar[1]); $'g(x)= g(x)// fungsi yang mendefinisikan kurva di atas


$$g\left(x\right)=-3\,x-\sqrt{70}\,\sqrt{9-2\,x}+26$$\>T &=[-1, g(-1)]; // ambil sebarang titik pada kurva tersebut

\>dTC &= distance(T,C); $fullratsimp(dTC), $float(%) // jarak T ke C


$$\sqrt{1503-54\,\sqrt{11}\,\sqrt{70}}$$$$2.135605779339061$$\>U &= projectToLine(T,lineThrough(A,B)); $U // proyeksi T pada garis AB 


$$\left[ \frac{80-3\,\sqrt{11}\,\sqrt{70}}{10} , \frac{20-\sqrt{11}\,
 \sqrt{70}}{10} \right] $$\>dU2AB &= distance(T,U); $fullratsimp(dU2AB), $float(%) // jatak T ke AB


$$\sqrt{1503-54\,\sqrt{11}\,\sqrt{70}}$$$$2.135605779339061$$Ternyata jarak T ke C sama dengan jarak T ke AB. Coba Anda pilih titik T yang lain dan
ulangi perhitungan-perhitungan di atas untuk menunjukkan bahwa hasilnya juga sama.


# Contoh 5: Trigonometri Rasional

Materi ini terinspirasi dari sebuah ceramah oleh N. J. Wildberger.
Dalam bukunya yang berjudul Divine Proportions, Wildberger mengusulkan
untuk mengganti konsep klasik jarak dan sudut dengan quadrance dan
spread. Dengan menggunakan kedua konsep tersebut, kita dapat
menghindari penggunaan fungsi trigonometri dalam banyak contoh dan
tetap menggunakan pendekatan yang bersifat "rasional".


Pada bagian berikut, saya akan memperkenalkan konsep-konsep tersebut
dan menyelesaikan beberapa permasalahan. Di sini, saya menggunakan
komputasi simbolik dengan Maxima. Hal ini justru menyamarkan
keunggulan utama trigonometri rasional, yaitu bahwa perhitungannya
dapat dilakukan hanya dengan kertas dan pensil. Kamu dipersilakan
untuk memeriksa hasil-hasilnya tanpa menggunakan komputer.


Intinya adalah bahwa komputasi rasional secara simbolik sering kali
menghasilkan bentuk yang sederhana. Sebaliknya, trigonometri klasik
menghasilkan bentuk trigonometri yang rumit, yang hanya dapat
dievaluasi menjadi nilai pendekatan numerik.


\>load geometry;


Sebagai pengenalan awal, kita menggunakan segitiga siku-siku dengan
perbandingan sisi 3, 4, dan 5 yang terkenal sebagai perbandingan Mesir
kuno.


Perintah-perintah berikut merupakan perintah Euler untuk menggambarkan
geometri bidang yang terdapat dalam berkas Euler bernama `geometry.e`.


\>C&:=[0,0]; A&:=[4,0]; B&:=[0,3]; ...  
\>   setPlotRange(-1,5,-1,5); ...  
\>   plotPoint(A,"A"); plotPoint(B,"B"); plotPoint(C,"C"); ...  
\>   plotSegment(B,A,"c"); plotSegment(A,C,"b"); plotSegment(C,B,"a"); ...  
\>   insimg(30);


![images/TugasAplikom7Kridhosari25030630108-080.png](images/TugasAplikom7Kridhosari25030630108-080.png)

Tentu saja,


$$\sin(w_a)=\frac{a}{c},$$dengan w? merupakan sudut di titik A. Cara yang biasa digunakan untuk
menghitung sudut ini adalah dengan mengambil invers dari fungsi sinus.
Hasilnya berupa nilai sudut yang rumit dan sulit dipahami, serta hanya
dapat ditampilkan dalam bentuk pendekatan.


\>wa := arcsin(3/5); degprint(wa)


    36°52'11.63''

Trigonometri rasional berusaha menghindari hal tersebut.


Konsep pertama dalam trigonometri rasional adalah *quadrance*, yang
menggantikan konsep jarak. Sebenarnya, *quadrance* hanyalah kuadrat
dari jarak. Pada bagian berikut, a, b, dan c menyatakan nilai
*quadrance* dari masing-masing sisi segitiga.


Dengan demikian, Teorema Pythagoras cukup dituliskan menjadi a + b =
c.


\>a &= 3^2; b &= 4^2; c &= 5^2; &a+b=c


    
                                   25 = 25
    

triangle with one corner in A.


Konsep kedua dalam trigonometri rasional adalah spread. Spread
mengukur besar keterbukaan antara dua garis. Nilainya 0 jika kedua
garis sejajar dan 1 jika kedua garis saling tegak lurus. Spread
merupakan kuadrat dari sinus sudut yang dibentuk oleh kedua garis
tersebut.


Spread dari garis AB dan AC pada gambar di atas didefinisikan sebagai:


$$s_a = \sin(\alpha)^2 = \frac{a}{c},$$dengan a dan c merupakan nilai quadrance dari sembarang segitiga
siku-siku yang salah satu titik sudutnya berada di A.


\>sa &= a/c; $sa


$$\frac{9}{25}$$Konsep ini tentu lebih mudah dihitung dibandingkan sudut. Namun, kita
kehilangan sifat bahwa sudut-sudut dapat dijumlahkan dengan mudah.


Tentu saja, kita dapat mengubah nilai pendekatan sudut w? menjadi
nilai *spread*, kemudian menampilkannya dalam bentuk pecahan.


\>fracprint(sin(wa)^2)


    9/25

Hukum cosinus dalam trigonometri klasik diterjemahkan menjadi "hukum
silang" (cross law) berikut:


$$(c+b-a)^2 = 4 b c \, (1-s_a)$$Di sini, a, b, dan c merupakan nilai quadrance dari sisi-sisi
segitiga, sedangkan s? adalah nilai spread pada sudut A. Seperti
biasa, sisi a terletak berhadapan dengan sudut A.


Hukum-hukum ini telah diimplementasikan dalam berkas geometry.e yang
sebelumnya kita muat ke dalam Euler.


\>$crosslaw(aa,bb,cc,saa)


$$\left[ \left({\it bb}-{\it aa}+\frac{7}{6}\right)^2 , \left(
 {\it bb}-{\it aa}+\frac{7}{6}\right)^2 , \left({\it bb}-{\it aa}+
 \frac{5}{3\,\sqrt{2}}\right)^2 \right] =\left[ \frac{14\,{\it bb}\,
 \left(1-{\it saa}\right)}{3} , \frac{14\,{\it bb}\,\left(1-{\it saa}
 \right)}{3} , \frac{5\,2^{\frac{3}{2}}\,{\it bb}\,\left(1-{\it saa}
 \right)}{3} \right] $$Dalam kasus kita, kita memperoleh


\>$crosslaw(a,b,c,sa)


$$1024=1024$$Mari kita gunakan *cross law* ini untuk mencari nilai *spread* pada
sudut A. Caranya, kita menyusun persamaan *cross law* menggunakan
nilai quadrance a, b, dan c, kemudian menyelesaikannya terhadap
variabel spread yang belum diketahui, yaitu s?


Kamu dapat melakukan perhitungan ini dengan mudah secara manual,
tetapi di sini saya menggunakan Maxima. Tentu saja, kita memperoleh
hasil yang sama seperti yang telah kita dapatkan sebelumnya.


\>$crosslaw(a,b,c,x), $solve(%,x)


$$1024=1600\,\left(1-x\right)$$$$\left[ x=\frac{9}{25} \right] $$Kita sudah mengetahui hal ini sebelumnya. Definisi *spread* merupakan
kasus khusus dari *cross law*.


Kita juga dapat menyelesaikan persamaan ini untuk nilai a, b, dan c
secara umum. Hasilnya adalah sebuah rumus untuk menghitung nilai
*spread* suatu sudut segitiga berdasarkan nilai *quadrance* dari
ketiga sisinya.


\>$solve(crosslaw(aa,bb,cc,x),x)


$$\left[ \left[ \frac{168\,{\it bb}\,x+36\,{\it bb}^2+\left(-72\,
 {\it aa}-84\right)\,{\it bb}+36\,{\it aa}^2-84\,{\it aa}+49}{36} , 
 \frac{168\,{\it bb}\,x+36\,{\it bb}^2+\left(-72\,{\it aa}-84\right)
 \,{\it bb}+36\,{\it aa}^2-84\,{\it aa}+49}{36} , \frac{15\,2^{\frac{
 5}{2}}\,{\it bb}\,x+18\,{\it bb}^2+\left(-36\,{\it aa}-15\,2^{\frac{
 3}{2}}\right)\,{\it bb}+18\,{\it aa}^2-15\,2^{\frac{3}{2}}\,{\it aa}
 +25}{18} \right] =0 \right] $$Kita dapat membuat sebuah fungsi dari hasil tersebut. Fungsi seperti
ini sebenarnya sudah didefinisikan dalam berkas `geometry.e` milik
Euler.


\>$spread(a,b,c)


$$\frac{9}{25}$$Sebagai contoh, kita dapat menggunakannya untuk menghitung sudut pada
sebuah segitiga dengan panjang sisi:


$$a, \quad a, \quad \frac{4a}{7}$$Hasilnya berupa bilangan rasional, yang tidak mudah diperoleh jika
kita menggunakan trigonometri klasik.


\>$spread(a,a,4\*a/7)


$$\frac{6}{7}$$Ini adalah besar sudut dalam satuan derajat.


\>degprint(arcsin(sqrt(6/7)))


    67°47'32.44''

## Contoh Lain

Sekarang, mari kita coba contoh yang lebih lanjut.


Kita tentukan tiga titik sudut sebuah segitiga sebagai berikut.


\>A&:=[1,2]; B&:=[4,3]; C&:=[0,4]; ...  
\>   setPlotRange(-1,5,1,7); ...  
\>   plotPoint(A,"A"); plotPoint(B,"B"); plotPoint(C,"C"); ...  
\>   plotSegment(B,A,"c"); plotSegment(A,C,"b"); plotSegment(C,B,"a"); ...  
\>   insimg;


![images/TugasAplikom7Kridhosari25030630108-093.png](images/TugasAplikom7Kridhosari25030630108-093.png)

Dengan menggunakan Teorema Pythagoras, kita dapat dengan mudah
menghitung jarak antara dua titik. Pertama, saya menggunakan fungsi
`distance` dari berkas Euler untuk geometri. Fungsi `distance` ini
menggunakan konsep geometri klasik.


\>$distance(A,B)


$$\sqrt{10}$$Euler juga menyediakan fungsi untuk menghitung *quadrance* antara dua
titik.


Pada contoh berikut, karena c + b tidak sama dengan a, maka segitiga
tersebut bukan segitiga siku-siku.


\>c &= quad(A,B); $c, b &= quad(A,C); $b, a &= quad(B,C); $a,


$$10$$$$5$$$$17$$Pertama, mari kita hitung sudut menggunakan metode konvensional.
Fungsi computeAngle menggunakan metode biasa yang didasarkan pada
hasil kali titik (dot product) dari dua vektor. Hasilnya berupa nilai
pendekatan dalam bentuk bilangan desimal (floating-point).


$$A=<1,2>\quad B=<4,3>,\quad C=<0,4>$$$$\mathbf{a}=C-B=<-4,1>,\quad \mathbf{c}=A-B=<-3,-1>,\quad \beta=\angle ABC$$$$\mathbf{a}.\mathbf{c}=|\mathbf{a}|.|\mathbf{c}|\cos \beta$$$$\cos \angle ABC =\cos\beta=\frac{\mathbf{a}.\mathbf{c}}{|\mathbf{a}|.|\mathbf{c}|}=\frac{12-1}{\sqrt{17}\sqrt{10}}=\frac{11}{\sqrt{17}\sqrt{10}}$$\>wb &= computeAngle(A,B,C); $wb, $(wb/pi\*180)()


$$\arccos \left(\frac{11}{\sqrt{10}\,\sqrt{17}}\right)$$    32.4711922908

Using pencil and paper, we can do the same with the cross law. We
insert the quadrances a, b, and c into the cross law and solve for x.


\>$crosslaw(a,b,c,x), $solve(%,x), //(b+c-a)^=4b.c(1-x)


$$4=200\,\left(1-x\right)$$$$\left[ x=\frac{49}{50} \right] $$That is, what the function spread defined in "geometry.e" does.


\>sb &= spread(b,a,c); $sb


$$\frac{49}{170}$$Maxima juga memperoleh hasil yang sama menggunakan trigonometri biasa
jika kita mengaturnya secara khusus. Maxima dapat menyederhanakan
bentuk sin(arccos(...)) menjadi hasil berupa pecahan. Namun,
kebanyakan mahasiswa mungkin tidak dapat melakukan penyederhanaan ini.


\>$sin(computeAngle(A,B,C))^2


$$\frac{49}{170}$$Setelah kita memperoleh nilai spread di titik B, kita dapat menghitung
tinggi h? pada sisi a. Ingat bahwa, berdasarkan definisinya:


$$s_b=\frac{h_a}{c}$$\>ha &= c\*sb; $ha


$$\frac{49}{17}$$Gambar berikut dibuat menggunakan program geometri C.a.R., yang dapat
menggambarkan quadrance dan spread.


image: (20) Rational_Geometry_CaR.png


Berdasarkan definisinya, panjang h? adalah akar kuadrat dari nilai
quadrance-nya.


\>$sqrt(ha)


$$\frac{7}{\sqrt{17}}$$Sekarang kita dapat menghitung luas segitiga tersebut. Jangan lupa
bahwa dalam perhitungan ini kita menggunakan *quadrance*, bukan
panjang sisi biasa!


\>$sqrt(ha)\*sqrt(a)/2


$$\frac{7}{2}$$Rumus determinan yang biasa digunakan juga menghasilkan nilai yang
sama.


\>$areaTriangle(B,A,C)


$$\frac{7}{2}$$## The Heron Formula

Now, let us solve this problem in general!


\>&remvalue(a,b,c,sb,ha);


We first compute the spread at B for a triangle with sides a, b, and
c. Then we compute the area squared (the "quadrea"?), factor it with
Maxima, and we get the famous formula of Heron.


Admittedly, this is tough to do with pencil and paper.


\>$spread(b^2,c^2,a^2), $factor(%\*c^2\*a^2/4)


$$\frac{-c^4-\left(-2\,b^2-2\,a^2\right)\,c^2-b^4+2\,a^2\,b^2-a^4}{4
 \,a^2\,c^2}$$$$\frac{\left(-c+b+a\right)\,\left(c-b+a\right)\,\left(c+b-a\right)\,
 \left(c+b+a\right)}{16}$$## The Triple Spread Rule

Kelemahan dari spread adalah bahwa ketiga nilainya tidak dapat
dijumlahkan secara langsung seperti halnya sudut.


Namun, ketiga nilai spread pada sebuah segitiga memenuhi aturan yang
disebut triple spread rule (aturan spread tiga) berikut.


\>&remvalue(sa,sb,sc); $triplespread(sa,sb,sc)


$$\left({\it sc}+{\it sb}+{\it sa}\right)^2=2\,\left({\it sc}^2+
 {\it sb}^2+{\it sa}^2\right)+4\,{\it sa}\,{\it sb}\,{\it sc}$$Aturan ini berlaku untuk sembarang tiga sudut yang jumlahnya 180°.


$$\alpha+\beta+\gamma=\pi$$Karena nilai spread dari sudut a dan p - a adalah sama, aturan triple
spread juga berlaku jika:


$$\alpha, \pi-\alpha$$sama, aturan *triple spread* juga berlaku jika…


$$\alpha+\beta=\gamma$$Karena nilai spread dari sudut negatif sama dengan nilai spread sudut
positifnya, aturan triple spread juga berlaku jika:


$$\alpha+\beta+\gamma=0$$Sebagai contoh, kita dapat menghitung nilai spread dari sudut 60°.
Hasilnya adalah 3/4. Namun, persamaan tersebut memiliki solusi kedua,
yaitu ketika semua nilai spread sama dengan 0


\>$solve(triplespread(x,x,x),x)


$$\left[ x=\frac{3}{4} , x=0 \right] $$Nilai *spread* dari sudut 90° jelas sama dengan 1. Jika dua sudut
berjumlah 90°, nilai *spread* keduanya memenuhi persamaan *triple
spread* dengan a, b, dan 1. Melalui perhitungan berikut, kita
memperoleh:


a + b = 1.


\>$triplespread(x,y,1), $solve(%,x)


$$\left(y+x+1\right)^2=2\,\left(y^2+x^2+1\right)+4\,x\,y$$$$\left[ x=1-y \right] $$Karena nilai spread dari sudut 180° - t sama dengan nilai spread dari
sudut t, rumus triple spread juga berlaku jika salah satu sudut
merupakan hasil penjumlahan atau pengurangan dari dua sudut lainnya.


Dengan demikian, kita dapat menentukan nilai spread dari sudut ganda.
Perhatikan bahwa kali ini kita juga memperoleh dua solusi.
Selanjutnya, kita jadikan hasil tersebut sebagai sebuah fungsi.


\>$solve(triplespread(a,a,x),x), function doublespread(a) &= factor(rhs(%[1]))


$$\left[ x=4\,a-4\,a^2 , x=0 \right] $$    
                                - 4 (a - 1) a
    

## Garis Bagi Sudut (Angle Bisectors)

Inilah situasi yang sudah kita ketahui sebelumnya.


\>C&:=[0,0]; A&:=[4,0]; B&:=[0,3]; ...  
\>   setPlotRange(-1,5,-1,5); ...  
\>   plotPoint(A,"A"); plotPoint(B,"B"); plotPoint(C,"C"); ...  
\>   plotSegment(B,A,"c"); plotSegment(A,C,"b"); plotSegment(C,B,"a"); ...  
\>   insimg;


![images/TugasAplikom7Kridhosari25030630108-123.png](images/TugasAplikom7Kridhosari25030630108-123.png)

Mari kita hitung panjang garis bagi sudut A. Namun, kita ingin
memperoleh rumus yang berlaku secara umum untuk a, b, dan c.


\>&remvalue(a,b,c);


Jadi, pertama-tama kita menghitung nilai *spread* dari sudut A yang
telah dibagi dua, menggunakan rumus *triple spread*.


Masalah pada rumus ini kembali muncul, yaitu adanya dua solusi. Kita
harus memilih solusi yang benar. Solusi lainnya mengacu pada sudut
hasil pembagian dua, yaitu 180° - w?.


\>$triplespread(x,x,a/(a+b)), $solve(%,x), sa2 &= rhs(%[1]); $sa2


$$\left(2\,x+\frac{a}{b+a}\right)^2=2\,\left(2\,x^2+\frac{a^2}{\left(
 b+a\right)^2}\right)+\frac{4\,a\,x^2}{b+a}$$$$\left[ x=\frac{-\sqrt{b}\,\sqrt{b+a}+b+a}{2\,b+2\,a} , x=\frac{
 \sqrt{b}\,\sqrt{b+a}+b+a}{2\,b+2\,a} \right] $$$$\frac{-\sqrt{b}\,\sqrt{b+a}+b+a}{2\,b+2\,a}$$Mari kita periksa menggunakan segitiga siku-siku dengan perbandingan
sisi khas Mesir.


\>$sa2 with [a=3^2,b=4^2]


$$\frac{1}{10}$$Kita dapat menampilkan sudut tersebut di Euler setelah mengubah nilai
spread menjadi radian.


\>wa2 := arcsin(sqrt(1/10)); degprint(wa2)


    18°26'5.82''

Titik P merupakan titik potong antara garis bagi sudut dan sumbu-y.


\>P := [0,tan(wa2)\*4]


    [0,  1.33333]

\>plotPoint(P,"P"); plotSegment(A,P):


![images/TugasAplikom7Kridhosari25030630108-128.png](images/TugasAplikom7Kridhosari25030630108-128.png)

Mari kita periksa besar sudut-sudut pada contoh khusus yang sedang
kita kerjakan.


\>computeAngle(C,A,P), computeAngle(P,A,B)


    0.321750554397
    0.321750554397

Sekarang kita menghitung panjang garis bagi sudut AP.


 Kita menggunakan aturan sinus pada segitiga APC. Aturan ini
menyatakan bahwa:


$$\frac{BC}{\sin(w_a)} = \frac{AC}{\sin(w_b)} = \frac{AB}{\sin(w_c)}$$berlaku untuk setiap segitiga.


Jika kedua ruas dikuadratkan, aturan ini berubah menjadi apa yang
disebut spread law:


$$\frac{a}{s_a} = \frac{b}{s_b} = \frac{c}{s_b}$$dengan a, b, dan c menyatakan nilai quadrance.


Karena spread CPA adalah 1 - s?/2, kita memperoleh:


bisa/1 = b/(1 - s?/2)


Dari persamaan tersebut, kita dapat menghitung bisa (nilai quadrance
dari garis bagi sudut).


\>&factor(ratsimp(b/(1-sa2))); bisa &= %; $bisa


$$\frac{2\,b\,\left(b+a\right)}{\sqrt{b}\,\sqrt{b+a}+b+a}$$Let us check this formula for our Egyptian values.


\>sqrt(mxmeval("at(bisa,[a=3^2,b=4^2])")), distance(A,P)


    4.21637021356
    4.21637021356

Kita juga dapat menghitung titik P menggunakan rumus spread.


\>py&=factor(ratsimp(sa2\*bisa)); $py


$$-\frac{b\,\left(\sqrt{b}\,\sqrt{b+a}-b-a\right)}{\sqrt{b}\,\sqrt{b+
 a}+b+a}$$Nilainya sama dengan hasil yang kita peroleh menggunakan rumus
trigonometri.


\>sqrt(mxmeval("at(py,[a=3^2,b=4^2])"))


    1.33333333333

## Sudut Tali Busur (The Chord Angle)

Perhatikan situasi berikut.


\>setPlotRange(1.2); ...  
\>   color(1); plotCircle(circleWithCenter([0,0],1)); ...  
\>   A:=[cos(1),sin(1)]; B:=[cos(2),sin(2)]; C:=[cos(6),sin(6)]; ...  
\>   plotPoint(A,"A"); plotPoint(B,"B"); plotPoint(C,"C"); ...  
\>   color(3); plotSegment(A,B,"c"); plotSegment(A,C,"b"); plotSegment(C,B,"a"); ...  
\>   color(1); O:=[0,0];  plotPoint(O,"0"); ...  
\>   plotSegment(A,O); plotSegment(B,O); plotSegment(C,O,"r"); ...  
\>   insimg;


![images/TugasAplikom7Kridhosari25030630108-133.png](images/TugasAplikom7Kridhosari25030630108-133.png)

Kita dapat menggunakan Maxima untuk menyelesaikan rumus *triple
spread* terhadap sudut-sudut di pusat O, dengan r sebagai variabelnya.
Dengan demikian, kita memperoleh rumus untuk kuadrat jari-jari
lingkaran luar segitiga berdasarkan nilai *quadrance* dari ketiga
sisinya.


Kali ini, Maxima menghasilkan beberapa akar kompleks yang kita
abaikan.


\>&remvalue(a,b,c,r); // hapus nilai-nilai sebelumnya untuk perhitungan baru

\>rabc &= rhs(solve(triplespread(spread(b,r,r),spread(a,r,r),spread(c,r,r)),r)[4]); $rabc


$$-\frac{a\,b\,c}{c^2-2\,b\,c+a\,\left(-2\,c-2\,b\right)+b^2+a^2}$$Kita dapat menjadikannya sebagai sebuah fungsi di Euler.


\>function periradius(a,b,c) &= rabc;


Mari kita periksa hasilnya untuk titik-titik A, B, dan C.


\>a:=quadrance(B,C); b:=quadrance(A,C); c:=quadrance(A,B);


Jari-jarinya memang bernilai 1.


\>periradius(a,b,c)


    1

Faktanya, nilai spread CBA hanya bergantung pada b dan c. Inilah yang
disebut sebagai teorema sudut tali busur.


\>$spread(b,a,c)\*rabc | ratsimp


$$\frac{b}{4}$$Faktanya, nilai *spread* tersebut adalah b/(4r). Dari sini, kita dapat
melihat bahwa sudut tali busur yang menghadap tali busur b besarnya
setengah dari sudut pusatnya.


\>$doublespread(b/(4\*r))-spread(b,r,r) | ratsimp


$$0$$# Contoh 6: Jarak Minimal pada Bidang

## Preliminary remark

Fungsi yang memetakan setiap titik M pada bidang ke jarak AM, yaitu
jarak antara titik tetap A dan titik M, memiliki garis-garis level
yang cukup sederhana, yaitu lingkaran-lingkaran yang berpusat di A.


\>&remvalue();

\>A=[-1,-1];

\>function d1(x,y):=sqrt((x-A[1])^2+(y-A[2])^2)

\>fcontour("d1",xmin=-2,xmax=0,ymin=-2,ymax=0,hue=1, ...  
\>   title="If you see ellipses, please set your window square"):


![images/TugasAplikom7Kridhosari25030630108-137.png](images/TugasAplikom7Kridhosari25030630108-137.png)

and the graph is rather simple too: the upper part of a cone:


\>plot3d("d1",xmin=-2,xmax=0,ymin=-2,ymax=0):


![images/TugasAplikom7Kridhosari25030630108-138.png](images/TugasAplikom7Kridhosari25030630108-138.png)

Of course the minimum 0 is attained in A.


## Two points

Now we look at the function MA+MB where A and B are two points (fixed). It is a "well-known
fact" that the level curves are ellipses, the focal points being A and B; except for the
minimum AB which is constant on the segment [AB]:


\>B=[1,-1];

\>function d2(x,y):=d1(x,y)+sqrt((x-B[1])^2+(y-B[2])^2)

\>fcontour("d2",xmin=-2,xmax=2,ymin=-3,ymax=1,hue=1):


![images/TugasAplikom7Kridhosari25030630108-139.png](images/TugasAplikom7Kridhosari25030630108-139.png)

Grafiknya lebih menarik:


\>plot3d("d2",xmin=-2,xmax=2,ymin=-3,ymax=1):


![images/TugasAplikom7Kridhosari25030630108-140.png](images/TugasAplikom7Kridhosari25030630108-140.png)

The restriction to line (AB) is more famous:


\>plot2d("abs(x+1)+abs(x-1)",xmin=-3,xmax=3):


![images/TugasAplikom7Kridhosari25030630108-141.png](images/TugasAplikom7Kridhosari25030630108-141.png)

## Three points

jumlah MA + MB + MC mencapai nilai minimum di suatu titik pada bidang.
Namun, menentukan titik tersebut tidaklah mudah.


1) Jika salah satu sudut segitiga ABC lebih dari 120° (misalnya sudut
A), maka nilai minimum dicapai tepat di titik tersebut, yaitu di
A(sehingga MA + MB + MC = AB + AC).


Contoh:


\>C=[-4,1];

\>function d3(x,y):=d2(x,y)+sqrt((x-C[1])^2+(y-C[2])^2)

\>plot3d("d3",xmin=-5,xmax=3,ymin=-4,ymax=4);

\>insimg;


![images/TugasAplikom7Kridhosari25030630108-142.png](images/TugasAplikom7Kridhosari25030630108-142.png)

\>fcontour("d3",xmin=-4,xmax=1,ymin=-2,ymax=2,hue=1,title="The minimum is on A");

\>P=(A\_B\_C\_A)'; plot2d(P[1],P[2],add=1,color=12);

\>insimg;


![images/TugasAplikom7Kridhosari25030630108-143.png](images/TugasAplikom7Kridhosari25030630108-143.png)

2) Namun, jika semua sudut segitiga ABC kurang dari 120°, titik
minimum berada di suatu titik F di bagian dalam segitiga. Titik F
merupakan satu-satunya titik yang jika dihubungkan dengan ketiga titik
sudut segitiga ABC akan membentuk sudut yang sama besar, yaitu
masing-masing 120°.


\>C=[-0.5,1];

\>plot3d("d3",xmin=-2,xmax=2,ymin=-2,ymax=2):


![images/TugasAplikom7Kridhosari25030630108-144.png](images/TugasAplikom7Kridhosari25030630108-144.png)

\>fcontour("d3",xmin=-2,xmax=2,ymin=-2,ymax=2,hue=1,title="The Fermat point");

\>P=(A\_B\_C\_A)'; plot2d(P[1],P[2],add=1,color=12);

\>insimg;


![images/TugasAplikom7Kridhosari25030630108-145.png](images/TugasAplikom7Kridhosari25030630108-145.png)

Menarik untuk mencoba membuat gambar di atas menggunakan perangkat
lunak geometri. Sebagai contoh, saya mengetahui sebuah perangkat lunak
yang ditulis dalam bahasa Java dan memiliki fitur contour lines (garis
kontur).


Semua hal yang telah dijelaskan di atas sebenarnya sudah ditemukan
oleh seorang hakim Prancis bernama Pierre de Fermat. Ia menulis surat
kepada beberapa orang yang memiliki minat pada matematika, seperti
seorang pastor bernama Marin Mersenne dan Blaise Pascal, yang bekerja
di bidang perpajakan.


Oleh karena itu, satu-satunya titik F yang membuat jumlah FA + FB + FC
mencapai nilai minimum disebut titik Fermat dari segitiga. Namun,
tampaknya beberapa tahun sebelum Fermat, seorang matematikawan Italia
bernama Torricelli telah menemukan titik ini terlebih dahulu.
Bagaimanapun, secara umum titik tersebut tetap dilambangkan dengan F.


## Four points

Langkah selanjutnya adalah menambahkan satu titik lagi, yaitu titik D,
kemudian mencoba meminimumkan jumlah MA + MB + MC + MD.


Bayangkan kamu adalah penyedia layanan TV kabel yang ingin menentukan
lokasi pemasangan antena agar dapat menjangkau empat desa dengan
panjang kabel seminimal mungkin!


\>D=[1,1];

\>function d4(x,y):=d3(x,y)+sqrt((x-D[1])^2+(y-D[2])^2)

\>plot3d("d4",xmin=-1.5,xmax=1.5,ymin=-1.5,ymax=1.5):


![images/TugasAplikom7Kridhosari25030630108-146.png](images/TugasAplikom7Kridhosari25030630108-146.png)

\>fcontour("d4",xmin=-1.5,xmax=1.5,ymin=-1.5,ymax=1.5,hue=1);

\>P=(A\_B\_C\_D)'; plot2d(P[1],P[2],points=1,add=1,color=12);

\>insimg;


![images/TugasAplikom7Kridhosari25030630108-147.png](images/TugasAplikom7Kridhosari25030630108-147.png)

There is still a minimum and it is attained at none of the vertices A,
B, C nor D:


\>function f(x):=d4(x[1],x[2])

\>neldermin("f",[0.2,0.2])


    [0.142858,  0.142857]

It seems that in this case, the coordinates of the optimal point are
rational or near-rational...


Now ABCD is a square we expect that the optimal point will be the
center of ABCD:


\>C=[-1,1];

\>plot3d("d4",xmin=-1,xmax=1,ymin=-1,ymax=1):


![images/TugasAplikom7Kridhosari25030630108-148.png](images/TugasAplikom7Kridhosari25030630108-148.png)

\>fcontour("d4",xmin=-1.5,xmax=1.5,ymin=-1.5,ymax=1.5,hue=1);

\>P=(A\_B\_C\_D)'; plot2d(P[1],P[2],add=1,color=12,points=1);

\>insimg;


![images/TugasAplikom7Kridhosari25030630108-149.png](images/TugasAplikom7Kridhosari25030630108-149.png)

# Contoh 7: Bola Dandelin dengan Povray

Kamu dapat menjalankan demonstrasi ini jika sudah menginstal Povray
dan memiliki pvengine.exe di dalam program path.


Pertama, kita menghitung jari-jari kedua bola.


Jika kamu memperhatikan gambar di bawah, terlihat bahwa kita
memerlukan dua lingkaran yang menyinggung kedua garis pembentuk
kerucut, serta satu garis yang membentuk bidang pemotong kerucut.


Untuk melakukan hal ini, kita menggunakan berkas geometry.e dari
Euler.


\>load geometry;


Pertama, kita menentukan dua garis yang membentuk kerucut.


\>g1 &= lineThrough([0,0],[1,a])


    
                                 [- a, 1, 0]
    

\>g2 &= lineThrough([0,0],[-1,a])


    
                                [- a, - 1, 0]
    

Kemudian, kita menentukan garis ketiga.


\>g &= lineThrough([-1,0],[1,1])


    
                                 [- 1, 2, 1]
    

Sekarang kita menggambarkan semua objek yang telah dibuat sejauh ini.


\>setPlotRange(-1,1,0,2);

\>color(black); plotLine(g(),"")

\>a:=2; color(blue); plotLine(g1(),""), plotLine(g2(),""):


![images/TugasAplikom7Kridhosari25030630108-150.png](images/TugasAplikom7Kridhosari25030630108-150.png)

Sekarang kita mengambil sebuah titik umum pada sumbu-y.


\>P &= [0,u]


    
                                    [0, u]
    

Hitung jarak ke garis g1.


\>d1 &= distance(P,projectToLine(P,g1)); $d1


$$\sqrt{\left(\frac{a^2\,u}{a^2+1}-u\right)^2+\frac{a^2\,u^2}{\left(a
 ^2+1\right)^2}}$$Hitung jarak ke garis g.


\>d &= distance(P,projectToLine(P,g)); $d


$$\sqrt{\left(\frac{u+2}{5}-u\right)^2+\frac{\left(2\,u-1\right)^2}{
 25}}$$Kemudian, tentukan titik pusat kedua lingkaran, yaitu titik-titik
tempat kedua jarak tersebut sama.


\>sol &= solve(d1^2=d^2,u); $sol


$$\left[ u=\frac{-\sqrt{5}\,\sqrt{a^2+1}+2\,a^2+2}{4\,a^2-1} , u=
 \frac{\sqrt{5}\,\sqrt{a^2+1}+2\,a^2+2}{4\,a^2-1} \right] $$Terdapat dua solusi.


Kita menghitung nilai dari solusi simbolik tersebut, kemudian
menentukan kedua titik pusat lingkaran beserta kedua jaraknya.


\>u := sol()


    [0.333333,  1]

\>dd := d()


    [0.149071,  0.447214]

Gambarkan kedua lingkaran tersebut pada gambar.


\>color(red);

\>plotCircle(circleWithCenter([0,u[1]],dd[1]),"");

\>plotCircle(circleWithCenter([0,u[2]],dd[2]),"");

\>insimg;


![images/TugasAplikom7Kridhosari25030630108-154.png](images/TugasAplikom7Kridhosari25030630108-154.png)

## Plot with Povray

Selanjutnya, kita menggambarkan seluruh objek menggunakan Povray.
Perhatikan bahwa jika kamu mengubah salah satu perintah dalam
rangkaian perintah Povray berikut, jalankan kembali semua perintah
tersebut dengan menekan Shift + Return.


Pertama, kita memuat fungsi-fungsi Povray.


\>load povray;

\>defaultpovray="C:\\Users\\kridh\\Euler\\bin\\pvengine64.exe"


    C:\Users\kridh\Euler\bin\pvengine64.exe

Kita mengatur tampilan adegan (*scene*) dengan sesuai.


\>povstart(zoom=11,center=[0,0,0.5],height=10°,angle=140°);


Selanjutnya, kita menuliskan kedua bola tersebut ke dalam berkas
Povray.


\>writeln(povsphere([0,0,u[1]],dd[1],povlook(red)));

\>writeln(povsphere([0,0,u[2]],dd[2],povlook(red)));


Dan kerucut yang dibuat transparan.


\>writeln(povcone([0,0,0],0,[0,0,a],1,povlook(lightgray,1)));


Kita membuat sebuah bidang yang dibatasi oleh kerucut.


\>gp=g();

\>pc=povcone([0,0,0],0,[0,0,a],1,"");

\>vp=[gp[1],0,gp[2]]; dp=gp[3];

\>writeln(povplane(vp,dp,povlook(blue,0.5),pc));


Sekarang kita membuat dua titik pada lingkaran, yaitu titik tempat
kedua bola menyinggung kerucut.


\>function turnz(v) := return [-v[2],v[1],v[3]]

\>P1=projectToLine([0,u[1]],g1()); P1=turnz([P1[1],0,P1[2]]);

\>writeln(povpoint(P1,povlook(yellow)));

\>P2=projectToLine([0,u[2]],g1()); P2=turnz([P2[1],0,P2[2]]);

\>writeln(povpoint(P2,povlook(yellow)));


Selanjutnya, kita membuat dua titik tempat kedua bola menyinggung
bidang tersebut. Kedua titik ini merupakan titik fokus elips.


\>P3=projectToLine([0,u[1]],g()); P3=[P3[1],0,P3[2]];

\>writeln(povpoint(P3,povlook(yellow)));

\>P4=projectToLine([0,u[2]],g()); P4=[P4[1],0,P4[2]];

\>writeln(povpoint(P4,povlook(yellow)));


Selanjutnya, kita menghitung titik potong garis P1P2 dengan bidang
tersebut.


\>t1=scalp(vp,P1)-dp; t2=scalp(vp,P2)-dp; P5=P1+t1/(t1-t2)\*(P2-P1);

\>writeln(povpoint(P5,povlook(yellow)));


Kita menghubungkan titik-titik tersebut dengan ruas-ruas garis.


\>writeln(povsegment(P1,P2,povlook(yellow)));

\>writeln(povsegment(P5,P3,povlook(yellow)));

\>writeln(povsegment(P5,P4,povlook(yellow)));


Sekarang kita membuat pita berwarna abu-abu pada bagian tempat
bola-bola bersentuhan dengan kerucut.


\>pcw=povcone([0,0,0],0,[0,0,a],1.01);

\>pc1=povcylinder([0,0,P1[3]-defaultpointsize/2],[0,0,P1[3]+defaultpointsize/2],1);

\>writeln(povintersection([pcw,pc1],povlook(gray)));

\>pc2=povcylinder([0,0,P2[3]-defaultpointsize/2],[0,0,P2[3]+defaultpointsize/2],1);

\>writeln(povintersection([pcw,pc2],povlook(gray)));


Jalankan program Povray.


\>povend();


![images/TugasAplikom7Kridhosari25030630108-155.png](images/TugasAplikom7Kridhosari25030630108-155.png)

Untuk membuat tampilan anaglif dari gambar ini, kita perlu memasukkan
seluruh elemen ke dalam sebuah fungsi `scene`. Fungsi ini nantinya
akan digunakan dua kali.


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
Kamu memerlukan kacamata merah-sian untuk dapat menikmati efek
berikut.


\>povanaglyph("scene",zoom=11,center=[0,0,0.5],height=10°,angle=140°);


![images/TugasAplikom7Kridhosari25030630108-156.png](images/TugasAplikom7Kridhosari25030630108-156.png)

# Contoh 8: Geometri Bumi

Dalam notebook ini, kita akan melakukan beberapa perhitungan geometri
bola. Fungsi-fungsi yang diperlukan terdapat dalam berkas spherical.e
di folder examples. Pertama-tama, kita perlu memuat berkas tersebut.


\>load "spherical.e";


Untuk memasukkan posisi geografis, kita menggunakan sebuah vektor
dengan dua koordinat dalam satuan radian (utara dan timur bernilai
positif, sedangkan selatan dan barat bernilai negatif).


Berikut adalah koordinat Kampus FMIPA UNY.


\>FMIPA=[rad(-7,-46.467),rad(110,23.05)]


    [-0.13569,  1.92657]

Kita dapat menampilkan posisi ini menggunakan fungsi
sposprint(spherical position print).


\>sposprint(FMIPA) // posisi garis lintang dan garis bujur FMIPA UNY


    S 7°46.467' E 110°23.050'

Sekarang, mari kita tambahkan dua kota lagi, yaitu Solo dan Semarang.


\>Solo=[rad(-7,-34.333),rad(110,49.683)]; Semarang=[rad(-6,-59.05),rad(110,24.533)];

\>sposprint(Solo), sposprint(Semarang),


    S 7°34.333' E 110°49.683'
    S 6°59.050' E 110°24.533'

Pertama, kita menghitung vektor dari satu titik ke titik lainnya pada
bola ideal. Vektor ini dinyatakan sebagai [arah perjalanan, jarak]
dalam satuan radian. Untuk menghitung jarak sebenarnya di permukaan
Bumi, kita mengalikannya dengan jari-jari Bumi pada garis lintang 7°.


\>br=svector(FMIPA,Solo); degprint(br[1]), br[2]\*rearth(7°)-\>km // perkiraan jarak FMIPA-Solo


    65°20'26.60''
    53.8945384608

Ini merupakan pendekatan yang cukup baik. Prosedur berikutnya
menggunakan pendekatan yang bahkan lebih akurat. Untuk jarak yang
sesingkat ini, hasilnya hampir sama.


\>esdist(FMIPA,Semarang)-\>" km" // perkiraan jarak FMIPA-Semarang


    Commands must be separated by semicolon or comma!
    Found:  // perkiraan jarak FMIPA-Semarang (character 32)
    You can disable this in the Options menu.
    Error in:
    esdist(FMIPA,Semarang)-&gt;" km" // perkiraan jarak FMIPA-Semaran ...
                                 ^

Terdapat fungsi untuk menghitung arah perjalanan (*heading*) dengan
memperhitungkan bentuk elips Bumi. Sekali lagi, hasilnya kita
tampilkan dengan format yang lebih canggih.


\>sdegprint(esdir(FMIPA,Solo))


         65.34°

Jumlah sudut dalam segitiga pada permukaan bola melebihi 180°.


\>asum=sangle(Solo,FMIPA,Semarang)+sangle(FMIPA,Solo,Semarang)+sangle(FMIPA,Semarang,Solo); degprint(asum)


    180°0'10.77''

Fungsi ini dapat digunakan untuk menghitung luas segitiga. Untuk
segitiga kecil, hasilnya kurang akurat karena kesalahan pengurangan
pada `asum-pi`.


\>(asum-pi)\*rearth(48°)^2-\>" km^2" // perkiraan luas segitiga FMIPA-Solo-Semarang


    Commands must be separated by semicolon or comma!
    Found:  // perkiraan luas segitiga FMIPA-Solo-Semarang (character 32)
    You can disable this in the Options menu.
    Error in:
    (asum-pi)*rearth(48°)^2-&gt;" km^2" // perkiraan luas segitiga FM ...
                                    ^

Terdapat sebuah fungsi untuk melakukan hal ini. Fungsi tersebut
menggunakan nilai rata-rata garis lintang segitiga untuk menghitung
jari-jari Bumi, serta menangani kesalahan pembulatan yang terjadi pada
segitiga dengan ukuran sangat kecil.


\>esarea(Solo,FMIPA,Semarang)-\>" km^2", //perkiraan yang sama dengan fungsi esarea()


    2123.64310526 km^2

Kita juga dapat menjumlahkan vektor dengan posisi. Sebuah vektor
memuat arah perjalanan (heading) dan jarak, yang keduanya dinyatakan
dalam satuan radian. Untuk memperoleh sebuah vektor, kita menggunakan
fungsi `svector`. Sementara itu, untuk menambahkan vektor ke suatu
posisi, kita menggunakan fungsi `saddvector`.


\>v=svector(FMIPA,Solo); sposprint(saddvector(FMIPA,v)), sposprint(Solo),


    S 7°34.333' E 110°49.683'
    S 7°34.333' E 110°49.683'

Fungsi-fungsi ini mengasumsikan bahwa Bumi berbentuk bola sempurna.
Hal yang sama juga berlaku untuk perhitungan pada permukaan Bumi.


\>sposprint(esadd(FMIPA,esdir(FMIPA,Solo),esdist(FMIPA,Solo))), sposprint(Solo),


    S 7°34.333' E 110°49.683'
    S 7°34.333' E 110°49.683'

Sekarang, mari kita beralih ke contoh yang lebih besar, yaitu
perjalanan dari Tugu Jogja ke Monas Jakarta(menggunakan Google Earth
untuk mencari koordinatnya).


\>Tugu=[-7.7833°,110.3661°]; Monas=[-6.175°,106.811944°];

\>sposprint(Tugu), sposprint(Monas)


    S 7°46.998' E 110°21.966'
    S 6°10.500' E 106°48.717'

Menurut Google Earth, jaraknya adalah 429,66 km. Hasil yang kita
peroleh merupakan pendekatan yang cukup baik.


\>esdist(Tugu, Monas)-\>" km" // perkiraan jarak Tugu Jogja - Monas Jakarta


    Commands must be separated by semicolon or comma!
    Found:  // perkiraan jarak Tugu Jogja - Monas Jakarta (character 32)
    You can disable this in the Options menu.
    Error in:
    esdist(Tugu, Monas)-&gt;" km" // perkiraan jarak Tugu Jogja - Mon ...
                              ^

Arah perjalanan (*heading*) tersebut sama dengan arah yang dihitung
menggunakan Google Earth.


\>degprint(esdir(Tugu,Monas))


    294°17'2.85''

Namun, kita tidak lagi memperoleh posisi tujuan yang tepat jika kita
menambahkan arah perjalanan (*heading*) dan jarak tersebut ke posisi
awal. Hal ini terjadi karena kita tidak menghitung fungsi invers
secara eksak, melainkan menggunakan pendekatan terhadap jari-jari Bumi
di sepanjang lintasan.


\>sposprint(esadd(Tugu,esdir(Tugu,Monas),esdist(Tugu,Monas)))


    S 6°10.500' E 106°48.717'

Namun, besar kesalahannya tidak terlalu signifikan.


\>sposprint(Monas),


    S 6°10.500' E 106°48.717'

Tentu saja, kita tidak dapat berlayar dengan arah kompas yang sama
dari satu tujuan ke tujuan lainnya jika ingin menempuh jalur
terpendek. Bayangkan kamu terbang ke arah timur laut (NE) dari
sembarang titik di permukaan Bumi. Pada akhirnya, kamu akan bergerak
berputar menuju Kutub Utara. Lingkaran besar tidak mengikuti arah
kompas yang tetap!


Perhitungan berikut menunjukkan bahwa tujuan yang kita capai akan jauh
meleset dari tujuan sebenarnya jika kita mempertahankan arah
perjalanan yang sama sepanjang perjalanan.


\>dist=esdist(Tugu,Monas); hd=esdir(Tugu,Monas);


Sekarang kita membagi jarak tersebut menjadi 10 bagian, masing-masing
sebesar sepersepuluh dari total jarak. Kemudian, kita menempuh setiap
bagian dengan menggunakan arah perjalanan menuju Monas yang telah kita
peroleh dari Tugu.


\>p=Tugu; loop 1 to 10; p=esadd(p,hd,dist/10); end;


Hasilnya jauh meleset.


\>sposprint(p), skmprint(esdist(p,Monas))


    S 6°11.250' E 106°48.372'
         1.529km

Sebagai contoh lain, mari kita ambil dua titik di permukaan Bumi yang
berada pada garis lintang yang sama.


\>P1=[30°,10°]; P2=[30°,50°];


Jalur terpendek dari P1 ke P2 bukanlah mengikuti garis lintang 30°,
melainkan melalui jalur yang lebih pendek dan dimulai dari titik P1
yang posisinya 10° lebih ke utara.


\>sdegprint(esdir(P1,P2))


         79.69°

Namun, jika kita mengikuti pembacaan kompas ini, kita justru akan
bergerak berputar-putar menuju Kutub Utara! Oleh karena itu, kita
harus menyesuaikan arah perjalanan selama perjalanan berlangsung.
Untuk memperoleh perkiraan kasar, kita melakukan penyesuaian arah
setiap kali menempuh 1/10 dari total jarak.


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

Jarak yang dihasilkan tidak tepat karena akan terjadi sedikit
kesalahan jika kita mempertahankan arah perjalanan yang sama terlalu
lama.


\>skmprint(esdist(p,P2))


         0.203km

Kita memperoleh hasil pendekatan yang cukup baik jika kita
menyesuaikan arah perjalanan (heading) setiap kali menempuh 1/100 dari
total jarak antara Tugu dan Monas.


\>p=Tugu; dist=esdist(Tugu,Monas); ...  
\>     loop 1 to 100; p=esadd(p,esdir(p,Monas),dist/100); end;

\>skmprint(esdist(p,Monas))


         0.000km

Untuk keperluan navigasi, kita dapat memperoleh serangkaian koordinat
posisi GPS di sepanjang lingkaran besar menuju Monas menggunakan
fungsi `navigate`.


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

Kita membuat sebuah fungsi yang menggambarkan Bumi, dua posisi, serta
posisi-posisi di antara keduanya.


\>function testplot ...


    useglobal;
    plotearth;
    plotpos(Tugu,"Tugu Jogja"); plotpos(Monas,"Tugu Monas");
    plotposline(v);
    endfunction
</pre>
Now plot everything.


\>plot3d("testplot",angle=25, height=6,\>own,\>user,zoom=4):


![images/TugasAplikom7Kridhosari25030630108-157.png](images/TugasAplikom7Kridhosari25030630108-157.png)

Atau, gunakan `plot3d` untuk mendapatkan tampilan anaglif dari grafik
tersebut. Tampilan ini terlihat sangat menarik jika dilihat
menggunakan kacamata merah-sian.


\>plot3d("testplot",angle=25,height=6,distance=5,own=1,anaglyph=1,zoom=4):


![images/TugasAplikom7Kridhosari25030630108-158.png](images/TugasAplikom7Kridhosari25030630108-158.png)

# Latihan

1. Gambarlah segi-n beraturan jika diketahui titik pusat O, n, dan
jarak titik pusat ke titik-titik sudut segi-n tersebut (jari-jari
lingkaran luar segi-n), r.


Petunjuk:


* 
Besar sudut pusat yang menghadap masing-masing sisi segi-n adalah
* (360/n).

* 
Titik-titik sudut segi-n merupakan perpotongan lingkaran luar segi-n
* dan garis-garis yang melalui pusat dan saling membentuk sudut sebesar
* kelipatan (360/n).

* 
Untuk n ganjil, pilih salah satu titik sudut adalah di atas.

* 
Untuk n genap, pilih 2 titik di kanan dan kiri lurus dengan titik
* pusat.

* 
Anda dapat menggambar segi-3, 4, 5, 6, 7, dst beraturan.


2. Gambarlah suatu parabola yang melalui 3 titik yang diketahui.


Petunjuk:


- Misalkan persamaan parabolanya y= ax^2+bx+c.


- Substitusikan koordinat titik-titik yang diketahui ke persamaan
tersebut.


- Selesaikan SPL yang terbentuk untuk mendapatkan nilai-nilai a, b, c.


3. Gambarlah suatu segi-4 yang diketahui keempat titik sudutnya,
misalnya A, B, C, D.


   - Tentukan apakah segi-4 tersebut merupakan segi-4 garis singgung
(sisinya-sisintya merupakan garis singgung lingkaran yang sama yakni
lingkaran dalam segi-4 tersebut).


   - Suatu segi-4 merupakan segi-4 garis singgung apabila keempat
garis bagi sudutnya bertemu di satu titik.


   - Jika segi-4 tersebut merupakan segi-4 garis singgung, gambar
lingkaran dalamnya.


   - Tunjukkan bahwa syarat suatu segi-4 merupakan segi-4 garis
singgung apabila hasil kali panjang sisi-sisi yang berhadapan sama.


4. Gambarlah suatu ellips jika diketahui kedua titik fokusnya,
misalnya P dan Q. Ingat ellips dengan fokus P dan Q adalah tempat
kedudukan titik-titik yang jumlah jarak ke P dan ke Q selalu sama
(konstan).


5. Gambarlah suatu hiperbola jika diketahui kedua titik fokusnya,
misalnya P dan Q. Ingat ellips dengan fokus P dan Q adalah tempat
kedudukan titik-titik yang selisih jarak ke P dan ke Q selalu sama
(konstan).


## Ringkasan Teori dan Penyelesaian Latihan

Bagian ini menyelesaikan lima latihan pada bagian akhir bahan
EMT4Geometri. Semua koordinat dan konstanta contoh dipilih agar
hasilnya dapat diperiksa langsung. Perintah yang berawalan $ mengirim
ekspresi ke Maxima; perintah biasa dihitung oleh Euler.


Pada bidang Kartesius, garis direpresentasikan sebagai [a,b,c] dengan
persamaan ax+by=c. Jarak dua titik dihitung dengan distance, proyeksi
ke garis dengan projectToLine, sedangkan areaTriangle menghitung luas
segitiga. Persamaan lingkaran berpusat O berjari-jari r adalah
(x-O_x)^2+(y-O_y)^2=r^2.


## Latihan 1: Segi-n Beraturan

Sudut pusat antara dua titik sudut berurutan pada segi-n beraturan
adalah 2*pi/n. Dengan pusat O dan sudut awal phi, titik sudut ke-k
dapat ditulis:


$$V_k=O+r\left(\cos\left(\phi+\frac{2\pi k}{n}\right),\sin\left(\phi+\frac{2\pi k}{n}\right)\right),\quad k=0,\ldots,n-1.$$Untuk n ganjil dipilih phi=pi/2 agar satu titik berada di atas O;
untuk n genap phi=0 sehingga dua titik berhadapan berada pada garis
mendatar.


Contoh berikut menggambar segi-7 berjari-jari 2. Ubah npoly menjadi 3,
4, 5, atau bilangan bulat lain yang lebih besar dari 2 untuk mencoba
bentuk berbeda.


\>npoly=7; radpoly=2; Opoly=[0,0]; // memilih banyak sisi, jari-jari, dan pusat

\>if mod(npoly,2)==1 then phi=pi/2; else phi=0; endif; // mengatur orientasi sesuai paritas n

\>Vpoly=zeros(npoly,2); // menyediakan satu baris koordinat untuk setiap titik sudut

\>loop 1 to npoly; theta=phi+2\*pi\*(#-1)/npoly; Vpoly[#]=Opoly+radpoly\*[cos(theta),sin(theta)]; end; // menghitung koordinat titik sudut

\>setPlotRange(-2.5,2.5,-2.5,2.5); aspect(1); plotCircle(circleWithCenter(Opoly,radpoly),"lingkaran luar"); // menetapkan skala sama dan menggambar lingkaran luar

\>loop 1 to npoly; plotPoint(Vpoly[#]); j=mod(#,npoly)+1; plotSegment(Vpoly[#],Vpoly[j]); end: // menggambar titik dan menghubungkan sisi terakhir kembali ke titik pertama


![images/TugasAplikom7Kridhosari25030630108-160.png](images/TugasAplikom7Kridhosari25030630108-160.png)

Sisi segi-n beraturan memiliki panjang 2r sin(pi/n). Untuk n=7 dan
r=2, panjang sisinya sekitar 1.7355.


\>distance(Vpoly[1],Vpoly[2]) // memeriksa panjang sisi dari dua titik sudut berurutan


    1.73553495647

## Latihan 2: Parabola Melalui Tiga Titik

Bentuk y=ax^2+bx+c memiliki tiga koefisien. Tiga titik dengan absis
berbeda menghasilkan sistem tiga persamaan; setelah a,b,c diperoleh,
kurva dapat digambar dan ketiga titik dapat diperiksa kembali.


Pilih titik (-1,2), (0,1), dan (2,5). Perintah Maxima menyelesaikan
sistem persamaan untuk koefisien parabola.


\>parsol &= solve([pa\*(-1)^2+pb\*(-1)+pc=2,pa\*0^2+pb\*0+pc=1,pa\*2^2+pb\*2+pc=5],[pa,pb,pc]); $parsol // mencari koefisien dari ketiga syarat titik


$$\left[ \left[ {\it pa}=1 , {\it pb}=0 , {\it pc}=1 \right] 
  \right] $$Hasilnya a=1, b=0, c=1, sehingga persamaan parabolanya y=x^2+1.


\>function parabolaLatihan(x):=x^2+1 // mendefinisikan fungsi hasil penyelesaian

\>parabolaLatihan([-1,0,2]) // memeriksa nilai fungsi pada absis ketiga titik


    [2,  1,  5]

\>setPlotRange(-3,3,-1,6); aspect(1); plot2d("x^2+1",xmin=-3,xmax=3); // menggambar parabola pada rentang yang memuat ketiga titik

\>plotPoint([-1,2],"A"); plotPoint([0,1],"B"); plotPoint([2,5],"C"): // menandai titik-titik yang dilalui parabola


![images/TugasAplikom7Kridhosari25030630108-162.png](images/TugasAplikom7Kridhosari25030630108-162.png)

Hasil pemeriksaan fungsi adalah [2,1,5], sama dengan ordinat ketiga
titik yang diberikan.


## Latihan 3: Segi-4 Garis Singgung dan Koreksi Syarat

Segi-4 garis singgung adalah segi-4 cembung yang keempat sisinya
menyinggung satu lingkaran. Pusat lingkaran dalam terletak pada
perpotongan garis-garis bagi sudut dalam. Jika panjang sisi berurutan
adalah a,b,c,d, teorema Pitot menyatakan bahwa segi-4 garis singgung
memenuhi a+c=b+d: jumlah panjang sisi-sisi yang berhadapan sama.


Catatan koreksi: naskah latihan menyebut “hasil kali” panjang sisi
berhadapan. Hasil kali yang sama bukan syarat yang cukup. Contoh
tandingan di bawah memiliki hasil kali pasangan sisi berhadapan sama,
tetapi jumlahnya berbeda dan segi-4 tersebut tidak mempunyai lingkaran
dalam yang menyinggung keempat sisi.


Contoh pertama adalah persegi dengan titik-titik sudut A,B,C,D.


\>A4=[-1,-1]; B4=[1,-1]; C4=[1,1]; D4=[-1,1]; // menentukan persegi dengan sisi 2

\>setPlotRange(-2,2,-2,2); aspect(1); plotPoint(A4,"A"); plotPoint(B4,"B"); plotPoint(C4,"C"); plotPoint(D4,"D"); // menetapkan bidang dan menandai titik sudut

\>plotSegment(A4,B4); plotSegment(B4,C4); plotSegment(C4,D4); plotSegment(D4,A4): // menggambar batas segi-4


![images/TugasAplikom7Kridhosari25030630108-163.png](images/TugasAplikom7Kridhosari25030630108-163.png)

\>gA4=angleBisector(D4,A4,B4); gB4=angleBisector(A4,B4,C4); gC4=angleBisector(B4,C4,D4); gD4=angleBisector(C4,D4,A4); // membentuk empat garis bagi sudut dalam

\>I4=lineIntersection(gA4,gB4); r4=distance(I4,projectToLine(I4,lineThrough(A4,B4))); // mencari pusat dan jarak tegak lurusnya ke salah satu sisi

\>color(5); plotCircle(circleWithCenter(I4,r4),"lingkaran dalam"): // menggambar lingkaran yang menyinggung keempat sisi persegi


![images/TugasAplikom7Kridhosari25030630108-164.png](images/TugasAplikom7Kridhosari25030630108-164.png)

\>distance(I4,projectToLine(I4,gC4)), distance(I4,projectToLine(I4,gD4)) // memeriksa bahwa garis bagi lainnya juga melalui pusat


    0
    0

\>sA4=distance(A4,B4); sB4=distance(B4,C4); sC4=distance(C4,D4); sD4=distance(D4,A4); // menghitung panjang sisi-sisi

\>sA4+sC4, sB4+sD4, sA4\*sC4, sB4\*sD4 // membandingkan jumlah dan hasil kali sisi yang berhadapan


    4
    4
    4
    4

Untuk persegi, pusat lingkaran dalam adalah (0,0), jari-jarinya 1,
jumlah sisi berhadapan adalah 4 dan 4, serta hasil kalinya 4 dan 4.


Trapesium berikut memperlihatkan mengapa kesamaan hasil kali saja
tidak cukup.


\>A4t=[-2,0]; B4t=[2,0]; C4t=[1,sqrt(7)]; D4t=[-1,sqrt(7)]; // menentukan trapesium sama kaki

\>setPlotRange(-3,3,-1,4); aspect(1); plotPoint(A4t,"A"); plotPoint(B4t,"B"); plotPoint(C4t,"C"); plotPoint(D4t,"D"); // menyiapkan bidang dan titik-titiknya

\>plotSegment(A4t,B4t); plotSegment(B4t,C4t); plotSegment(C4t,D4t); plotSegment(D4t,A4t): // menggambar segi-4 contoh tandingan


![images/TugasAplikom7Kridhosari25030630108-165.png](images/TugasAplikom7Kridhosari25030630108-165.png)

\>tA=distance(A4t,B4t); tB=distance(B4t,C4t); tC=distance(C4t,D4t); tD=distance(D4t,A4t); // menghitung panjang sisi

\>tA\*tC, tB\*tD, tA+tC, tB+tD // hasil kali sama, tetapi jumlah sisi berhadapan tidak sama


    8
    8
    6
    5.65685424949

Hasil kali kedua pasangan adalah 8, sedangkan jumlahnya 6 dan
4*sqrt(2). Karena jumlah sisi berhadapan tidak sama, teorema Pitot
memastikan trapesium ini bukan segi-4 garis singgung. Jadi teks
latihan seharusnya menyebut “jumlah”, bukan “hasil kali”.


## Latihan 4: Elips dengan Dua Fokus

Elips adalah tempat kedudukan titik-titik X yang jumlah jaraknya ke
dua fokus tetap, |XP|+|XQ|=2a. Jika jarak pusat ke fokus adalah c,
maka sumbu semi-minor memenuhi b^2=a^2-c^2; untuk fokus pada sumbu-x,
persamaan elipsnya x^2/a^2+y^2/b^2=1.


Ambil fokus P=(-2,0), Q=(2,0), dan jumlah jarak 6. Maka a=3, c=2, dan
b=sqrt(5).


\>load geometry


    Numerical and symbolic geometry.

\>Pe=[-2,0]; Qe=[2,0]; ae=3; be=sqrt(ae^2-2^2);

\>function elipsX(t):=ae\*cos(t)

\>function elipsY(t):=be\*sin(t)

\>setPlotRange(-4,4,-3,3); aspect(1);

\>plot2d(&elipsX,&elipsY,xmin=0,xmax=2\*pi,square=1);

\>plotPoint(Pe,"P"); plotPoint(Qe,"Q"):


![images/TugasAplikom7Kridhosari25030630108-166.png](images/TugasAplikom7Kridhosari25030630108-166.png)

\>Me=[ae,0]; distance(Me,Pe), distance(Me,Qe), distance(Me,Pe)+distance(Me,Qe)


    5
    1
    6

Jarak dari Me=(3,0) ke kedua fokus adalah 5 dan 1; jumlahnya 6, sesuai
definisi elips. Persamaannya adalah x^2/9+y^2/5=1.


## Latihan 5: Hiperbola dengan Dua Fokus

Hiperbola adalah tempat kedudukan titik-titik X yang nilai mutlak
selisih jaraknya ke dua fokus tetap, ||XP|-|XQ||=2a. Untuk fokus
P=(-c,0), Q=(c,0) dengan c&gt;a, persamaannya x^2/a^2-y^2/b^2=1 dengan
b^2=c^2-a^2. Parameterisasi kedua cabangnya ialah x=+/-a cosh(t), y=b
sinh(t).


Ambil fokus P=(-3,0), Q=(3,0), dan selisih jarak 4. Maka a=2, c=3, dan
b=sqrt(5).


\>Ph=[-3,0]; Qh=[3,0]; ah=2; bh=sqrt(3^2-ah^2); // menetapkan fokus dan parameter hiperbola

\>function hiperbolaKanan(t):=ah\*cosh(t)

\>function hiperbolaKiri(t):=-ah\*cosh(t)

\>function hiperbolaY(t):=bh\*sinh(t)

\>setPlotRange(-8,8,-8,8); aspect(1);

\>plot2d(&hiperbolaKanan,&hiperbolaY,xmin=-1.5,xmax=1.5,square=1);

\>plot2d(&hiperbolaKiri,&hiperbolaY,xmin=-1.5,xmax=1.5,square=1,add=1);

\>plotPoint(Ph,"P"); plotPoint(Qh,"Q"):


![images/TugasAplikom7Kridhosari25030630108-167.png](images/TugasAplikom7Kridhosari25030630108-167.png)

\>Mh=[ah,0]; distance(Mh,Ph), distance(Mh,Qh), abs(distance(Mh,Ph)-distance(Mh,Qh)) // menguji selisih jarak pada titik puncak


    5
    1
    4

Hiperbola yang berfokus di P=(-3,0) dan Q=(3,0), dengan selisih jarak
tetap 4, memiliki persamaan x^2/4-y^2/5=1. Grafiknya terdiri atas dua
cabang yang membuka ke kiri dan kanan; titik puncaknya adalah (-2,0)
dan (2,0).


# Jawaban Latihan Contoh 1

Garis bagi sudut dalam segitiga berpotongan di satu titik yang disebut
incenter atau pusat lingkaran dalam. Jarak tegak lurus dari incenter
ke setiap sisi sama; jarak itu adalah jari-jari lingkaran dalam r.
Kaki proyeksi tegak lurus tersebut merupakan titik singgung lingkaran
dalam dengan sisi.


Garis sumbu sisi-sisi segitiga berpotongan di circumcenter O atau
pusat lingkaran luar. Jarak O ke setiap titik sudut sama dengan
jari-jari lingkaran luar R. Untuk luas segitiga K dan semikeliling s
berlaku K=r*s. Dengan panjang sisi a,b,c juga berlaku K=abc/(4R).


## Segitiga ABC yang Digunakan

Koordinat segitiga pada Contoh 1 adalah A=(1,0), B=(0,1), dan C=(2,2).
Panjang AB=sqrt(2), sedangkan BC=CA=sqrt(5), sehingga ABC merupakan
segitiga sama kaki dengan puncak di C.Untuk segitiga
A=(1,0),B=(0,1),C=(2,2)A=(1,0), B=(0,1),
C=(2,2)A=(1,0),B=(0,1),C=(2,2)


\>load geometry


    Numerical and symbolic geometry.

\>A=[1,0]; B=[0,1]; C=[2,2]; // menetapkan titik sudut segitiga

\>distance(A,B), distance(B,C), distance(C,A) // menampilkan panjang ketiga sisi


    1.41421356237
    2.2360679775
    2.2360679775

\>Kabc=abs(areaTriangle(A,B,C)); Kabc // menghitung luas segitiga dari koordinat


    1.5

Luas ABC adalah 1.5 satuan luas. Karena BC=CA, garis bagi dari C juga
merupakan sumbu simetri segitiga.


## Latihan 1: Menentukan Titik Singgung

Incenter diperoleh sebagai perpotongan dua garis bagi. Titik singgung
pada suatu sisi dicari dengan memproyeksikan incenter secara tegak
lurus ke garis sisi tersebut.


\>gA=angleBisector(B,A,C); gB=angleBisector(A,B,C); gC=angleBisector(A,C,B); // garis bagi di A, B, dan C

\>P=lineIntersection(gA,gB); // pusat lingkaran dalam

\>T1=projectToLine(P,lineThrough(A,B)); // titik singgung pada AB

\>T2=projectToLine(P,lineThrough(B,C)); // titik singgung pada BC

\>T3=projectToLine(P,lineThrough(C,A)); // titik singgung pada CA

\>P, T1, T2, T3 // menampilkan pusat dan titik-titik singgung


    [0.86038,  0.86038]
    [0.5,  0.5]
    [0.632456,  1.31623]
    [1.31623,  0.632456]

Hasilnya P=(0.860380,0.860380), T1=(0.5,0.5), T2=(0.632456,1.316228),
dan T3=(1.316228,0.632456).


## Latihan 2: Menggambar dan Mengklasifikasikan Segitiga Singgung

Hubungkan ketiga titik singgung untuk membentuk segitiga singgung
T1T2T3. Panjang sisinya menunjukkan bahwa segitiga ini sama kaki;
sudut-sudutnya yang kurang dari 90 derajat menunjukkan bahwa segitiga
itu lancip.


\>l1=distance(T1,T2); l2=distance(T2,T3); l3=distance(T3,T1); l1, l2, l3 // membandingkan panjang sisi segitiga singgung


    0.826905214631
    0.966999966873
    0.826905214631

\>degprint(computeAngle(T2,T1,T3)); degprint(computeAngle(T1,T2,T3)); degprint(computeAngle(T1,T3,T2)) // menampilkan besar sudut-sudutnya


    54°13'2.91''

\>setPlotRange(-0.2,2.4,-0.2,2.4); aspect(1); plotPoint(A,"A"); plotPoint(B,"B"); plotPoint(C,"C"); // menyiapkan bidang dan titik sudut

\>plotSegment(A,B); plotSegment(B,C); plotSegment(C,A); plotCircle(circleWithCenter(P,distance(P,T1)),"lingkaran dalam"); // menggambar segitiga dan lingkaran dalam

\>color(4); plotSegment(T1,T2); plotSegment(T2,T3); plotSegment(T3,T1); color(3); plotPoint(T1,"T1"); plotPoint(T2,"T2"); plotPoint(T3,"T3"): // menonjolkan segitiga singgung


![images/TugasAplikom7Kridhosari25030630108-168.png](images/TugasAplikom7Kridhosari25030630108-168.png)

Sisi T1T2 dan T3T1 sama panjang, sekitar 0.826905; sisi T2T3 sekitar
0.966999. Sudut-sudutnya sekitar 71.565Â°, 54.217Â°, dan 54.217Â°.
Jadi T1T2T3 adalah segitiga sama kaki lancip.


## Latihan 3: Menghitung Luas Segitiga Singgung

Fungsi areaTriangle menghitung luas dari koordinat ketiga titik. Nilai
mutlak digunakan agar luas selalu positif, terlepas dari urutan titik.


\>Ksinggung=abs(areaTriangle(T1,T2,T3)); Ksinggung // luas segitiga T1T2T3


    0.324341649025

Luas segitiga singgung sekitar 0.324342 satuan luas.


## Latihan 4: Memeriksa Garis Bagi Ketiga

Tiga garis bagi suatu segitiga harus bertemu di incenter yang sama.
Karena P sudah diperoleh dari dua garis bagi, periksa apakah proyeksi
P pada garis bagi ketiga tetap P.


\>distance(P,projectToLine(P,gC)) // jarak P ke garis bagi di C


    0

Hasilnya 0 atau sangat dekat dengan 0 karena pembulatan numerik. Ini
menunjukkan garis bagi di C juga melalui P.


## Latihan 5: Menggambar dan Memeriksa Jari-jari Dalam

Ruas dari P ke titik singgung tegak lurus terhadap sisi dan panjangnya
sama dengan r. Ketiga ruas dapat digambar sekaligus dan diukur.


\>r=distance(P,T1); distance(P,T1), distance(P,T2), distance(P,T3) // membandingkan ketiga jari-jari


    0.509653732104
    0.509653732104
    0.509653732104

\>color(5); plotSegment(P,T1); plotSegment(P,T2); plotSegment(P,T3): // menggambar jari-jari menuju titik singgung


![images/TugasAplikom7Kridhosari25030630108-169.png](images/TugasAplikom7Kridhosari25030630108-169.png)

Ketiga jarak sama, sekitar 0.509654. Ruas PT1, PT2, dan PT3 merupakan
jari-jari lingkaran dalam.


## Latihan 6: Membandingkan Luas Lingkaran dan Segitiga

Luas lingkaran adalah pi kali kuadrat jari-jarinya. Selain itu, luas
segitiga sama dengan r*s dan abc/(4R), dengan s semikeliling dan R
jari-jari lingkaran luar.


\>co=circleThrough(A,B,C); O=getCircleCenter(co); R=getCircleRadius(co); // menentukan pusat dan jari-jari lingkaran luar

\>s=(distance(A,B)+distance(B,C)+distance(C,A))/2; // menghitung semikeliling

\>Ain=pi\*r^2; Aout=pi\*R^2; Ain, Kabc, Aout // membandingkan luas lingkaran dalam, segitiga, dan lingkaran luar


    0.81601903655
    1.5
    4.36332312999

\>Kabc, r\*s, distance(A,B)\*distance(B,C)\*distance(C,A)/(4\*R) // memeriksa dua rumus luas segitiga


    1.5
    1.5
    1.5

\>Ain/Aout, (r/R)^2 // membandingkan rasio luas lingkaran dengan kuadrat rasio jari-jari


    0.187017787187
    0.187017787187

Hasilnya Kabc=1.5, Ain sekitar 0.816019, dan Aout sekitar 4.363323.
Jadi luas lingkaran dalam &lt; luas segitiga ABC &lt; luas lingkaran luar.
Kedua rumus K=r*s dan K=abc/(4R) menghasilkan luas segitiga yang sama.
Rasio Ain/Aout sama dengan (r/R)^2, sekitar 0.187018; luas kedua
lingkaran tidak sama dengan luas segitiga.


# Teori Tambahan: Rumus Heron

Untuk segitiga dengan panjang sisi a,b,c dan semikeliling s=(a+b+c)/2,
rumus Heron menyatakan K=sqrt(s(s-a)(s-b)(s-c)). Rumus ini berguna
ketika panjang sisi diketahui tetapi tinggi segitiga tidak diberikan.


## Contoh Tambahan 1: Segitiga dengan Sisi 13, 14, dan 15

Titik A2=(0,0), B2=(14,0), dan C2=(5,12) menghasilkan sisi 13, 14, dan
15. Luas koordinat dapat dibandingkan dengan rumus Heron dan rumus
alas-kali-tinggi.


\>A2=[0,0]; B2=[14,0]; C2=[5,12]; // menentukan koordinat segitiga

\>distance(A2,C2), distance(B2,C2), distance(A2,B2) // memeriksa panjang sisi


    13
    15
    14

\>Kkoord=abs(areaTriangle(A2,B2,C2)); s2=(13+14+15)/2; KHeron=sqrt(s2\*(s2-13)\*(s2-14)\*(s2-15)); // menghitung luas dengan dua metode

\>Kkoord, KHeron, 14\*12/2 // membandingkan luas koordinat, Heron, dan alas-tinggi


    84
    84
    84

Ketiga metode menghasilkan 84 satuan luas. Semikelilingnya 21;
kesamaan hasil menunjukkan perhitungan konsisten.


\>co2=circleThrough(A2,B2,C2); getCircleCenter(co2), getCircleRadius(co2) // mendapatkan lingkaran luar segitiga


    [7,  4.125]
    8.125

Lingkaran luar berpusat di (7,4.125) dan berjari-jari 8.125; jarak
pusat ke ketiga titik sudut sama.


# Teori Tambahan: Tali Busur Lingkaran

Jika sebuah garis memotong lingkaran, titik potongnya merupakan ujung
tali busur. Garis dari pusat yang tegak lurus tali busur membagi tali
busur sama panjang. Teorema Pythagoras menghubungkan jari-jari, jarak
pusat ke tali busur, dan setengah panjang tali busur.


## Contoh Tambahan 2: Garis Memotong Lingkaran

Untuk lingkaran x^2+y^2=25 dan garis y=3, substitusi y=3 memberi
x^2=16, sehingga titik potongnya (-4,3) dan (4,3). Setengah tali busur
panjangnya 4; jarak pusat ke garis adalah 3.


\>O3=[0,0]; c3=circleWithCenter(O3,5); g3=lineThrough([-6,3],[6,3]); // membentuk lingkaran dan garis

\>{U1,U2,nIntersections}=lineCircleIntersections(g3,c3); // menghitung titik potong dan banyaknya

\>U1, U2, nIntersections // menampilkan hasil perpotongan


    [4,  3]
    [-4,  3]
    2

\>H3=projectToLine(O3,g3); H3, distance(H3,U1), distance(H3,U2), distance(U1,U2) // memeriksa titik tengah dan panjang tali busur


    [0,  3]
    4
    4
    8

\>setPlotRange(-6,6,-6,6); aspect(1); plotCircle(c3); plotLine(g3); plotPoint(U1,"U1"); plotPoint(U2,"U2"): // menggambar lingkaran, garis, dan titik potong


![images/TugasAplikom7Kridhosari25030630108-170.png](images/TugasAplikom7Kridhosari25030630108-170.png)

Titik potongnya (-4,3) dan (4,3), nIntersections=2. Proyeksi pusat
adalah H3=(0,3); jarak H3 ke kedua ujung tali busur adalah 4,
sedangkan panjang tali busur adalah 8. Persamaan 3^2+4^2=5^2 memeriksa
segitiga siku-siku yang terbentuk.


