Sampai titik ini diharapkan pembaca, dapat mencoba sendiri demo game versi offline nya, dan melihat sendiri bagaimana game dan codenya disusun untuk mendapatkan gambaran bagaimana komponen kontroler ataupun gameobject tersusun didalam game

Setelah game bisa dimainkan secara offline, kita akan melakukan modifikasi dari existing code sehingga pemain kedua yang asalnya sharing input (keyboard) dapat mengontrol tank nya lewat remote. 

Pada prinsipnya kita hanya perlu merubah input kontrol yang asalnya masuk dari key di keyboard untuk player kedua, menjadi input dari keyboard via network, yaitu dengan mengirimkan data atau event ketika key ditekan (atau dilepas), dan ketika data/event diterima di receiver, game di remote dapat melakukan emulasi seolah-olah key untuk player kedua telah ditekan (atau dilepas), dengan demikian perubahan yang hanya perlu dilakukan adalah merubah class `TankControlInput` untuk player kedua untuk menerima data dari network

Walaupun dengan cara tersebut game dapat dimainkan secara online multiplayer, tetapi akan terdapat beberapa issue, diantaranya :
* ada latency ketika key ditekan sampai diterima di sisi remote dan dilakukan emulasi key tertekan
* akan terlalu banyak event key press/released apabila pemain melakukan repetitive key press, dan setiap event key press belum tentu merubah state dari object didalam game, atau perubahan akibat key press itu tidak terlalu terlihat atau signifikan, sehingga akan banyak data terbuang percuma
* setiap data yang dikirim tidak terjamin akan diterima, data bisa saja hilang, rusak, atau datang tidak sesuai urutan pengiriman sehingga akan membuat game terlihat ada bug atau tidak konsisten
* multiplayer game akan banyak menitik beratkan pada prediksi dan interpolasi (akan dibahas kemudian), event key press sangat sulit untuk diprediksi oleh algoritma, akan tetapi  pergerakan gameobject lebih mudah diprediksi, misalnya tank yang berjalan lurus hanya perlu dikirimkan initial velocity dan frame selanjutnya sisi remote dapat melakukan prediksi dimana posisi tank remote itu berada dengan menghitung value velocity dan time elapsed

# Implementation 
untuk tahap awal kita akan melakukan sinkronisasi posisi dan orientasi dari `Tank` dan `TankShell`, sehingga data akan dikirimkan berupa vector posisi dan rotasi setiap frame, tetapi data hanya akan dikirimkan apabila terdapat perubahan yang signifikan, misalnya apabila perubahan posisi melebihi 0.1 meter, nilai threshold 0.1 meter ini dapat dirubah-rubah, semakin kecil nilai threshold akan semakin banyak data dikirim, akan tetapi pergerakan tank akan terlihat lebih halus. Begitu pula sebaliknya apabila nilai threshold terlalu besar, pergerakan akan terlihat patah-patah tetapi data yang dikirimkan akan lebih sedikit dan lebih efisien

untuk implementasi diatas, kita akan menggunkan library/engine photon network (PUN2) di unity, didalam photon network ada komponen TransformView, `TransformView` adalah komponen yang bisa dimasukkan pada gameobject untuk mensinkronisasi nilai transform (posisi dan rotasi), didalam implementasinya sudah melakukan threshold limitation seperti yang kita inginkan

Jadi perubahan yang dilakukan relatif sederhana, kita hanya perlu memasukkan TransformView kepada prefab dari `Tank` dan `TankShell` dan otomatis posisi dan rotasi gameobject tersebut akan tersinkronisasi

# Network Engine

Untuk informasi mengenai PhotonEngine, pembaca dapat melihat di [website](https://www.photonengine.com)nya dan melihat dokumentasi atau tutorial sekilas untuk familiarisasi awal

# Concept

Sebelum masuk kepada yang lebih detail, akan dijelaskan secara sekilas beberapa konsep yang perlu dipahami dalam Game Networked / Multiplayer, diantaranya :

* Konsep server, actor (player), game session dan room
* Konsep Local, dan Remote Gameobject
* Konsep instantiation network object
* Metode Sinkronisasi