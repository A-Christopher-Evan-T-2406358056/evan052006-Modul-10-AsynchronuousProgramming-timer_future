![](timer1.png)
Walaupun terlihat pada urutan kode howdy dan done muncul terlebih dahulu. Kedua cetakan tersebut bersifat asynchronuous dan sebenarnya akan dijalankan setelah
executornya dijalankan (pada baris akhir). Terlebih juga karena itu dijalankan pada thread berbeda, eksekusi cetakan "hey hey" tidak akan memblokir cetakan howdy dan done.
