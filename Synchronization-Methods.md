Pada prinsipnya dalam Networked Game seluruh sinkronisasi selalu dilakukan dengan mengirimkan pesan atau data ke server atau client tujuan. Pada lapisan network low level, setidaknya yang paling umum ada dua pilihan yaitu TCP dan UDP

TCP adalah connection oriented dimana memiliki transmission control, transmission control disini membuat TCP menjadi protocol yang reliable, yaitu
* data terkirim dijamin diterima, atau tidak diterima sama sekali (disconnected), sehingga apabila status adalah connected dan paket yang dikirim berhasil maka dijamin penerima sudah menerima data tersebut, hal ini dilakukan dibelakang layar dengan konfirmasi paket dari penerima, apabila tidak diterima konfirmasi maka akan dikirimkan re-send packet
* data dijamin diterima utuh dengan checksum dan dalam sesuai urutan dengan packet ordering
* transmission control dapat beradaptasi dengan kondisi bandwidth jaringan, sehingga dapat melakukan fragrmentation dan re-sequencing, yaitu memotong-motong paket menjadi multiple paket berukuran kecil dan kemudian paket-paket kecil ini disusun kembali ditempat penerima

UDP adalah connectionless protocol, dimana protocol ini digunakan untuk transmisi low delay karena tidak memiliki transmission control seperti TCP
* paket UDP bisa di drop atau hilang dalam jaringan
* paket UDP bisa diterima rusak atau hanya sebagian
* paket UDP bisa diterima tidak sesuai dengan urutan pengiriman
* pengirim tidak dapat mengetahui apakah paket diterima sesuai urutan, utuh, dan seluruhnya. untuk mendapatkan fitur ini, pengirim dan penerima harus membuat logic transmision checking sendiri

# Photon

Didalam PhotonNetwork atau network engine lainnya, sistem pengiriman data kadang sudah diwrap menjadi sistem yang lebih high level, misalnya  didalam photon terdapat metode RPC, Event atau PhotonView serialization. namun dibelakang layar engine tetap akan memilih apakah menggunakan TCP ataupun UDP dan semuanya menggunakan packet data yang dikirimkan. 

Sebagai contoh untuk RPC dibuat seolah-olah kita dapat memanggil fungsi/method yang ada di sisi remote, namun pada prinsipnya engine melakukan pengiriman packet yang berisi data nama fungsi dan parameternya ke sisi remote, dan ketika paket itu diterima, sisi remote sendiri yang melakukan call pada method tersebut

## Photon Serialization

Karena `PhotonView` adalah konsep replication object, maka setiap gameobject yang memiliki component `PhotonView` akan selalu memiki replikanya disisi remote, dengan struktur seperti ini proses sinkronisasi sesama object lokal dan replika-nya dilakukan dengan serialization callback, yaitu method `OnPhotonSerializeView` didalam component photonview di sisi replika dan owner akan dipanggil dengan rate tertentu, kemudian sisi owner ataupun replika dapat mengirimkan atau menerima data didalam method ini

Berikut adalah contoh untuk mensinkronisasi posisi dari gameobject, fungsi OnPhotonSerializeView akan dipanggil berulang sesuai dengan setingan di `PhotonView` gameobject dimana script ini dimasukkan

![script](https://user-images.githubusercontent.com/4237078/105625567-c16bc600-5e5c-11eb-8ad1-3b84195069bd.png)

Ada beberapa hal penting dalam sinkronisasi menggunakan serialization, dimana data adalah berupa stream sehingga, urutan dan besar data harus sama antara pengirim dan penerima, berikut adalah contoh umum dimana sering terjadinya kesalahan

contoh code ini memiliki kesalahan karena ada perbedan jumlah atau besar data yang dikirimkan oleh owner dan data yang dibaca oleh sisi remote

![send2](https://user-images.githubusercontent.com/4237078/105625921-32ac7880-5e5f-11eb-9073-736ba4fc0131.png)

contoh code ini memiliki kesalahan dalam urutan pengiriman dan urutan pembacaan, dimana akan berakibat nilai posisi akan dimasukkan sebagai nilai rotasi

![send3](https://user-images.githubusercontent.com/4237078/105625924-393af000-5e5f-11eb-8f0c-a5041de4e532.png)

kadang untuk menghemat data, kita hanya mengirimkan data ketika ada perubahan dari data tersebut, berikut adalah contoh code yang salah

![send4](https://user-images.githubusercontent.com/4237078/105625927-4061fe00-5e5f-11eb-8622-9c6c39bfa992.png)

dalam code tersebut data posisi dikirimkan hanya ketika terjadi perubahan (`IsPositionChanged == true`), namun di sisi remote ada kemungkinan value dari `IsPositionChanged` ini berbeda dengan pengirim, sehingga dapat berakibat data posisi dikirim, tapi di sisi penerima tidak dibaca apabila `IsPositionChanged` di local bernilai `true` sedangkan disisi remote bernilai `false`

berikut adalah contoh code yang benar, dimana variable tersebut ikut dimasukkan, dan di sisi remote membaca value tersebut terlebih dahulu

![send5](https://user-images.githubusercontent.com/4237078/105625933-4657df00-5e5f-11eb-8e0f-fa4388b7f29e.PNG)


## Photon RPC
## Photon Event