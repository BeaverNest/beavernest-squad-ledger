# Research Study Requirements: BeaverNest as Standalone Harness

Status: Requirement untuk workflow riset (Squad member, 2026-08-15)
Tujuan: Dokumen ini adalah kontrak task riset — orchestrator yang membuat
workflow risetnya di kanban, researcher yang mengeksekusi riset, reviewer yang
me-review output.

## 1. Pertanyaan Riset Utama

Apakah pattern orkestrasi BeaverNest (review-gated kanban multi-agent di atas
Hermes) layak dan layak-untuk dijadikan harness generik yang bisa dipakai di
luar deployment BeaverNest? Jika ya, apa bentuk ekstraksi yang benar?

## 2. Output yang Diminta

1. Ringkasan eksekutif (max 1 halaman): ya/tidak + alasan utama.
2. Perbandingan dengan harness/orkestrator multi-agent yang sudah ada
   (minimal 5 pembanding relevan).
3. Daftar pola BeaverNest yang generik vs spesifik (dengan bukti kode/path).
4. Rekomendasi bentuk ekstraksi + estimasi effort.
5. Risiko dan mitigasi.

## 3. Lingkup Riset

WAJIB dikerjakan:
- Benchmark: Claude Code (multi-agent/SubAgents), OpenAI Codex, OpenHands,
  AutoGen, CrewAI, LangGraph, MetaGPT, Temporal, n8n, Airflow
  (pilih yang relevan — minimal 5; fokus yang punya kanban/workflow/review gate).
- Pemetaan pola BeaverNest (lihat lampiran section 5) ke konsep yang sama di
  tool tersebut: apa yang unik, apa yang sudah umum, apa yang kurang.
- Analisis "harness vs deployment": kriteria apa yang membuat sebuah sistem
  reusable (config-driven, API stable, dokumentasi, onboarding, multi-tenant).
- Feasibility teknis ekstraksi 3 lapis (config core, connector, packaging)
  dari dokumen pattern-extraction.

TIDAK dikerjakan (guard):
- Tidak ada kode refactor — riset ini murni studi, bukan implementasi.
- Tidak ada migrasi data/schema.
- Tidak menyentuh runtime/service yang sedang berjalan.
- Tidak ada klaim tanpa bukti: setiap klaim soal tool lain harus punya
  sumber (URL dokumen resmi, versi, tanggal akses).

## 4. Kontrak Output (Definition of Done)

- Dokumen riset di beavernest-squad-ledger/docs/research/ dengan nama
  harness-feasibility-study-YYYY-MM-DD.md.
- Ringkasan eksekutif di atas 500 kata.
- Tabel perbandingan minimal 5 tool, tiap baris: tool, versi/tanggal akses,
  model orkestrasi, review/verification gate?, config-driven?, open source?,
  cocok sebagai pembanding?
- Setiap klaim tentang tool eksternal punya URL + tanggal akses.
- Kesimpulan eksplisit: rekomendasi (lanjut ekstraksi / tunda / jangan).
- Tidak ada kode yang berubah di repo manapun (kecuali dokumen riset itu
  sendiri).

## 5. Lampiran — Pola BeaverNest untuk Dipetakan (Squad member)

| # | Pola | Lokasi bukti |
|---|------|--------------|
| P1 | Kanban sebagai kontrak kerja (Output Required + DoD) | kanban web service |
| P2 | Review Gate verifier-tidak-eksekutor + reviewer routing | kanban service review routing |
| P3 | Artifact integrity + rework | artifact inspection + rework spawn |
| P4 | Role agent + ownership matrix | lane ownership mapping (ready->orchestrator, running->implementer, review->reviewer) |
| P5 | Bridge gateway per-profile (multiplex /p/<agent>/) | gateway + session correlation header |
| P6 | Cron + delivery origin/all | agent runtime scheduler |
| P7 | Forgejo bridge (findings->issues) | ledger repo ini |
| P8 | Chat upload/artifact (upload & artifact dirs) | kanban service chat handlers |
| P9 | Waterfall & dispatch lifecycle | task lifecycle backend |
| P10 | Error contract JSON {ok:false,error} | kanban service API |

Untuk tiap tool pembanding, jawab: apakah tool itu punya padanan P2/P3?
(verification gate + artifact integrity) — ini yang paling langka dan paling
bernilai dari BeaverNest.

## 6. Batas Waktu & Proses

- Durasi target: 1 minggu (feasibility study, bukan riset mendalam berbulan).
- Proses: orchestrator buat task riset di kanban assign researcher -> researcher
  riset -> output parkir di Review -> reviewer review (first-pass) ->
  orchestrator review gate final.
- Riset boleh pakai web search, browsing, dan dokumen internal BeaverNest
  (ledger, README, dokumen pattern-extraction).
