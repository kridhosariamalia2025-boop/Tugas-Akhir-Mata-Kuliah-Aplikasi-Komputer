# EMT untuk Statistika
Dalam buku catatan ini, kami mendemonstrasikan plot statistik utama,
uji, dan distribusi dalam Euler.




Mari kita mulai dengan beberapa statistik deskriptif. Ini bukan
pengantar statistik. Jadi Anda mungkin memerlukan latar belakang untuk
memahami detailnya. 


Asumsikan pengukuran berikut. Kita ingin menghitung nilai rata-rata
dan deviasi standar yang diukur.


\>M=[1000,1004,998,997,1002,1001,998,1004,998,997]; ...  
\>   median(M), mean(M), dev(M),


    999
    999.9
    2.72641400622

Kita bisa memplot plot box-and-whiskers untuk data. Dalam kasus kita
tidak ada pengecualian.


\>aspect(1.75); boxplot(M):


![images/TugasAplikom8Kridhosari25030630108-001.png](images/TugasAplikom8Kridhosari25030630108-001.png)

Kita menghitung probabilitas bahwa suatu nilai lebih besar dari 1005,
dengan mengasumsikan nilai yang diukur dari distribusi normal. 


Semua fungsi untuk distribusi dalam Euler diakhiri dengan ... dis dan
menghitung distribusi probabilitas kumulatif (CPF). 


$$\text{normaldis(x,m,d)}=\int_{-\infty}^x \frac{1}{d\sqrt{2\pi}}e^{-\frac{1}{2}(\frac{t-m}{d})^2}\ dt.$$

Kami mencetak hasilnya dalam % dengan akurasi 2 digit menggunakan
fungsi cetak.


\>print((1-normaldis(1005,mean(M),dev(M)))\*100,2,unit=" %")


          3.07 %

Untuk contoh berikutnya, kita asumsikan jumlah pria berikut dalam
rentang ukuran tertentu.


\>r=155.5:4:187.5; v=[22,71,136,169,139,71,32,8];


Berikut adalah grafik distribusinya.


\>plot2d(r,v,a=150,b=200,c=0,d=190,bar=1,style="\\/"):


![images/TugasAplikom8Kridhosari25030630108-003.png](images/TugasAplikom8Kridhosari25030630108-003.png)



Kita bisa memasukkan data mentah seperti itu ke dalam sebuah tabel.




Tabel adalah metode untuk menyimpan data statistik. Tabel kami harus
berisi tiga kolom: Awal jangkauan, akhir rentang, jumlah pria dalam
rentang. 


Tabel dapat dicetak dengan header. Kami menggunakan vektor string
untuk mengatur header.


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

Jika kita membutuhkan nilai rata-rata dan statistik lain dari ukuran,
kita perlu menghitung titik tengah rentang. Kita bisa menggunakan dua
kolom pertama dari tabel kita untuk ini. 


Sumbol "|" digunakan untuk memisahkan kolom, fungsi "writetable"
digunakan untuk menulis tabel, dengan opsion "labc" untuk menentukan
header kolom. 


\>(T[,1]+T[,2])/2 // the midpoint of each interval


            157.5 
            161.5 
            165.5 
            169.5 
            173.5 
            177.5 
            181.5 
            185.5 

Tapi lebih mudah melipat rentang dengan vektor [1/2,1/2]. 


\>M=fold(r,[0.5,0.5])


    [157.5,  161.5,  165.5,  169.5,  173.5,  177.5,  181.5,  185.5]

Sekarang kita dapat menghitung rata-rata dan deviasi sampel dengan
frekuensi yang diberikan.


\>{m,d}=meandev(M,v); m, d,


    169.901234568
    5.98912964449

Mari kita tambahkan distribusi normal dari nilai-nilai tersebut ke
plot batang di atas. Rumus untuk distribusi normal dengan rata-rata m
dan deviasi standar d adalah:


$$y=\frac{1}{d\sqrt{2\pi}}e^{\frac{-(x-m)^2}{2d^2}}.$$Karena nilainya antara 0 dan 1, untuk memplot pada plot batang harus
dikalikan 4 kali jumlah total data.


\>plot2d("qnormal(x,m,d)\*sum(v)\*4", ...  
\>     xmin=min(r),xmax=max(r),thickness=3,add=1):


![images/TugasAplikom8Kridhosari25030630108-005.png](images/TugasAplikom8Kridhosari25030630108-005.png)

# Tables

Di direktori buku catatan ini Anda menemukan berkas dengan tabel. Data
tersebut mewakili hasil survei. Berikut adalah empat baris pertama
berkas. Data berasal dari buku daring Jerman "Einführung in die
Statistik mit R" karya A. Handl.


\>printfile("table.dat",4);


    Person Sex Age Titanic Evaluation Tip Problem
    1 m 30 n . 1.80 n
    2 f 23 y g 1.80 n
    3 f 26 y g 1.80 y

Tabel ini berisi 7 kolom angka atau token (string). Kita ingin membaca
tabel dari file. Pertama, kita menggunakan terjemahan kita sendiri
untuk token. 


Untuk ini, kita mendefinisikan himpunan token. Fungsi strtokens()
mendapatkan vektor string token dari string tertentu. 


\>mf:=["m","f"]; yn:=["y","n"]; ev:=strtokens("g vg m b vb");


Sekarang kita membaca tabel dengan terjemahan-terjemahan ini. 


Argumen tok2, tok4, dll. adalah terjemahan dari kolom tabel.
Argumen-argumen ini tidak ada dalam daftar parameter readtable(), jadi
Anda perlu memberikannya ":=".


\>{MT,hd}=readtable("table.dat",tok2:=mf,tok4:=yn,tok5:=ev,tok7:=yn);

\>load over statistics;


Untuk mencetak, kita perlu menentukan set token yang sama. Kita hanya
mencetak empat baris pertama.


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

Titik "." mewakili nilai-nilai yang tidak tersedia. 


Jika kita tidak ingin menentukan token untuk terjemahan sebelumnya,
kita hanya perlu menentukan kolom mana yang mengandung token dan bukan
angka.


\>ctok=[2,4,5,7]; {MT,hd,tok}=readtable("table.dat",ctok=ctok);


Fungsi readtable() sekarang mengembalikan satu set token.


\>tok


    m
    n
    f
    y
    g
    vg

Tabel berisi entri dari file dengan token yang diterjemahkan menjadi
angka. 


String khusus NA="." diinterpretasikan sebagai "Tidak Tersedia", dan
mendapatkan NAN (bukan angka) dalam tabel. Translasi ini dapat diubah
dengan parameter NA, dan NAval. 


\>MT[1]


    [1,  1,  30,  2,  NAN,  1.8,  2]

Berikut adalah isi tabel dengan angka yang belum diterjemahkan.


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

Untuk kemudahan, Anda dapat memasukkan output readtable() ke dalam
daftar.


\>Table={{readtable("table.dat",ctok=ctok)}};


Dengan menggunakan kolom token yang sama dan token yang dibaca dari
file, kita dapat mencetak tabel. Kita bisa menentukan ctok, tok, dll.
atau menggunakan tabel daftar. 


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

Fungsi tablecol() mengembalikan nilai kolom tabel, melewati baris
dengan nilai NAN ("." dalam file), dan indeks kolom yang berisi
nilai-nilai tersebut. 


\>{c,i}=tablecol(MT,[5,6]);


Kita dapat menggunakan ini untuk mengekstrak kolom dari tabel untuk
tabel baru. 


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

Tentu saja, kita perlu mengekstrak tabel itu sendiri dari tabel daftar
dalam kasus ini. 


\>MT=Table[1];


Tentu saja, kita juga dapat menggunakannya untuk menentukan nilai
rata-rata dari sebuah kolom atau nilai statistik lainnya


\>mean(tablecol(MT,6))


    2.175

Fungsi getstatistics() mengembalikan elemen dalam vektor, beserta
jumlahnya. Kita menerapkannya pada nilai "m" dan "f" di kolom kedua
tabel kita.


\>{xu,count}=getstatistics(tablecol(MT,2)); xu, count,


    [1,  3]
    [12,  13]

Kita dapat mencetak hasilnya di tabel baru


\>writetable(count',labr=tok[xu])


             m        12
             f        13

Fungsi selecttable() mengembalikan tabel baru dengan nilai-nilai dalam
satu kolom yang dipilih dari vektor indeks. Pertama, kita mencari
indeks dari dua nilai kita di tabel token.


\>v:=indexof(tok,["g","vg"])


    [5,  6]

Sekarang kita dapat memilih baris dalam tabel yang memiliki nilai v di
baris ke-5 mereka.


\>MT1:=MT[selectrows(MT,5,v)]; i:=sortedrows(MT1,5);


Sekarang kita dapat mencetak tabel, dengan nilai yang diekstrak dan
diurutkan di kolom ke-5.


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

Untuk statistik berikutnya, kita ingin menghubungkan dua kolom tabel.
Jadi kita ekstrak kolom 2 dan 4 lalu urutkan tabel.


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

Dengan getstatistics(), kita juga dapat mengaitkan jumlah dalam dua
kolom tabel satu sama lain.


\>MT24=tablecol(MT,[2,4]); ...  
\>   {xu1,xu2,count}=getstatistics(MT24[1],MT24[2]); ...  
\>   writetable(count,labr=tok[xu1],labc=tok[xu2])


                       n         y
             m         7         5
             f         1        12

Sebuah tabel dapat ditulis ke sebuah file.


\>filename="test.dat"; ...  
\>   writetable(count,labr=tok[xu1],labc=tok[xu2],file=filename);


Lalu kita bisa membaca tabel dari file. 


\>{MT2,hd,tok2,hdr}=readtable(filename,\>clabs,\>rlabs); ...  
\>   writetable(MT2,labr=hdr,labc=hd)


                       n         y
             m         7         5
             f         1        12

Dan hapus file tersebut. 


\>fileremove(filename);


# Distributions

Dengan plot2d, ada metode yang sangat mudah untuk memplot distribusi
data eksperimental.


\>p=normal(1,1000); //1000 random normal-distributed sample p

\>plot2d(p,distribution=20,style="\\/"); // plot the random sample p

\>plot2d("qnormal(x,0,1)",add=1): // add the standard normal distribution plot


![images/TugasAplikom8Kridhosari25030630108-006.png](images/TugasAplikom8Kridhosari25030630108-006.png)

Harap perhatikan perbedaan antara plot batang (sampel) dan kurva
normal (distribusi real). Masukkan kembali ketiga perintah untuk
melihat hasil sampling lain. 


Berikut adalah perbandingan 10 simulasi dengan 1000 nilai
terdistribusi normal menggunakan yang disebut box plot. Grafik ini
menunjukkan median, kuartil 25% dan 75%, nilai minimal dan maksimal,
serta outlier.


\>p=normal(10,1000); boxplot(p):


![images/TugasAplikom8Kridhosari25030630108-007.png](images/TugasAplikom8Kridhosari25030630108-007.png)

Untuk menghasilkan bilangan bulat acak, Euler memiliki intrandom. Mari
kita simulasikan lemparan dadu dan plot distribusinya. 


Kita menggunakan fungsi getmultiplicities(v,x), yang menghitung
seberapa sering elemen v muncul di x. Kemudian kita plot hasilnya
menggunakan columnsplot().


\>k=intrandom(1,6000,6);  ...  
\>   columnsplot(getmultiplicities(1:6,k));  ...  
\>   ygrid(1000,color=red):


![images/TugasAplikom8Kridhosari25030630108-008.png](images/TugasAplikom8Kridhosari25030630108-008.png)

Sementara intrandom(n,m,k) mengembalikan bilangan bulat yang
terdistribusi seragam dari 1 ke k, dimungkinkan untuk menggunakan
distribusi bilangan bulat lain yang diberikan dengan randpint().




Dalam contoh berikut, probabilitas untuk 1,2,3 masing-masing adalah
0,4,0,1,0,0,5.


\>randpint(1,1000,[0.4,0.1,0.5]); getmultiplicities(1:3,%)


    [378,  102,  520]

Euler dapat menghasilkan nilai acak dari lebih banyak distribusi.
Lihatlah referensinya.


Misalnya, kita mencoba distribusi eksponensial. Variabel acak kontinu
X dikatakan memiliki distribusi eksponensial, jika PDF-nya diberikan
oleh


$$f_X(x)=\lambda e^{-\lambda x},\quad x>0,\quad \lambda>0,$$

dengan parameter


$$\lambda=\frac{1}{\mu},\quad \mu \text{ is the mean, and denoted by } X \sim \text{Exponential}(\lambda).$$\>plot2d(randexponential(1,1000,2),\>distribution):


![images/TugasAplikom8Kridhosari25030630108-011.png](images/TugasAplikom8Kridhosari25030630108-011.png)

Untuk banyak distribusi, Euler dapat menghitung fungsi distribusi dan
inversnya.


\>plot2d("normaldis",-4,4): 


![images/TugasAplikom8Kridhosari25030630108-012.png](images/TugasAplikom8Kridhosari25030630108-012.png)

Berikut adalah salah satu cara untuk memetakan kuantil.


\>plot2d("qnormal(x,1,1.5)",-4,6);  ...  
\>   plot2d("qnormal(x,1,1.5)",a=2,b=5,\>add,\>filled):


![images/TugasAplikom8Kridhosari25030630108-013.png](images/TugasAplikom8Kridhosari25030630108-013.png)

$$\text{normaldis(x,m,d)}=\int_{-\infty}^x \frac{1}{d\sqrt{2\pi}}e^{-\frac{1}{2}(\frac{t-m}{d})^2}\ dt.$$Probabilitas berada di area hijau adalah sebagai berikut. 


\>normaldis(5,1,1.5)-normaldis(2,1,1.5)


    0.248662156979

Ini dapat dihitung secara numerik dengan integral berikut.


$$\int_2^5 \frac{1}{1.5\sqrt{2\pi}}e^{-\frac{1}{2}(\frac{x-1}{1.5})^2}\ dx.$$\>gauss("qnormal(x,1,1.5)",2,5)


    0.248662156979

Mari kita bandingkan distribusi binomial dengan distribusi normal
dengan rata-rata dan deviasi yang sama. Fungsi invbindis()
menyelesaikan interpolasi linier antara nilai bilangan bulat. 


\>invbindis(0.95,1000,0.5), invnormaldis(0.95,500,0.5\*sqrt(1000))


    525.516721219
    526.007419394

Fungsi qdis() adalah densitas dari distribusi chi-kuadrat. Seperti
biasa, Euler memetakan vektor ke fungsi ini. Dengan demikian kita
mendapatkan plot semua distribusi chi-kuadrat dengan derajat 5 hingga
30 dengan mudah dengan cara berikut. 


\>plot2d("qchidis(x,(5:5:50)')",0,50):


![images/TugasAplikom8Kridhosari25030630108-016.png](images/TugasAplikom8Kridhosari25030630108-016.png)



Euler memiliki fungsi yang akurat untuk mengevaluasi distribusi. Mari
kita periksa chidis() dengan sebuah integral. 


Penamaan berusaha konsisten. Misalnya, 


* 
distribusi chi-kuadrat adalah chidis(), 

* 
fungsi invers adalah invchidis(), 

* 
Kerapatannya adalah qchidis(). 


Komplemen distribusi (ekor atas) adalah chicdis(). 


\>chidis(1.5,2), integrate("qchidis(x,2)",0,1.5)


    0.527633447259
    0.527633447259

# Discrete Distributions

Untuk mendefinisikan distribusi diskrit Anda sendiri, Anda dapat
menggunakan metode berikut. 


Pertama, kita atur fungsi distribusi.


\>wd = 0|((1:6)+[-0.01,0.01,0,0,0,0])/6


    [0,  0.165,  0.335,  0.5,  0.666667,  0.833333,  1]

Artinya adalah dengan probabilitas wd[i+1]-wd[i] kita menghasilkan
nilai acak i. 


Ini hampir merupakan distribusi yang seragam. Mari kita definisikan
generator bilangan acak untuk ini. Fungsi find(v,x) menemukan nilai x
dalam vektor v. Ini juga berlaku untuk vektor x.


\>function wrongdice (n,m) := find(wd,random(n,m))


Kesalahannya sangat halus sehingga kita hanya melihatnya pada banyak
iterasi.


\>columnsplot(getmultiplicities(1:6,wrongdice(1,1000000))):


![images/TugasAplikom8Kridhosari25030630108-017.png](images/TugasAplikom8Kridhosari25030630108-017.png)

Berikut adalah fungsi sederhana untuk memeriksa distribusi seragam
dari nilai 1...K dalam v. Kita menerima hasilnya, jika untuk semua
frekuensi


$$\left|f_i-\frac{1}{K}\right| < \frac{\delta}{\sqrt{n}}.$$\>function checkrandom (v, delta=1) ...


      K=max(v); n=cols(v);
      fr=getfrequencies(v,1:K);
      return max(fr/n-1/K)<delta/sqrt(n);
      endfunction
</pre>
Memang fungsi menolak distribusi seragam. 


\>checkrandom(wrongdice(1,1000000))


    0

Dan ia menerima generator acak bawaan. 


\>checkrandom(intrandom(1,1000000,6))


    1

Kita dapat menghitung distribusi binomial. Pertama ada binomialsum(),
yang mengembalikan probabilitas i atau kurang dari n percobaan. 


\>bindis(410,1000,0.4)


    0.751401349654

Fungsi Beta invers digunakan untuk menghitung interval kepercayaan
Clopper-Pearson untuk parameter p. Tingkat default adalah alfa. 


Arti interval ini adalah jika p berada di luar interval, hasil yang
diamati sebesar 410 dalam 1000 adalah hal yang jarang terjadi. 


\>clopperpearson(410,1000)


    [0.37932,  0.441212]

Perintah berikut adalah cara langsung untuk mendapatkan hasil di atas.
Namun untuk n besar, penjumlahan langsung tidak akurat dan lambat.


\>p=0.4; i=0:410; n=1000; sum(bin(n,i)\*p^i\*(1-p)^(n-i))


    0.751401349655

Ngomong-ngomong, invbinsum() menghitung invers dari binomialsum(). 


\>invbindis(0.75,1000,0.4)


    409.932733047

Dalam Bridge, kita mengasumsikan 5 kartu yang belum diselesaikan (dari
52) dalam dua tangan (26 kartu). Mari kita hitung probabilitas
distribusi yang lebih buruk dari 3:2 (misalnya 0:5, 1:4, 4:1 atau
5:0). 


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

# Plotting Data

Untuk memplot data, kami mencoba hasil pemilihan Jerman sejak 1990,
diukur dalam kursi.


\>BW := [ ...  
\>   1990,662,319,239,79,8,17; ...  
\>   1994,672,294,252,47,49,30; ...  
\>   1998,669,245,298,43,47,36; ...  
\>   2002,603,248,251,47,55,2; ...  
\>   2005,614,226,222,61,51,54; ...  
\>   2009,622,239,146,93,68,76; ...  
\>   2013,631,311,193,0,63,64];


Untuk partai-partai, kami menggunakan rangkaian nama.


\>P:=["CDU/CSU","SPD","FDP","Gr","Li"];




Mari kita cetak persentasenya dengan baik. 


Pertama kita ambil kolom yang diperlukan. Kolom 3 sampai 7 adalah
kursi masing-masing partai, dan kolom 2 adalah total kursi. kolom
adalah tahun pemilihan. 


\>BT:=BW[,3:7]; BT:=BT/sum(BT); YT:=BW[,1]';


Kemudian kita cetak statistik dalam bentuk tabel. Kita menggunakan
nama sebagai header kolom, dan tahun sebagai header untuk baris. Lebar
default untuk kolom adalah wc=10, tetapi kita lebih suka output yang
lebih padat. Kolom akan diperluas untuk label kolom, jika diperlukan.


\>writetable(BT\*100,wc=6,dc=0,\>fixed,labc=P,labr=YT)


           CDU/CSU   SPD   FDP    Gr    Li
      1990      48    36    12     1     3
      1994      44    38     7     7     4
      1998      37    45     6     7     5
      2002      41    42     8     9     0
      2005      37    36    10     8     9
      2009      38    23    15    11    12
      2013      49    31     0    10    10

Perkalian matriks berikut mengambil jumlah persentase dari dua partai
besar yang menunjukkan bahwa partai-partai kecil tersebut telah
mendapatkan rekaman di parlemen hingga tahun 2009. 


\>BT1:=(BT.[1;1;0;0;0])'\*100


    [84.29,  81.25,  81.1659,  82.7529,  72.9642,  61.8971,  79.8732]

Ada juga plot statistik sederhana. Kami menggunakannya untuk
menampilkan garis dan titik secara bersamaan. Alternatifnya adalah
memanggil plot2d dua kali dengan &gt;add.


\>statplot(YT,BT1,"b"):


![images/TugasAplikom8Kridhosari25030630108-019.png](images/TugasAplikom8Kridhosari25030630108-019.png)

Tentukan beberapa warna untuk setiap pihak. 


\>CP:=[rgb(0.5,0.5,0.5),red,yellow,green,rgb(0.8,0,0)];


Sekarang kita dapat memplot hasil pemilihan 2009 dan perubahan menjadi
satu plot menggunakan gambar. Kita dapat menambahkan vektor kolom ke
setiap plot. 


\>figure(2,1);  ...  
\>   figure(1); columnsplot(BW[6,3:7],P,color=CP); ...  
\>   figure(2); columnsplot(BW[6,3:7]-BW[5,3:7],P,color=CP);  ...  
\>   figure(0):


![images/TugasAplikom8Kridhosari25030630108-020.png](images/TugasAplikom8Kridhosari25030630108-020.png)

Plot data menggabungkan baris data statistik dalam satu plot.


\>J:=BW[,1]'; DP:=BW[,3:7]'; ...  
\>   dataplot(YT,BT',color=CP);  ...  
\>   labelbox(P,colors=CP,styles="[]",\>points,w=0.2,x=0.3,y=0.4):


![images/TugasAplikom8Kridhosari25030630108-021.png](images/TugasAplikom8Kridhosari25030630108-021.png)

Plot kolom 3D menampilkan baris data statistik dalam bentuk kolom.
Kami menyediakan label untuk baris dan kolom. Sudut adalah sudut
pandangan. 


\>columnsplot3d(BT,scols=P,srows=YT, ...  
\>     angle=30°,ccols=CP):


![images/TugasAplikom8Kridhosari25030630108-022.png](images/TugasAplikom8Kridhosari25030630108-022.png)

Representasi lain adalah plot mosaik. Perlu dicatat bahwa kolom-kolom
plot mewakili kolom matriks di sini. Karena panjang label CDU/CSU,
kita mengambil jendela yang lebih kecil dari biasanya. 


\>shrinkwindow(\>smaller);  ...  
\>   mosaicplot(BT',srows=YT,scols=P,color=CP,style="#"); ...  
\>   shrinkwindow():


![images/TugasAplikom8Kridhosari25030630108-023.png](images/TugasAplikom8Kridhosari25030630108-023.png)

Kita juga bisa membuat diagram pai. Karena hitam dan kuning membentuk
koalisi, kita mengurutkan ulang elemen-elemennya. 


\>i=[1,3,5,4,2]; piechart(BW[6,3:7][i],color=CP[i],lab=P[i]):


![images/TugasAplikom8Kridhosari25030630108-024.png](images/TugasAplikom8Kridhosari25030630108-024.png)

Ini adalah jenis plot lain. 


\>starplot(normal(1,10)+4,lab=1:10,\>rays):


![images/TugasAplikom8Kridhosari25030630108-025.png](images/TugasAplikom8Kridhosari25030630108-025.png)

Beberapa plot dalam plot2d baik untuk statika. Berikut adalah plot
impuls data acak, terdistribusi seragam dalam [0,1]. 


\>plot2d(makeimpulse(1:10,random(1,10)),\>bar):


![images/TugasAplikom8Kridhosari25030630108-026.png](images/TugasAplikom8Kridhosari25030630108-026.png)

Namun untuk data yang terdistribusi secara eksponensial, kita mungkin
memerlukan plot logaritmik.


\>logimpulseplot(1:10,-log(random(1,10))\*10):


![images/TugasAplikom8Kridhosari25030630108-027.png](images/TugasAplikom8Kridhosari25030630108-027.png)

Fungsi columnsplot() lebih mudah digunakan, karena hanya membutuhkan
vektor nilai. Selain itu, fungsi ini dapat mengatur labelnya ke apa
pun yang kita inginkan, sudah kita tunjukkan ini dalam tutorial ini. 


Berikut adalah aplikasi lain, di mana kita menghitung karakter dalam
sebuah kalimat dan memplot statistik. 


\>v=strtochar("the quick brown fox jumps over the lazy dog"); ...  
\>   w=ascii("a"):ascii("z"); x=getmultiplicities(w,v); ...  
\>   cw=[]; for k=w; cw=cw|char(k); end; ...  
\>   columnsplot(x,lab=cw,width=0.05):


![images/TugasAplikom8Kridhosari25030630108-028.png](images/TugasAplikom8Kridhosari25030630108-028.png)

Juga memungkinkan untuk mengatur sumbu secara manual.


\>n=10; p=0.4; i=0:n; x=bin(n,i)\*p^i\*(1-p)^(n-i); ...  
\>   columnsplot(x,lab=i,width=0.05,<frame,<grid); ...  
\>   yaxis(0,0:0.1:1,style="-\>",\>left); xaxis(0,style="."); ...  
\>   label("p",0,0.25), label("i",11,0); ...  
\>   textbox(["Binomial distribution","with p=0.4"]):


![images/TugasAplikom8Kridhosari25030630108-029.png](images/TugasAplikom8Kridhosari25030630108-029.png)

Berikut adalah cara untuk memplot frekuensi bilangan dalam vektor. 


Kita membuat vektor dengan bilangan acak bilangan bulat 1 sampai 6.


\>v:=intrandom(1,10,10)


    [8,  5,  8,  8,  6,  8,  8,  3,  5,  5]

Kemudian ekstrak angka unik dalam v. 


\>vu:=unique(v)


    [3,  5,  6,  8]

Dan plot frekuensi dalam plot kolom.


\>columnsplot(getmultiplicities(vu,v),lab=vu,style="/"):


![images/TugasAplikom8Kridhosari25030630108-030.png](images/TugasAplikom8Kridhosari25030630108-030.png)

Kami ingin menunjukkan fungsi untuk distribusi nilai secara empiris.


\>x=normal(1,20);


Fungsi empdist(x,vs) membutuhkan array nilai yang diurutkan. Jadi kita
harus mengurutkan x sebelum bisa menggunakannya.


\>xs=sort(x);


Kemudian kita memplot distribusi empiris dan beberapa batang densitas
ke dalam satu plot. Alih-alih plot bar untuk distribusi, kali ini kita
menggunakan plot sawtooth. 


\>figure(2,1); ...  
\>   figure(1); plot2d("empdist",-4,4;xs); ...  
\>   figure(2); plot2d(histo(x,v=-4:0.2:4,<bar));  ...  
\>   figure(0):


![images/TugasAplikom8Kridhosari25030630108-031.png](images/TugasAplikom8Kridhosari25030630108-031.png)

Plot sebar mudah dilakukan dalam Euler dengan plot titik biasa. Grafik
berikut menunjukkan bahwa X dan X+Y jelas berkorelasi positif.


\>x=normal(1,100); plot2d(x,x+rotright(x),\>points,style=".."):


![images/TugasAplikom8Kridhosari25030630108-032.png](images/TugasAplikom8Kridhosari25030630108-032.png)

Seringkali, kita ingin membandingkan dua sampel dengan distribusi yang
berbeda. Ini dapat dilakukan dengan plot kuantil-kuantil. 


Untuk tes, kita mencoba distribusi student-t dan distribusi
eksponensial. 


\>x=randt(1,1000,5); y=randnormal(1,1000,mean(x),dev(x)); ...  
\>   plot2d("x",r=6,style="--",yl="normal",xl="student-t",\>vertical); ...  
\>   plot2d(sort(x),sort(y),\>points,color=red,style="x",\>add):


![images/TugasAplikom8Kridhosari25030630108-033.png](images/TugasAplikom8Kridhosari25030630108-033.png)

Plot dengan jelas menunjukkan bahwa nilai distribusi normal cenderung
lebih kecil di ujung ekstrem. 


Jika kita memiliki dua distribusi dengan ukuran berbeda, kita dapat
memperluas yang lebih kecil atau mengecilkan yang lebih besar. Fungsi
berikut baik untuk keduanya. Fungsi ini mengambil nilai median dengan
persentase antara 0 dan 1.


\>function medianexpand (x,n) := median(x,p=linspace(0,1,n-1));


Mari kita bandingkan dua distribusi yang sama. 


\>x=random(1000); y=random(400); ...  
\>   plot2d("x",0,1,style="--"); ...  
\>   plot2d(sort(medianexpand(x,400)),sort(y),\>points,color=red,style="x",\>add):


![images/TugasAplikom8Kridhosari25030630108-034.png](images/TugasAplikom8Kridhosari25030630108-034.png)

# Regression and Correlation

Regresi linear dapat dilakukan dengan fungsi polyfit() atau berbagai
fungsi fit. 


Sebagai permulaan, kita menemukan garis regresi untuk data univariat
dengan polyfit(x,y,1). 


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

Kita ingin membandingkan kecocokan yang tidak berbobot dan yang
berbobot. Pertama, koefisien dari kecocokan linier. 


\>p=polyfit(x,y,1)


    [0.733333,  0.812121]

Sekarang koefisien dengan bobot yang menekankan nilai terakhir.


\>w &= "exp(-(x-10)^2/10)"; pw=polyfit(x,y,1,w=w(x))


    [4.71566,  0.38319]

Kami mengumpulkan semuanya dalam satu plot untuk titik dan garis
regresi, serta untuk bobot yang digunakan.


\>figure(2,1);  ...  
\>   figure(1); statplot(x,y,"b",xl="Regression"); ...  
\>     plot2d("evalpoly(x,p)",\>add,color=blue,style="--"); ...  
\>     plot2d("evalpoly(x,pw)",5,10,\>add,color=red,style="--"); ...  
\>   figure(2); plot2d(w,1,10,\>filled,style="/",fillcolor=red,xl=w); ...  
\>   figure(0):


![images/TugasAplikom8Kridhosari25030630108-035.png](images/TugasAplikom8Kridhosari25030630108-035.png)

Sebagai contoh lain, kami membaca survei siswa, usia mereka, usia
orang tua mereka, dan jumlah saudara dari sebuah berkas.


Tabel ini berisi "m" dan "f" di kolom kedua. Kami menggunakan variabel
tok2 untuk mengatur terjemahan yang tepat daripada membiarkan
readtable() mengumpulkan terjemahan.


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

Bagaimana usia saling bergantung? Kesan pertama berasal dari
scatterplot berpasangan.


\>scatterplots(tablecol(MS,3:5),hd[3:5]):


![images/TugasAplikom8Kridhosari25030630108-036.png](images/TugasAplikom8Kridhosari25030630108-036.png)

Jelas bahwa usia ayah dan ibu saling bergantung. Mari kita tentukan
dan plot garis regresi


\>cs:=MS[,4:5]'; ps:=polyfit(cs[1],cs[2],1)


    [17.3789,  0.740964]

Ini jelas merupakan model yang salah. Garis regresi adalah s=17+0,74t,
di mana t adalah usia ibu dan s adalah usia ayah. Perbedaan usia
mungkin sedikit bergantung pada usia, tapi tidak terlalu banyak.


Sebaliknya, kita menduga fungsi seperti s=a+t. Maka a adalah rata-rata
dari s-t. Ini adalah perbedaan usia rata-rata antara ayah dan ibu.


\>da:=mean(cs[2]-cs[1])


    3.65

Mari kita plot ini menjadi satu scatter plot.


\>plot2d(cs[1],cs[2],\>points);  ...  
\>   plot2d("evalpoly(x,ps)",color=red,style=".",\>add);  ...  
\>   plot2d("x+da",color=blue,\>add):


![images/TugasAplikom8Kridhosari25030630108-037.png](images/TugasAplikom8Kridhosari25030630108-037.png)

Berikut adalah plot kotak dari kedua zaman tersebut. Ini hanya
menunjukkan bahwa usia tersebut berbeda.


\>boxplot(cs,["mothers","fathers"]):


![images/TugasAplikom8Kridhosari25030630108-038.png](images/TugasAplikom8Kridhosari25030630108-038.png)

Menariknya, perbedaan median tidak sebesar perbedaan rata-rata.


\>median(cs[2])-median(cs[1])


    1.5

Koefisien korelasi menunjukkan korelasi positif.


\>correl(cs[1],cs[2])


    0.7588307236

Korelasi peringkat adalah ukuran untuk urutan yang sama di kedua
vektor. Korelasi ini juga cukup positif.


\>rankcorrel(cs[1],cs[2])


    0.758925292358

# Creating new Functions

Tentu saja, bahasa EMT dapat digunakan untuk memprogram fungsi baru.
Misalnya, kita mendefinisikan fungsi kemiringan.


$$\text{sk}(x) = \dfrac{\sqrt{n} \sum_i (x_i-m)^3}{\left(\sum_i (x_i-m)^2\right)^{3/2}}$$m adalah rata-rara dari x.


\>function skew (x:vector) ...


    m=mean(x);
    return sqrt(cols(x))*sum((x-m)^3)/(sum((x-m)^2))^(3/2);
    endfunction
</pre>
Seperti yang Anda lihat, kita dapat dengan mudah menggunakan bahasa
matriks untuk mendapatkan implementasi yang sangat singkat dan
efisien. Mari kita coba fungsi ini.


\>data=normal(20); skew(normal(10))


    -0.198710316203

Berikut adalah fungsi lain, yang disebut koefisien kemiringan Pearson.


\>function skew1 (x) := 3\*(mean(x)-median(x))/dev(x)

\>skew1(data)


    -0.0801873249135

# Monte Carlo Simulation

Euler dapat digunakan untuk mensimulasikan peristiwa acak. Kita sudah
melihat contoh sederhana di atas. Ini ada contoh lain, yang
mensimulasikan 1000 kali 3 lemparan dadu, dan meminta distribusi
jumlahnya


\>ds:=sum(intrandom(1000,3,6))';  fs=getmultiplicities(3:18,ds)


    [5,  17,  35,  44,  75,  97,  114,  116,  143,  116,  104,  53,  40,
    22,  13,  6]

Kita bisa merencanakan ini sekarang.


\>columnsplot(fs,lab=3:18):


![images/TugasAplikom8Kridhosari25030630108-040.png](images/TugasAplikom8Kridhosari25030630108-040.png)

Menentukan distribusi yang diharapkan tidaklah mudah. Kami menggunakan
rekursi lanjutan untuk ini.


Fungsi berikut menghitung jumlah cara bilangan k dapat
direpresentasikan sebagai jumlah dari n angka dalam rentang 1 hingga
m. Fungsi ini bekerja secara rekursif dengan cara yang jelas.


\>function map countways (k; n, m) ...


      if n==1 then return k>=1 && k<=m
      else
        sum=0; 
        loop 1 to m; sum=sum+countways(k-#,n-1,m); end;
        return sum;
      end;
    endfunction
</pre>
Berikut adalah hasil untuk tiga lemparan dadu.


\>countways(5:25,5,5)


    [1,  5,  15,  35,  70,  121,  185,  255,  320,  365,  381,  365,  320,
    255,  185,  121,  70,  35,  15,  5,  1]

\>cw=countways(3:18,3,6)


    [1,  3,  6,  10,  15,  21,  25,  27,  27,  25,  21,  15,  10,  6,  3,
    1]

Kita menambahkan nilai yang diharapkan ke plot.


\>plot2d(cw/6^3\*1000,\>add); plot2d(cw/6^3\*1000,\>points,\>add):


![images/TugasAplikom8Kridhosari25030630108-041.png](images/TugasAplikom8Kridhosari25030630108-041.png)

Untuk simulasi lain, deviasi nilai rata-rata dari n variabel acak
terdistribusi normal 0-1 adalah 1/sqrt(n).


\>longformat; 1/sqrt(10)


    0.316227766017

Mari kita cek ini dengan simulasi. Kita menghasilkan 10000 kali 10
vektor acak.


\>M=normal(10000,10); dev(mean(M)')


    0.319493614817

\>plot2d(mean(M)',\>distribution):


![images/TugasAplikom8Kridhosari25030630108-042.png](images/TugasAplikom8Kridhosari25030630108-042.png)

Median dari 10 angka acak terdistribusi normal 0-1 memiliki deviasi
yang lebih besar.


\>dev(median(M)')


    0.374460271535

Karena kita dapat dengan mudah menghasilkan random walk, kita dapat
mensimulasikan proses Wiener. Kita mengambil 1000 langkah dari 1000
proses. Kemudian kita memplot deviasi standar dan rata-rata dari
langkah ke-n dari proses-proses ini bersama dengan nilai harapan dalam
warna merah.


\>n=1000; m=1000; M=cumsum(normal(n,m)/sqrt(m)); ...  
\>   t=(1:n)/n; figure(2,1); ...  
\>   figure(1); plot2d(t,mean(M')'); plot2d(t,0,color=red,\>add); ...  
\>   figure(2); plot2d(t,dev(M')'); plot2d(t,sqrt(t),color=red,\>add); ...  
\>   figure(0):


![images/TugasAplikom8Kridhosari25030630108-043.png](images/TugasAplikom8Kridhosari25030630108-043.png)

# Tests

Tes adalah alat penting dalam statistik. Dalam Euler, banyak tes
diimplementasikan. Semua tes ini mengembalikan kesalahan yang kita
terima jika kita menolak hipotesis nol.


Sebagai contoh, kita menguji lemparan dadu untuk distribusi yang
seragam. Pada 600 lemparan, kita mendapatkan nilai-nilai berikut, yang
kita masukkan ke dalam uji chi-square.


\>chitest([90,103,114,101,103,89],dup(100,6)')


    0.498830517952

Uji chi-square juga memiliki mode, yang menggunakan simulasi Monte
Carlo untuk menguji statistik. Hasilnya seharusnya hampir sama.
Parameter &gt;p menafsirkan vektor y sebagai vektor probabilitas.


\>chitest([90,103,114,101,103,89],dup(1/6,6)',\>p,\>montecarlo)


    0.526

Kesalahan ini terlalu besar. Jadi kita tidak bisa menolak distribusi
seragam. Ini tidak membuktikan bahwa dadu kita adil. Tapi kita tidak
bisa menolak hipotesis kita.


Selanjutnya kita menghasilkan 1000 lemparan dadu menggunakan generator
angka acak, dan melakukan tes yang sama.


\>n=1000; t=random([1,n\*6]); chitest(count(t\*6,6),dup(n,6)')


    0.528028118442

Mari kita uji nilai rata-rata 100 dengan t-test.


\>s=200+normal([1,100])\*10; ...  
\>   ttest(mean(s),dev(s),100,200)


    0.0218365848476

Fungsi ttest() membutuhkan nilai rata-rata, deviasi, jumlah data, dan
nilai rata-rata yang akan diuji.


Sekarang mari kita periksa dua pengukuran untuk rata-rata yang sama.
Kita menolak hipotesis bahwa keduanya memiliki rata-rata yang sama,
jika hasilnya adalah &lt;0,05.


\>tcomparedata(normal(1,10),normal(1,10))


    0.38722000942

Jika kita menambahkan bias pada satu distribusi, kita akan mendapatkan
lebih banyak penolakan. Ulangi simulasi ini beberapa kali untuk
melihat efeknya.


\>tcomparedata(normal(1,10),normal(1,10)+2)


    5.60009101758e-07

Dalam contoh berikutnya, kita menghasilkan 20 lemparan dadu acak
sebanyak 100 kali dan menghitung yang ada di dalamnya. Harus ada
rata-rata 20/6=3,3 satu.


\>R=random(100,20); R=sum(R\*6<=1)'; mean(R)


    3.28

Sekarang kita bandingkan jumlah satu dengan distribusi binomial.
Pertama kita plot distribusi satu.


\>plot2d(R,distribution=max(R)+1,even=1,style="\\/"):


![images/TugasAplikom8Kridhosari25030630108-044.png](images/TugasAplikom8Kridhosari25030630108-044.png)

\>t=count(R,21);


Kemudian kita menghitung nilai harapan.


\>n=0:20; b=bin(20,n)\*(1/6)^n\*(5/6)^(20-n)\*100;


Kita harus mengumpulkan beberapa angka untuk mendapatkan kategori yang
cukup besar.


\>t1=sum(t[1:2])|t[3:7]|sum(t[8:21]); ...  
\>   b1=sum(b[1:2])|b[3:7]|sum(b[8:21]);


Uji chi-square menolak hipotesis bahwa distribusi kita adalah
distribusi binomial, jika hasilnya adalah &lt;0,05.


\>chitest(t1,b1)


    0.53921579764

Contoh berikut berisi hasil dua kelompok orang (misalnya laki-laki dan
perempuan) yang memilih satu dari enam partai.


\>A=[23,37,43,52,64,74;27,39,41,49,63,76];  ...  
\>     writetable(A,wc=6,labr=["m","f"],labc=1:6)


               1     2     3     4     5     6
         m    23    37    43    52    64    74
         f    27    39    41    49    63    76

Kami ingin menguji independensi suara dari jenis kelamin. Tes tabel
chi^2 melakukan ini. Hasilnya terlalu besar untuk menolak
independensi. Jadi kami tidak bisa mengatakan apakah pemungutan suara
bergantung pada jenis kelamin dari data ini.


\>tabletest(A)


    0.990701632326

Berikut adalah tabel yang diharapkan, jika kita mengasumsikan
frekuensi pemungutan suara yang diamati.


\>writetable(expectedtable(A),wc=6,dc=1,labr=["m","f"],labc=1:6)


               1     2     3     4     5     6
         m  24.9  37.9  41.9  50.3  63.3  74.7
         f  25.1  38.1  42.1  50.7  63.7  75.3

Kita dapat menghitung koefisien kontingensi yang telah dikoreksi.
Karena sangat dekat dengan 0, kita menyimpulkan bahwa pemungutan suara
tidak bergantung pada jenis kelamin.


\>contingency(A)


    0.0427225484717

# Some More Tests

Selanjutnya kita menggunakan analisis varians (F-test) untuk menguji
tiga sampel data yang terdistribusi normal dengan nilai rata-rata yang
sama. Metode ini disebut ANOVA (analisis varians). Dalam Euler, fungsi
varanalysis() digunakan.


\>x1=[109,111,98,119,91,118,109,99,115,109,94]; mean(x1),


    106.545454545

\>x2=[120,124,115,139,114,110,113,120,117]; mean(x2),


    119.111111111

\>x3=[120,112,115,110,105,134,105,130,121,111]; mean(x3)


    116.3

\>varanalysis(x1,x2,x3)


    0.0138048221371

Ini berarti, kita menolak hipotesis dengan nilai rata-rata yang sama.
Kita melakukan ini dengan probabilitas kesalahan sebesar 1,3%.


Ada juga uji median, yang menolak sampel data dengan distribusi
rata-rata berbeda yang menguji median sampel yang disatukan.


\>a=[56,66,68,49,61,53,45,58,54];

\>b=[72,81,51,73,69,78,59,67,65,71,68,71];

\>mediantest(a,b)


    0.0241724220052

Tes lain tentang kesetaraan adalah uji peringkat. Tes ini jauh lebih
tajam daripada tes median.


\>ranktest(a,b)


    0.00199969612469

Dalam contoh berikut, kedua distribusi memiliki rata-rata yang sama.


\>ranktest(random(1,100),random(1,50)\*3-1)


    0.129608141484

Sekarang mari kita coba mensimulasikan dua perlakuan a dan b yang
diterapkan pada orang yang berbeda.


\>a=[8.0,7.4,5.9,9.4,8.6,8.2,7.6,8.1,6.2,8.9];

\>b=[6.8,7.1,6.8,8.3,7.9,7.2,7.4,6.8,6.8,8.1];


Tes signum memutuskan, apakah a lebih baik daripada b.


\>signtest(a,b)


    0.0546875

Ini terlalu banyak kesalahan. Kita tidak bisa menolak bahwa a sama
baiknya dengan b.


Tes Wilcoxon lebih tajam daripada tes ini, tetapi bergantung pada
nilai kuantitatif dari perbedaannya.


\>wilcoxon(a,b)


    0.0296680599405

Mari kita coba dua tes lagi menggunakan seri yang dihasilkan.


\>wilcoxon(normal(1,20),normal(1,20)-1)


    0.0068706451766

\>wilcoxon(normal(1,20),normal(1,20))


    0.275145971064

# Random Numbers

Berikut adalah uji coba untuk generator bilangan acak. Euler
menggunakan generator yang sangat baik, jadi kita tidak perlu
mengharapkan masalah.


Pertama, kita menghasilkan sepuluh juta angka acak di [0,1].


\>n:=10000000; r:=random(1,n);


Selanjutnya kita hitung jarak antara dua angka kurang dari 0,05.


\>a:=0.05; d:=differences(nonzeros(r<a));


Akhirnya, kita plot jumlah kali setiap jarak terjadi, dan bandingkan
dengan nilai yang diharapkan.


\>m=getmultiplicities(1:100,d); plot2d(m); ...  
\>     plot2d("n\*(1-a)^(x-1)\*a^2",color=red,\>add):


![images/TugasAplikom8Kridhosari25030630108-045.png](images/TugasAplikom8Kridhosari25030630108-045.png)

Clear the data.


\>remvalue n;


# Introduction for Users of the R Project

Jelas, EMT tidak bersaing dengan R sebagai paket statistik. Namun, ada
banyak prosedur dan fungsi statistik yang tersedia dalam EMT juga.
Jadi EMT mungkin memenuhi kebutuhan dasar. Bagaimanapun, EMT
dilengkapi dengan paket numerik dan sistem aljabar komputer.


Buku catatan ini cocok untuk Anda jika Anda familiar dengan R, tetapi
perlu mengetahui perbedaan sintaks antara EMT dan R. Kami berusaha
memberikan gambaran umum tentang hal-hal yang jelas dan kurang jelas
yang perlu Anda ketahui. Selain itu, kami melihat cara untuk bertukar
data antara kedua sistem.


Perlu dicatat bahwa ini masih dalam proses pengembangan.


Moreover, we look at ways to exchange data between the two systems.


# Basic Syntax

Hal pertama yang Anda pelajari dalam R adalah membuat vektor. Dalam
EMT, perbedaan utamanya adalah operator : dapat mengambil ukuran
langkah. Selain itu, ia memiliki daya ikatan yang rendah.


\>n=10; 0:n/20:n-1


    [0,  0.5,  1,  1.5,  2,  2.5,  3,  3.5,  4,  4.5,  5,  5.5,  6,  6.5,
    7,  7.5,  8,  8.5,  9]

Fungsi c() tidak ada. Memungkinkan untuk menggunakan vektor untuk
menggabungkan benda-benda.


Contoh berikut, seperti banyak contoh lainnya, berasal dari
"Interoduction to R" yang disertakan dengan proyek R. Jika Anda
membaca PDF ini, Anda akan menemukan bahwa saya mengikuti jalurnya
dalam tutorial ini.


\>x=[10.4, 5.6, 3.1, 6.4, 21.7]; [x,0,x]


    [10.4,  5.6,  3.1,  6.4,  21.7,  0,  10.4,  5.6,  3.1,  6.4,  21.7]

Operator titik dua dengan ukuran langkah EMT digantikan oleh fungsi
seq() di R. Kita dapat menulis fungsi ini dalam EMT.


\>function seq(a,b,c) := a:b:c; ...  
\>   seq(0,-0.1,-1)


    [0,  -0.1,  -0.2,  -0.3,  -0.4,  -0.5,  -0.6,  -0.7,  -0.8,  -0.9,  -1]

Fungsi rep() dari R tidak ada dalam EMT. Untuk input vektor, bisa
ditulis sebagai berikut.


\>function rep(x:vector,n:index) := flatten(dup(x,n)); ...  
\>   rep(x,2)


    [10.4,  5.6,  3.1,  6.4,  21.7,  10.4,  5.6,  3.1,  6.4,  21.7]

Perlu dicatat bahwa "=" atau ":=" digunakan untuk penugasan. Operator
"-&gt;" digunakan untuk unit dalam EMT.


\>125km -\> " miles"


    77.6713990297 miles

Operator "&lt;-" untuk penugasan memang menyesatkan, dan bukan gambaran
yang baik tentang R. Berikut ini akan membandingkan a dan -4 dalam
EMT.


\>a=2; a<-4


    0

Di R, "a&lt;-4&lt;3" berfungsi, tapi "a&lt;-4&lt;-3" tidak. Saya juga mengalami
ambiguitas serupa di EMT, tapi mencoba menghilangkannya
perlahan-lahan.


EMT dan R memiliki vektor tipe boolean. Namun dalam EMT, angka 0 dan 1
digunakan untuk mewakili false dan true. Dalam R, nilai true dan false
tetap dapat digunakan dalam aritmetika biasa seperti dalam EMT.


\>x<5, %\*x


    [0,  0,  1,  0,  0]
    [0,  0,  3.1,  0,  0]

EMT melempar error atau menghasilkan NAN tergantung pada flag "error".


\>errors off; 0/0, isNAN(sqrt(-1)), errors on;


    NAN
    1

String sama di R dan EMT. Keduanya berada di lokal saat ini, bukan di
Unicode.


Di R terdapat paket untuk Unicode. Dalam EMT, sebuah string bisa
berupa string Unicode. String unicode dapat diterjemahkan ke encoding
lokal dan sebaliknya. Selain itu, u"..." dapat berisi entitas HTML.


\>u"&#169; Ren&eacut; Grothmann"


    Â© RenÃ© Grothmann

Berikut ini mungkin ditampilkan dengan benar di sistem Anda sebagai
huruf A dengan titik dan tanda hubung di atasnya. Itu tergantung pada
font yang Anda gunakan.


\>chartoutf([480])


    Ç 

Penggabungan string dilakukan dengan "+" atau "|". Dapat mencakup
angka, yang akan dicetak dalam format saat ini.


\>"pi = "+pi


    pi = 3.14159265359

# Indexing

Sebagian besar waktu, ini akan bekerja seperti dalam R.


Namun EMT akan menafsirkan indeks negatif dari belakang vektor,
sementara R menafsirkan x[n] sebagai x tanpa elemen ke-n.


\>x, x[1:3], x[-2]


    [10.4,  5.6,  3.1,  6.4,  21.7]
    [10.4,  5.6,  3.1]
    6.4

Perilaku R dapat dicapai dalam EMT dengan drop().


\>drop(x,2)


    [10.4,  3.1,  6.4,  21.7]

Vektor logis tidak diperlakukan berbeda sebagai indeks dalam EMT,
berbeda dengan R. Anda perlu mengekstrak elemen yang tidak nol
terlebih dahulu dalam EMT.


\>x, x\>5, x[nonzeros(x\>5)]


    [10.4,  5.6,  3.1,  6.4,  21.7]
    [1,  1,  0,  1,  1]
    [10.4,  5.6,  6.4,  21.7]

Sama seperti pada R, vektor indeks dapat mengandung pengulangan.


\>x[[1,2,2,1]]


    [10.4,  5.6,  5.6,  10.4]

Namun nama indeks tidak mungkin dilakukan dalam EMT. Untuk paket
statistik, hal ini sering kali diperlukan untuk memudahkan akses ke
elemen vektor.


Untuk meniru perilaku ini, kita dapat mendefinisikan fungsi sebagai
berikut.


\>function sel (v,i,s) := v[indexof(s,i)]; ...  
\>   s=["first","second","third","fourth"]; sel(x,["first","third"],s)


    
    Trying to overwrite protected function sel!
    Error in:
    function sel (v,i,s) := v[indexof(s,i)]; ... ...
                 ^
    [10.4,  3.1]

# Data Types

EMT memiliki lebih banyak tipe data tetap daripada R. Jelas, dalam R
terdapat vektor yang tumbuh. Anda dapat mengatur vektor numerik kosong
v dan memberikan nilai pada elemen v[17]. Ini tidak mungkin dilakukan
dalam EMT.


Berikut ini agak tidak efisien.


\>v=[]; for i=1 to 10000; v=v|i; end;


EMT sekarang akan membangun vektor dengan v dan i yang ditambahkan
pada tumpukan dan menyalin vektor itu kembali ke variabel global v.


Yang lebih efisien mendefinisikan vektor.


\>v=zeros(10000); for i=1 to 10000; v[i]=i; end;


Untuk mengubah tipe tanggal di EMT, Anda dapat menggunakan fungsi
seperti complex().


\>complex(1:4)


    [ 1+0i ,  2+0i ,  3+0i ,  4+0i  ]

Konversi ke string hanya memungkinkan untuk tipe data elementer.
Format saat ini digunakan untuk konkatenasi string sederhana. Namun
ada fungsi seperti print() atau frac().


Untuk vektor, Anda bisa dengan mudah menulis fungsi Anda sendiri.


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

Untuk komunikasi dengan Maxima, terdapat fungsi convertmxm(), yang
juga dapat digunakan untuk memformat vektor output.


\>convertmxm(1:10)


    [1,2,3,4,5,6,7,8,9,10]

Untuk Latex, perintah tex dapat digunakan untuk memperoleh perintah
Latex.


\>tex(&[1,2,3])


    \left[ 1 , 2 , 3 \right] 

# Factors and Tables

Dalam pengantar R terdapat contoh dengan yang disebut faktor-faktor.
Berikut adalah daftar wilayah dari 30 negara bagian.


\>austates = ["tas", "sa", "qld", "nsw", "nsw", "nt", "wa", "wa", ...  
\>   "qld", "vic", "nsw", "vic", "qld", "qld", "sa", "tas", ...  
\>   "sa", "nt", "wa", "vic", "qld", "nsw", "nsw", "wa", ...  
\>   "sa", "act", "nsw", "vic", "vic", "act"];


Asumsikan, kita memiliki pendapatan yang sesuai di setiap negara
bagian.


\>incomes = [60, 49, 40, 61, 64, 60, 59, 54, 62, 69, 70, 42, 56, ...  
\>   61, 61, 61, 58, 51, 48, 65, 49, 49, 41, 48, 52, 46, ...  
\>   59, 46, 58, 43];


Sekarang, kita ingin menghitung rata-rata pendapatan di wilayah.
Sebagai program statistik, R memiliki faktor() dan tappy() untuk ini.


EMT dapat melakukannya dengan menemukan indeks wilayah dalam daftar
wilayah yang unik.


\>auterr=sort(unique(austates)); f=indexofsorted(auterr,austates)


    [6,  5,  4,  2,  2,  3,  8,  8,  4,  7,  2,  7,  4,  4,  5,  6,  5,  3,
    8,  7,  4,  2,  2,  8,  5,  1,  2,  7,  7,  1]

Pada titik itu, kita bisa menulis fungsi loop kita sendiri untuk
melakukan sesuatu hanya untuk satu faktor. Atau kita bisa meniru
fungsi tapply() dengan cara berikut.


\>function map tappl (i; f$:call, cat, x) ...


    u=sort(unique(cat));
    f=indexof(u,cat);
    return f$(x[nonzeros(f==indexof(u,i))]);
    endfunction
</pre>
Ini agak tidak efisien, karena menghitung wilayah unik untuk setiap i,
tetapi berfungsi.


\>tappl(auterr,"mean",austates,incomes)


    [44.5,  57.3333333333,  55.5,  53.6,  55,  60.5,  56,  52.25]

Perlu dicatat bahwa ini bekerja untuk setiap vektor wilayah.


\>tappl(["act","nsw"],"mean",austates,incomes)


    [44.5,  57.3333333333]

Sekarang, paket statistik EMT mendefinisikan tabel sama seperti pada
R. Fungsi readtable() dan writetable() dapat digunakan untuk input dan
output.


Jadi kita bisa mencetak rata-rata pendapatan negara bagian di wilayah
tersebut dengan cara yang ramah.


\>writetable(tappl(auterr,"mean",austates,incomes),labc=auterr,wc=7)


        act    nsw     nt    qld     sa    tas    vic     wa
       44.5  57.33   55.5   53.6     55   60.5     56  52.25

Kita juga bisa mencoba meniru perilaku R secara menyeluruh.


Faktor-faktor tersebut harus jelas disimpan dalam kumpulan dengan tipe
dan kategori (negara bagian dan wilayah dalam contoh kita). Untuk EMT,
kita menambahkan indeks yang sudah dihitung sebelumnya.


\>function makef (t) ...


    ## Factor data
    ## Returns a collection with data t, unique data, indices.
    ## See: tapply
    u=sort(unique(t));
    return {{t,u,indexofsorted(u,t)}};
    endfunction
</pre>
\>statef=makef(austates);


Sekarang elemen ketiga dari koleksi akan berisi indeks-indeks
tersebut.


\>statef[3]


    [6,  5,  4,  2,  2,  3,  8,  8,  4,  7,  2,  7,  4,  4,  5,  6,  5,  3,
    8,  7,  4,  2,  2,  8,  5,  1,  2,  7,  7,  1]

Sekarang kita dapat meniru tapply() dengan cara berikut. Tabel akan
mengembalikan sebagai kumpulan data tabel dan judul kolom.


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
Kami tidak menambahkan banyak pemeriksaan tipe di sini. Satu-satunya
tindakan pencegahan berkaitan dengan kategori (faktor) tanpa data.
Namun, harus diperiksa panjang t yang benar dan kebenaran koleksi tf.


Tabel ini dapat dicetak sebagai tabel dengan writetable().


\>writetable(tapply(incomes,statef,"mean"),wc=7)


        act    nsw     nt    qld     sa    tas    vic     wa
       44.5  57.33   55.5   53.6     55   60.5     56  52.25

# Arrays

EMT hanya memiliki dua dimensi untuk array. Tipe data ini disebut
matriks. Namun, akan mudah untuk menulis fungsi untuk dimensi yang
lebih tinggi atau perpustakaan C untuk ini. 


R memiliki lebih dari dua dimensi. Dalam are array adalah vektor
dengan medan dimensi. 


Dalam EMT, vektor adalah matriks dengan satu baris. Dapat dibuat
menjadi matriks dengan redim().


\>shortformat; X=redim(1:20,4,5)


            1         2         3         4         5 
            6         7         8         9        10 
           11        12        13        14        15 
           16        17        18        19        20 

Ekstraksi baris dan kolom, atau sub-matriks, mirip dengan R.


\>X[,2:3]


            2         3 
            7         8 
           12        13 
           17        18 

Namun, dalam R dimungkinkan untuk menetapkan daftar indeks spesifik
vektor ke suatu nilai. Hal yang sama hanya mungkin dilakukan dalam EMT
dengan sebuah loop.


\>function setmatrixvalue (M, i, j, v) ...


    loop 1 to max(length(i),length(j),length(v))
       M[i{#},j{#}] = v{#};
    end;
    endfunction
</pre>
Kami mendemonstrasikan ini untuk menunjukkan bahwa matriks diteruskan
melalui referensi di EMT. Jika Anda tidak ingin mengubah matriks asli
M, Anda perlu menyalinnya di fungsi.


\>setmatrixvalue(X,1:3,3:-1:1,0); X,


            1         2         0         4         5 
            6         0         8         9        10 
            0        12        13        14        15 
           16        17        18        19        20 

Produk luar dalam EMT hanya dapat dilakukan antar vektor. Ini otomatis
karena bahasa matriks. Satu vektor harus berupa vektor kolom dan yang
lain vektor baris.


\>(1:5)\*(1:5)'


            1         2         3         4         5 
            2         4         6         8        10 
            3         6         9        12        15 
            4         8        12        16        20 
            5        10        15        20        25 

Dalam PDF pengantar untuk R terdapat contoh yang menghitung distribusi
ab-cd untuk a,b,c,d yang dipilih secara acak dari 0 hingga n. Solusi
dalam R adalah membentuk matriks 4-dimensi dan menjalankan table() di
atasnya. 


Tentu saja, ini bisa dicapai dengan loop. Tapi loop tidak efektif di
EMT atau R. Di EMT, kita bisa menulis loop di C dan itu solusi
tercepat.


Tapi kita ingin meniru perilaku R. Untuk ini, kita perlu meratakan
perkalian ab dan membuat matriks ab-cd


\>a=0:6; b=a'; p=flatten(a\*b); q=flatten(p-p'); ...  
\>   u=sort(unique(q)); f=getmultiplicities(u,q); ...  
\>   statplot(u,f,"h"):


![images/TugasAplikom8Kridhosari25030630108-046.png](images/TugasAplikom8Kridhosari25030630108-046.png)

Selain multiplicity yang tepat, EMT dapat menghitung frekuensi dalam
vektor.


\>getfrequencies(q,-50:10:50)


    [0,  23,  132,  316,  602,  801,  333,  141,  53,  0]

Cara paling mudah untuk memetakan ini sebagai distribusi adalah
sebagai berikut.


\>plot2d(q,distribution=11):


![images/TugasAplikom8Kridhosari25030630108-047.png](images/TugasAplikom8Kridhosari25030630108-047.png)

Namun juga memungkinkan untuk menghitung jumlah pada interval yang
dipilih sebelumnya. Tentu saja, berikut ini menggunakan
getfrequencies() secara internal.


Karena fungsi histo() mengembalikan frekuensi, kita perlu menskalakan
frekuensi tersebut sehingga integral di bawah grafik batang adalah 1.


\>{x,y}=histo(q,v=-55:10:55); y=y/sum(y)/differences(x); ...  
\>   plot2d(x,y,\>bar,style="/"):


![images/TugasAplikom8Kridhosari25030630108-048.png](images/TugasAplikom8Kridhosari25030630108-048.png)

# Lists

EMT memiliki dua jenis daftar. Satu adalah daftar global yang dapat
diubah, dan yang lainnya adalah tipe daftar yang tidak dapat diubah.
Kami tidak peduli dengan daftar global di sini.


Tipe daftar yang tidak dapat diubah disebut koleksi dalam EMT. Ia
berperilaku seperti struktur dalam C, tetapi elemen-elemennya hanya
diberi nomor dan tidak diberi nama.


\>L={{"Fred","Flintstone",40,[1990,1992]}}


    Fred
    Flintstone
    40
    [1990,  1992]

Saat ini elemen-elemen tersebut belum memiliki nama, meskipun nama
dapat diatur untuk tujuan khusus. Mereka diakses melalui angka.


\>(L[4])[2]


    1992

# File Input and Output (Reading and Writing Data)

Anda sering ingin mengimpor matriks data dari sumber lain ke EMT.
Tutorial ini menjelaskan banyak cara untuk mencapainya. Fungsi
sederhana adalah writematrix() dan readmatrix().


Mari kita tunjukkan cara membaca dan menulis vektor real ke sebuah
file.


\>a=random(1,100); mean(a), dev(a),


    0.49815
    0.28037

Untuk menulis data ke sebuah file, kita menggunakan fungsi
writematrix().


Karena pengenalan ini kemungkinan besar berada di direktori di mana
pengguna tidak memiliki akses tulis, kita menulis data ke direktori
utama pengguna. Untuk notebook sendiri, ini tidak diperlukan, karena
file data akan ditulis ke direktori yang sama.


\>filename="test.dat";


Sekarang kita tulis vektor kolom a' ke file. Ini menghasilkan satu
angka di setiap baris file.


\>writematrix(a',filename);


Untuk membaca data, kami menggunakan readmatrix().


\>a=readmatrix(filename)';


Dan hapus file tersebut.


\>fileremove(filename);

\>mean(a), dev(a),


    0.49815
    0.28037

Fungsi writematrix() atau writetable() dapat dikonfigurasi untuk
bahasa lain.


Misalnya, jika Anda memiliki sistem Indonesia (titik desimal dengan
koma), Excel Anda membutuhkan nilai dengan koma desimal yang
dipisahkan dengan titik koma dalam file csv (default adalah nilai
dipisahkan koma). File berikut "test.csv" seharusnya muncul di folder
Anda yang ada.


\>filename="test.csv"; ...  
\>   writematrix(random(5,3),file=filename,separator=",");


Sekarang Anda dapat membuka file ini langsung dengan Excel Indonesia.


\>fileremove(filename);


Kadang-kadang kita memiliki string dengan token seperti berikut.


\>s1:="f m m f m m m f f f m m f";  ...  
\>   s2:="f f f m m f f";


Untuk mentokenisasi ini, kita mendefinisikan vektor token.


\>tok:=["f","m"]


    f
    m

Kemudian kita bisa menghitung berapa kali setiap token muncul dalam
string, dan memasukkan hasilnya ke dalam tabel.


\>M:=getmultiplicities(tok,strtokens(s1))\_ ...  
\>     getmultiplicities(tok,strtokens(s2));


Tulis tabel dengan header token.


\>writetable(M,labc=tok,labr=1:2,wc=8)


                   f       m
           1       6       7
           2       5       2

Untuk statika, EMT bisa membaca dan menulis tabel.


\>file="test.dat"; open(file,"w"); ...  
\>   writeln("A,B,C"); writematrix(random(3,3)); ...  
\>   close();


Berkasnya terlihat seperti ini.


\>printfile(file)


    A,B,C
    0.7003664386138074,0.1875530821001213,0.3262339279660414
    0.5926249243193858,0.1522927283984059,0.368140583062521
    0.8065535209872989,0.7265910840408142,0.7332619844597152
    

Fungsi readtable() dalam bentuk paling sederhana dapat membaca ini dan
mengembalikan kumpulan nilai dan baris judul.


\>L=readtable(file,\>list);


Koleksi ini dapat dicetak dengan writetable() ke buku catatan, atau ke
sebuah file.


\>writetable(L,wc=10,dc=5)


             A         B         C
       0.70037   0.18755   0.32623
       0.59262   0.15229   0.36814
       0.80655   0.72659   0.73326

Matriks nilai adalah elemen pertama dari L. Perlu dicatat bahwa mean()
dalam EMT menghitung nilai rata-rata baris dalam sebuah matriks.


\>mean(L[1])


      0.40472 
      0.37102 
      0.75547 

# CSV Files

Pertama, mari kita tulis matriks ke dalam sebuah file. Untuk output,
kita menghasilkan file di direktori kerja saat ini.


\>file="test.csv";  ...  
\>   M=random(3,3); writematrix(M,file);


Berikut adalah isi file ini.


\>printfile(file)


    0.8221197733097619,0.821531098722547,0.7771240608094004
    0.8482947121863489,0.3237767724883862,0.6501422353377985
    0.1482301827518109,0.3297459716109594,0.6261901074210923
    

CVS ini dapat dibuka di sistem Inggris ke Excel dengan klik dua kali.
Jika Anda mendapatkan file seperti itu di sistem Jerman, Anda perlu
mengimpor data ke Excel dengan mengurus titik desimal.


Tapi titik desimal juga merupakan format default untuk EMT. Anda bisa
membaca matriks dari file dengan readmatrix().


\>readmatrix(file)


      0.82212   0.82153   0.77712 
      0.84829   0.32378   0.65014 
      0.14823   0.32975   0.62619 

Dimungkinkan untuk menulis beberapa matriks ke satu file. Perintah
open() dapat membuka file untuk menulis dengan parameter "w".
Default-nya adalah "r" untuk membaca.


\>open(file,"w"); writematrix(M); writematrix(M'); close();


Matriks-matriks tersebut dipisahkan oleh satu baris kosong. Untuk
membaca matriks, buka file dan panggil readmatrix() beberapa kali.


\>open(file); A=readmatrix(); B=readmatrix(); A==B, close();


            1         0         0 
            0         1         0 
            0         0         1 

Di Excel atau spreadsheet serupa, Anda dapat mengekspor matriks
sebagai CSV (nilai dipisahkan koma). Di Excel 2007, gunakan "save as"
dan "other formats", lalu pilih "CSV". Pastikan tabel saat ini hanya
berisi data yang ingin Anda ekspor.


Berikut contohnya.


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

Seperti yang Anda lihat, sistem Jerman saya menggunakan titik koma
sebagai pemisah dan koma desimal. Anda bisa mengubah ini di pengaturan
sistem atau di Excel, tapi tidak wajib untuk membaca matriks ke EMT.


Cara termudah untuk membaca ini ke Euler adalah readmatrix(). Semua
koma diganti dengan titik-titik dengan parameter tersebut


&gt;koma. Untuk CSV bahasa Inggris, cukup hilangkan parameter ini.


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

Mari kita rencanakan ini.


\>plot2d(M'[1],M'[2:3],\>points,color=[red,green]'):


![images/TugasAplikom8Kridhosari25030630108-049.png](images/TugasAplikom8Kridhosari25030630108-049.png)

Ada cara yang lebih sederhana untuk membaca data dari sebuah file.
Anda dapat membuka file dan membaca angka-angka baris demi baris.
Fungsi getvectorline() akan membaca angka dari satu baris data. Secara
default, ia mengharapkan titik desimal. Namun ia juga dapat
menggunakan koma desimal, jika Anda memanggil setdecimaldot(",")
sebelum menggunakan fungsi ini.


Fungsi berikut adalah contoh untuk ini. Fungsi ini akan berhenti di
akhir file atau baris kosong.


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

Juga akan memungkinkan untuk membaca semua angka dalam file tersebut
dengan getvector().


\>open(file); v=getvector(10000); close(); redim(v[1:9],3,3)


      0.82212   0.82153   0.77712 
      0.84829   0.32378   0.65014 
      0.14823   0.32975   0.62619 

Dengan demikian, sangat mudah untuk menyimpan vektor nilai, satu nilai
di setiap baris dan membaca kembali vektor tersebut.


\>v=random(1000); mean(v)


    0.50303

\>writematrix(v',file); mean(readmatrix(file)')


    0.50303

# Using Tables

Tabel dapat digunakan untuk membaca atau menulis data numerik. Sebagai
contoh, kami menulis tabel dengan header baris dan kolom ke sebuah
file.


\>file="test.tab"; M=random(3,3);  ...  
\>   open(file,"w");  ...  
\>   writetable(M,separator=",",labc=["one","two","three"]);  ...  
\>   close(); ...  
\>   printfile(file)


    one,two,three
          0.09,      0.39,      0.86
          0.39,      0.86,      0.71
           0.2,      0.02,      0.83

Ini dapat diimpor ke Excel.


Untuk membaca file di EMT, kami menggunakan readtable().


\>{M,headings}=readtable(file,\>clabs); ...  
\>   writetable(M,labc=headings)


           one       two     three
          0.09      0.39      0.86
          0.39      0.86      0.71
           0.2      0.02      0.83

# Analyzing a Line

Anda bahkan bisa mengevaluasi setiap baris secara manual. Misalkan,
kita memiliki satu baris dengan format berikut.


\>line="2020-11-03,Tue,1'114.05"


    2020-11-03,Tue,1'114.05

Pertama, kita bisa tokenisasi garisnya.


\>vt=strtokens(line)


    2020-11-03
    Tue
    1'114.05

Kemudian kita dapat mengevaluasi setiap elemen garis menggunakan
evaluasi yang sesuai.


\>day(vt[1]),  ...  
\>   indexof(["mon","tue","wed","thu","fri","sat","sun"],tolower(vt[2])),  ...  
\>   strrepl(vt[3],"'","")()


    7.3816e+05
    2
    1114

Dengan menggunakan ekspresi reguler, hampir semua informasi dari satu
baris data dapat diekstrak. Misalkan kita memiliki baris berikut dalam
sebuah dokumen HTML.


\>line="<tr\><td\>1145.45</td\><td\>5.6</td\><td\>-4.5</td\><tr\>"


    &lt;tr&gt;&lt;td&gt;1145.45&lt;/td&gt;&lt;td&gt;5.6&lt;/td&gt;&lt;td&gt;-4.5&lt;/td&gt;&lt;tr&gt;

Untuk mengekstrak ini, kita menggunakan ekspresi reguler, yang mencari


* 
  a closing bracket &gt;,

* 
  any string not containing brackets with a sub-match "(...)",

* 
  an opening and a closing bracket using the shortest solution,

* 
  again any string not containing brackets,

* 
  and an opening bracket &lt;.


Ekspresi reguler memang agak sulit dipelajari tapi sangat kuat


\>{pos,s,vt}=strxfind(line,"\>([^<\>]+)<.+?\>([^<\>]+)<");


Hasilnya adalah posisi kecocokan, string yang cocok, dan vektor string
untuk sub-match.


\>for k=1:length(vt); vt[k](), end;


    1145.5
    5.6

Berikut adalah fungsi yang membaca semua item numerik antara &lt;td&gt; dan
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

Sebuah situs web atau file dengan URL dapat dibuka di EMT dan dapat
dibaca baris demi baris.


Dalam contoh, kita membaca versi saat ini dari situs EMT. Kita
menggunakan ekspresi reguler untuk memindai "Version


..." dalam sebuah judul.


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

Anda dapat menulis variabel dalam bentuk definisi Euler ke file atau
ke baris perintah.


\>writevar(pi,"mypi");


    mypi = 3.141592653589793;

Untuk pengujian, kami menghasilkan file Euler di direktori kerja EMT.


\>file="test.e"; ...  
\>   writevar(random(2,2),"M",file); ...  
\>   printfile(file,3)


    M = [ ..
    0.5991820585590205, 0.7960280262224293;
    0.5167243983231363, 0.2996684599070898];

Sekarang kita bisa memuat file. Itu akan mendefinisikan matriks M.


\>load(file); show M,


    M = 
      0.59918   0.79603 
      0.51672   0.29967 

Ngomong-ngomong, jika writevar() digunakan pada sebuah variabel, maka
definisi variabel akan dicetak dengan nama variabel tersebut.


\>writevar(M); writevar(inch$)


    M = [ ..
    0.5991820585590205, 0.7960280262224293;
    0.5167243983231363, 0.2996684599070898];
    inch$ = 0.0254;

Kita juga dapat membuka file baru atau menambahkan ke file yang sudah
ada. Dalam contoh kita menambahkan ke file yang sebelumnya telah
dibuat.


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

Untuk menghapus file apa pun, gunakan fileremove().


\>fileremove(file);


Vektor baris dalam file tidak memerlukan koma, jika setiap angka
berada di baris baru. Mari kita buat file seperti itu, menulis setiap
baris satu per satu dengan writeln().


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

# Analisis Data Tambahan dengan EMT

Bagian ini menganalisis tujuh berkas data yang disertakan bersama
notebook: excel-data.csv, sample.csv, table.dat, table1.dat, test.csv,
dan test.dat.


## 1. Tren waktu dan pertumbuhan pada excel-data.csv

Data berisi 11 pengamatan untuk waktu 0 sampai 10 dan dua seri nilai.
Analisis deret waktu dimulai dengan membuat grafik, lalu menghitung
perubahan dari satu periode ke periode berikutnya. Pertumbuhan relatif
dihitung sebagai 100*(nilai_baru/nilai_lama-1). Korelasi yang tinggi
antara dua seri tidak selalu berarti satu seri menyebabkan seri lain:
kedua seri dapat berkorelasi hanya karena sama-sama meningkat terhadap
waktu.


\>E=readmatrix("excel-data.csv",\>comma); ...  
\>   x=E[,1]'; A=E[,2]'; B=E[,3]'; ...  
\>   mean(A), dev(A), mean(B), dev(B), correl(A,B)


    1300.1
    215.04
    1454.1
    335.86
    0.99962

Plot kedua seri pada sumbu yang sama untuk membandingkan tren dan
skala.


\>plot2d(x,A,style="-",color=blue,xl="Waktu",yl="Nilai"); ...  
\>   plot2d(x,B,style="-",color=red,\>add):


![images/TugasAplikom8Kridhosari25030630108-050.png](images/TugasAplikom8Kridhosari25030630108-050.png)

Nilai pertama dan terakhir, serta persentase perubahan tiap periode:


\>A[1], A[11], 100\*(A[2:11]/A[1:10]-1), ...  
\>   B[1], B[11], 100\*(B[2:11]/B[1:10]-1)


    1000
    1648.7
    [5.1271,  5.1271,  5.1271,  5.1271,  5.1271,  5.1271,  5.1271,  5.1271,
    5.1271,  5.1271]
    1000
    2013.8
    [7.2508,  7.2508,  7.2508,  7.2508,  7.2508,  7.2508,  7.2508,  7.2508,
    7.2508,  7.2508]

Bandingkan keunggulan relatif Seri B terhadap Seri A sepanjang waktu.


\>B/A, B[11]/A[11], 100\*(B[11]/A[11]-1)


    [1,  1.0202,  1.0408,  1.0618,  1.0833,  1.1052,  1.1275,  1.1503,
    1.1735,  1.1972,  1.2214]
    1.2214
    22.14

Regresi linear pada log(nilai) menguji pola pertumbuhan eksponensial.
Jika log(nilai)=a+b*waktu, taksiran laju pertumbuhan per periode
adalah 100*(exp(b)-1) persen.


\>pA=polyfit(x,log(A),1); pB=polyfit(x,log(B),1); ...  
\>   100\*(exp(pA[2])-1), 100\*(exp(pB[2])-1)


    5.1271
    7.2508

Hasil dan interpretasi: - Seri A meningkat dari 1000 menjadi sekitar
1648.72; rata-ratanya   1300.14 dan simpangan bakunya 215.04. - Seri B
meningkat dari 1000 menjadi sekitar 2013.75; rata-ratanya   1454.09
dan simpangan bakunya 335.86. - Setiap periode Seri A tumbuh sekitar
5%, sedangkan Seri B sekitar 7%.   Pola ini cocok dengan pertumbuhan
eksponensial. - Kedua seri berawal pada 1000, tetapi di akhir Seri B
sekitar 1.221 kali   Seri A, atau 22.14% lebih tinggi. Selisih nominal
akhirnya 365.03. - Korelasi kedua seri sekitar 0.9996. Karena keduanya
meningkat bersama   waktu, korelasi ini bukan bukti hubungan
sebab-akibat.


## 2. Nilai akademik dan kelompok siswa pada sample.csv**

Berkas ini memiliki 200 siswa dan kolom female, read, write, math,
hon, serta femalexmath. Variabel female dan hon adalah indikator 0/1;
skor lainnya bersifat numerik. Rata-rata menggambarkan pusat data,
simpangan baku menggambarkan sebarannya, dan korelasi Pearson
menggambarkan keeratan hubungan linear dua skor. Perbandingan kelompok
bersifat deskriptif dan tidak membuktikan bahwa gender menyebabkan
perbedaan nilai.


\>{S,sh}=readtable("sample.csv"); ...  
\>  
Ekstrak kolom sebagai vektor; correl() tidak menerima matriks satu
kolom.


\>femaleS=tablecol(S,1); readS=tablecol(S,2); ...  
\>   writeS=tablecol(S,3); mathS=tablecol(S,4); honorsS=tablecol(S,5); ...  
\>   mean(readS), dev(readS), mean(writeS), dev(writeS), ...  
\>   mean(mathS), dev(mathS)


    52.23
    10.253
    52.775
    9.4786
    52.645
    9.3684

\>i0=nonzeros(femaleS==0); i1=nonzeros(femaleS==1); ...  
\>   length(i0), length(i1), ...  
\>   mean(readS[i0]), mean(readS[i1]), ...  
\>   mean(writeS[i0]), mean(writeS[i1]), ...  
\>   mean(mathS[i0]), mean(mathS[i1])


    91
    109
    52.824
    51.734
    50.121
    54.991
    52.945
    52.394

Korelasi antarskor dan proporsi penerima honors:


\>correl(readS,writeS), correl(readS,mathS), ...  
\>   correl(writeS,mathS), mean(honorsS)


    0.59678
    0.66228
    0.61745
    0.245

Bandingkan skor siswa yang menerima honors (1) dengan yang tidak (0).


\>ih=nonzeros(honorsS==1); inh=nonzeros(honorsS==0); ...  
\>   mean(readS[ih]), mean(writeS[ih]), mean(mathS[ih]), ...  
\>   mean(readS[inh]), mean(writeS[inh]), mean(mathS[inh]), ...  
\>   mean(readS[ih])-mean(readS[inh]), ...  
\>   mean(writeS[ih])-mean(writeS[inh]), ...  
\>   mean(mathS[ih])-mean(mathS[inh])


    60.184
    63.694
    60.939
    49.649
    49.232
    49.954
    10.535
    14.462
    10.985

Boxplot membandingkan pusat, rentang antarkuartil, dan pencilan skor.


\>scoreMatrix=tablecol(S,[2,3,4]); ...  
\>   boxplot(scoreMatrix',["Membaca","Menulis","Matematika"]):


    Need real vector and real quantile for quantile
    quartiles:
        v[i,2]=quantile(w[1:k1],50%);
    Try "trace errors" to inspect local variables after errors.
    boxplot:
        x=quartiles(data,outliers);

Diagram pencar berpasangan membantu melihat asosiasi antarbidang
studi.


\>scatterplots(scoreMatrix,["Membaca","Menulis","Matematika"]):


![images/TugasAplikom8Kridhosari25030630108-051.png](images/TugasAplikom8Kridhosari25030630108-051.png)

Tabulasi silang dapat dipakai untuk menguji hubungan dua variabel
kategori.


\> 

\>{uf,uh,C}=getstatistics(femaleS,honorsS); ...  
\>   writetable(C,labr=uf,labc=uh); tabletest(C)


                       0         1
             0        74        17
             1        77        32
    0.08043

Hasil dan interpretasi: - Terdapat 91 siswa dengan female=0 dan 109
dengan female=1.


* 
Rata-rata read/write/math berturut-turut adalah 52.23, 52.78, dan
* 52.65; simpangan bakunya 10.25, 9.48, dan 9.37.


* 
Untuk female=0, rata-rata skor read/write/math adalah
* 52.82/50.12/52.95.   Untuk female=1, nilainya 51.73/54.99/52.39.
* Perbedaan paling terlihat   pada skor write; selisih rata-rata kedua
* kelompok sekitar 4.87 poin.


* 
Korelasi read-write sekitar 0.597, read-math 0.662, dan write-math
* 0.617. Ketiganya positif sedang: siswa dengan skor tinggi pada satu
* pelajaran cenderung memiliki skor lebih tinggi pada pelajaran lain.


* 
Ada 49 penerima honors (24.5%). Jumlahnya 17 dari 91 pada female=0
* dan   32 dari 109 pada female=1. Gunakan hasil tabletest(C) untuk
* menguji keterkaitan kategori; nilai p bukan ukuran besarnya efek.


* 
Rata-rata read/write/math untuk kelompok honors adalah sekitar
* 60.18/63.69/60.94, sedangkan kelompok non-honors 49.65/49.23/49.95.
* Selisihnya sekitar 10.54/14.46/10.99 poin. Ini menunjukkan bahwa
* status honors dalam sampel sangat terkait dengan skor, tetapi tidak
* membuktikan bahwa status tersebut menyebabkan skor lebih tinggi.


* 
Proporsi honors adalah 18.68% pada female=0 dan 29.36% pada
* female=1.   Angka ini deskriptif; nilai p uji kategori dan konteks
* pengambilan   sampel perlu diperiksa sebelum menafsirkan perbedaan.


* 
Boxplot memperlihatkan tumpang tindih sebaran skor antarkelompok;
* diagram pencar membantu memeriksa apakah hubungan antarskor cukup
* linear atau dipengaruhi pencilan.


* 
femalexmath sama dengan hasil kali female dan math pada data ini.
* Kolom tersebut adalah variabel turunan/interaksi, bukan pengukuran
* independen tambahan.


## 3. Survei Titanic pada table.dat

Tabel kontingensi merangkum frekuensi dua variabel kategori. Di sini
kita membandingkan jenis kelamin dengan indikator Titanic (y/n).
Proporsi tiap baris lebih informatif daripada frekuensi mentah jika
ukuran kelompok berbeda. Uji chi-kuadrat pada tabel kontingensi
menguji independensi, dengan asumsi frekuensi harapan memadai.


\>ctok=[2,4,5,7]; {T,th,tok}=readtable("table.dat",ctok=ctok); ...  
\>   T24=tablecol(T,[2,4]); ...  
\>   {uSex,uTitanic,C}=getstatistics(T24[1],T24[2]); ...  
\>   writetable(C,labr=tok[uSex],labc=tok[uTitanic]); ...  
\>   tabletest(C)


                       n         y
             m         7         5
             f         1        12
    0.0066909

Ukur rasio proporsi jawaban y antarjenis kelamin dari tabel C.


\>pYesMale=C[1,2]/(C[1,1]+C[1,2]); ...  
\>   pYesFemale=C[2,2]/(C[2,1]+C[2,2]); ...  
\>   pYesFemale/pYesMale, ...  
\>   (C[2,2]\*C[1,1])/(C[2,1]\*C[1,2])


    2.2154
    16.8

Grafik batang membandingkan proporsi jawaban y secara langsung.


\>columnsplot(100\*[pYesMale,pYesFemale], ...  
\>     lab=["Laki-laki","Perempuan"],style="/"):


![images/TugasAplikom8Kridhosari25030630108-052.png](images/TugasAplikom8Kridhosari25030630108-052.png)

Ringkasan numerik usia dan tip; tablecol mengabaikan nilai yang
hilang.


\>ageT=tablecol(T,3); tipT=tablecol(T,6); ...  
\>   mean(ageT), dev(ageT), mean(tipT), dev(tipT)


    29.08
    4.6181
    2.175
    0.76967

Hasil dan interpretasi:


- Ada 25 responden: 12 laki-laki dan 13 perempuan. Sebanyak 17
menjawab   y pada kolom Titanic.


* 
Jawaban y terdapat pada 5 dari 12 laki-laki (41.7%) dan 12 dari 13
* perempuan (92.3%). Selisih proporsi dalam sampel ini besar, tetapi
* ukuran sampelnya kecil; gunakan tabletest(C) dan periksa frekuensi
* harapan sebelum membuat kesimpulan inferensial.


* 
Rasio proporsi jawaban y perempuan terhadap laki-laki sekitar 2.22,
* dan odds ratio sekitar 16.8. Nilai ini tampak besar, tetapi berasal
* dari hanya 25 responden dan satu sel berisi satu orang; ketidakpastian
* sangat besar sehingga jangan digeneralisasi.


* 
Rata-rata usia adalah 29.08 tahun (simpangan baku 4.62). Tip
* memiliki   24 nilai teramati karena satu nilai hilang; rata-ratanya
* 2.175 dan   simpangan bakunya 0.770. - Kolom Evaluation berisi 8 nilai
* hilang ".", 9 g, 6 vg, dan 2 m.   Nilai yang hilang jangan dianggap
* sebagai nol atau kategori baru.


* 
Kolom Problem berisi 10 jawaban y. Analisis hubungan Problem dengan
* kolom lain dapat dibuat dengan tabulasi silang yang sama.


## 4. Usia keluarga dan jumlah saudara pada table1.dat

Diagram pencar dan korelasi membantu memeriksa hubungan dua variabel
numerik. Selisih usia ayah dan ibu juga berguna sebagai ukuran yang
mudah ditafsirkan. Korelasi mengukur pola linear, bukan sebab-akibat;
pencilan dan ukuran sampel kecil perlu diperhatikan.


\>{F,fh}=readtable("table1.dat",tok2:=["m","f"]); ...  
\>   childAge=tablecol(F,3); motherAge=tablecol(F,4); ...  
\>   fatherAge=tablecol(F,5); siblings=tablecol(F,6); ...  
\>   mean(childAge), dev(childAge), ...  
\>   mean(motherAge), dev(motherAge), mean(fatherAge), dev(fatherAge), ...  
\>   mean(siblings), dev(siblings)


    24.95
    1.9595
    53
    4.1802
    56.65
    4.0817
    1.25
    0.71635

Hubungan usia orang tua dan distribusi jumlah saudara:


\>correl(motherAge,fatherAge), ...  
\>   mean(fatherAge-motherAge), median(fatherAge-motherAge), ...  
\>   {nsib,csib}=getstatistics(siblings); ...  
\>   writetable(csib',labr=nsib)


    0.75883
    3.65
    3
             0         2
             1        12
             2         5
             3         1

Periksa komposisi jumlah saudara sebagai frekuensi dan persentase.


\>getmultiplicities(0:3,siblings), ...  
\>   getmultiplicities(0:3,siblings)/cols(siblings)\*100


    [2,  12,  5,  1]
    [10,  60,  25,  5]

\>parentAges=tablecol(F,[4,5]); ...  
\>   scatterplots(parentAges,fh[4:5]):


![images/TugasAplikom8Kridhosari25030630108-053.png](images/TugasAplikom8Kridhosari25030630108-053.png)

Grafik batang menunjukkan komposisi jumlah saudara.


\>columnsplot(getmultiplicities(0:3,siblings), ...  
\>     lab=["0","1","2","3"],style="/"):


![images/TugasAplikom8Kridhosari25030630108-054.png](images/TugasAplikom8Kridhosari25030630108-054.png)

Hasil dan interpretasi: 


- Data memuat 20 keluarga. Rata-rata usia anak 24.95 tahun, usia ibu
53.00 tahun, dan usia ayah 56.65 tahun. 


* 
Rata-rata selisih usia ayah-ibu adalah 3.65 tahun; mediannya 3
* tahun.   Selisih maksimum 12 tahun, sehingga beberapa keluarga cukup
* jauh dari   rata-rata. 


* 
Korelasi usia ibu dan ayah sekitar 0.759, menunjukkan hubungan
* linear   positif yang cukup kuat pada sampel ini. 


* 
Rata-rata jumlah saudara 1.25 (simpangan baku 0.72), dengan rentang
* 0 sampai 3. Data hanya mencakup 20 keluarga, jadi hasil tidak otomatis
* mewakili populasi yang lebih luas. 


* 
Frekuensi jumlah saudara 0/1/2/3 adalah 2/12/5/1. Jadi, 60% keluarga
* dalam sampel memiliki tepat satu saudara dan hanya satu keluarga
* memiliki tiga saudara.


## 5. Pemeriksaan bilangan acak pada test.csv

Nilai dalam berkas ini berada pada rentang 0 sampai 1 dan dapat
diperiksa sebagai sampel kandidat dari distribusi seragam U(0,1).
Untuk distribusi tersebut, nilai harapan adalah 0.5 dan simpangan baku
teoretisnya 1/sqrt(12), sekitar 0.289. Histogram yang relatif rata dan
ringkasan yang dekat dengan nilai teoretis konsisten dengan model
seragam, tetapi tidak membuktikan bahwa generator acak sempurna.


\>v=flatten(readmatrix("test.csv"));

\>mean(v), dev(v), min(v), median(v), max(v)


    0.50303
    0.29288
    0.00045714
    0.50468
    0.99871

\>plot2d(v,distribution=20,style="\\\\/"):


![images/TugasAplikom8Kridhosari25030630108-055.png](images/TugasAplikom8Kridhosari25030630108-055.png)

Periksa pula frekuensi dalam sepuluh kelas sama lebar.


\>{binx,bincount}=histo(v,v=0:0.1:1); writetable(bincount')


           110
            99
            88
            95
           101
            97
            99
           109
            94
           108

Hasil dan interpretasi: 


- Ada 1000 nilai. Rata-rata 0.51267, simpangan baku 0.29133, median
0.51237, minimum 0.00086, dan maksimum 0.99975. 


- Sebanyak 42 nilai berada di bawah 0.05 dan 57 di atas 0.95; untuk
sampel seragam berukuran 1000, frekuensi di ekor sekitar 50 per sisi
memang diharapkan dengan variasi acak. 


- Gunakan histogram dan frekuensi kelas untuk melihat ketidakrataan.
Jangan menyimpulkan kualitas generator hanya dari rata-rata.


## 6. Contoh matriks kecil pada test.dat

Berkas ini berisi tiga pengamatan dan tiga kolom A, B, C. Statistik
deskriptif dan diagram dapat dihitung, tetapi n=3 terlalu kecil untuk
inferensi atau klaim hubungan yang dapat diandalkan. Tujuan utamanya
adalah latihan membaca tabel dan membandingkan kolom.


\>L=readtable("test.dat",\>list); X=L[1]; ...  
\>   mean(X'), dev(X')


      0.69985 
      0.35548 
      0.47588 
      0.10697 
      0.32188 
      0.22388 

\>writetable(X,wc=10,dc=5)


       0.70037   0.18755   0.32623
       0.59262   0.15229   0.36814
       0.80655   0.72659   0.73326

Grafik batang membandingkan rata-rata tiga kolom pada sampel kecil
ini.


\>meanCols=flatten(mean(X')); ...  
\>   columnsplot(meanCols,lab=["A","B","C"],style="/"):


![images/TugasAplikom8Kridhosari25030630108-056.png](images/TugasAplikom8Kridhosari25030630108-056.png)

Hasil dan interpretasi: 


- Rata-rata kolom A/B/C berturut-turut sekitar 0.6399/0.4613/0.5816. 


- Setiap rata-rata hanya didasarkan pada tiga angka. Satu perubahan
nilai dapat mengubah ringkasan secara besar; jangan menafsirkan urutan
rata-rata ini sebagai perbedaan populasi.


## 7. Analisis harga saham Google (GOOG.csv)

Berkas ini berisi data OHLCV mingguan: Open, High, Low, Close,
Adjusted Close, dan Volume. Harga penutupan digunakan untuk menghitung
imbal hasil sederhana antarperiode, yaitu 100*(C_t/C_(t-1)-1).
Simpangan baku imbal hasil mingguan mengukur volatilitas historis;
perkalian dengan sqrt(52) memberi perkiraan volatilitas tahunan jika
minggu dianggap sebagai periode dan asumsi penskalaan tersebut layak.
Drawdown mengukur penurunan dari puncak sebelumnya. Ukuran-ukuran ini
merangkum sejarah, bukan meramalkan harga atau memberi rekomendasi
investasi.


Berkas mempunyai satu baris tanpa harga dengan nilai "null". NA dan
NAval mengarahkan EMT untuk membaca nilai tersebut sebagai NAN, lalu
tablecol mengeluarkannya dari kolom harga.


\>{G,gh}=readtable("GOOG.csv",NA:="null",NAval:=NAN); ...  
\>   {C,valid}=tablecol(G,5); V=tablecol(G,7); ...  
\>   n=cols(C); t=1:n; ...  
\>   mean(C), dev(C), min(C), max(C), ...  
\>   100\*(C[n]/C[1]-1)


    1414.7
    132.74
    1072.3
    1644.4
    24.934

Grafik harga penutupan dan volume mingguan.


\>plot2d(t,C,style="-",xl="Pengamatan mingguan",yl="Harga penutupan"):


![images/TugasAplikom8Kridhosari25030630108-057.png](images/TugasAplikom8Kridhosari25030630108-057.png)

\>plot2d(t,V,style="-",xl="Pengamatan mingguan",yl="Volume"):


![images/TugasAplikom8Kridhosari25030630108-058.png](images/TugasAplikom8Kridhosari25030630108-058.png)

Imbal hasil antarperiode, termasuk rata-rata, volatilitas, dan nilai
ekstrem.


\>R=100\*(C[2:n]/C[1:n-1]-1); ...  
\>   mean(R), dev(R), min(R), max(R), dev(R)\*sqrt(52)


    0.50989
    4.0352
    -12.085
    10.344
    29.098

Diagram batang imbal hasil memperlihatkan arah dan ukuran perubahan
harga.


\>plot2d(1:cols(R),R,\>bar,style="/", ...  
\>     xl="Minggu ke-",yl="Imbal hasil (%)"):


![images/TugasAplikom8Kridhosari25030630108-059.png](images/TugasAplikom8Kridhosari25030630108-059.png)

\>plot2d(1:cols(R),0,\>add,color=black,style="--"):


![images/TugasAplikom8Kridhosari25030630108-060.png](images/TugasAplikom8Kridhosari25030630108-060.png)

Drawdown maksimum dari puncak berjalan.


\>peak=C[1]; peakIndex=1; dd=0; ddPeakIndex=1; troughIndex=1; ...  
\>   loop 1 to n; ...  
\>     if C[#]\>peak then peak=C[#]; peakIndex=#; endif; ...  
\>     if C[#]/peak-1<dd then ...  
\>       dd=C[#]/peak-1; ddPeakIndex=peakIndex; troughIndex=#; ...  
\>     endif; ...  
\>   end; 100\*dd


    -29.487

Cari pengamatan pertama saat harga penutupan kembali menyamai puncak
sebelum drawdown maksimum.


\>recoverOffset=nonzeros(C[troughIndex:n]\>=C[ddPeakIndex])[1]; ...  
\>   recoverIndex=troughIndex+recoverOffset-1; ...  
\>   ddPeakIndex, troughIndex, recoverIndex, ...  
\>   100\*(C[troughIndex]/C[ddPeakIndex]-1), ...  
\>   100\*(C[recoverIndex]/C[troughIndex]-1)


    15
    20
    36
    -29.487
    43.776

Ringkasan volume perdagangan.


\>mean(V), median(V), max(V)


    8.7552e+06
    8.0846e+06
    1.96e+07

Apakah volume besar cenderung bertepatan dengan perubahan harga besar?


\>correl(V[2:n],abs(R))


    0.52249

\>plot2d(V[2:n],abs(R),\>points,style=".", ...  
\>     xl="Volume",yl="|Imbal hasil| (%)"):


![images/TugasAplikom8Kridhosari25030630108-061.png](images/TugasAplikom8Kridhosari25030630108-061.png)

Hasil dan interpretasi:


- Satu baris "null" dikeluarkan; tersisa 53 pengamatan mingguan dari
2019-11-04 sampai 2020-11-02 dan 52 imbal hasil antarperiode.


- Harga penutupan bergerak dari 1311.37 menjadi 1638.35, perubahan
kumulatif sekitar +24.93%. Rata-rata penutupan 1414.68 dengan
simpangan baku 132.74; nilai minimum 1072.32 (2020-03-16) dan maksimum
1644.41 (2020-08-24).


- Rata-rata imbal hasil mingguan sekitar +0.51%, simpangan baku
4.04%,dengan nilai terendah -12.09% dan tertinggi +10.34%. Volatilitas
tahunan hasil penskalaan sqrt(52) sekitar 29.10%.


- Drawdown maksimum sekitar -29.49%, dari puncak sebelum penurunan
2020-02-10 ke titik terendah 2020-03-16. Harga menutup kembali di
atas\puncak sebelum penurunan pada 2020-07-06, sekitar 16 minggu
setelah titik terendah. Jadi, kenaikan kumulatif akhir periode
menyembunyikan penurunan besar dan pemulihan yang memerlukan waktu
berbulan-bulan.


- Volume rata-rata sekitar 8.76 juta saham per minggu dan median 8.08
juta; volume maksimum 19.60 juta terjadi pada 2020-03-16.


- Korelasi volume mingguan dengan besar imbal hasil absolut sekitar
0.52: minggu yang lebih aktif cenderung beriringan dengan perubahan
harga lebih besar pada data ini. Ini asosiasi deskriptif, bukan bukti
volume menyebabkan pergerakan harga.


- Grafik imbal hasil menampakkan minggu positif dan negatif yang
tertutup oleh garis harga; diagram pencar volume versus besar
perubahan membantu melihat bahwa hubungan tersebut tidak sempurna dan
memiliki variasi.


- Harga historis bersifat volatil. Hasil ini hanya analisis deskriptif
periode yang tersedia, bukan prediksi atau saran untuk
membeli/menjual.


# Kesimpulan umum

Tujuh berkas ini memperlihatkan bagaimana pemilihan metode bergantung
pada jenis data: deret waktu untuk pertumbuhan dan harga, ringkasan
serta korelasi untuk skor numerik, tabulasi silang untuk kategori, dan
histogram untuk bilangan acak. Selalu tangani nilai hilang, periksa
asumsi uji,bedakan asosiasi dari sebab-akibat, dan pertimbangkan
ukuran serta cara pengambilan sampel sebelum menggeneralisasi hasil.


