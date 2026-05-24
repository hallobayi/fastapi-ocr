# FastAPI + Tesseract OCR

## Cara Menjalankan

1. Build & run
   docker-compose up --build

2. Akses API
   http://localhost:8000/docs

3. Endpoint OCR:
   POST /ocr
   Upload file gambar (jpg/png)

Hasil OCR akan muncul di JSON response.
📌 6. Cara Menjalankan

1. Build & Run

Copy code
docker-compose up --build 2. Akses API
http://localhost:8000/docs

3. Coba upload gambar di /ocr
   📌 7. Contoh curl

Copy code
curl -X POST http://localhost:8000/ocr \
 -F "file=@contoh.jpg"
