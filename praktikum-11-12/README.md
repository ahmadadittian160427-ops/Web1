# Praktikum Web 11–12
## A. Konsep dan Jawaban

### 1. Mengapa deretan card perlu `h-100`, dan apa fungsi `mt-auto` pada tombol card?

`h-100` digunakan agar tinggi setiap card sama atau memenuhi tinggi container yang tersedia. Dengan begitu, tampilan card menjadi lebih rapi dan sejajar.

Sedangkan `mt-auto` berfungsi memberikan jarak otomatis pada bagian atas tombol sehingga tombol berada di bagian bawah card.

### 2. Sebutkan empat cara modal Bootstrap dapat ditutup dan opsi yang mencegah dua di antaranya.

Empat cara menutup modal Bootstrap adalah:

1. Menekan tombol close (X) pada bagian atas modal.
2. Menekan tombol yang memiliki atribut `data-bs-dismiss="modal"`.
3. Mengklik area di luar modal (backdrop).
4. Menekan tombol Escape pada keyboard.

Ada dua opsi untuk mencegah modal tertutup dengan cara tertentu:

- `backdrop: 'static'` digunakan agar modal tidak tertutup ketika area di luar modal diklik.
- `keyboard: false` digunakan agar modal tidak tertutup ketika tombol Escape ditekan.

### 3. Jelaskan manfaat `event.relatedTarget` pada event `show.bs.modal`.

`event.relatedTarget` digunakan untuk mengetahui tombol atau elemen yang membuka modal.

Manfaatnya adalah kita bisa mengambil informasi dari tombol tersebut, misalnya NIM dan nama mahasiswa, kemudian menampilkan informasi tersebut di dalam modal.

Contohnya pada SIAKAD, ketika tombol Detail mahasiswa diklik, modal dapat menampilkan data mahasiswa sesuai tombol yang dipilih.

### 4. Apa perbedaan perilaku `offcanvas` dan `offcanvas-lg` di layar 375 px dan 1280 px?

Perbedaannya terletak pada ukuran layar dan perilaku tampilannya.

- **Layar 375 px:** `offcanvas` dan `offcanvas-lg` sama-sama berperilaku seperti panel yang dapat dibuka dan ditutup dari sisi layar.
- **Layar 1280 px:** `offcanvas` tetap menjadi panel yang bisa dibuka dan ditutup, sedangkan `offcanvas-lg` tampil seperti bagian layout biasa dan selalu terlihat.

Jadi, `offcanvas-lg` cocok digunakan untuk sidebar yang berubah menjadi panel pada layar kecil dan menjadi sidebar biasa pada layar besar.

### 5. Mengapa sidebar dashboard sebaiknya hanya berisi navigasi?

Sidebar dashboard sebaiknya hanya berisi navigasi agar tampilan lebih sederhana dan tidak terlalu penuh.

Selain itu, pengguna menjadi lebih mudah berpindah dari satu halaman ke halaman lain, seperti Dashboard, Mahasiswa, dan Nilai.

Dengan begitu, bagian utama dashboard dapat digunakan untuk menampilkan informasi atau data.

### 6. Apa perbedaan event `input` dan `change` pada kotak pencarian?

Perbedaannya adalah:

- **Event `input`:** berjalan setiap kali pengguna mengetik, menghapus, atau mengubah isi kotak pencarian.
- **Event `change`:** berjalan ketika nilai input sudah berubah dan perubahan tersebut dikonfirmasi, biasanya setelah pengguna selesai mengetik dan keluar dari kotak pencarian.

Contohnya, `input` cocok digunakan untuk pencarian mahasiswa secara langsung, sedangkan `change` dapat digunakan ketika pencarian dilakukan setelah pengguna selesai mengisi data.

### 7. Kapan memakai toast, alert, dan modal? Beri contoh SIAKAD untuk masing-masing.

Ketiganya memiliki fungsi yang berbeda:

**a. Toast**

Toast digunakan untuk memberikan pemberitahuan singkat yang muncul sementara dan tidak mengganggu aktivitas pengguna.

Contoh SIAKAD: Menampilkan pesan "Data mahasiswa berhasil disimpan".

**b. Alert**

Alert digunakan untuk menampilkan informasi, peringatan, atau kesalahan yang perlu diketahui pengguna.

Contoh SIAKAD: Menampilkan pesan "NIM mahasiswa tidak boleh kosong".

**c. Modal**

Modal digunakan untuk menampilkan informasi atau meminta konfirmasi dari pengguna sebelum melakukan suatu tindakan.

Contoh SIAKAD: Menampilkan detail mahasiswa atau meminta konfirmasi sebelum menghapus data mahasiswa.

---

## Kesimpulan

Dari praktikum ini, saya memahami penggunaan komponen Bootstrap seperti Card, Modal, Offcanvas, Toast, dan Alert. Saya juga memahami beberapa event JavaScript yang dapat digunakan untuk membuat dashboard lebih interaktif dan mudah digunakan.