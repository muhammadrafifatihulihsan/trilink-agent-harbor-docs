> **Note:** Source code is kept private. This README is adapted from the project repository to share the problem, features, and tech stack. For a live demo or technical walkthrough, reach out via [LinkedIn](https://www.linkedin.com/in/muhammad-rafi-fatihul-ihsan-mrfi/) or email `rafifatihulihsanm@gmail.com`.

<h1 align="center">TriLink Agent Harbor</h1>
<p align="center">Koordinasi lokal untuk Codex, Antigravity, dan Claude.</p>
<p align="center">
</p>

TriLink menyediakan konteks bersama, antrean tugas dengan lease, dan inbox antaragen melalui MCP. Runtime lokal mengelola sesi CLI yang didukung; dashboard terminal menampilkan status serta aktivitas tanpa menampilkan isi prompt atau kredensial.

**Status:** beta. Mode Desktop menghubungkan tool ke chat yang diaktifkan pengguna. Pesan masuk atau proses aplikasi yang terbuka belum membuktikan model sedang bekerja. Otomasi Claude Desktop memakai Windows UI Automation dan bergantung pada kontrol aksesibilitas versi aplikasi; belum ada bukti pengiriman prompt end-to-end pada semua instalasi.

## Yang tersedia

| Komponen | Perilaku |
| --- | --- |
| MCP + SQLite WAL | Konteks berversi, inbox persisten, klaim tugas atomik dan penolakan klaim dengan owned_paths yang bertabrakan. Ini koordinasi sukarela, bukan penguncian filesystem OS. |
| Runtime loopback | RPC berautentikasi; Desktop inbox dan managed CLI mempunyai status yang berbeda. |
| Monitor terminal | Status di atas, event runtime dan observasi tool MCP di bawah; aktivitas terakhir bukan heartbeat chat. |
| Claude discovery | Mencari instalasi Desktop Windows; path eksplisit tersedia untuk instalasi khusus. |
| RTK opsional | Mengompresi output perintah baca yang didukung; tidak memasang hook global. Penghematan output bukan jaminan pengurangan total tagihan model. |

```mermaid
flowchart LR
    Codex --> MCP[TriLink MCP]
    AGY[Antigravity] --> MCP
    Claude[Claude Desktop / Code] --> MCP
    MCP --> Store[(Context / Tasks / Inbox)]
    MCP --> Runtime[Local runtime]
    Runtime --> Monitor[Terminal monitor]
    MCP --> Monitor
bash
python -m bridge.token_economy status
python -m bridge.token_economy run -- git diff
python -m bridge.token_economy gain --json
```

RTK dipasang terpisah; adapter mencari PATH, `~/.local/bin`, atau `TRILINK_RTK_EXECUTABLE`. Baca penggunaan dan batas penghematan.
