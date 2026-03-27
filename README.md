Muhammad Rafi Sugianto / 2406357135

Dalam menegrjakan tutorial 6, saya mengerjakan tutorial ini sesuai apa yg diarahkan pda panduan
- Membuat menu utama dengan MarginContainer, HBoxContainer, VBoxContainer, CenterContainer
- Main menu pada awalnya hanya berisi title, tombol new game, dan tombol stage select
- Selanjutnya, membuat tombol new game menjadi clickable, saya mengarahkan tombol new game ke Level 1 sesuai arahan pada tutorial
- Membuat life counter, mulai dari membuat script global untuk lives player, lalu membuat GUI scene sesuai arahan pada tutorial
- Kemudian, membuat screen game over, dengan texturerect yg diberi warna merah, menambahkan text Game Over menggunakan label, kemudian mememasukkan kondisi dimana jika lives == 0 maka akan pindah ke screen game over

Latihan mandiri:
- Fitur yg saya pilih untuk diimplementasikan adalah tombol pada layar game over untuk kembali ke menu utama dan fitur select stage.
- Untuk membuat layar tombol pada layar game over untuk kembali, saya menambahkan LinkButton sebagai child dari scene game over, kemudian membuat script agar ketika diklik kembali ke screen main menu
- Selanjutnya, saya membuat scene baru utnuk level selection, dan menambahkan 2 child LinkButton, masing2 untuk Level 1 dan Level 2, keduanya saya hubungkan masing2 ke scene Level 1 dan Level 2
- Kemudian, pada main scne, di LinkButton pemilihan level, saya membuat script untuk menghubungkan tombol tsb agr ketika dklik maka scene berpindah ke level selection
- Terakhir, saya menambahkan tombol return juga pada scene win screen, sehingga saat player win, mereka bisa kembali ke main menu