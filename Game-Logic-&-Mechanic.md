# GamePlay
* setiap pemain mengontrol satu tank
* game terdiri dari multiple round
* pemenang game ditentukan dari score terbesar, 
* pemain mendapatkan score +1 ketika memenangkan tiap round
* round berakhir ketika jumlah tank yang masih hidup tersisa 1
* round berakhir dengan draw ketika kedua tank secara bersamaan mati
* setiap tank memiliki hit point awal yang sama
* hit point berkurang ketika tank lawan berhasil melakukan damage kepada tank pemain
* jumlah hit point yang berkurang dihitung dari besar damage peluru
* besar damage peluru dihhitung dari radius ledakan ( makin dekat, damagenya makin besar)

# Game State

![state](https://user-images.githubusercontent.com/4237078/105232297-c4d02a80-5b9a-11eb-9da5-3fcee5aa5d77.JPG)

* state awal dari state `init` dimana game akan meload arena dan tank
* state `Wait Player Join` akan aktif ketika game masih belum memiliki pemain yang lengkap
* state `Wait Player Ready`aktif ketika game memiliki pemain yang lengkap, dan masing-masing pemain melakukan inisialisasi pada tank nya
* state `Round playing` adalah state game aktif, hingga ditemukan pemenang, game akan kembali ke state `Wait Player Ready` dalam setiap akhir round, apabila salah satu pemain memiliki score yang sudah cukup untuk memenangkan game, maka state akan berpindah ke state `Game End`

selain state dari game, terdapat pula state dari player sendiri

* player state `init` ketika player sedang melakukan loading di awal game
* player state `ready` akan aktif ketika player menunggu game pindah ke state `Round Playing`
* player state `disabled` akan aktif ketika hit point tank pemain sudah habis

# Tank Drive Control
* pemain mengontrol tank dengan memasukkan parameter physics ataupun spatial (position, rotation, velocity, angular velocity, acceleration, angular acceleration, force) kepada component `RigidBody` dari gameobject
* implementasi awal drive control hanya akan menggunakan perhitungan sederhana yaitu mengontrol posisi tank berdasarkan nilai kecepatan tank dihitung dari input
* drive control hanya aktif ketika game dalam state `Round Playing`

# Tank Gun Control
* implementasi awal, pemain mengontrol gun dengan menentukan initial velocity peluru dari tank dengan cara hold aim key
* implementasi selanjutnya dapat dibuat lebih kompleks dengan menentuka rotasi dan elevasi turret tank
* setiap selesai menembak akan ada loading time
* proses menembak adalah dengan melakukan instantiate game object `TankShell`
* `TankShell` akan diberika initial velocity dengan orientasi sesuai dengan transform dari aim vector dari gun tank

![gun state](https://user-images.githubusercontent.com/4237078/105611858-7e710a80-5dea-11eb-80a4-5baacd000394.png)

# Tank Shell
* gameobject TankShell memiliki komponen `RigidBody` dengan initial velocity
* `TankShell` memiliki lifetime, ketika waktunya habis, game object akan meledak dengan sendirinya, dan dihapuskan dari game
* `TankShell` dapat meledak ketika life time habis ataupun ketika terjadi collision dengan collider lain
* `TankShell` akan memberikan damage pada `Tank` pemain ketika `Tank` berada dalam radius explosion dari `TankShell` ketika `TankShell` meledak

