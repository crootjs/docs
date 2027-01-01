# Dokumentasi Modul `combobox.js`

*[English](en/combobox)*

`combobox.js` (sejak 0.0.44) mengubah `<select>` biasa menjadi pilihan yang bisa dicari dengan mengetik: daftar kota, program studi, atau pegawai yang terlalu panjang untuk digulir. Pengganti Select2 dan Choices, tanpa jQuery dan tanpa dependensi.

`<select>` aslinya tetap ada di form dan tetap memegang nilainya. Jadi submit, `serializeForm`, `form.js`, dan `onChange` berjalan seperti biasa, dan tanpa JavaScript halamannya masih memakai `<select>` itu.

Untuk daftar pendek (sampai sekitar sepuluh pilihan), `<select>` biasa lebih cepat dipakai, terutama di ponsel.

## Contoh

```html
<label for="kota">Kota</label>
<select id="kota" name="kota" required>
  <option value="">Pilih kota</option>
  <option value="3273">Kota Bandung</option>
  <option value="3205">Kabupaten Garut</option>
</select>
<script type="module" src="index.js"></script>
```

```javascript
// index.js
import { initCombobox } from "https://cdn.jsdelivr.net/gh/crootjs/lib@0.0.44/min/combobox.js";

initCombobox("kota");
```

Pencarian mengabaikan huruf besar/kecil dan aksen, dan mencocokkan semua kata dalam urutan bebas: "band kab" menemukan "Kabupaten Bandung".

## `initCombobox(id, options)`

`id` adalah ID `<select>`. Mengembalikan `{ input, open(), close(), refresh(), remove() }`, atau `null` (dengan peringatan di console) kalau `<select>`-nya tidak ada.

| Opsi | Bawaan | Keterangan |
|---|---|---|
| `source` | – | Fungsi async untuk pilihan dari server, lihat di bawah |
| `minLength` | `1` | Jumlah huruf sebelum `source` dipanggil; `0` = langsung saat dibuka |
| `delay` | `250` | Milidetik menunggu ketikan berhenti sebelum mencari |
| `limit` | `100` | Jumlah pilihan yang digambar sekaligus; sisanya dicapai dengan mengetik |
| `placeholder` | teks `<option value="">` | Placeholder kotak |
| `texts` | – | Pengganti teks bawaan, lihat di bawah |

Yang diambil dari HTML:

- `<option value="">` berarti "belum memilih": tidak ikut di daftar, teksnya menjadi placeholder. Kalau `<select>` tidak `required`, ada tombol × untuk mengosongkan.
- `multiple` menjadi pilihan ganda (di bawah).
- `<optgroup>`, `<option disabled>`, `disabled`, `required`, dan `<label for>` ikut berlaku.

Yang dikembalikan:

- `refresh()`: panggil setelah mengubah `select.value` lewat kode (browser tidak memberi tahu perubahan seperti itu). `<option>` yang ditambah atau dihapus, `disabled`, dan `form.reset()` terbaca sendiri.
- `open()`, `close()`: membuka (sekaligus memfokus) dan menutup daftar.
- `remove()`: mengembalikan `<select>` seperti semula.
- `input`: elemen kotak ketiknya.

Setiap pilihan pengguna memicu event `input` dan `change` di `<select>`:

```javascript
import { onChange } from "https://cdn.jsdelivr.net/gh/crootjs/lib@0.0.44/min/element.js";

onChange("kota", select => console.log(select.value));
```

## Pilihan Ganda

```html
<label for="minat">Minat</label>
<select id="minat" name="minat" multiple>
  <option>Matematika</option>
  <option>Statistika</option>
</select>
```

Yang terpilih tampil di atas kotak, masing-masing dengan tombol hapus. Daftar tetap terbuka supaya bisa memilih beberapa sekaligus; Backspace di kotak kosong menghapus yang terakhir.

## Pilihan dari Server

`source(query, { signal })` mengembalikan array `{ value, label, group, disabled }` (dua yang terakhir opsional), atau `null` kalau gagal. `signal` dibatalkan begitu pengguna mengetik lagi; teruskan ke `getJSON` supaya request lama tidak membebani server. Jawaban lama yang datang terlambat selalu dibuang.

```javascript
import { getJSON } from "https://cdn.jsdelivr.net/gh/crootjs/lib@0.0.44/min/api.js";
import { initCombobox } from "https://cdn.jsdelivr.net/gh/crootjs/lib@0.0.44/min/combobox.js";

initCombobox("pegawai", {
    minLength: 2,
    source: async (query, { signal }) => {
        const { status, data } = await getJSON(`https://api.example.com/pegawai?cari=${encodeURIComponent(query)}`, null, { signal });
        return status === 200 ? data.map(orang => ({ value: orang.nip, label: orang.nama })) : null;
    }
});
```

Yang dipilih ditambahkan sebagai `<option>` ke `<select>`, jadi ikut terkirim bersama form. Untuk nilai awal (mis. halaman ubah data), tulis `<option value="..." selected>` di HTML.

## Keyboard dan Pembaca Layar

Mengikuti pola combobox ARIA 1.2.

| Tombol | Fungsi |
|---|---|
| ↓ / ↑ | Membuka daftar, lalu pindah pilihan (berputar, melewati yang `disabled`) |
| Alt+↓ / Alt+↑ | Membuka / menutup tanpa pindah |
| PageDown / PageUp | Pindah sepuluh pilihan |
| Enter | Memilih. Selama daftar terbuka tidak mengirim form |
| Esc | Menutup daftar saja, bukan `<dialog>` di sekelilingnya |
| Tab | Pindah ke field berikutnya; ketikan yang belum dipilih dibuang |

Jumlah hasil diumumkan setelah pengguna berhenti mengetik. Nama kotak diambil dari `<label>` milik `<select>`.

## Bersama `form.js`

Tidak perlu pengaturan tambahan: pesan galat tampil di bawah kotak, fokus pindah ke kotak, dan pesannya hilang setelah memilih.

## Teks dan Tampilan

`texts` mengganti sebagian atau semua teks bawaan:

```javascript
initCombobox("kota", {
    texts: {
        placeholder: "Type to search",
        empty: "No matches.",
        loading: "Searching…",
        error: "Could not load options.",
        minLength: n => `Type at least ${n} letters.`,
        more: (shown, total) => `Showing ${shown} of ${total}. Type to narrow down.`,
        count: n => `${n} options.`,
        clear: "Clear selection",
        remove: label => `Remove ${label}`,
        selected: "Selected"
    }
});
```

Warna mengikuti variabel croot.css. Kelas yang bisa ditimpa: `.crootjs-combobox`, `.crootjs-combobox-list`, `.crootjs-combobox-option`, `.crootjs-combobox-active`, `.crootjs-combobox-chips`. Untuk situs dengan CSP ketat, muat `min/combobox.css` seperti di [Content-Security-Policy](./#situs-dengan-content-security-policy-ketat).

Daftar digambar di lapisan teratas (`popover`), jadi tidak terpotong wadah ber-`overflow` atau `<dialog>`, dan pindah ke atas kotak kalau ruang di bawahnya sempit.

## Catatan

- Menambah pilihan baru yang tidak ada di daftar (*tagging*) belum didukung.
- Contoh: [croot.js.org/examples/element/combobox/](https://croot.js.org/examples/element/combobox/).
