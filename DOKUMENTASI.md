# Dokumentasi Pembelajaran Git

> Materi 3.8 — Version Control / Git
> Praktik: membuat repository lokal, mengelola perubahan, branching, merging,
> menghubungkan ke GitHub, serta menerapkan Conventional Commits.

## 1. Pengenalan Version Control
Version Control adalah sistem pencatatan perubahan file dari waktu ke waktu
sehingga setiap perubahan dapat dilacak, dikembalikan, dan dikerjakan bersama tim.
Git adalah version control terdistribusi: setiap developer memiliki salinan
repository lengkap di komputernya sendiri.

## 2. Instalasi & Konfigurasi
- `git --version` — mengecek versi Git yang terpasang (v2.54.0).
- `git config --global user.name` — mengatur nama author.
- `git config --global user.email` — mengatur email author.
- `git config --list` — melihat seluruh konfigurasi aktif.

![Konfigurasi Git](image/screenshot_20261207_095423.png)

## 3. Repository & Git init
Repository dibuat dengan `git init`. Perintah ini membuat folder tersembunyi
`.git/` yang menjadi database riwayat Git.

```bash
mkdir git-practice
cd git-practice
git init
ls -la   # terlihat folder .git
```

![Inisialisasi repository](image/screenshot_20261207_095453.png)

## 4. Alur Kerja Git
Working Directory -> Staging Area -> Repository

1. **Working Directory** — folder kerja tempat file diedit.
2. **Staging Area** — antrian perubahan yang disiapkan (`git add`).
3. **Repository** — riwayat commit permanen (`git commit`).

## 5. Perintah Dasar
```bash
git status        # cek kondisi file
git add .         # masukkan perubahan ke staging
git commit -m ""  # simpan perubahan ke repository
git log --oneline # lihat riwayat commit
```

![Status, add, commit](image/screenshot_20261207_095604.png)

![Status bersih dan log](image/screenshot_20261207_095622.png)

![Commit kedua dengan Conventional Commits](image/screenshot_20261207_095701.png)

## 6. Branch
```bash
git branch               # lihat daftar branch
git switch -c feature/about  # buat + pindah branch
git switch main          # pindah branch
git branch -m master main    # ganti nama branch
```

![Membuat branch feature/about](image/screenshot_20261207_102921.png)

![Rename branch master menjadi main](image/screenshot_20261207_102950.png)

## 7. Merge
```bash
git switch main
git merge feature/about   # menggabungkan branch
```
Pada praktik ini merge berjalan **fast-forward** karena main belum berubah.

![Merge feature/about ke main](image/screenshot_20261207_103046.png)

## 8. Remote & GitHub
```bash
git remote add origin https://github.com/xDzaky/git-practice.git
git remote -v
git pull origin main
git push
```

![Repository di GitHub](image/screenshot_20261208_134950.png)

![git pull dari GitHub](image/screenshot_20261208_143650.png)

![git push ke GitHub](image/screenshot_20261208_144133.png)

## 9. Conventional Commits
Format: `<type>(<scope>): <deskripsi>`

| Type | Kegunaan |
|------|----------|
| feat | fitur baru |
| fix | perbaikan bug |
| docs | dokumentasi |
| style | format kode |
| refactor | rewrite tanpa ubah fungsi |
| chore | maintenance |

Contoh yang dipakai pada praktik ini:
- `docs: tambah readme awal`
- `feat: tambah deskripsi project di readme`
- `feat(about): tambah halaman about`
- `docs: tambah dokumentasi pembelajaran git`

![Push dokumentasi ke GitHub](image/screenshot_20261208_145724.png)

## 10. Verifikasi Akhir
```bash
git log --oneline --graph
git remote -v
git status
```

![Verifikasi akhir: log, remote, status](image/screenshot_20261208_145815.png)
