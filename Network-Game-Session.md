# Server

Pada umumnya game online atau networked multiplayer menggunakan server tersentraliasi untuk pemain atau game client connect, walaupun ada beberapa game yang menggunakan prinsip peer-to-peer untuk tahap inisialiasi tetap membutuhkan server awal untuk mendapatkan informasi client atau player lain yang lagi online

# Room

Pada umumnya setiap gameclient sudah memiliki data host atau IP mana yang harus dia hubungi, sehingga ketika aplikasi start, hal pertama yang dilakukan adalah menghubungi server dan mendapatkan status client lain yang sudah terhubung. Setelah client terhubung akan terdapat daftar sesi game dimana client tersebut dapat gabung untuk bermain, sesi ini dikenal dengan istilah room atau ruangan, setiap room umumnya memiliki client yang bertindak sebagai host, client host adalah client yang membuat game room tersebut, sesi game dalam setiap room hanya bisa dimainkan oleh client yang sudah masuk pada room tersebut, sehingga dalam satu server umumnya terdapat multiple room dimana sesi game akan berjalan secara parallel dan independen antar room

![actor](https://user-images.githubusercontent.com/4237078/105613147-5fc34180-5df3-11eb-9ec6-20e2e2e99646.png)

selain Game Room bisa terdapat room lain, yang paling umum adalah istilah Lobby room, yaitu room yang akan dimasuki oleh client ketika pertama kali connect ke server, didalam lobby room ini client dapat pindah ke room yang sudah dibuat, atau membuat room baru untuk menunggu client lain bergabung

Istilah room disini hanyalah sebagai konsep separasi client, sistem room ini digunakan server untuk memanage client mana yang bisa berkomunikasi dengan client lain, misalnya ketika client masuk ke dalam lobby data yang dikirimkan client tersebut akan diterima oleh client yang berada di lobby (room yang sama) begitu pula ketika client sudah pindah ke game room, maka data yang dikirimkan dan diterima hanya bisa diakses oleh client yang berada dalam room tersebut

# Game Room (game session)

Setiap game room akan terdapat beberapa aktor, Host client adalah salah satu actor yang berperan sebagai host atau pemilik room tersebut, umumnya ketika host keluar dari room, maka room tersebut akan didelete, yang artinya game berakhir, dan client lain yang berada di room tersebut akan dipindahkan kembali ke room lobby

Host client kadang juga berperan sebagai penentu game, misalnya menentukan kapan game start atau selesai, bisa juga menentukan siapa player yang dapat join pada room yang dibuat oleh client ini

Setiap room umumnya dapat memiliki lebih dari 2 client tergantung game yang dimainkan, dan tidak semua client adalah pemain dalam game tersebut, sehingga ada dikenal juga istilah client yang berperan sebagai onbserver, dimana client ini hanya dapat melihat game yang sedang berlangsung tapi tidak dapat bermain dalam game tersebut. sehingga observer hanya menerima data dari client player untuk melihat game yang sedang berlangsung

Selain observer ada juga dikenal actor arbiter atau wasit dari game, umumnya client arbiter adalah server dari game sendiri, dimana server akan berperan sebagai client didalam room,  kemudian client ini akan bertindak sebagai penentu outcome dari game, misalnya menentukan apakah tembakan yang dilakukan oleh client A mengenai client B. Client arbiter membuat game lebih fair karena apa yang dilihat oleh arbiter akan relatif mendekati apa yang dilihat oleh tiap player dalam koneks latency