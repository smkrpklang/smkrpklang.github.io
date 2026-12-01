# Admin: upload gambar lebih jelas (Cara A) — reka bentuk ringkas

**Tujuan:** Admin (guru) keliru cara upload dan tak sedar bar hanya bergerak bila tab dibuka. Jadikan langkah jelas dan beri isyarat kuat semasa/selepas proses. Imbasan kekal dalam browser.

**Pendekatan dipertimbang:**
- A (dipilih): kemaskan UI + isyarat dalam browser. Tiada setup baru, tiada Code.gs baru.
- B: pengimbas awan GitHub Actions (boleh tutup tab). Ditolak oleh cikgu buat masa ini.

**Reka bentuk (dipersetujui):**
1. Kad "Tambah gambar": dua pilihan (Dari laptop/telefon | Dari link Google Drive), kemudian langkah ①②③.
   - ① Majlis: laptop = senarai majlis atau "+ Majlis baru"; link = sentiasa majlis baru.
     Majlis baru: **Nama wajib** + **Tarikh wajib** (lalai hari ini). Nama folder Drive tidak digunakan.
     Majlis sedia ada: tunjuk tarikh (boleh ubah, simpan melalui `setTarikh`). Nama tidak boleh ditukar (tiada tindakan rename di server).
   - ② Pilih gambar/folder → "✓ N gambar dipilih" (tidak terus mula); atau tampal link.
   - ③ Butang **Mula** — aktif hanya bila nama/tarikh/gambar atau link lengkap.
   - Selepas majlis dicipta: panggil `setTarikh`.
2. Semasa proses: amaran kuning "Jangan tutup atau tukar tab sehingga siap"; peratus pada `document.title`; bila tab kembali selepas disorok semasa proses → toast "Proses berhenti sekejap semasa anda tinggalkan tab ini, kini disambung."; wake lock diminta semula bila tab kembali.
3. Siap: bunyi "ding" (Web Audio) + Notification (kebenaran diminta semasa tekan Mula) "Siap! N gambar boleh dicari". Tajuk tab dipulihkan.

**Bukan matlamat:** kelajuan imbasan, senarai folder majlis, Code.gs.
**Kedua-dua app:** SMKRP dan CONVENT (port melalui patch), naik VERSI + cache sw.js.
