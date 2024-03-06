****Chapter 01 : Introduction To Algorithms****

**Membahas tentang :**
1. Foundation for the rest of the book 
2. White your first seacrh algorithm (bicara search)
3. learn about the running time of an algorithm (big o notation)

**Introduction**
1. Algoritma dapat diartikan sekumpulan instruksi untuk menyelesaikan suatu tugas tertentu atau task tertentu. 
2. Disini akan membahas sejumlah algoritma yang sengaja dipilih karena beberapa alasan, alasan pertama karena algoritma tersebut cepat, 
algoritma tersebut juga menyelesaikan problem-problem yang cukup menarik atau kombinasi dari keduanya. 
3. Kabar baiknya adalah karena algoritma yang disertakan adalah algoritma yang cukup populer maka akan bisa dipastikan implementasi dari algoritma tersebut juga sudah tersedia dalam bahasa pemrograman yang menjadi favorit dan lebih menekankan pada bahasa python, dan dapat menemukan bahasa pemrograman lain seperti java, c, pascal, dll.
4. Implementasi dari algoritma tersebut bisa dibilang useless atau tidak berguna jika kita tidak memahami, membandingkan algoritma tersebut. 

****Binary Seacrh****
1. Dihadapkan pada studi kasus untuk mencari suatu kata dalam suatu kamus. kata tersebut diawali huruf K.
2. Bisa dimulai dari halaman pertama buku tersebut hingga menemukan kata yang kita cari. 
3. Kemungkinan besar kita akan memulai pencarian dari bagian tengah kamus. 
4. Pencarian kata dalam kamus bisa kita sebut seacrh problem atau masalah pencarian.
5. Salah satu solusi yang dapat kita lakukan adalah dengan menggunakan binary seacrh merupakan salah satu algoritma yang mana inputannya adalah suatu list yang terdiri dari sejumlah elemen yang berurutan. 
6. Ketika elemen yang kita cari berurut dalam suatu list tadi maka binary seacrh akan mengembalikan kata tadi, jika kaya yang dicari tidak ditemukan maka binary seacrh akan memberikan nilai kosong.

****A Simple Seacrh (Problem) Example****
1. Semisal kita berpikir angka 1-100.
2. Mencoba untuk menebak angka yang ada dipikiran saya dengan tebakan sesedikit mungkin.
3. Untuk setiap tebakan yang diberikan akan saya beri tau apakah tebakan tadi terlalu kecil, terlalu tinggi, atau tepat.

****Simple Seacrh Way****
1. Semisal saja menebak 1,2,3,4,dst.
2. Semisal saja mulai menjawab 1 lalu karena angkanya terlalu rendah maka akan menjawab too low.
3. Ketika menjawab 2 disini saya akan kembali jawab too low dan disini sudah mengeliminasi 2 angka dan tersisa 98 angka.
4. Proses ini berlangsung dari angka terkecil hingga angka yang dicari.
5. Algoritma semacam ini dikenal dengan istilah simple seacrh dan penulis buku ini menyebutkan sebagai stupid seacrh karena proses pencariannya sangat bodoh sekali.
6. Untuk setiap tebakan hanya dapat mengeliminasi satu angka saja.
7. Semisal angka yang ada dipikiran saya 99, maka kalian membutuhkan 99 kali tebakan jika menggunakan simple seacrh ini.

****A Better Way to Seacrh (Binary Seacrh)****, cara yang lebih baik untuk memecahkan masalah dengan binary seacrh
1. Dimulai dari angka 50, dimana angka 50 angka tengahnya dan ketika menebak 50 dan dibilang sebagai too low sudah mengeliminasi sebanyak 50 langkah.
2. Tebakan kedua yaitu nilai tengah dari 50-100 yaitu 75 dan responnya too high atau terlalu tinggi atau dikatakan salah.
3. Walaupun tebakan kedua salah kita sudah mengeliminasi setengah dari sisa angka yang ada.
4. Dengan menggunakan binary seacrh kita selalu menebak angka diposisi tengah dan kita akan selalu mengeliminasi setengah dari jumlah angka yang tersisa setiap kali kita melakukan tebakan.
5. Angka berikutnya adalah 63 karena 63 adalah nilai tengah 50-75. 63 masih too high lakukan terus sampai tebakan 57 dan ketemu. 

****Binary Seacrh Performance Explained****
1. Binary seacrh adalah bagian pertama dalam algoritma yang sudah kita pelajari.
2. Ini merupakan detail dari berapa banyak angka yang dapat kita eliminasi  setiap kali kita melakukan tebakan. Karena jumlah angkanya 100, pada tebakan pertama kita sudah mengeliminasi sebanyak 50 angka,  tebakan kedua kita sudah mengeliminasi sebanyak 25 angka, tebakan berikutnya kita mengeliminasi 13 angka, tebakan selanjutnya lagi kita mengeliminasi 7 angka, tebakan berikutnya kita mengeliminasi 4 angka, tebakan berikutnya lagi kita mengeliminasi 2 angka, hingga tebakan terakhir kita pasti akan menemukan hasilnya. dan total dari angka 100 jumlah tebakan maksimalnya ada 7 tebakan. 
3. Disebutkan juga disini bahwa tebakan maksimum yang bisa kita lakukan adalah 7 tebakan dari total angka yang tersedia, karena kita selalu mengeliminasi setengah dari angka yang tersedia. 

**Logarithms**
1. Logaritma adalah kebalikan dari eksponensial atau pemangkatan. Contoh: 
10²=100 <-> log10 100=2 dan 2³=8 <-> log2 8=3
2. Dalam buku ini ketika membahas big o notation dan ditemui log maka ekspresi log akan selalu mengacu pada log basis 2.
3. Ketika melakukan pencarian elemen  dengan simple seacrh maka kondisi terburuk kita harus melakukan pengecekan pada setiap elemen.
4. Jika mempunyai 8 elemen maka kita harus melakukan pengecekan 8 kali untuk kondisi terburuknya.
5. Jika kita menggunakan binary seacrh pada kondisi terburuk kita cukup melakukan pengecekan sebanyak log n kali.
6. Jika kita memiliki elemen sebanyak 8 elemen dan kita melakukan pencarian dengan binary seacrh maka jumlah pencarian terburuknya adalah log8=3 kenapa bisa memperoleh nilai 3 karena 2³=8. untuk 8 elemen kita hanya membutuhkan pengecekan sebanyak 3 kali untuk kondisi terburuknya. 

**Binary Seacrh in Python**
1. Jika menggunakan binary seacrh pada python kita harus menampung sejumlah nilai pada array. 
2. Dalam hal posisi index yang pertama adalah 0, posisi kedua memiliki index 1 dst. 
3. Akan ada suatu fungsi dengan nama binary seacrh dan fungsi ini akan menerima 2 parameter, parameter pertama akan berupa sorted array atau sorted list dan parameter kedua berisi item yang akan dicari. jika item yang terdapat dalam list tadi maka function ini akan mengembalikan posisi dari item tersebut dalam list.
4. Setiap tahapan pencarian kita akan memantau posisi dari array nya 
digambarkan  bahwa listnya, yang paling depan disebut low index dan index yang paling belakang disebut high index. 
Dengan codingnya :
```
low = 0
high = len(list)-1
```
Jika listnya 4 maka index terakhirnya adalah 3 maka indexnya 0,1,2,3.
* Mengecek elemen pada posisi tengah caranya adalah :
```
mid = (low/high)/2
guess = list[mid]
```
Elemen yang akan kita periksa adalah elemen pada mid dan dimasukkan dalam variabel guess, nilai - akan dibulatkan otomatis oleh python ketika hasil penjumlahan low dan high tidak berupa bilangan bulat. 
* Jika guess nya itu low dan guess lebih kecil dari item maka perlu disesuaikan dengan 
```
if guess < item:
  low = mid + 1
```
* Kalau guess terlalu tinggi maka perlu update high index nya.

**Binary Seacrh in Python**
Dengan codingnya :
``` 
def binary_seacrh(list,item):
  low = 0
  high = len(list)-1

  while low <= high:
    mid = (low + high) // 2
    guess = list[mid]
    if guess == item:
      return mid 
    if guess > item:
      high = mid - 1
    else :
      low = mid + 1
  return None

my_list = [1,3,5,7,9]
print(binary_seacrh(my_list,3))
```
Output yang akan tampil adalah : 1
 

