Bagian ini akan menjelaskan bagaimana setiap komponen dari game disusun dan saling berkomunikasi,
terdapat 6 object utama :
* GameManager

  object ini mengatur state dari game, memasukkan player ke game, instantiate gameobject dan mendelete game object, object ini merupakan object utama dari game dalam bentuk singleton (hanya ada satu instance dari class ini per aplikasi)

* GameArena
  
  object ini adalah arena tempat player bermain, dimana child dari object ini kebanyakan akan berisi art/props asset dari game, object ini dipisahkan dengan alasan supaya game logic independen dari player, entity tank pemain dan game logic, selain itu juga agar mudah untuk ditambahkan level atau arena lain, tanpa harus memiliki ketergantungan dari game logic

  GameArena dibuat dalam bentuk prefab, dimana root gameobject dari prefab ini akan selalu memiliki Component (script) `GameArena`

  ![arena prefab](https://user-images.githubusercontent.com/4237078/105540960-a51b3c80-5d29-11eb-8b81-9c99a8451e4d.JPG)

* TankPlayer

  object ini merepresentasikan pemain dalam game, tetapi terpisah dari object yang dimainkan (tank) oleh player tersebut, object ini dipisah antara `TankPlayer` dan `Tank` nya sendiri dengan alasan, agar game dapat lebih fleksibel untuk dikembangkan apabila ingin satu player mengontrol lebih dari satu `Tank` dan agar terdapat pemisahan jelas antara attribute player seperti score, nama player, state, IP address, control setting dan attribute tank sendiri seperti color, hit point, dan logic controllernya

* Tank

  object tank merupakan prefab yang akan di-instantiate oleh `GameManager` dan diberikan kepada `TankPlayer` untuk dikontrol, dengan membuat object tank sebagai prefab membuka kemungkinan untuk game memiliki berbagai jenis tank yang bisa dipilih oleh `TankPlayer`

  ![Tank Prefab](https://user-images.githubusercontent.com/4237078/105529456-025ac200-5d19-11eb-92ac-9102b7b58845.JPG)

* TankShell

  object ini merupakan peluru yang di-instantiate oleh `Tank` ketika dia melakukan firing, object ini setelah ditembakkan memiliki logic atau behaviour yang independen yang dapat dianggap sebagai game entity sendiri yang akan meledak ketika dia menabrak object lain, didalam object ini akan terdapat, attribute peluru seperti, max-damange, explosion radius, initial velocity, dan audio source

  ![Shell Prefab](https://user-images.githubusercontent.com/4237078/105541288-1d81fd80-5d2a-11eb-9d04-bb416f201171.JPG)

* Explosion

  object ini merupakan object visual yang dibuat terpisah karena game akan memiliki berbagai macam explosion event, seperti ketika tank menembakkan peluru akan terdapat ledakan di moncong gun, kemudian ketika shell menabrak, atau ketika tank hancur. sehingga ketika event itu terjadi, GameManager atau object lain hanya butuh meng-instantiate object ini

  ![explosion prefab](https://user-images.githubusercontent.com/4237078/105541845-fd067300-5d2a-11eb-90ea-d73aa8edcf3f.JPG)

Berikut adalah class diagram bagiamana seluruh class akan saling terhubung, `GameManager`, `TankPlayer`, `Tank` dan `TankShell` merupakan base class yang akan dibuat implementasi yang berbeda antara offline game dan networked game, contohnya gameobject GameManager akan menggunakan script NetGameManager untuk networked game, dan offline game akan menggunakan script LocalGameManager. Kedua class LocalGameManager dan NetGameManager diturunkan dari base class yang sama yaitu GameManager sehingga akan terdapat common logic yang digunakan dikedua versi game

class Tank akan memiliki multiple controller yang diturunkan dari base class TankController, diantaranya
* TankControlInput
  
  class ini akan mengatur pemrosesan input tank yang akan digunakan oleh GunController dan DriveController, class `TankControlInput` merupakan base class dari `TankControlKeybaordInput` dimana logic dalam class ini memilki spesialiasi untuk memproses input keyboard, kedepan juga dapat di implementasi input control lain seperti gamepad, mouse maupun via network

* TankVFxController
  
  class ini mengatur berbagai macam visual aspek dari tank, seperti overlay UI, gun loading indicator, gun aim indicator

* TankSFxController

  class ini mengatur berbagai macam audio aspek dari tank, seperti suara mesin, suara gun firing 

* TankDriveController

  class ini memproses data input dari InputController menjadi data "matang" yang akan digunakan oleh `TankKinematicController`

* TankGunController

  class ini memproses data input untuk proses gun aiming dan firing

* TankKinematicController

  class ini mengatur bagaimana tank akan bergerak, dimana pergerakannya akan mengikuti output dari `TankDriveController`

![class diagram](https://user-images.githubusercontent.com/4237078/105230234-a0bf1a00-5b97-11eb-8a8b-d23e10df19df.JPG)

[ next : [Project Structure](https://github.com/uraymeiviar/UnityTankMP/wiki/Project-Structure) ]