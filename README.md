# AI vs Human Trading Dashboard

Dashboard statis untuk membandingkan hasil hipotetis sinyal Claude dengan hasil trading aktual pengguna.

## Jalankan lokal
Buka `index.html` di browser modern.

## Deploy gratis dengan GitHub Pages
1. Buat repository baru di GitHub, misalnya `ai-vs-human-trading`.
2. Upload `index.html` dan file `README.md` dari folder ini ke root repository.
3. Buka **Settings → Pages**.
4. Pada **Build and deployment**, pilih **Deploy from a branch**.
5. Pilih branch `main` dan folder `/ (root)`, lalu klik **Save**.
6. Tunggu proses deployment selesai. GitHub akan menampilkan URL publik `https://USERNAME.github.io/REPOSITORY/`.

## Data & privasi
- Record disimpan di `localStorage` browser/perangkat yang digunakan.
- Data tidak tersinkron otomatis antar perangkat dan tidak dikirim ke server.
- Gunakan **Backup JSON** pada tab Jurnal untuk menyimpan salinan. **Import JSON** untuk memulihkan.
- Jangan memasukkan password broker, API key, atau informasi akun sensitif.

## Catatan metodologi
- WAIT dikecualikan dari win rate dan P&L trade.
- P&L Claude adalah simulasi/backtest manual berdasarkan aturan entry/exit yang ditetapkan, bukan transaksi live.
- Untuk perbandingan adil, tetapkan entry, exit, spread, komisi, slippage, dan risiko yang sama.
- Statistik historis bukan jaminan hasil masa depan.
