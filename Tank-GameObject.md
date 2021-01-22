Berikut adalah struktur prefab dari object tank

![tank prefab](https://user-images.githubusercontent.com/4237078/105529456-025ac200-5d19-11eb-92ac-9102b7b58845.JPG)

didalam prefab sudah terdapat audio source (engine dan gun), 3D UI (Ground canvas dan Screen canvas), trail particle, dan transform dari arah gun `FireTransform`

GroundCanvas merupakan parent dari UI yang akan mengikuti tank dibagian bawah tank tersebut (sejajar dengan ground), sedangkan ScreenCanvas merupakan parent dari UI yang akan selalu camera facing, diantaranya akan digunakan untuk menampilkan nama player dan health bar tank

Berikut adalah component/script dalam setiap tank prefab, sesuai dengan gambar class diagram di bagian [Game Architecture](https://github.com/uraymeiviar/UnityTankMP/wiki/Game-Architecture)

![Tank Component](https://user-images.githubusercontent.com/4237078/105529497-0daded80-5d19-11eb-858e-081d81d577fb.JPG)

[ next : [GameManager Object](https://github.com/uraymeiviar/UnityTankMP/wiki/GameManager-Object) ]
