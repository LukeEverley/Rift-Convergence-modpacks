# Cara Pasang dan Update (mod 0.57.0)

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
3. Tutup Minecraft, lalu jalankan prompt **Lengkapi mod** di bawah di Antigravity (mengunduh mod sisa dari CurseForge), dilanjutkan **Update Patch v1: mod tambahan** di bagian bawah.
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

**Cara tercepat:** salin prompt di bawah ke Antigravity. Jika belum memasang mod tambahan TaCZ, lanjutkan juga dengan bagian **Update Patch v1: mod tambahan** di bawahnya.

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
<summary><b>Update Patch v1: mod tambahan (klik)</b></summary>

[Update Patch v1](https://github.com/LukeEverley/Seven-Deadly-Sins-Modpacks/releases/tag/patch-v1) menambah 7 mod (senjata TaCZ dan pendukungnya). Isinya hanya daftar unduhan, jadi pemain yang sudah punya mod lain tidak mengunduh ulang apa pun. Immersive Ballistic sudah dicabut dari patch ini karena membuat layar hitam; jalankan prompt di bawah sekali lagi dan mod itu dihapus otomatis. Tutup Minecraft, lalu salin teks di bawah ke Antigravity.

```text
Pasang Update Patch v1 Seven Deadly Sins dengan langkah ini, jangan menyentuh hal lain:
1. Cari folder profil Minecraft yang punya mods\ berisi file "The-Seven-Deadly-Sins-*.jar" di lokasi ini:
   - Modrinth: %APPDATA%\ModrinthApp\profiles\*
   - CurseForge: %USERPROFILE%\curseforge\minecraft\Instances\*
   - TLauncher / manual: %APPDATA%\.minecraft dan %APPDATA%\.minecraft\versions\*
   Jika ketemu lebih dari satu, tanyakan dulu mana yang dipakai. Jika tidak ketemu, berhenti dan tanyakan folder Minecraft saya.
2. Tanyakan saya: ini untuk bermain (klien) atau untuk server saya? Download https://github.com/LukeEverley/Seven-Deadly-Sins-Modpacks/releases/download/patch-v1/sds_patch_v1.json ke %TEMP%\sds_patch_v1.json.
3. Klien: pasang semua entri dari "server_dan_client" dan "client_saja". Server: hanya "server_dan_client".
4. Untuk setiap entri di "mods": jika <Profile>\mods\<nama> belum ada atau SHA-1-nya beda, download dari "url" ke <Profile>\mods\<nama> dan cek SHA-1 sama dengan "sha1". Jangan menyentuh mod lain.
5. Untuk setiap entri di "manual" yang belum ada di <Profile>\mods\: pembuatnya mewajibkan unduhan lewat halaman CurseForge-nya sendiri. Buka "halaman" itu di browser, klik tombol Download di halaman itu, tunggu selesai, lalu pindahkan file bernama "nama" dari folder Downloads ke <Profile>\mods\ dan cek SHA-1 sama dengan "sha1" bila ada. Jangan cari link unduhan dari tempat lain. Jika browser tidak bisa dipakai atau tombolnya butuh login atau captcha, berhenti dan minta saya yang klik, sebutkan nama filenya.
6. Untuk setiap entri di "config" (jika ada): download dari "url" ke <Profile>\<ke> (buat foldernya bila belum ada, timpa jika sudah ada) dan cek SHA-1 sama dengan "sha1".
7. Untuk setiap entri di "hapus": hapus file atau folder itu dari <Profile> bila ada (tanda * berarti semua file yang cocok, misalnya mods\immersive_ballistic-*.jar). Jangan menghapus hal lain. Ini wajib, karena mod itu membuat layar hitam dan server menolak pemain dengan daftar mod yang beda.
8. Hapus %TEMP%\sds_patch_v1.json lalu laporkan mod yang terpasang, yang dihapus, dan yang gagal.
```

</details>

<details>
<summary><b>Ganti keybind (tiga pilihan, klik)</b></summary>

Pilih satu preset sesuai gaya mainmu dari [release Keybind](https://github.com/LukeEverley/Seven-Deadly-Sins-Modpacks/releases/tag/keybind):

| Preset | Isi | File |
| :--- | :--- | :--- |
| 1. Sihir | Tombol untuk bermain dengan sihir | [options_1_sihir.txt](https://github.com/LukeEverley/Seven-Deadly-Sins-Modpacks/releases/download/keybind/options_1_sihir.txt) |
| 2. TaCZ | Tombol untuk bermain dengan senjata api (TaCZ), termasuk miring (lean) dengan `←` / `→` | [options_2_tacz.txt](https://github.com/LukeEverley/Seven-Deadly-Sins-Modpacks/releases/download/keybind/options_2_tacz.txt) |
| 3. Epic Fight x Sihir | Tombol Epic Fight digabung dengan sihir | [options_3_epicfight_sihir.txt](https://github.com/LukeEverley/Seven-Deadly-Sins-Modpacks/releases/download/keybind/options_3_epicfight_sihir.txt) |

Tutup Minecraft, lalu salin teks di bawah ke Antigravity. Hanya tombol (`key_`) yang diubah; grafis, audio, dan setelan lain tetap aman.

```text
Pasang keybind Seven Deadly Sins ke Minecraft saya dengan langkah ini, jangan menyentuh mod, config, saves, atau setelan lain:
1. Cari folder profil Minecraft yang punya mods\ berisi file "The-Seven-Deadly-Sins-*.jar" di lokasi ini:
   - Modrinth: %APPDATA%\ModrinthApp\profiles\*
   - CurseForge: %USERPROFILE%\curseforge\minecraft\Instances\*
   - TLauncher / manual: %APPDATA%\.minecraft dan %APPDATA%\.minecraft\versions\*
   Jika ketemu lebih dari satu, tanyakan dulu mana yang dipakai. Jika tidak ketemu di mana pun, berhenti dan tanyakan folder Minecraft saya.
2. Tanyakan saya mau preset mana: 1 (sihir), 2 (TaCZ), atau 3 (Epic Fight x sihir). Download file yang dipilih dari https://github.com/LukeEverley/Seven-Deadly-Sins-Modpacks/releases/download/keybind/ (options_1_sihir.txt, options_2_tacz.txt, atau options_3_epicfight_sihir.txt) ke %TEMP%\sds_keybind.txt.
3. Cek <Profile>\options.txt. Jika belum ada, berhenti dan minta saya jalankan Minecraft sekali dulu lalu ulangi. Jika sudah ada, salin menjadi <Profile>\options.txt.backup_keybind.
4. Di <Profile>\options.txt, ganti HANYA baris yang diawali "key_" dengan nilai dari %TEMP%\sds_keybind.txt untuk nama tombol yang sama, dan tambahkan baris "key_" dari file itu yang belum ada. Jangan mengubah baris grafis, audio, bahasa, atau baris lain.
5. Hapus %TEMP%\sds_keybind.txt lalu laporkan preset yang dipasang, jumlah tombol yang diperbarui dan ditambahkan.
```

</details>

<details>
<summary><b>Tombol penting (klik)</b></summary>

| Aksi | Tombol |
| :--- | :--- |
| Battle Mode | `\` |
| Roda stance dan pilih ultimate | tahan `R` |
| Skill / Ultimate / Sihir | `Z` / `X` / `C` |
| Dodge / Sneak | `Left Alt` / `Tab` |
| Grimoire / Menu | `G` / `K` |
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
5. Pastikan <Profile>\mods\ berisi The-Seven-Deadly-Sins-1.21.1-0.57.0.jar. Hapus %TEMP%\sds_fresh_install\, lalu laporkan jumlah mod yang terpasang dan apakah ada file yang gagal diunduh.
```

</details>
