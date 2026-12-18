# 🎬 Script Video Demo — Pembicara 3

**Cakupan:**
- **Kode:** `elgamal.py` + Tab 2 & Tab 4 (`gui.py`)
- **Live Demo:** Tab 2 (ElGamal): Preset `HALO` + Teks Acak + Save Log + `--cli`

---

## ⚡ Ringkasan Cepat Daftar `Ctrl + F` (Urutan Buka)

| Urutan | File | Ketik di `Ctrl + F` | Fokus Penjelasan |
| :---: | :--- | :--- | :--- |
| 1 | `elgamal.py` | `PRESET_VIDEO` | Parameter preset soal (`HALO`) |
| 2 | `elgamal.py` | `def validate_keys` | Validasi $p$ prima, $g$ akar primitif, $1 < x < p-1$ & hitung $y$ |
| 3 | `elgamal.py` | `def text_to_blocks_2char` | Encoding A=00..Z=25, padding `'X'`, & validasi $m_i < p$ |
| 4 | `elgamal.py` | `def pick_random_k` | Validasi $\gcd(k, p-1)=1$ |
| 5 | `elgamal.py` | `def encrypt(` | Validasi $1 < k < p-1$ & rumus enkripsi $(a_i, b_i)$ |
| 6 | `elgamal.py` | `def decrypt(` | Validasi $x$ & dekripsi ganda (Fermat vs Extended Euclidean) |
| 7 | `gui.py` | `def _init_elgamal_tab` | Layout 3 kolom Tab 2 |
| 8 | `gui.py` | `def _on_eg_keygen` | Validasi input GUI di Keygen, Enkripsi, & Dekripsi |
| 9 | `gui.py` | `def _init_about_tab` | Tab 4 Identitas & Ringkasan Teori |
| 10 | `gui.py` | `def _build_log_panel` | Fitur Salin & Save Log `.txt` |

---

## 🎙️ Pembukaan (Transisi dari Pembicara 2)
> **📂 Buka file:** `elgamal.py`

**🗣️ BACA:**
> "Baik, terima kasih. Melanjutkan dari Diffie-Hellman tadi, saya [Nama Kamu] akan menjelaskan implementasi **Kriptografi Asimetris ElGamal** beserta mekanisme validasinya di `elgamal.py`, integrasi **Tab 2 dan Tab 4** di `gui.py`, lalu langsung kita lanjut ke **live demo** GUI dan mode **CLI**."

---

## 🔍 BAGIAN 1: Bedah Kode & Validasi di `elgamal.py`

### 1. Preset & Validasi Key Generation
> **📂 File:** `elgamal.py`  
> **🔎 `Ctrl + F`:** `PRESET_VIDEO` → lalu **🔎 `Ctrl + F`:** `def validate_keys`

**🗣️ BACA:**
> "Di kelas `ElGamalCryptosystem`, kita menyimpan `PRESET_VIDEO` dengan $p = 2273$, $g = 3$, $x = 243$, plainteks `'HALO'`, dan $k = 1463$.
>
> Sebelum kunci publik dihitung, fungsi `validate_keys()` melakukan tiga validasi ketat:
> 1. `is_prime(self.p)` — memastikan $p$ benar-benar bilangan prima,
> 2. `is_primitive_root(self.g, self.p)` — memastikan $g$ adalah akar primitif modulo $p$,
> 3. `1 < self.x < self.p - 1` — memastikan kunci privat $x$ berada di rentang yang sah.
>
> Tepat di bawahnya pada `compute_public_key()`, jika ketiga validasi lolos, sistem menghitung kunci publik Alice dengan rumus $y = g^x \bmod p$ menggunakan `mod_pow` buatan kita sendiri."

---

### 2. Encoding Blok & Validasi Kritis $m_i < p$
> **📂 File:** `elgamal.py`  
> **🔎 `Ctrl + F`:** `def text_to_blocks_2char`

**🗣️ BACA:**
> "Selanjutnya adalah pemetaan pesan menjadi blok angka di `text_to_blocks_2char()`.
>
> Di sini ada beberapa validasi otomatis:
> - Pertama, hanya huruf alfabet A sampai Z yang diambil. Jika kosong (`if not clean:`), sistem langsung melempar `ValueError`.
> - Kedua, jika panjang teks ganjil, sistem otomatis menambahkan padding huruf `'X'` agar bisa dibagi rata 2 karakter per blok.
> - Tiap huruf dipetakan 2 digit, dari A = 00 sampai Z = 25, lalu digabung menjadi integer 4 digit — misalnya `'HA'` jadi `700` dan `'LO'` jadi `1114`.
> - Yang paling penting adalah validasi di baris **`if val >= p:`** — karena operasi ElGamal bekerja pada modulo $p$, nilai setiap blok $m_i$ wajib lebih kecil dari $p$. Jika $m_i \ge p$, program langsung menolak supaya pesan tidak rusak saat didekripsi.
>
> Di bawahnya, `blocks_to_text_2char()` berfungsi membalik integer 4 digit tadi kembali menjadi huruf aslinya."

---

### 3. Pemilihan $k$ Acak & Enkripsi Bob
> **📂 File:** `elgamal.py`  
> **🔎 `Ctrl + F`:** `def pick_random_k` → lalu **🔎 `Ctrl + F`:** `def encrypt(`

**🗣️ BACA:**
> "Masuk ke tahap enkripsi oleh Bob. Jika user mengosongkan nilai $k$, `pick_random_k()` akan memilih bilangan acak $k$ di rentang $2$ sampai $p-2$ dengan validasi **`gcd(k, phi) == 1`** agar $k$ koprima dengan $p-1$.
>
> Lalu di fungsi `encrypt()`, sistem juga memvalidasi rentang $k$ pada **`if not (1 < k_i < self.p - 1):`**. Setelah lolos, tiap blok $m_i$ dienkripsi menjadi pasangan ciphertext $(a_i, b_i)$ sesuai rumus:
> - `a_i = mod_pow(self.g, k_i, self.p)` yaitu $a_i = g^{k_i} \bmod p$, dan
> - `b_i = (y_pow_k * m_i) % self.p` yaitu $b_i = (y^{k_i} \cdot m_i) \bmod p$."

---

### 4. Dekripsi Alice & Verifikasi Ganda
> **📂 File:** `elgamal.py`  
> **🔎 `Ctrl + F`:** `def decrypt(`

**🗣️ BACA:**
> "Terakhir di `elgamal.py`, ada fungsi `decrypt()` oleh Alice.
>
> Pertama sistem memvalidasi kunci privat $x$ pada **`if self.x is None or not (1 < self.x < self.p - 1):`**.
> Lalu untuk tiap pasangan $(a_i, b_i)$, dekripsi $m_i = b_i \cdot (a_i^x)^{-1} \bmod p$ kami hitung dengan **dua metode sekaligus** sebagai validasi internal:
> - **Cara 1** memakai **Teorema Kecil Fermat**: menghitung `a_i^(p - 1 - x) mod p` lalu dikali `b_i mod p`.
> - **Cara 2** memakai **Extended Euclidean Algorithm**: lewat `mod_inverse(ax, self.p)`.
>
> Hasil keduanya dicocokkan di `check_match: (m_fermat == m_euclid)` untuk memastikan akurasi matematis 100%, lalu direkonstruksi kembali menjadi teks asli."

---

## 🖥️ BAGIAN 2: Bedah Kode & Validasi Tab 2 & Tab 4 di `gui.py`

### 5. Layout Tab 2 & Validasi Input GUI
> **📂 File:** `gui.py`  
> **🔎 `Ctrl + F`:** `def _init_elgamal_tab` → lalu **🔎 `Ctrl + F`:** `def _on_eg_keygen`

**🗣️ BACA:**
> "Sekarang kita lihat integrasinya di `gui.py`. Pada `_init_elgamal_tab()`, Tab 2 dibagi menjadi 3 kolom sejajar: **A. Keygen Alice**, **B. Enkripsi Bob**, dan **C. Dekripsi Alice**, dengan panel log di bagian bawah.
>
> Lalu di bagian handler-nya — mulai dari `_on_eg_keygen()`, `_on_eg_encrypt()`, sampai `_on_eg_decrypt()` — kita sudah melengkapi validasi di sisi UI:
> - Di `_on_eg_keygen()`, input `p`, `g`, `x` divalidasi harus berupa bilangan bulat lewat `try-except ValueError` dan divalidasi lagi lewat `eg.validate_keys()`.
> - Di `_on_eg_encrypt()`, jika plainteks kosong akan muncul peringatan, dan hasil enkripsi otomatis disalin ke kolom input dekripsi.
> - Di `_on_eg_decrypt()`, parser memeriksa bahwa jumlah angka ciphertext harus genap (`if len(nums) % 2 != 0:`) karena harus berpasangan $(a_i, b_i)$, lalu membandingkan teks hasil dekripsi dengan teks asli."

---

### 6. Tab 4 & Fitur Save Log
> **📂 File:** `gui.py`  
> **🔎 `Ctrl + F`:** `def _init_about_tab` → lalu **🔎 `Ctrl + F`:** `def _build_log_panel`

**🗣️ BACA:**
> "Untuk Tab 4 di `_init_about_tab()`, kita menampilkan identitas anggota kelompok dan ringkasan teori kriptografi dalam canvas scrollable.
>
> Sedangkan di `_build_log_panel()`, ini adalah komponen panel log reusable yang punya fungsi `copy_log()` untuk salin ke clipboard dan `save_log()` menggunakan `filedialog.asksaveasfilename()` agar catatan perhitungan bisa disimpan ke file `.txt`."

---

## 🚀 BAGIAN 3: Live Demo GUI (Tab 2 + Tab 4)

### 7. Demo Preset `HALO`
> **🖥️ AKSI LAYAR:** Buka jendela GUI → klik tab **`🛡️ Modul 2: Kriptografi ElGamal`** → klik **`✨ Preset HALO`**

**🗣️ BACA:**
> "Sekarang kita langsung demo di **Tab 2: ElGamal**. Saat kita klik **Preset HALO**, parameter terisi $p = 2273$, $g = 3$, $x = 243$, plainteks `'HALO'`, dan $k = 1463$.
>
> Kunci publik Alice langsung terhitung $y = 461$. Plainteks `'HALO'` dipecah menjadi blok `700 ('HA')` dan `1114 ('LO')`, terenkripsi menjadi ciphertext `(1439, 74), (1439, 988)`, dan saat didekripsi kembali persis menjadi **`HALO`** dengan status **Cocok 100%**. Log langkah demi langkahnya juga tampil lengkap di bawah."

---

### 8. Demo Teks Acak (Padding + Nondeterministik)
> **🖥️ AKSI LAYAR:**
> 1. Ganti Plainteks jadi **`KRIPTOGRAFI`**
> 2. **Kosongkan** kolom `Nilai k Acak`
> 3. Klik **`🔒 Enkripsi Pesan`** → tunjukkan ciphertextnya
> 4. Klik **`🔒 Enkripsi Pesan`** sekali lagi → tunjukkan ciphertextnya berubah!
> 5. Klik **`🔓 Dekripsi Pesan`**

**🗣️ BACA:**
> "Sekarang kita uji dengan teks acak ganjil, misalnya **`KRIPTOGRAFI`**, dan kolom **Nilai k Acak** kita kosongkan agar sistem membangkitkan $k$ acak secara otomatis.
>
> Saat klik **Enkripsi Pesan**, sistem otomatis mem-padding menjadi `KRIPTOGRAFIX` (6 blok) dan menghasilkan pasangan ciphertext ini.
> Kalau saya klik **Enkripsi Pesan** sekali lagi dengan teks yang sama persis, **ciphertext-nya langsung berubah** karena $k$ dipilih acak baru — ini membuktikan sifat nondeterministik ElGamal.
> Namun saat kita klik **Dekripsi Pesan**, teks tetap kembali utuh menjadi **`KRIPTOGRAFIX`** dengan status cocok 100%."

---

### 9. Demo Save Log & Tab 4
> **🖥️ AKSI LAYAR:**
> 1. Klik tombol **`💾 Simpan TXT`** di kanan atas panel log → simpan sebagai `log_elgamal.txt` → klik OK
> 2. Klik tab **`📖 Panduan Teori & Kelompok`**

**🗣️ BACA:**
> "Selanjutnya kita coba fitur **Simpan TXT** di pojok kanan panel log. Kita simpan sebagai `log_elgamal.txt`, dan muncul notifikasi bahwa seluruh catatan eksekusi berhasil diekspor ke file teks.
>
> Lalu ini adalah **Tab 4: Panduan Teori & Kelompok** yang menampilkan identitas anggota kelompok kami serta ringkasan teori algoritma yang digunakan."

---

## 💻 BAGIAN 4: Live Demo `--cli` & Penutup
> **🖥️ AKSI LAYAR:** Buka terminal PowerShell/VS Code → jalankan:
> ```powershell
> python main.py --cli
> ```

**🗣️ BACA:**
> "Terakhir, aplikasi ini juga bisa dijalankan dalam mode terminal tanpa GUI menggunakan perintah `python main.py --cli`. Di sini terlihat output simulasi cepat Diffie-Hellman menghasilkan $K_A = K_B = 79$, dan simulasi ElGamal mengenkripsi `'HALO'` menjadi `[(1439, 74), (1439, 988)]` lalu memulihkannya kembali menjadi `'HALO'` dengan status **COCOK (SUCCESS)**.
>
> Sekian demonstrasi dan penjelasan kode dari kelompok kami. Terima kasih atas perhatiannya, wassalamu'alaikum warahmatullahi wabarakatuh."
