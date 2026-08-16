# Pattern Extraction: Review-Gated Kanban Orchestration on Hermes

Status: Draft untuk diskusi (Squad member, 2026-08-15)
Audience: owner, orchestrator/review gate, researcher, knowledge/docs

## 1. Pertanyaan

Apakah BeaverNest bisa menjadi harness sendiri — platform orkestrasi multi-agent
yang generik dan bisa dipakai di luar deployment ini — atau tetap deployment
spesifik?

## 2. Jawaban Singkat (Squad member)

Bisa, dan pattern-nya layak. Tapi yang reusable adalah POLA-nya, bukan kode-nya.
BeaverNest hari ini adalah deployment dengan beberapa pattern yang sudah matang;
menjadi harness butuh langkah ekstraksi yang disengaja (refactor berbulan-bulan),
bukan sekadar klaim.

## 3. Yang Sudah Harness-Like (Terbukti Jalan)

| Pattern | Implementasi | Generik? |
|---|---|---|
| Kanban sebagai kontrak kerja | Output Required + Definition of Done per task | Ya — konsep, bukan domain spesifik |
| Review Gate sebagai verifier | orchestrator review gate, bukan executor | Ya |
| Role agent + ownership | tiap role punya area eksplisit | Ya — tapi nama/role hardcoded |
| Artifact integrity + rework | artifact inspection + rework spawn | Ya |
| Waterfall & dispatch | task lifecycle backend | Ya |
| Bridge gateway per-profile | webapp chat -> API server gateway (multiplex /p/<agent>/) | Ya |
| Cron + delivery | scheduler, delivery origin/all | Ya |
| Forgejo bridge | findings -> issues (ledger repo ini) | Ya — tapi label IDs spesifik |

Kesimpulan bagian ini: 8 pattern orkestrasi sudah matang dan terbukti di produksi.
Tidak ada yang spesifik ke domain aplikasi tertentu. Ini fondasi yang jujur.

## 4. Yang Masih Deployment-Specific (Penghalang Jadi Harness)

1. Squad, role, lane, workflow (artifact_rework, review gate, waterfall)
   hardcoded di aplikasi kanban — bukan config-driven.
2. Asumsi path: agent runtime home, profile root, dan systemd user units
   melekat ke mesin tertentu (bukan portabel).
3. Chat upload/artifact dirs (di bawah profile root) hardcoded.
4. Multi-tenancy belum ada: satu chat = satu sesi agent, satu board default.
5. Dokumentasi tersebar (README + skill + memory) — belum ada canonical spec.
6. API contract belum distabilkan/versioned (v1 belum ada).

Ciri deployment: kalau orang lain mau pakai, harus fork dan edit kode.

## 5. Usulan Ekstraksi (3 Lapis)

Lapis A — Config-driven core:
- Squad/roles/lanes/workflow didefinisikan di config (YAML/JSON), bukan di kode.
- Generic review-gate engine: rule "verifier tidak mengeksekusi" + artifact check
  jadi modul terpisah, BeaverNest jadi reference tenant pertama.

Lapis B — Connector interface:
- Kanban, chat, forgejo, cron jadi adapter interface.
- Implementasi saat ini (kanban web service) jadi salah satu adapter.

Lapis C — Packaging & runtime:
- Unit test yang bisa jalan tanpa asumsi path absolut.
- Systemd units generik + dokumentasi deploy.
- API contract versioned (v1).

Estimasi kasar: Lapis A ~2-3 bulan, Lapis B ~1-2 bulan, Lapis C ~1 bulan
(paralel sebagian). Total realistis 3-6 bulan dengan squad penuh.

## 6. Risiko

- Refactor besar berisiko regresi di workflow yang sudah jalan (review gate,
  artifact rework) — mitigasi: test coverage eksisting + feature flag.
- "Harness" bisa jadi proyek tanpa ujung kalau scope tidak dikunci — mitigasi:
  definisikan 1 use case reference (BeaverNest sendiri) sebelum ekstraksi.
- Beban maintain dua dunia (deployment lama + core baru) — mitigasi: adopsi
  bertahap, tidak ada big-bang migration.

## 7. Keputusan yang Dibutuhkan (Untuk Owner/Orchestrator)

1. Apakah targetnya benar-benar "produk harness" atau cukup "pattern
   terdokumentasi + config yang rapi"?
2. Kalau harness: kapan mulai, siapa yang punya budget waktu (ini proyek bulanan)?
3. Prioritas vs delivery berjalan (pipeline produksi dll) — apakah berjalan paralel?

## 8. Rekomendasi Lanjutan

- Jika serius: mulai dengan feasibility spike (2 minggu) — dokumentasikan kontrak
  generik ini, prototipe config-driven squad di branch terpisah, ukur effort.
- Jika tidak: dokumen ini cukup jadi referensi "pattern terdokumentasi",
  dan langkah kecil yang tetap bernilai: pisahkan config squad dari kode.
