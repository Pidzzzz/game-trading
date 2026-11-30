# DESIGN — Jadi Timothy Ronald

**Estetika:** Matte Financial Terminal (Warm Obsidian & Matte Charcoal, flat, crisp, anti-gradient)
**Dokumen terkait:** `PRD.md`, `ARCHITECTURE.md`

---

## 1. Prinsip Visual

1. **Zero-Gradient.** Semua kartu, tombol, grafik, dan bar progres memakai warna solid. Hierarki dibuat dengan kontras latar dan garis tepi `1px solid`. Dilarang memakai `linear-gradient`, `radial-gradient`, glow, dan blur. Kedalaman order book memakai `box-shadow: inset` warna solid, bukan gradien.
2. **Nyaman untuk sesi panjang.** Latar Warm Obsidian, bukan hitam pekat `#000`, untuk mengurangi eye strain.
3. **Presisi angka.** Semua harga, saldo, persentase, RSI, dan label sumbu memakai `JetBrains Mono` dengan `font-variant-numeric: tabular-nums` (kelas `tn`) agar tidak bergetar saat harga berdetak.
4. **Tanpa emoji.** Antarmuka tidak boleh memakai emoji sama sekali (kesan generik/AI slop). Semua ikon memakai SVG inline bergaya garis: `stroke="currentColor"`, `stroke-width="2"`, `stroke-linecap="round"`, `stroke-linejoin="round"`, ukuran `w-3 h-3` sampai `w-5 h-5`. Status dan kategori diekspresikan dengan teks, badge, atau titik warna.
5. **Satu aksen per makna.** Hijau untuk naik/profit/Long, merah untuk turun/rugi/Short/likuidasi, emas untuk rank, entry, RSI, dan item. Jangan memakai warna aksen untuk dekorasi.

## 2. Design Tokens

### 2.1 Surface

| Token Tailwind | Hex | Peran |
| :--- | :--- | :--- |
| `obsidian` | `#0E0F12` | Latar aplikasi, kanvas chart, input |
| `surface` | `#15171C` | Kartu utama, header, bottom nav |
| `elevated` | `#1D2027` | Tab aktif, tombol sekunder, item terpilih |
| `hovertile` | `#242832` | Hover baris watchlist dan order book |

### 2.2 Border

| Token | Hex | Peran |
| :--- | :--- | :--- |
| `borderline` | `#272B35` | Pemisah standar |
| `borderstrong` | `#363C4A` | Focus, tab aktif, kartu sorotan |
| `bullborder` | `#184A3C` | Border badge profit |
| `bearborder` | `#572031` | Border badge rugi |
| `goldborder` | `#59421D` | Border badge rank dan item |

### 2.3 Semantik

| Token | Hex | Peran |
| :--- | :--- | :--- |
| `bull` / `bulltint` | `#10B981` / `#0F2922` | Long, candle naik, profit, depth bid |
| `bear` / `beartint` | `#F43F5E` / `#2D141C` | Short, candle turun, rugi, likuidasi, depth ask |
| `gold` / `goldtint` | `#F59E0B` / `#2B2112` | Rank, entry, RSI, item dimiliki, banner rumor |
| `ema9` | `#38BDF8` | Garis EMA 9 |
| `ema21` | `#A855F7` | Garis EMA 21 |

### 2.4 Teks

| Token | Hex | Peran |
| :--- | :--- | :--- |
| `txtprimary` | `#F3F4F6` | Judul, harga, saldo |
| `txtsecondary` | `#9CA3AF` | Label, deskripsi, tab tidak aktif |
| `txtmuted` | `#6B7280` | Timestamp, label sumbu, bantuan |

## 3. Tipografi

| Penggunaan | Font | Berat |
| :--- | :--- | :--- |
| UI, navigasi, narasi, tombol | Plus Jakarta Sans | 500-800 |
| Angka, harga, indikator, label sumbu, badge | JetBrains Mono (`tn`) | 500-800 |

Skala: judul halaman `text-lg sm:text-xl font-extrabold tracking-tight`; judul kartu `text-sm`/`text-base font-extrabold`; label kecil mono `text-[10px]`-`text-[11px] uppercase tracking-wider text-txtmuted`; isi `text-xs`.

## 4. Komponen

| Komponen | Spesifikasi |
| :--- | :--- |
| Kartu | `bg-surface border border-borderline rounded-2xl p-3.5 sm:p-4` |
| Kartu sorotan | `border-borderstrong` |
| Tombol sekunder | `btn-tactile bg-elevated border border-borderstrong rounded-xl text-xs font-extrabold hover:bg-hovertile` |
| Tombol primer Long | `bg-bull text-obsidian`; Short: `bg-bear text-obsidian` |
| Tab segmented | Wadah `bg-obsidian border border-borderline rounded-xl p-1`; aktif `bg-elevated border-borderstrong text-txtprimary` |
| Tab underline (portfolio, Market/Limit) | `border-b-2`; aktif `border-bull text-txtprimary` |
| Badge | `text-[9px]-[10px] font-mono font-bold px-1.5 rounded border` dengan pasangan tint + border + teks semantik |
| Input | `bg-obsidian border border-borderline rounded-xl font-mono`; focus `border-bull` (margin, TP), `border-bear` (SL), `border-gold` (limit, nama) |
| Slider | Track `#272B35` tinggi 6px; thumb 18px bulat `#10B981` border 2px obsidian |
| Bar progres | Wadah `bg-obsidian`/`bg-elevated rounded-full h-1.5 sampai h-2`; isi solid (`bg-gold` rank, `bg-bull` energi/kerja) |
| Toast | `bg-elevated border rounded-xl`; animasi `toast-enter` 0.22 detik; border mengikuti makna (bull, bear, gold) |
| Banner rumor | `bg-goldtint border-goldborder`, tag `RUMOR` solid `bg-gold text-obsidian` |

## 5. Layout

### 5.1 Desktop (lebar maks 1440px)

- **Header sticky:** brand + badge PWA, 4 tab mode (Terminal Trading, Garage & Kerja [badge 2D], Tutorial Dasar [badge PEMULA], Brankas & Sultan [badge #rank]), status feed, pill ekuitas (Total Ekuitas + unrealized + bar rank), tombol suara, Reset $5.
- **Terminal, grid 12 kolom:**
  - Kiri (2): Watchlist dengan filter Semua/Crypto/US/Indo.
  - Tengah (7): banner Catalyst, kartu chart (header ticker, harga, 24H High/Low, Trigger Rumor; toolbar timeframe, indikator, zoom; HUD OHLC+RSI; kanvas), kartu portfolio (Posisi Aktif, Limit Order, Jurnal Trade).
  - Kanan (3): Order Ticket, Order Book Live, Tier Progression.
- **Garage & Kerja:** banner judul + Dompet Aktif; kiri 5 kolom (avatar 2D + tab Kamar/Garage/Kerja, nama, energi, mini map); kanan 7 kolom (lowongan, store).
- **Tutorial:** banner, 4 kartu materi bernomor (grid 2 kolom), kartu kalkulator risiko.
- **Sultan:** kiri 5 kolom Cold Wallet, kanan 7 kolom Leaderboard Top 15.

### 5.2 Mobile & PWA

- Satu kolom; watchlist menjadi baris scroll horizontal.
- **Bottom nav tetap** 5 tombol: Terminal, Posisi, Garage, Sultan, Tutorial. Tinggi sentuh minimal 44px, padding bawah memakai `env(safe-area-inset-bottom)`.
- Tombol Posisi membuka Terminal lalu menggulir ke kartu portfolio.
- Chart: `touch-action: pan-y` agar geser horizontal dipakai untuk pan candle, geser vertikal tetap menggulir halaman.
- Viewport: `width=device-width, initial-scale=1, viewport-fit=cover`.

## 6. Chart

| Elemen | Warna / aturan |
| :--- | :--- |
| Candle naik / turun | `#10B981` / `#F43F5E`, badan lebar 70% slot, sumbu 1px |
| Volume | Warna candle dengan alpha 0.3 di dasar |
| EMA 9 / EMA 21 | `#38BDF8` / `#A855F7`, 1px |
| SUP / RES | Garis putus `#10B981` / `#F43F5E` dengan label |
| Entry / TP / SL / LIQ / LIMIT | `#F59E0B` / `#10B981` / `#F43F5E` / `#F43F5E` / `#F59E0B`, garis putus 5-4 dan label teks |
| RSI(14) | Garis `#F59E0B`, garis bantu 30 dan 70 `#272B35` |
| Grid dan sumbu | Garis `#272B35`, label `#6B7280` 10px mono |
| Crosshair | Garis vertikal `#363C4A`, HUD diperbarui |

## 7. Karakter, Scene & Mini Map

- Karakter SVG datar: kepala `#E8B98F`, badan `#38BDF8` (outfit jas: `#272B35` dengan dasi emas), mata berkedip, kaki `#363C4A`.
- Animasi: `char-idle` 2.6 dtk, `char-blink` 4 dtk, `char-work-bob` 0.7 dtk saat bekerja.
- Scene: **Kamar** (jendela kota, meja trading, kasur, rak piala; item Setup 3 Monitor menambah layar, Penthouse mengubah jendela jadi siluet gedung); **Garage** (mobil sesuai item tertinggi: sepeda, Vespa hijau, Civic biru, McLaren emas); **Kerja** (papan nama pekerjaan + meja).
- Mini Map: viewBox 360x190, 7 titik lokasi (lingkaran 11px, aktif `#F59E0B`), rute `map-route-dash` emas 2px, label mono 10px.

## 8. Mikro-Interaksi & Audio

- `.btn-tactile`: `scale(0.97)` selama 90 ms saat ditekan.
- Titik feed `pulse-live` 1.8 dtk.
- Toast masuk dari bawah 12px, hilang otomatis 2.4 detik.
- Audio Web Audio API tanpa aset eksternal; gain rendah (0.04). Nada: buka posisi 520 Hz, profit 880 Hz, rugi 180 Hz, likuidasi 120 Hz, gaji 660 Hz, rank up 990 Hz.
- Hormati `prefers-reduced-motion`: matikan animasi karakter, pulse, dan confetti.

## 9. Spesifikasi Komponen Sisa (untuk implementasi v1.0)

### 9.1 Modal Rank Up
- Overlay `bg-obsidian/80` solid tanpa blur. Kartu `bg-surface border-goldborder rounded-2xl p-6` di tengah.
- Badge level besar `w-14 h-14 bg-goldtint border-goldborder text-gold font-mono`, judul nama tier, deskripsi tier, tombol `Lanjut Trading` (`bg-gold text-obsidian`).
- Confetti: 24-30 kotak `8x8px rounded-sm` warna solid `#F59E0B #10B981 #38BDF8 #A855F7 #F43F5E`, animasi `confettiFall` 1.8 dtk (`translateY(-20px)` ke `340px`, rotasi 540 derajat, opacity 1 ke 0), dibuat dengan JS lalu dihapus. Tanpa emoji.

### 9.2 Modal Kena Likuidasi
- Kartu `border-bearborder`, badge ikon SVG silang `bg-beartint text-bear`, judul `KENA LIKUIDASI`, ringkasan aset, arah, leverage, margin hilang. Tombol `Mengerti` (`bg-elevated`) dan tautan ke Tutorial.

### 9.3 Modal Reset $5
- Kartu `border-borderstrong`, judul `Reset Akun ke $5.00?`, daftar yang akan dihapus (posisi, order, brankas, item), tombol `Batal` dan `Ya, Reset` (`bg-bear text-obsidian`).

### 9.4 Status Feed
- Pill di header: titik `bg-gold` + `CONNECTING...` saat menyambung; `bg-bull` + `LIVE WS BYBIT` saat terhubung; `bg-txtmuted` + `SIMULASI 24/7` saat fallback. Badge di header chart mengikuti sumber aset.

### 9.5 Recent Trades
- Di bawah order book, 8 baris mono 10px: waktu `HH:MM:SS`, harga (hijau/merah sesuai sisi), ukuran. Baris baru masuk di atas.

### 9.6 Timeframe & 24H Volume
- Tombol timeframe aktif `bg-elevated text-txtprimary`. Header chart menambah kolom `24H VOL` dengan label `text-[9px] text-txtmuted`.

### 9.7 PWA Install
- Banner kecil di atas bottom nav (mobile) atau di header (desktop): `bg-elevated border-borderstrong`, teks `Pasang di layar utama`, tombol `Pasang`. Muncul sekali, bisa ditutup, status ditandai di `localStorage`.

### 9.8 Pinch Zoom
- Dua jari di kanvas mengubah `zoom` (25-200 candle). Satu jari tetap pan.

### 9.9 Kuis Akademi (opsional)
- Kartu 3 soal pilihan ganda di bawah tiap materi; opsi memakai tab segmented; benar `border-bullborder bg-bulltint`, salah `border-bearborder bg-beartint`; hadiah $0.50 sekali klaim ditandai badge emas.

## 10. Aksesibilitas

- Kontras: `txtsecondary` di atas `surface` minimal 4.5:1; jangan memakai `txtmuted` untuk teks penting.
- Warna tidak jadi satu-satunya pembeda: tanda `+`/`-`, label `LONG`/`SHORT`, dan teks status selalu menyertai warna.
- Fokus keyboard terlihat: `focus-visible:outline` 2px `#363C4A`.
- Tombol ikon wajib `aria-label`.

## 11. Daftar Larangan (checklist review)

- [ ] Tidak ada gradien, glow, atau blur.
- [ ] Tidak ada emoji di HTML, JS string, maupun konten dinamis.
- [ ] Angka selalu `tn` dan font mono.
- [ ] Tidak ada warna di luar token.
- [ ] Target sentuh mobile minimal 44px.
- [ ] Tidak memakai `alert`, `confirm`, atau `prompt`; gunakan modal dan toast.
