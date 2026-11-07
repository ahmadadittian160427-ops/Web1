# Laporan Praktikum Pertemuan 5 — Pemrograman Web 1 
##### Nama  : Ahmad Adittian
##### NIM   : 2510010479
##### Kelas : 3B Reguler Banjabaru
## Percobaan 1 — Box Model 
### Tabel 3.3 - Pengamatan Box Model
| No | Kondisi | Lebar Kotak A (px) | Lebar Kotak B (px) |
| :--- | :--- | :--- | :--- |
| 1 | padding 20px | 350 px | 300 px |
| 2 | padding 40px | 380 px | 300 px |

| No | Kondisi | Jarak judul–paragraf (px) |
| :--- | :--- | :--- |
| 3 | Block biasa | 30 px |
| 4 | Di dalam flex column | 50 px |

| No | Kondisi `.menu a` | Latar menimpa teks lain? (ya/tidak) |
| :--- | :--- | :--- |
| 5 | inline (bawaan) | tidak |
| 6 | inline-block | ya |

---

## Percobaan 2 – Flexbox Lab

### Tabel Pengamatan Flexbox
| No | Properti dan nilai | Pengamatan (tulis dengan kalimat Anda sendiri) |
| :--- | :--- | :--- |
| 1 | `display: flex` | Mengubah elemen kontainer menjadi fleksibel sehingga item di dalamnya tersusun sejajar secara horizontal. |
| 2 | `justify-content: space-between` | Item-item di dalam kontainer terdistribusi merata dengan jarak kosong di antara item, menempel di sisi kiri dan kanan. |
| 2 | `justify-content: space-evenly` | Memberikan ruang jarak kosong yang sama persis di antara item maupun di sisi tepi kiri dan kanan. |
| 3 | `align-items: stretch vs center` | Pada *stretch*, item meregang memenuhi tinggi kontainer; pada *center*, item berada di posisi tengah secara vertikal. |
| 4 | `flex-direction: column + justify-content: center` | Mengubah arah susunan item menjadi ke bawah (vertikal) dan menempatkan seluruh item di tengah kontainer. |
| 5 | 8 item × 200 px, `nowrap` vs `wrap` | Pada `nowrap`, item memaksa muat dalam satu baris; pada `wrap`, item yang tidak muat akan turun ke baris berikutnya. |
| 6 | `.b { flex-grow: 1 }` | Item dengan kelas `.b` akan membesar dan mengisi sisa ruang kosong yang tersedia di dalam baris fleksibel. |
| 7 | Lebar A / B / C (px) | *(Isi dengan hasil pengukuran lebar piksel elemen A, B, dan C di layar Anda)* |
| 8 | `.c { order: -1 }` | Mengubah urutan tampil elemen `.c` menjadi berada paling depan mendahului elemen lainnya. |
| 9 | `.c { margin-left: auto }` | Mendorong elemen `.c` agar bergeser mentok ke sisi paling kanan dari kontainer fleksibel. |
| 10 | `gap: 24px` | Memberikan jarak celah tetap sebesar 24 piksel secara konsisten di antara setiap item fleksibel. |

## Percobaan 3 – Positioning

### Tabel Pengamatan Positioning
| No | Eksperimen / Kondisi | Pengamatan (tulis dengan kalimat Anda sendiri) |
| :--- | :--- | :--- |
| 1 | Header sticky saat digulir | Header akan tetap mengikuti dan menempel di bagian atas layar saat halaman web digulir (*scroll*) ke bawah. |
| 2a | Header fixed tanpa `padding-top` body | Header menempel di atas, namun teks atau konten bagian atas halaman menjadi tertutup oleh area header tersebut. |
| 2b | Header fixed dengan `padding-top 64px` | Konten halaman turun ke bawah sehingga tidak tertutup oleh header yang bersifat *fixed*. |
| 3 | `.notif` tanpa `position: relative` | Elemen di dalam notifikasi tidak bisa diposisikan secara akurat menggunakan properti `absolute` karena mengacu pada dokumen utama. |
| 4 | `.lapis-1` `z-index: 3`, lalu `.lapis-2` `z-index: 5` | Lapisan 2 (`.lapis-2`) akan tampil berada di atas menutupi lapisan 1 (`.lapis-1`) karena memiliki nilai `z-index` yang lebih besar. |
| 5 | Header `z-index: 1` | Mengatur tingkat lapisan header agar berada di atas elemen konten biasa namun tetap di bawah elemen modal/popup tertentu. |
| 6 | Tombol Bantuan di layar 375 px | Menguji posisi tombol bantuan pada layar berukuran kecil (seluler) apakah tetap mudah diakses dan tidak keluar dari batas layar. |
## Percobaan 4 — Dashboard 
![Desktop 1366 px](desktop.png)
![Mobile 375 px](mobile.png)
 
## Jawaban Pertanyaan Analisis 
1. Berdasarkan Percobaan 1, mengapa aturan `box-sizing: border-box` hampir selalu ditulis di baris pertama stylesheet proyek?
   - **Jawaban:** Karena aturan ini memastikan bahwa ukuran lebar dan tinggi total suatu elemen sudah mencakup padding dan border di dalamnya, sehingga elemen tidak menjadi melebar atau keluar jalur dari tata letak yang diinginkan saat diberi jarak tambahan.

2. Jelaskan dengan konsep main axis dan cross axis mengapa pada Percobaan 2 eksperimen 4 item terkumpul di tengah secara vertikal.
   - **Jawaban:** Ketika `flex-direction: column` aktif, arah sumbu utama (*main axis*) berubah menjadi vertikal ke bawah, dan sumbu silang (*cross axis*) menjadi horizontal. Perintah `justify-content: center` kemudian mengatur posisi item agar berada di tengah-tengah sepanjang sumbu utama vertikal tersebut.

3. Tunjukkan perhitungan lebar B dan C pada eksperimen 7. Apa yang berubah jika `.b` diberi `flex: 1 1 auto`, bukan `flex: 1`?
   - **Jawaban:** 
     - Perhitungan lebar B dan C didasarkan pada sisa ruang kontainer yang dibagi secara proporsional sesuai nilai fleksibilitasnya.
     - Jika `.b` diberi `flex: 1 1 auto`, elemen akan memperhitungkan ukuran awal (*basis*) kontennya terlebih dahulu sebelum melakukan peregangan, sedangkan `flex: 1` (singkatan dari `1 1 0%`) mengabaikan ukuran awal dan membagi sisa ruang secara mutlak dari angka nol.

4. Mengapa pada Percobaan 3 eksperimen 3 badge menempel ke header, bukan ke pojok halaman?
   - **Jawaban:** Karena elemen pembungkus (header) tempat badge berada telah disetel dengan `position: relative`, sehingga elemen anak (`badge`) yang menggunakan `position: absolute` akan mengacu pada batas posisi header tersebut, bukan ke pojok jendela browser/halaman utama.

5. Bandingkan sticky dan fixed untuk navbar dashboard. Mana yang Anda pilih dan apa alasannya?
   - **Jawaban:** Saya memilih `sticky` karena navbar akan tetap berada di atas saat digulir, namun posisinya tetap menghormati batas alur dokumen normal dan ikut bergerak ke atas jika pengguna berada di bagian paling awal halaman.

6. Pada proyek dashboard, apa fungsi `flex: 1` pada `.wrapper`? Apa yang terjadi jika baris itu dihapus?
   - **Jawaban:** Fungsi `flex: 1` adalah membuat area kontainer `.wrapper` bersifat fleksibel untuk mengisi seluruh sisa ruang vertikal atau horizontal yang kosong di dalam layar. Jika baris tersebut dihapus, kontainer akan menyusut mengikuti ukuran konten aslinya dan meninggalkan ruang kosong di bawah/samping halaman.
 
## Kesimpulan 
Melalui praktikum ini, saya telah mempelajari penerapan *Box Model*, pengaturan tata letak modern menggunakan *Flexbox*, serta teknik *Positioning* untuk membangun antarmuka web yang responsif. Selain itu, saya juga memahami cara menyusun tata letak halaman agar dapat menyesuaikan diri dengan baik pada berbagai ukuran layar, baik perangkat desktop maupun *mobile*. Kendala utama yang dihadapi selama pengerjaan adalah mengatur posisi elemen yang kompleks dan menyesuaikan tata letak agar tidak berantakan saat ukuran layar diubah. Namun, kendala tersebut dapat diatasi dengan memahami fungsi properti CSS secara lebih teliti serta melakukan pengujian langsung pada peramban web.