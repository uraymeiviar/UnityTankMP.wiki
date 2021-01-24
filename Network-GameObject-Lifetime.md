Dibagian sebelumnya telah dijelaskan bahwa konsep Object replication adalah ketika setiap client memiliki synchronized object dimana terdapat owner object dan replica object di sisi remote, setiap object ini secara independent dapat melakukan komunikasi untuk men-synchronize attribute mereka masing-masing

Sehingga hal terpenting untuk dimanage adalah, mengatur kapan kita meng-instantiate synchronized gameobject ini dan kapan kita men-destroy nya, untuk melakukan instantiation didalam PhotonNetwork kita dapat melakukan call ke `PhotonNetwork.Instantiate()` dengan masukkan nama prefab untuk di-instantiate.

ketika photon melakukan instantiating, gameobject dari prefab itu akan dibuat di sisi local maupun sisi network secara bersamaan, begitu pula ketika owner dari gameobject tersebut men-destroy gameobject yang di instantiate olehnya, maka otomatis object akan di-destroy pula secara otomatis oleh PhotonNetwork di sisi remote

didalam prefab gameobject kita dapat menyimpan script yang merespon ketika gameobject ini di instantiate baik disisi local maupun remote

![instantiate](https://user-images.githubusercontent.com/4237078/105626537-dcd9cf80-5e62-11eb-8835-974c984cf3e6.png)

ada perbedaan antara `PhotonNetwork.Instantiate()` dan `GameObject.Instantiate()` dari unity, untuk `GameObject.Instantiate()` object yang akan di instantiate hanya terjadi di sisi pemanggil method tersebut, apabila instantiate di panggil di local maka object tersebut hanya ada di local, dan begitupula apabila sisi remote yang memanggil, object tersebut hanya akan berada di sisi remote

method `PhotonNetwork.Instantiate()` memastikan gameobject yang sama akan di instiate di sisi remote, dan akan menggunakan ID yang sama, sehingga otomatis `PhotonView` dari masing-masing akan linked. Linked PhotonView ID ini berakibat apabila gameobject tersebut di-destroy PhotonNetwork mengetahui gameobject mana disi remote yang harus di-destroy juga