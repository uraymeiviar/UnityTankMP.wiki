![file structure](https://user-images.githubusercontent.com/4237078/105529425-f66f0000-5d18-11eb-9fa3-4ab8aa2ada6d.JPG)

File struktur dari project menggunakan folder sesuai dengan tipe file yang terkandung, didalam folder script akan terdapat sub-folder `base` dan `impl`, dimana script didalam `base` akan berisi script yang memiliki logic atau fungsi yang common antara game offline dan networked

![scene hierarchy](https://user-images.githubusercontent.com/4237078/105529557-21595400-5d19-11eb-8420-ea99cfe76701.JPG)

hierarchy utama dari game hanya akan berisi object `GameManager`, object `Arena` dapat di instantiate secara runtime, ataupun preloaded dalam scene, sedangkan object `Player-xx-Tank` merupakan gameobject yang dimainkan player, object ini akan di instantiate runtime dan akan berada dibawah gameobject arena sebagai parent nya

`MainCamera` dan main `Light` (sun) dari game, masuk didalam prefab setiap arena, agar setiap arena dapat memiliki camera spot atau posisi yang berbeda2 terganteung karakteristik dari arena tersebut

gameobject `SpawnPoint` merupakan placeholder untuk titik re-spawn player, object ini diletakkan didalam prefab arena sehingga level designer dapat mudah mengatur posisi start awal dari tank
 
[ Next : [Tank GameObject](https://github.com/uraymeiviar/UnityTankMP/wiki/Tank-GameObject) ]
