# Situs Desa Pandanrejo

Repositori ini berisi halaman statis (`index.html`, `styles.css`, dst.) untuk situs Desa Pandanrejo.

## Deployment ke GitHub Pages

1. **Inisialisasi repo Git** di dalam folder `website`:  
   ```powershell
   cd e:\project\website
   git init
   git add .
   git commit -m "Initial commit"
   ```

2. **Buat repository di GitHub** (misalnya `username/pandanrejo`).
   - Jika belum punya akun, daftar terlebih dahulu.
   - Setelah repo dibuat, ikuti instruksi untuk menambahkan remote:
     ```powershell
     git remote add origin https://github.com/username/pandanrejo.git
     git push -u origin main
     ```

3. **Aktifkan GitHub Pages**
   - Di halaman repo GitHub, buka *Settings* → *Pages*.  
   - Pilih branch `main` (atau `gh-pages` jika Anda menggunakan branch terpisah) dan direktori `/ (root)`.
   - Simpan. GitHub akan menyediakan URL seperti `https://username.github.io/pandanrejo/`.

4. **Domain kustom (opsional)**
   - Di halaman *Pages* di Settings terdapat bagian "Custom domain" atau pada tampilan gambar: tempat untuk menambahkan "What domain would you like to add?".
   - **Masukkan domain root saja**, bukan dengan `www` di depannya. Contoh yang benar: `pandanrejo.example`.
     - GitHub Pages secara internal hanya menerima *root domain* dan akan otomatis men-redirect `www` ke root atau sebaliknya kalau Anda mengatur CNAME tambahan.
     - Jika Anda lihat pesan ero r "Domain cannot start with 'www' prefix", hanya hapus `www` dari awal.
   - Setelah menambah root domain, GitHub akan memberi instruksi DNS yang harus ditambahkan di registrar.
     - **Catatan A/CNAME** untuk mengarahkan alamat utama ke Pages (mis. `A` record ke IP GitHub Pages atau `CNAME` ke `username.github.io`).
     - **Jika GitHub meminta verifikasi tambahan**, mereka akan menampilkan kode TXT seperti pada screenshot: hostname `_github-pages-challenge-xxxx` dan nilai teks panjang. Tambahkan **record TXT** tersebut di pengaturan DNS domain Anda.
       1. Buka panel DNS registrar Anda.
       2. Tambah record baru: tipe `TXT`, nama/host `_<code>.<yourdomain>` (GitHub memberikan nama lengkap) dan isi nilai dengan string verifikasi yang diberikan.
       3. Tunggu propagasi (bisa beberapa menit hingga 24 jam).
          - Jika GitHub menampilkan peringatan kuning seperti “We were unable to verify ownership…” itu berarti record TXT belum terlihat oleh server mereka. Pastikan Anda telah menambahkan record dengan benar dan beri waktu sampai DNS berubah. Anda bisa memeriksa sendiri dengan tool seperti `nslookup -type=TXT _github-pages-challenge-xxxx.yourdomain` atau menggunakan layanan DNS lookup online.
       4. Kembali ke Settings GitHub Pages dan klik tombol **Verify**.
   - Setelah semua catatan DNS terproses dan diverifikasi, domain akan ditandai *Verified* dan situs akan melayani `https://yourdomain`.
   - Anda juga bisa menaruh file `CNAME` di root repo yang hanya berisi nama domain custom Anda.

5. **Google Search Console**
   - Tambahkan URL Pages (baik default GitHub Pages atau domain custom) ke Search Console.
   - Submit sitemap (mis. `https://username.github.io/pandanrejo/sitemap.xml` atau `https://www.pandanrejo.example/sitemap.xml`).
   - Ini membantu Google mengindeks halaman Anda lebih cepat.

## Contoh GitHub Actions untuk publikasi otomatis
File `.github/workflows/pages.yml` akan mendorong isi folder ke Pages setiap kali `main` di-push.

```yaml
name: Deploy to GitHub Pages

on:
  push:
    branches:
      - main

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - name: Deploy
        uses: peaceiris/actions-gh-pages@v3
        with:
          github_token: ${{ secrets.GITHUB_TOKEN }}
          publish_dir: ./
          # optional: set publish_branch: gh-pages
```

## Menambahkan `robots.txt` dan `sitemap.xml`
Letakkan file berikut di root agar mesin pencari dapat merayapi situs dengan benar.

`robots.txt`:
```
User-agent: *
Allow: /
Sitemap: https://username.github.io/pandanrejo/sitemap.xml
```

`sitemap.xml` (sesuaikan URL dasar):
```xml
<?xml version="1.0" encoding="UTF-8"?>
<urlset xmlns="http://www.sitemaps.org/schemas/sitemap/0.9">
  <url>
    <loc>https://username.github.io/pandanrejo/</loc>
    <lastmod>2026-02-24</lastmod>
    <changefreq>monthly</changefreq>
  </url>
</urlset>
```

## Ringkas
Setelah mem-push dan mengaktifkan Pages, situs Anda akan dapat diakses publik. Langkah selanjutnya adalah submit ke Google Search Console agar hasil pencarian Google dapat menampilkan halaman Anda.