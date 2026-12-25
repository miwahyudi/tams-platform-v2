# TAMS Platform v2

Repository baru untuk evolusi TAMS dari baseline Governance v2.4 menuju rancangan v2.5.

## Status
- Governance v2.4 (17 Desember 2026) dipertahankan sebagai baseline historis.
- v2.5 adalah rancangan/proposal, bukan amandemen governance yang otomatis disahkan.
- Implementasi aplikasi belum dimulai.
- Phase 0 dan keputusan O-13 merupakan gate wajib.
- Data peserta didik nyata tidak boleh digunakan sebelum keamanan, isolasi, otorisasi, backup, dan restore lulus.

## Dokumen utama
- [Master Architecture](docs/architecture/TAMS_MASTER_ARCHITECTURE_v2.5.md)
- [Decision Log](docs/governance/TAMS_DECISION_LOG_v2.5.md)
- [Roadmap](docs/roadmap/TAMS_ROADMAP_DEPENDENCY_MAP_v2.5.md)
- [Repository Bootstrap](docs/engineering/REPOSITORY_BOOTSTRAP_SPEC.md)
- [Governance v2.4 Register](docs/governance/V2.4_BASELINE_REGISTER.md)

## Prinsip
- Satu instalasi untuk satu institusi dan satu jenjang; database operasional terpisah.
- Shared Core lintas jenjang; Academic Engine terpisah untuk PAUD, SD, SMP, SMA.
- PAUD adalah prioritas implementasi pertama, bukan batas cakupan produk.
- SDP merupakan modul inti Academic Reporting Engine.
- Tidak ada AI inference/runtime.
- Migrasi dari repository lama bersifat selektif, bukan menyalin seluruh kode.
- Proposal dan persoalan terbuka tidak boleh diperlakukan sebagai keputusan final.

Baca AGENTS.md sebelum mengerjakan perubahan. Jangan memulai fitur sebelum gate yang relevan lulus.
