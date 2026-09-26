# Fitur Built-in IntelliJ IDEA

Banyak fitur penting IntelliJ IDEA sudah tersedia tanpa plugin. Berikut fitur yang paling berguna untuk coding sehari-hari.

## 1. Code Completion

**Shortcut:** `Ctrl + Space`

Membantu melengkapi kode berdasarkan konteks.

```java
String nama = "Cael";
nama.
```

Tekan `Ctrl + Space` untuk melihat method yang tersedia seperti:

```text
length()
substring()
contains()
equals()
```

**Gunanya:** tidak perlu menghafal semua nama method.

---

## 2. Quick Fix

**Shortcut:** `Alt + Enter`

Menampilkan solusi untuk error, warning, atau saran dari IntelliJ.

```text
Kode bermasalah
      ↓
Alt + Enter
      ↓
Pilih solusi
```

**Gunanya:** memperbaiki kode tanpa mencari solusi secara manual.

---

## 3. Rename

**Shortcut:** `Shift + F6`

Mengganti nama variable, method, atau class sekaligus memperbarui penggunaannya.

```java
int jumlah = 10;

System.out.println(jumlah);
```

Rename `jumlah` → `total` akan menghasilkan:

```java
int total = 10;

System.out.println(total);
```

**Gunanya:** lebih aman daripada `Find & Replace`.

---

## 4. Go to Definition

**Shortcut:** `Ctrl + B`

Melompat ke tempat sebuah class, method, atau variable didefinisikan.

```java
hitung(10, 20);
```

Tekan `Ctrl + B` pada `hitung` untuk menuju definisi method tersebut.

**Gunanya:** memahami kode tanpa mencari file secara manual.

---

## 5. Find Usages

**Shortcut:** `Alt + F7`

Mencari semua tempat sebuah variable, method, atau class digunakan.

```java
hitungTotal()
```

Tekan `Alt + F7` untuk melihat semua pemanggilannya.

**Gunanya:** mengetahui dampak perubahan suatu kode.

---

## 6. Search Everywhere

**Shortcut:** `Shift` + `Shift`

Mencari hampir apa pun di IntelliJ:

```text
File
Class
Method
Setting
Action
```

Contoh:

```text
Shift Shift
→ ketik "Reformat Code"
```

IntelliJ akan menemukan fitur tersebut beserta shortcut-nya.

**Gunanya:** kalau lupa nama menu atau shortcut, cari lewat sini.

---

## 7. Reformat Code

**Shortcut:** `Ctrl + Alt + L`

Merapikan format kode secara otomatis.

Sebelum:

```java
if(x>10){
System.out.println(x);
}
```

Sesudah:

```java
if (x > 10) {
    System.out.println(x);
}
```

**Gunanya:** membuat kode konsisten dan mudah dibaca.

---

## 8. Debugger

Debugger memungkinkan kita menjalankan program **baris demi baris** sambil melihat nilai variable.

Alur dasarnya:

```text
Pasang Breakpoint
      ↓
Debug Program
      ↓
Program berhenti
      ↓
Lihat nilai variable
      ↓
Jalankan baris berikutnya
```

Contoh:

```java
int a = 10;
int b = 20;
int hasil = a + b;
```

Debugger bisa menunjukkan perubahan:

```text
a = 10
b = 20
hasil = 30
```

**Gunanya:** memahami kenapa program menghasilkan sesuatu, terutama saat debugging algoritma.

---

## 9. Refactoring

IntelliJ dapat mengubah struktur kode secara otomatis tanpa mengubah fungsi program.

Contoh:

```text
Rename
Extract Method
Extract Variable
Move
Inline
```

Shortcut menu refactoring:

`Ctrl + Alt + Shift + T`

**Gunanya:** merapikan dan mengembangkan kode dengan lebih aman.

---

## 10. Generate Code

**Shortcut:** `Alt + Insert`

Membuat kode tertentu secara otomatis.

Pada Java, contohnya:

```text
Constructor
Getter
Setter
Override Method
```

**Gunanya:** mengurangi penulisan kode boilerplate.

---

# Shortcut yang Perlu Dihafal

| Shortcut                 | Fungsi            |
| ------------------------ | ----------------- |
| `Ctrl + Space`           | Code Completion   |
| `Alt + Enter`            | Quick Fix         |
| `Shift + F6`             | Rename            |
| `Ctrl + B`               | Go to Definition  |
| `Alt + F7`               | Find Usages       |
| `Shift Shift`            | Search Everywhere |
| `Ctrl + Alt + L`         | Reformat Code     |
| `Alt + Insert`           | Generate Code     |
| `Ctrl + Alt + Shift + T` | Refactoring       |

## Prioritas Belajar

Kalau baru mulai, hafalkan dulu:

```text
1. Shift Shift
2. Ctrl + Space
3. Alt + Enter
4. Ctrl + B
5. Shift + F6
6. Ctrl + Alt + L
7. Debugger
```

Fitur-fitur ini sudah cukup untuk membuat IntelliJ jauh lebih powerful tanpa memasang banyak plugin.
