# LKP 4A - REST API Express.js

## Deskripsi
Project ini merupakan REST API sederhana menggunakan Node.js dan Express.js untuk mengelola data barang dengan operasi CRUD (Create, Read, Update, Delete).

Data disimpan sementara menggunakan array (in-memory), sehingga belum menggunakan database.

## Teknologi
- Node.js
- Express.js
- Nodemon

## Instalasi

1. Clone atau download project.
2. Buka folder project melalui VS Code.
3. Jalankan perintah:

```bash
npm install
```

4. Jalankan server:

```bash
npm run dev
```

5. Server berjalan pada:

`http://localhost:3000`

## Dokumentasi Endpoint

| Method | Endpoint | Fungsi |
|---|---|---|
| GET | /api/items | Menampilkan semua barang |
| GET | /api/items/:id | Menampilkan barang berdasarkan ID |
| POST | /api/items | Menambahkan barang |
| PUT | /api/items/:id | Mengubah data barang |
| DELETE | /api/items/:id | Menghapus barang |

## Contoh Request

### 1. GET Semua Barang

`GET /api/items`

Menampilkan seluruh data barang.

### 2. GET Barang Berdasarkan ID

`GET /api/items/1`

Menampilkan barang dengan ID 1.

### 3. POST Menambahkan Barang

`POST /api/items`

Body JSON:

```json
{
  "nama": "Keyboard",
  "harga": 300000
}
```

### 4. PUT Mengubah Barang

`PUT /api/items/1`

Body JSON:

```json
{
  "harga": 7500000
}
```

### 5. DELETE Menghapus Barang

`DELETE /api/items/2`

Menghapus barang dengan ID 2.

## Struktur Data

Contoh data barang:

```json
{
  "id": 1,
  "nama": "Laptop",
  "harga": 8000000
}
```

## Catatan

Project ini menggunakan penyimpanan in-memory. Data akan kembali ke kondisi awal ketika server dimatikan atau dijalankan ulang.