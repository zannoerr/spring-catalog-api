# Jawaban Pertanyaan Lab Week 12: Login dan Proteksi API dengan JWT

### Question 1: Mengapa JWT lebih baik daripada session-based authentication?
Karena JWT bersifat stateless, sehingga server tidak perlu menyimpan data sesi (session) pengguna di memori atau database server. Setiap request dari klien sudah membawa informasi identitas dan validasi di dalam token itu sendiri. Hal ini membuat aplikasi jauh lebih hemat memori, mudah di-scale secara horizontal ke banyak server (load balancing), serta sangat cocok untuk arsitektur REST API dan komunikasi lintas origin antara frontend dan backend yang terpisah.

### Question 2: Mengapa secret key harus disimpan di environment variable, bukan di application.properties?
Karena file `application.properties` ikut tercatat dan diunggah ke repository Git. Jika secret key ditulis langsung di dalam file tersebut (meskipun sudah di-encode menggunakan Base64, karena Base64 hanyalah encoding dan bukan enkripsi), siapa pun yang memiliki akses ke kode sumber dapat membaca kunci tersebut dan memalsukan token JWT yang valid. Menyimpannya di environment variable (`${JWT_SECRET}`) menjaga kerahasiaan kunci agar tetap terpisah dari kode program dan aman saat proyek dibagikan atau di-deploy.

### Question 3: Mengapa JwtAuthenticationFilter harus berjalan sebelum UsernamePasswordAuthenticationFilter?
Karena `UsernamePasswordAuthenticationFilter` adalah filter bawaan Spring Security yang bertugas memproses login berbasis form tradisional dan memeriksa status autentikasi pada `SecurityContext`. Dengan menempatkan `JwtAuthenticationFilter` sebelumnya (`addFilterBefore`), aplikasi dapat membaca header `Authorization: Bearer <token>`, memvalidasi tanda tangan (signature) serta masa berlaku token, lalu mengisi objek `Authentication` ke dalam `SecurityContextHolder` terlebih dahulu sebelum aturan otorisasi Spring Security mengevaluasi apakah request diizinkan mengakses endpoint yang dilindungi.

### Question 4: Mengapa endpoint `/api/auth/**` harus public, sedangkan `/api/products/**` harus authenticated?
- `/api/auth/**` harus `permitAll()` (public): Karena endpoint ini digunakan oleh pengguna untuk melakukan proses login guna mendapatkan token JWT pertama kali. Jika endpoint ini dikunci, pengguna tidak akan pernah bisa masuk atau memperoleh token.
- `/api/products/**` harus `authenticated()`: Karena endpoint ini mengelola data inti aplikasi (operasi CRUD seperti GET, POST, PUT, dan DELETE produk). Menguncinya memastikan hanya pengguna yang telah memiliki token JWT yang sah dan valid yang dapat melihat atau memodifikasi data katalog.

### Question 5: Mengapa token yang sudah dikirim dari browser masih valid setelah logout di frontend?
Karena mekanisme JWT bersifat stateless dan server tidak menyimpan daftar sesi aktif. Proses logout di frontend hanya menghapus token dari penyimpanan sisi klien (`localStorage.removeItem('jwtToken')`), bukan mencabut (revoke) token di sisi server. Selama signature token tersebut cocok dengan secret key server dan masa berlakunya (expiration time, misalnya 24 jam) belum habis, token yang sempat disalin tetap dianggap sah oleh `JwtUtils` apabila dikirimkan kembali melalui header `Authorization`.
