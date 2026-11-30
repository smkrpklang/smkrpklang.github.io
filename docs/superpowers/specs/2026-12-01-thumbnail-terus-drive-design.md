# Thumbnail terus dari Google Drive (Galeri, Gambar Saya, paparan penuh)

**Kenapa:** guru lebih suka nampak gambar muncul satu demi satu dengan cepat daripada menunggu kumpulan 20 thumbnail melalui Apps Script (3–6 saat sekali gus).

**Matlamat:** thumbnail galeri muncul satu-satu sebaik hampir masuk skrin; paparan penuh lebih laju. **Bukan matlamat:** tukar backend. **Anti-matlamat:** gambar tidak keluar langsung jika folder tidak awam.

**Kekangan:** folder majlis & folder "SMKRP MEMORIES - Upload" dikongsi "Anyone with the link" (disahkan 1 Dis 2026). Had Apps Script 30 serentak. Telefon murah: kawal memori.

## Pendekatan
- A. Kumpulan kecil (4) melalui Apps Script — lebih laju, masih bergantung pelayan.
- B. 1 gambar / permintaan Apps Script — beban pelayan ×20.
- C. Animasi sahaja — tidak kurangkan masa tunggu.
- **D. Terus dari Drive (`lh3.googleusercontent.com/d/ID=wN`) + sandaran Apps Script — DIPILIH guru** (folder sudah awam; tiada beban pelayan; setiap gambar dimuat sendiri).

## Reka bentuk
- `urlTerus(id, lebar)` → `https://lh3.googleusercontent.com/d/<id>=w<lebar>`.
- Galeri: bila jubin hampir skrin (IntersectionObserver sedia ada) set `img.src = urlTerus(id, 320)`; fade masuk bila `load`. `error` → jatuh ke baris gilir Apps Script sedia ada, dan tanda folder itu "tidak awam" supaya gambar lain dalam folder sama terus guna sandaran.
- Gambar Saya: sama (thumbnail terus, sandaran Apps Script).
- Paparan penuh: tunjuk thumbnail, kemudian gambar jelas `urlTerus(id, 1600)`; gagal → `api('sederhana')` seperti sekarang. Muat turun/Kongsi kekal melalui Apps Script (perlu blob).
- Tiada perubahan Code.gs.

## Diserahkan kepada pembina
Saiz tepat, animasi, had cubaan semula.
