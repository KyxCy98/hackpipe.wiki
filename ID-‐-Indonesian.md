# Shortcut Menggunakan Pipeline dalam Pentest

## Definisi

Dalam konteks **penetration testing**, **pipeline** adalah teknik untuk mengalirkan output dari satu perintah ke input perintah berikutnya menggunakan karakter `|`.

Istilah **shortcut** merujuk pada penggunaan **one-liner**, yaitu rangkaian perintah singkat yang menggabungkan beberapa tools sekaligus untuk mempercepat alur kerja tanpa perlu menyimpan file sementara secara manual.

---

## Kegunaan

Shortcut dengan pipeline sering digunakan untuk:

- **Efisiensi waktu**  
  Memproses data dalam jumlah besar, seperti domain atau IP, secara cepat.

- **Otomatisasi alur kerja**  
  Menggabungkan tahap reconnaissance, validasi, dan filtrasi hasil dalam satu perintah.

- **Kebersihan sistem**  
  Mengurangi file sementara karena proses berjalan langsung di memory dan output dapat disimpan seperlunya.

- **Fleksibilitas**  
  Memudahkan penyesuaian output dari tools pihak ketiga agar sesuai dengan kebutuhan analisis.

---

## Contoh Penggunaan

### [TANDA] Reconnaissance: Subdomain Enumeration

Subdomain enumeration merupakan bagian dari tahap awal reconnaissance.  
Pada tahap ini, tester mengumpulkan subdomain yang nantinya akan digunakan untuk proses lanjutan.

Tools yang umum digunakan antara lain **subfinder**.  
Contoh shortcut pipeline:

```bash
export t="targetdomain"; subfinder -d "$t" -silent | tee "${t}-sub.txt" | httpx -silent | tee "${t}_live.txt"
````

---

## Penjelasan Perintah

### `export t="target.com"`

Membuat variabel environment untuk menyimpan target.

Tujuannya adalah agar target tidak perlu diketik berulang kali di setiap perintah, sehingga lebih efisien, mengurangi typo, dan membuat command lebih dinamis.

### `subfinder`

Digunakan untuk mencari subdomain dari target.

Opsi `-silent` digunakan agar output lebih bersih dan hanya menampilkan hasil yang relevan.

### `tee`

Digunakan untuk menampilkan output di terminal sekaligus menyimpannya ke file.

Cara ini lebih praktis karena hasil tetap terlihat secara langsung dan juga terdokumentasi.

### `httpx`

Digunakan untuk melakukan **HTTP probing** dan validasi host.

Setelah subdomain ditemukan, `httpx` membantu memastikan mana saja host yang benar-benar aktif dan dapat diakses.

### `tools download`

[subfinder by ProjectDiscovery](https://github.com/projectdiscovery/subfinder)

[httpx by ProjectDiscovery](https://github.com/projectdiscovery/httpx)

[tee documentation](https://www.kernel.org/doc/html/v6.6/staging/tee.html)

---

### Reconnaissance: Directory website enumerate

Apa itu directory enumeration? directory enumeration adalah teknik untuk melihat directory pada sebuah website. umumnya menggunakan waybackurl, katana dan gau. kita akan menggunakan semua tekniknya

