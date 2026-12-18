# Kalkulator RMD-115N — Natural Display

Kalkulator scientific berbasis web (PWA) dengan tampilan *natural display*: pecahan bertumpuk, akar, pangkat, integral, dan Σ tampil seperti di buku. Aplikasi ini bisa dipasang ke home screen Android dan tetap jalan tanpa internet.

Program Create By Ramdan

## Isi folder

| File | Fungsi |
|---|---|
| `index.html` | Seluruh aplikasi (tampilan + mesin hitung) |
| `manifest.webmanifest` | Data aplikasi untuk "Tambahkan ke Layar Utama" |
| `sw.js` | Supaya bisa dibuka offline |
| `icons/` | Ikon aplikasi |

## Cara upload ke GitHub Pages

1. Login ke github.com, lalu klik **New repository**. Beri nama, misalnya `kalkulator`, pilih **Public**, lalu klik **Create repository**.
2. Di halaman repo, klik **uploading an existing file**. Seret semua isi folder ini (`index.html`, `manifest.webmanifest`, `sw.js`, `README.md`, dan folder `icons`), lalu klik **Commit changes**.
3. Buka **Settings → Pages**. Pada *Source* pilih **Deploy from a branch**, branch **main**, folder **/(root)**, lalu klik **Save**.
4. Tunggu 1–2 menit. Alamat aplikasinya akan muncul di halaman Pages, bentuknya `https://USERNAME.github.io/kalkulator/`.

## Pasang di HP Android

1. Buka alamat tadi di **Chrome**.
2. Ketuk menu **⋮** lalu pilih **Instal aplikasi** atau **Tambahkan ke Layar utama**.
3. Ikon kalkulator akan muncul di home screen. Aplikasi terbuka layar penuh tanpa bar browser dan bisa dipakai offline.

**Update:** setelah mengganti `index.html`, naikkan versi di `sw.js` (`rmd-calc-v1` → `rmd-calc-v2`). Setelah itu, buka aplikasi dua kali di HP supaya versi baru terambil.

## Fitur

- **COMP**: hitung umum dengan pecahan, pecahan campuran, √, ∛, ⁿ√, x², x³, xⁿ, x⁻¹, x!, log, logₐb, ln, 10ˣ, eˣ, sin/cos/tan beserta inversnya, hyp (sinh, cosh, tanh dan inversnya), Abs, %, nPr, nCr, Pol/Rec, Rnd, Ran#, π, e, ×10ˣ, °′″, DRG▸, ENG, dan S⇔D.
- **Kalkulus**: ∫dx (Gauss-Kronrod), d/dx, dan Σ.
- **CALC & SOLVE**: isi nilai variabel ke rumus, atau cari akar persamaan (misalnya `X²−2` atau `Y=2X+1`).
- **Memori**: variabel A–F, X, Y, M (STO/RCL, M+/M−), Ans, dan riwayat (▲▼).
- **STAT**: 1-VAR dan 7 jenis regresi (A+BX, kuadratik, ln X, e^X, A•B^X, A•X^B, 1/X), dengan opsi kolom FREQ.
- **BASE-N**: DEC, HEX, BIN, OCT, plus and/or/xor/xnor/Not/Neg.
- **EQN**: SPL 2 dan 3 variabel, persamaan kuadrat, dan persamaan kubik (termasuk akar kompleks; akar kuadrat ditampilkan eksak, misalnya (1+√5)/2).
- **TABLE**: tabel f(X) dengan Start/End/Step, maksimal 30 baris.
- **CONST**: 20 konstanta fisika. **CONV**: 30 konversi satuan, termasuk kN▸kgf dan MPa▸kgf/cm².
- **SETUP**: MthIO/LineIO, Deg/Rad/Gra, Fix/Sci/Norm, ab/c atau d/c, frekuensi STAT, dan getar tombol.
- Semua memori dan setelan tersimpan otomatis di HP.

## Cara pakai singkat

- **SHIFT** dan **ALPHA** mengaktifkan fungsi berlabel kuning dan merah di atas tombol.
- **◀ ▶** menggeser kursor. Untuk keluar dari kotak pecahan atau akar, tekan ▶.
- **▲ ▼** berpindah antara pembilang dan penyebut. Setelah hasil keluar, tombol ini memanggil riwayat.
- Tahan **DEL** atau tombol panah untuk mengulang.
- **MODE** memilih mode, **SHIFT MODE** membuka SETUP, dan **SHIFT 9** membuka CLR (reset).
- Di mode STAT, isi data lalu tekan **AC** untuk kembali ke layar hitung. **SHIFT 1** memanggil n, x̄, σx, A, B, r, ŷ, dan seterusnya.
- Di mode EQN, isi koefisien, lalu tekan **=** saat tidak ada yang sedang diketik untuk menyelesaikan. Gunakan ▼ untuk melihat solusi berikutnya.
