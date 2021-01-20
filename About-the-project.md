Project ini merupakan modifikasi dari tutorial Unity di [Unity Learn](https://learn.unity.com/project/tanks-tutorial?uv=5.x), 90% asset berasal dari project unity learn tersebut, namun seluruh script dan game logic menggunakan code baru yang disesuaikan untuk target tutorial ini mengenai multiplayer game

Arsitektur dari game dibuat sedemikian rupa sehingga mempermudah pemahaman dalam proses development multiplayer game, dimana dimulai dari game offline multiplayer yang sudah berjalan, kemudian dilakukan perubahan seminimal mungkin sehingga dapat dirubah menjadi multiplayer game, untuk proses modifikasi dibutuhkan basis atau struktur code yang fleksibel dengan tujuan akhir multiplayer, oleh karena itu code dan script dari original project seluruhnya di-replace karena tujuan tutorial yang original adalah membuat game simple offline

tutorial akan melalui 4 tahap utama yaitu
1. import original project dari Unity Learn
2. menggunakan asset dari project original, tapi menggunakan code/script yang baru
3. extends offline game code menjadi networked game
4. melakukan improvement dalam networked game