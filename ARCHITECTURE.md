# ARCHITECTURE — Jadi Timothy Ronald

**Dokumen terkait:** `PRD.md` (apa yang dibangun), `DESIGN.md` (tampilan)
**Tujuan dokumen:** panduan teknis dan daftar tugas untuk implementasi final (misalnya lewat OpenCode).

---

## 1. Ringkasan

Aplikasi client-side murni. Tidak ada server, build step, atau database.

| Aspek | Keputusan |
| :--- | :--- |
| Bentuk | Single-file `index.html` (HTML + CSS + JS dalam satu berkas) ditambah berkas PWA kecil |
| Styling | Tailwind CSS via CDN (`https://cdn.tailwindcss.com/3.4.17`) dengan `tailwind.config` berisi token `DESIGN.md` |
| Font | Google Fonts: Plus Jakarta Sans, JetBrains Mono |
| Chart | Canvas 2D buatan sendiri (tanpa library) |
| State | Satu objek global `S` + render imperatif |
| Penyimpanan | `localStorage` |
| Feed crypto | WebSocket publik Bybit, fallback ke simulator |
| Audio | Web Audio API (osilator sintetis) |
| PWA | `manifest.json` + `sw.js` |

Alasan single-file: dibagikan dan di-host sebagai satu berkas statis (GitHub Pages, Netlify, Cloudflare Pages), tanpa toolchain.

## 2. Struktur Berkas

```
/
├── index.html        # seluruh aplikasi
├── manifest.json     # PWA manifest
├── sw.js             # Service Worker
├── icons/
│   ├── icon-192.png
│   ├── icon-512.png
│   └── icon-maskable-512.png
├── PRD.md
├── DESIGN.md
├── ARCHITECTURE.md
└── AGENTS.md         # opsional: aturan untuk OpenCode (lihat bagian 10)
```

Berkas referensi saat ini: `jadi_timothy_ronald_pwa_trading_lifestyle_simulator.html` (kode asli, sumber kebenaran) dan prototype `jadi-timothy-ronald.html` (versi ringkas yang disamakan dengan kode asli). Jika keduanya berbeda, kode asli menang.

## 3. Organisasi Kode di `index.html`

Urutan bagian di dalam `<script>`, dipisahkan komentar `/* ---------- nama ---------- */`:

| # | Bagian | Isi |
| :--- | :--- | :--- |
| 1 | Konstanta data | `ASSETS`, `RANK_TIERS`, `RUMOR_EVENTS`, `CITY_LOCATIONS`, `JOBS_LIST`, `LIFESTYLE_ITEMS`, `RIVAL_TRADERS` |
| 2 | State & persistensi | Objek `S`, `load()`, `save()` |
| 3 | Utilitas | Format uang/harga, helper buff, `nw()`, `rankOf()` |
| 4 | Market engine | Pembuatan candle awal, tick harga, agregasi timeframe, rumor |
| 5 | Feed | `connectBybit()`, status feed, fallback |
| 6 | Order engine | `submitOrder`, `fillLimit`, `closePosition`, `checkLiquidation`, TP/SL |
| 7 | Render terminal | Header, watchlist, ticket, order book, recent trades, portfolio, tier |
| 8 | Chart | `drawChart()`, interaksi pointer, wheel, pinch |
| 9 | Lifestyle | Scene SVG, mini map, kerja, store |
| 10 | Tutorial & Sultan | Konten statis, kalkulator, vault, leaderboard |
| 11 | UI umum | Toast, modal, audio, confetti |
| 12 | Aksi & event | Delegasi klik lewat atribut `data-a="nama:argumen"` |
| 13 | Loop | `setInterval` 1 detik, boot |

## 4. Model Data

### 4.1 State `S`

```js
S = {
  bal: 5,                 // Dompet Aktif (USD)
  vault: 0,               // Cold Wallet
  own: [],                // index item lifestyle yang dimiliki
  name: 'Timothy',        // nama karakter
  pos: [],                // posisi aktif
  lim: [],                // limit order menunggu
  hist: [],               // jurnal: [teks, pnl]
  en: 100,                // energi 0-100
  job: null,              // { i, t } pekerjaan berjalan
  loc: 'kamar', from: 'kamar', scene: 'kamar',
  cur: 0, cat: 'ALL',     // aset aktif dan filter watchlist
  off: 0, zoom: 70, tf: 1,// offset pan, jumlah candle terlihat, timeframe menit
  ind: { ema, sr, vol, rsi },
  side: 1, ot: 'M',       // 1 Long / -1 Short; M Market / L Limit
  drift: 0, dir: 1,       // rumor aktif
  mode: 'terminal', pt: 'positions',
  snd: 1, lvl: 1, tick: 0
}
```

### 4.2 Entitas

```js
Asset    { t, n, c, g, p, o, u, src, k: Candle[] }   // ticker, nama, kategori, tag, harga, harga acuan 24H, mata uang, sumber
Candle   { o, h, l, c, v }
Position { a, d, m, l, e, tp, sl }                   // indeks aset, arah(+1/-1), margin, leverage, entry
LimitOrd { a, d, m, l, lp, tp, sl }                  // lp = harga limit
```

### 4.3 Persistensi

Disimpan: `bal`, `vault`, `own`, `name`, dan sebaiknya `pos`, `lim`, `hist`, `en` (tambahkan di v1.0 agar posisi bertahan setelah refresh).

Aturan:
- Kunci tunggal berversi, mis. `jtr:v1`, nilai JSON. Sertakan field `v` untuk migrasi.
- `save()` dipanggil setelah setiap perubahan uang, bukan tiap tick (kecuali bunga brankas tiap 5 detik).
- Semua `getItem`/`setItem` di dalam `try/catch`; jika gagal, aplikasi tetap jalan di memori.

## 5. Mesin Pasar

### 5.1 Simulator harga

Tiap tick (1 detik) untuk setiap aset:

```
p = p * (1 + (rand - 0.5) * vol + drift)
```

- `vol` default 0.003; 0.006 untuk aset yang sedang terkena rumor.
- `drift` = ±0.002 selama rumor aktif (18 tick), arah dari `RUMOR_EVENTS`.
- Candle terakhir diperbarui (`c`, `h`, `l`, `v`); candle baru dibuat tiap 8 tick untuk timeframe 1m simulasi. Simpan maksimum 500 candle per aset.
- Riwayat awal 260 candle dibangkitkan dengan random walk agar chart langsung terisi.

### 5.2 Timeframe (sisa v1.0)

Simpan hanya candle dasar 1m. Untuk timeframe `N` menit, agregasi saat render: kelompokkan `N` candle berurutan menjadi `{o: pertama, h: max, l: min, c: terakhir, v: jumlah}`. Cache hasil per `(aset, tf)` dan invalidasi saat candle dasar bertambah.

### 5.3 Rumor otomatis (sisa v1.0)

Pewaktu acak 60-120 detik memilih satu entri `RUMOR_EVENTS`, memanggil fungsi yang sama dengan tombol `Trigger Rumor`.

## 6. Feed Crypto Bybit (sisa v1.0)

```
URL       : wss://stream.bybit.com/v5/public/spot
Subscribe : {"op":"subscribe","args":["kline.1.BTCUSDT","kline.1.ETHUSDT","kline.1.SOLUSDT","publicTrade.BTCUSDT"]}
Ping      : {"op":"ping"} setiap 20 detik
```

> Verifikasi nama topik dan format payload terhadap dokumentasi resmi Bybit V5 sebelum implementasi; format dapat berubah.

Alur:

1. Status `CONNECTING` saat membuka koneksi.
2. `onopen`: kirim subscribe, status `LIVE WS`.
3. `onmessage`: untuk topik `kline.*`, perbarui candle terakhir (`start` baru berarti push candle baru) dan `a.p = close`. Untuk `publicTrade.*`, tambahkan ke Recent Trades.
4. `onerror`/`onclose`/tidak ada pesan lebih dari 10 detik: status `SIMULASI 24/7`, aset crypto kembali dipacu simulator; coba sambung ulang dengan backoff 2, 4, 8, hingga 60 detik.
5. Saat live, simulator tidak boleh menimpa harga aset crypto yang sedang menerima data.
6. Riwayat awal candle dapat diisi dari REST `GET https://api.bybit.com/v5/market/kline?category=spot&symbol=BTCUSDT&interval=1&limit=240` bila tersedia; jika gagal pakai random walk.

## 7. Mesin Order

Rumus (semua dalam USD; PnL memakai rasio harga sehingga aset Rp tetap benar):

```
notional      = margin * leverage
fee_buka      = notional * 0.0005 * (1 - diskon_fee)      // diskon dari item
pnl           = margin * leverage * arah * (harga - entry) / entry
pnl_bersih    = pnl > 0 ? pnl * (1 + bonus_profit) : pnl  // dikunci minimal -margin
harga_likuid  = entry * (1 - arah * 0.95 / leverage)
```

Alur:

- **Market:** validasi margin (>= 0.5 dan <= `bal`), kurangi `bal` sebesar `margin + fee_buka`, tambah ke `pos`.
- **Limit:** validasi arah (Long: `lp < harga`, Short: `lp > harga`), kurangi `bal` sebesar `margin`, tambah ke `lim`. Saat tick menyentuh `lp`: potong fee, pindahkan ke `pos` dengan `entry = lp`.
- **Tiap tick** untuk setiap posisi: cek likuidasi, lalu TP, lalu SL. Likuidasi menghapus posisi dan mencatat `-margin` ke jurnal.
- **Tutup:** `bal += margin + pnl_bersih`, catat jurnal.
- **Batal limit:** `bal += margin`.
- **Net worth:** `bal + vault + Σ(margin posisi) + Σ(margin limit) + Σ(unrealized) + Σ(harga item dimiliki)`.

Catatan: pembuat posisi pada aset yang sama diizinkan lebih dari satu; tiap posisi independen.

## 8. Rendering

### 8.1 Pola render

- Struktur halaman dibuat sekali lewat template string; setelah itu hanya node berubah (teks, kelas, `innerHTML` bagian dinamis) yang diperbarui.
- Fungsi `ui()` dipanggil setiap tick dan setiap aksi: `head()`, `wl()`, `ticket()`, `port()`, lalu render halaman aktif, lalu `draw()`.
- Elemen berisi input (nama karakter, kolom margin, brankas) tidak boleh dirender ulang setiap tick; bangun sekali (`dataset.b`) dan hanya perbarui bagian non-input.
- Delegasi event tunggal di `document` memakai atribut `data-a="aksi:argumen"` yang dipetakan ke objek `ACT`. Hindari `onclick` inline.

### 8.2 Chart canvas

- Ukuran kanvas = ukuran CSS × `devicePixelRatio`, ditata ulang tiap `draw()` dan saat `resize`.
- Pembagian tinggi: panel harga, strip volume (14%), sub-panel RSI (16%, bisa dimatikan).
- Skala Y dihitung dari candle terlihat plus padding 8%.
- EMA dan RSI dihitung dari seluruh deret lalu dipotong ke jendela terlihat agar nilainya stabil saat pan.
- Interaksi: `pointerdown/move/up` untuk pan (hitung selisih piksel ke jumlah candle), `wheel` untuk zoom, dua pointer untuk pinch (sisa v1.0).
- Optimasi bila perlu: gambar hanya jika tab aktif; kurangi `draw()` ke `requestAnimationFrame` yang digabung.

### 8.3 Scene karakter & mini map

SVG yang dibangun lewat template string, di-render ulang hanya saat lokasi, scene, nama, atau item berubah. Animasi memakai kelas CSS (`char-idle`, `char-blink`, `char-work-bob`, `map-route-dash`).

## 9. PWA (sisa v1.0)

### 9.1 `manifest.json`

```json
{
  "name": "Jadi Timothy Ronald",
  "short_name": "Jadi Timothy",
  "description": "Simulator trading dan gaya hidup dari modal $5.",
  "start_url": "./index.html",
  "scope": "./",
  "display": "standalone",
  "orientation": "portrait",
  "background_color": "#0E0F12",
  "theme_color": "#0E0F12",
  "lang": "id",
  "icons": [
    { "src": "icons/icon-192.png", "sizes": "192x192", "type": "image/png" },
    { "src": "icons/icon-512.png", "sizes": "512x512", "type": "image/png" },
    { "src": "icons/icon-maskable-512.png", "sizes": "512x512", "type": "image/png", "purpose": "maskable" }
  ]
}
```

Ikon: kotak `#0E0F12` dengan simbol tren emas `#F59E0B`, tanpa gradien.

### 9.2 `sw.js`

- Versi cache: `const CACHE = 'jtr-v1'`.
- `install`: pre-cache `index.html`, `manifest.json`, ikon; `skipWaiting()`.
- `activate`: hapus cache versi lama; `clients.claim()`.
- `fetch`: untuk navigasi dan berkas lokal pakai cache-first dengan pembaruan di latar (stale-while-revalidate); untuk `cdn.tailwindcss.com` dan Google Fonts pakai stale-while-revalidate; jangan menangani permintaan WebSocket atau `api.bybit.com`.
- Catatan: Tailwind CDN adalah compiler runtime. Agar offline benar-benar andal, pertimbangkan opsi di bagian 11.

### 9.3 Registrasi & instal

```js
if ('serviceWorker' in navigator) addEventListener('load', () => navigator.serviceWorker.register('./sw.js'));
let deferred; addEventListener('beforeinstallprompt', e => { e.preventDefault(); deferred = e; /* tampilkan banner */ });
```

Service Worker membutuhkan HTTPS (atau `localhost`).

## 10. Panduan untuk OpenCode

### 10.1 Isi `AGENTS.md` yang disarankan

```
# Aturan proyek
- Baca PRD.md, DESIGN.md, ARCHITECTURE.md sebelum mengubah kode.
- Aplikasi single-file index.html. Jangan menambah framework atau build step.
- Jangan memakai gradien, glow, blur, atau emoji di antarmuka. Ikon = SVG inline.
- Semua angka memakai font mono + tabular-nums (kelas tn).
- Gunakan hanya warna dari token DESIGN.md.
- Tidak boleh alert/confirm/prompt. Gunakan modal dan toast.
- Bungkus akses localStorage dengan try/catch.
- Setelah perubahan: jalankan pemeriksaan sintaks (lihat ARCHITECTURE.md bagian 12).
```

### 10.2 Urutan kerja yang disarankan

Kerjakan satu tugas per sesi, commit setelah tiap tugas lolos pemeriksaan.

| # | Tugas | Acuan |
| :--- | :--- | :--- |
| 1 | Pisahkan `index.html` dari kode asli; pastikan semua fitur yang bertanda Selesai di PRD berjalan | PRD 4.x |
| 2 | Modal Rank Up (+confetti), modal Likuidasi, modal Reset | DESIGN 9.1-9.3 |
| 3 | Persistensi lengkap (`pos`, `lim`, `hist`, `en`) dengan kunci berversi | Arsitektur 4.3 |
| 4 | Agregasi timeframe dan 24H Volume | Arsitektur 5.2 |
| 5 | Rumor otomatis berkala | Arsitektur 5.3 |
| 6 | Feed Bybit + fallback + indikator status | Arsitektur 6, DESIGN 9.4 |
| 7 | Recent Trades | DESIGN 9.5 |
| 8 | Pinch zoom | DESIGN 9.8 |
| 9 | `manifest.json`, ikon, `sw.js`, banner instal | Arsitektur 9, DESIGN 9.7 |
| 10 | Varian visual item, pola audio per kejadian, `prefers-reduced-motion` | DESIGN 7, 8 |
| 11 | Kuis Akademi (opsional) | DESIGN 9.9 |

### 10.3 Contoh prompt per tugas

```
Baca PRD.md, DESIGN.md, ARCHITECTURE.md dan AGENTS.md.
Kerjakan tugas #6 (Feed Bybit + fallback + indikator status).
Ikuti ARCHITECTURE.md bagian 6 dan DESIGN.md bagian 9.4.
Jangan mengubah bagian lain. Jalankan pemeriksaan sintaks lalu ringkas perubahan.
```

## 11. Keputusan Terbuka

| Topik | Opsi | Rekomendasi |
| :--- | :--- | :--- |
| Tailwind CDN vs build | CDN (sederhana, butuh jaringan saat pertama) atau kompilasi CSS statis (offline andal) | Mulai dengan CDN; saat PWA, ekstrak CSS yang dipakai ke berkas statis lalu cache |
| Hosting | GitHub Pages, Netlify, Cloudflare Pages | Salah satu; semuanya HTTPS gratis |
| Satu berkas vs terpisah | Tetap satu berkas atau pisah `app.js`/`style.css` | Tetap satu berkas sampai melebihi sekitar 5.000 baris |
| Pemisahan data rival | Nilai tetap + fluktuasi sinus (sekarang) atau simulasi nyata | Tetap sederhana |

## 12. Pengujian & Verifikasi

Pemeriksaan sintaks cepat (Node tersedia):

```bash
python3 - <<'E'
import re
t=open('index.html',encoding='utf8').read()
open('/tmp/app.js','w').write(re.findall(r'<script>(.*?)</script>',t,re.S)[-1])
E
node --check /tmp/app.js && echo OK
```

Pemeriksaan emoji dan gradien:

```bash
grep -nP '[\x{1F300}-\x{1FAFF}\x{2600}-\x{27BF}\x{23E9}-\x{23FF}]' index.html   # harus kosong
grep -n 'gradient' index.html                                                    # harus kosong
```

Skenario uji manual:

| Skenario | Hasil yang diharapkan |
| :--- | :--- |
| Buka Long $1 10x lalu tutup | Dompet berkurang `1 + fee`, kembali `1 + PnL` saat tutup |
| Pasang Limit Long di atas harga | Ditolak dengan toast |
| Limit Long di bawah harga, tunggu terisi | Muncul di Posisi Aktif, fee terpotong, order hilang dari Limit |
| Leverage 50x, harga bergerak 1.9% melawan | Posisi dilikuidasi, jurnal mencatat `-margin` |
| Simpan $1 ke brankas, tunggu 5 detik | Saldo brankas naik 0.35% |
| Beli Penthouse SCBD View | Slider leverage maksimum 100x |
| Mulai kerja dengan energi kurang | Ditolak dengan toast |
| Matikan jaringan | Status feed jadi `SIMULASI 24/7`, harga tetap bergerak |
| Refresh halaman | Saldo, brankas, item, nama (dan posisi setelah tugas #3) tetap ada |
| Mobile 390px | Bottom nav 5 tab, tidak ada scroll horizontal pada halaman |
| Add to Home Screen | Terbuka standalone, ikon benar |
