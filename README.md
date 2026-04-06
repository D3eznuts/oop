# 🖥️ TataInAja Inventory System

> 🔥 Advanced OOP Project (4 Pilar OOP)\
> Sistem manajemen inventaris toko elektronik berbasis Python.
> Sistem dasar membuat game rpg berbasis Python.

---

## 📌 Deskripsi

**TataInAja** adalah sistem backend sederhana untuk mengelola stok dan
transaksi barang elektronik seperti **Laptop** dan **Smartphone**.

Project ini dibuat untuk mengimplementasikan konsep **Object-Oriented
Programming (OOP)** secara lengkap dan terstruktur.

---

## 🧠 Implementasi 4 Pilar OOP

### 1️⃣ Abstraction

- Menggunakan `Abstract Base Class (ABC)`
- Class `BarangElektronik` tidak bisa dibuat objek langsung
- Memiliki abstract method:
  - `tampilkan_detail()`
  - `hitung_harga_total(jumlah)`

---

### 2️⃣ Encapsulation

- Atribut sensitif dibuat **private**

  ```python
  __stok
  __harga_dasar
  ```

- Akses melalui:
  - `get_stok()`
  - `get_harga_dasar()`
  - `tambah_stok(jumlah)` dengan validasi

🛡️ **Stok tidak bisa negatif (data aman).**

---

### 3️⃣ Inheritance

Class turunan dari `BarangElektronik`:

- 💻 `Laptop`
- 📱 `Smartphone`

Masing-masing memiliki: - Atribut tambahan berbeda - Persentase pajak
berbeda

---

### 4️⃣ Polymorphism

Method dioverride pada masing-masing class:

```python
tampilkan_detail()
hitung_harga_total()
```

Fungsi global:

```python
proses_transaksi(daftar_barang)
```

Dapat menerima campuran objek Laptop & Smartphone dalam satu list.

---

## 🏗️ Struktur Project

    TataInAja/
    │
    ├── inventaris.py
    ├── README.md
    └── assets/
        ├── setup-data.png
        └── struk-transaksi.png

---

## 🖼️ Tampilan Output Program

Tambahkan screenshot hasil run program ke folder `assets/` lalu gunakan:

```markdown
![Setup Data](assets/setup-data.png)

![Struk Transaksi](assets/struk-transaksi.png)
```

---

## 🚀 Cara Menjalankan Program

1.  Pastikan Python sudah terinstall
2.  Jalankan perintah berikut di terminal:

**inventaris barang**
```bash
python inventaris.py
```
**game rpg modul**
```bash
python game.rpg.py
```
**game moba kelompok**
```bash
python games.py
```
---

## 🎯 Fitur Utama

✔ Validasi stok (tidak bisa negatif)\
✔ Perhitungan pajak otomatis\
✔ Multi tipe barang\

---

## 🔥 Highlight Project

⭐ Implementasi 4 Pilar OOP Lengkap\
⭐ Abstract Class\
⭐ Private Attribute + Getter/Setter\
⭐ Method Overriding (Polymorphism)\

---

## 👨‍💻 Author
Dean Gavrilla & Mahardika Arfuri


**Challenge OOP Advanced -- Sistem Manajemen Inventaris TataInAja**.
