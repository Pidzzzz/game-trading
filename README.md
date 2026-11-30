# Jadi Timothy Ronald — Trading & Lifestyle Simulator

Game simulasi trading multi-pasar + progresi gaya hidup, mulai dari modal **$5.00**. 100% paper trading: tanpa uang asli, tanpa akun, tanpa backend.

**Live:** https://pidzzzz.github.io/game-trading/

## Fitur

- Terminal 10 instrumen (BTC/ETH/SOL, NVDA/TSLA/AAPL, BBCA/BBRI/GOTO/BREN) dengan Long/Short, leverage 1x-100x, Market/Limit, TP/SL, dan likuidasi otomatis.
- Chart candlestick canvas sendiri: EMA 9/21, Support/Resistance, volume, RSI(14), pan, zoom, pinch.
- Feed crypto live Bybit WebSocket dengan fallback simulator 24/7.
- Karakter 2D, 5 pekerjaan, energi, 7 item lifestyle ber-buff, mini map 7 lokasi.
- Cold wallet anti-likuidasi dengan bunga pasif dan leaderboard 15 trader.
- PWA: installable, offline setelah kunjungan pertama.

## Menjalankan lokal

Service Worker butuh `localhost` atau HTTPS:

```bash
python -m http.server 8000
# buka http://localhost:8000
```

Buka `index.html` langsung juga jalan (tanpa cache PWA).

## Struktur

| File | Isi |
| :--- | :--- |
| `index.html` | Seluruh aplikasi (HTML + CSS + JS) |
| `manifest.json`, `sw.js`, `icons/` | PWA |
| `PRD.md`, `DESIGN.md`, `ARCHITECTURE.md` | Spesifikasi produk, visual, teknis |
| `AGENTS.md` | Aturan kontribusi untuk agen/kontributor |

Tanpa build step, tanpa dependency runtime selain Tailwind CDN dan Google Fonts.

## Privasi

Tidak ada pelacakan, tidak ada akun. Satu-satunya koneksi keluar adalah REST/WebSocket publik Bybit. Semua progres disimpan di `localStorage` perangkat.
