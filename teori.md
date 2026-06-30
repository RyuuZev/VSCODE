# Teori Kampus vs Realitas Industri Teknologi

Dokumen ini merangkum seluruh poin diskusi mengenai jalur belajar pemrograman, dinamika rekrutmen tech, perlindungan aset digital, hingga prinsip arsitektur kode standar industri.

---

## 1. Fondasi & Peta Jalan Belajar Pemrograman

*   **Python vs Java untuk Pemula**: Python adalah pilihan terbaik untuk memulai belajar secara mandiri. Sintaksisnya bersih mirip bahasa Inggris, sehingga pemula bisa fokus 100% pada logika pemecahan masalah tanpa terhambat aturan penulisan yang rumit (kurung kurawal, titik koma).
*   **Langkah Setelah Python**: Pilihan bahasa selanjutnya harus disesuaikan dengan target karier:
    *   *AI / Data Science*: Tetap perdalam Python beserta pustaka khususnya (*Pandas, NumPy, PyTorch*).
    *   *Game Development*: Pelajari C# atau *Godot Engine* (menggunakan *GDScript* yang mirip Python).
    *   *Mobile Apps / Enterprise Backend*: Pindah ke Java atau Kotlin.
*   **Persiapan Kuliah Semester 2**: Untuk menghadapi mata kuliah Algoritma dan Struktur Data (ASD), materi krusial yang wajib dicuri start adalah:
    *   *Struktur Data Dasar*: List, Tuple, Dictionary, Set.
    *   *Algoritma Fundamental*: Searching (*Linear & Binary Search*) dan Sorting (*Bubble, Selection, Insertion Sort*).
    *   *Konsep Lanjutan*: Stack, Queue, Linked List, dan analisis efisiensi kode melalui **Big O Notation**.

---

## 2. Paradoks Akademik vs Industri Global

*   **Kurikulum Kampus (Mazhab Global vs Lokal)**: Universitas top luar negeri (seperti MIT dan Harvard) banyak menggunakan Python di kelas dasar untuk melatih *computational thinking*. Namun, kampus di Indonesia mayoritas mempertahankan Java, C, atau C++ sejak awal semester demi menyelaraskan dengan kebutuhan industri lokal (*enterprise & banking*) serta mengajarkan konsep manajemen memori fisik (*pointer*).
*   **Konsep Garbage Collector (GC)**: Diibaratkan seperti **tukang sampah otomatis** di latar belakang memori Python/Java. GC otomatis mengangkut dan menghapus data RAM yang sudah tidak terpakai oleh program. Di bahasa C/C++, pembersihan ini wajib ditulis manual oleh programmer; jika lupa, akan memicu kebocoran memori (*Memory Leak*).
*   **Posisi Java di Era Kotlin**: Meskipun Google menetapkan Kotlin sebagai bahasa utama Android sejak 2019, Java tetap diajarkan di kampus karena Kotlin berjalan di atas ekosistem Java (JVM). Selain itu, sistem backend perbankan berskala raksasa (*core banking*) masih sangat bergantung pada Java.

---

## 3. Keamanan Kode & Perlindungan Aset Perusahaan

*   **Legacy Code (Kode Warisan)**: Kode atau sistem lama peninggalan generasi programmer terdahulu yang masih aktif digunakan karena memegang fungsi krusial bisnis. Sistem ini sangat ditakuti untuk diubah secara radikal karena risiko sistem mati total (*downtime*) jauh lebih mahal daripada biaya merawatnya.
*   **Ancaman Orang Dalam (*Insider Threat*)**: Perusahaan sangat ketat melindungi kodenya dari risiko dicuri atau diacak-acak oleh karyawan lama/mantan karyawan melalui dua benteng utama:
    *   *Benteng Hukum*: Kontrak kerja yang mencakup *IP Assignment* (semua kode milik perusahaan), NDA (*Non-Disclosure Agreement*), dan jerat hukum pidana berat (UU ITE & UU Rahasia Dagang).
    *   *Benteng Teknologi*: Implementasi sistem *Data Loss Prevention* (DLP) di laptop kantor untuk memblokir Flashdisk/email pribadi, log audit otomatis pada repositori kode (GitHub/GitLab Enterprise), serta pemutusan hak akses instan (*offboarding*) dalam hitungan menit saat resign.

---

## 4. Realitas Pahit Sistem Rekrutmen (CP vs Project-Based)

*   **Ironi Tes Competitive Programming (CP)**: Perusahaan teknologi raksasa (seperti GoTo, Grab, Shopee, BCA) menggunakan platform otomatis seperti HackerRank/LeetCode karena merupakan cara penyaring massal yang paling cepat, murah, dan objektif untuk ribuan pelamar.
*   **Kelemahan Tes CP**: Tes ini memaksa kandidat berpikir cepat di bawah tekanan *timer*. Fokusnya bergeser menjadi "asal semua tes berwarna hijau/sukses berjalan", sehingga mengabaikan keterbacaan kode (*clean code*). Kandidat bisa saja lulus tes CP tingkat tinggi, namun gagal total saat disuruh membuat arsitektur aplikasi harian di kantor karena terbiasa menulis kode instan yang berantakan.
*   **Keunggulan Project-Based Test**: Jauh lebih manusiawi dan mencerminkan pekerjaan nyata seorang *Software Engineer*. Tes ini menilai kapabilitas harian seperti *data modeling*, layering DTO (*request-response*), validasi data, *error handling*, hingga penulisan dokumen API dan *unit test*. Risiko kecurangan (dibantu AI/orang lain) sangat mudah dibongkar oleh *Senior Engineer* pada sesi wawancara langsung melalui bedah kode arsitektur.

---

## 5. Prinsip Kode Standar Industri (*Production-Ready*)

*   **Kacamata Penilaian Senior Engineer**: Saat mewawancarai pelamar, seorang Senior tidak sekadar melihat program berhasil jalan, melainkan menilai 4 poin utama:
    1.  *Readability*: Keterbacaan kode (penamaan variabel yang jelas, bukan `x` atau `temp`).
    2.  *Efisiensi*: Struktur algoritma yang optimal (menghindari *nested loop* O(N²) untuk data besar).
    3.  *Edge Cases*: Penanganan kasus ekstrem (bagaimana jika input kosong atau tipe data salah).
    4.  *Refactoring*: Kedewasaan kandidat dalam menerima kritik dan mengoptimalkan ulang kodenya.
*   **Error Handling (`try-except`) vs `if-else`**: 
    *   `if-else` digunakan untuk mengontrol alur logika bisnis internal yang bisa diprediksi (contoh: validasi umur pengguna).
    *   `try-except` (*exception handling*) digunakan sebagai "jaring pengaman" saat kode berinteraksi dengan dunia luar yang bisa gagal secara mendadak di luar kendali kita (contoh: koneksi database putus, file terhapus sistem, internet mati).
*   **Modularitas & Single Responsibility Principle (SRP)**: Teknik memecah program raksasa menjadi fungsi-fungsi kecil yang mandiri. Berdasarkan huruf **S** pada *SOLID Principles*, sebuah fungsi atau kelas hanya boleh memiliki **satu tanggung jawab spesifik**. Kode yang menerapkan SRP akan sangat mudah dirawat, dikembangkan bersama tim, dan diuji secara terpisah menggunakan *unit test*.
