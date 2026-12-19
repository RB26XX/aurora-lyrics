# Aurora Lyrics
Web app statis untuk audio lokal dan lirik LRC yang dimiliki atau berizin. Tidak terhubung ke Spotify. Demo adalah lirik orisinal tanpa audio. File audio dan LRC diproses di browser, tidak dikirim ke server. Pilihan file perlu diulang setelah reload.

## Instal di iPad
1. Ekstrak ZIP di Files, buka github.com, buat repository publik `aurora-lyrics`.
2. Upload semua file dalam folder hasil ekstrak ke root repo (bukan folder induknya). Commit.
3. Settings > Pages > Build and deployment > Deploy from a branch > main > / (root) > Save.
4. Buka URL Pages yang ditampilkan GitHub di Safari. Share > Add to Home Screen > Add. Aktifkan Open as Web App jika ada.
5. Tekan Play untuk demo, atau impor audio dan LRC yang sesuai. Mode Fokus menyembunyikan pengaturan. Setelah kunjungan online berhasil, shell aplikasi dapat dibuka offline bila cache browser tetap tersedia.

LRC contoh: `[00:05.00]Baris lirik milikmu`. Satu baris per timestamp. Mendukung beberapa timestamp per baris dan offset LRC.
