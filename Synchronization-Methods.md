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

metode RPC mirip dengan serialization diatas, namun  RPC mirip dengan regular method dimana ada caller dan callee dari method, method ini akan dipanggil (invoke) dari remote, bentuk seperti ini seolah-olah pemanggil melakukan method invocation seperti biasa, dan penerima seolah-olah akan mendapakan function call regular.

Apabila pada metode view serialization sebelumnya, pengirim menulis atau membaca data secara periodic sesuai network rate, untuk RPC proses pemanggilan RPC lebih insidental tergantung kapan fungsi RPC ini akan dipanggil

![rpc](https://user-images.githubusercontent.com/4237078/105677397-5e426800-5f1e-11eb-98d4-0ebf7cc604a7.png)

untuk menandai class method yang bisa di invoke secara remote (rpc) digunakan method attribute `[PunRPC]`, method `[PunRPC] ini dan pemanggil method ini harus berada di gameobject dengan photonview yang sama, sehingga mirip dengan serialization dimana komunikasi adalah antar local gameobject dan replicated gameobject via network

ketika memanggil fungsi rpc, kita dapat menentukan penerimanya, ada pilihan untuk seluruhnya, seluruhnya kecuali diri sendiri, atau kepada gameobject yang ada di client tertentu. Pemilihan target ini ada di argument `RpcTarget`, pilihan lengkapnya adalah

```C#
   public enum RpcTarget
    {
        /// <summary>Sends the RPC to everyone else and executes it immediately on this client. 
        /// Player who join later will not execute this RPC.</summary>
        All,

        /// <summary>Sends the RPC to everyone else. This client does not execute the RPC. 
        /// Player who join later will not execute this RPC.</summary>
        Others,

        /// <summary>Sends the RPC to MasterClient only. 
        /// Careful: The MasterClient might disconnect before it executes the RPC and 
        /// that might cause dropped RPCs.</summary>
        MasterClient,

        /// <summary>Sends the RPC to everyone else and executes it immediately on this 
        /// client. New players get the RPC when they join as it's buffered 
        /// (until this client leaves).</summary>
        AllBuffered,

        /// <summary>Sends the RPC to everyone. This client does not execute the RPC. 
        /// New players get the RPC when they join as it's buffered (until this client leaves).</summary>
        OthersBuffered,

        /// <summary>Sends the RPC to everyone (including this client) through the server.</summary>
        /// <remarks>
        /// This client executes the RPC like any other when it received it from the server.
        /// Benefit: The server's order of sending the RPCs is the same on all clients.
        /// </remarks>
        AllViaServer,

        /// <summary>Sends the RPC to everyone (including this client) through the server 
        /// and buffers it for players joining later.</summary>
        /// <remarks>
        /// This client executes the RPC like any other when it received it from the server.
        /// Benefit: The server's order of sending the RPCs is the same on all clients.
        /// </remarks>
        AllBufferedViaServer
    }
```

hal yang perlu diperhatikan ketika menggunakan RPC, metode akan dikirimkan dengan protocol yang reliable, sehingga akan dibuat penerima dijamin akan menerima method invocation dan akan menerima sesuai urutan pemanggilan, hal ini dilakukan dengan queuing atau antrian didalam internal sistem PhotonNetwork. 

Sehingga apabila method rpc digunakan secara periodic atau sesering mungkin antrian bisa bertambah panjang apabila kecepatan pemrosesan di client lebih lambat daripada method invocation yang masuk, kemudian setiap client di sisi remote harus memproses method call yang lebih awal sebelum lanjut ke method call selanjutnya

## Photon Event

sistem Event sama dengan sistem RPC perbedaannya adalah event yang di trigger tidak harus berada di gameobject yang memiliki `PhotonView` yang sama. sistem `Event` lebih berlaku global dalam konteks applikasi client, dimana setiap game client akan memiliki daftar event yang bisa di trigger, dan subscriber dari event ini bisa berada di code manapun