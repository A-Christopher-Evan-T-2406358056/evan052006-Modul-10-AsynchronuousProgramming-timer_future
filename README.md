
## Menjalankan dengan penambahan baris setelah menambahkan task ke spawner
![](timer1.png)

Walaupun terlihat pada urutan kode howdy dan done muncul terlebih dahulu. Kedua cetakan tersebut bersifat asynchronuous dan sebenarnya akan dijalankan setelah
executornya dijalankan (pada baris akhir). Terlebih juga karena itu dijalankan pada thread berbeda, eksekusi cetakan "hey hey" tidak akan memblokir cetakan howdy dan done.

## Dengan banyak spawner dan didrop spawnernya
![](repeated.png)

Urutan pencetakan task tidak terurut karena setiap task yang diberikan spawner akan berjalan independen pada waktu yang sama setelah executor dijalankan.

## Dengan satu spawner dan tidak didrop spawnernya
![](no_drop.png)

Spawner akan tetap idle menunggu task baru (tanpa menghentikan program). Fungsi drop adalah memberi tahu tidak akan ada task lagi selain yang ada ditask queue sekarang sehingga spawner dapat terminate dengan natural.

## Dengan banyak spawner dan tidak didrop spawnernya
![](repeated_no_drop.png)

Behaviornya sama seperti sebelumnya, ini hanya menunjukkan spawner akan tetap menjalankan semua task walaupun tidak di drop.
