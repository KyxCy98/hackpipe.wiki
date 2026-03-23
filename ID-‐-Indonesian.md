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

Apa itu directory enumeration? directory enumeration adalah teknik untuk melihat directory pada sebuah website. umumnya menggunakan waybackurls, katana dan gau. kita akan menggunakan semua tekniknya

---
[waybackurls](https://github.com/tomnomnom/waybackurls) Apa sih? alat baris perintah yang digunakan untuk mengambil URL dari Wayback Machine.

Tehnik yang sering digunakan pada waybackurls
```bash
cat domains.txt | xargs -I {} -P 1 sh -c 'waybackurls "{}" >> wayback_raw.txt; sleep 0.3'
```

apa yang terjadi? yang terjadi adalah kita akan melakukan proses scanning dengan [xargs](https://github.com/gruntwork-io/git-xargs) yang akan mengatur jalannya wayback agar tidak terkena [rate limit](https://docs.gitlab.com/security/rate_limits/)

teknik kedua adalah menggabungkan [waybackurls](https://github.com/tomnomnom/waybackurls) dengan [gf](https://github.com/tomnomnom/gf):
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
[gau](https://github.com/lc/gau) Apa sih? sebuah alat untuk mendapatkan seluruh urls. gau memiliki adik kembarnya tapi gau lebih proper, adik gau ialah [getallurls](https://www-kali-org.translate.goog/tools/getallurls/) mirip seperti gau tetapi beda.

Tehnik penggunaan gau ada beragam kamu bisa membuat pipeline sendiri tetapi disini saya akan mengshare sedikit teknik.

```bash
cat domains.txt | gau --subs --threads 10 | sort -u > all.txt
```
teknik ini seperti [waybackurls](https://github.com/tomnomnom/waybackurls) ini akan mendapatkan seluruh urls. adapun teknik lain dari gau dan serupa

1. Clean

Teknik ini lebih clean karena memfilter hampir seluruh junk file atau blacklist pada beberapa file
```bash
gau --blacklist png,jpg,jpeg,gif,svg,css,js,woff,woff2,ttf,eot,ico target.com > clean.txt
```

2. full pipe

Teknik ini menggabungkan blacklist dengan httpx
```bash
cat domains.txt | gau --subs --blacklist png,jpg,jpeg,gif,svg,css,js | sort -u | httpx -silent -o live.txt
```

3. mencari parameter unik

Teknik ini menggabungkan [gau](https://github.com/lc/gau) dan [uro](https://github.com/s0md3v/uro). mengapa? penggunaan uro disini sangat bermanfaat untuk filter daripada grep dan mampu memfilter parameter untuk [IDOR](https://cheatsheetseries.owasp.org/cheatsheets/Insecure_Direct_Object_Reference_Prevention_Cheat_Sheet.html), [XSS](https://owasp.org/www-community/attacks/xss/), [SQLI](https://owasp.org/www-community/attacks/SQL_Injection) dan lain sebagainya
```bash
gau target.com | uro | grep "=" | sort -u > clean.txt
```

untuk triknya sampai situ saja. kalian bisa mengeksplorasi sendiri atau menunggu update dari admin

---

[katana](https://github.com/projectdiscovery/katana) Apa sih? katana itu mirip dengan diatas sama sama untuk mendapatkan seluruh url nya.

Jadi singkat saja bahwa katana ini hampir dapat melakukan tugas lebih baik daripada diatas. salah satu contoh fungsi katana dapat menggabungkan antara [GAU]() dan [WAYBACKURLS](). Tehniknya seperti ini:

```bash
cat gau.txt wayback.txt | sort -u | katana -list - -jc -silent > combined.txt
```

dan ini sering digunakan untuk hasil yang lebih baik. untuk teknik yang saya share kali ini mirip dengan teknik diatas.

1. Mencari JS(JavaScript) dan Ekstrak file hidden

berfungsi sebagai pencari hidden file

```bash
katana -u target.com -jc -kf js -silent | grep "\.js" | httpx -silent | xargs -I {} curl -s "{}" | grep -Ei "api_key|token|endpoint|url"
```

atau bisa digabungkan dengan GF

```bash
katana -u target.com -jc -silent | gf xss > xsskatana.txt
```
```bash
katana -u target.com -jc -silent | gf sqli > sqlikatana.txt
```

---