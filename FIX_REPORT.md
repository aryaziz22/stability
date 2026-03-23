# Task Manager API - Perbaikan Bug & Peningkatan

## Masalah yang Ditemukan & Diperbaiki

### 1. **Kode Status HTTP Salah** ❌ → ✅
- **Lokasi**: `handlers/task_handler.go` - fungsi `GetTask()`
- **Masalah**: Mengembalikan `200 OK` saat task tidak ditemukan; seharusnya `404 Not Found`
- **Perbaikan**: Ubah kode status dari `200` menjadi `404`
- **Dampak**: Client API sekarang bisa mendeteksi task yang hilang dengan benar

### 2. **Kehilangan Break dalam Delete Loop** ❌ → ✅
- **Lokasi**: `store/task_store.go` - fungsi `DeleteTask()`
- **Masalah**: Loop terus berlanjut setelah penghapusan, menyebabkan masalah potensial
- **Perbaikan**: Tambahkan return statement untuk keluar langsung setelah penghapusan
- **Dampak**: Mencegah edge cases dan meningkatkan efisiensi

### 3. **Pointer Tidak Aman ke Variabel Loop** ❌ → ✅
- **Lokasi**: `store/task_store.go` - fungsi `GetTaskByID()`
- **Masalah**: Mengembalikan `&t` (pointer ke variabel range loop) - tidak aman di Go
- **Perbaikan**: Ubah ke iterasi menggunakan index: `&Tasks[i]`
- **Dampak**: Menghilangkan bug potensial corrupting data

### 4. **Error Parsing Diabaikan** ❌ → ✅
- **Lokasi**: `handlers/task_handler.go` - `GetTask()` dan `DeleteTask()`
- **Masalah**: Menggunakan `id, _ := strconv.Atoi()` - mengabaikan error konversi
- **Perbaikan**: Tambahkan error handling dengan response `400 Bad Request`
- **Dampak**: ID tidak valid sekarang mengembalikan error yang tepat

### 5. **Tidak Ada Input Validation** ❌ → ✅
- **Lokasi**: `handlers/task_handler.go` - fungsi `CreateTask()`
- **Masalah**: Tidak ada validasi; menerima task kosong
- **Perbaikan**: Tambahkan validasi untuk memerlukan title yang tidak kosong
- **Dampak**: Mencegah data tidak valid masuk ke sistem

### 6. **Error Handling Server Hilang** ❌ → ✅
- **Lokasi**: `main.go` - fungsi `main()`
- **Masalah**: Mengabaikan return value dari `app.Listen()`
- **Perbaikan**: Tambahkan error handling dengan panic saat gagal
- **Dampak**: Mendeteksi port binding failures dan error server lainnya

---

## Peningkatan yang Ditambahkan

### **Respons API yang Lebih Baik** 🎯
- Menambahkan HTTP status codes yang bermakna (201 created, 400 bad request, 404 not found)
- Pesan error yang lebih informatif
- Format JSON response yang konsisten
- DeleteTask sekarang memberikan feedback saat task tidak ditemukan

### **Error Handling**
- Semua input user divalidasi sebelum processing
- Pesan error yang tepat membantu client debug
- Error startup server ditangkap dan dilaporkan

---

## Testing

```bash
# Jalankan server
go run main.go

# Test endpoints
curl http://localhost:3000/tasks
curl http://localhost:3000/tasks/1
curl -X POST http://localhost:3000/tasks \
  -H "Content-Type: application/json" \
  -d '{"id":3,"title":"New Task","done":false}'
curl -X DELETE http://localhost:3000/tasks/1
```

---

## File yang Dimodifikasi

- ✅ `handlers/task_handler.go` - Perbaikan status codes, error handling, validation
- ✅ `store/task_store.go` - Perbaikan pointer issue, tambah return value di DeleteTask
- ✅ `main.go` - Tambah error handling
