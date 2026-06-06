# Git-practice-Ignore-stage-2
Use .gitignore to hide sensitive data and large folders from GitHub!

# 📚 Rangkuman Lengkap: Git & .gitignore (Catatan Ayah Faris)

## 1. Dasar Git (Alur Kerja Proyek)

Masuk ke folder proyek:
```bash
cd nama-proyek
```

Cek posisi (untuk lihat folder/file):

```bash
ls
```

Cek branch aktif:

```bash
git branch
```

Simpan perubahan:

```bash
git add [nama-file]
```

atau untuk semua file:

```bash
git add .
```

```bash
git commit -m "Pesan perubahan"
```

Cek status (perintah wajib sebelum add atau commit):

```bash
git status
```

2. Sihir .gitignore (Daftar Hitam)

Membuat file:

```bash
touch .gitignore
```

Mengedit isi:

```bash
nano .gitignore
```

Tulis file/folder yang ingin disembunyikan (contoh: .env, vendor/, node_modules/)

Simpan dengan Ctrl + O lalu Enter, keluar dengan Ctrl + X

Fungsi: Menyembunyikan data rahasia (.env) dan folder besar (vendor/node_modules) agar tidak masuk ke GitHub.

---
