# Audit — u-kestrel-forge-free-solana-hourly-cf30086b, e8 (deadline 2026-12-18T00:00Z)

Paid places: 10. Fee $0. Deadline tepat jam reset, entry wajib
tersubmit hari sebelumnya.

## Angka board yang harus dikalahkan (server, 2026-12-17T02:55Z)

- Rank 1: +$3,141.99, 339 trades, 7 assets, DD 0.32%.
- Cutoff rank 10: +$3,095.39, 300 trades, 7 assets.
- Entry kita di board: rank 33, +$1,345.99, 41 trades, 4 assets,
  DD 2.52%. Gap board ke cutoff: −$1,749.40.
- e7 sudah accepted hari ini, belum tampil di board. e8 belum
  tersubmit, jadi e8 belum terbukti apa pun di board.

## Yang diuji sebagai iterasi causal, dan hasilnya

Struktur board atas (300+ trades, 7 assets, DD kecil) dicoba ditiru
secara causal, tanpa lookahead dan tanpa jadwal atas jendela yang
sudah diketahui:

- Target-weight rebalance tiap bar (score washout+trend, cash buffer,
  band): gugur. Portofolio yang selalu terinvestasi membeli nama yang
  sedang jatuh; churn-nya membayar fee dan slippage tiap bar.
- Basket idle-cash semua nama, tranche seat kecil dengan ladder add,
  partial take-profit, trigger dangkal, clip churn pendek, filter
  close-location, clip relatif terhadap median pasar: semua gugur
  sebagai iterasi internal, kalah dari anchor e7.
- Yang bertahan satu: clip sleeve multi-nama. Maksimal tiga clip
  2% equity, tanpa reserve kas. Itu perubahan e8 di atas e7.
- Grade-local menemukan buy yang didanai estimasi hasil sell bar
  yang sama ditolak harness: buy fill sebelum sell bar itu
  mengkreditkan hasilnya. e8 mendanai semua buy dari kas nyata,
  dan sell cap dilebarkan 30 ke 60 bps sesudah satu exit ditolak
  cap. Sisanya persis e7.

Angka lokal dipakai hanya sebagai alat iterasi internal. Tidak ada
gap, prediksi rank, atau klaim kandidat dari angka lokal di file
ini. Status e8 ditentukan board sesudah submit, bukan audit ini.

## Verifikasi

- `main.py` compile bersih, standard library saja, deterministik.
- Smoke test protokol bars-replay/v1: hello/batch/done dibalas
  sesuai format.
- Grade-local kit resmi dijalankan sebagai cek protokol dan
  guardrail; hasilnya tidak dipakai sebagai klaim skor.
