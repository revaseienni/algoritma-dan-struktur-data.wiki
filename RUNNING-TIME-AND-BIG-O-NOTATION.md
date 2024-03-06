**Running Time**
1. Jumlah pengecekan maksimum atau jumlah tebakan maksimumnya akan sama dengan jumlah elemen yang terdapat dalam list hal ini seringkali diistilahkan sebagai linear time.
2. Binary seacrh akan menerapkan logarithmic time atau lock time.
3. Jika dalam simple seacrh jumlah itemnya 100 maka jumlah tebakannya juga 100, sedangkan dalam binary seacrh jika ada 100 item maka jumlah tebakan sebanyak 7. **_Simple seacrh menerapkan linear time sedangkan dalam binary seacrh menerapkan logarithmic time._**

**Big O Notation**
1. Big O Notation merupakan notasi khusus yang bisa digunakan untuk mendeskripsikan seberapa cepat suatu algoritma dapat berjalan atau bekerja.
2. Membahas bagaimana implementasi  big o notation dalam membandingkan running time antar beberapa algoritma. 

**Algorithm Running Times Grow At Different Rates**
1. Disini dihadapkan suatu kasus yaitu dalam kasus ini ada seseorang yang namanya Bob dan Bob ini diminta untuk menuliskan suatu algoritma yang akan digunakan oleh NASA. Algoritma ini akan dijalankan sewaktu melakukan pendataan roket di bulan dimana algoritma ini digunakan untuk membantu proses perhitungan terkait lokasi pendaratan dan untuk kasus ini Bob hanya membutuhkan waktu 10 detik saja. 
2. Disini Bob dihadapkan pada 2 algoritma yaitu simple seacrh dan binary seacrh. Algoritma yang akan dipilih Bob harus cepat dan tepat. Binary seacrh jauh lebih cepat dibandingkan simple seacrh tetapi disisi lain simple seacrh jauh lebih mudah untuk diimplementasikan artinya sewaktu Bob menuliskan algrotima simple seacrh ini maka sangat kecil kemungkinan untuk membuat suatu kesalahan atau menghasilkan suatu  bugs dalam kode programnya dan tentunya Bob tidak menginginkan adanya bugs pada kode program yang ditulis untuk mendatangkan roket di bulan.
3. Untuk pengecekan 1 elemen dibutuhkan waktu 1 ms, di waktu berlainan Bob mulai melakukan proses kalkulasi terhadap 100 elemen dengan simple seacrh dan harus melakukan pemeriksaan terhadap ratusan elemen sehingga dibutuhkan waktu sekitar 100 ms, sedangkan Bob menggunakan binary seacrh maka Bob hanya perlu melakukan pengecekan 7 elemen sehingga dibutuhkan waktu 7 ms.
4. Secara realistis jumlah elemen yang perlu dicari sejumlah 1 miliar elemen artinya kalau Bob menjalankan 1 miliar elemen dengan binary seacrh maka Bob membutuhkan waktu 30 ms karena log basis 2 dari 1 miliar itu berkisar 30 ms dan dari kasus sebelumnya bisa diliat bahwa binary seacrh 15 kali lebih cepat jika dibandingkan simple seacrh. Jika binary seacrh membutuhkan waktu 30 ms maka simple seacrh akan membutuhkan waktu 450 ms artinya nilai ini masih di bawah threshold yaitu 10 second, dengan alasan inilah akhirnya Bob memutuskan untuk menggunakan simple seacrh. 
5. Ternyata Bob salah besar, jika menggunakan simple seacrh untuk melakukan pencarian pada 1 miliar item  maka akan dibutuhkan 1 miliar second atau membutuhkan 11 hari. Permasalahan disini adalah run time binary seacrh dan simple seacrh keduanya tidak berkembang dengan rate yang sama atau kecepatan yang sama. Jika 100 elemen simple seacrh membutuhkan 100 ms sedangkan binary seacrh membutuhkan 7 ms, dalam 10.000 elemen simple seacrh membutuhkan 10 second sedangkan binary seacrh membutuhkan 14 ms, 1 miliar elemen simple seacrh membutuhkan 11 hari sedangkan binary seacrh membutuhkan 32 ms, dikondisi ini binary seacrh tidak lagi 15 kali lebih cepat dibandingkan simple seacrh tetapi sudah jauh diatas itu. 
6. Seiring dengan meningkatnya jumlah item peningkatan jumlah waktu yang dibutuhkan oleh binary seacrh bisa dibilang kecil bila dibandingkan dengan peningkatan waktu simple seacrh yang bisa dibilang besar. Jika item yang dibutuhkan cukup besar maka binary seacrh membutuhkan waktu yang jauh lebih sedikit bilang dibandingkan dengan simple seacrh. Kita tidak hanya perlu tau waktu algoritma berjalan tetapi juga running time yang terus meningkat seiring dengan peningkatan ukurannya. 

**Big O Notation Explained**
1. Big o notation mengekspresikan bagaimana kecepatan suatu algoritma, yaitu dengan dihadapkan pada suatu list dengan jumlah elemen n simbol. Simple seacrh membutuhkan melakukan pengecekan setiap elemennya oleh karenanya ini akan membutuhkan sejumlah n operations, sehingga penulisan notasinya adalah O(n). Big O tidak mengekspresikan kecepatan suatu algoritma dalam satuan detik, big o notation memberikan kita untuk membandingkan jumlah operasi dimana big o akan mengekspresikan bagaimana kecepatan suatu algoritma berkembang.
2. Binary seacrh membutuhkan sejumlah log n operations untuk memeriksa list dengan ukuran n. Running time dalam big o notation adalah O(logn). Big o notation disebut istilah seperti itu karena kita menempatkan huruf O besar sebelum menuliskan jumlah operasinya. 

**Visualizing Different Big O Run Times(Another Simple Case Study)**
1. studi kasus sederhana dengan kertas dan pensil, untuk menggambarkan 16 kotak dan itu adalah hasil yang diharapkan. Dapat menggunakan : 

**Algorithm 1**
1. Cara paling sederhana adalah menggambar 16 box ini satu per satu. Menggambarkan 1 box disini berarti satu operasi,  jika kita harus menggambar 16 box maka akan ada 16 operasi. Berapa running time untuk algoritma ini, running timenya adalah linear karena jumlah operasinya akan berbanding lurus dengan jumlah box yang perlu digambarkan.
 
**Algorithm 2**
1. Kita akan menggambarkan boxnya dengan cara melihat kertasnya. Melipat kertas satu kali akan dipandang sebagai satu operasi, 1 operasi bisa menghasilkan 2 box. 
2. Selanjutnya kita akan coba lipat kertasnya berulang kali dan setelah kita menyentuh liputan ke empat  kita akan akan buka kertasnya dan kita akan mendapatkan 16 grid yang dibutuhkan.
3. Setiap kali melempar kertas maka jumlah box yang terbentuk adalah 2 kali lipat dari box sebelumnya, untuk algoritma pertama adalah O(n) atau linear time sedangkan algoritma kedua dikenalnya adalah O(logn). 

**Big O Establishes A Worst Case Run Time**
1. Kasus disini unik yaitu berbicara implementasi simple seacrh untuk mencari seseorang pada buku telepon kita. simple seacrh membutuhkan O(n) time atau pada kondisi terburuk mengecek satu per satu setiap entri dari phonebook kita, semisal saja pada kasus ini kita butuh mencari Adit. Adit ini menempati urutan pertama dalam phonebook yang kita miliki, artinya tidak perlu mengecek satu per satu entri dari entri pertama hingga terakhir.  
2. Simple seacrh untuk pencarian Adit itu tetap dioperasikan sebagai O(n)time. untuk pencarian Adit memang kita menemukan Adit pada pencarian pertama perlu diingat ini adalah best case scenarionya. Big o notation berbicara mengenai worst case scenario atau skenario terburuk, kondisi terburuknya adalah kita harus mengecek setiap entri dari phonebook kita. Simple seacrh tidak akan mungkin lebih lamban atau lebih buruk dari O(n) time. 

**Some Common Big O Run Time**
1. Berikut adalah daftar dari big o notation yang umum ditemui dari big o yang tercepat  sampai big o yang terlambat :
a. O(logn): dikenal sebagai lock time dan algoritma yang memiliki lock time adalah binary seacrh. 
b. O(n): seringkali dikenal sebagai linear time dan algoritma ini contohnya adalah simple seacrh. 
c. O(n*logn): algoritma yang memiliki rantai semacam ini adalah quicksort. 
d. O(n²): dikenal dengan istilah kuadrat, salah satu algoritma dengan rantai semacam ini adalah selection sort. 
e. O(n!): merupakan rantai yang sangat lambat sekali dan salah satu kasus yang ada pada O(n!) adalah traveling selesai person.
2. Algoritma kedua lebih lambat karena menggunakan O(n)time akan dibutuhkan 16 operasi sewaktu menggambar 16 box dan akan dibutuhkan 1024 operasi untuk menggambarkan 1024 box.
4. Kita dihadapkan pada suatu ilustrasi suatu figur yang harapannya bisa memberikan gambaran kepada kita terkait dengan big o notation. sumbu x merepresentasikan number of elements dan sumbu y merepresentasikan number of operations. dimulai dari yang paling cepat dulu yaitu O(logn), lalu O(n), lalu O(nlogn), lalu O(n²), dan O(n!). kalau jumlah posisi disini ada 16 maka untuk O(logn) dibutuhkan waktu 0,4 detik, untuk O(n) dibutuhkan 1,6 detik, untuk O(nlogn) dibutuhkan 6,4 detik, untuk O(n²) dibutuhkan 25,6 detik, dan untuk O(n!) dibutuhkan 66301 tahun. Perbedaan sangat signifikan sekali seiring dengan bertambahnya jumlah box yang harus digambarkan. 

**Big O Notation (recap)**
1. Jadi yang namanya kecepatan algoritma itu tidak diukur dalam satuan detik melainkan diukur berdasarkan pertumbuhan dari jumlah operasinya. 
2. Untuk mencari tau seberapa cepat peningkatan dari rantai dari suatu item algoritma seiring dengan meningkatnya jumlah input.
3. Rantai dari algoritma itu diekspresikan dengan menggunakan big o notation.
4. O(logn) lebih cepat dari O(n) dan perbedaan kecepatan ini semakin signifikan seiring dengan meningkatnya jumlah item . 






