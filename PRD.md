# PRD — Jadi Timothy Ronald

**Produk:** Trading & Lifestyle Simulator (Web App + PWA, mobile-first, desktop responsive)
**Model:** 100% simulasi (paper trading). Tidak ada uang asli, tidak ada backend.
**Modal awal:** $5.00
**Dokumen terkait:** `DESIGN.md` (visual & UX), `ARCHITECTURE.md` (teknis & rencana implementasi)

---

## 1. Visi

Game simulasi trading multi-pasar dengan progresi gaya hidup (tycoon). Pemain mulai dari $5.00, belajar membaca candlestick dan risiko leverage, bekerja sampingan untuk menambah modal, menyimpan dana di brankas anti-likuidasi, lalu membeli aset impian seperti McLaren 720S.

Tampilan menyerupai terminal bursa profesional. Bahasa santai, aman untuk pemula karena tidak ada risiko kehilangan uang sungguhan.

## 2. Target Pengguna

| Persona | Kebutuhan |
| :--- | :--- |
| Gen Z & pemula trading | Belajar candlestick, indikator, leverage, dan likuidasi tanpa takut rugi uang asli |
| Penggemar game grinding | Progresi zero-to-hero, buff pasif dari item, leaderboard |

## 3. Tujuan & Metrik Keberhasilan

| Tujuan | Metrik |
| :--- | :--- |
| Pemain paham risiko leverage | Rasio pemain yang memakai SL/TP pada trade ke-5 meningkat |
| Retensi sesi grinding | Rata-rata sesi di atas 10 menit |
| Instalasi PWA | Persentase pemain yang memakai Add to Home Screen |
| Performa | Chart tetap mulus 60 fps dengan 240 candle; first load di bawah 3 detik pada 4G |

## 4. Status Fitur

Legenda: **[Selesai]** sudah ada di prototype. **[Sisa]** belum dikerjakan, wajib di rilis final.

### 4.1 Terminal Trading Multi-Market

| Fitur | Status |
| :--- | :--- |
| 10 instrumen: BTC/USDT, ETH/USDT, SOL/USDT (crypto); NVDA, TSLA, AAPL (US); BBCA, BBRI, GOTO, BREN (IDX, satuan Rp) | Selesai |
| Margin fraksional mulai $0.50, leverage 1x-50x (100x lewat item Penthouse SCBD View) | Selesai |
| Market Order dan Limit Order dengan antrean; margin ditahan saat limit dipasang, fee dipotong saat terisi | Selesai |
| Long/Short, Take Profit, Stop Loss | Selesai |
| Taker fee 0.05%, bisa didiskon item (Setup 3 Monitor -25%, Jas Bespoke -50%) | Selesai |
| Likuidasi otomatis (Margin Call) saat harga menyentuh harga likuidasi | Selesai |
| Market Catalyst: rumor terjadwal dan tombol `Trigger Rumor` yang memberi drift tren selama 18 detik | Selesai (manual); **[Sisa]** rumor otomatis berkala tiap 60-120 detik |
| Klik harga di order book mengisi harga limit | Selesai |
| Recent Trades di bawah order book | **[Sisa]** |
| Pemilih timeframe 1m/5m/15m/1H mengagregasi candle sungguhan | **[Sisa]** (saat ini hanya tampilan) |
| 24H Volume di header chart | **[Sisa]** |
| Dialog konfirmasi saat Reset $5 | **[Sisa]** |

### 4.2 Chart Candlestick Interaktif

| Fitur | Status |
| :--- | :--- |
| Canvas high-DPI, hingga 240 candle, drag/swipe pan, wheel dan tombol zoom | Selesai |
| EMA 9, EMA 21, Support/Resistance otomatis, histogram volume, sub-panel RSI(14) 30/70 | Selesai |
| Toggle tiap indikator, HUD OHLC + RSI dengan crosshair | Selesai |
| Garis Entry, TP, SL, Liquidation, dan Limit pada kanvas | Selesai |
| Tombol mengambang `Ke Live` saat chart digeser | Selesai |
| Pinch-to-zoom dua jari di mobile | **[Sisa]** |

### 4.3 Data Feed

| Fitur | Status |
| :--- | :--- |
| Harga simulasi algoritmik 24/7 untuk semua aset | Selesai |
| Crypto live via WebSocket publik Bybit untuk BTC, ETH, SOL | **[Sisa]** |
| Fallback otomatis ke simulator jika WebSocket gagal atau diblokir jaringan | **[Sisa]** |
| Indikator status feed di header (CONNECTING / LIVE WS / SIMULASI 24/7) | **[Sisa]** (saat ini statis) |

### 4.4 Karakter 2D, Mini Map, Kerja, Garage

| Fitur | Status |
| :--- | :--- |
| Karakter SVG animasi (bernapas, berkedip, bob saat bekerja) | Selesai |
| 3 latar: Kamar, Garage, Lokasi Kerja | Selesai |
| Ganti nama karakter, tersimpan | Selesai |
| Mini Map 7 lokasi dengan rute putus-putus animasi saat berpindah | Selesai |
| 5 pekerjaan dengan durasi, biaya energi, dan gaji | Selesai |
| Energi 0-100, Kopi Sachet (+45, $0.50), Tidur (+35, gratis) | Selesai |
| 7 item lifestyle dengan buff permanen dan perubahan visual | Selesai |
| Varian visual lengkap per item (jam, outfit, mobil berbeda per item di garage) | **[Sisa]** |
| Kerja berjalan di latar saat pemain berpindah tab | Selesai (berbasis tick) |

Data pekerjaan:

| Pekerjaan | Lokasi | Durasi | Energi | Gaji |
| :--- | :--- | :--- | :--- | :--- |
| Barista Kopi Kenangan | Cafe | 8 dtk | 20 | $1.50 |
| Driver Ojol Malam Sudirman | Sudirman | 12 dtk | 30 | $3.00 |
| Admin Grup Sinyal Kripto | Basecamp | 16 dtk | 40 | $6.50 |
| Junior Equity Analyst | Sekuritas | 22 dtk | 50 | $15.00 |
| VIP Hedge Fund Mentor | SCBD | 28 dtk | 65 | $40.00 |

Data item lifestyle:

| Item | Harga | Buff |
| :--- | :--- | :--- |
| Vespa Matic Sprint | $18 | Gaji kerja +20% |
| Setup 3 Monitor Pro | $45 | Fee -25% |
| Jam Tangan Emas Klasik | $120 | Profit +5% |
| Honda Civic Turbo | $320 | Gaji kerja +45% |
| Jas Bespoke & Dasi Emas | $650 | Fee -50% |
| Penthouse SCBD View | $1.400 | Leverage maksimum 100x |
| McLaren Kuning 720S | $3.500 | Profit +15% dan gelar Sultan |

### 4.5 Cold Wallet & Leaderboard

| Fitur | Status |
| :--- | :--- |
| Brankas terpisah dari saldo futures, kebal likuidasi | Selesai |
| Bunga pasif +0.35% setiap 5 detik | Selesai |
| Leaderboard Top 15: pemain + 14 rival parodi dengan fluktuasi kecil | Selesai |
| Net worth = Dompet + Margin terkunci + Limit tertahan + Unrealized PnL + Brankas + Nilai item | Selesai |

### 4.6 Tier & Progresi

| Level | Nama | Ekuitas minimum | Target berikut |
| :--- | :--- | :--- | :--- |
| 1 | Modal Kopi | $0 | $15 |
| 2 | Retail Trader | $15 | $100 |
| 3 | Whale Kosan | $100 | $1.000 |
| 4 | Sultan SCBD | $1.000 | $5.000 |
| 5 | McLaren Tier | $5.000 | $25.000 |

Status: bar progres dan kartu Tier Progression **[Selesai]**. Modal Rank Up dengan confetti **[Sisa]**.

### 4.7 Akademi $5

Empat materi (candlestick, Long/Short/likuidasi, EMA/SR/RSI, 3 aturan wajib) dan kalkulator risiko leverage **[Selesai]**. Tombol pintasan ke chart **[Selesai]**. Kuis mini 3 soal per materi dengan hadiah $0.50 sekali klaim **[Sisa, opsional]**.

### 4.8 Umpan Balik Sistem

| Fitur | Status |
| :--- | :--- |
| Toast notifikasi | Selesai |
| Audio sintetis Web Audio API (buka posisi, profit, rugi, rank up) | Selesai (dasar); **[Sisa]** pola nada berbeda per kejadian |
| Modal Rank Up dengan confetti CSS | **[Sisa]** |
| Modal Kena Likuidasi | **[Sisa]** |
| Modal konfirmasi Reset | **[Sisa]** |

### 4.9 PWA

| Fitur | Status |
| :--- | :--- |
| `manifest.json` (nama, ikon 192/512, `display: standalone`, `theme_color #0E0F12`) | **[Sisa]** |
| Service Worker cache-first untuk shell, network-first untuk font | **[Sisa]** |
| Tombol/banner "Install" saat `beforeinstallprompt` | **[Sisa]** |
| Mode offline penuh (simulasi tetap jalan tanpa jaringan) | **[Sisa]** |

## 5. Aturan Bisnis Penting

1. Margin minimal $0.50 dan tidak boleh melebihi saldo Dompet Aktif.
2. Harga likuidasi: `entry * (1 - arah * 0.95 / leverage)`. Saat likuidasi, seluruh margin hilang.
3. Profit bonus (item) hanya dikalikan pada PnL positif saat posisi ditutup.
4. Fee buka dipotong saat posisi terbuka (market) atau saat limit terisi.
5. Limit Long harus di bawah harga pasar, Limit Short di atasnya.
6. Pekerjaan hanya satu pada satu waktu. Energi dipotong saat mulai kerja.
7. Dana di Cold Wallet tidak ikut likuidasi dan tidak bisa dipakai sebagai margin sebelum ditarik.
8. Reset mengembalikan Dompet ke $5.00, mengosongkan posisi, order, jurnal, brankas, dan item.

## 6. Persyaratan Non-Fungsional

| Area | Persyaratan |
| :--- | :--- |
| Performa | Render chart di bawah 8 ms per frame, tick 1 detik tanpa jank |
| Responsif | Breakpoint utama 1024px (lg); target sentuh minimal 44px di mobile |
| Aksesibilitas | Kontras teks memenuhi WCAG AA di atas `#15171C`; semua tombol ikon punya `title`/`aria-label` |
| Penyimpanan | `localStorage` saja; semua operasi dibungkus try/catch |
| Privasi | Tidak ada pelacakan, tidak ada akun, tidak ada data keluar kecuali WebSocket publik Bybit |
| Bahasa | Indonesia santai, istilah trading tetap dalam bahasa Inggris (Long, Short, Margin, Leverage) |
| Visual | Tidak ada emoji di antarmuka; semua ikon memakai SVG garis |

## 7. Di Luar Lingkup (v1)

Transaksi uang asli, akun dan login, backend, leaderboard online antar pemain asli, multiplayer, notifikasi push.

## 8. Rencana Rilis

| Fase | Isi |
| :--- | :--- |
| **v0.9 (sekarang)** | Prototype lengkap fitur inti dan lifestyle |
| **v1.0** | Bybit WebSocket + fallback, agregasi timeframe, modal Rank Up/Likuidasi/Reset, rumor otomatis, PWA penuh |
| **v1.1** | Recent Trades, pinch-zoom, varian visual item, kuis Akademi |
| **v2.0 (ide)** | Leaderboard online opsional, ekspor jurnal CSV, tema tambahan |
