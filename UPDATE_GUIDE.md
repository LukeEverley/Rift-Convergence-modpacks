# Cara Pasang dan Update

Minecraft 1.21.1, NeoForge 21.1.268, mod `rift-convergence` **0.0.23** (Rift Patch v0.0.7). Semua pemain harus pakai versi yang sama.

## Download

### ⬇️ [Pasang baru: pilih Low PC atau High PC](https://github.com/LukeEverley/Rift-Convergence-modpacks/releases/tag/rift-patch-v0.0.2)

| Paket | Untuk |
| :--- | :--- |
| `SDS-Low-PC.mrpack` | PC atau laptop biasa. Tanpa shader dan efek berat |
| `SDS-High-PC.mrpack` | PC kuat. Lengkap dengan shader dan efek visual |

Paket ada di rilis v0.0.2. Sesudah memasangnya, jalankan prompt **Update dan sinkron mod** untuk naik ke versi terbaru.

### 🔄 [Sudah punya? Rift Patch v0.0.7](https://github.com/LukeEverley/Rift-Convergence-modpacks/releases/tag/rift-patch-v0.0.7)
Berisi `rift-convergence-0.0.23.jar`, `sds_mod_manifest.json`, dan `options.txt` (keybind). Tidak perlu memasang ulang paket.

## Isi patch
Moryne dirombak, Louis lebih kuat, dan SevnSoul mendapat Raise Hell. Keybind disusun ulang: jongkok di Shift, daftar pemain di Tab, dan semua tombol keyboard laptop terisi. Ada 5 mod baru: Locator Bar, TobaccoCraft, dan tiga mod sihir untuk Moryne. Dunia dan barang tetap. Rilis sebelumnya: [v0.0.5](https://github.com/LukeEverley/Rift-Convergence-modpacks/releases/tag/rift-patch-v0.0.5), [v0.0.4](https://github.com/LukeEverley/Rift-Convergence-modpacks/releases/tag/rift-patch-v0.0.4), [v0.0.3](https://github.com/LukeEverley/Rift-Convergence-modpacks/releases/tag/rift-patch-v0.0.3), [v0.0.2](https://github.com/LukeEverley/Rift-Convergence-modpacks/releases/tag/rift-patch-v0.0.2), [v0.0.1](https://github.com/LukeEverley/Rift-Convergence-modpacks/releases/tag/rift-patch-v0.0.1).

## Tombol utama
| Tombol | Fungsi | Tombol | Fungsi |
| :--- | :--- | :--- | :--- |
| Shift / Ctrl | Jongkok / lari | Alt | Dodge |
| Klik kanan | Guard dan parry | R (tahan) | Roda stance |
| Z / X / C | Skill / ultimate / jurus | Mouse 5 | Serangan dasar Moryne |
| V | Reload | N | Eksekusi |
| B (tahan) | Vein miner | Caps Lock | Kunci musuh |
| G | Rift Hub | H | Ping lokasi |
| M | Peta | Y | Emote karakter |
| Koma | Push to talk | Shift kanan | Lihat semua tombol |

## Pasang pertama kali

**Modrinth (paling gampang):**
1. Download paket pilihanmu dari rilis di atas.
2. Di Modrinth App, pilih **Add instance**, lalu **From file**, dan pilih file `.mrpack` tadi. Ini membuat profil baru.
3. Tutup Minecraft, lalu jalankan prompt **Update dan sinkron mod** di bawah (melengkapi mod yang tidak ada di Modrinth).
4. Jalankan game.

**CurseForge atau TLauncher:** buat profil baru NeoForge `21.1.268` untuk 1.21.1 (RAM minimal 6 GB), tutup Minecraft, lalu jalankan prompt **Update dan sinkron mod**. Dia akan menanyakan folder profil dan paket Low atau High, lalu memasang semuanya.

## Update dan sinkron mod (semua launcher)

Tutup Minecraft dulu. Salin teks ini ke Antigravity. Jalankan yang sama setiap ada update. Prompt membandingkan folder modmu dengan `sds_mod_manifest.json`, jadi yang sudah cocok **tidak diunduh ulang**, yang beda diganti, dan yang tidak ada di daftar dihapus.

```text
Sinkronkan mod Rift Convergence saya dengan langkah ini, jangan menyentuh saves, resource pack, atau setelan lain:
1. Cari folder profil Minecraft yang punya mods\ berisi rift-convergence-*.jar, di lokasi ini:
   - Modrinth: %APPDATA%\ModrinthApp\profiles\*
   - CurseForge: %USERPROFILE%\curseforge\minecraft\Instances\*
   - TLauncher / manual: %APPDATA%\.minecraft dan %APPDATA%\.minecraft\versions\*
   Jika ketemu lebih dari satu, tanyakan dulu mana yang dipakai. Jika tidak ketemu, berhenti dan tanyakan folder Minecraft saya.
2. Tanyakan saya: paket Low PC atau High PC? Dan ini untuk bermain (klien) atau untuk server saya?
3. Download https://github.com/LukeEverley/Rift-Convergence-modpacks/releases/download/rift-patch-v0.0.7/sds_mod_manifest.json ke %TEMP%\sds_manifest_patch.json.
4. Tentukan daftar yang diharapkan dari "mods": paket Low = tier core + low; paket High = core + low + high. Untuk server hanya side "both".
5. Scan <Profile>\mods\*.jar dan hitung SHA-256 tiap file. Bandingkan dengan daftar yang diharapkan (nama file dan "sha256").
6. Hapus dari <Profile>\mods\ file .jar yang tidak ada di daftar yang diharapkan (termasuk rift-convergence-0.0.x versi lama, EasyNPC (easy_npc, easy_npc_bundle, easy_npc_config_ui), Dox Core dan Dox Lean, TaCZ Slings, born_in_chaos, MutantMonsters, Corpse, Superb Warfare 0.8.9.2, mod pohon skill, dan Leawind). Sebutkan dulu daftar yang akan dihapus, jangan menyentuh file selain .jar. Khusus server: jangan hapus spark, servercore, dan packetfixer bila ada.
7. Untuk setiap entri yang belum ada atau SHA-256-nya beda, download HANYA entri itu:
   - source.type "modrinth", "github", atau "curseforge" (allow true): download dari source.url ke <Profile>\mods\<file>.
   - source.type "embedded": download paket .mrpack pilihan dari https://github.com/LukeEverley/Rift-Convergence-modpacks/releases/tag/rift-patch-v0.0.2 (SDS-Low-PC.mrpack atau SDS-High-PC.mrpack, format ZIP) lalu ambil file itu dari overrides\mods\.
   - source.type "curseforge" dengan allow false: buka source.page di browser, klik Download di halaman itu, pindahkan file ke <Profile>\mods\. Jika butuh login atau captcha, berhenti dan minta saya yang klik, sebutkan nama filenya. Jangan cari link unduhan dari tempat lain.
   Setelah download, cek SHA-256 cocok dengan manifest; kalau tidak cocok, hapus file itu dan laporkan.
8. Samakan dengan server: pastikan semua entri side "both" ada dan sama persis (nama dan SHA-256) dengan manifest. Mod side "client" tidak perlu ada di server. Laporkan mod server yang kurang atau berlebih.
9. Gunpack SevnSoul (klien dan server): download https://github.com/LukeEverley/Rift-Convergence-modpacks/releases/download/rift-patch-v0.0.2/sds_gun.zip ke %TEMP%\sds_gun.zip, lalu ekstrak isinya ke <Profile>\tacz\sds_gun\ (di server: <Folder server>\tacz\sds_gun\). Jika folder sds_gun sudah ada, hapus dulu isinya lalu ganti penuh. Jangan menyentuh folder tacz lainnya (tacz_default_gun, daffas).
10. Khusus klien (lewati untuk server): download https://github.com/LukeEverley/Rift-Convergence-modpacks/releases/download/rift-patch-v0.0.7/options.txt ke %TEMP%\sds_keybind_patch.txt. Jika <Profile>\options.txt belum ada, salin langsung; jika sudah ada, salin dulu sebagai <Profile>\options.txt.backup_keybind, lalu ganti HANYA baris yang diawali "key_" dengan nilai dari file itu untuk nama tombol yang sama dan tambahkan baris "key_" yang belum ada. Jangan mengubah baris lain. Hapus file sementaranya.
11. Hapus %TEMP%\sds_manifest_patch.json, sds_gun.zip dan file sementara, lalu laporkan: mod diunduh, dilewati, dihapus, gagal, jumlah tombol keybind yang diperbarui, status gunpack, dan hasil pencocokan dengan server.
```

## Bergabung
Buka Multiplayer, tambah server dengan alamat dari host dan port `25566`. Voice chat otomatis lewat UDP `24454` (host yang membuka port ini). Server tidak dibagikan, kamu hanya bergabung.

## Catatan
- Paket belum menyertakan folder config. Pengaturan mod mengikuti bawaan, dan server yang mengatur sisanya.
- Beberapa mod hanya bisa diunduh lewat halaman penulisnya di CurseForge; prompt akan meminta kamu mengklik tombol Download di halaman itu. Hak cipta mod pihak ketiga tetap milik pembuatnya.
