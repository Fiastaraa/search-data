# search-data




# Search Data App

## 📌 Deskripsi

Search Data App merupakan aplikasi Front-End sederhana yang dibuat menggunakan **React + Vite**. Aplikasi ini memungkinkan pengguna mencari data produk secara real-time melalui API dengan menerapkan **debouncing**, sehingga permintaan (request) ke API tidak dilakukan setiap kali pengguna mengetik satu karakter.

Project ini dibuat untuk memenuhi **Task Day 12 - Stage 2 Front-End Bootcamp**.

---

## 🎯 Tujuan

* Menerapkan **Controlled Input** menggunakan React.
* Menggunakan **useState** dan **useEffect**.
* Mengimplementasikan **Debouncing** agar request API lebih efisien.
* Melakukan **Fetch Data** dari REST API berdasarkan kata kunci pencarian.
* Menampilkan hasil pencarian secara dinamis.

---

## 🚀 Tech Stack

* React
* Vite
* Axios
* JavaScript (ES6+)
* CSS

---

## 📂 Struktur Folder

```text
src
│
├── components
│   ├── ProductCard.jsx
│   └── SearchBar.jsx
│
├── services
│   └── api.js
│
├── App.jsx
├── App.css
└── main.jsx
```

---

## ⚙️ Instalasi

Clone repository:

```bash
git clone <repository-url>
```

Masuk ke folder project:

```bash
cd search-data
```

Install dependency:

```bash
npm install
```

Jalankan project:

```bash
npm run dev
```

Buka browser:

```text
http://localhost:5173
```

---

## 🌐 API

Project menggunakan **DummyJSON API**.

Endpoint:

```text
https://dummyjson.com/products/search?q=keyword
```

Contoh:

```text
https://dummyjson.com/products/search?q=phone
```

---

## ✨ Fitur

* Search produk berdasarkan keyword.
* Controlled Input menggunakan React State.
* Debouncing menggunakan `setTimeout()` dan `clearTimeout()`.
* Fetch data menggunakan Axios.
* Loading indicator saat mengambil data.
* Menampilkan daftar produk secara dinamis.
* Responsive layout menggunakan CSS Grid.

---

## 📖 Cara Kerja Debouncing

Saat pengguna mengetik:

```text
p
ph
pho
phon
phone
```

Tanpa debouncing, aplikasi akan mengirim **5 request** ke server.

Dengan debouncing selama **500 ms**, request sebelumnya akan dibatalkan setiap kali pengguna mengetik karakter baru. API hanya dipanggil ketika pengguna berhenti mengetik selama 500 ms.

Hasilnya:

* Lebih sedikit request ke server.
* Aplikasi lebih cepat dan efisien.
* Mengurangi beban API.

---

## 📸 Tampilan Aplikasi

Halaman utama terdiri dari:

* Input pencarian.
* Loading indicator.
* Daftar produk.
* Card produk yang menampilkan:

  * Gambar
  * Nama produk
  * Harga

---

## 📋 Requirement yang Dipenuhi

| Requirement                 | Status |
| --------------------------- | ------ |
| Membuat project Search Data | ✅      |
| Controlled Input            | ✅      |
| Menggunakan State           | ✅      |
| Implementasi Debouncing     | ✅      |
| Fetch API berdasarkan input | ✅      |
| Menampilkan hasil pencarian | ✅      |

---

## 👨‍💻 Author

**Fiastara Seikha Arthanev**

Bootcamp Stage 2 Front-End — Task Day 12

Search Data App © 2026
