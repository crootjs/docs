# Dokumentasi Modul `passkey.js`

*[English](en/passkey)*

`passkey.js` (sejak 0.0.44) mengurus sisi browser untuk masuk dengan **passkey** (WebAuthn): sidik jari, wajah, atau PIN perangkat, tanpa kata sandi dan tanpa OTP. Passkey terikat ke domain, jadi tidak bisa dipancing lewat situs tiruan. Modul ini mengimpor `api.js`.

> **Tanda tangannya wajib diperiksa di server.** Modul ini hanya mengantar data antara browser dan server Anda. Pakai library server yang sudah teruji, misalnya [go-webauthn](https://github.com/go-webauthn/webauthn) (Go), [SimpleWebAuthn](https://simplewebauthn.dev/) (Node.js), atau [py_webauthn](https://github.com/duo-labs/py_webauthn) (Python). Alurnya diuji dengan py_webauthn.

Syarat: halaman lewat https (atau `localhost`), dan `rpId` di server sama dengan domain halaman atau induknya.

## Mendaftarkan Passkey

Untuk pengguna yang sudah masuk dengan cara lain, dari klik tombol:

```javascript
import { registerPasskey, passkeySupport } from "https://cdn.jsdelivr.net/gh/crootjs/lib@0.0.44/min/passkey.js";
import { onClick } from "https://cdn.jsdelivr.net/gh/crootjs/lib@0.0.44/min/element.js";
import { toastError, toastSuccess } from "https://cdn.jsdelivr.net/gh/crootjs/lib@0.0.44/min/toast.js";

const { platform } = await passkeySupport();
document.getElementById("daftar-passkey").hidden = !platform;

onClick("daftar-passkey", async () => {
    const { status, step, error } = await registerPasskey("/passkey/daftar/mulai", "/passkey/daftar/selesai");
    if (step === "verify" && status === 200) toastSuccess("Passkey tersimpan.");
    else if (error === "exists") toastError("Perangkat ini sudah terdaftar.");
    else if (error !== "cancelled") toastError("Passkey gagal disimpan. Coba lagi.");
});
```

## Masuk

```javascript
import { loginPasskey } from "https://cdn.jsdelivr.net/gh/crootjs/lib@0.0.44/min/passkey.js";
import { onClick } from "https://cdn.jsdelivr.net/gh/crootjs/lib@0.0.44/min/element.js";
import { redirect } from "https://cdn.jsdelivr.net/gh/crootjs/lib@0.0.44/min/url.js";

function selesai({ status, step }) {
    if (step === "verify" && status === 200) redirect("/dashboard/");
}

onClick("masuk-passkey", () => loginPasskey("/passkey/masuk/mulai", "/passkey/masuk/selesai", selesai));
```

### Di saran isian otomatis

Passkey juga bisa ditawarkan langsung di kolom nama pengguna, tanpa tombol. Panggil sekali saat halaman dibuka:

```html
<input id="username" name="username" autocomplete="username webauthn">
```

```javascript
const { autofill } = await passkeySupport();
if (autofill) loginPasskey("/passkey/masuk/mulai", "/passkey/masuk/selesai", selesai, { autofill: true });
```

Permintaan ini menunggu selama halaman terbuka. Begitu pengguna menekan tombol masuk, permintaan lama dibatalkan sendiri (hasilnya `error: "abort"`). Beri masa berlaku *challenge* yang cukup panjang di server untuk alur ini.

## Alur dan Endpoint Server

`registerPasskey(optionsUrl, verifyUrl, responseFunction, options)` dan `loginPasskey` dengan argumen yang sama menjalankan tiga langkah:

1. `POST optionsUrl` dengan isi `options.data` (bawaan `{}`). Server menjawab `PublicKeyCredentialCreationOptionsJSON` (daftar) atau `PublicKeyCredentialRequestOptionsJSON` (masuk), langsung atau di dalam `{ "publicKey": ... }` seperti go-webauthn.
2. Browser meminta sidik jari, wajah, atau PIN.
3. `POST verifyUrl` dengan `RegistrationResponseJSON` atau `AuthenticationResponseJSON`. Server memeriksa tanda tangan lalu, untuk masuk, membuat sesi.

Semua nilai biner berupa base64url tanpa `=`, sesuai standar WebAuthn Level 3 yang dipakai ketiga library di atas.

| Opsi | Keterangan |
|---|---|
| `data` | Isi request pertama, mis. `{ username }` |
| `headers` | Header untuk kedua request, mis. token |
| `verifyHeaders` | Fungsi `(dataOpsi, headersOpsi) => object` header tambahan untuk request kedua |
| `timeout` | Milidetik per request ke server (bukan lama pengguna menjawab). Bawaan 15000 |
| `signal` | `AbortSignal` untuk membatalkan |
| `autofill` | Hanya `loginPasskey`, lihat di atas |

Server harus tahu *challenge* mana yang dijawab. Kalau API satu domain dengan halaman, cookie sesi sudah cukup. Kalau API di domain lain, cookie tidak ikut terkirim; kirim pengenal sesi di jawaban pertama dan kembalikan lewat `verifyHeaders`:

```javascript
loginPasskey(mulai, akhir, selesai, { verifyHeaders: data => ({ "X-Session": data.session }) });
```

## Hasil

Keduanya memanggil `responseFunction` (boleh `null`) dan mengembalikan Promise berisi hasil yang sama, yang tidak pernah *reject*: `{ status, data, headers, error, step }`. **Berhasil = `step` `"verify"` dan `status` 2xx.**

`step` adalah langkah terakhir yang dicapai: `"options"`, `"browser"`, atau `"verify"`. Di `"options"` dan `"verify"`, sisanya sama dengan hasil [api.js](api/). Di `"browser"`, `status` 0 dan `error`:

| `error` | Arti |
|---|---|
| `"cancelled"` | Ditutup pengguna atau kehabisan waktu (browser tidak membedakan). Tidak perlu pesan galat |
| `"exists"` | Perangkat ini sudah punya passkey untuk akun itu |
| `"unsupported"` | Browser, alamat (bukan https), atau algoritma yang diminta server tidak didukung |
| `"domain"` | `rpId` dari server tidak cocok dengan domain halaman |
| `"abort"` | Dibatalkan lewat `signal` atau permintaan passkey lain |
| `"failed"` | Kegagalan lain; rinciannya di console |

## `passkeySupport()`

Mengembalikan Promise `{ supported, platform, autofill }`:

- `supported`: passkey bisa dipakai sama sekali.
- `platform`: perangkat ini sendiri bisa menyimpan passkey (sidik jari, wajah, PIN). Pakai ini untuk menampilkan ajakan mendaftar.
- `autofill`: passkey bisa ditawarkan di saran isian otomatis.

Selalu sediakan cara masuk lain untuk perangkat yang belum mendukung atau hilang.

## Catatan

- Ekstensi WebAuthn dengan masukan biner (`prf`, `largeBlob`) belum diubah dari base64url; keluaran binernya sudah.
- Contoh halaman: [croot.js.org/examples/element/passkey/](https://croot.js.org/examples/element/passkey/).
