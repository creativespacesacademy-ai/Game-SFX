# Retro Game SFX

512 efek suara game retro 8-bit, sudah dirapikan ke 18 folder sesuai momen di video: koin, level up, error, pop-up, lompat, ledakan, laser, dan lainnya.

## Cara pakai

**Manual di editor:** klik **Code > Download ZIP**, lalu ambil file WAV dari folder `Retro Game SFX/`.

**Lewat git:**

```
git clone https://github.com/creativespacesacademy-ai/Retro-Game-SFX.git
```

**Lewat Claude:** download `retro-game-sfx-kit.skill`, lalu tambahkan sebagai skill. Suaranya sudah ada di dalam file itu.

## Isi repo

| File | Isi |
|---|---|
| `Retro Game SFX/` | 512 file WAV, mono 44,1 kHz 16-bit |
| `catalogue.md` | Daftar suara: durasi, titik sinkron, bentuk, saran volume |
| `sounds.json` | Data lengkap tiap suara |
| `retro-game-sfx-kit.skill` | Paket skill untuk Claude |

## Tips

- Banyak suara yang kencang. Di bawah voiceover, turunkan sekitar 12 dB, atau ikuti kolom gain di `catalogue.md`.
- File dengan kata `loop` di namanya bisa diulang tanpa terdengar putus.
- Pengelompokan mengikuti kategori asli pembuatnya dan angkanya dihitung dari audio, jadi tetap dengarkan dulu sebelum dipakai.

## Lisensi dan kredit

Semua suara dibuat oleh **Juhani Junkala (SubspaceAudio)** dan dirilis dengan lisensi [CC0 1.0](https://creativecommons.org/publicdomain/zero/1.0/): bebas dipakai, termasuk untuk komersial, tanpa wajib kredit.

Sumber asli: [512 Sound Effects (8-bit style) di OpenGameArt](https://opengameart.org/content/512-sound-effects-8-bit-style). Catatan asli pembuatnya ada di `Retro Game SFX/INFO.txt`.
