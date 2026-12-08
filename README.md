# Portofolio Hamdhan Muhammad Sholeh (versi rak jaringan)

Tugas Ujian Sekolah TKJ Kelas XI, Tahap 2: Project Portfolio Bootstrap.
Bootstrap 5.3, HTML5 semantik, responsif, mode terang/gelap.

## Cara kerja
- Semua bagian (Tentang, Pendidikan, Proyek, Sertifikat, Kontak) berupa panel. Klik panel untuk membuka isinya.
- Di dalam panel: kartu keahlian dan detail proyek juga dibuka dengan klik.
- Filter proyek (JS DOM), modal sertifikat (Bootstrap), formulir kontak, tema terang/gelap tersimpan di browser.
- Alamat seperti `index.html#projects` langsung membuka panel yang dituju.

## Struktur folder
```
index.html
README.md
assets/
  css/style.css
  js/script.js
  img/ (foto-profil.jpg, sertifikat-1..3.jpg, proyek-*.jpg/png, logo-*.jpg/png)
```

## Agar formulir benar-benar mengirim pesan
Buat formulir di Formspree, lalu isi `data-endpoint="https://formspree.io/f/xxxx"` pada tag `<form id="contactForm">` di index.html.

## Publikasi
Repo public > Settings > Pages > Deploy from a branch > main / root.