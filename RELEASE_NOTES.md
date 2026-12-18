# Release Notes — ZentyMedPQC v0.1.0-alpha.1

**Tanggal Rilis:** 18 Desember 2026 | **Tag:** `v0.1.0-alpha.1`

- Aplikasi desktop lokal mandiri **`ZentyMedPQC.exe`** (port `127.0.0.1:9567`) berbasis inti bersama `zenty_global`.
- Verifikasi 6 skenario medis & biopharma (`DICOM PACS`, `HL7 FHIR`, `Clinical Trial RSA-2048`, `Biopharma Coldchain`, PACS rollback, serta karantina `ML-DSA-44` untuk *infusion pump OTA* tanpa *forced patch*).
- Simulasi fragmentasi & Gilbert-Elliott *burst loss* pada tautan daya rendah (`MED_IMPLANT_BLE_LOW_POWER` MTU 185B), `AMBULANCE_TELEMETRY_4G`, dan `HOSPITAL_LAN_FHIR_TLS`.
- Kalkulasi HNDL Mosca 30 tahun + *Hospital X.509 CBOM* (`[PRO]`) + *Biomedical Dual-Control 2-of-2* (`[ENT]`).
- Mendukung **Private Tenant `X-API-KEY` (`gplay.ctar.tech`)** via **`ZentyGlobal`** (*opt-in*, default 100% air-gapped lokal), serta deteksi otomatis **ZentyQuetry** (`:9527`) dan **ZentyRaspy Plug** (`:9547`).
