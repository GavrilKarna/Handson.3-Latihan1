Eksperimen 1: Session Cookie vs Persistent Cookie
sessionTest: [hilang/ada?] Ada
persistentTest: [hilang/ada?] Ada

Eksperimen 2: Path Restriction
Tabel Hasil:
| Halaman                       | cookieRoot | cookieAdmin |
| `/index.html`                 |    Ada     |    Tidak    |
| `/admin/index.html`           |    Ada     |    Ada      |
| `/admin/dashboard/index.html` |    Ada     |    Ada      |
Analisis:
Cookie dengan Path=/admin akan dikirim ke:
- /admin ✓ atau ✗? ✓
- /admin/dashboard ✓ atau ✗? ✓
- /profile ✓ atau ✗? ✗
- / ✓ atau ✗? ✗

Eksperimen 3: Secure Flag
Cookie Secure tersimpan di localhost HTTP?(Ya/Tidak) YA
Mengapa bisa tersimpan? 
Karena browser memberikan exception khusus untuk localhost dan 127.0.0.1 agar developer bisa melakukan testing meskipun belum menggunakan HTTPS.

Pertanyaan Refleksi
Jawab pertanyaan berikut di bagian "Catatan Eksperimen":
1. Mengapa session cookie (tanpa Max-Age) berguna untuk login?
Session cookie berguna untuk login karena cookie ini otomatis hilang saat browser ditutup. Hal ini meningkatkan keamanan karena pengguna akan langsung logout, sehingga mengurangi risiko akun tetap terbuka di komputer umum.
2. Jika kamu membuat aplikasi e-commerce, atribut apa yang akan kamu gunakan untuk cookie session ID? Jelaskan alasannya.
Cookie session ID sebaiknya menggunakan atribut HttpOnly untuk mencegah pencurian lewat JavaScript, Secure agar hanya dikirim melalui HTTPS.
3. Apa risiko keamanan jika cookie session TIDAK menggunakan HttpOnly?
Tanpa HttpOnly, cookie dapat diakses oleh JavaScript. Jika terjadi serangan XSS, session ID bisa dicuri dan akun pengguna dapat dibajak tanpa login ulang.
4. Kapan sebaiknya menggunakan Expires vs Max-Age?
Max-Age lebih direkomendasikan karena menggunakan hitungan detik dan lebih konsisten. Expires jarang digunakan karena bergantung pada waktu sistem yang bisa berbeda-beda.
5. Apa yang terjadi jika Domain cookie di-set ke `.example.com`?
Cookie dapat diakses oleh semua subdomain. Jika salah satu subdomain diretas, cookie berisiko bocor dan disalahgunakan di seluruh website.