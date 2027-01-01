# Dokumentasi Modul `stream.js`

*[English](en/stream)*

`stream.js` (sejak 0.0.44) membaca jawaban server sedikit demi sedikit sambil datang: jawaban model AI yang muncul kata demi kata, log, atau kemajuan pekerjaan panjang. Tanpa dependensi.

Tiga format dikenali dari `Content-Type`: Server-Sent Events (`text/event-stream`), JSON per baris (`application/x-ndjson`), dan teks biasa.

Kenapa bukan `EventSource` bawaan browser? `EventSource` hanya bisa GET tanpa header, jadi tidak bisa mengirim percakapan (POST) atau `Authorization`. Untuk langganan GET sederhana, `EventSource` tetap pilihan yang tepat karena menyambung ulang sendiri; `stream.js` tidak menyambung ulang.

> **Jangan menaruh kunci API penyedia AI di browser.** Siapa pun bisa membacanya dari kode halaman. Buat endpoint di server Anda yang menyimpan kuncinya, memeriksa login, dan meneruskan alirannya.

## Menampilkan Jawaban AI

```html
<form id="tanya">
  <label for="pertanyaan">Pertanyaan</label>
  <textarea id="pertanyaan" name="pertanyaan" required></textarea>
  <button type="submit">Kirim</button>
  <button type="button" id="berhenti" class="secondary">Berhenti</button>
</form>
<div id="jawaban" aria-live="polite"></div>
```

```javascript
import { handleForm } from "https://cdn.jsdelivr.net/gh/crootjs/lib@0.0.44/min/form.js";
import { onClick } from "https://cdn.jsdelivr.net/gh/crootjs/lib@0.0.44/min/element.js";
import { markdownToHTML } from "https://cdn.jsdelivr.net/gh/crootjs/lib@0.0.44/min/markdown.js";
import { streamText } from "https://cdn.jsdelivr.net/gh/crootjs/lib@0.0.44/min/stream.js";
import { toastError } from "https://cdn.jsdelivr.net/gh/crootjs/lib@0.0.44/min/toast.js";

let controller = new AbortController();

handleForm("tanya", async ({ pertanyaan }) => {
    controller.abort();   // jawaban sebelumnya, kalau masih berjalan
    controller = new AbortController();
    const { status, error } = await streamText("jawaban", "https://api.example.com/tanya", { pertanyaan }, {
        render: markdownToHTML,
        signal: controller.signal
    });
    if (error === "abort") return;
    if (status !== 200 || error) toastError("Jawaban tidak lengkap. Coba lagi.");
});

onClick("berhenti", () => controller.abort());
```

`aria-live="polite"` di HTML membuat pembaca layar membacakan jawabannya sekali saat selesai, bukan per kata (`streamText` memasang `aria-busy` selama mengalir).

## `streamText(id, target_url, datajson, options)`

Mengirim `datajson` (POST; `null` = GET) dan menulis jawabannya ke elemen `id`. Mengembalikan Promise `{ status, data, headers, error, text }` yang tidak pernah *reject*; `text` berisi semua teks yang sudah diterima, juga kalau berhenti di tengah jalan.

| Opsi | Keterangan |
|---|---|
| `render` | Fungsi teks → HTML, mis. `markdownToHTML`. Tanpa `render`, jawaban ditulis sebagai teks biasa. Hasilnya dipasang sebagai HTML dan jawaban model tidak bisa dipercaya, jadi pakai hanya perender yang aman |
| `pick` | Fungsi `(json, item) => teks` untuk format selain yang dikenal `pickText` |
| `onText` | Dipanggil dengan `(teksLengkap, potongan)` setiap ada teks baru, mis. untuk menggulir |
| `method`, `headers`, `timeout`, `signal` | Sama dengan `readStream` |

Format yang dikenali tanpa `pick`: OpenAI (Chat Completions dan Responses) beserta yang kompatibel dengannya, Anthropic, Gemini, dan Ollama. Kejadian yang bukan JSON ditulis apa adanya.

## `readStream(target_url, datajson, onEvent, options)`

Lapisan di bawah `streamText`, untuk data yang bukan teks jawaban. `onEvent({ event, data, id, json })` dipanggil untuk setiap kejadian: `data` teks aslinya, `json` hasil `JSON.parse` atau `null`.

```javascript
import { readStream } from "https://cdn.jsdelivr.net/gh/crootjs/lib@0.0.44/min/stream.js";

const bar = document.getElementById("kemajuan");   // <progress max="100">
const { status, error } = await readStream("https://api.example.com/impor", { berkas: "nilai.csv" }, ({ event, json }) => {
    if (event === "kemajuan") bar.value = json.persen;
});
```

| Opsi | Bawaan | Keterangan |
|---|---|---|
| `method` | `POST`, atau `GET` tanpa `datajson` | |
| `headers` | – | Header tambahan, mis. `{ Authorization: "Bearer " + token }` |
| `timeout` | `60000` | Milidetik **tanpa data sama sekali** sebelum dibatalkan; dihitung ulang setiap ada data |
| `signal` | – | `AbortSignal` untuk menghentikan |

### Hasil dan kegagalan

Aliran bisa putus setelah server menjawab 200, jadi periksa keduanya: **berhasil utuh = `status` 2xx dan `error` `null`**.

| `error` | Arti |
|---|---|
| `null` | Aliran selesai. Kalau `status` bukan 2xx, `data` berisi badan galat dari server |
| `"network"`, `"offline"` | Koneksi gagal; `status` 0 kalau server belum menjawab, selain itu status aslinya |
| `"timeout"` | Tidak ada data selama `timeout` |
| `"abort"` | Dihentikan lewat `signal` |
| `"callback"` | `onEvent`, `render`, atau `pick` Anda melempar error (dicatat di console) |
| `"stream"` | Hanya `streamText`: server mengirim kejadian galat di tengah aliran (mis. model kelebihan beban); `data` berisi kejadiannya |
| `"element"` | Hanya `streamText`: elemen `id` tidak ada; request tidak dikirim |

## `pickText(json)` dan `createEventParser(onEvent)`

`pickText` mengambil potongan teks jawaban dari satu kejadian JSON (`""` kalau kejadian itu tidak membawa teks jawaban, termasuk penalaran model). `createEventParser` adalah pengurai Server-Sent Events sesuai standar WHATWG; `push(teks)` menerima potongan yang terputus di mana saja. Keduanya diekspor untuk dipakai sendiri.

## Server

Server menjawab dengan `Content-Type: text/event-stream` dan mengirim (*flush*) setiap kejadian:

```
data: {"choices":[{"delta":{"content":"Halo"}}]}

data: [DONE]

```

Proxy seperti nginx menahan jawaban sampai penuh; matikan dengan header `X-Accel-Buffering: no`. Kalau API ada di domain lain, aktifkan CORS untuk header yang Anda kirim.

Contoh: [croot.js.org/examples/api/stream/](https://croot.js.org/examples/api/stream/).
