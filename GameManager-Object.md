![GameManager](https://user-images.githubusercontent.com/4237078/105529583-2b7b5280-5d19-11eb-81b8-2ec87de545a0.JPG)

GameManager akan berisi 2 script yaitu script `GameManager` sendiri dan component `PlayerInput` yang merupakan representasi dari Hardware input, component ini akan mentrigger event ketika player melakukan interaksi dengan input device, kemudian event dari component ini akan di-subscribe oleh `TankInputController` dari tank yang dimainkan oleh player local

PlayerInput diletakkan di gameobject GameManager hanya karena hanya ada satu object ini dalam setiap aplikasi (mirip dengan GameManager)