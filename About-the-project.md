![Original Tutorial](https://user-images.githubusercontent.com/4237078/105229260-3e194e80-5b96-11eb-862e-d9e23090777e.JPG)

Project ini merupakan modifikasi dari tutorial Unity di [Unity Learn](https://learn.unity.com/project/tanks-tutorial?uv=5.x), 90% asset berasal dari project unity learn tersebut, namun seluruh script dan game logic menggunakan code baru yang disesuaikan untuk target tutorial ini yaitu mengenai multiplayer game

![Networked Game](https://user-images.githubusercontent.com/4237078/105229026-e975d380-5b95-11eb-85e6-f57998835655.JPG)

Arsitektur dari game dibuat sedemikian rupa sehingga mempermudah pemahaman dalam proses development multiplayer game. Tutorial akan melalui 4 tahap utama development yaitu
1. import original project dari [Unity Learn](https://learn.unity.com/project/tanks-tutorial)
2. menggunakan asset dari project original, tapi menggunakan code/script yang baru
3. extends offline game code menjadi networked game
4. melakukan improvement dalam networked game

development dimulai dari game offline multiplayer yang sudah berjalan dan bisa dimainkan (tahap-2), kemudian dilakukan perubahan seminimal mungkin sehingga dapat dirubah menjadi networked multiplayer game (tahap-3), proses modifikasi ini membutuhkan basis atau struktur code yang **fleksibel **dengan tujuan akhir game networked multiplayer.

Oleh karena itu code dan script dari original project seluruhnya **di-replace** karena tujuan tutorial yang original adalah membuat simple offline game, sehingga apabila dilakukan perubahan dari code original ke project networked multiplayer akan membutuhkan terlalu banyak perubahan, banyaknya perubahan ini ditakuti akan mempersulit pemahaman tutorial ini, dimana inti tutorial tahap-3 adalah menitik beratkan pada perbedaan kecil antara offline dan networked code

proses development dari tahap-2 ke tahap-3 diharapkan dapat memberikan gambaran kepada pembaca bagaimana mempersiapkan struktur atau arsitektur dari game untuk networked play dengan cara mendevelop offline gameplay terlebih dahulu sampai game playable secara offline, kemudian development selanjutnya adalah melakukan modifikasi seminimal mungkin dari existing code yang sudah well-tested

Pembaca dapat membaca dan mengikuti tutorial [original](https://learn.unity.com/project/tanks-tutorial) untuk mendapatkan gambaran bagaimana gameplay dari project dan bagaimana game tersebut di buat, namun tahap-2 tutorial ini hanya menggunakan asset dan gameplay dari tahap-1, seluruh strutktur logic akan berbeda dengan project original walaupun targetnya tetap game yang sama dengan project original

dengan mengikuti tutorial original dan tutorial tahap-2 diharapkan memberikan gambaran dan perbandingan bagaimana perbedaan perencanaan game development untuk target offline (original tutorial) dan target networked game

[[ Next : Git Branches and Releases ]](https://github.com/uraymeiviar/UnityTankMP/wiki/Git-Branches-and-Releases)