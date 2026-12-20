# Cara Pasang dan Update

# Rift Convergence (Release 2)

Minecraft 1.21.1, NeoForge 21.1.268, mod `rift-convergence` 0.0.3 (Release 2); terbaru 0.0.15 lewat Rift Patch v0.0.1 di bawah. Semua pemain harus pakai versi yang sama.

## Yang baru di Release 2
- Dunia baru **Rift Convergence**. Pasang di **profil BARU**.
- Mod kita sekarang bernama `rift-convergence` (menggantikan `The-Seven-Deadly-Sins`).
- Server baru, port **25566** (TCP). Voice chat memakai port **24454** (UDP). Alamatnya kamu terima dari host. Server tidak dibagikan, kamu hanya bergabung.
- Semua daftar mod ada di satu file, `sds_mod_manifest.json`. Prompt di bawah membandingkan folder modmu dengan file itu, jadi yang sudah cocok **tidak diunduh ulang**, yang beda diganti, dan yang tidak ada di daftar dihapus.

## Download

### ⬇️ [Release 2: pilih Low PC atau High PC](https://github.com/LukeEverley/Seven-Deadly-Sins-Modpacks/releases/tag/release-2)

| Paket | Untuk |
| :--- | :--- |
| `SDS-Low-PC.mrpack` | PC atau laptop biasa. Tanpa shader dan efek berat |
| `SDS-High-PC.mrpack` | PC kuat. Lengkap dengan shader dan efek visual |

Mau ganti tombol? Ada di [release Keybind](https://github.com/LukeEverley/Seven-Deadly-Sins-Modpacks/releases/tag/keybind) (sudah diperbarui untuk Rift Convergence, dan otomatis ikut terpasang oleh prompt di bawah).

## Pasang pertama kali

**Modrinth (paling gampang):**
1. Download paket pilihanmu dari Release 2.
2. Di Modrinth App, pilih **Add instance**, lalu **From file**, dan pilih file `.mrpack` tadi. Ini membuat profil baru.
3. Tutup Minecraft, lalu jalankan prompt **Sinkron mod** di bawah (melengkapi mod yang tidak ada di Modrinth).
4. Jalankan game.

**CurseForge atau TLauncher:** buat profil baru NeoForge `21.1.268` untuk 1.21.1 (RAM minimal 6 GB), tutup Minecraft, lalu jalankan prompt **Sinkron mod**. Dia akan menanyakan folder profil baru dan paket Low atau High, lalu memasang semuanya.

## Rift Patch v0.0.1 (terbaru, mod 0.0.15)

Tutup Minecraft dulu. Patch ini untuk yang sudah memasang Release 2 (0.0.3) dan juga untuk pemasangan baru. Jalankan prompt ini sekali, sudah mencakup semuanya.

Isi patch: VeinMiner (server + klien, memakai KotlinLangForge sebagai pustaka; tombol hotkey lewat VeinMiner Hotkey di klien); pohon skill (Epic Skills, Puffish, pohon TaCZ) dihapus dari paket dan server; kamera diganti ke Shoulder Surfing Reloaded + Camera Fixes (menggantikan Leawind); Erii bisa mempelajari semua sihir api, es, dark, dan void dari scroll; staff sihir memakai animasi battlestaff; Moryne mendapat Spectral Star Staff; sistem guild dan quest lama dimatikan; tombol dirapikan; perbaikan busur dan beban server.

```text
Sinkronkan mod Rift Convergence saya ke Rift Patch v0.0.1 dengan langkah ini, jangan menyentuh saves, resource pack, atau setelan lain:
1. Cari folder profil Minecraft yang punya mods\ berisi rift-convergence-*.jar, di lokasi ini:
   - Modrinth: %APPDATA%\ModrinthApp\profiles\*
   - CurseForge: %USERPROFILE%\curseforge\minecraft\Instances\*
   - TLauncher / manual: %APPDATA%\.minecraft dan %APPDATA%\.minecraft\versions\*
   Jika ketemu lebih dari satu, tanyakan dulu mana yang dipakai. Jika tidak ketemu, berhenti dan tanyakan folder Minecraft saya.
2. Tanyakan saya: paket Low PC atau High PC? Dan ini untuk bermain (klien) atau untuk server saya?
3. Download https://github.com/LukeEverley/Seven-Deadly-Sins-Modpacks/releases/download/rift-patch-v0.0.1/sds_mod_manifest.json ke %TEMP%\sds_manifest_patch.json.
4. Tentukan daftar yang diharapkan dari "mods": paket Low = tier core + low; paket High = core + low + high. Untuk server hanya side "both".
5. Scan <Profile>\mods\*.jar dan hitung SHA-256 tiap file. Bandingkan dengan daftar yang diharapkan (nama file dan "sha256").
6. Hapus dari <Profile>\mods\ file .jar yang tidak ada di daftar yang diharapkan (termasuk rift-convergence-0.0.3.jar lama, mod pohon skill, dan Leawind). Sebutkan dulu daftar yang akan dihapus, jangan menyentuh file selain .jar. Khusus server: jangan hapus spark, servercore, dan packetfixer bila ada.
7. Untuk setiap entri yang belum ada atau SHA-256-nya beda, download HANYA entri itu:
   - source.type "modrinth", "github", atau "curseforge" (allow true): download dari source.url ke <Profile>\mods\<file>.
   - source.type "embedded": download paket .mrpack pilihan dari https://github.com/LukeEverley/Seven-Deadly-Sins-Modpacks/releases/tag/release-2 (SDS-Low-PC.mrpack atau SDS-High-PC.mrpack, format ZIP) lalu ambil file itu dari overrides\mods\.
   - source.type "curseforge" dengan allow false: buka source.page di browser, klik Download di halaman itu, pindahkan file ke <Profile>\mods\. Jika butuh login atau captcha, berhenti dan minta saya yang klik, sebutkan nama filenya. Jangan cari link unduhan dari tempat lain.
   Setelah download, cek SHA-256 cocok dengan manifest; kalau tidak cocok, hapus file itu dan laporkan.
8. Samakan dengan server: pastikan semua entri side "both" ada dan sama persis (nama dan SHA-256) dengan manifest. Mod side "client" tidak perlu ada di server. Laporkan mod server yang kurang atau berlebih.
9. Khusus klien (lewati untuk server): download https://github.com/LukeEverley/Seven-Deadly-Sins-Modpacks/releases/download/rift-patch-v0.0.1/options.txt ke %TEMP%\sds_keybind_patch.txt. Jika <Profile>\options.txt belum ada, salin langsung; jika sudah ada, salin dulu sebagai <Profile>\options.txt.backup_keybind, lalu ganti HANYA baris yang diawali "key_" dengan nilai dari file itu untuk nama tombol yang sama dan tambahkan baris "key_" yang belum ada. Jangan mengubah baris lain. Hapus file sementaranya.
10. Hapus %TEMP%\sds_manifest_patch.json dan file sementara, lalu laporkan: mod diunduh, dilewati, dihapus, gagal, jumlah tombol keybind yang diperbarui, dan hasil pencocokan dengan server.
```

## Update dan sinkron mod (semua launcher)

Tutup Minecraft dulu. Salin teks ini ke Antigravity. Jalankan yang sama setiap ada update:

```text
Sinkronkan mod Rift Convergence saya dengan langkah ini, jangan menyentuh saves, resource pack, atau setelan lain:
1. Cari folder profil Minecraft yang punya mods\ berisi rift-convergence-*.jar, atau profil baru yang sedang saya siapkan, di lokasi ini:
   - Modrinth: %APPDATA%\ModrinthApp\profiles\*
   - CurseForge: %USERPROFILE%\curseforge\minecraft\Instances\*
   - TLauncher / manual: %APPDATA%\.minecraft dan %APPDATA%\.minecraft\versions\*
   Jika ketemu lebih dari satu, tanyakan dulu mana yang dipakai. Jika tidak ketemu, berhenti dan tanyakan folder Minecraft saya.
2. Tanyakan saya: paket Low PC atau High PC? Dan ini untuk bermain (klien) atau untuk server saya?
3. Download https://github.com/LukeEverley/Seven-Deadly-Sins-Modpacks/releases/download/release-2/sds_mod_manifest.json ke %TEMP%\sds_manifest_v2.json.
4. Tentukan daftar yang diharapkan dari "mods": paket Low = tier core + low; paket High = core + low + high. Untuk server hanya side "both".
5. Scan <Profile>\mods\*.jar dan hitung SHA-256 tiap file. Bandingkan dengan daftar yang diharapkan (nama file dan "sha256").
6. Hapus dari <Profile>\mods\ file .jar yang tidak ada di daftar yang diharapkan (termasuk mod tier high bila saya pilih Low). Sebutkan dulu daftar yang akan dihapus, jangan menyentuh file selain .jar.
7. Untuk setiap entri yang belum ada atau SHA-256-nya beda, download HANYA entri itu:
   - source.type "modrinth", "github", atau "curseforge" (allow true): download dari source.url ke <Profile>\mods\<file>.
   - source.type "embedded": download paket .mrpack pilihan dari Release 2 (SDS-Low-PC.mrpack atau SDS-High-PC.mrpack, format ZIP) lalu ambil file itu dari overrides\mods\.
   - source.type "curseforge" dengan allow false: buka source.page di browser, klik Download di halaman itu, pindahkan file ke <Profile>\mods\. Jika butuh login atau captcha, berhenti dan minta saya yang klik, sebutkan nama filenya. Jangan cari link unduhan dari tempat lain.
   Setelah download, cek SHA-256 cocok dengan manifest; kalau tidak cocok, hapus file itu dan laporkan.
8. Samakan dengan server: pastikan semua entri side "both" ada dan sama persis (nama dan SHA-256) dengan manifest. Mod side "client" tidak perlu ada di server dan jangan dipasang di server. Laporkan mod server yang kurang atau berlebih.
9. Khusus klien (lewati untuk server): pasang keybind terbaru. Download https://github.com/LukeEverley/Seven-Deadly-Sins-Modpacks/releases/download/keybind/options.txt ke %TEMP%\sds_keybind.txt. Jika <Profile>\options.txt belum ada, salin langsung; jika sudah ada, salin dulu sebagai <Profile>\options.txt.backup_keybind, lalu ganti HANYA baris yang diawali "key_" dengan nilai dari %TEMP%\sds_keybind.txt untuk nama tombol yang sama dan tambahkan baris "key_" yang belum ada. Jangan mengubah baris grafis, audio, bahasa, atau baris lain. Hapus %TEMP%\sds_keybind.txt.
10. Hapus %TEMP%\sds_manifest_v2.json dan file sementara, lalu laporkan: mod diunduh, dilewati (sudah cocok), dihapus, gagal, jumlah tombol keybind yang diperbarui, dan hasil pencocokan dengan server.
```

## Bergabung
Buka Multiplayer, tambah server dengan alamat dari host dan port `25566`. Voice chat otomatis lewat UDP `24454` (host yang membuka port ini).

## Catatan
- Paket belum menyertakan folder config. Pengaturan mod mengikuti bawaan, dan server yang mengatur sisanya.
- Beberapa mod pihak ketiga yang tidak punya halaman unduhan ikut di-host di Release 2 supaya prompt bisa mengunduhnya otomatis. Hak cipta tetap milik pembuatnya masing-masing.
