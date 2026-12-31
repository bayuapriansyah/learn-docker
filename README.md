# TODO App – Docker Learning Project

TODO App merupakan aplikasi sederhana yang dikembangkan sebagai project pembelajaran Docker. Project ini mendemonstrasikan bagaimana menjalankan dan menghubungkan beberapa komponen aplikasi menggunakan Docker, mulai dari database, backend, hingga frontend.

## Tech Stack

| Komponen | Teknologi |
|---|---|
| Frontend | Vue.js |
| Backend | Golang |
| Database | PostgreSQL |
| Containerization | Docker |

## Architecture

Aplikasi ini terdiri dari tiga komponen utama yang saling terhubung:

- **Frontend:** Menampilkan antarmuka aplikasi dan berinteraksi dengan backend.
- **Backend:** Menangani proses bisnis dan komunikasi dengan database.
- **Database:** Menyimpan data TODO menggunakan PostgreSQL.

### Port Configuration

| Service | Port |
|---|---|
| Frontend | 8081 |
| Backend | 8080 |
| PostgreSQL | 5432 |

## Prerequisites

Pastikan tools berikut sudah tersedia:

- Docker Desktop
- Go
- Node.js
- Yarn

Go, Node.js, dan Yarn diperlukan apabila ingin menjalankan frontend dan backend secara lokal. Untuk menjalankan seluruh komponen sebagai container, Docker menjadi kebutuhan utama.

---

# 1. Menjalankan Database dengan Docker

Pada tahap ini, PostgreSQL dijalankan menggunakan Docker, sedangkan frontend dan backend dijalankan secara lokal.

### Step 1 – Menjalankan PostgreSQL

Jalankan perintah berikut dari direktori utama project:

```powershell
docker run -d `
  --name todo-postgres `
  -p 5432:5432 `
  -e POSTGRES_USER=postgres `
  -e POSTGRES_PASSWORD=rahasia `
  -e POSTGRES_DB=belajar `
  --mount "type=bind,source=$($PWD.Path)\postgres\init.sql,target=/docker-entrypoint-initdb.d/init.sql,readonly" `
  -v todo-postgres-data:/var/lib/postgresql/data `
  postgres
```

Keterangan:

- `POSTGRES_USER`: Username database.
- `POSTGRES_PASSWORD`: Password database.
- `POSTGRES_DB`: Nama database.
- `init.sql`: File untuk inisialisasi database.
- `todo-postgres-data`: Volume untuk menyimpan data PostgreSQL.

### Step 2 – Mengatur Environment Variable

Backend membutuhkan konfigurasi koneksi database. Atur environment variable berikut melalui PowerShell:

```powershell
$env:DB_HOST = "localhost"
$env:DB_PORT = "5432"
$env:DB_USER = "postgres"
$env:DB_PASSWORD = "rahasia"
$env:DB_DATABASE = "belajar"
```

### Step 3 – Menjalankan Backend

Dari direktori utama project, jalankan:

```powershell
go run backend/main.go
```

Backend akan berjalan pada port `8080`.

### Step 4 – Menjalankan Frontend

Buka terminal baru, kemudian masuk ke direktori frontend:

```powershell
cd frontend
```

Install dependency:

```powershell
yarn install
```

Jalankan aplikasi:

```powershell
yarn serve
```

### Step 5 – Mengakses Aplikasi

Buka browser dan akses alamat berikut:

```text
http://localhost:8081
```

Aplikasi TODO sekarang dapat digunakan.

### Step 6 – Memeriksa Data pada Database

Untuk melihat data TODO yang tersimpan, jalankan:

```powershell
docker exec -it todo-postgres psql -U postgres -d belajar
```

Kemudian jalankan query SQL:

```sql
SELECT * FROM todo;
```

Untuk keluar dari PostgreSQL:

```sql
\q
```

---

# 2. Menjalankan Seluruh Komponen dengan Docker

Pada tahap ini, frontend, backend, dan database dijalankan seluruhnya sebagai Docker container.

### Step 1 – Membuat Docker Network

Buat network bernama `todo` agar setiap container dapat saling berkomunikasi.

```powershell
docker network create todo
```

### Step 2 – Menjalankan PostgreSQL

Jalankan database di dalam network `todo`:

```powershell
docker run -d `
  --name todo-postgres `
  -p 5432:5432 `
  -e POSTGRES_USER=postgres `
  -e POSTGRES_PASSWORD=rahasia `
  -e POSTGRES_DB=belajar `
  --mount "type=bind,source=$($PWD.Path)\postgres\init.sql,target=/docker-entrypoint-initdb.d/init.sql,readonly" `
  -v todo-postgres-data:/var/lib/postgresql/data `
  --network todo `
  postgres
```

Pastikan PostgreSQL sudah siap menerima koneksi sebelum menjalankan backend.

### Step 3 – Build Docker Image Backend

Buat Docker image untuk backend:

```powershell
docker build -t todo-backend:v1 ./backend
```

### Step 4 – Menjalankan Backend Container

Jalankan backend dan hubungkan ke database melalui Docker Network:

```powershell
docker run -d `
  --name todo-backend `
  -p 8080:8080 `
  -e DB_USER=postgres `
  -e DB_PASSWORD=rahasia `
  -e DB_HOST=todo-postgres `
  -e DB_PORT=5432 `
  -e DB_DATABASE=belajar `
  --network todo `
  todo-backend:v1
```

Backend menggunakan hostname `todo-postgres` untuk mengakses database karena kedua container berada dalam Docker Network yang sama.

### Step 5 – Build Docker Image Frontend

Buat Docker image untuk frontend:

```powershell
docker build -t todo-frontend:v1 ./frontend
```

### Step 6 – Menjalankan Frontend Container

Jalankan frontend di dalam Docker Network:

```powershell
docker run -d `
  --name todo-frontend `
  -p 8081:8080 `
  --network todo `
  todo-frontend:v1
```

### Step 7 – Mengakses Aplikasi

Buka browser dan akses alamat berikut:

```text
http://localhost:8081
```

Seluruh komponen aplikasi sekarang berjalan menggunakan Docker container.

**Catatan:** Jika frontend melakukan request API langsung dari browser, pastikan konfigurasi URL API backend mengarah ke `http://localhost:8080`. Hostname `todo-backend` hanya dapat digunakan oleh container lain di dalam Docker Network, bukan secara langsung oleh browser pengguna.

---

# 3. Memeriksa Container

Untuk melihat seluruh container yang sedang berjalan:

```powershell
docker ps
```

Untuk melihat log masing-masing container:

```powershell
docker logs todo-postgres
docker logs todo-backend
docker logs todo-frontend
```

---

# 4. Menghentikan Container

Untuk menghentikan dan menghapus container:

```powershell
docker rm -f todo-frontend todo-backend todo-postgres
```

Untuk menghapus Docker Network:

```powershell
docker network rm todo
```

Volume database `todo-postgres-data` tidak ikut terhapus ketika container dihapus.

Apabila ingin menghapus seluruh data database, jalankan:

```powershell
docker volume rm todo-postgres-data
```

**Perhatian:** Menghapus volume akan menghapus data PostgreSQL yang tersimpan di dalamnya.

---

## Learning Objectives

Melalui project ini, beberapa konsep Docker yang dipelajari meliputi:

- Menjalankan database menggunakan Docker Image.
- Menggunakan environment variable untuk konfigurasi aplikasi.
- Menghubungkan aplikasi dengan database.
- Membuat Docker Image menggunakan Dockerfile.
- Menjalankan aplikasi sebagai Docker Container.
- Menggunakan Docker Network untuk komunikasi antar-container.
- Menggunakan Docker Volume untuk persistensi data.
- Mengelola container, image, dan network.
