# Cara Pasang dan Update

Ada dua jalur. **Rift Convergence (Release 2)** adalah yang terbaru. **Seven Deadly Sins (Release 1 dan Patch v3)** tetap ada di bagian bawah untuk yang masih memakainya.

---

# Rift Convergence (Release 2)

Minecraft 1.21.1, NeoForge 21.1.268, mod `rift-convergence` 0.0.3 (Release 2); terbaru 0.0.15 lewat Rift Patch v0.0.1 di bawah. Semua pemain harus pakai versi yang sama.

## Yang berubah dari Release 1
- Dunia baru **Rift Convergence**. Save Seven Deadly Sins lama tidak bisa dipakai di sini. Jangan dihapus, cukup tidak dibuka.
- Pasang di **profil BARU**. Jangan menimpa profil Seven Deadly Sins yang lama, supaya yang lama tetap bisa dimainkan.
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

Isi patch: pohon skill (Epic Skills, Puffish, pohon TaCZ) dihapus dari paket dan server; kamera diganti ke Shoulder Surfing Reloaded + Camera Fixes (menggantikan Leawind); Erii bisa mempelajari semua sihir api, es, dark, dan void dari scroll; staff sihir memakai animasi battlestaff; Moryne mendapat Spectral Star Staff; sistem guild dan quest lama dimatikan; tombol dirapikan; perbaikan busur dan beban server.

```text
Sinkronkan mod Rift Convergence saya ke Rift Patch v0.0.1 dengan langkah ini, jangan menyentuh saves, resource pack, atau setelan lain:
1. Cari folder profil Minecraft yang punya mods\ berisi rift-convergence-*.jar, di lokasi ini:
   - Modrinth: %APPDATA%\ModrinthApp\profiles\*
   - CurseForge: %USERPROFILE%\curseforge\minecraft\Instances\*
   - TLauncher / manual: %APPDATA%\.minecraft dan %APPDATA%\.minecraft\versions\*
   JANGAN pilih profil yang hanya berisi The-Seven-Deadly-Sins-*.jar. Jika ketemu lebih dari satu, tanyakan dulu mana yang dipakai. Jika tidak ketemu, berhenti dan tanyakan folder Minecraft saya.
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
   JANGAN pilih profil yang hanya berisi The-Seven-Deadly-Sins-*.jar (itu profil Release 1, biarkan). Jika ketemu lebih dari satu, tanyakan dulu mana yang dipakai. Jika tidak ketemu, berhenti dan tanyakan folder Minecraft saya.
2. Tanyakan saya: paket Low PC atau High PC? Dan ini untuk bermain (klien) atau untuk server saya?
3. Download https://github.com/LukeEverley/Seven-Deadly-Sins-Modpacks/releases/download/release-2/sds_mod_manifest.json ke %TEMP%\sds_manifest_v2.json.
4. Tentukan daftar yang diharapkan dari "mods": paket Low = tier core + low; paket High = core + low + high. Untuk server hanya side "both".
5. Scan <Profile>\mods\*.jar dan hitung SHA-256 tiap file. Bandingkan dengan daftar yang diharapkan (nama file dan "sha256").
6. Hapus dari <Profile>\mods\ file .jar yang tidak ada di daftar yang diharapkan (termasuk The-Seven-Deadly-Sins-*.jar lama dan mod tier high bila saya pilih Low). Sebutkan dulu daftar yang akan dihapus, jangan menyentuh file selain .jar.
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

---

## Jalur lama: Seven Deadly Sins (mod 0.58.3, Release 1 dan Patch v3)

Bagian ini tetap utuh untuk yang masih memakai jalur lama. Jangan dicampur dengan profil Rift Convergence.


Minecraft 1.21.1, NeoForge 21.1.268. Semua pemain harus pakai versi yang sama, kalau tidak, tidak bisa gabung ke dunia.

## Download

### ⬇️ [Release 1: pilih Low PC atau High PC](https://github.com/LukeEverley/Seven-Deadly-Sins-Modpacks/releases/tag/release-1)

| Paket | Untuk |
| :--- | :--- |
| `SDS-Low-PC.mrpack` | PC atau laptop biasa. Tanpa shader dan efek berat |
| `SDS-High-PC.mrpack` | PC kuat. Lengkap dengan shader |

Mod kita, config, dan mod pendukung sudah ada di dalam paketnya. Tidak ada file lain yang perlu diunduh.

Mau ganti tombol? Ada di [release Keybind](https://github.com/LukeEverley/Seven-Deadly-Sins-Modpacks/releases/tag/keybind).

## Pasang pertama kali

**Pakai Modrinth (paling gampang):**
1. Download paket pilihanmu dari Release 1.
2. Di Modrinth App, pilih **Add instance**, lalu **From file**, dan pilih file `.mrpack` tadi.
3. Tutup Minecraft, lalu jalankan prompt **Lengkapi mod** di bawah di Antigravity (mengunduh mod sisa dari CurseForge), dilanjutkan **Update Patch v3** di bagian bawah.
4. Jalankan game.

<details>
<summary><b>Prompt Lengkapi mod (klik)</b></summary>

```text
Lengkapi mod modpack Seven Deadly Sins saya dengan langkah ini, jangan menyentuh hal lain:
1. Cari folder profil Minecraft yang punya file sds_mod_tambahan.json di lokasi ini:
   - Modrinth: %APPDATA%\ModrinthApp\profiles\*
   - CurseForge: %USERPROFILE%\curseforge\minecraft\Instances\*
   - TLauncher / manual: %APPDATA%\.minecraft dan %APPDATA%\.minecraft\versions\*
   Jika ketemu lebih dari satu, tanyakan dulu mana yang dipakai. Jika tidak ketemu, berhenti dan tanyakan folder Minecraft saya.
2. Baca <Profile>\sds_mod_tambahan.json. Untuk setiap entri di "mods": jika <Profile>\mods\<nama> belum ada atau SHA-1-nya beda, download dari "url" ke <Profile>\mods\<nama> dan cek SHA-1 sama dengan "sha1". Jangan menyentuh mod lain.
3. Untuk setiap entri di "manual" yang belum ada di <Profile>\mods\: pembuatnya mewajibkan unduhan lewat halaman CurseForge-nya sendiri. Buka "halaman" itu di browser, klik tombol Download di halaman itu, tunggu selesai, lalu pindahkan file bernama "nama" dari folder Downloads ke <Profile>\mods\ dan cek SHA-1 sama dengan "sha1" bila ada. Jangan cari link unduhan dari tempat lain. Jika browser tidak bisa dipakai atau tombolnya butuh login atau captcha, berhenti dan minta saya yang klik, sebutkan nama filenya.
4. Laporkan jumlah mod yang terpasang dan yang gagal.
```

</details>

**Pakai CurseForge atau TLauncher:** salin prompt di bagian **Baru pertama kali main** paling bawah ke Antigravity. Dia yang mengurus semuanya.

Tidak perlu resource pack apa pun. Kalau masih ada pack Shioh yang aktif, matikan di **Options**, **Resource Packs**.

## Update patch

Tutup Minecraft dulu. Ada dua cara:

**Cara tercepat (sudah punya modpack, Patch v1, atau Patch v2):** langsung jalankan bagian **Update Patch v3** di bawah — otomatis menghapus 19 mod lama/berat, mengunduh file yang belum ada atau beda SHA-1 (termasuk SDS 0.58.3 terbaru & `InventoryProfilesNext`), memasang keybind terbaru, dan **memindai kecocokan mod dengan server** (mengecualikan mod client-only).

<details>
<summary><b>Update Patch v3: Mod 0.58.3 + Diet 19 Mod + InventoryProfilesNext + Keybind + Scan Server (klik)</b></summary>

[Update Patch v3](https://github.com/LukeEverley/Seven-Deadly-Sins-Modpacks/releases/tag/patch-v3) adalah update terbaru: memperbarui mod SDS (`0.58.3` terbaru), menghapus otomatis 19 mod lama/berat (termasuk `gtbcs_geomancy_plus`, `legendaryinventory`, 8 mod `mcw-*`, `naturalist`, `faunaengine`, `bountiful`, `zombieawareness`, `awakenedmobs`, `starterkit`, `immersive_melodies`), memasang `InventoryProfilesNext` + `libIPN`, menyelaraskan keybind, serta memindai apakah seluruh mod wajib server sudah cocok. Tutup Minecraft dulu, lalu salin teks di bawah ke Antigravity.

```text
Pasang Update Patch v3 Seven Deadly Sins dengan langkah ini, jangan menyentuh hal lain:
1. Cari folder profil Minecraft yang punya mods\ berisi file "The-Seven-Deadly-Sins-*.jar" di lokasi ini:
   - Modrinth: %APPDATA%\ModrinthApp\profiles\*
   - CurseForge: %USERPROFILE%\curseforge\minecraft\Instances\*
   - TLauncher / manual: %APPDATA%\.minecraft dan %APPDATA%\.minecraft\versions\*
   Jika ketemu lebih dari satu, tanyakan dulu mana yang dipakai. Jika tidak ketemu, berhenti dan tanyakan folder Minecraft saya.
2. Tanyakan saya: ini untuk bermain (klien) atau untuk server saya?
3. Download https://github.com/LukeEverley/Seven-Deadly-Sins-Modpacks/releases/download/patch-v3/sds_patch_v3.json ke %TEMP%\sds_patch_v3.json.
4. Di <Profile>\mods\, hapus file The-Seven-Deadly-Sins-*.jar lain selain The-Seven-Deadly-Sins-1.21.1-0.58.3.jar, dan hapus semua file yang cocok dengan pola di daftar "hapus" pada sds_patch_v3.json (19 mod yang dipensiunkan + immersive_ballistic) bila ada.
5. Dari sds_patch_v3.json, ambil semua entri "mods" di "server_dan_client" (untuk klien, tambahkan juga "client_saja"). Untuk setiap entri: jika <Profile>\mods\<nama> belum ada ATAU SHA-1-nya beda dari "sha1", download dari "url" ke <Profile>\mods\<nama> dan verifikasi SHA-1 cocok. Lewati otomatis file yang sudah ada dan SHA-1-nya sudah cocok (jangan tanya ulang).
6. Khusus klien (lewati untuk server): pasang keybind terbaru otomatis. Download "keybind_url" (https://github.com/LukeEverley/Seven-Deadly-Sins-Modpacks/releases/download/keybind/options.txt) ke %TEMP%\sds_keybind.txt. Jika <Profile>\options.txt belum ada, salin langsung; jika sudah ada, salin dulu sebagai <Profile>\options.txt.backup_keybind, lalu ganti HANYA baris yang diawali "key_" dengan nilai dari %TEMP%\sds_keybind.txt untuk nama tombol yang sama dan tambahkan baris "key_" yang belum ada. Jangan mengubah baris grafis, audio, bahasa, atau baris lain. Hapus %TEMP%\sds_keybind.txt.
7. Scan kecocokan mod dengan server (abaikan mod client-only yang ada di "client_only_excluded"): bandingkan daftar .jar di <Profile>\mods\ dengan daftar "server_expected_mods" di sds_patch_v3.json. Laporkan secara jelas:
   - Apakah semua 162 mod wajib server sudah ada dan sama persis namanya;
   - Jika ada mod wajib server yang KURANG, sebutkan nama filenya;
   - Jika ada mod EXTRA non-client-only (di luar "server_expected_mods" dan di luar "client_only_excluded"), sebutkan nama filenya supaya bisa dicek.
8. Hapus %TEMP%\sds_patch_v3.json lalu laporkan: mod yang diunduh, mod yang dilewati (sudah cocok), mod yang dihapus, jumlah tombol keybind yang diperbarui/ditambahkan, dan hasil scan kecocokan mod dengan server.
```

</details>

<details>
<summary><b>Update Patch v2: Mod 0.58.3 + NightFall + Spell Bullet + Keybind otomatis (klik)</b></summary>

[Update Patch v2](https://github.com/LukeEverley/Seven-Deadly-Sins-Modpacks/releases/tag/patch-v2) adalah update terbaru untuk pemain yang sudah punya modpack atau Patch v1. File yang sudah ada dengan SHA-1 cocok otomatis dilewati, mod lama (`The-Seven-Deadly-Sins` lama dan `InventoryProfilesNext`) dihapus otomatis, dan keybind terbaru ikut terpasang otomatis tanpa mengubah grafis/audio. Tutup Minecraft dulu, lalu salin teks di bawah ke Antigravity.

```text
Pasang Update Patch v2 Seven Deadly Sins dengan langkah ini, jangan menyentuh hal lain:
1. Cari folder profil Minecraft yang punya mods\ berisi file "The-Seven-Deadly-Sins-*.jar" di lokasi ini:
   - Modrinth: %APPDATA%\ModrinthApp\profiles\*
   - CurseForge: %USERPROFILE%\curseforge\minecraft\Instances\*
   - TLauncher / manual: %APPDATA%\.minecraft dan %APPDATA%\.minecraft\versions\*
   Jika ketemu lebih dari satu, tanyakan dulu mana yang dipakai. Jika tidak ketemu, berhenti dan tanyakan folder Minecraft saya.
2. Tanyakan saya: ini untuk bermain (klien) atau untuk server saya?
3. Download https://github.com/LukeEverley/Seven-Deadly-Sins-Modpacks/releases/download/patch-v2/sds_patch_v2.json ke %TEMP%\sds_patch_v2.json.
4. Di <Profile>\mods\, hapus file The-Seven-Deadly-Sins-*.jar lain selain The-Seven-Deadly-Sins-1.21.1-0.58.3.jar, dan hapus semua file yang cocok dengan pola di "hapus" pada sds_patch_v2.json bila ada.
5. Dari sds_patch_v2.json, ambil semua entri "mods" di "server_dan_client" (untuk klien, tambahkan juga "client_saja"). Untuk setiap entri: jika <Profile>\mods\<nama> belum ada ATAU SHA-1-nya beda dari "sha1", download dari "url" ke <Profile>\mods\<nama> dan verifikasi SHA-1 cocok. Lewati otomatis file yang sudah ada dan SHA-1-nya sudah cocok (jangan tanya ulang).
6. Khusus klien (lewati untuk server): pasang keybind terbaru otomatis. Download "keybind_url" (https://github.com/LukeEverley/Seven-Deadly-Sins-Modpacks/releases/download/keybind/options.txt) ke %TEMP%\sds_keybind.txt. Jika <Profile>\options.txt belum ada, salin langsung; jika sudah ada, salin dulu sebagai <Profile>\options.txt.backup_keybind, lalu ganti HANYA baris yang diawali "key_" dengan nilai dari %TEMP%\sds_keybind.txt untuk nama tombol yang sama dan tambahkan baris "key_" yang belum ada. Jangan mengubah baris grafis, audio, bahasa, atau baris lain. Hapus %TEMP%\sds_keybind.txt.
7. Hapus %TEMP%\sds_patch_v2.json lalu laporkan: mod yang diunduh, mod yang dilewati (sudah cocok), file yang dihapus, dan jumlah tombol keybind yang diperbarui/ditambahkan.
```

</details>

<details>
<summary><b>Prompt update untuk Antigravity (klik)</b></summary>

```text
Update modpack Seven Deadly Sins saya dengan langkah ini, jangan menyentuh hal lain:
1. Cari folder profil Minecraft yang punya mods\ berisi file "The-Seven-Deadly-Sins-*.jar" di lokasi ini:
   - Modrinth: %APPDATA%\ModrinthApp\profiles\*
   - CurseForge: %USERPROFILE%\curseforge\minecraft\Instances\*
   - TLauncher / manual: %APPDATA%\.minecraft dan %APPDATA%\.minecraft\versions\*
   Jika ketemu lebih dari satu, tanyakan dulu mana yang dipakai. Jika tidak ketemu di mana pun, berhenti dan tanyakan folder Minecraft saya.
2. Tanyakan saya pakai paket Low PC atau High PC, lalu download ke %TEMP%\sds_patch_update\ salah satu:
   - Low PC: https://github.com/LukeEverley/Seven-Deadly-Sins-Modpacks/releases/download/release-1/SDS-Low-PC.mrpack
   - High PC: https://github.com/LukeEverley/Seven-Deadly-Sins-Modpacks/releases/download/release-1/SDS-High-PC.mrpack
3. File .mrpack itu ZIP. Ekstrak ke %TEMP%\sds_patch_update\pack\.
4. Di <Profile>\mods\ hapus HANYA file The-Seven-Deadly-Sins-*.jar lama (jangan sentuh mod .jar lain), lalu salin semua .jar dari pack\overrides\mods\ ke <Profile>\mods\.
5. Salin isi pack\overrides\config\ ke <Profile>\config\ (timpa jika sudah ada). Jangan sentuh options.txt.
6. Baca pack\modrinth.index.json. Untuk setiap entri di files[] yang belum ada di <Profile>\ (cek path dan SHA-1), download dari downloads[0] ke <Profile>\<path>. Lewati yang sudah ada dan cocok.
7. Salin pack\overrides\sds_mod_tambahan.json ke <Profile>\. Untuk setiap entri di "mods": jika <Profile>\mods\<nama> belum ada atau SHA-1-nya beda, download dari "url" ke <Profile>\mods\<nama> dan cek SHA-1 sama dengan "sha1". Untuk setiap entri di "manual" yang belum ada: pembuatnya mewajibkan unduhan lewat halaman CurseForge-nya sendiri. Buka "halaman" itu di browser, klik tombol Download di halaman itu, tunggu selesai, lalu pindahkan file bernama "nama" dari folder Downloads ke <Profile>\mods\ dan cek SHA-1 sama dengan "sha1" bila ada. Jangan cari link unduhan dari tempat lain. Jika browser tidak bisa dipakai atau tombolnya butuh login atau captcha, berhenti dan minta saya yang klik, sebutkan nama filenya.
8. Hapus %TEMP%\sds_patch_update\, pastikan tepat ada 1 file The-Seven-Deadly-Sins-*.jar di mods\, lalu laporkan hasilnya.
```

</details>

**Cara manual:**
1. Download paket yang sama dengan yang kamu pakai (Low atau High) dari Release 1.
2. Ganti nama belakangnya dari `.mrpack` jadi `.zip`, lalu buka.
3. Buka folder profil:
   - **Modrinth:** klik profil, titik tiga, **Open folder**.
   - **CurseForge:** klik profil, titik tiga, **Open Folder**.
   - **TLauncher:** buka `%APPDATA%\.minecraft` (atau `%APPDATA%\.minecraft\versions\<nama-profil>` kalau opsi folder terpisah aktif).
4. Di folder `mods` profil, **hapus** file `The-Seven-Deadly-Sins` yang lama, lalu salin semua `.jar` dari `overrides/mods` di dalam zip.
5. Salin folder `overrides/config` dari zip ke folder `config` profil (pilih timpa), dan file `overrides/sds_mod_tambahan.json` ke folder profil.
6. Kalau patch ini menambah mod, jalankan prompt **Lengkapi mod** di atas.
7. Jalankan game.

---

<details>
<summary><b>Update Patch v1: mod SDS 0.58.3 + NightFall + Esoteric Spell + Spell Bullet + Legendary Inventory (klik)</b></summary>

[Update Patch v1](https://github.com/LukeEverley/Seven-Deadly-Sins-Modpacks/releases/tag/patch-v1) memperbarui mod SDS (`0.58.3` terbaru), menambah `NightFall`, `esoteric_spell-1.3.55.jar`, `irons_spell_bullet-1.0.9.jar`, `legendaryinventory-neoforge-1.21.1-1.2.13.jar`, `ShoulderSurfing`, dan Iron's Arms 'n Artifice (lewat daftar unduhan), serta **menghapus otomatis `InventoryProfilesNext`** bila ada di folder `mods`. Tutup Minecraft, lalu salin teks di bawah ke Antigravity.

```text
Pasang Update Patch v1 Seven Deadly Sins dengan langkah ini, jangan menyentuh hal lain:
1. Cari folder profil Minecraft yang punya mods\ berisi file "The-Seven-Deadly-Sins-*.jar" di lokasi ini:
   - Modrinth: %APPDATA%\ModrinthApp\profiles\*
   - CurseForge: %USERPROFILE%\curseforge\minecraft\Instances\*
   - TLauncher / manual: %APPDATA%\.minecraft dan %APPDATA%\.minecraft\versions\*
   Jika ketemu lebih dari satu, tanyakan dulu mana yang dipakai. Jika tidak ketemu, berhenti dan tanyakan folder Minecraft saya.
2. Tanyakan saya: ini untuk bermain (klien) atau untuk server saya?
3. Hapus file lama di <Profile>\mods\ bila ada:
   - The-Seven-Deadly-Sins-*.jar (yang lama)
   - InventoryProfilesNext*.jar
   - immersive_ballistic-*.jar
4. Download dan simpan ke <Profile>\mods\ (timpa jika sudah ada):
   - https://github.com/LukeEverley/Seven-Deadly-Sins-Modpacks/releases/download/patch-v1/The-Seven-Deadly-Sins-1.21.1-0.58.3.jar
   - https://github.com/LukeEverley/Seven-Deadly-Sins-Modpacks/releases/download/patch-v1/esoteric_spell-1.3.55.jar
   - https://github.com/LukeEverley/Seven-Deadly-Sins-Modpacks/releases/download/patch-v1/irons_spell_bullet-1.0.9.jar
   - https://github.com/LukeEverley/Seven-Deadly-Sins-Modpacks/releases/download/patch-v1/legendaryinventory-neoforge-1.21.1-1.2.13.jar
5. Download https://github.com/LukeEverley/Seven-Deadly-Sins-Modpacks/releases/download/patch-v1/sds_patch_v1.json ke %TEMP%\sds_patch_v1.json. Klien: pasang semua entri dari "server_dan_client" dan "client_saja". Server: hanya "server_dan_client". Untuk setiap entri di "mods": jika belum ada atau SHA-1 beda, download dari "url" ke <Profile>\mods\<nama>. Untuk "manual": buka "halaman" di browser, klik Download, pindahkan ke <Profile>\mods\. Untuk "config": download ke <Profile>\<ke>. Untuk "hapus": hapus file/folder yang cocok bila ada.
6. Khusus klien (lewati untuk server): pasang keybind terbaru. Tutup Minecraft dulu. Download https://github.com/LukeEverley/Seven-Deadly-Sins-Modpacks/releases/download/keybind/options.txt ke %TEMP%\sds_keybind.txt. Jika <Profile>\options.txt belum ada, lewati langkah ini dan beri tahu saya untuk menjalankan Minecraft sekali lalu mengulang. Jika ada, salin menjadi <Profile>\options.txt.backup_keybind, lalu ganti HANYA baris yang diawali "key_" dengan nilai dari file itu untuk nama tombol yang sama dan tambahkan baris "key_" yang belum ada. Jangan mengubah baris grafis, audio, bahasa, atau baris lain. Hapus %TEMP%\sds_keybind.txt.
7. Hapus %TEMP%\sds_patch_v1.json lalu laporkan mod yang terpasang, yang dihapus (termasuk InventoryProfilesNext), yang gagal, dan jumlah tombol keybind yang diperbarui dan ditambahkan.
```

</details>

<details>
<summary><b>Ganti keybind (1 preset rapi, klik)</b></summary>

Sekarang hanya ada **1 preset keybind rapi** (bebas konflik combat, Epic Fight, senjata, dan sihir) di [release Keybind](https://github.com/LukeEverley/Seven-Deadly-Sins-Modpacks/releases/tag/keybind): [options.txt](https://github.com/LukeEverley/Seven-Deadly-Sins-Modpacks/releases/download/keybind/options.txt).

Tutup Minecraft, lalu salin teks di bawah ke Antigravity. Hanya tombol (`key_`) yang diubah; grafis, audio, dan setelan lain tetap aman.

```text
Pasang keybind Seven Deadly Sins ke Minecraft saya dengan langkah ini, jangan menyentuh mod, config, saves, atau setelan lain:
1. Cari folder profil Minecraft yang punya mods\ berisi file "The-Seven-Deadly-Sins-*.jar" di lokasi ini:
   - Modrinth: %APPDATA%\ModrinthApp\profiles\*
   - CurseForge: %USERPROFILE%\curseforge\minecraft\Instances\*
   - TLauncher / manual: %APPDATA%\.minecraft dan %APPDATA%\.minecraft\versions\*
   Jika ketemu lebih dari satu, tanyakan dulu mana yang dipakai. Jika tidak ketemu di mana pun, berhenti dan tanyakan folder Minecraft saya.
2. Download https://github.com/LukeEverley/Seven-Deadly-Sins-Modpacks/releases/download/keybind/options.txt ke %TEMP%\sds_keybind.txt.
3. Cek <Profile>\options.txt. Jika belum ada, berhenti dan minta saya jalankan Minecraft sekali dulu lalu ulangi. Jika sudah ada, salin menjadi <Profile>\options.txt.backup_keybind.
4. Di <Profile>\options.txt, ganti HANYA baris yang diawali "key_" dengan nilai dari %TEMP%\sds_keybind.txt untuk nama tombol yang sama, dan tambahkan baris "key_" dari file itu yang belum ada. Jangan mengubah baris grafis, audio, bahasa, atau baris lain.
5. Hapus %TEMP%\sds_keybind.txt lalu laporkan jumlah tombol yang diperbarui dan ditambahkan.
```

</details>

<details>
<summary><b>Tombol penting (klik)</b></summary>

| Aksi | Tombol |
| :--- | :--- |
| Battle Mode | `\` |
| Roda stance / Reload senjata | tahan `R` / tekan `R` |
| Spells / Ultimate / Utility | `Z` / `X` / `C` |
| Awakening / Unseal Blood | `Sneak + X` |
| Dodge / Weapon Innate Skill | `Left Alt` / `V` |
| Skill Tree / Master Menu | `K` / `Right Shift` |
| Spell Book Cast | `Mouse 4` |
| Serangan sihir Moryne | `Mouse 5` |
| Grimoire | `G` |
| Tandai tujuan | `N` di peta, `Tab+N` di dunia |

</details>

<details>
<summary><b>Baru pertama kali main: CurseForge atau TLauncher (klik)</b></summary>

### Pakai CurseForge atau TLauncher (atau launcher manual)
1. Siapkan versi **NeoForge 1.21.1** (versi `21.1.268` disarankan; aktifkan opsi *folder terpisah per versi* supaya tidak bentrok dengan mod lain, dan atur RAM minimal 6 GB). Kalau NeoForge bawaan TLauncher terlalu lama dan gagal memuat mod, pasang NeoForge `21.1.268` lewat installer resmi NeoForge ke `%APPDATA%\.minecraft`, lalu pilih versinya di TLauncher.
2. Tutup Minecraft, lalu salin semua teks di bawah ke **Antigravity**:

```text
Pasang baru modpack Seven Deadly Sins untuk TLauncher / CurseForge / folder manual dengan langkah ini, jangan menyentuh profil atau file lain:
1. Cek folder profil di %APPDATA%\.minecraft dan %APPDATA%\.minecraft\versions\* (khususnya versi NeoForge 1.21.1) dan %USERPROFILE%\curseforge\minecraft\Instances\*, lalu tanyakan dulu ke saya:
   - Folder profil mana yang mau dipakai sebagai <Profile>
   - Pilih paket Low PC (tanpa shader/efek berat) atau High PC (lengkap dengan shader)
2. Setelah saya jawab, download ke %TEMP%\sds_fresh_install\ paket pilihan dari Release 1:
   - Low PC: https://github.com/LukeEverley/Seven-Deadly-Sins-Modpacks/releases/download/release-1/SDS-Low-PC.mrpack
   - High PC: https://github.com/LukeEverley/Seven-Deadly-Sins-Modpacks/releases/download/release-1/SDS-High-PC.mrpack
3. Ekstrak file .mrpack (format ZIP) ke %TEMP%\sds_fresh_install\pack\:
   - Salin seluruh isi overrides\config\ ke <Profile>\config\ (timpa jika sudah ada).
   - Salin semua .jar dari overrides\mods\ ke <Profile>\mods\.
   - Untuk overrides\options.txt: jika <Profile>\options.txt belum ada, salin langsung; jika sudah ada, backup dulu ke options.txt.backup_sds lalu ganti/tambahkan hanya baris "key_" dari overrides\options.txt.
   - Baca modrinth.index.json, lalu untuk setiap entri di files[] yang env.client bukan "unsupported", download dari downloads[0] ke <Profile>\<path> (buat folder induk otomatis). Lewati file yang sudah ada dengan SHA-1 cocok; cek SHA-1 setiap file yang diunduh.
4. Salin overrides\sds_mod_tambahan.json ke <Profile>\. Untuk setiap entri di "mods": jika <Profile>\mods\<nama> belum ada atau SHA-1-nya beda, download dari "url" ke <Profile>\mods\<nama> dan cek SHA-1 sama dengan "sha1". Mod di "manual" (pembuatnya mewajibkan unduhan lewat halaman CurseForge-nya sendiri. Buka "halaman" itu di browser, klik tombol Download di halaman itu, tunggu selesai, lalu pindahkan file bernama "nama" dari folder Downloads ke <Profile>\mods\ dan cek SHA-1 sama dengan "sha1" bila ada. Jangan cari link unduhan dari tempat lain. Jika browser tidak bisa dipakai atau tombolnya butuh login atau captcha, berhenti dan minta saya yang klik, sebutkan nama filenya.)
5. Pastikan <Profile>\mods\ berisi The-Seven-Deadly-Sins-1.21.1-0.58.3.jar. Hapus %TEMP%\sds_fresh_install\, lalu laporkan jumlah mod yang terpasang dan apakah ada file yang gagal diunduh.
```

</details>
