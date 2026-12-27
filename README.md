# Block Blast 3D — POV Tangan

Versi 3D dari Block Blast: papannya **berdiri tegak menjulang** di depan kamu, dilihat dari **sudut pandang orang pertama**. Kamera jadi kepala kamu, dua tangan 3D ngangkat blok dari rak bawah, dan kepala ikut noleh + miring dikit ke arah sel yang kamu tuju.

Cuma **satu file HTML** (`index.html`), nggak perlu install, nggak perlu build — tinggal buka di browser HP.

**Main langsung:** https://zallxdpe.github.io/3d-blockblast/

---

## Cara main

1. **Tap blok di rak bawah** — tangan kamu ngangkat bloknya. Tap lagi buat batal.
2. **Tap sel di papan** buat naruh. Kotak bayangan **hijau** = pas, **merah** = nggak muat. Bisa juga **drag** blok dari rak langsung ke papan, terus lepas.
3. **Baris atau kolom yang penuh bakal jebol.** Jebol lebih dari satu sekaligus = combo, skornya makin gede.
4. **Geser layar di luar papan** buat toleh kiri/kanan/nunduk (lihat sekitar). Di popup game over ada tombol **Lihat Papan Dulu** kalau mau ngintip papan sebentar.
5. Kalau sisa blok di rak **nggak ada yang muat**, game selesai. **Rekor disimpan otomatis** di browser (localStorage).

## Kontrol

| Aksi | Gesture |
|---|---|
| Pilih blok | Tap kartu blok di rak bawah |
| Taruh blok | Tap sel di papan (setelah pilih blok) |
| Drag & taruh | Tahan kartu blok, geser ke papan, lepas |
| Lihat sekitar | Geser (drag) di area layar yang bukan papan |
| Batal pilih | Tap kartu blok yang lagi dipegang |
| Suara on/off | Tombol speaker di kanan atas |
| Mulai ulang | Tombol putar di kanan atas (ada konfirmasi) |

## Fitur

- **Papan 8×8 berdiri tegak** di depan mata, menjulang ke atas — bukan papan datar.
- **POV orang pertama**: dua tangan 3D (lengan + jari) nggak pernah lepas dari blok yang dipegang.
- **Kepala ikut gerak**: kamera noleh, nundong, dan miring mengikuti sel yang sedang dituju.
- **33 bentuk blok** (1×1, 1×2, 1×3, 1×4, 1×5, L, J, T, S/Z, kotak 2×2, 3×3, dll) dan 8 warna.
- **Preview bayangan** hijau/merah langsung di papan.
- **Clear baris/kolom**, skor combo (multiplier sampai ×5), animasi blok pecah + partikel.
- **Game over** kalau nggak ada blok yang muat; layar akhir nunjukin skor + rekor.
- **Rekor tersimpan** di browser (`localStorage`), tombol restart dengan konfirmasi.
- **Suara WebAudio** sederhana (pop, jebol, combo, game over) — bisa dimatikan.
- **UI Bahasa Indonesia** santai, tanpa HUD ala-ala game tembak-tembakan.

## Skor

- Blok ditaruh: **+1 per sel**.
- Jebol: `(100 × jumlah garis/kolom + 10 × jumlah sel yang hancur) × multiplier combo`.
- Combo naik kalau jebol berturut-turut tanpa selip (maksimal ×5).

## Teknis

- **Three.js r170** di-load dari CDN (jsDelivr, fallback unpkg) — jadi butuh internet di pembukaan pertama. Kalau CDN gagal, muncul tombol "Coba Lagi".
- Render lewat `WebGLRenderer`, pixel ratio dibatasi maks **2**, geometri low-poly, tanpa shadow map, partikel blok mini.
- Semua bentuk, warna, latar, dan tangan dibuat dari kode — **nggak ada aset gambar eksternal**.
- Logika papan (clear baris/kolom, combo, game over, cari posisi muat) dipisah dan diuji di Node (24 tes).
- Sudah diuji end-to-end di Chromium headless ukuran 360×800 (tap, drag, toleh, deny, game over, restart).

## Catatan

- Diuji di Chromium headless (render software). **Belum dites di HP Android beneran** — di Samsung Galaxy A02s / Adreno 506 harusnya jalan 30–60 fps, tapi itu belum diukur langsung.
- Layar landscape belum dirapikan (papan bisa ketutupan rak bawah) — mainin portrait aja.
- Nama "Block Blast" cuma referensi gaya main; ini proyek iseng, bukan afiliasi resmi game aslinya.

## Lisensi

MIT — lihat [LICENSE](LICENSE).
