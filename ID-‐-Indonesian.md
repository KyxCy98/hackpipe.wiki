---

# Shortcut Menggunakan Pipeline dalam Pentest

## Definisi

Dalam konteks **penetration testing**, **pipeline** adalah teknik untuk mengalirkan keluaran dari satu perintah ke masukan perintah berikutnya menggunakan karakter `|`.

Istilah **shortcut** merujuk pada penggunaan **one-liner**, yaitu rangkaian perintah singkat yang menggabungkan beberapa alat sekaligus untuk mempercepat alur kerja tanpa perlu menyimpan berkas sementara secara manual.

---

## Kegunaan

Shortcut dengan pipeline sering digunakan untuk:

* **Efisiensi waktu**
  Memproses data dalam jumlah besar, seperti domain atau IP, secara cepat.

* **Otomatisasi alur kerja**
  Menggabungkan tahap reconnaissance, validasi, dan filtrasi hasil dalam satu perintah.

* **Kebersihan sistem**
  Mengurangi berkas sementara karena proses berjalan langsung di memori dan keluaran dapat disimpan seperlunya.

* **Fleksibilitas**
  Memudahkan penyesuaian keluaran dari alat pihak ketiga agar sesuai dengan kebutuhan analisis.

---

## Contoh Penggunaan

### [TANDA] Reconnaissance: Enumerasi Subdomain

Subdomain enumeration merupakan bagian dari tahap awal reconnaissance.
Pada tahap ini, penguji mengumpulkan subdomain yang nantinya akan digunakan untuk proses lanjutan.

Alat yang umum digunakan antara lain **subfinder**.
Contoh shortcut pipeline:

```bash
export t="targetdomain"; subfinder -d "$t" -silent | tee "${t}-sub.txt" | httpx -silent | tee "${t}_live.txt"
```

---

## Penjelasan Perintah

### `export t="target.com"`

Membuat variabel lingkungan untuk menyimpan target.

Tujuannya adalah agar target tidak perlu diketik berulang kali di setiap perintah, sehingga lebih efisien, mengurangi salah ketik, dan membuat command lebih dinamis.

### `subfinder`

Digunakan untuk mencari subdomain dari target.

Opsi `-silent` digunakan agar keluaran lebih bersih dan hanya menampilkan hasil yang relevan.

### `tee`

Digunakan untuk menampilkan keluaran di terminal sekaligus menyimpannya ke berkas.

Cara ini lebih praktis karena hasil tetap terlihat secara langsung dan juga terdokumentasi.

### `httpx`

Digunakan untuk melakukan **HTTP probing** dan validasi host.

Setelah subdomain ditemukan, `httpx` membantu memastikan mana saja host yang benar-benar aktif dan dapat diakses.

### Unduh Alat

[[subfinder by ProjectDiscovery](https://github.com/projectdiscovery/subfinder)](https://github.com/projectdiscovery/subfinder)

[[httpx by ProjectDiscovery](https://github.com/projectdiscovery/httpx)](https://github.com/projectdiscovery/httpx)

[[tee documentation](https://www.kernel.org/doc/html/v6.6/staging/tee.html)](https://www.kernel.org/doc/html/v6.6/staging/tee.html)

---

# Reconnaissance: Enumerasi Direktori Website

Apa itu directory enumeration? Directory enumeration adalah teknik untuk melihat direktori pada sebuah website. Umumnya menggunakan waybackurls, katana, dan gau. Kita akan menggunakan semua tekniknya.

---

## [waybackurls](https://github.com/tomnomnom/waybackurls)

[waybackurls](https://github.com/tomnomnom/waybackurls) Apa itu? Alat baris perintah yang digunakan untuk mengambil URL dari Wayback Machine.

### Teknik yang sering digunakan pada waybackurls

```bash
cat domains.txt | xargs -I {} -P 1 sh -c 'waybackurls "{}" >> wayback_raw.txt; sleep 0.3'
```

Apa yang terjadi? Yang terjadi adalah kita akan melakukan proses pemindaian dengan [[xargs](https://github.com/gruntwork-io/git-xargs)](https://github.com/gruntwork-io/git-xargs) yang akan mengatur jalannya wayback agar tidak terkena [[rate limit](https://docs.gitlab.com/security/rate_limits/)](https://docs.gitlab.com/security/rate_limits/)

### Teknik kedua: menggabungkan waybackurls dengan gf

```bash
cat domains.txt | xargs -I {} -P 1 sh -c 'waybackurls "{}" | gf xss >> filteredxss.txt; sleep 0.3'
```

```bash
cat domains.txt | xargs -I {} -P 1 sh -c 'waybackurls "{}" | gf sqli >> filteredsql.txt; sleep 0.3'
```

```bash
cat domains.txt | xargs -I {} -P 1 sh -c 'waybackurls "{}" | gf lfi >> filteredlfi.txt; sleep 0.3'
```

---

## [gau](https://github.com/lc/gau)

[gau](https://github.com/lc/gau) Apa itu? Sebuah alat untuk mendapatkan seluruh URL. gau memiliki adik kembarnya, tetapi gau lebih proper. Adik gau ialah [[getallurls](https://www-kali-org.translate.goog/tools/getallurls/)](https://www-kali-org.translate.goog/tools/getallurls/), mirip seperti gau tetapi berbeda.

Teknik penggunaan gau ada beragam. Kamu bisa membuat pipeline sendiri, tetapi di sini saya akan membagikan sedikit teknik.

```bash
cat domains.txt | gau --subs --threads 10 | sort -u > all.txt
```

Teknik ini seperti [[waybackurls](https://github.com/tomnomnom/waybackurls)](https://github.com/tomnomnom/waybackurls). Ini akan mendapatkan seluruh URL. Ada pula teknik lain dari gau dan serupa.

### 1. Clean

Teknik ini lebih bersih karena memfilter hampir seluruh file sampah atau daftar hitam pada beberapa file.

```bash
gau --blacklist png,jpg,jpeg,gif,svg,css,js,woff,woff2,ttf,eot,ico target.com > clean.txt
```

### 2. Full Pipe

Teknik ini menggabungkan daftar hitam dengan httpx.

```bash
cat domains.txt | gau --subs --blacklist png,jpg,jpeg,gif,svg,css,js | sort -u | httpx -silent -o live.txt
```

### 3. Mencari Parameter Unik

Teknik ini menggabungkan [[gau](https://github.com/lc/gau)](https://github.com/lc/gau) dan [[uro](https://github.com/s0md3v/uro)](https://github.com/s0md3v/uro). Mengapa? Penggunaan uro di sini sangat bermanfaat untuk menyaring dibandingkan grep dan mampu memfilter parameter untuk [[IDOR](https://cheatsheetseries.owasp.org/cheatsheets/Insecure_Direct_Object_Reference_Prevention_Cheat_Sheet.html)](https://cheatsheetseries.owasp.org/cheatsheets/Insecure_Direct_Object_Reference_Prevention_Cheat_Sheet.html), [[XSS](https://owasp.org/www-community/attacks/xss/)](https://owasp.org/www-community/attacks/xss/), [[SQLI](https://owasp.org/www-community/attacks/SQL_Injection)](https://owasp.org/www-community/attacks/SQL_Injection), dan lain sebagainya.

```bash
gau target.com | uro | grep "=" | sort -u > clean.txt
```

Untuk triknya sampai di situ saja. Kalian bisa mengeksplorasi sendiri atau menunggu pembaruan dari admin.

---

## [katana](https://github.com/projectdiscovery/katana)

[katana](https://github.com/projectdiscovery/katana) Apa itu? Katana itu mirip dengan yang di atas, sama-sama untuk mendapatkan seluruh URL-nya.

Jadi singkat saja bahwa katana ini hampir dapat melakukan tugas lebih baik daripada yang di atas. Salah satu contoh fungsi katana dapat menggabungkan antara [GAU]() dan [WAYBACKURLS](). Tekniknya seperti ini:

```bash
cat gau.txt wayback.txt | sort -u | katana -list - -jc -silent > combined.txt
```

Dan ini sering digunakan untuk hasil yang lebih baik. Untuk teknik yang saya bagikan kali ini mirip dengan teknik di atas.

### 1. Mencari JS (JavaScript) dan mengekstrak berkas tersembunyi

Berfungsi sebagai pencari berkas tersembunyi.

```bash
katana -u target.com -jc -kf js -silent | grep "\.js" | httpx -silent | xargs -I {} curl -s "{}" | grep -Ei "api_key|token|endpoint|url"
```

Atau bisa digabungkan dengan GF.

```bash
katana -u target.com -jc -silent | gf xss > xsskatana.txt
```

```bash
katana -u target.com -jc -silent | gf sqli > sqlikatana.txt
```

---