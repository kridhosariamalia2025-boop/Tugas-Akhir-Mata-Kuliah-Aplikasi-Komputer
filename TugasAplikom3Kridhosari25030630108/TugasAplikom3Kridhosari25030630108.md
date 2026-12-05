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

Menyederhanakan bentuk aljabar:


$$6x^{-3}y^5\times -7x^2y^{-9}$$\>$&6\*x^(-3)\*y^5\*-7\*x^2\*y^(-9)


$$-\frac{42}{x\,y^4}$$Menjabarkan:


$$(6x^{-3}+y^5)(-7x^2-y^{-9})$$\>$&showev('expand((6\*x^(-3)+y^5)\*(-7\*x^2-y^(-9))))


$${\it expand}\left(\left(-\frac{1}{y^9}-7\,x^2\right)\,\left(y^5+  \frac{6}{x^3}\right)\right)=-7\,x^2\,y^5-\frac{1}{y^4}-\frac{6}{x^3  \,y^9}-\frac{42}{x}$$## The Command Line

Satu baris perintah Euler terdiri dari satu atau beberapa perintah
Euler yang diikuti oleh titik koma ";" atau koma ",". Titik koma
mencegah pencetakan hasil. Koma setelah perintah terakhir boleh
dihilangkan.




Baris perintah berikut hanya akan mencetak hasil dari ekspresi, bukan
penugasan (assignment) maupun 


perintah format. 


\>r:=2; h:=4; pi\*r^2\*h/3


    16.7551608191

Perintah-perintah harus dipisahkan dengan spasi. Baris perintah
berikut mencetak kedua hasilnya. 


\>pi\*2\*r\*h, %+2\*pi\*r\*h // Ingat tanda % menyatakan hasil perhitungan terakhir sebelumnya


    50.2654824574
    100.530964915

Baris perintah dijalankan sesuai urutan saat pengguna menekan Enter.
Jadi Anda akan mendapatkan nilai baru setiap kali Anda menjalankan
baris kedua.


\>x := 1;

\>x := cos(x) // nilai cosinus (x dalam radian)


    0.540302305868

\>x := cos(x)


    0.857553215846

Jika dua baris dihubungkan dengan "...", kedua baris tersebut akan
selalu dijalankan secara bersamaan. 


\>x := 1.5; ...  
\>   x := (x+2/x)/2, x := (x+2/x)/2, x := (x+2/x)/2, 


    1.41666666667
    1.41421568627
    1.41421356237

Ini juga cara yang baik untuk memecah perintah yang panjang menjadi
dua baris atau lebih. Anda dapat menekan Ctrl+Return untuk memisahkan
satu baris menjadi dua pada posisi kursor saat itu, atau Ctrl+Back 


untuk menggabungkan baris-baris tersebut. Untuk melipat semua baris
majemuk (multi-line), tekan Ctrl+L.




Setelah itu, baris-baris berikutnya hanya akan terlihat jika salah
satunya sedang difokuskan (dipilih). Untuk melipat satu baris majemuk,
awali baris pertama dengan "%+ ". 


\>%+ x=4+5; ...  
\>    // This line will not be visible once the cursor is off the line


Baris yang diawali dengan %% akan sepenuhnya tidak terlihat. 


    81

Euler mendukung perulangan (loop) pada baris perintah, selama
perulangan tersebut muat dalam satu baris tunggal atau satu baris
majemuk. Tentu saja, di dalam program batasan ini tidak berlaku. Untuk
informasi lebih lanjut, silakan baca pengantar berikut.


\>x=1; for i=1 to 5; x := (x+2/x)/2, end; // menghitung akar 2


    1.5
    1.41666666667
    1.41421568627
    1.41421356237
    1.41421356237

Boleh menggunakan baris majemuk. Pastikan barisnya diakhiri dengan "
...". 


\>x := 1.5; // comments go here before the ...  
\>   repeat xnew:=(x+2/x)/2; until xnew~=x; ...  
\>      x := xnew; ...  
\>   end; ...  
\>   x,


    1.41421356237

Conditional structures do also work.


\>if E^pi\>pi^E; then "Thought so!", endif;


    Thought so!

Saat Anda menjalankan suatu perintah, kursor dapat berada di posisi
mana pun pada baris perintah tersebut. Anda dapat kembali ke perintah
sebelumnya atau berpindah ke perintah berikutnya dengan tombol panah.
Atau Anda dapat mengklik bagian komentar di atas perintah untuk menuju
ke perintah tersebut.


Saat Anda menggerakkan kursor di sepanjang baris, pasangan tanda
kurung buka dan tutup akan disorot. Perhatikan juga baris status.
Setelah tanda kurung buka dari fungsi sqrt(), baris status akan
menampilkan teks bantuan untuk fungsi tersebut. Jalankan perintah
dengan tombol Return.


\>sqrt(sin(10°)/cos(20°))


    0.429875017772

Untuk melihat bantuan bagi perintah terakhir, buka jendela bantuan
dengan F1. Di sana Anda dapat memasukkan teks untuk dicari. Pada baris
kosong, akan ditampilkan bantuan untuk jendela bantuan itu sendiri. 


Anda dapat menekan Escape untuk menghapus baris, atau untuk menutup
jendela bantuan. 


Anda dapat mengklik dua kali pada perintah mana pun untuk membuka
bantuan perintah tersebut. Coba klik dua kali perintah exp pada baris
perintah di bawah ini.


\>exp(log(2.5))


    2.5

nda juga dapat menyalin dan menempel (copy-paste) di Euler. Gunakan
Ctrl-C dan Ctrl-V untuk itu. Untuk menandai teks, seret dengan mouse
atau gunakan Shift bersama tombol kursor mana pun. Selain itu, Anda 


dapat menyalin tanda kurung yang tersorot. 


## Basic Syntax

Euler mengenal fungsi-fungsi matematika yang umum. Seperti yang telah
Anda lihat di atas, fungsi trigonometri dapat bekerja dalam radian
atau derajat. Untuk mengubah ke derajat, tambahkan simbol derajat
(dengan tombol F7) pada nilai tersebut, atau gunakan fungsi rad(x).
Fungsi akar kuadrat disebut sqrt di Euler. Tentu saja,  x^(1/2) juga
memungkinkan.


Untuk menetapkan variabel, gunakan "=" atau ":=". Demi kejelasan,
pengantar ini menggunakan bentuk yang kedua. Spasi tidak berpengaruh,
tetapi spasi antar perintah diperlukan. 


Beberapa perintah dalam satu baris dipisahkan dengan "," atau ";".
Titik koma menyembunyikan keluaran perintah. Di akhir baris perintah,
"," diasumsikan jika ";" tidak ada. 


\>g:=9.81; t:=2.5; 1/2\*g\*t^2


    30.65625

EMT menggunakan sintaks pemrograman untuk ekspresi. Untuk memasukkan 


$$e^2 \cdot \left( \frac{1}{3+4 \log(0.6)}+\frac{1}{7} \right)$$Anda harus memasang tanda kurung dengan benar dan menggunakan / untuk
pecahan. Perhatikan tanda kurung yang tersorot sebagai bantuan.
Perhatikan bahwa konstanta Euler e ditulis sebagai E di EMT.


\>E^2\*(1/(3+4\*log(0.6))+1/7)


    8.77908249441

To compute a complicate expression like


$$\left(\frac{\frac17 + \frac18 + 2}{\frac13 + \frac12}\right)^2 \pi$$you need to enter it in line form.


\>((1/7 + 1/8 + 2) / (1/3 + 1/2))^2 \* pi


    23.2671801626

Pasanglah tanda kurung dengan hati-hati di sekeliling sub-ekspresi
yang harus dihitung lebih dahulu. EMT membantu Anda dengan menyorot
ekspresi yang diakhiri oleh tanda kurung tutup. Anda juga harus
mengetikkan nama "pi" untuk huruf Yunani pi.  


Hasil perhitungan ini adalah bilangan floating point (bilangan
desimal). Secara default hasilnya dicetak dengan ketelitian sekitar 12
digit. Pada baris perintah berikut, kita juga belajar bagaimana
merujuk ke hasil sebelumnya dalam baris yang sama.


\>1/3+1/7, fraction %


    0.47619047619
    10/21

Perintah Euler dapat berupa ekspresi atau perintah primitif. Ekspresi
tersusun dari operator dan fungsi. Jika perlu, ekspresi harus memuat
tanda kurung untuk memaksakan urutan pengerjaan yang benar. Jika ragu,


memasang tanda kurung adalah ide yang baik. Perhatikan bahwa EMT
menampilkan tanda kurung buka dan tutup saat mengedit baris perintah. 


\>(cos(pi/4)+1)^3\*(sin(pi/4)+1)^2


    14.4978445072

Operator numerik Euler meliputi


 + unary or operator plus  
 - unary or operator minus  
 *, /  
 . the matrix product  
 a^b power for positive a or integer b (a**b works too)  
 n! the factorial operator  



dan masih banyak lagi. 


Berikut beberapa fungsi yang mungkin Anda perlukan. Masih banyak lagi
yang lain. 


 sin,cos,tan,atan,asin,acos,rad,deg  
 log,exp,log10,sqrt,logbase  
 bin,logbin,logfac,mod,floor,ceil,round,abs,sign  
 conj,re,im,arg,conj,real,complex  
 beta,betai,gamma,complexgamma,ellrf,ellf,ellrd,elle  
 bitand,bitor,bitxor,bitnot  

Beberapa perintah memiliki alias, misalnya ln untuk log. 


\>ln(E^2), arctan(tan(0.5))


    2
    0.5

\>sin(30°)


    0.5

Pastikan menggunakan tanda kurung (kurung bulat) setiap kali ragu
tentang urutan pengerjaan! Berikut ini tidak sama dengan (2^3)^4, yang
merupakan default untuk 2^3^4 di EMT (beberapa sistem numerik
melakukannya dengan cara sebaliknya).


\>2^3^4, (2^3)^4, 2^(3^4)


    2.41785163923e+24
    4096
    2.41785163923e+24

## Real Numbers

Tipe data utama di Euler adalah bilangan real. Bilangan real
direpresentasikan dalam format IEEE dengan ketelitian sekitar 16 digit
desimal.


\>longest 1/3


         0.3333333333333333 

Representasi internal menmakan 8 byte. 


\>printdual(1/3)


    1.0101010101010101010101010101010101010101010101010101*2^-2

\>printhex(1/3)


    5.5555555555554*16^-1

## Strings

String di Euler didefinisikan dengan "..." 


\>"A string can contain anything."


    A string can contain anything.

String dapat digabungkan dengan | atau dengan +. Ini juga berlaku
untuk bilangan, yang dalam hal ini diubah menjadi string. 


\>"The area of the circle with radius " + 2 + " cm is " + pi\*4 + " cm^2."


    The area of the circle with radius 2 cm is 12.5663706144 cm^2.

Fungsi print juga mengubah bilangan menjadi string. Fungsi ini dapat
menerima jumlah digit dan jumlah tempat desimal (0 untuk keluaran
padat), dan secara opsional sebuah satuan. 


\>"Golden Ratio : " + print((1+sqrt(5))/2,5,0)


    Golden Ratio : 1.61803

Ada string khusus none, yang tidak dicetak. String ini dikembalikan
oleh beberapa fungsi ketika hasilnya tidak penting. (Nilai ini
dikembalikan secara otomatis jika fungsi tidak memiliki pernyataan
return.)


\>none


Untuk mengonversi string menjadi angka, cukup evaluasi saja. Ini juga
berlaku untuk ekspresi (lihat di bawah).


\>"1234.5"()


    1234.5

Untuk mendefinisikan vektor string, gunakan notasi vektor .... 


\>v:=["affe","charlie","bravo"]


    affe
    charlie
    bravo

Vektor string kosong dilambangkan dengan [none]. Vektor string dapat
digabungkan.


\>w:=[none]; w|v|v


    affe
    charlie
    bravo
    affe
    charlie
    bravo

String dapat berisi karakter Unicode. Secara internal, string ini
berisi kode UTF-8. Untuk menghasilkan string seperti itu, gunakan
u"..." dan salah satu entitas HTML.




String Unicode dapat digabungkan seperti string lain. 


\>u"&alpha; = " + 45 + u"&deg;" // pdfLaTeX mungkin gagal menampilkan secara benar


    Î± = 45Â°

I


Di komentar, entitas yang sama seperti , dll. dapat digunakan. Ini
mungkin menjadi alternatif cepat untuk Latex. (Detail lebih lanjut di
komentar di bawah). 


Ada beberapa fungsi untuk membuat atau menganalisis string unicode.
Fungsi strtochar() akan mengenali string Unicode, dan menerjemahkannya
dengan benar. 


\>v=strtochar(u"&Auml; is a German letter")


    [196,  32,  105,  115,  32,  97,  32,  71,  101,  114,  109,  97,  110,
    32,  108,  101,  116,  116,  101,  114]

Hasilnya adalah vektor angka Unicode. Fungsi sebaliknya adalah
chartoutf().


\>v[1]=strtochar(u"&Uuml;")[1]; chartoutf(v)


    Ãœ is a German letter

Fungsi utf() dapat menerjemahkan string dengan entitas dalam variabel
menjadi string Unicode.


\>s="We have &alpha;=&beta;."; utf(s) // pdfLaTeX mungkin gagal menampilkan secara benar


    We have Î±=Î².

Juga memungkinkan untuk menggunakan entitas numerik. 


\>u"&#196;hnliches"


    Ã„hnliches

## Boolean Values

Nilai Boolean direpresentasikan dengan 1=benar atau 0=salah dalam
Euler. String dapat dibandingkan, sama seperti angka. 


\>2<1, "apel"<"banana"


    0
    1

"dan" adalah operator "&amp;&amp;" dan "atau" adalah operator "||", seperti
dalam bahasa C. (Kata "dan" dan "atau" hanya dapat digunakan dalam
kondisi untuk "jika".) 


\>2<E && E<3


    1

Operator Boolean mematuhi aturan bahasa matriks. 


\>(1:10)\>5, nonzeros(%)


    [0,  0,  0,  0,  0,  1,  1,  1,  1,  1]
    [6,  7,  8,  9,  10]

Anda dapat menggunakan fungsi nonzeros() untuk mengekstrak elemen
tertentu dari sebuah vektor. Dalam contoh ini, kita menggunakan
isprime(n) kondisional.


\>N=2|3:2:99 // N berisi elemen 2 dan bilangan2 ganjil dari 3 s.d. 99


    [2,  3,  5,  7,  9,  11,  13,  15,  17,  19,  21,  23,  25,  27,  29,
    31,  33,  35,  37,  39,  41,  43,  45,  47,  49,  51,  53,  55,  57,
    59,  61,  63,  65,  67,  69,  71,  73,  75,  77,  79,  81,  83,  85,
    87,  89,  91,  93,  95,  97,  99]

\>N[nonzeros(isprime(N))] //pilih anggota2 N yang prima


    [2,  3,  5,  7,  11,  13,  17,  19,  23,  29,  31,  37,  41,  43,  47,
    53,  59,  61,  67,  71,  73,  79,  83,  89,  97]

## Output Formats

Format output default EMT mencetak 12 digit. Untuk memastikan kita
melihat default, kita reset formatnya.


\>defformat; pi


    3.14159265359

Secara internal, EMT menggunakan standar IEEE untuk angka ganda dengan
sekitar 16 digit desimal. Untuk melihat jumlah digit penuh, gunakan
perintah "longestformat", atau kami menggunakan operator "longest" 


untuk menampilkan hasil dalam format terpanjang.


\>longest pi


          3.141592653589793 

Di sini adalah representasi heksadesimal internal dari angka ganda. 


\>printhex(pi)


    3.243F6A8885A30*16^0

Format output dapat diubah secara permanen dengan perintah format.


\>format(12,5); 1/3, pi, sin(1)


        0.33333 
        3.14159 
        0.84147 

Default-nya adalah format(12).


\>format(12); 1/3


         0.333333333333 

Fungsi seperti "shortestformat", "shortformat", "longformat" bekerja
untuk vektor dengan cara berikut.


\>shortestformat; random(3,8)


      0.66    0.2   0.89   0.28   0.53   0.31   0.44    0.3 
      0.28   0.88   0.27    0.7   0.22   0.45   0.31   0.91 
      0.19   0.46  0.095    0.6   0.43   0.73   0.47   0.32 

Format default untuk skalar adalah format(12). Namun ini dapat diubah.


\>setscalarformat(5); pi


    3.1416

Fungsi "longestformat" juga mengatur format skalar.


\>longestformat; pi


    3.141592653589793

Sebagai referensi, berikut adalah daftar format keluaran terpenting.


 shortestformat shortformat longformat, longestformat  
 format(length,digits) goodformat(length)  
 fracformat(length)  
 defformat  

Akurasi internal EMT sekitar 16 angka desimal, yang merupakan standar
IEEE. Angka-angka disimpan dalam format internal ini. 


Namun, format keluaran EMT dapat diatur secara fleksibel. 


\>longestformat; pi,


    3.141592653589793

\>format(10,5); pi


      3.14159 

Default-nya adalah defformat(). 


\>defformat; // default


Ada operator pendek yang hanya mencetak satu nilai. Operator
"terpanjang" akan mencetak semua digit valid dari sebuah angka. 


\>longest pi^2/2


          4.934802200544679 

Ada juga operator singkat untuk mencetak hasil dalam format
fraksional. Kami sudah menggunakannya di atas. 


\>fraction 1+1/2+1/3+1/4


    25/12

Karena format internal menggunakan cara biner untuk menyimpan angka,
nilai 0.1 tidak akan direpresentasikan secara tepat. Kesalahan ini
bertambah sedikit, seperti yang Anda lihat pada perhitungan 


berikut. 


\>longest 0.1+0.1+0.1+0.1+0.1+0.1+0.1+0.1+0.1+0.1-1


     -1.110223024625157e-16 

Tapi dengan "longformat" default, Anda tidak akan menyadari hal ini.
Untuk kemudahan, output dari angka yang sangat kecil adalah 0.


\>0.1+0.1+0.1+0.1+0.1+0.1+0.1+0.1+0.1+0.1-1


    0

# Expressions

String atau nama dapat digunakan untuk menyimpan ekspresi matematika,
yang dapat dievaluasi oleh EMT. Untuk ini, gunakan tanda kurung
setelah ekspresi. Jika Anda berniat menggunakan string sebagai
ekspresi,gunakan konvensi untuk menamainya "fx" atau "fxy" dan
sebagainya. Ekspresi lebih diutamakan daripada fungsi. 


Variabel global dapat digunakan dalam evaluasi. 


\>r:=2; fx:="pi\*r^2"; longest fx()


          12.56637061435917 

Parameter diberikan ke x, y, dan z dalam urutan tersebut. Parameter
tambahan dapat ditambahkan menggunakan parameter yang ditetapkan. 


\>fx:="a\*sin(x)^2"; fx(5,a=-1)


    -0.919535764538

Perlu dicatat bahwa ekspresi akan selalu menggunakan variabel global,
bahkan jika ada variabel dalam fungsi dengan nama yang sama. (Jika
tidak, evaluasi ekspresi dalam fungsi bisa menghasilkan hasil yang
sangat membingungkan bagi pengguna yang memanggil fungsi tersebut.) 


\>at:=4; function f(expr,x,at) := expr(x); ...  
\>   f("at\*x^2",3,5) // computes 4\*3^2 not 5\*3^2


    36

Jika Anda ingin menggunakan nilai lain untuk "at" selain nilai global,
Anda perlu menambahkan "at=value". 


\>at:=4; function f(expr,x,a) := expr(x,at=a); ...  
\>   f("at\*x^2",3,5)


    45

Sebagai referensi, kita catat bahwa koleksi panggilan (yang dibahas di
tempat lain) dapat mengandung ekspresi. Jadi kita dapat membuat contoh
di atas sebagai berikut. 


\>at:=4; function f(expr,x) := expr(x); ...  
\>   f({{"at\*x^2",at=5}},3)


    45

Ekspresi dalam x sering digunakan sama seperti fungsi. 


Perlu dicatat bahwa mendefinisikan fungsi dengan nama yang sama
seperti ekspresi simbolik global menghapus variabel ini untuk
menghindari kebingungan antara ekspresi simbolik dan fungsi. 


\>f &= 5\*x;

\>function f(x) := 6\*x;

\>f(2)


    12

Sebagai konvensi, ekspresi simbolik atau numerik sebaiknya dinamai fx,
fxy, dan sebagainya. Skema penamaan ini tidak boleh digunakan untuk
fungsi. 


\>fx &= diff(x^x,x); $&fx


$$x^{x}\,\left(\log x+1\right)$$Bentuk khusus dari sebuah ekspresi memungkinkan variabel apa pun
sebagai parameter tanpa nama untuk evaluasi ekspres-sion, bukan hanya
"x", "y" dan sebagainya. Untuk ini, mulai ekspresi dengan "@(variabel)
...". 


\>"@(a,b) a^2+b^2", %(4,5)


    @(a,b) a^2+b^2
    41

Ini memungkinkan memanipulasi ekspresi dalam variabel lain untuk
fungsi EMT yang membutuhkan ekspresi dalam "x". 


Cara paling sederhana untuk mendefinisikan fungsi sederhana adalah
dengan menyimpan rumusnya dalam ekspresi simbolik atau numerik. Jika
variabel utama adalah x, ekspresi tersebut dapat dievaluasi seperti
fungsi. 


Seperti yang Anda lihat pada contoh berikut, variabel global terlihat
selama evaluasi.


\>fx &= x^3-a\*x;  ...  
\>   a=1.2; fx(0.5)


    -0.475

Semua variabel lain dalam ekspresi dapat ditentukan dalam evaluasi
menggunakan parameter yang ditetapkan. 


\>fx(0.5,a=1.1)


    -0.425

Sebuah ekspresi tidak harus simbolik. Ini diperlukan jika ekspresi
tersebut mengandung fungsi yang hanya diketahui dalam kernel numerik,
bukan dalam Maxima.


# Symbolic Mathematics

EMT melakukan matematika simbolik dengan bantuan Maxima. Untuk
detailnya, mulai dengan tutorial berikut, atau jelajahi referensi
untuk Maxima. Para ahli Maxima harus mencatat bahwa terdapat perbedaan
sintaks antara sintaks asli Maxima dan sintaksis default ekspresi
simbolik di EMT.


Matematika simbolik diintegrasikan secara mulus ke dalam Euler dengan
&amp;. Setiap ekspresi yang dimulai dengan &amp; adalah ekspresi simbolik.
Ekspresi ini dievaluasi dan dicetak oleh Maxima.


Pertama-tama, Maxima memiliki aritmatika "tak hingga" yang dapat
menangani angka sangat besar.


\>$&44!


$$2658271574788448768043625811014615890319638528000000000$$Dengan cara ini, Anda dapat menghitung hasil besar secara tepat. Mari
kita hitung 


$$C(44,10) = \frac{44!}{34! \cdot 10!}$$\>$& 44!/(34!\*10!) // nilai C(44,10)


$$2481256778$$Tentu saja, Maxima memiliki fungsi yang lebih efisien untuk ini
(begitu juga bagian numerik dari EMT).


\>$binomial(44,10) //menghitung C(44,10) menggunakan fungsi binomial()


$$2481256778$$Untuk mempelajari lebih lanjut tentang fungsi tertentu, klik dua kali
pada fungsi tersebut. Misalnya, coba klik dua kali pada "&amp;binomial" di
baris perintah sebelumnya. Ini akan membuka dokumentasi Maxima yang
disediakan oleh pembuat program tersebut. 


Anda akan belajar bahwa hal berikut juga berfungsi.


$$C(x,3)=\frac{x!}{(x-3)!3!}=\frac{(x-2)(x-1)x}{6}$$\>$binomial(x,3) // C(x,3)


$$\frac{\left(x-2\right)\,\left(x-1\right)\,x}{6}$$Jika Anda ingin mengganti x dengan nilai tertentu, gunakan "with".


\>$&binomial(x,3) with x=10 // substitusi x=10 ke C(x,3)


$$120$$Dengan begitu Anda bisa menggunakan solusi dari persamaan di persamaan
lain. 


Ekspresi simbolik dicetak oleh Maxima dalam bentuk 2D. Alasannya
adalah bendera simbolik khusus di string. 


Seperti yang telah Anda lihat dalam contoh sebelumnya dan berikutnya,
jika Anda menginstal LaTeX, Anda dapat mencetak ekspresi simbolik
dengan Latex. Jika tidak, perintah berikut akan mengeluarkan pesan 


kesalahan. 


Untuk mencetak ekspresi simbolik dengan LaTeX, gunakan $ di depan &amp;
(atau Anda dapat menghilangkan &amp;) sebelum perintah. Jangan jalankan
perintah Maxima dengan $, jika Anda belum menginstal LaTeX. 


\>$(3+x)/(x^2+1)


$$\frac{x+3}{x^2+1}$$Ekspresi simbolik diurai oleh Euler. Jika Anda membutuhkan sintaks
kompleks dalam satu ekspresi, Anda dapat melampirkan ekspresi tersebut
dalam "...". Menggunakan lebih dari sekadar ekspresi sederhana memang 


mungkin, tetapi sangat disarankan. 


\>&"v := 5; v^2"


    
                                      25
    

Untuk kelengkapan, kami mencatat bahwa ekspresi simbolik dapat
digunakan dalam program, tetapi perlu dilampirkan dalam tanda kutip.
Selain itu, jauh lebih efektif memanggil Maxima saat waktu kompilasi
jika memungkinkan.


\>$&expand((1+x)^4), $&factor(diff(%,x)) // diff: turunan, factor: faktor


$$4\,\left(x+1\right)^3$$![images/TugasAplikom3Kridhosari25030630108-017.png](images/TugasAplikom3Kridhosari25030630108-017.png)

Sekali lagi, % merujuk pada hasil sebelumnya. 


Untuk mempermudah, kita menyimpan solusi ke variabel simbolik.
Variabel simbolik didefinisikan dengan "&amp;=".


\>fx &= (x+1)/(x^4+1); $&fx


$$\frac{x+1}{x^4+1}$$Ekspresi simbolik dapat digunakan dalam ekspresi simbolik lainnya. 


\>$&factor(diff(fx,x))


$$\frac{-3\,x^4-4\,x^3+1}{\left(x^4+1\right)^2}$$Input langsung dari perintah Maxima juga tersedia. Mulai baris
perintah dengan "::". Sintaks Maxima disesuaikan dengan sintaks
EMT(disebut "mode kompatibilitas").


\>&factor(20!)


    
                             2432902008176640000
    

\>::: factor(10!)


    
                                   8  4  2
                                  2  3  5  7
    

\>:: factor(20!)


    
                            18  8  4  2
                           2   3  5  7  11 13 17 19
    

Jika Anda ahli dalam Maxima, Anda mungkin ingin menggunakan sintaks
asli Maxima. Anda dapat melakukannya dengan ":::". 


\>::: av:g$ av^2;


    
                                       2
                                      g
    

\>fx &= x^3\*exp(x), $fx


    
                                     3  x
                                    x  E
    

$$x^3\,e^{x}$$

Variabel seperti ini dapat digunakan dalam ekspresi simbolik lain.
Perlu dicatat, dalam perintah berikut sisi kanan &amp;= dievaluasi sebelum
penugasan ke Fx. 


\>&(fx with x=5), $%, &float(%)


    
                                         5
                                    125 E
    

$$125\,e^5$$    
                              18551.64488782208
    

\>fx(5)


    18551.6448878

Untuk evaluasi ekspresi dengan nilai variabel tertentu, Anda dapat
menggunakan operator "with". 


Baris perintah berikut juga menunjukkan bahwa Maxima dapat
mengevaluasi sebuah ekspresi secara numerik dengan float(). 


\>&(fx with x=10)-(fx with x=5), &float(%)


    
                                    10        5
                              1000 E   - 125 E
    
    
                             2.20079141499189e+7
    

\>$factor(diff(fx,x,2))


$$x\,\left(x^2+6\,x+6\right)\,e^{x}$$Untuk mendapatkan kode Latex untuk sebuah ekspresi, Anda dapat
menggunakan perintah tex. 


\>tex(fx)


    x^3\,e^{x}

Ekspresi simbolik dapat dievaluasi sama seperti ekspresi numerik. 


\>fx(0.5)


    0.206090158838

Dalam ekspresi simbolik, ini tidak berhasil, karena Maxima tidak
mendukungnya. Sebaliknya, gunakan sintaks "with" (bentuk yang lebih
baik dari perintah at(...) dari Maxima). 


\>$&fx with x=1/2


$$\frac{\sqrt{e}}{8}$$Penugasan juga bisa bersifat simbolis.


\>$&fx with x=1+t


$$\left(t+1\right)^3\,e^{t+1}$$Perintah solve menyelesaikan ekspresi simbolik untuk variabel dalam
Maxima. Hasilnya adalah vektor solusi.


\>$&solve(x^2+x=4,x)


$$\left[ x=\frac{-\sqrt{17}-1}{2} , x=\frac{\sqrt{17}-1}{2} \right] $$Bandingkan dengan perintah numerik "solve" di Euler, yang membutuhkan
nilai awal, dan opsional nilai target.


\>solve("x^2+x",1,y=4)


    1.56155281281

Nilai numerik dari solusi simbolik dapat dihitung dengan mengevaluasi
hasil simbolik. Euler akan membaca penugasan x= dan seterusnya. Jika
Anda tidak memerlukan hasil numerik untuk perhitungan lebih lanjut,
Anda juga dapat membiarkan Maxima menemukan nilai numerik.


\>sol &= solve(x^2+2\*x=4,x); $&sol, sol(), $&float(sol)


$$\left[ x=-\sqrt{5}-1 , x=\sqrt{5}-1 \right] $$    [-3.23607,  1.23607]

$$\left[ x=-3.23606797749979 , x=1.23606797749979 \right] $$Untuk mendapatkan solusi simbolik tertentu, seseorang dapat
menggunakan "with" dan indeks. 


\>$&solve(x^2+x=1,x), x2 &= x with %[2]; $&x2


$$\frac{\sqrt{5}-1}{2}$$![images/TugasAplikom3Kridhosari25030630108-029.png](images/TugasAplikom3Kridhosari25030630108-029.png)

Untuk menyelesaikan sistem persamaan, gunakan vektor persamaan.
Hasilnya adalah vektor solusi.


\>sol &= solve([x+y=3,x^2+y^2=5],[x,y]); $&sol, $&x\*y with sol[1]


$$2$$![images/TugasAplikom3Kridhosari25030630108-031.png](images/TugasAplikom3Kridhosari25030630108-031.png)

Ekspresi simbolik dapat memiliki bendera, yang menunjukkan perlakuan
khusus dalam Maxima. Beberapa bendera juga dapat digunakan sebagai
perintah, yang lain tidak. Bendera ditambahkan dengan "|" (bentuk yang
lebih baik dari "ev(...,bendera)") 


\>$& diff((x^3-1)/(x+1),x) //turunan bentuk pecahan


$$\frac{3\,x^2}{x+1}-\frac{x^3-1}{\left(x+1\right)^2}$$\>$& diff((x^3-1)/(x+1),x) | ratsimp //menyederhanakan pecahan


$$\frac{2\,x^3+3\,x^2+1}{x^2+2\,x+1}$$\>$&factor(%)


$$\frac{2\,x^3+3\,x^2+1}{\left(x+1\right)^2}$$# Functions

Dalam EMT, fungsi adalah program yang didefinisikan dengan perintah
"fungsi". Fungsi ini bisa berupa fungsi satu baris atau multi-baris. 


Fungsi satu baris dapat bersifat numerik atau simbolik. Fungsi satu
baris numerik didefinisikan dengan ":=". 


\>function f(x) := x\*sqrt(x^2+1)


Sebagai gambaran umum, kita menunjukkan semua definisi yang mungkin
untuk fungsi satu baris. Sebuah fungsi dapat dievaluasi seperti fungsi
Euler bawaan lainnya.


\>f(2)


    4.472135955

Fungsi ini juga akan bekerja untuk vektor, mengikuti bahasa matriks
Euler, karena ekspresi yang digunakan dalam fungsi tersebut
divektorisasi. 


\>f(0:0.1:1)


    [0,  0.100499,  0.203961,  0.313209,  0.430813,  0.559017,  0.699714,
    0.854459,  1.0245,  1.21083,  1.41421]

Fungsi dapat dipetakan. Alih-alih ekspresi, kita hanya perlu
memberikan nama fungsi. 


Berbeda dengan ekspresi simbolik atau numerik, nama fungsi harus
disediakan dalam sebuah string.


\>solve("f",1,y=1)


    0.786151377757

Secara default, jika Anda perlu menimpa fungsi bawaan, Anda harus
menambahkan kata kunci "overwrite". Menimpa fungsi bawaan berbahaya
dan dapat menimbulkan masalah bagi fungsi lain yang bergantung pada
fungsi tersebut. 


Anda masih dapat memanggil fungsi bawaan sebagai "_...", jika memang
fungsi di inti Euler


\>function overwrite sin (x) := \_sin(x°) // redine sine in degrees

\>sin(45)


    0.707106781187

We better remove this redefinition of sin.


\>forget sin; sin(pi/4)


    0.707106781187

## Default Parameters

Fungsi numerik dapat memiliki parameter default. 


\>function f(x,a=1) := a\*x^2


Menghilangkan parameter ini menggunakan nilai default.


\>f(4)


    16

Mengaturnya akan menimpa nilai default. 


\>f(4,5)


    80

Parameter yang ditetapkan juga menimpanya. Ini digunakan oleh banyak
fungsi Euler seperti plot2d, plot3d.


\>f(4,a=1)


    16

Jika sebuah variabel bukan parameter, maka harus global. Fungsi satu
baris dapat melihat variabel global.


\>function f(x) := a\*x^2

\>a=6; f(2)


    24

Namun, parameter yang ditetapkan menimpa nilai global. 


Jika argumen tidak ada dalam daftar parameter yang telah ditentukan,
argumen tersebut harus dinyatakan dengan ":="


\>f(2,a:=5)


    20

Fungsi simbolik didefinisikan dengan "&amp;=". Mereka didefinisikan dalam
Euler dan Maxima, dan bekerja di kedua dunia. Ekspresi penentu
dijalankan melalui Maxima sebelum definisi.


\>function g(x) &= x^3-x\*exp(-x); $&g(x)


$$x^3-x\,e^ {- x }$$Fungsi simbolik dapat digunakan dalam ekspresi simbolik.


\>$&diff(g(x),x), $&% with x=4/3


$$\frac{e^ {- \frac{4}{3} }}{3}+\frac{16}{3}$$![images/TugasAplikom3Kridhosari25030630108-037.png](images/TugasAplikom3Kridhosari25030630108-037.png)

Mereka juga dapat digunakan dalam ekspresi numerik. Tentu saja, ini
hanya akan berhasil jika EMT dapat menginterpretasikan semua yang ada
di dalam fungsi. 


\>g(5+g(1))


    178.635099908

Simbol ini dapat digunakan untuk mendefinisikan fungsi atau ekspresi
simbolik lainnya. 


\>function G(x) &= factor(integrate(g(x),x)); $&G(c) // integrate: mengintegralkan


$$\frac{e^ {- c }\,\left(c^4\,e^{c}+4\,c+4\right)}{4}$$\>solve(&g(x),0.5)


    0.703467422498

Hal berikut juga berlaku, karena Euler menggunakan ekspresi simbolik
dalam fungsi g, jika tidak menemukan variabel simbolik g, dan jika ada
fungsi simbolik g. 


\>solve(&g,0.5)


    0.703467422498

\>function P(x,n) &= (2\*x-1)^n; $&P(x,n)


$$\left(2\,x-1\right)^{n}$$\>function Q(x,n) &= (x+2)^n; $&Q(x,n)


$$\left(x+2\right)^{n}$$\>$&P(x,4), $&expand(%)


$$16\,x^4-32\,x^3+24\,x^2-8\,x+1$$![images/TugasAplikom3Kridhosari25030630108-042.png](images/TugasAplikom3Kridhosari25030630108-042.png)

\>P(3,4)


    625

\>$&P(x,4)+ Q(x,3), $&expand(%)


$$16\,x^4-31\,x^3+30\,x^2+4\,x+9$$![images/TugasAplikom3Kridhosari25030630108-044.png](images/TugasAplikom3Kridhosari25030630108-044.png)

\>$&P(x,4)-Q(x,3), $&expand(%), $&factor(%)


$$16\,x^4-33\,x^3+18\,x^2-20\,x-7$$![images/TugasAplikom3Kridhosari25030630108-046.png](images/TugasAplikom3Kridhosari25030630108-046.png)

![images/TugasAplikom3Kridhosari25030630108-047.png](images/TugasAplikom3Kridhosari25030630108-047.png)

\>$&P(x,4)\*Q(x,3), $&expand(%), $&factor(%)


$$\left(x+2\right)^3\,\left(2\,x-1\right)^4$$![images/TugasAplikom3Kridhosari25030630108-049.png](images/TugasAplikom3Kridhosari25030630108-049.png)

![images/TugasAplikom3Kridhosari25030630108-050.png](images/TugasAplikom3Kridhosari25030630108-050.png)

\>$&P(x,4)/Q(x,1), $&expand(%), $&factor(%)


$$\frac{\left(2\,x-1\right)^4}{x+2}$$![images/TugasAplikom3Kridhosari25030630108-052.png](images/TugasAplikom3Kridhosari25030630108-052.png)

![images/TugasAplikom3Kridhosari25030630108-053.png](images/TugasAplikom3Kridhosari25030630108-053.png)

\>function f(x) &= x^3-x; $&f(x)


$$x^3-x$$Dengan &amp;= fungsi ini bersifat simbolik, dan dapat digunakan dalam
ekspresi simbolik lainnya. 


\>$&integrate(f(x),x)


$$\frac{x^4}{4}-\frac{x^2}{2}$$Dengan &amp;= fungsi ini bersifat simbolik, dan dapat digunakan dalam
ekspresi simbolik lainnya.


$$f(x) = \int_1^x t^t \, dt,$$yang tidak dapat dievaluasi secara simbolis.




Jika kita mendefinisikan ulang fungsi dengan kata kunci "map" maka
dapat digunakan untuk vektor x. Secara internal, fungsi dipanggil
untuk semua nilai x sekali, dan hasilnya disimpan dalam vektor.


\>function map f(x) := integrate("x^x",1,x)

\>f(0:0.5:2)


    [-0.783431,  -0.410816,  0,  0.676863,  2.05045]

Fungsi dapat memiliki nilai default untuk parameter. 


\>function mylog (x,base=10) := ln(x)/ln(base);


Sekarang fungsi ini dapat dipanggil dengan atau tanpa parameter
"base". 


\>mylog(100), mylog(2^6.7,2)


    2
    6.7

Selain itu, memungkinkan untuk menggunakan parameter yang telah
ditetapkan. 


\>mylog(E^2,base=E)


    2

Seringkali, kita ingin menggunakan fungsi untuk vektor di satu tempat,
dan untuk elemen individual di tempat lain. Hal ini memungkinkan
dengan parameter vektor.


\>function f([a,b]) &= a^2+b^2-a\*b+b; $&f(a,b), $&f(x,y)


$$y^2-x\,y+y+x^2$$![images/TugasAplikom3Kridhosari25030630108-058.png](images/TugasAplikom3Kridhosari25030630108-058.png)

Fungsi simbolik seperti ini dapat digunakan untuk variabel simbolik. 


Namun fungsi ini juga dapat digunakan untuk vektor numerik. 


\>v=[3,4]; f(v)


    17

Ada juga fungsi simbolik murni, yang tidak dapat digunakan secara
numerik. 


\>function lapl(expr,x,y) &&= diff(expr,x,2)+diff(expr,y,2)//turunan parsial kedua


    
                     diff(expr, y, 2) + diff(expr, x, 2)
    

\>$&realpart((x+I\*y)^4), $&lapl(%,x,y)


$$0$$![images/TugasAplikom3Kridhosari25030630108-060.png](images/TugasAplikom3Kridhosari25030630108-060.png)

Namun tentu saja, mereka dapat digunakan dalam ekspresi simbolik atau
dalam definisi fungsi simbolik.


\>function f(x,y) &= factor(lapl((x+y^2)^5,x,y)); $&f(x,y)


$$10\,\left(y^2+x\right)^3\,\left(9\,y^2+x+2\right)$$ntuk merangkum 


- &amp;= mendefinisikan fungsi simbolik, 


- := mendefinisikan fungsi numerik, 


- &amp;&amp;= mendefinisikan fungsi simbolik murni.


# Solving Expressions

Ekspresi dapat diselesaikan secara numerik dan simbolik. 


Untuk menyelesaikan ekspresi sederhana dari satu variabel, kita dapat
menggunakan fungsi solve(). Fungsi ini membutuhkan nilai awal untuk
memulai pencarian. Secara internal, solve() menggunakan metode secant.


\>solve("x^2-2",1)


    1.41421356237

Ini juga berlaku untuk ekspresi simbolik. Ambil fungsi berikut. 


\>$&solve(x^2=2,x)


$$\left[ x=-\sqrt{2} , x=\sqrt{2} \right] $$\>$&solve(x^2-2,x)


$$\left[ x=-\sqrt{2} , x=\sqrt{2} \right] $$\>$&solve(a\*x^2+b\*x+c=0,x)


$$\left[ x=\frac{-\sqrt{b^2-4\,a\,c}-b}{2\,a} , x=\frac{\sqrt{b^2-4\,  a\,c}-b}{2\,a} \right] $$\>$&solve([a\*x+b\*y=c,d\*x+e\*y=f],[x,y])


$$\left[ \left[ x=-\frac{c\,e}{b\,\left(d-5\right)-a\,e} , y=\frac{c  \,\left(d-5\right)}{b\,\left(d-5\right)-a\,e} \right]  \right] $$\>px &= 4\*x^8+x^7-x^4-x; $&px


$$4\,x^8+x^7-x^4-x$$Sekarang kita cari titik di mana polinomialnya adalah 2. Di solve(),
nilai target default y=0 dapat diubah dengan variabel yang ditetapkan.
Kita menggunakan y=2 dan memeriksa dengan mengevaluasi polinomial pada
hasil sebelumnya. 


\>solve(px,1,y=2), px(%)


    0.966715594851
    2

Menyelesaikan ekspresi simbolik dalam bentuk simbolik mengembalikan
daftar solusi. Kita menggunakan solver simbolik solve() yang
disediakan oleh Maxima.


\>sol &= solve(x^2-x-1,x); $&sol


$$\left[ x=\frac{1-\sqrt{5}}{2} , x=\frac{\sqrt{5}+1}{2} \right] $$

Cara termudah untuk mendapatkan nilai numerik adalah dengan
mengevaluasi solusi secara numerik seperti sebuah ekspresi. 


\>longest sol()


        -0.6180339887498949       1.618033988749895 

Untuk menggunakan solusi secara simbolik dalam ekspresi lain, cara
termudah adalah "with". 


\>$&x^2 with sol[1], $&expand(x^2-x-1 with sol[2])


$$0$$![images/TugasAplikom3Kridhosari25030630108-069.png](images/TugasAplikom3Kridhosari25030630108-069.png)

Menyelesaikan sistem persamaan secara simbolik dapat dilakukan dengan
vektor persamaan dan solver simbolik solve(). Jawabannya adalah daftar
daftar persamaan.


\>$&solve([x+y=2,x^3+2\*y+x=4],[x,y])


$$\left[ \left[ x=-1 , y=3 \right]  , \left[ x=1 , y=1 \right]  ,   \left[ x=0 , y=2 \right]  \right] $$Fungsi f() dapat melihat variabel global. Namun seringkali kita ingin
menggunakan parameter lokal.


$$a^x-x^a = 0.1$$dengan a=3.


\>function f(x,a) := x^a-a^x;


Salah satu cara untuk meneruskan parameter tambahan ke f() adalah
dengan menggunakan daftar dengan nama fungsi dan parameter (cara
lainnya adalah parameter titik koma). 


\>solve({{"f",3}},2,y=0.1)


    2.54116291558

Ini juga berlaku untuk ekspresi. Namun, elemen daftar bernama harus
digunakan. (Lebih lanjut tentang daftar dalam tutorial tentang sintaks
EMT). 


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


$$\left[ 1<x \right] \lor \left[ x<-1 \right] $$\>$&fourier\_elim([x^2 - 1<0],[x]) // x^2-1 < 0


$$\left[ -1<x , x<1 \right] $$\>$&fourier\_elim([x^2 - 1 # 0],[x]) // x^-1 <\> 0


$$\left[ -1<x , x<1 \right] \lor \left[ 1<x \right] \lor \left[ x<-1   \right] $$\>$&fourier\_elim([x # 6],[x])


$$\left[ x<6 \right] \lor \left[ 6<x \right] $$\>$&fourier\_elim([x < 1, x \> 1],[x]) // tidak memiliki penyelesaian


$${\it emptyset}$$\>$&fourier\_elim([minf < x, x < inf],[x]) // solusinya R


$${\it universalset}$$\>$&fourier\_elim([x^3 - 1 \> 0],[x])


$$\left[ 1<x , x^2+x+1>0 \right] \lor \left[ x<1 , -x^2-x-1>0   \right] $$\>$&fourier\_elim([cos(x) < 1/2],[x]) // ??? gagal


$$\left[ 1-2\,\cos x>0 \right] $$\>$&fourier\_elim([y-x < 5, x - y < 7, 10 < y],[x,y]) // sistem pertidaksamaan


$$\left[ y-5<x , x<y+7 , 10<y \right] $$\>$&fourier\_elim([y-x < 5, x - y < 7, 10 < y],[y,x])


$$\left[ {\it max}\left(10 , x-7\right)<y , y<x+5 , 5<x \right] $$\>$&fourier\_elim((x + y < 5) and (x - y \>8),[x,y])


$$\left[ y+8<x , x<5-y , y<-\frac{3}{2} \right] $$\>$&fourier\_elim(((x + y < 5) and x < 1) or  (x - y \>8),[x,y])


$$\left[ y+8<x \right] \lor \left[ x<{\it min}\left(1 , 5-y\right)   \right] $$\>&fourier\_elim([max(x,y) \> 6, x # 8, abs(y-1) \> 12],[x,y])


    
            [6 &lt; x, x &lt; 8, y &lt; - 11] or [8 &lt; x, y &lt; - 11]
     or [x &lt; 8, 13 &lt; y] or [x = y, 13 &lt; y] or [8 &lt; x, x &lt; y, 13 &lt; y]
     or [y &lt; x, 13 &lt; y]
    

\>$&fourier\_elim([(x+6)/(x-9) <= 6],[x])


$$\left[ x=12 \right] \lor \left[ 12<x \right] \lor \left[ x<9   \right] $$# The Matrix Language

Dokumentasi inti EMT memuat diskusi mendalam tentang bahasa matriks
Euler. 


Vektor dan matriks dimasukkan dengan tanda kurung siku, elemen
dipisahkan oleh koma, baris dipisahkan dengan titik koma. 


\>A=[1,2;3,4]


                1             2 
                3             4 

Produk matriks dilambangkan dengan titik. 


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

Inti dari bahasa matriks adalah bahwa semua fungsi dan operator
bekerja elemen demi elemen. 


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

Ini bukan hasil kali matriks, melainkan elemen perkalian demi elemen.
Hal yang sama berlaku untuk vektor.


\>b^2 // perpangkatan elemen-elemen matriks/vektor


                9 
               16 

Jika salah satu operan adalah vektor atau skalar, maka operan tersebut
diperluas secara alami.


\>2\*A


                2             4 
                6             8 

Misalnya, jika operan adalah vektor kolom, elemen-elemennya diterapkan
pada semua baris A.


\>[1,2]\*A


                1             4 
                3             8 

Jika merupakan vektor baris, maka diterapkan pada semua kolom A.


\>A\*[2,3]


                2             6 
                6            12 

Seseorang dapat membayangkan perkalian ini seolah-olah vektor baris v
telah diduplikasi untuk membentuk matriks dengan ukuran yang sama
dengan A. 


\>dup([1,2],2) // dup: menduplikasi/menggandakan vektor [1,2] sebanyak 2 kali (baris)


                1             2 
                1             2 

\>A\*dup([1,2],2) 


                1             4 
                3             8 

Ini juga berlaku untuk dua vektor di mana satu adalah vektor baris dan
yang lain adalah vektor kolom. Kita menghitung i*j untuk i,j dari 1 ke
5. Triknya adalah mengalikan 1:5 dengan transposenya. Bahasa matriks
Euler secara otomatis menghasilkan tabel nilai.


\>(1:5)\*(1:5)' // hasilkali elemen-elemen vektor baris dan vektor kolom


                1             2             3             4             5 
                2             4             6             8            10 
                3             6             9            12            15 
                4             8            12            16            20 
                5            10            15            20            25 

Sekali lagi, ingat bahwa ini bukan produk matriks! 


\>(1:5).(1:5)' // hasilkali vektor baris dan vektor kolom


    55

\>sum((1:5)\*(1:5)) // sama hasilnya


    55

Bahkan operator seperti &lt; atau == bekerja dengan cara yang sama.


\>(1:10)<6 // menguji elemen-elemen yang kurang dari 6


    [1,  1,  1,  1,  1,  0,  0,  0,  0,  0]

Misalnya, kita dapat menghitung jumlah elemen yang memenuhi suatu
kondisi dengan fungsi sum().


\>sum((1:10)<6) // banyak elemen yang kurang dari 6


    5

Euler memiliki operator perbandingan, seperti "==", yang memeriksa
kesetaraan. 


Kita mendapatkan vektor 0 dan 1, di mana 1 berarti benar. 


\>t=(1:10)^2; t==25 //menguji elemen2 t yang sama dengan 25 (hanya ada 1)


    [0,  0,  0,  0,  1,  0,  0,  0,  0,  0]

Dari vektor seperti itu, "non-nol" memilih elemen non-nol. Dalam kasus
ini, kita mendapatkan indeks semua elemen yang lebih besar dari 50. 


\>nonzeros(t\>50) //indeks elemen2 t yang lebih besar daripada 50


    [8,  9,  10]

Tentu saja, kita dapat menggunakan vektor indeks ini untuk mendapatkan
nilai yang sesuai dalam t.


\>t[nonzeros(t\>50)] //elemen2 t yang lebih besar daripada 50


    [64,  81,  100]

Sebagai contoh, mari kita temukan semua kuadrat dari angka 1 hingga
1000, yaitu 5 modulo 11 dan 3 modulo 13. 


\>t=1:1000; nonzeros(mod(t^2,11)==5 && mod(t^2,13)==3)


    [4,  48,  95,  139,  147,  191,  238,  282,  290,  334,  381,  425,
    433,  477,  524,  568,  576,  620,  667,  711,  719,  763,  810,  854,
    862,  906,  953,  997]

EMT tidak sepenuhnya efektif untuk perhitungan bilangan bulat. EMT
menggunakan floating point presisi ganda secara internal. Namun,
seringkali sangat berguna. 


Kita bisa memeriksa primalitas. Mari kita cari tahu, berapa banyak
kotak ditambah 1 yang merupakan bilangan prima. 


\>t=1:1000; length(nonzeros(isprime(t^2+1)))


    112

Fungsi nonzeros() hanya bekerja untuk vektor. Untuk matriks, terdapat
mnonzeros().


\>seed(2); A=random(3,4)


         0.765761      0.401188      0.406347      0.267829 
          0.13673      0.390567      0.495975      0.952814 
         0.548138      0.006085      0.444255      0.539246 



Ia mengembalikan indeks elemen, yang bukan nol. 


\>k=mnonzeros(A<0.4) //indeks elemen2 A yang kurang dari 0,4


                1             4 
                2             1 
                2             2 
                3             2 

Indeks-indeks ini dapat digunakan untuk mengatur elemen ke nilai
tertentu. 


\>mset(A,k,0) //mengganti elemen2 suatu matriks pada indeks tertentu


         0.765761      0.401188      0.406347             0 
                0             0      0.495975      0.952814 
         0.548138             0      0.444255      0.539246 

Fungsi mset() juga dapat mengatur elemen pada indeks ke entri matriks
lain.


\>mset(A,k,-random(size(A)))


         0.765761      0.401188      0.406347     -0.126917 
        -0.122404     -0.691673      0.495975      0.952814 
         0.548138     -0.483902      0.444255      0.539246 

Dan memang mungkin untuk mendapatkan unsur-unsur tersebut dalam sebuah
vektor. 


\>mget(A,k)


    [0.267829,  0.13673,  0.390567,  0.006085]

Fungsi berguna lainnya adalah extrema, yang mengembalikan nilai
minimal dan maksimal di setiap baris matriks beserta posisinya. 


\>ex=extrema(A)


         0.267829             4      0.765761             1 
          0.13673             1      0.952814             4 
         0.006085             2      0.548138             1 

  Ini, tentu saja, sama dengan fungsi max().  

\>ex[,3]'


    [0.765761,  0.952814,  0.548138]

Kita dapat menggunakan ini untuk mengekstrak nilai maksimal di setiap
baris.


\>max(A)'


    [0.765761,  0.952814,  0.548138]

Namun dengan mget(), kita dapat mengekstrak indeks dan menggunakan
informasi ini untuk mengekstrak elemen pada posisi yang sama dari
matriks lain.


\>j=(1:rows(A))'|ex[,4], mget(-A,j)


                1             1 
                2             4 
                3             1 
    [-0.765761,  -0.952814,  -0.548138]

# Other Matrix Functions (Building Matrix)

Untuk membangun matriks, kita dapat menumpuk satu matriks di atas
matriks lain. Jika keduanya tidak memiliki jumlah kolom yang sama,
yang lebih pendek akan terisi dengan 0.


\>v=1:3; v\_v


                1             2             3 
                1             2             3 

Demikian pula, kita dapat melampirkan matriks ke matriks lain secara
berdampingan, jika keduanya memiliki jumlah baris yang sama. 


\>A=random(3,4); A|v'


         0.032444     0.0534171      0.595713      0.564454             1 
          0.83916      0.175552      0.396988       0.83514             2 
        0.0257573      0.658585      0.629832      0.770895             3 

Jika jumlah baris tidak sama, matriks yang lebih pendek akan diisi
dengan 0. 


Ada pengecualian terhadap aturan ini. Sebuah bilangan real yang
ditempelkan pada matriks akan digunakan sebagai kolom yang diisi
dengan angka real tersebut. 


\>A|1


         0.032444     0.0534171      0.595713      0.564454             1 
          0.83916      0.175552      0.396988       0.83514             1 
        0.0257573      0.658585      0.629832      0.770895             1 

Dimungkinkan untuk membuat matriks vektor baris dan kolom.


\>[v;v]


                1             2             3 
                1             2             3 

\>[v',v']


                1             1 
                2             2 
                3             3 

Tujuan utamanya adalah untuk menginterpretasikan vektor ekspresi untuk
vektor kolom.


\>"[x,x^2]"(v')


                1             1 
                2             4 
                3             9 

Untuk mendapatkan ukuran A, kita dapat menggunakan fungsi-fungsi
berikut.


\>C=zeros(2,4); rows(C), cols(C), size(C), length(C)


    2
    4
    [2,  4]
    4

Untuk vektor, ada panjang().


\>length(2:10)


    9

Ada banyak fungsi lain yang menghasilkan matriks. 


\>ones(2,2)


                1             1 
                1             1 

Ini juga dapat digunakan dengan satu parameter. Untuk mendapatkan
vektor dengan angka lain dari 1, gunakan yang berikut.


\>ones(5)\*6


    [6,  6,  6,  6,  6]

Selain itu, matriks bilangan acak dapat dihasilkan dengan distribusi
acak (uniform) atau normal (distribusi Gauß). 


\>random(2,2)


          0.66566      0.831835 
            0.977      0.544258 

Di sini ada fungsi berguna lainnya, yang merestrukturisasi
elemen-elemen matriks menjadi matriks lain.


\>redim(1:9,3,3) // menyusun elemen2 1, 2, 3, ..., 9 ke bentuk matriks 3x3


                1             2             3 
                4             5             6 
                7             8             9 



Dengan fungsi berikut, kita dapat menggunakan fungsi ini dan fungsi
dup untuk menulis fungsi rep(), yang mengulang vektor n kali. 


\>function rep(v,n) := redim(dup(v,n),1,n\*cols(v))


Mari kita uji. 


\>rep(1:3,5)


    [1,  2,  3,  1,  2,  3,  1,  2,  3,  1,  2,  3,  1,  2,  3]

Fungsi multdup() menduplikasi elemen dari sebuah vektor


\>multdup(1:3,5), multdup(1:3,[2,3,2])


    [1,  1,  1,  1,  1,  2,  2,  2,  2,  2,  3,  3,  3,  3,  3]
    [1,  1,  2,  2,  2,  3,  3]

Fungsi flipx() dan flipy() membalikkan urutan baris atau kolom dalam
matriks. Artinya, fungsi flipx() membalik secara horizontal. 


\>flipx(1:5) //membalik elemen2 vektor baris


    [5,  4,  3,  2,  1]

Untuk rotasi, Euler memiliki rotleft() dan rotright().


\>rotleft(1:5) // memutar elemen2 vektor baris


    [2,  3,  4,  5,  1]

Fungsi khusus adalah drop(v,i), yang menghilangkan elemen dengan
indeks dalam i dari vektor v. 


\>drop(10:20,3)


    [10,  11,  13,  14,  15,  16,  17,  18,  19,  20]

Perlu dicatat bahwa vektor i dalam drop(v,i) merujuk pada indeks
elemen dalam v, bukan nilai elemen. Jika Anda ingin menghapus elemen,
Anda perlu menemukan elemen-elemen terlebih dahulu. Indeks fungsi
(v,x) dapat digunakan untuk menemukan elemen x dalam vektor v yang
diurutkan. 


\>v=primes(50), i=indexof(v,10:20), drop(v,i)


    [2,  3,  5,  7,  11,  13,  17,  19,  23,  29,  31,  37,  41,  43,  47]
    [0,  5,  0,  6,  0,  0,  0,  7,  0,  8,  0]
    [2,  3,  5,  7,  23,  29,  31,  37,  41,  43,  47]

Seperti yang Anda lihat, tidak ada salahnya memasukkan indeks di luar
rentang (seperti 0), indeks ganda, atau indeks yang tidak diurutkan.


\>drop(1:10,shuffle([0,0,5,5,7,12,12]))


    [1,  2,  3,  4,  6,  8,  9,  10]

Ada beberapa fungsi khusus untuk menetapkan diagonal atau menghasilkan
matriks diagonal. 


Kita mulai dengan matriks identitas. 


\>A=id(5) // matriks identitas 5x5


                1             0             0             0             0 
                0             1             0             0             0 
                0             0             1             0             0 
                0             0             0             1             0 
                0             0             0             0             1 

Kemudian kita atur diagonal bawah (-1) ke 1:4. 


\>setdiag(A,-1,1:4) //mengganti diagonal di bawah diagonal utama


                1             0             0             0             0 
                1             1             0             0             0 
                0             2             1             0             0 
                0             0             3             1             0 
                0             0             0             4             1 

Perlu dicatat bahwa kita tidak mengubah matriks A. Kita mendapatkan
matriks baru sebagai hasil dari setdiag(). 


Di sini adalah fungsi yang mengembalikan matriks tri-diagonal. 


\>function tridiag (n,a,b,c) := setdiag(setdiag(b\*id(n),1,c),-1,a); ...  
\>   tridiag(5,1,2,3)


                2             3             0             0             0 
                1             2             3             0             0 
                0             1             2             3             0 
                0             0             1             2             3 
                0             0             0             1             2 

Diagonal dari sebuah matriks juga dapat diekstrak dari matriks. Untuk
mendemonstrasikan ini, kita restrukturisasi vektor 1:9 menjadi matriks
3x3.


\>A=redim(1:9,3,3)


                1             2             3 
                4             5             6 
                7             8             9 

Sekarang kita bisa mengekstrak diagonalnya. 


\>d=getdiag(A,0)


    [1,  5,  9]

Misalnya, kita dapat membagi matriks dengan diagonalnya. Bahasa
matriks memastikan bahwa vektor kolom d diterapkan pada matriks baris
demi baris.


\>fraction A/d'


            1         2         3 
          4/5         1       6/5 
          7/9       8/9         1 

# Vektorisasi

Hampir semua fungsi dalam Euler juga bekerja untuk input matriks dan
vektor, kapan pun ini masuk akal.


Misalnya, fungsi sqrt() menghitung akar kuadrat dari semua elemen
vektor atau matriks.


\>sqrt(1:3)


    [1,  1.41421,  1.73205]

Jadi Anda dapat dengan mudah membuat tabel nilai. Ini adalah salah
satu cara untuk memplot sebuah fungsi (alternatifnya menggunakan
ekspresi). 


\>x=1:0.01:5; y=log(x)/x^2; // terlalu panjang untuk ditampikan


Dengan ini dan operator titik dua a:delta:b, vektor nilai fungsi dapat
dihasilkan dengan mudah.




Dalam contoh berikut, kita menghasilkan vektor nilai t[i] dengan jarak
0,1 dari -1 hingga 1. Kemudian kita menghasilkan vektor nilai fungsi 


$$s = t^3-t$$\>t=-1:0.1:1; s=t^3-t


    [0,  0.171,  0.288,  0.357,  0.384,  0.375,  0.336,  0.273,  0.192,
    0.099,  0,  -0.099,  -0.192,  -0.273,  -0.336,  -0.375,  -0.384,
    -0.357,  -0.288,  -0.171,  0]

EMT memperluas operator untuk skalar, vektor, dan matriks dengan cara
yang jelas. 


Misalnya, vektor kolom dikali vektor baris mengembang menjadi matriks,
jika operator an diterapkan. Dalam hal berikut, v' adalah vektor
transposisi (vektor kolom). 


\>shortest (1:5)\*(1:5)'


         1      2      3      4      5 
         2      4      6      8     10 
         3      6      9     12     15 
         4      8     12     16     20 
         5     10     15     20     25 

Perlu dicatat, ini cukup berbeda dari produk matriks. Produk matriks
dilambangkan dengan titik "." dalam EMT. 


\>(1:5).(1:5)'


    55

Secara default, vektor baris dicetak dalam format yang ringkas. 


\>[1,2,3,4]


    [1,  2,  3,  4]

Untuk matriks, operator khusus . melambangkan perkalian matriks, dan
A' menunjukkan transposisi. Matriks 1x1 dapat digunakan seperti
bilangan real. 


\>v:=[1,2]; v.v', %^2


    5
    25

Untuk mentransposisi matriks, kita menggunakan apostrof. 


\>v=1:4; v'


                1 
                2 
                3 
                4 

adi kita dapat menghitung matriks A kali vektor b. 


\>A=[1,2,3,4;5,6,7,8]; A.v'


               30 
               70 

Perlu dicatat bahwa v tetap merupakan vektor baris. Jadi v'.v berbeda
dari v.v'. 


\>v'.v


                1             2             3             4 
                2             4             6             8 
                3             6             9            12 
                4             8            12            16 

v.v' menghitung norma v kuadrat untuk vektor baris v. Hasilnya adalah
vektor 1x1, yang bekerja seperti bilangan real. 


\>v.v'


    30

Ada juga norma fungsi (bersama dengan banyak fungsi lain dari Aljabar
Linear). 


\>norm(v)^2


    30

Operator dan fungsi mematuhi bahasa matriks Euler. Berikut adalah
ringkasan aturan-aturannya. 


* 
Fungsi yang diterapkan pada vektor atau matriks diterapkan pada
* setiap elemen. 

* 
Operator yang beroperasi pada dua matriks dengan ukuran yang sama
* diterapkan berpasangan pada elemen elemen matriks. 

* 
Jika kedua matriks memiliki dimensi yang berbeda, keduanya diperluas
* secara masuk akal, sehingga ukurannya sama. 


Misalnya, nilai skalar dikali vektor mengalikan nilai dengan setiap
elemen vektor. Atau matriks dikalikan vektor (dengan *, bukan .)
memperluas vektor ke ukuran matriks dengan menduplikasinya. 


Berikut adalah kasus sederhana dengan operator ^.


\>[1,2,3]^2


    [1,  4,  9]

Berikut adalah kasus yang lebih rumit. Vektor baris dikali vektor
kolom memperluas keduanya dengan menggandakan. 


\>v:=[1,2,3]; v\*v'


                1             2             3 
                2             4             6 
                3             6             9 

Perlu dicatat bahwa produk skalar menggunakan produk matriks, bukan *!


\>v.v'


    14

Ada banyak fungsi untuk matriks. Kami memberikan daftar singkat. Anda
sebaiknya melihat dokumentasi untuk informasi lebih lanjut tentang
perintah-perintah ini.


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

Operator : menghasilkan vektor baris dengan ruang yang sama, opsional
dengan ukuran langkah. 


\>1:4, 1:2:10


    [1,  2,  3,  4]
    [1,  3,  5,  7,  9]

Untuk menggabungkan matriks dan vektor terdapat operator "|" dan "_". 


\>[1,2,3]|[4,5], [1,2,3]\_1


    [1,  2,  3,  4,  5]
                1             2             3 
                1             1             1 

Elemen-elemen matriks disebut dengan "A[i,j]". 


\>A:=[1,2,3;4,5,6;7,8,9]; A[2,3]


    6



Untuk vektor baris atau kolom, v[i] adalah elemen ke-i dari vektor.
Untuk matriks, ini mengembalikan baris ke-i lengkap dari matriks. 


\>v:=[2,4,6,8]; v[3], A[3]


    6
    [7,  8,  9]

Indeks juga dapat berupa vektor baris dari indeks. : menunjukkan semua
indeks.


\>v[1:2], A[:,2]


    [2,  4]
                2 
                5 
                8 

Bentuk singkat untuk : adalah menghilangkan indeks sepenuhnya. 


\>A[,2:3]


                2             3 
                5             6 
                8             9 

Untuk tujuan vektorisasi, elemen-elemen matriks dapat diakses
seolah-olah mereka adalah vektor.


\>A{4}


    4

Sebuah matriks juga dapat diratakan, menggunakan fungsi redim(). Ini
diimplementasikan dalam fungsi flatten(). 


\>redim(A,1,prod(size(A))), flatten(A)


    [1,  2,  3,  4,  5,  6,  7,  8,  9]
    [1,  2,  3,  4,  5,  6,  7,  8,  9]

Untuk menggunakan matriks pada tabel, mari kita reset ke format
default, dan hitung tabel nilai sinus dan kosinus. Perlu dicatat bahwa
sudut secara default berada dalam radian.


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

Now we append columns to a matrix.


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
tabel dari beberapa fungsi sekaligus. 


Dalam contoh berikut, kita menghitung t[j]^i untuk i dari 1 ke n. Kita
mendapatkan matriks, di mana setiap baris adalah tabel t^i untuk satu
i. Artinya, matriks memiliki elemen-elemen tersebut 


$$a_{i,j} = t_j^i, \quad 1 \le j \le 101, \quad 1 \le i \le n$$

Fungsi yang tidak berfungsi untuk input vektor harus "divektorisasi".
Hal ini dapat dicapai dengan kata kunci "map" dalam definisi fungsi.
Kemudian fungsi tersebut akan dievaluasi untuk setiap elemen dari
parameter vektor. 


Integrasi numerik integrate() hanya bekerja untuk batas interval
skalar. Jadi kita perlu memvektorisasinya. 


\>function map f(x) := integrate("x^x",1,x)


Kata kunci "map" memvektorisasi fungsi tersebut. Fungsi ini sekarang
akan bekerja untuk vektor angka.


\>f([1:5])


    [0,  2.05045,  13.7251,  113.336,  1241.03]

# Sub-Matrices and Matrix-Elements

Untuk mengakses elemen matriks, gunakan notasi tanda kurung.


\>A=[1,2,3;4,5,6;7,8,9], A[2,2]


                1             2             3 
                4             5             6 
                7             8             9 
    5

Kita dapat mengakses satu baris lengkap dari sebuah matriks. 


\>A[2]


    [4,  5,  6]

Dalam kasus vektor baris atau kolom, ini mengembalikan elemen dari
vektor. 


\>v=1:3; v[2]


    2

Untuk memastikan, Anda mendapatkan baris pertama untuk matriks 1xn dan
mxn, tentukan semua kolom menggunakan indeks kedua kosong. 


\>A[2,]


    [4,  5,  6]

Jika indeks adalah vektor indeks, Euler akan mengembalikan baris
matriks yang sesuai. 


Di sini kita menginginkan baris pertama dan kedua dari A. 


\>A[[1,2]]


                1             2             3 
                4             5             6 

Kita bahkan dapat mengurutkan ulang A menggunakan vektor indeks.
Secara tepat, kita tidak mengubah A di sini, tetapi menghitung versi A
yang diurutkan ulang. 


\>A[[3,2,1]]


                7             8             9 
                4             5             6 
                1             2             3 

Trik indeks juga bisa digunakan untuk kolom. 


Contoh ini memilih semua baris A serta kolom kedua dan ketiga. 


\>A[1:3,2:3]


                2             3 
                5             6 
                8             9 

Untuk singkatan ":" menunjukkan semua indeks baris atau kolom. 


\>A[:,3]


                3 
                6 
                9 

Sebagai alternatif, biarkan indeks pertama kosong. 


\>A[,2:3]


                2             3 
                5             6 
                8             9 

Kita juga bisa mendapatkan baris terakhir dari A. 


\>A[-1]


    [7,  8,  9]

Sekarang mari kita ubah elemen A dengan menetapkan submatriks A pada
suatu nilai. Ini memang mengubah matriks A yang tersimpan. 


\>A[1,1]=4


                4             2             3 
                4             5             6 
                7             8             9 

Kita juga dapat menetapkan nilai pada baris A. 


\>A[1]=[-1,-1,-1]


               -1            -1            -1 
                4             5             6 
                7             8             9 

Kita bahkan bisa menetapkan ke sub-matriks jika ukurannya sesuai. 


\>A[1:2,1:2]=[5,6;7,8]


                5             6            -1 
                7             8             6 
                7             8             9 

Selain itu, beberapa jalan pintas diperbolehkan.


\>A[1:2,1:2]=0


                0             0            -1 
                0             0             6 
                7             8             9 

Peringatan: Indeks di luar batas mengembalikan matriks kosong, atau
pesan kesalahan, tergantung pada pengaturan sistem. Default-nya adalah
pesan kesalahan. Namun, ingatlah bahwa indeks negatif dapat digunakan
untuk mengakses elemen matriks yang menghitung dari akhir.


\>A[4]


    Row index 4 out of bounds!
    Error in:
    A[4] ...
        ^

# Sorting and Shuffling

Fungsi sort() mengurutkan vektor baris. 


\>sort([5,6,4,8,1,9])


    [1,  4,  5,  6,  8,  9]

Seringkali perlu diketahui indeks vektor yang diurutkan pada vektor
asli. Ini dapat digunakan untuk mengatur ulang vektor lain dengan cara
yang sama. 


Mari kita kocok vektor. 


\>v=shuffle(1:10)


    [4,  5,  10,  6,  8,  9,  1,  7,  2,  3]

Indeks tersebut memuat urutan yang benar dari v.


\>{vs,ind}=sort(v); v[ind]


    [1,  2,  3,  4,  5,  6,  7,  8,  9,  10]

Ini juga berlaku untuk vektor string.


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

Seperti yang Anda lihat, posisi entri ganda agak acak.


\>ind


    [4,  1,  5,  2,  6,  3]

Fungsi unik mengembalikan daftar elemen unik dari vektor yang telah
diurutkan.


\>intrandom(1,10,10), unique(%)


    [4,  4,  9,  2,  6,  5,  10,  6,  5,  1]
    [1,  2,  4,  5,  6,  9,  10]

Ini juga berlaku untuk vektor string. 


\>unique(s)


    a
    aa
    d
    e

# Linear Algebra

EMT memiliki banyak fungsi untuk menyelesaikan sistem linear, sistem
jarang, atau masalah regresi. 


Untuk sistem linear Ax=b, Anda dapat menggunakan algoritma Gauss,
matriks invers, atau linear fit. Operator A\b menggunakan versi
algoritma Gauss. 


\>A=[1,2;3,4]; b=[5;6]; A\\b


               -4 
              4.5 

Sebagai contoh lain, kita menghasilkan matriks 200x200 dan jumlah
barisnya. Kemudian kita menyelesaikan Ax=b menggunakan matriks invers.
Kita mengukur kesalahan sebagai deviasi maksimal dari semua elemen
dari 1, yang tentu saja merupakan solusi yang benar. 


\>A=normal(200,200); b=sum(A); longest totalmax(abs(inv(A).b-1))


      8.790745908981989e-13 

Jika sistem tidak memiliki solusi, kecocokan linear meminimalkan norma
kesalahan Ax-b


\>A=[1,2,3;4,5,6;7,8,9]


                1             2             3 
                4             5             6 
                7             8             9 

Penentu matriks ini adalah 0. 


\>det(A)


    0

# Matriks Simbolik 

Maxima memiliki matriks simbolik. Tentu saja, Maxima dapat digunakan
untuk masalah aljabar linear sederhana seperti itu. Kita dapat
mendefinisikan matriks untuk Euler dan Maxima dengan &amp;:=, lalu 


menggunakannya dalam ekspresi simbolik. Bentuk [...] yang biasa untuk
mendefinisikan matriks dapat digunakan dalam Euler untuk
mendefinisikan matriks simbolik.


\>A &= [a,1,1;1,a,1;1,1,a]; $A


$$\begin{pmatrix}a & 1 & 1 \\ 1 & a & 1 \\ 1 & 1 & a \\ \end{pmatrix}$$\>$&det(A), $&factor(%)


$$a\,\left(a^2-1\right)-2\,a+2$$$$\left(a-1\right)^2\,\left(a+2\right)$$\>$&invert(A) with a=0


$$\begin{pmatrix}-\frac{1}{2} & \frac{1}{2} & \frac{1}{2} \\ \frac{1
 }{2} & -\frac{1}{2} & \frac{1}{2} \\ \frac{1}{2} & \frac{1}{2} & -
 \frac{1}{2} \\ \end{pmatrix}$$\>A &= [1,a;b,2]; $A


$$\begin{pmatrix}1 & a \\ b & 2 \\ \end{pmatrix}$$Seperti semua variabel simbolik, matriks ini dapat digunakan dalam
ekspresi simbolik lainnya. 


\>$&det(A-x\*ident(2)), $&solve(%,x)


$$\left(1-x\right)\,\left(2-x\right)-a\,b$$$$\left[ x=\frac{3-\sqrt{4\,a\,b+1}}{2} , x=\frac{\sqrt{4\,a\,b+1}+3
 }{2} \right] $$Nilai eigen juga dapat dihitung secara otomatis. Hasilnya adalah
vektor dengan dua vektor nilai eigen dan multiplikaitas. 


\>$&eigenvalues([a,1;1,a])


$$\left[ \left[ a-1 , a+1 \right]  , \left[ 1 , 1 \right]  \right] $$Untuk mengekstrak vektor eigen tertentu diperlukan pengindeksan yang
cermat.


\>$&eigenvectors([a,1;1,a]), &%[2][1][1]


$$\left[ \left[ \left[ a-1 , a+1 \right]  , \left[ 1 , 1 \right] 
  \right]  , \left[ \left[ \left[ 1 , -1 \right]  \right]  , \left[ 
 \left[ 1 , 1 \right]  \right]  \right]  \right] $$    
                                   [1, - 1]
    

Matriks simbolik dapat dievaluasi dalam Euler secara numerik seperti
ekspresi simbolik lainnya. 


\>A(a=4,b=5)


                1             4 
                5             2 

Dalam ekspresi simbolik, gunakan with


\>$&A with [a=4,b=5]


$$\begin{pmatrix}1 & 4 \\ 5 & 2 \\ \end{pmatrix}$$Akses ke baris matriks simbolik bekerja sama seperti matriks numerik. 


\>$&A[1]


$$\left[ 1 , a \right] $$Sebuah ekspresi simbolik dapat berisi penugasan. Dan itu mengubah
matriks A. 


\>&A[1,1]:=t+1; $&A


$$\begin{pmatrix}t+1 & a \\ b & 2 \\ \end{pmatrix}$$Ada fungsi simbolik di Maxima untuk membuat vektor dan matriks. Untuk
ini, lihat dokumentasi Maxima atau tutorial tentang Maxima di EMT. 


\>v &= makelist(1/(i+j),i,1,3); $v


$$\left[ \frac{1}{j+1} , \frac{1}{j+2} , \frac{1}{j+3} \right] $$\>B &:= [1,2;3,4]; $B, $&invert(B)


$$\begin{pmatrix}1 & 2 \\ 3 & 4 \\ \end{pmatrix}$$$$\begin{pmatrix}-2 & 1 \\ \frac{3}{2} & -\frac{1}{2} \\ 
 \end{pmatrix}$$Hasilnya dapat dievaluasi secara numerik di Euler. Untuk informasi
lebih lanjut tentang Maxima, lihat pengantar Maxima. 


\>$&invert(B)()


               -2             1 
              1.5          -0.5 

Euler juga memiliki fungsi kuat xinv(), yang memberikan usaha lebih
besar dan menghasilkan hasil yang lebih akurat. 


Perlu dicatat, dengan &amp;:= matriks B telah didefinisikan sebagai
simbolik dalam ekspresi simbolik dan numerik dalam ekspresi numerik.
Jadi kita dapat menggunakannya di sini. 


\>longest B.xinv(B)


                          1                       0 
                          0                       1 

Misalnya, nilai eigen dari A dapat dihitung secara numerik. 


\>A=[1,2,3;4,5,6;7,8,9]; real(eigenvalues(A))


    [16.1168,  -1.11684,  0]

Atau secara simbolis. Lihat tutorial tentang Maxima untuk detail
tentang ini.


\>$&eigenvalues(@A)


$$\left[ \left[ \frac{15-3\,\sqrt{33}}{2} , \frac{3\,\sqrt{33}+15}{2}
  , 0 \right]  , \left[ 1 , 1 , 1 \right]  \right] $$# Numerical Values in symbolic Expressions

Ekspresi simbolik hanyalah string yang berisi ekspresi. Jika kita
ingin mendefinisikan nilai baik untuk ekspresi simbolik maupun
ekspresi numerik, kita harus menggunakan "&amp;:=".


\>A &:= [1,pi;4,5]


                1       3.14159 
                4             5 

Masih ada perbedaan antara bentuk numerik dan bentuk simbolik. Saat
mentransfer matriks ke bentuk simbolik, pendekatan fraksional untuk
bilangan real akan digunakan.


\>$&A


$$\begin{pmatrix}1 & \frac{1146408}{364913} \\ 4 & 5 \\ \end{pmatrix}$$Untuk menghindari hal ini, ada fungsi "mxmset(variabel)". 


\>mxmset(A); $&A


$$\begin{pmatrix}1 & 3.141592653589793 \\ 4 & 5 \\ \end{pmatrix}$$Maxima juga dapat menghitung dengan angka floating point, bahkan
dengan angka mengambang besar dengan 32 digit. Namun, evaluasinya jauh
lebih lambat.


\>$&bfloat(sqrt(2)), $&float(sqrt(2))


$$1.4142135623730950488016887242097_B \times 10^{0}$$$$1.414213562373095$$Presisi angka besar floating point dapat diubah. 


\>&fpprec:=100; &bfloat(pi)


    
            3.14159265358979323846264338327950288419716939937510582097494\
    4592307816406286208998628034825342117068b0
    

Variabel numerik dapat digunakan dalam ekspresi simbolik apa pun
dengan menggunakan "@var". 


Perlu dicatat bahwa ini hanya diperlukan jika variabel tersebut telah
didefinisikan dengan ":=" atau "=" sebagai variabel numerik. 


\>B:=[1,pi;3,4]; $&det(@B)


$$-5.424777960769379$$# Demo - Interest Rates

Di bawah ini, kami menggunakan Euler Math Toolbox  untuk perhitungan
suku bunga. Kami melakukannya secara numerik dan simbolis untuk
menunjukkan bagaimana Euler dapat digunakan untuk memecahkan masalah
nyata. 


Misalkan Anda memiliki modal awal sebesar 5000 (misalnya dalam dolar).


\>K=5000


    5000

Sekarang kita asumsikan suku bunga 3% per tahun. Mari kita tambahkan
satu suku bunga sederhana dan hitung hasilnya. 


\>K\*1.03


    5150

Euler juga akan memahami sintaks berikut.


\>K+K\*3%


    5150

Tapi lebih mudah menggunakan faktor tersebut 


\>q=1+3%, K\*q


    1.03
    5150

Selama 10 tahun, kita cukup mengalikan faktor-faktor tersebut dan
mendapatkan nilai akhir dengan suku bunga majemuk. 


\>K\*q^10


    6719.58189672

Untuk tujuan kita, kita dapat mengatur format menjadi 2 digit setelah
titik desimal. 


\>format(12,2); K\*q^10


        6719.58 

Mari kita cetak dengan dibulatkan menjadi 2 digit dalam satu kalimat
lengkap. 


\>"Starting from " + K + "$ you get " + round(K\*q^10,2) + "$."


    Starting from 5000$ you get 6719.58$.

Bagaimana jika kita ingin mengetahui hasil antara tahun 1 hingga tahun
9? Untuk ini, bahasa matriks Euler sangat membantu. Anda tidak perlu
menulis loop, cukup masukkan


\>K\*q^(0:10)


    Real 1 x 11 matrix
    
        5000.00     5150.00     5304.50     5463.64     ...

Bagaimana keajaiban ini bekerja? Pertama, ekspresi 0:10 mengembalikan
vektor bilangan bulat.


\>short 0:10


    [0,  1,  2,  3,  4,  5,  6,  7,  8,  9,  10]

Maka semua operator dan fungsi dalam Euler dapat diterapkan pada
vektor elemen untuk elemen. Jadi 


\>short q^(0:10)


    [1,  1.03,  1.0609,  1.0927,  1.1255,  1.1593,  1.1941,  1.2299,
    1.2668,  1.3048,  1.3439]

adalah vektor dari faktor q^0 hingga q^10. Ini dikalikan dengan K, dan
kita mendapatkan vektor nilai. 


\>VK=K\*q^(0:10);


Tentu saja, cara realistis untuk menghitung suku bunga ini adalah
dengan membulatkan ke sen terdekat setelah setiap tahun. Mari kita
tambahkan fungsi untuk ini. 


\>function oneyear (K) := round(K\*q,2)


Let us compare the two results, with and without rounding.


\>longest oneyear(1234.57), longest 1234.57\*q


                    1271.61 
                  1271.6071 

Sekarang tidak ada rumus sederhana untuk tahun ke-n, dan kita harus
berputar selama bertahun-tahun. Euler memberikan banyak solusi untuk
ini. 


Cara termudah adalah fungsi iterasi, yang mengiterasi suatu fungsi
tertentu beberapa kali. 


\>VKr=iterate("oneyear",5000,10)


    Real 1 x 11 matrix
    
        5000.00     5150.00     5304.50     5463.64     ...

Kami bisa mencetaknya dengan cara yang ramah, menggunakan format kami
dengan angka desimal tetap.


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

Untuk mendapatkan elemen spesifik dari vektor, kita menggunakan indeks
dalam tanda kurung siku. 


\>VKr[2], VKr[1:3]


        5150.00 
        5000.00     5150.00     5304.50 

Mengejutkan, kita juga dapat menggunakan vektor indeks. Ingat bahwa
1:3 menghasilkan vektor [1,2,3]. Mari kita bandingkan elemen terakhir
dari nilai bulat dengan nilai penuh. 


\>VKr[-1], VK[-1]


        6719.60 
        6719.58 

Perbedaannya sangat kecil. 


# Solving Equations

Sekarang kita mengambil fungsi yang lebih maju, yang menambahkan
tingkat uang tertentu setiap tahun.


\>function onepay (K) := K\*q+R


Kita tidak perlu menentukan q atau R untuk definisi fungsi. Hanya jika
kita menjalankan perintah, kita harus mendefinisikan nilai-nilai ini.
Kita memilih R=200.


\>R=200; iterate("onepay",5000,10)


    Real 1 x 11 matrix
    
        5000.00     5350.00     5710.50     6081.82     ...

Bagaimana jika kita menghapus jumlah yang sama setiap tahun? 


\>R=-200; iterate("onepay",5000,10)


    Real 1 x 11 matrix
    
        5000.00     4950.00     4898.50     4845.45     ...

Kita melihat bahwa uang menurun. Jelas, jika kita hanya mendapatkan
bunga 150 di tahun pertama, tapi mengurangi 200, kita kehilangan uang
setiap tahun. 


Bagaimana kita bisa menentukan berapa tahun uang akan bertahan? Kita
harus menulis loop untuk ini. Cara termudah adalah dengan melakukan
iterasi cukup lama.


\>VKR=iterate("onepay",5000,50)


    Real 1 x 51 matrix
    
        5000.00     4950.00     4898.50     4845.45     ...

Dengan menggunakan bahasa matriks, kita dapat menentukan nilai negatif
pertama dengan cara berikut. 


\>min(nonzeros(VKR<0))


          48.00 

Alasannya adalah karena non-nol(VKR&lt;0) mengembalikan vektor indeks i,
di mana VKR[i]&lt;0, dan min menghitung indeks minimal. 


Karena vektor selalu dimulai dengan indeks 1, jawabannya adalah 47
tahun. 


Fungsi iterate() memiliki satu trik lagi. Fungsi ini dapat mengambil
kondisi akhir sebagai argumen. Kemudian akan mengembalikan nilai dan
jumlah iterasi. 


\>{x,n}=iterate("onepay",5000,till="x<0"); x, n,


         -19.83 
          47.00 

Mari kita coba jawab pertanyaan yang lebih ambigu. Misalkan kita tahu
bahwa nilainya 0 setelah 50 tahun. Berapa suku bunganya? 


Ini adalah pertanyaan yang hanya bisa dijawab secara numerik. Di bawah
ini, kita akan menurunkan rumus yang diperlukan. Kemudian Anda akan
melihat bahwa tidak ada rumus mudah untuk suku bunga. Namun untuk 


saat ini, kita mengincar solusi numerik. 


Langkah pertama adalah mendefinisikan fungsi yang melakukan iterasi n
kali. Kita menambahkan semua parameter ke fungsi ini. 


\>function f(K,R,P,n) := iterate("x\*(1+P/100)+R",K,n;P,R)[-1]


The iteration is just as above


$$x_{n+1} = x_n \cdot \left(1+ \frac{P}{100}\right) + R$$Namun kita tidak lagi menggunakan nilai global R dalam ekspresi kita.
Fungsi seperti iterate() memiliki trik khusus dalam Euler. Anda dapat
meneruskan nilai variabel dalam ekspresi sebagai parameter titik koma.
Dalam kasus ini P dan R. 


Selain itu, kita hanya tertarik pada nilai terakhir. Jadi kita ambil
indeks [-1]. Mari kita coba uji. 


\>f(5000,-200,3,47)


         -19.83 

Sekarang kita bisa menyelesaikan masalah kita. 


\>solve("f(5000,-200,x,50)",3)


           3.15 

Rutinitas solve menyelesaikan expression=0 untuk variabel x.
Jawabannya adalah 3,15% per tahun. Kita mengambil nilai awal 3% untuk
algoritma. Fungsi solve() selalu membutuhkan nilai awal. 


Kita dapat menggunakan fungsi yang sama untuk menyelesaikan pertanyaan
berikut: Berapa banyak yang bisa kita kurangi per tahun sehingga modal
awal habis setelah 20 tahun dengan asumsi suku bunga 3% per tahun. 


\>solve("f(5000,x,3,20)",-200)


        -336.08 

Perlu dicatat bahwa Anda tidak dapat menyelesaikan jumlah tahun,
karena fungsi kita mengasumsikan n sebagai nilai bilangan bulat.


## Symbolic Solutions to the Interest Rate Problem

Kita dapat menggunakan bagian simbolik dari Euler untuk mempelajari
masalah ini. Pertama, kita mendefinisikan fungsi onepay() secara
simbolik.


\>function op(K) &= K\*q+R; $&op(K)


$$R+q\,K$$Sekarang kita bisa mengulang ini. 


\>$&op(op(op(op(K)))), $&expand(%)


$$q\,\left(q\,\left(q\,\left(R+q\,K\right)+R\right)+R\right)+R$$$$q^3\,R+q^2\,R+q\,R+R+q^4\,K$$Kita melihat pola. Setelah n periode kita memiliki 


$$K_n = q^n K + R (1+q+\ldots+q^{n-1}) = q^n K + \frac{q^n-1}{q-1} R$$Rumus ini adalah rumus untuk jumlah geometris, yang diketahui oleh
Maxima.


\>&sum(q^k,k,0,n-1); $& % = ev(%,simpsum)


$$\sum_{k=0}^{n-1}{q^{k}}=\frac{q^{n}-1}{q-1}$$Ini agak rumit. Jumlah dievaluasi dengan bendera "simpsum" untuk
menguranginya menjadi hasil bagi. 


Mari kita buat fungsi untuk ini.


\>function fs(K,R,P,n) &= (1+P/100)^n\*K + ((1+P/100)^n-1)/(P/100)\*R; $&fs(K,R,P,n)


$$\frac{100\,\left(\left(\frac{P}{100}+1\right)^{n}-1\right)\,R}{P}+K
 \,\left(\frac{P}{100}+1\right)^{n}$$Fungsi ini melakukan hal yang sama seperti fungsi f kita sebelumnya.
Tapi lebih efektif. 


\>longest f(5000,-200,3,47), longest fs(5000,-200,3,47)


         -19.82504734650985 
         -19.82504734652684 

Sekarang kita bisa menggunakannya untuk meminta waktu n. Kapan modal
kita habis? Perkiraan awal kita 30 tahun. 


\>solve("fs(5000,-330,3,x)",30)


          20.51 

Jawaban ini mengatakan bahwa akan negatif setelah 21 tahun. 


Kita juga dapat menggunakan sisi simbolik Euler untuk menghitung rumus
pembayaran. 


Misalkan kita mendapat pinjaman K, dan membayar n pembayaran R (mulai
setelah tahun pertama) sehingga sisa utang Kn (pada saat pembayaran
terakhir). Rumus untuk ini jelas 


\>equ &= fs(K,R,P,n)=Kn; $&equ


$$\frac{100\,\left(\left(\frac{P}{100}+1\right)^{n}-1\right)\,R}{P}+K
 \,\left(\frac{P}{100}+1\right)^{n}={\it Kn}$$Biasanya rumus ini diberikan dalam istilah 


$$i = \frac{P}{100}$$\>equ &= (equ with P=100\*i); $&equ


$$\frac{\left(\left(i+1\right)^{n}-1\right)\,R}{i}+\left(i+1\right)^{
 n}\,K={\it Kn}$$Kita dapat menyelesaikan laju R secara simbolis. 


\>$&solve(equ,R)


$$\left[ R=\frac{i\,{\it Kn}-i\,\left(i+1\right)^{n}\,K}{\left(i+1
 \right)^{n}-1} \right] $$Seperti yang dapat Anda lihat dari rumus, fungsi ini mengembalikan
kesalahan floating point untuk i=0. 


Euler tetap memplotkannya. Tentu saja, kita memiliki batas berikut


\>$&limit(R(5000,0,x,10),x,0)


$$\lim_{x\rightarrow 0}{R\left(5000 , 0 , x , 10\right)}$$Jelas, tanpa bunga kita harus membayar kembali 10 suku bunga sebesar
500. 


Persamaan ini juga bisa diselesaikan untuk n. Terlihat lebih bagus
jika kita menerapkan sedikit penyederhanaan. 


\>fn &= solve(equ,n) | ratsimp; $&fn


$$\left[ n=\frac{\log \left(\frac{R+i\,{\it Kn}}{R+i\,K}\right)}{
 \log \left(i+1\right)} \right] $$# Fungsi Linear dan Persamaan Garis

Fungsi linear berbentuk f(x) = mx + c. Grafiknya berupa garis lurus
dengan gradien m dan memotong


sumbu-y di titik (0, c). Gradien garis melalui (x1, y1) dan (x2, y2)
adalah m = (y2 - y1)/(x2 - x1). Titik


potong dengan sumbu-x diperoleh dari mx + c = 0, yaitu x = -c/m.


- Jika m &gt; 0 garis naik, jika m &lt; 0 garis turun, dan jika m = 0 garis
mendatar.


- Dua garis sejajar jika gradiennya sama (m1 = m2), dan tegak lurus
jika m1 · m2 = -1.


- Titik potong dua garis diperoleh dengan menyamakan kedua persamaan,
lalu menyelesaikannya.


## Contoh pertama

Misalkan diberikan fungsi kuadrat:


$$f(x) = x^2 - 4$$Fungsi ini merupakan fungsi kuadrat yang dapat digambarkan menggunakan
Euler Math Toolbox (EMT).


Sebelum menggambar grafik, kita terlebih dahulu mendefinisikan fungsi
tersebut agar dapat digunakan


dalam perhitungan selanjutnya.


Pertama, masukkan perintah berikut untuk mendefinisikan fungsi:


\>function f(x) := x^2-4 


Perintah `function` digunakan untuk membuat fungsi baru dengan nama
\(f(x)\). Simbol `:=` merupakan operator pendefinisian fungsi,
sedangkan \(x^2-4\) merupakan aturan fungsi yang akan digunakan.
Setelah fungsi didefinisikan, kita dapat menentukan beberapa sifatnya
secara matematis.


1. Menentukan Domain Fungsi


Fungsi \(f(x)=x^2-4\) merupakan fungsi polinomial. Fungsi polinomial
dapat dihitung untuk setiap bilangan real karena tidak memiliki
pembagian dengan nol maupun akar berderajat genap yang membatasi nilai
\(x\). Dengan demikian, domain fungsi adalah seluruh bilangan real.


$$D_f=\mathbb{R}$$2. Menentukan Titik Potong terhadap Sumbu-x


Titik potong terhadap sumbu-x diperoleh ketika nilai fungsi sama
dengan nol. Oleh karena itu, kita perlu menyelesaikan persamaan:


$$x^2-4=0$$Untuk mencari penyelesaiannya secara simbolis, masukkan perintah:


\>$&solve(x^2-4=0,x) 


$$\left[ x=-2 , x=2 \right] $$Perintah $&amp;solve digunakan untuk menyelesaikan persamaan secara
simbolis terhadap variabel x. Artinya, grafik memotong sumbu-x pada
dua titik, yaitu (-2,0) dan (2,0).


3. Menentukan Titik Potong terhadap Sumbu-y


Titik potong terhadap sumbu-y diperoleh ketika x=0. Dengan demikian,
kita substitusikan nilai tersebut ke


dalam fungsi:


$$f(0)=0^2-4=-4$$Jadi, grafik memotong sumbu-y pada titik (0,-4).


4. Menentukan Turunan Pertama


Selanjutnya, kita akan menentukan turunan pertama untuk mengetahui
interval fungsi naik dan turun.


Masukkan perintah berikut:


\>$&diff(x^2-4,x) 


$$2\,x$$Berdasarkan turunan pertama tersebut:


Dengan demikian, fungsi mengalami penurunan pada interval (-8,0) dan
peningkatan pada interval (0,8).


• Jika x&lt;0, maka f'(x)&lt;0, sehingga fungsi turun.


• Jika x=0, maka f'(x)=0, sehingga diperoleh titik stasioner.


• Jika x&gt;0, maka f'(x)&gt;0, sehingga fungsi naik.


Dengan demikian, fungsi mengalami penurunan pada interval
\((-\infty,0)\) dan peningkatan pada interval \((0,\infty)\)


5. Menentukan Titik Minimum


Titik stasioner diperoleh ketika turunan pertama sama dengan nol.


$$2x=0$$$$x=0$$Kemudian, substitusikan (x=0) ke fungsi awal:


$$f(0) = 0^2 -4 =-4$$Karena fungsi turun sebelum (x=0) dan naik setelah (x=0), maka titik
tersebut merupakan titik minimum. Jadi, titik minimum fungsi adalah
(0,-4).


6. Menggambar Grafik Menggunakan EMT


Setelah menentukan sifat-sifat fungsi, kita dapat menggambarkan
grafiknya menggunakan perintah:


\>plot2d("f(x)",-4,4):


![images/TugasAplikom3Kridhosari25030630108-130.png](images/TugasAplikom3Kridhosari25030630108-130.png)

## Contoh kedua

Diberikan fungsi trigonometri:


$$p(x)=sin(x)$$Fungsi sinus merupakan salah satu fungsi trigonometri yang
menghasilkan nilai berdasarkan besar sudut.


Dalam Euler Math Toolbox (EMT), fungsi sinus dapat digunakan secara
langsung dengan perintah sin(x). Sebelum menggambar grafik, kita akan
menentukan sifat-sifat matematis fungsi tersebut terlebih dahulu.
Pertama, kita perlu mendefinisikan fungsi sinus agar dapat digunakan
dalam perhitungan dan


penggambaran grafik.


Masukkan perintah berikut:


\>function p(x) := sin(x)


Selanjutnya, kita dapat menghitung nilai fungsi pada beberapa titik
dalam interval tersebut.


\>short [-2\*pi,-3\*pi/2,-pi,-pi/2,0,pi/2,pi,3\*pi/2,2\*pi] 


    [-6.2832,  -4.7124,  -3.1416,  -1.5708,  0,  1.5708,  3.1416,  4.7124,
    6.2832]

Vektor tersebut menunjukkan beberapa nilai x dari -2\pi sampai 2\pi
Selanjutnya, kita masukkan nilai-nilai tersebut ke fungsi sinus. x =
-2 atau x = 2


\>short p([-2\*pi,-3\*pi/2,-pi,-pi/2,0,pi/2,pi,3\*pi/2,2\*pi]) 


    [0,  1,  0,  -1,  0,  1,  0,  -1,  0]

Dari hasil tersebut, terlihat bahwa nilai maksimum fungsi adalah 1 dan
nilai minimumnya adalah -1. Fungsi sinus memiliki range [-1,1] dan
periode 2\pi, artinya grafik akan mengulang bentuk


yang sama setiap penambahan 2\pi.


Untuk menggambar grafiknya, masukkan perintah berikut.


\>short p([-2\*pi,-3\*pi/2,-pi,-pi/2,0,pi/2,pi,3\*pi/2,2\*pi])


    [0,  1,  0,  -1,  0,  1,  0,  -1,  0]

\>plot2d("p",-2\*pi,2\*pi):


![images/TugasAplikom3Kridhosari25030630108-132.png](images/TugasAplikom3Kridhosari25030630108-132.png)

## Soal R.2 — Pangkat Bilangan Bulat

Misalkan diberikan fungsi kuadrat:


$$z^0 \cdot z^7$$Perintah EMT:


\>&"z^0\*z^7"


    
                                       7
                                      z
    

Penjelasan: Pangkat nol bernilai 1, sehingga hasilnya 1 . z^7 = z^7


---

Soal 11 — R.2 Ditanyakan


$$5^8 \cdot 5^{-6}$$Perintah EMT:


\>$&5^8\*5^(-6) 


$$25$$Penjelasan: Basis sama, maka pangkat dijumlahkan: 5^(8-6)=5²=25.


---

Soal 13 — R.2 Ditanyakan


$$m^{-5} \cdot m^5$$Perintah EMT:


\>$&m^(-5)\*m^5 


$$1$$Penjelasan: Pangkat nol bernilai 1, sehingga hasilnya 1 . z^7 = z^7


---

Soal 15 — R.2 Ditanyakan


$$y^3 \cdot y^{-7}$$Perintah EMT:


\>$&y^3\*y^(-7) 


$$\frac{1}{y^4}$$Penjelasan: Pangkat dijumlahkan menjadi 3-7=-4. Pangkat negatif
ditulis sebagai kebalikan, yaitu 1/y^4.


---

Soal 21 — R.2 Ditanyakan


$$2x^3 \cdot 3x^2$$Perintah EMT:


\>$&2\*x^3\*3\*x^2 


$$6\,x^5$$Penjelasan: Kalikan koefisien 2·3=6 dan jumlahkan pangkat x, yaitu
3+2=5.


---

## R.3 — Penjumlahan, Pengurangan, dan Perkalian Polinomial

Soal 5 — R.3 Ditanyakan


$$(3ab^2-4a^2b-2ab+6)+(-ab^2-5a^2b+8ab+4)$$Perintah EMT:


\>$&expand((3\*a\*b^2-4\*a^2\*b-2\*a\*b+6)+(-a\*b^2-5\*a^2\*b+8\*a\*b+4))


$$2\,a\,b^2-9\,a^2\,b+6\,a\,b+10$$Penjelasan:  Suku sejenis dijumlahkan: suku ab² menjadi 2ab², suku a²b
menjadi -9a²b, suku ab menjadi 6ab, dan konstanta menjadi 10


---

Soal 6 — R.3 Ditanyakan


$$(-6m^2n+3mn^2-5mn+2)+(4m^2n+2mn^2-6mn-9)$$Perintah EMT:


\>$&expand((-6\*m^2\*n+3\*m\*n^2-5\*m\*n+2)+(4\*m^2\*n+2\*m\*n^2-6\*m\*n-9)) 


$$5\,m\,n^2-2\,m^2\,n-11\,m\,n-7$$Penjelasan: Gabungkan suku sejenis: -6m²n+4m²n=-2m²n; 3mn²+2mn²=5mn²;
-5mn-6mn=-11mn; dan 2-9=-7.


---

Soal 9 — R.3 Ditanyakan


$$(3x^2x+x^3+2)-(5x^2-8x-x^3+4)$$Perintah EMT:


\>$&expand((3\*x^2-2\*x-x^3+2)-(5\*x^2-8\*x-x^3+4))


$$-2\,x^2+6\,x-2$$Penjelasan:  Tanda negatif pada kurung kedua mengubah tanda setiap
sukunya. Setelah suku sejenis digabung, diperoleh -2x²+6x-2.


---

Soal 19 — R.3 Ditanyakan


$$(y-3)(y+5)$$Perintah EMT:


\>$&expand((y-3)\*(y+5)) 


$$y^2+2\,y-15$$Penjelasan: Gunakan sifat distributif: y·y + 5y - 3y - 15. Hasil
akhirnya y²+2y-15.


---

Soal 25 — R.3 Ditanyakan


$$(2x+3y)(2x+y)$$Perintah EMT:


\>&expand((2\*x+3\*y)\*(2\*x+y)) 


    
                                2              2
                             3 y  + 8 x y + 4 x
    

Penjelasan: Kalikan setiap suku: 4x²+2xy+6xy+3y². Gabungkan 2xy+6xy
menjadi 8xy.


---

## R.4 — Pemfaktoran Polinomial

Soal 1 — R.4 Ditanyakan


$$3x+18$$Perintah EMT:


\>$&factor(3\*x+18) 


$$3\,\left(x+6\right)$$Penjelasan: Faktor persekutuan terbesar dari 3x dan 18 adalah 3.
Setelah dikeluarkan, tersisa x+6.


---

Soal 9 — R.4 Ditanyakan


$$3x^3-x^2+18x-6$$Perintah EMT:


\>$&factor(3\*x^3-x^2+18\*x-6)


$$\left(3\,x-1\right)\,\left(x^2+6\right)$$Penjelasan: Kelompokkan menjadi (3x³-x²)+(18x-6), lalu keluarkan
faktor bersama sehingga diperoleh (3x-1)(x²+6).


---

Soal 19 — R.4 Ditanyakan


$$w^2-7w+10$$Perintah EMT:


\>$&factor(w^2-7\*w+10) 


$$\left(w-5\right)\,\left(w-2\right)$$Penjelasan:  Cari dua bilangan yang hasil kalinya 10 dan jumlahnya -7,
yaitu -5 dan -2.


---

Soal 27 — R.4 Ditanyakan


$$2n^2-20n-48$$Perintah EMT:


\>$&factor(2\*n^2-20\*n-48) 


$$2\,\left(n-12\right)\,\left(n+2\right)$$Penjelasan: Keluarkan faktor persekutuan 2. Trinomial n²-10n-24
difaktorkan menjadi (n-12)(n+2).


---

Soal 47 — R.4 Ditanyakan


$$z^2-81$$Perintah EMT:


\>$&factor(z^2-81) 


$$\left(z-9\right)\,\left(z+9\right)$$Penjelasan: Bentuk ini merupakan selisih dua kuadrat: z²-9²=(z-9)(z+9)


---

## R.5 Penyelesaian Persamaan

Soal 1 — R.5 Ditanyakan


$$x-5=7$$Perintah EMT:


\>$&solve(x-5=7,x) 


$$\left[ x=12 \right] $$Penjelasan: Tambahkan 5 pada kedua ruas persamaan. EMT mengembalikan
x=12 sebagai penyelesaian.


---

Soal 13 — R.5 Ditanyakan


$$8x+48=73x-12$$Perintah EMT:


\>$&solve(8\*x+48=3\*x-12,x)


$$\left[ x=-12 \right] $$Penjelasan:  Pindahkan suku x ke satu ruas dan konstanta ke ruas lain:
5x=-60, sehingga x=-12.


---

Soal 35 — R.5 Ditanyakan


$$x^2+3x-28=0$$Perintah EMT:


\>$&solve(x^2+3\*x-28=0,x) 


$$\left[ x=4 , x=-7 \right] $$Penjelasan: Persamaan kuadrat dapat difaktorkan menjadi (x+7)(x-4)=0.
Prinsip hasil kali nol memberikan


x=-7 atau x=4.


---

Soal 45 — R.5 Ditanyakan


$$3y^2+8y+4=0$$Perintah EMT:


\>$&solve(3\*y^2+8\*y+4=0,y) 


$$\left[ y=-\frac{2}{3} , y=-2 \right] $$Penjelasan: Persamaan dapat difaktorkan menjadi (3y+2)(y+2)=0,
sehingga akar-akarnya y=-2/3 dan y=-2.


---

Soal 53 — R.5 Ditanyakan


$$x^2-36=0$$Perintah EMT:


\>$&solve(x^2-36=0,x)


$$\left[ x=-6 , x=6 \right] $$Penjelasan: Persamaan x²=36 memiliki dua penyelesaian, yaitu x=-6 dan
x=6 karena kuadrat kedua bilangan tersebut sama dengan 36.


---

## R.6 — Ekspresi Rasional

Soal 9 — R.6 Ditanyakan


$$\frac{x^2-4}{x^2-4x+4}$$Perintah EMT:


\>$&ratsimp((x^2-4)/(x^2-4\*x+4)) 


$$\frac{x+2}{x-2}$$Penjelasan:  Pembilang menjadi (x-2)(x+2), sedangkan penyebut menjadi
(x-2)². Satu faktor (x-2) dicoret.


---

Soal 10 — R.6 Ditanyakan


$$\frac{x^2+2x-3}{x^2-9}$$Perintah EMT:


\>$&ratsimp((x^2+2\*x-3)/(x^2-9))


$$\frac{x-1}{x-3}$$Penjelasan: Faktorkan pembilang menjadi (x+3)(x-1) dan penyebut
menjadi (x-3)(x+3). Hasil sederhananya (x-1)/(x-3), dengan syarat


$$x\neq -3 \text{ dan } x\neq 3$$---

Soal 31 — R.6 Ditanyakan


$$\frac{7}{5x} + \frac{3}{5x}$$Perintah EMT:


\>$&ratsimp(7/(5\*x)+3/(5\*x)) 


$$\frac{2}{x}$$Penjelasan: Penyebut sudah sama, sehingga pembilang dijumlahkan:
(7+3)/(5x)=10/(5x)=2/x, dengan


$$x\neq 0$$---

Soal 32 — R.6 Ditanyakan


$$\frac{7}{12y} - \frac{1}{12y}$$Perintah EMT:


\>$&ratsimp(7/(12\*y)-1/(12\*y)) 


$$\frac{1}{2\,y}$$Penjelasan: Kurangi pembilang: (7-1)/(12y)=6/(12y)=1/(2y), dengan


$$y\neq 0$$---

Soal 35 — R.6 Ditanyakan


$$\frac{5}{4z} - \frac{3}{8z}$$Perintah EMT:


\>$&ratsimp(5/(4\*z)-3/(8\*z)) 


$$\frac{7}{8\,z}$$Penjelasan: Samakan penyebut menjadi 8z: 10/(8z)-3/(8z)=7/(8z), dengan


$$z\neq 0$$---

## R.7 — Bentuk Akar dan Pangkat Rasional

Soal 13 — R.7 Ditanyakan


$$\sqrt{180}$$Perintah EMT:


\>$&radcan(sqrt(180)) 


$$6\,\sqrt{5}$$Penjelasan: Faktorkan 180=36\cdot 5. Karena \sqrt{36}=6, maka
\sqrt{180}=6\sqrt{5}.


---

Soal 15 — R.7 Ditanyakan


$$\sqrt{72}$$Perintah EMT:


\>$&radcan(sqrt(72))


$$3\,2^{\frac{3}{2}}$$Penjelasan: Faktorkan 72=36\cdot 2. Akar kuadrat dari 36 dapat
dikeluarkan sebagai 6, sehingga hasilnya 6\sqrt{2}


---

Soal 27 — R.7 Ditanyakan


$$\sqrt{72}\cdot \sqrt{10}$$Perintah EMT:


\>$&radcan(sqrt(8)\*sqrt(10)) 


$$4\,\sqrt{5}$$Penjelasan:  Gabungkan menjadi \sqrt{80}. Karena 80=16\cdot 5, maka
\sqrt{80}= 4\sqrt{5}.


---

Soal 28 — R.7 Ditanyakan


$$\sqrt{12}\cdot \sqrt{15}$$Perintah EMT:


\>$&radcan(sqrt(12)\*sqrt(15)) 


$$6\,\sqrt{5}$$Penjelasan: Gabungkan menjadi \sqrt{180}, kemudian sederhanakan
\sqrt{180}= \sqrt{36\cdot 5}= 6\sqrt{5}.


---

Soal 45 — R.7 Ditanyakan


$$5\sqrt{2} + 3\sqrt{32}$$Perintah EMT:


\>$&radcan(5\*sqrt(2)+3\*sqrt(32)) 


$$17\,\sqrt{2}$$---

## Exercise Set 9.2 — 9.8

Exercise Set 9.2 —  (halaman 760) Ditanyakan


Soal ini  meminta kita menyelesaikan sistem persamaan linear tiga
variabel. Perintah solve dapat mencari nilai x, y, dan z secara
bersamaan.


$$\begin{cases}x+y+z=2\\6x-4y+5z=31\\5x+2y+2z=13\end{cases}$$Perintah EMT:


\>$&solve([x+y+z=2,6\*x-4\*y+5\*z=31,5\*x+2\*y+2\*z=13],[x,y,z])


$$\left[ \left[ x=3 , y=-2 , z=1 \right]  \right] $$Penjelasan: EMT menghasilkan x=3, y=-2, dan z=1. Substitusi ke
persamaan pertama memberi 3-2+1=2; persamaan kedua memberi 18+8+5=31;
dan persamaan ketiga memberi 15-4+2=13. Semua persamaan terpenuhi,
sehingga solusinya adalah (3,-2,1).


---

## Exercise Set 9.3 — 9.8

Exercise Set 9.3 — (halaman 770) Ditanyakan


Soal ini meminta kita menentukan ordo matriks. Ordo menyatakan banyak
baris dikali banyak kolom. Masukkan matriks ke EMT untuk menampilkan
susunannya.


$$A=\begin{bmatrix}1&-6\\-3&2\\0&5\end{bmatrix}$$Perintah EMT:


\>A=[1,-6;-3,2;0,5]


           1.00       -6.00 
          -3.00        2.00 
           0.00        5.00 

Penjelasan: Output menunjukkan terdapat tiga baris dan dua kolom.
Jadi, ordo matriks A adalah 3×2.


---

## Exercise Set 9.3 — 9.8

Exercise Set 9.4 — (halaman 780) Ditanyakan


Soal ini meminta penjumlahan matriks A dan B. Penjumlahan dilakukan
dengan menjumlahkan elemen-elemen yang posisinya bersesuaian.


$$A+B=\begin{pmatrix}1+(-3)&2+5\\4+2&3+(-1)\end{pmatrix}$$Perintah EMT:


\>A=[1,2;4,3]; B=[-3,5;2,-1]; A+B 


          -2.00        7.00 
           6.00        2.00 

Penjelasan: Elemen-elemen yang bersesuaian dijumlahkan: 1+(-3)=-2,
2+5=7, 4+2=6, dan 3+(-1)=2. Jadi hasilnya adalah
\(\begin{bmatrix}-2&amp;7\\6&amp;2\end{bmatrix}\).


---

Exercise Set 9.5 — (halaman 790) Ditanyakan


Soal ini meminta kita mencari invers matriks A. Matriks memiliki
invers jika determinannya tidak sama dengan nol. Perintah invert
digunakan untuk menentukan invers.


$$det(A) = 3(3)-2(5) = -1$$Perintah EMT:


\>A=[3,2;5,3]; det(A); inv(A) 


          -3.00        2.00 
           5.00       -3.00 

Penjelasan: Determinan A adalah -1, sehingga matriks memiliki invers.
EMT menghasilkan \(A^{1}=\begin{bmatrix}-3&amp;2\\5&amp;-3\end{bmatrix}\).
Hasil ini dapat diperiksa dengan mengalikan A dan inversnya; hasilnya
adalah matriks identitas.


---

Exercise Set 9.6 — Ditanyakan


Soal ini meminta kita menghitung determinan matriks berordo 2×2. Untuk
matriks umum berordo 2×2, determinannya dihitung dengan mengalikan
elemen diagonal utama, kemudian dikurangi hasil perkalian elemen
diagonal sekundernya.


$$\det(A)=\begin{vmatrix}a&b\\c&d\end{vmatrix}=ad-bc$$$$det(A) = 5(-4)-3(-2) = -14$$Perintah EMT:


\>$&determinant(matrix([5,3],[-2,-4])) 


$$-14$$Penjelasan: Gunakan rumus ad-bc. Diperoleh 5(-4)-3(-2)=-20+6=-14.
Jadi, determinan matriks tersebut adalah -14.


---

Exercise Set 9.8 — (halaman 818) Ditanyakan


Soal ini  meminta kita menguraikan bentuk rasional menjadi jumlah
pecahan yang penyebutnya berupa faktor linear. Perintah partfrac
digunakan untuk melakukan penguraian secara simbolik.


$$\frac{x+7}{(x-3)(x+2)}=\frac{2}{x-3}-\frac{1}{x+2}$$Perintah EMT:


\>$&partfrac((x+7)/((x-3)\*(x+2)),x)


$$\frac{2}{x-3}-\frac{1}{x+2}$$Penjelasan: EMT menghasilkan dua pecahan parsial, yaitu 2/(x-3) dan
-1/(x+2). Jika disamakan penyebutnya, pembilang menjadi
2(x+2)-(x-3)=x+7. Jadi, hasil penguraian tersebut benar. 


