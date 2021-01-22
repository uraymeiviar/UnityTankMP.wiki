![GameManager](https://user-images.githubusercontent.com/4237078/105529583-2b7b5280-5d19-11eb-81b8-2ec87de545a0.JPG)

GameManager akan berisi 2 script yaitu script `GameManager` sendiri dan component `PlayerInput` yang merupakan representasi dari Hardware input, component ini akan mentrigger event ketika player melakukan interaksi dengan input device, kemudian event dari component ini akan di-subscribe oleh `TankInputController` dari tank yang dimainkan oleh player local

PlayerInput diletakkan di gameobject GameManager hanya karena hanya ada satu object ini dalam setiap aplikasi (mirip dengan GameManager)

berikut adalah implementasi dari base class `GameManager`

![gamemanager script](https://user-images.githubusercontent.com/4237078/105537069-f1637e00-5d23-11eb-9ee2-319e299a30ed.png)

script ini memiliki 3 fungsi utama yaitu

* mengatur state dari game

  ![state control code](https://user-images.githubusercontent.com/4237078/105537025-dee94480-5d23-11eb-9412-c9582f257d09.png)

  method `SetState(GameState)` akan terdapat logic ketika game berpindah state, sedangkan method `Update___()` akan berisi logic yang dijalankan setiap frame ketika game dalam state tersebut. Diagram diatas menggambarkan seluruh state dari game dan logic yang akan dipanggil oleh game pada state tersebut

* mengatur player (join, leave)

  berikut adalah base implementation ketika ada player yang join dan leave game, implementasi ini akan di override oleh class turunannya tergantung dari tipe gamenya offlien atau networked, untuk game offline, player join akan dilakukan sendiri oleh `LocalGameManager` sedangkan untuk networked game player join logic akan dijalankan ketika ada event player join dari network 

  ![player manager](https://user-images.githubusercontent.com/4237078/105537108-ff190380-5d23-11eb-9e3d-0e901075c26e.png)

* mengatur instantiating object

  instantiating dari gameobject di unity dapat dilakukan dengan memanggil `GameObject.Instantiate()`, fungsi didalam GameManager ini hanya wrapper dari method tersebut, wrapper ini dibuat agar implementasi class turunan dari `GameManager` ini dapat melakukan override, contohnya adalah dalam mode networked kadang instantiating gameobject membutuhkan sinkronisasi dengan remote client, sehingga ketika script memanggil `GameManager.Instantiate()` akan memiliki interface method yang konsisten tetapi akan bekerja berbeda antara offline dan networked game

  ![game instantiating](https://user-images.githubusercontent.com/4237078/105537194-21128600-5d24-11eb-8a5b-b8c535aa274c.png)