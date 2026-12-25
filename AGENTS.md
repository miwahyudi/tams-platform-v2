# AGENTS.md — TAMS v2

Instruksi wajib untuk Antigravity dan coding agent lain.

## Sumber kebenaran
Baca README.md, docs/governance/V2.4_BASELINE_REGISTER.md, docs/governance/TAMS_DECISION_LOG_v2.5.md, docs/architecture/TAMS_MASTER_ARCHITECTURE_v2.5.md, docs/roadmap/TAMS_ROADMAP_DEPENDENCY_MAP_v2.5.md, dan docs/engineering/REPOSITORY_BOOTSTRAP_SPEC.md.

Urutan otoritas:
1. Keputusan governance yang disahkan secara eksplisit.
2. Governance v2.4 sebagai baseline historis sampai ada amandemen.
3. Keputusan v2.5 berstatus CONFIRMED.
4. Spesifikasi teknis yang disetujui.
5. Proposal dan catatan eksplorasi.

Jangan menaikkan proposal menjadi keputusan final melalui interpretasi sendiri.

## Larangan
- Jangan mengubah makna Governance v2.4.
- Jangan membangun shared operational database lintas institusi/jenjang.
- Jangan memberi SUPER_ADMIN akses ke data peserta didik atau akademik.
- Jangan menyamakan autentikasi akun dengan otorisasi membership instance.
- Jangan gunakan localStorage, mock, atau in-memory adapter sebagai persistence produksi.
- Jangan gunakan data peserta didik nyata sebelum gate keamanan dan tata kelola data lulus.
- Jangan menambahkan AI inference/runtime.
- Jangan mengubah indikator pedagogis menjadi alat diagnosis.
- Jangan menambah abstraksi/entitas generik tanpa kebutuhan yang dibuktikan.
- Jangan mengimplementasikan fase yang dependensi atau gate-nya belum lulus.

## Cara kerja
Sebelum coding, identifikasi fase, periksa dependensi/gate, tulis rencana file dan acceptance criteria. Jika keputusan UNRESOLVED memengaruhi desain, hentikan bagian tersebut dan ajukan keputusan; jangan menebak.

Setelah coding, jalankan pemeriksaan yang tersedia, tambahkan pengujian positif dan negatif, laporkan hasil aktual, perbarui roadmap/changelog, dan jangan menyatakan fitur selesai hanya karena UI tampil.

## Definition of Done
Fitur memerlukan spesifikasi, acceptance criteria, validasi input, server-side authorization dan scope check, error handling, audit event untuk tindakan sensitif, pengujian yang dapat diulang, serta dokumentasi.

## Status
CONFIRMED, PROPOSAL, UNRESOLVED, BLOCKED, VERIFIED, NOT VERIFIED.

Antigravity adalah pelaksana engineering, bukan pemegang kewenangan governance. Mulai dari audit dan Phase 0; jangan langsung membangun modul PAUD/SDP sebelum fondasi, O-13, keamanan, dan persistence lulus gate.
