# Thumbnail terus dari Drive — Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Galeri, Gambar Saya dan paparan penuh memuat gambar terus dari Google Drive, satu-satu, dengan sandaran Apps Script.

**Architecture:** Semua dalam `index.html`. Satu pembantu URL + satu set "folder tidak awam"; laluan Apps Script sedia ada kekal sebagai sandaran.

**Tech Stack:** HTML/JS tulen, Playwright (ujian), Google Drive `lh3.googleusercontent.com/d/<id>=w<N>`.

**Spec:** `docs/superpowers/specs/2026-12-01-thumbnail-terus-drive-design.md`

## Global Constraints
- URL: `https://lh3.googleusercontent.com/d/<id>=w<lebar>`; grid 320, paparan penuh 1600.
- Tiada perubahan Code.gs. Maks permintaan Apps Script kekal 3 serentak.
- Naikkan `VERSI` dan nama cache `sw.js`.

## Review Focus
1. Folder tidak awam → setiap gambar mesti tetap keluar melalui sandaran (ujian: lh3 pulang 403).
2. Skrol laju → imej jauh dilepaskan (src dibuang) dan tiada ralat konsol.
3. Leret cepat dalam paparan penuh → gambar lama tidak menimpa gambar semasa.
4. Luar talian → tiada gelung cubaan tanpa had.
5. Muat turun/Kongsi masih berfungsi walaupun paparan guna URL Drive.

---

### Task 1: Pembantu URL + Galeri terus dari Drive
**Files:** Modify `index.html` (modul GALERI: `gIO`, `gMinta`; tambah pembantu dekat `ingatThumb`). Test: `/tmp/t11.py`.
**Interfaces:** Produces `urlTerus(id: string, lebar: number): string`, `const tidakAwam: Set<string>` (folderId), `function pasangTerus(img: HTMLImageElement, id: string, folderId: string, gagal: () => void): void` (set src, fade on `load`, on `error` tambah folderId ke `tidakAwam` dan panggil `gagal`).
- [ ] Ujian: Playwright, route `lh3…` → JPEG; 30 jubin; jangkaan: jubin pertama nampak < 1.5 s, tiada panggilan `thumbs`.
- [ ] Ujian sandaran: route `lh3…` → 403; jangkaan: semua jubin dapat src melalui `thumbs`; `lh3` dicuba ≤ 2 kali bagi folder sama.
- [ ] Laksana; simpan `folderId` dalam item `gStok`.
- [ ] Jalankan kedua-dua ujian + `/tmp/s1.py` (10k) — lulus, serentak Apps Script ≤ 4.
- [ ] Commit.

### Task 2: Gambar Saya + paparan penuh
**Files:** Modify `index.html` (`pasangThumb`/`tunjukThumb` untuk `#galeriSemua`; `tunjukLihat`). Test: `/tmp/t9.py` dikemas kini.
**Interfaces:** Consumes `urlTerus`, `tidakAwam`. Paparan penuh: muat `urlTerus(id,1600)` dengan `new Image().decode()`; gagal → `api('sederhana')`. `ambilBlob` tidak berubah.
- [ ] Ujian: buka gambar → `#lImg.src` bermula dengan `https://lh3` dalam < 1 s; tiada `sederhana` dipanggil.
- [ ] Ujian: lh3 403 → jatuh ke `sederhana`, papar gambar.
- [ ] Ujian: tekan Muat turun → `sederhana` dipanggil sekali, modal `#sedia.on`.
- [ ] Laksana; naikkan VERSI & cache sw.js.
- [ ] Jalankan semua ujian; commit & push.
