Bagian ini akan menjelaskan bagaimana setiap komponen dari game disusun dan saling berkomunikasi,
terdapat 6 object utama :
* GameManager

  object ini mengatur state dari game, memasukkan player ke game, instantiate gameobject dan mendelete game object, object ini merupakan object utama dari game dalam bentuk singleton (hanya ada satu instance dari class ini per aplikasi)

* GameArena
  
  object ini adalah arena tempat player bermain, dimana child dari object ini kebanyakan akan berisi art/props asset dari game, object ini dipisahkan dengan alasan supaya game logic independen dari player, entity tank pemain dan game logic, selain itu juga agar mudah untuk ditambahkan level atau arena lain, tanpa harus memiliki ketergantungan dari game logic

  GameArena dibuat dalam bentuk prefab, dimana root gameobject dari prefab ini akan selalu memiliki Component (script) `GameArena`

* TankPlayer

  object ini merepresentasikan pemain dalam game, tetapi terpisah dari object yang dimainkan (tank) oleh player tersebut, object ini dipisah antara `TankPlayer` dan `Tank` nya sendiri dengan alasan, agar game dapat lebih fleksibel untuk dikembangkan apabila ingin satu player mengontrol lebih dari satu `Tank` dan agar terdapat pemisahan jelas antara attribute player seperti score, nama player, state, IP address, control setting dan attribute tank sendiri seperti color, hit point, dan logic controllernya

* Tank

  object tank merupakan prefab yang akan di-instantiate oleh `GameManager` dan diberikan kepada `TankPlayer` untuk dikontrol, dengan membuat object tank sebagai prefab membuka kemungkinan untuk game memiliki berbagai jenis tank yang bisa dipilih oleh `TankPlayer`

* TankShell

  object ini merupakan peluru yang di-instantiate oleh `Tank` ketika dia melakukan firing, object ini setelah ditembakkan memiliki logic atau behaviour yang independen yang dapat dianggap sebagai game entity sendiri yang akan meledak ketika dia menabrak object lain, didalam object ini akan terdapat, attribute peluru seperti, max-damange, explosion radius, initial velocity, dan audio source

* Explosion

  object ini merupakan object visual yang dibuat terpisah karena game akan memiliki berbagai macam explosion event, seperti ketika tank menembakkan peluru akan terdapat ledakan di moncong gun, kemudian ketika shell menabrak, atau ketika tank hancur. sehingga ketika event itu terjadi, GameManager atau object lain hanya butuh meng-instantiate object ini

![class diagram](https://user-images.githubusercontent.com/4237078/105230234-a0bf1a00-5b97-11eb-8a8b-d23e10df19df.JPG)