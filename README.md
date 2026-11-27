# XAUUSD AI Trading Journal

Dashboard statis untuk mencatat analisis XAUUSD, zona, SL/TP, confluence teknikal, evaluasi sinyal AI, dan eksekusi pribadi yang opsional.

## Upload / update ke GitHub Pages
1. Ekstrak ZIP.
2. Upload `index.html` dan `README.md` ke root repository GitHub kamu.
3. Jika diminta, pilih **Commit changes**. File `index.html` lama akan tergantikan oleh versi baru.
4. Pastikan Settings → Pages → Deploy from a branch → `main` → `/(root)`.
5. Tunggu deploy selesai, lalu refresh website dengan Ctrl+F5.

## Mode
- **AI Only**: catat sinyal Claude walau kamu tidak entry.
- **AI + Human**: catat sinyal AI dan, jika dicentang, transaksi yang benar-benar kamu lakukan.
- **Manual Only**: catat transaksi sendiri.

## Catatan penting
- Data disimpan di localStorage browser/perangkat. Backup JSON berkala; data tidak otomatis sinkron antarperangkat.
- Dashboard tidak terhubung otomatis ke Claude, TradingView, broker, atau harga live.
- AI outcome harus dinilai berdasarkan aturan evaluasi yang ditentukan sebelumnya, bukan sekadar arah candle sesaat.
- Batas 150 pips divalidasi pada field jarak SL. Definisi pip XAUUSD, kontrak, lot minimum, spread, slippage, dan konversi USC berbeda antarbroker.
- Modal acuan 488.57 USC ditampilkan sebagai konteks. Contoh risiko 0.5% = sekitar 2.44 USC, bukan saran finansial atau pengganti kalkulasi lot broker.
- RR di jurnal perlu diinput/diperiksa sesuai satuan pip broker. Jangan menganggap RR otomatis valid hanya dari angka harga jika spesifikasi pip belum dipastikan.
