# Aturan proyek

- Baca `PRD.md`, `DESIGN.md`, `ARCHITECTURE.md` sebelum mengubah kode.
- Aplikasi single-file `index.html`. Jangan menambah framework atau build step.
- Jangan memakai gradien, glow, blur, atau emoji di antarmuka. Ikon = SVG inline.
- Semua angka memakai font mono + tabular-nums (kelas `tabular-nums`).
- Gunakan hanya warna dari token `DESIGN.md`.
- Tidak boleh `alert`/`confirm`/`prompt`. Gunakan modal dan toast.
- Bungkus akses `localStorage` dengan try/catch.
- Setelah perubahan: jalankan pemeriksaan sintaks (lihat `ARCHITECTURE.md` bagian 12).
