# Download & Update (mod 0.57.0)

Minecraft 1.21.1, NeoForge 21.1.268. Semua pemain harus pakai patch yang sama, kalau tidak, tidak bisa join.

## 1. Download

### ⬇️ [Mod utama](https://github.com/LukeEverley/Seven-Deadly-Sins-Modpacks/releases/download/release-1/The-Seven-Deadly-Sins-1.21.1-0.57.0.jar)
### ⬇️ [Paket pendukung (config)](https://github.com/LukeEverley/Seven-Deadly-Sins-Modpacks/releases/download/release-1/1_Client_And_Server.zip)
### ⬇️ [Pilih paket Low PC / High PC / Server: halaman Release 1](https://github.com/LukeEverley/Seven-Deadly-Sins-Modpacks/releases/tag/release-1)

Release 1 berisi tiga paket Modrinth, daftar unduhan semua mod (dari Modrinth atau CurseForge, tiap mod ditandai server+client atau client-only), dan **tiga preset keybind**.

### Pilih paket
| Paket | Untuk | Isi |
| :--- | :--- | :--- |
| `SDS-Low-PC.mrpack` | PC atau laptop biasa | 214 mod klien, tanpa mod visual berat (Distant Horizons, Iris, grass, kamera, suara ambient, Sodium Extra) dan tanpa shader |
| `SDS-High-PC.mrpack` | PC kuat | 220 mod klien lengkap + shader |
| `SDS-Server.mrpack` | Server | 171 mod server+client (tanpa mod klien-saja) |

Kolom **Low PC** di [daftar unduhan](https://github.com/LukeEverley/Seven-Deadly-Sins-Modpacks/releases/download/release-1/DAFTAR_UNDUHAN.md) menunjukkan mod mana yang ikut di Low PC. Mod utama dan config sama untuk semua paket.

## 2. Pasang

**Pemain lama:** daftar mod berubah besar di patch ini. Pasang ulang sekali lewat Release 1 (bagian "Baru pertama kali main"), setelah itu update berikutnya cukup mengganti mod utama.

**Sudah punya Release 1 terbaru:**
1. **Tutup Minecraft.**
2. Buka folder profil:
   - **Modrinth:** klik profil, titik tiga, **Open folder**.
   - **CurseForge:** klik profil, titik tiga, **Open Folder**.
   - **TLauncher:** buka `%APPDATA%\.minecraft` (atau `%APPDATA%\.minecraft\versions\<nama-profil>` kalau opsi folder terpisah aktif).
3. Di folder `mods`, **hapus** file `The-Seven-Deadly-Sins` yang lama, lalu masukkan **Mod utama** yang baru.
4. Buka **Paket pendukung**: salin folder `config` ke profil (pilih timpa) dan mod kecil di dalamnya ke `mods`.
5. Jalankan game.

Tidak perlu resource pack apa pun. Kalau masih ada pack Shioh yang aktif, matikan di **Options**, **Resource Packs**.

---

<details>
<summary><b>Malas manual? Biar Antigravity yang pasang (klik)</b></summary>

Tutup Minecraft, lalu salin semua teks di bawah ke Antigravity.

```text
Update modpack Seven Deadly Sins saya dengan langkah ini, jangan menyentuh hal lain:
1. Cari folder profil Minecraft yang punya mods\ berisi file "The-Seven-Deadly-Sins-*.jar" di lokasi ini:
   - Modrinth: %APPDATA%\ModrinthApp\profiles\*
   - CurseForge: %USERPROFILE%\curseforge\minecraft\Instances\*
   - TLauncher / manual: %APPDATA%\.minecraft dan %APPDATA%\.minecraft\versions\*
   Jika ketemu lebih dari satu, tanyakan dulu mana yang dipakai. Jika tidak ketemu di mana pun, berhenti dan tanyakan folder Minecraft saya.
2. Download ke %TEMP%\sds_patch_update\ file-file ini:
   - https://github.com/LukeEverley/Seven-Deadly-Sins-Modpacks/releases/download/release-1/The-Seven-Deadly-Sins-1.21.1-0.57.0.jar
   - https://github.com/LukeEverley/Seven-Deadly-Sins-Modpacks/releases/download/release-1/1_Client_And_Server.zip
3. Di <Profile>\mods\ hapus HANYA file The-Seven-Deadly-Sins-*.jar lama (jangan sentuh mod .jar lain), lalu salin JAR baru ke situ.
4. Ekstrak 1_Client_And_Server.zip: salin folder config ke <Profile>\config\ (timpa), dan salin mod .jar di dalamnya ke <Profile>\mods\ bila belum ada dengan nama sama.
5. Jika <Profile>\mods\ kekurangan mod, ambil daftar lengkap dari https://github.com/LukeEverley/Seven-Deadly-Sins-Modpacks/releases/download/release-1/daftar_unduhan.json (kolom download, cek sha1; hanya yang bertanda side "server+client" atau "client-only" untuk klien) dan unduh yang belum ada. Mod yang pembuatnya minta lewat situs: tampilkan halamannya ke saya, jangan dilewati diam-diam.
6. Hapus %TEMP%\sds_patch_update\, pastikan tepat ada 1 file The-Seven-Deadly-Sins-*.jar di mods\, lalu laporkan hasilnya.
```

</details>

<details>
<summary><b>Pasang / update keybind (tiga pilihan, klik)</b></summary>

Keybind dibagi **tiga preset**. Pilih satu sesuai gaya mainmu (satu preset per pemain):

| Preset | Isi | File |
| :--- | :--- | :--- |
| 1. Sihir | Tombol untuk bermain dengan sihir | [options_1_sihir.txt](https://github.com/LukeEverley/Seven-Deadly-Sins-Modpacks/releases/download/release-1/options_1_sihir.txt) |
| 2. TaCZ | Tombol untuk bermain dengan senjata api (TaCZ) | [options_2_tacz.txt](https://github.com/LukeEverley/Seven-Deadly-Sins-Modpacks/releases/download/release-1/options_2_tacz.txt) |
| 3. Epic Fight x Sihir | Tombol Epic Fight digabung dengan sihir | [options_3_epicfight_sihir.txt](https://github.com/LukeEverley/Seven-Deadly-Sins-Modpacks/releases/download/release-1/options_3_epicfight_sihir.txt) |

Tutup Minecraft, lalu salin teks di bawah ke Antigravity. Hanya tombol (`key_`) yang diubah; grafis, audio, dan setelan lain tetap aman.

```text
Pasang keybind Seven Deadly Sins ke Minecraft saya dengan langkah ini, jangan menyentuh mod, config, saves, atau setelan lain:
1. Cari folder profil Minecraft yang punya mods\ berisi file "The-Seven-Deadly-Sins-*.jar" di lokasi ini:
   - Modrinth: %APPDATA%\ModrinthApp\profiles\*
   - CurseForge: %USERPROFILE%\curseforge\minecraft\Instances\*
   - TLauncher / manual: %APPDATA%\.minecraft dan %APPDATA%\.minecraft\versions\*
   Jika ketemu lebih dari satu, tanyakan dulu mana yang dipakai. Jika tidak ketemu di mana pun, berhenti dan tanyakan folder Minecraft saya.
2. Tanyakan saya mau preset mana: 1 (sihir), 2 (TaCZ), atau 3 (Epic Fight x sihir). Download file yang dipilih dari https://github.com/LukeEverley/Seven-Deadly-Sins-Modpacks/releases/download/release-1/ (options_1_sihir.txt, options_2_tacz.txt, atau options_3_epicfight_sihir.txt) ke %TEMP%\sds_keybind.txt.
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
<summary><b>Baru pertama kali main (klik)</b></summary>

Setelah semuanya terpasang, jalankan langkah update di atas supaya patch-nya yang terbaru, lalu pasang salah satu preset keybind.

### Pakai Modrinth
Buka [Release 1: Modpack Lengkap](https://github.com/LukeEverley/Seven-Deadly-Sins-Modpacks/releases/tag/release-1), pilih paket Low PC atau High PC, impor `.mrpack`, lalu jalankan `SDS-Lengkapi-Mod.bat`.

### Pakai CurseForge
Pakai [daftar unduhan](https://github.com/LukeEverley/Seven-Deadly-Sins-Modpacks/releases/download/release-1/DAFTAR_UNDUHAN.md) di Release 1: buat profil NeoForge 1.21.1, lalu taruh mod bertanda `server+client` dan `client-only` ke folder `mods`. Atau pakai prompt TLauncher di bawah (jalan juga untuk folder CurseForge).

### Pakai TLauncher (atau launcher manual)
1. Siapkan versi **NeoForge 1.21.1** (versi `21.1.268` disarankan; aktifkan opsi *folder terpisah per versi* supaya tidak bentrok dengan mod lain, dan atur RAM minimal 6 GB). Kalau NeoForge bawaan TLauncher terlalu lama dan gagal memuat mod, pasang NeoForge `21.1.268` lewat installer resmi NeoForge ke `%APPDATA%\.minecraft`, lalu pilih versinya di TLauncher.
2. Tutup Minecraft, lalu salin semua teks di bawah ke **Antigravity**:

```text
Pasang baru modpack Seven Deadly Sins untuk TLauncher / folder manual dengan langkah ini, jangan menyentuh profil atau file lain:
1. Cek folder profil di %APPDATA%\.minecraft dan %APPDATA%\.minecraft\versions\* (khususnya versi NeoForge 1.21.1), lalu tanyakan dulu ke saya:
   - Folder profil mana yang mau dipakai sebagai <Profile>
   - Pilih paket Low PC (tanpa shader/efek berat) atau High PC (lengkap dengan shader)
2. Setelah saya jawab, download ke %TEMP%\sds_fresh_install\ dua file dari Release 1:
   - Paket pilihan:
     - Low PC: https://github.com/LukeEverley/Seven-Deadly-Sins-Modpacks/releases/download/release-1/SDS-Low-PC.mrpack
     - High PC: https://github.com/LukeEverley/Seven-Deadly-Sins-Modpacks/releases/download/release-1/SDS-High-PC.mrpack
   - Pelengkap CurseForge: https://github.com/LukeEverley/Seven-Deadly-Sins-Modpacks/releases/download/release-1/SDS-Lengkapi-Mod.bat
3. Ekstrak file .mrpack (format ZIP) ke %TEMP%\sds_fresh_install\pack\:
   - Salin seluruh isi overrides\config\ ke <Profile>\config\ (timpa jika sudah ada).
   - Untuk overrides\options.txt: jika <Profile>\options.txt belum ada, salin langsung; jika sudah ada, backup dulu ke options.txt.backup_sds lalu ganti/tambahkan hanya baris "key_" dari overrides\options.txt.
   - Baca modrinth.index.json, lalu untuk setiap entri di files[] yang env.client bukan "unsupported", download dari downloads[0] ke <Profile>\<path> (buat folder induk otomatis). Lewati file yang sudah ada dengan SHA-1 cocok; cek SHA-1 setiap file yang diunduh.
4. Set environment variable SDS_PROFILE=<Profile> lalu jalankan SDS-Lengkapi-Mod.bat (kirim Enter ke stdin agar tidak berhenti di pause) supaya sisa mod CurseForge terunduh otomatis ke <Profile>\mods\. Mod yang pembuatnya minta lewat situs: tampilkan halamannya ke saya dan buka folder <Profile>\mods\ agar saya tinggal klik Download dan menaruh filenya ke sana.
5. Pastikan <Profile>\mods\ berisi The-Seven-Deadly-Sins-1.21.1-0.57.0.jar. Hapus %TEMP%\sds_fresh_install\, lalu laporkan jumlah mod yang terpasang dan apakah ada file yang gagal diunduh.
```

</details>

<details>
<summary><b>Mod mana yang di server, mana yang hanya klien (klik)</b></summary>

Lihat [DAFTAR_UNDUHAN.md](https://github.com/LukeEverley/Seven-Deadly-Sins-Modpacks/releases/download/release-1/DAFTAR_UNDUHAN.md): grup **server+client** dipasang di server dan klien, grup **client-only** (visual, peta, UI) hanya di klien. Server tidak punya mod yang hanya untuk server.

</details>
