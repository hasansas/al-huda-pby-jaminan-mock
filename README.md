# Mockup APK Jaminan

Buka `index.html` di browser dengan koneksi internet. Vue, Vuetify, ikon, dan font dimuat melalui CDN. Pilih **Lanjutkan untuk masuk**, lalu pilih peran simulasi pada bagian atas untuk mencoba tindakan sesuai peran.

Contoh alur:

- **Admin Cabang**: buka jaminan Budi Santoso untuk mencatat penerimaan, lalu cetak pratinjau bukti dua rangkap. Jaminan Siti menunjukkan contoh status pembiayaan yang belum terkonfirmasi.
- **PIC Ekspedisi / Admin Jaminan**: catat pengiriman atau konfirmasikan penerimaan. Contoh sertifikat Siti sedang dikirim ke pusat; lokasinya tetap cabang sampai dikonfirmasi.
- **Koordinator Admin**: buka jaminan Nur Aisyah yang telah diterima di pusat, lalu pilih jalur non-pengikatan atau pengikatan.
- **Admin Jaminan / PIC Ekspedisi**: daftarkan pengikatan dan catat ekspedisi 1, 2, 3 serta pengembalian. Jaminan Dewi Lestari sudah sampai pada tahap ekspedisi 3 untuk mencoba pencatatan fisik dan digital terpisah.
- **Koordinator Admin → Admin Jaminan → Petugas Brankas**: setelah pengembalian diterima, periksa akta, catat proses jadi dan konfirmasikan penerimaan brankas. Jalur non-pengikatan juga memerlukan konfirmasi petugas brankas.

Ini adalah prototipe visual dan interaktif. Login/SSO, otorisasi server, data pembiayaan, verifikasi identitas, tanda tangan dan penyimpanan file belum terhubung; persetujuan dan bukti yang ditampilkan tidak sah untuk operasional. Tanda tangan dan unggahan hanya menyimpan nama yang diketik/dipilih, bukan file asli. Formulir resmi, prosedur penanganan insiden, pemulihan status pembiayaan yang belum tersinkron dan keputusan bisnis terkait masih memerlukan pengesahan atau implementasi lebih lanjut.

Data contoh, nama berkas dan tindakan disimpan pada `localStorage` browser dengan kunci `alhuda-jaminan-mockup-v1`. Hapus kunci tersebut untuk mengembalikan data awal. Jangan memasukkan data pribadi atau dokumen asli. Cetak bukti membuka dialog cetak browser dengan dua rangkap pratinjau.
