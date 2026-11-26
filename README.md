# 💖 Website Ucapan Ulang Tahun Romantis (Editorial Scrapbook & Digital Love Letter)

Website ucapan ulang tahun interaktif bergaya **Editorial Scrapbook & Digital Love Letter** dalam Bahasa Indonesia, dirancang khusus dengan pendekatan **Mobile-First UI/UX** (tampilan proporsional di smartphone 360px–430px dan otomatis terpusat rapi seperti aplikasi mobile di desktop).

---

## ✨ Fitur & Keunggulan Utama

1. **Estetika Scrapbook & Editorial Modern**:
   - Palet warna lembut: Soft Cream (`#FAF6F2`), Blush Pink (`#F8DCE2`), Dusty Rose (`#C95D78`), dan Deep Charcoal (`#231F20`).
   - Tekstur kertas halus (*paper texture*), aksen pita washi (*washi tape*), dan bingkai foto polaroid miring yang estetik.
   - Kombinasi tipografi elegan: *Playfair Display*, *Plus Jakarta Sans*, dan tulisan tangan *Caveat*.

2. **Hero Section & Tampilan Pembuka**:
   - Bingkai foto organik (*squircle / organic blob*) dengan glow pink dan lencana hati.
   - Paragraf ucapan pembuka yang manis dan dua tombol aksi romantis (*✨ Rayakan!* dan *✉️ Baca Suratku*).
   - Musik latar (*"Mesra-mesraannya kecil-kecilan dulu"* oleh Sal Priadi) langsung diputar otomatis saat website dibuka.

3. **Sepucuk Surat Cinta Interaktif (Tap-to-Open Envelope)**:
   - Amplop warna krem-blush dengan segel lilin (*wax seal*) berikon hati `♥` dan prangko cinta.
   - Saat segel diketuk, amplop terbuka memicu semburan confetti dan menampilkan kartu surat cinta dengan tanda tangan tulisan tangan.

4. **Scrapbook Timeline (Kenangan Kita)**:
   - Garis waktu putus-putus (*dashed line*) vertikal yang ramah layar smartphone.
   - 6 milestone kenangan lengkap dengan washi tape, badge nomor `01` s/d `06`, foto, judul, dan cerita kenangan.

5. **Seribu Harapan & Doa**:
   - 6 kartu harapan berdesain lembut dengan ikon (*Selalu Bahagia, Mimpi Terwujud, Cinta Abadi, Hidup Penuh Warna, Sukses Selalu, Tumbuh & Berkembang*).

6. **Filterable Photo Gallery & Scrapbook Lightbox**:
   - Tab kategori filter yang bisa digeser horizontal di HP: *Semua, Spesial, Cinta, Momen, Jalan-jalan*.
   - Grid 2-kolom potret dengan kartu foto polaroid, label kategori, dan judul.
   - **Interactive Lightbox Modal**: Mendukung gestur *swipe* layar sentuh di HP, tombol panah keyboard/klik, deretan thumbnail, dan cerita di balik setiap foto.

7. **Romantic Quote Carousel**:
   - Tanda kutip pudar artistik dengan kutipan romantis yang berganti otomatis setiap 5 detik.

8. **Banner Penutup & Kontrol Musik Global**:
   - Tombol mengambang pemutar musik (berputar saat aktif) dengan **Web Audio API synthesizer** (melodi piano/lonceng romantis tanpa perlu koneksi file eksternal) serta opsi memasukkan link lagu MP3 sendiri.
   - Efek hujan confetti warna pastel-pink dan ikon hati melayang (*floating hearts*) setiap kali tombol perayaan ditekan.

---

## 🛠️ Cara Kustomisasi Sangat Mudah (Cukup Edit Objek `CONFIG`)

Buka file [index.html](file:///d:/tobel%20ucapan/index.html) menggunakan teks editor (seperti VS Code atau Notepad). Di bagian awal tag `<script>`, temukan objek `CONFIG`:

```javascript
const CONFIG = {
  // 1. Nama Pasangan & Pengirim
  recipientName: "Tobel", // Ganti dengan nama panggilan pasanganmu
  senderName: "Aku yang mencintaimu", // Nama/panggilanmu

  // 2. Target Tanggal Ulang Tahun (Format: YYYY-MM-DDTHH:mm:ss)
  targetDate: "2026-12-31T00:00:00",

  // 3. Musik Latar (Opsional: Masukkan URL MP3 lokal atau online)
  // Contoh: "./lagu-kita.mp3" atau "https://domain.com/lagu.mp3"
  // Jika dikosongkan (""), web otomatis memainkan alunan melodi piano romantis built-in!
  musicUrl: "",

  // 4. Foto-Foto Utama (Ganti dengan foto sendiri di folder yang sama)
  heroPhoto: "./foto-hero.jpg",
  polaroidPhoto: "./foto-surat.jpg",
  closingBgPhoto: "./foto-penutup.jpg",

  // 5. Pesan Surat Cinta
  letter: {
    salutation: "Untukmu Sayang Tersayang,",
    paragraphs: [
      "Tuliskan paragraf pertama isi hatimu...",
      "Tuliskan paragraf keduamu...",
      "Tuliskan doa dan harapanmu..."
    ],
    sender: "Dengan sepenuh cintaku, Aku ♥"
  },

  // 6. Timeline Kenangan Kita (6 Momen)
  timeline: [
    {
      badge: "01",
      title: "Hari Pertama Kita Ketemu",
      subtitle: "Tatapan pertama yang mengubah segalanya",
      date: "Awal Cerita Indah",
      desc: "Cerita singkat momen ini...",
      image: "https://... atau ./foto1.jpg"
    },
    // ...
  ],

  // 7. Harapan & Doa, Galeri Foto, serta Kutipan
  // Semua dapat disesuaikan dengan bebas langsung di CONFIG!
};
```

---

## 🚀 Cara Menjalankan & Membuka

1. **Buka Langsung di Browser**:
   - Cukup klik dua kali file `index.html` di komputermu, dan browser (Chrome, Edge, Safari, Firefox) akan langsung menampilkannya.
2. **Lihat di Smartphone**:
   - Jika ingin membuka di smartphone sebelum di-hosting, kamu bisa menggunakan ekstensi VS Code *Live Server* atau Python command `python -m http.server 8080`, lalu buka alamat IP lokal di HP yang terhubung ke WiFi yang sama.

---

## 🌐 Cara Mengirimkan ke Pasangan (Hosting Gratis)

Agar bisa diakses pasanganmu melalui link WhatsApp:
1. **GitHub Pages (Gratis)**:
   - Buat repositori baru di GitHub (misal: `hbd-sayang`).
   - Unggah file `index.html` dan foto-fotomu ke repositori tersebut.
   - Masuk ke tab **Settings > Pages**, pilih branch `main`, dan klik **Save**.
   - Dalam 1-2 menit, kamu akan mendapatkan link seperti `https://username.github.io/hbd-sayang/`.
2. **Vercel / Netlify**:
   - Cukup *drag and drop* folder `tobel ucapan` ke dashboard [Netlify Drop](https://app.netlify.com/drop) untuk langsung mendapatkan link publik dalam hitungan detik.
