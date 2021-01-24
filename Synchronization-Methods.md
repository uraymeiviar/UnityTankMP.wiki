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

## Photon RPC
## Photon Event