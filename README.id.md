# Lab AI

15 game kecil di browser untuk belajar cara kerja AI, di mana AI sering salah, dan cara memakainya dengan jujur. Dibuat untuk pelajar SMA. [Read in English](README.md)

![Halaman depan Lab AI](docs/lab-ai.jpg)

## Cara main

**[Main langsung di browser](https://thehushednest.github.io/lab-ai/id/)**. Bisa di HP, dan tidak perlu memasang apa pun.

Kalau mau menyimpannya, unduh `id/index.html` lalu buka. Tombol **EN** di atas untuk pindah ke bahasa Inggris. Internet hanya dipakai untuk memuat jenis huruf.

## Daftar game

| Topik | Game |
|---|---|
| Dasar AI | AI atau Bukan?, Sortir Tiga Lingkaran, Latih AI Kenali Hewan |
| Etika AI | Sidang Zona AI, Disclosure Detektif |
| Cek fakta | Buru Hoaks 5C, Asli atau Deepfake?, Rantai Sebar |
| Prompt | Prompt Quest, Bengkel Prompt, Tebak Promptnya |
| Privasi | Jejak Digital, Bocor! |
| Masa depan | Kartu Masa Depan 2035, Karier Radar |

Orang, sekolah, dan pesan di dalam game semuanya karangan. AI-nya hanya simulasi: tidak ada yang dikirim ke model AI sungguhan.

## Mengubah isinya

Tiap bahasa ada di satu file (`index.html` bahasa Inggris, `id/index.html` bahasa Indonesia), dengan HTML, CSS, dan JavaScript biasa. Daftar game ada di `ITEMS`, dan tiap game ada di `GAME["nama"]`. Ukurannya sekitar 8 MB karena gambarnya ada di dalam file itu. Kalau mengubah cara main sebuah game, ubah di kedua file.

Menemukan bug atau punya ide game? Silakan buka issue.
