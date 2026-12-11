# Kuis Ilmuwan Data Muda (Associate Data Scientist)

Latihan 50 soal pilihan ganda. Setiap pilihan jawaban dilengkapi pembahasan.
Soal 1–20 bersumber dari FR.IA.05.A Pertanyaan Tertulis Pilihan Ganda; soal 21–50 adalah soal latihan tambahan.

## Fitur
- Mode **Belajar** (pembahasan langsung muncul setelah setiap jawaban) dan mode **Ujian** (pembahasan muncul di akhir)
- Pilihan 50 soal atau 20 soal acak, dengan urutan soal dan pilihan jawaban yang bisa diacak
- Nilai akhir, capaian per topik, pembahasan semua soal, dan tombol "Ulangi soal yang salah"
- Pintasan keyboard: A–D / 1–4 untuk memilih jawaban, ← → untuk berpindah soal
- Bisa dicetak atau disimpan sebagai PDF
- Hanya satu file (`index.html`), tanpa server dan tanpa instalasi

## Cara upload ke GitHub Pages
1. Buat repository baru di GitHub (misalnya `kuis-data-science`) dengan visibilitas **Public**.
2. Klik **Add file → Upload files**, lalu unggah `index.html` (dan `README.md`). Klik **Commit changes**.
3. Buka **Settings → Pages**. Pada **Source**, pilih **Deploy from a branch**, Branch **main**, folder **/(root)**, lalu klik **Save**.
4. Tunggu 1–2 menit. Kuis dapat diakses di `https://USERNAME.github.io/kuis-data-science/`.

## Mengubah soal
Bank soal ada di bagian `const BANK = [...]` dalam `index.html`. Setiap soal ditulis dalam format berikut:

```js
{t:"Topik", q:"Pertanyaan", o:[
  ["Pilihan A","Pembahasan A"],
  ["Pilihan B","Pembahasan B"],
  ["Pilihan C","Pembahasan C"],
  ["Pilihan D","Pembahasan D"]], a:1}   // a = indeks jawaban benar (0=A, 1=B, 2=C, 3=D)
```

Teks di antara tanda `` ` `` ditampilkan sebagai kode. Batas lulus latihan diatur di `const PASS = 75;`.
