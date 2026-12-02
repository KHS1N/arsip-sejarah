# 📜 API JSON Publik — Arsip & Transkripsi Sejarah Nusantara

![API Type](https://img.shields.io/badge/API-REST%20JSON-0f766e?style=flat-square)
![CORS](https://img.shields.io/badge/CORS-Enabled%20(*)-10b981?style=flat-square)
![Method](https://img.shields.io/badge/Method-GET-2563eb?style=flat-square)
![Data](https://img.shields.io/badge/Arsip-Nusantara%20%26%20VOC-b45309?style=flat-square)

Antarmuka pemrograman aplikasi (**REST API JSON**) terbuka untuk mengakses koleksi transkripsi naskah sejarah Kepulauan Sunda Kecil / Nusantara (termasuk arsip era VOC / *Nationaal Archief*) beserta terjemahan Bahasa Indonesia.

Koleksi arsip berfokus pada enam entitas kerajaan historis di Pulau Sumbawa dan sekitarnya:
**Bima** • **Dompu** • **Sumbawa** • **Sanggar** • **Pekat** • **Tambora**

---

## 📑 Daftar Isi

- [Endpoint Utama](#-endpoint-utama)
- [Autentikasi (Opsional)](#-autentikasi-opsional)
- [Parameter Query](#-parameter-query)
- [Struktur Respons JSON](#-struktur-respons-json)
- [Deskripsi Field Data](#-deskripsi-field-data)
- [Contoh Integrasi Kode](#-contoh-integrasi-kode)
  - [cURL (Terminal)](#1-curl-terminal)
  - [JavaScript / Fetch API](#2-javascript--fetch-api)
  - [Python (`requests`)](#3-python-requests)
  - [PHP (`cURL`)](#4-php-curl)
- [Kode Status HTTP & Penanganan Error](#-kode-status-http--penanganan-error)
- [Praktik Terbaik (Best Practices)](#-praktik-terbaik-best-practices)

---

## 🌐 Endpoint Utama

```http
GET https://cakicula.my.id/portaldata/index.php?api=json
```

| Spesifikasi | Keterangan |
| :--- | :--- |
| **Base URL** | `https://cakicula.my.id/portaldata/index.php?api=json` |
| **Metode HTTP** | `GET` (mendukung `OPTIONS` untuk *CORS preflight*) |
| **Format Respons** | `application/json; charset=utf-8` |
| **Dukungan CORS** | Aktif untuk semua origin (`Access-Control-Allow-Origin: *`) |

---

## 🔐 Autentikasi (Opsional)

Secara bawaan, API dapat diakses secara publik tanpa token. Namun, apabila Administrator Portal mengaktifkan proteksi **API Key**, pengembang wajib menyertakan token melalui salah satu dari 3 metode berikut:

1. **Query Parameter URL:**
   ```http
   GET https://cakicula.my.id/portaldata/index.php?api=json&api_key=TOKEN_ANDA
   ```
2. **Header `X-API-Key`:**
   ```http
   X-API-Key: TOKEN_ANDA
   ```
3. **Header `Authorization` (Bearer Token):**
   ```http
   Authorization: Bearer TOKEN_ANDA
   ```

---

## 🔎 Parameter Query

Semua parameter bersifat **opsional** dan ditambahkan setelah `?api=json` menggunakan penghubung `&`:

| Parameter | Tipe | Default | Deskripsi | Contoh |
| :--- | :--- | :--- | :--- | :--- |
| `kingdom` | `string` | *(semua)* | Filter berdasarkan kerajaan (`bima`, `dompu`, `sumbawa`, `sanggar`, `pekat`, `tambora`). Tidak peka huruf besar/kecil. | `&kingdom=bima` |
| `q` | `string` | *(kosong)* | Pencarian kata kunci pada judul, nama arsip, teks asli Belanda, maupun terjemahan Indonesia. | `&q=Abdul+Kahir` |
| `year_from` | `integer` | *(tanpa batas)* | Batas awal tahun naskah (inklusif). | `&year_from=1650` |
| `year_to` | `integer` | *(tanpa batas)* | Batas akhir tahun naskah (inklusif). | `&year_to=1750` |
| `uid` | `string` | *(kosong)* | Mengambil satu naskah spesifik berdasarkan pengenal unik (`uid`). | `&uid=trans:nl-hana-1.04.02-1312-0123` |
| `offset` | `integer` | `0` | Posisi indeks awal data untuk keperluan paginasi (`>= 0`). | `&offset=0` |
| `limit` | `integer` | *(semua hasil)* | Jumlah maksimal rekaman dalam satu respons (`1` hingga `500`). | `&limit=25` |
| `api_key` | `string` | *(opsional)* | Token autentikasi jika proteksi API Key diaktifkan oleh Admin. | `&api_key=TOKEN_ANDA` |

---

## 📦 Struktur Respons JSON

Contoh respons sukses (`HTTP 200 OK`):

```json
{
  "ok": true,
  "source": "Arsip & Transkripsi Sejarah Nusantara",
  "updated_at": "2026-12-02T14:30:00+08:00",
  "total_records": 142,
  "offset": 0,
  "count": 1,
  "records": [
    {
      "uid": "trans:nl-hana-1.04.02-1312-0123",
      "doc_id": "nl-hana-1.04.02-1312-0123",
      "type": "transcription",
      "title": "Nationaal Archief — 1.04.02 — 1312",
      "archive_name": "Nationaal Archief",
      "date_raw": "1675-08-14",
      "year": 1675,
      "year_display": "1675",
      "sort_date": "1675-08-14",
      "century_num": 17,
      "century_label": "Abad ke-17 (1601–1700)",
      "kingdoms": [
        "Bima",
        "Sanggar"
      ],
      "figures": [
        "Rijksbestierder"
      ],
      "full_text": "Den 14 Augustus a:o 1675 is den Coning van Biema...",
      "translated_text": "Pada tanggal 14 Agustus tahun 1675, Raja Bima...",
      "translated_by": "ai",
      "translated_model": "openai/gpt-oss-120b",
      "matched_keywords": [
        "bima"
      ],
      "fetched_at": "2026-12-01T10:15:22+08:00"
    }
  ]
}
```

---

## 📋 Deskripsi Field Data

### Objek Root
| Field | Tipe | Keterangan |
| :--- | :--- | :--- |
| `ok` | `boolean` | Status keberhasilan permintaan (`true` jika berhasil, `false` jika gagal). |
| `source` | `string` | Nama sumber portal arsip. |
| `updated_at` | `string` | Waktu pembaruan terakhir database dalam format ISO 8601. |
| `total_records` | `integer` | Jumlah total naskah yang cocok dengan filter (sebelum dipotong `offset`/`limit`). |
| `offset` | `integer` | Indeks awal data yang dikembalikan. |
| `count` | `integer` | Jumlah item yang dikembalikan di dalam array `records` pada respons ini. |
| `records` | `array` | Daftar objek naskah arsip yang diurutkan secara kronologis. |

### Objek di dalam `records[]`
| Field | Tipe | Keterangan |
| :--- | :--- | :--- |
| `uid` | `string` | ID unik internal naskah (format `trans:{doc_id}`). |
| `doc_id` | `string` | Kode identifikasi dokumen sumber arsip. |
| `type` | `string` | Jenis rekaman (`transcription`). |
| `title` | `string` | Judul atau sitasi inventaris naskah. |
| `archive_name` | `string` | Nama lembaga arsip penyimpan naskah (misal: `Nationaal Archief`). |
| `date_raw` | `string` | Tanggal mentah dari metadata sumber (bisa kosong jika tidak tercatat). |
| `year` | `integer` | Tahun naskah dalam angka (`9999` menandakan tahun tidak diketahui). |
| `year_display` | `string` | Tampilan tahun yang ramah pembaca (misal `"1675"`, `"1701–1705"`, atau `"Tahun Tidak Diketahui"`). |
| `sort_date` | `string` | Tanggal terstandar (`YYYY-MM-DD`) untuk pengurutan kronologis. |
| `century_num` | `integer` | Nomor abad (misal `17` untuk abad ke-17, atau `999` jika tidak diketahui). |
| `century_label` | `string` | Label abad lengkap (misal `"Abad ke-17 (1601–1700)"`). |
| `kingdoms` | `string[]` | Daftar kerajaan yang terdeteksi di dalam naskah. |
| `figures` | `string[]` | Daftar nama raja, tokoh, atau gelar adat yang terdeteksi di dalam naskah. |
| `full_text` | `string` | Teks transkripsi penuh berbahasa Belanda kuno/VOC. |
| `translated_text` | `string` | Hasil terjemahan Bahasa Indonesia (bernilai `""` jika naskah belum diterjemahkan). |
| `translated_by` | `string` | Mesin penerjemah yang digunakan (`"ai"`, `"google"`, atau `""` jika belum diterjemahkan). |
| `translated_model` | `string` | *(Opsional)* Nama model AI yang digunakan apabila `translated_by` bernilai `"ai"`. |
| `matched_keywords` | `string[]` | Kata kunci pencarian saat naskah pertama kali ditarik ke database. |
| `fetched_at` | `string` | Waktu penarikan data ke portal dalam format ISO 8601. |

---

## 💻 Contoh Integrasi Kode

### 1. cURL (Terminal)

```bash
# Mengambil 5 naskah terkait Kerajaan Sumbawa
curl -s "https://cakicula.my.id/portaldata/index.php?api=json&kingdom=sumbawa&limit=5"

# Dengan API Key (jika diaktifkan Admin)
curl -s -H "X-API-Key: TOKEN_ANDA" \
  "https://cakicula.my.id/portaldata/index.php?api=json&kingdom=bima&year_from=1650&year_to=1750&limit=10"
```

### 2. JavaScript / Fetch API

Dapat dijalankan langsung di browser (React, Vue, Next.js, Svelte, HTML/JS) maupun Node.js 18+:

```javascript
async function fetchArsipNusantara({ kingdom = 'bima', query = '', limit = 10, offset = 0 } = {}) {
  const params = new URLSearchParams({
    api: 'json',
    kingdom,
    limit: String(limit),
    offset: String(offset),
  });

  if (query) params.set('q', query);

  const response = await fetch(`https://cakicula.my.id/portaldata/index.php?${params.toString()}`, {
    method: 'GET',
    headers: {
      'Accept': 'application/json',
      // Aktifkan baris di bawah jika endpoint menggunakan API Key:
      // 'X-API-Key': 'TOKEN_ANDA',
    },
  });

  const data = await response.json();

  if (!response.ok || !data.ok) {
    throw new Error(data.error || `HTTP Error ${response.status}`);
  }

  console.log(`Total naskah ditemukan: ${data.total_records}`);
  data.records.forEach((item) => {
    console.log(`[${item.year_display}] ${item.title}`);
    console.log('Kerajaan:', item.kingdoms.join(', '));
    console.log('Terjemahan ID:', item.translated_text || '(Belum diterjemahkan)');
  });

  return data;
}

fetchArsipNusantara({ kingdom: 'bima', limit: 5 });
```

### 3. Python (`requests`)

```python
import requests

BASE_URL = "https://cakicula.my.id/portaldata/index.php"

params = {
    "api": "json",
    "kingdom": "bima",
    "year_from": 1600,
    "year_to": 1800,
    "limit": 20,
    "offset": 0,
}

headers = {
    "Accept": "application/json",
    # "X-API-Key": "TOKEN_ANDA",  # Opsional jika diproteksi token
}

response = requests.get(BASE_URL, params=params, headers=headers, timeout=20)
data = response.json()

if response.ok and data.get("ok"):
    print(f"Total naskah: {data['total_records']}")
    for rec in data["records"]:
        print(f"[{rec['year_display']}] {rec['title']}")
else:
    print("Error:", data.get("error", "Permintaan gagal"))
```

### 4. PHP (`cURL`)

```php
<?php

$query = http_build_query([
    'api'       => 'json',
    'kingdom'   => 'dompu',
    'year_from' => 1650,
    'limit'     => 10,
]);

$url = 'https://cakicula.my.id/portaldata/index.php?' . $query;

$ch = curl_init($url);
curl_setopt_array($ch, [
    CURLOPT_RETURNTRANSFER => true,
    CURLOPT_TIMEOUT        => 20,
    CURLOPT_HTTPHEADER     => [
        'Accept: application/json',
        // 'X-API-Key: TOKEN_ANDA', // Opsional jika diproteksi token
    ],
]);

$rawResponse = curl_exec($ch);
$httpCode    = curl_getinfo($ch, CURLINFO_HTTP_CODE);
curl_close($ch);

$data = json_decode((string)$rawResponse, true);

if ($httpCode === 200 && !empty($data['ok'])) {
    foreach ($data['records'] as $rec) {
        echo "[{$rec['year_display']}] {$rec['title']}" . PHP_EOL;
    }
} else {
    echo 'Gagal mengambil data: ' . ($data['error'] ?? "HTTP {$httpCode}") . PHP_EOL;
}
```

---

## ⚠️ Kode Status HTTP & Penanganan Error

Apabila terjadi kesalahan, API akan mengembalikan objek JSON dengan `"ok": false` dan pesan penjelasan pada field `"error"`:

```json
{
  "ok": false,
  "error": "API Key tidak valid atau belum disertakan."
}
```

| Kode HTTP | Arti | Penyebab Umum |
| :--- | :--- | :--- |
| `200 OK` | Berhasil | Permintaan valid dan data JSON dikembalikan. |
| `204 No Content` | Berhasil (Preflight) | Respons untuk permintaan CORS `OPTIONS`. |
| `401 Unauthorized` | Tidak Terautentikasi | Admin mengaktifkan API Key, tetapi token kosong atau salah. |
| `403 Forbidden` | Akses Ditolak | Endpoint API JSON sedang dinonaktifkan melalui Panel Admin. |

---

## 💡 Praktik Terbaik (Best Practices)

- **Gunakan Paginasi (`limit` & `offset`):** Untuk pengambilan data dalam jumlah besar atau integrasi aplikasi frontend, gunakan parameter seperti `&limit=50&offset=0` agar ukuran respons tetap ringan dan cepat dimuat.
- **Penanganan Tahun Tidak Diketahui:** Naskah yang belum teridentifikasi tahunnya memiliki nilai `"year": 9999` dan `"century_num": 999`. Gunakan nilai `year_display` saat menampilkan tahun ke pengguna akhir.
- **Ketersediaan Terjemahan:** Tidak semua naskah memiliki terjemahan otomatis. Selalu periksa apakah `translated_text` tidak kosong (`""`) sebelum menampilkannya sebagai teks terjemahan utama.