terdapat 3 branch utama
* master

  branch ini berisi project original dari Unity Learn, tetapi project sudah diadaptasi untuk digunakan di-versi unity yang lebih baru (>2020), branch ini digunakan sebagai basis untuk game assets (3d model, terrain, props, texture, audio, dll)

* mod

  branch ini hasil modifikasi project original dengan menggunakan code dan script baru, tapi tetap memiliki gameplay yang sama yaitu offline 2 player menggunakan keyboard, code yang baru dibuat agar perubahan dari offline ke networked multiplayer tidak terlalu memerlukan banyak perubahan, diantaranya game logic dibuat compatible antara offline dan networked, sehhingga logic game yang jalan di mode offline, tetap digunakan di mode networked

* mod net

  branch ini merupakan modifikasi game sehingga bisa dimainkan multiplayer, seluruh code menggunakan basis code yang sama dari branch mod

binary download untuk tiap platform dapat dilihat di [ [Releases Page](https://github.com/uraymeiviar/UnityTankMP/releases) ]
game juga tersedia dalam bentuk [Web Player (webGL)](https://uraymeiviar.github.io/UnityTankMP/) yang bisa dijalankan didalam web browser secara online (networked), tested di google chrome

[[ Next : Game Architecture ]](https://github.com/uraymeiviar/UnityTankMP/wiki/Game-Architecture)