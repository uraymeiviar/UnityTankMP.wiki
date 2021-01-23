Dalam setiap room, akan terdapat multiple player client, dan setiap client tersebut akan berperan dalam mengontrol satu atau lebih object didalam game.

object yang dikontrol pemain dikenal dengan istilah OwnedGameObject, sedangkan object yang ada didalam game tetapi dikontrol oleh client lain dikenal dengan istilah RemoteGameObject, selain 2 object tersebut ada juga LocalGameObject, gameobject ini berada didalam game tetapi dikontrol oleh masing-masing client dan tidak dilakukan sinkronisasi sehingga state dari local gameobject tidak harus sama dengan state object tersebut di remote client

# Local GameObject

Umumnya local gameobject adalah object dari game yang tidak berpengaruh terhadap outcome dari game tersebut, contoh sederhananya adalah misal state music didalam game, state ini tidak perlu disinkroniasi atau disamakan datanya, karena walaupun tiap client memainkan musik yang berbeda, outcome dari game tidak terpengaruh.

Contoh lainnya adalah arena atau scene dari game, misalnya object pohon, apabila ketika game start kedua client sudah sepakat untuk melakukan sesi game di arena atau level tertentu, dan masing-masing client sudah memiliki data dari arena tersebut, maka posisi objek pohon tersebut akan sama untuk masing-masing client, sehingga tidak perlu dilakukan sinkronisasi

Umumnya optimasi utama dari networked game adalah membuat sebanyak mungkin object dan komputasi yang local sehingga tidak membutuhkan banyak sinkronisasi, contoh lain dalam konteks lokalisasi komputasi misalnya pergerakan peluru. gameobject peluru dan pergerakannya dapat mempengaruhi outcome dari game, tetapi kita dapat melakukan optimasi sehingga tidak perlu dilakukan sinkronisasi ketika peluru ini bergerak, caranya adalah dengan melakukan kesepakatan bagaimana peluru bergerak dengan parameter tertentu, misal kedua pemain sepakat mengenai rumus balistik ato gravitasi dari physics engine, sehingga ketika player menembakkan peluru, dia hanya perlu memberikan posisi, orientasi dan kecepatan awal dari peluru tersebut, selanjutnya pergerakan peluru dapat dihitung oleh masing-masing client, apabila rumus dan parameter sama, sudah tentu hasil dan pergerakan peluru tersebut akan sama tanpa perlu sinkronisasi data ketika peluru itu bergerak

![diagram](https://user-images.githubusercontent.com/4237078/105614474-3f4bb500-5dfc-11eb-805f-97aea0e37bf1.png)

# Owned vs Remote GameObject

Konsep yang paling umum digunakan untuk mengatur bagaimana sinkronasi dari object game yang dikontrol oleh tiap pemain adalah istilah Object Replication, dimana dalam konsep ini adalah setiap player/client harus selalu membuat object replika dari object yang dibikin (instantiate) oleh remote player.

Selanjutnya replicated object ini akan diberikan ID yang unique dan konsisten dalam game, sehingga ketika client membuat object dengan ID misal 123, maka remote client juga akan membuat object dengan ID yang sama. selanjutnya adalah menyamakan attribute dari object dengan ID 123 ini, attribute disini dapat berupa posisi, 3d object, script, behaviour, warna, nama atau apapun sehingga apa yang dilihat oleh tiap client akan sama

konsep paling sederhana didalam unity untuk melakukan object replication adalah menggunakan Prefab, ketika client membuat (instantiate) sebuah prefab, client tersebut melakukan broadcast atau mengirimkan pesan ke client lain untuk melakukan instantiating prefab yang sama dan memberikan id dari instance prefab tersebut

karena didalam prefab sudah berisi komponen gameobject yang lengkap, termasuk dengan script behaviournya, makan ketika gameobject ini di-instantiate di sisi local ataupun remote, dia akan memiliki behaviour yang sama, langkah selanjutnya yang perlu dilakukan hanyalah mensinkronisasi property atau attribute dari behaviour tersebut

contoh object replication menggunakan prefab yang sederhana misalnya prefab peluru, didalam prefab `TankShell` terdapat komponen unity RigidBody, Collider, dan Script controller. ketika prefab ini di-instantiate, hal yang perlu dilakukan client yang memiliki kontrol terhadap object ini adalah dengan memberikan pesan sebagai berikut

```javascript
InstantiateMessage {
   PrefabName : "Shell",
   ID : 123,
   Owner : Player1",
   InitialPosition : (100,200,0),
   InitialVelocity : (10,0,0),
}
```

agar setiap client yang meng-instantiate object `TankShell` ini dapat memberikan nilai awal sesuai dengan pesan yang dikirimkan owner object ini, maka diperlukan script sederhana dalam prefab `TankShell` ini, misalkan

```C#
class TankShellController : MonoBehaviour
{
   public int id;
   public string owner;
   public init(int id, string owner, Vector3 startVelocity)
   {
       this.id = id;
       this.owner = owner;
       RigidBody selfBody = GetComponent<RigidBody>();
       selfBody.velocity = startVelocity;
   }
}
```

hal yang dilakukan sisi remote ketika menerima pesan instantiate `TankShell` ini adalah sebagai berikut

```C#

public OnNetworkInstantiateMesage(InstantiateMesage message)
{
     GameObject instance = GameObject.instantiate(message.prefabName, message.initialPosisition)
     TankShellController shellController = instance.GetComponent<TankShellController>();
     shellController.init(message.id, message.owner, message.initialVelocity)
}

```

setelah kedua sisi meng-instantiate prefab `TankShell` ini, maka pergerakan peluru di setiap client akan sama, karena masing-masing menggunakan initial velocity yang sama, dan script behavior yang sama yaitu `RigidBody` dimana, physics engine unity akan menggerakkan gameobject ini sesuai dengan parameter gravitasi yang disepakati dan parameter velocity yang diterima

sedangkan data yang dikirimkan via network hanyalah data `InstantiateMessage`, ketika pertama kali player menembakkan peluru ini

# Network View

Dengan konsep object replikasi seperti contoh diatas, maka sinkronisasi dari tiap gameobject dapat dilakukan oleh script behaviour yang berjalan dimasing-masing object, dimana setiap gameobject bertanggung jawab untuk mensinkronkan attribute dan property dia kepada padanan atau replika object dia di sisi remote, sedangkan script behaviour yang berjalan di sisi remote bertanggung jawab untuk menerima update dari attribute dan meng-aplikasi-kan data tersebut pada objek replika yang sudah di-instantiate

konsep setiap object memiliki behaviour yang bertanggung jawab untuk mereplika behaviour object di sisi remote dikenal dengan istilah NetworkView, didalam engine PhotonView, script behaviour yang digunakan adalah `PhotonView`, `PhotonView` diletakkan pada setiap gameobject yang akan melekukan object replication.

Komponen PhotonView yang diletakkan pada GameObject akan melakukan sinkronisasi ID dari gameobject, sedangkan untuk mensinkronisasi data atau attribute lain kita perlu membuat behaviour script yang diturunkan (inhherited) dari class PhotonView ini.

Untuk tahap awal, kita hanya perlu mensinkronisasi transform dari gameobject yang dikontrol pemain, dan PhotonEngine sudah memiliki class turunan `PhotonView` ini yang dinamakan `PhotonTransformView` untuk mensinkronkan transform dari gameobject diamana komponen ini dipasang, dan satu lagi yang akan kita gunakan adalah `PhotonRigidBodyView` untuk mensikronkan attribute rigidbody seperti pergerakan peluru diatas