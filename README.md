# Petualangan Kebun PAUD

Game ketuk dan seret bergaya pixel 8-bit untuk anak PAUD (usia 3–6 tahun). Anak tidak perlu membaca: setiap soal dibacakan dengan suara, dan jawaban berupa gambar besar.

**Main di browser:** https://nurbaiti29.github.io/petualangan-kebun-paud/

![Tampilan game](screenshot.png)

## Isi permainan

Satu sesi = 8 ronde, 1 bintang per ronde.

| Ronde | Jenis soal | Yang dilatih |
| --- | --- | --- |
| 1 | Ketuk 2 apel | berhitung 1–5 |
| 2 | Seret kupu-kupu ke bunga (warna tertentu) | mengenal warna, motorik halus |
| 3 | Ketuk bentuk bulat / kotak / segitiga | mengenal bentuk |
| 4 | Ketuk hewan yang bersuara "meong" / "wek wek" | mengenal hewan dan suara |
| 5 | Ketuk 3–4 apel | berhitung |
| 6 | Seret 2–3 wortel ke keranjang | berhitung + seret |
| 7 | Ketuk bunga (warna) | mengenal warna |
| 8 | Ketuk apel yang besar | mengenal ukuran |

Prinsip PAUD yang dipakai:

- Tanpa nyawa, tanpa batas waktu, tanpa game over. Salah jawab hanya diulang dengan suara lembut.
- Tombol dan gambar besar, mudah ditekan jari anak.
- Petunjuk otomatis: bila 10 detik tidak ada aksi, gambar yang benar berdenyut dan soal diulang.
- Tombol pengeras suara di kanan atas mengulang soal kapan saja.
- Menu orang tua dikunci soal hitung (8 + 7) agar anak tidak masuk sendiri.

## Cara menjalankan

Buka `index.html` langsung di browser, atau jalankan server statis dari folder ini:

```bash
python -m http.server 8000
```

Lalu buka `http://localhost:8000`.

## Suara narator

Narator memakai suara Bahasa Indonesia bawaan perangkat (Web Speech API). Bila perangkat belum punya suara Indonesia, menu orang tua menampilkan petunjuk pemasangan:

- Windows: Pengaturan > Waktu & Bahasa > Ucapan > Tambah suara > Indonesia.
- Android: Pengaturan > Bahasa & masukan > Output teks-ke-ucapan > unduh Bahasa Indonesia.

Tanpa suara Indonesia, game tetap berjalan dan soal tetap tampil sebagai teks di layar.

## Struktur

```
index.html        seluruh game (HTML, CSS, JS)
assets/font.css   font pixel Press Start 2P (tertanam base64, offline)
```

Grafik dibuat prosedural di canvas (tanpa file gambar), sehingga game tetap ringan dan bisa dimainkan tanpa internet.