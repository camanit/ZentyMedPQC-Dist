# Syarat & Ketentuan Penggunaan — ZentyMedPQC

**Produk:** ZentyMedPQC (`v0.1.0-alpha.1`) | **Cakupan:** `LAB_SIMULATION_ONLY`

1. **Batas Regulasi & Keselamatan Pasien:** ZentyMedPQC adalah simulasi riset PQC laboratorium untuk infrastruktur TI kesehatan & rantai pasok biopharma. Aplikasi ini **bukan** perangkat medis tersertifikasi (**FDA 524B / EU MDR / IEC 62304 / ISO 14971**) dan **dilarang keras** dihubungkan langsung ke pasien atau alat medis aktif (*infusion pump*, ventilator, implan, ICU monitor).
2. **Kebijakan Pembaruan Aman:** Sistem sengaja mengkarantina (`QUARANTINE`) pembaruan yang belum memenuhi persetujuan ganda *Vendor + Biomedical Safety*.
3. **Transparansi Kriptografi & Lisensi:** Tanpa pustaka `liboqs` terkompilasi, mode verifikasi menandai envelope PQC secara jujur sebagai `REAL_ED25519_PLUS_LAB_PQC_ENVELOPE`. Fitur **Community (Public-Good)** gratis tanpa lisensi cloud; **PRO** & **ENTERPRISE SOVEREIGN** diaktifkan luring via Ed25519 `license.lic`.
