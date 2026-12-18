# Kebijakan Privasi — ZentyMedPQC (Local-First & Air-Gapped)

**Berlaku efektif:** 18 Desember 2026 | **Produk:** ZentyMedPQC (`v0.1.0-alpha.1`)

1. **Zero Telemetry secara Default:** ZentyMedPQC berjalan 100% lokal di `127.0.0.1:9567`. Tidak ada data pasien, berkas DICOM/HL7, sertifikat rumah sakit, log Merkle, kunci privat, maupun `license.lic` yang dikirim keluar secara otomatis.
2. **Opt-In Sync ke `gplay.ctar.tech` (`X-API-KEY`):** Jika pengguna mematikan mode Air-Gap dan memasukkan `X-API-KEY` tenant pribadi dari `https://gplay.ctar.tech`, modul `ZentyGlobal gplay_bridge` otomatis menghapus seluruh kunci, tanda tangan mentah, dan path lokal — hanya metrik teknis teranonimasi (`sector: "medical"`) yang dikirim.
3. **Hardware Node ID Lokal:** Identitas `ZMED-NODE-*` dihitung lokal via SHA-256 untuk penguncian lisensi offline Ed25519.
