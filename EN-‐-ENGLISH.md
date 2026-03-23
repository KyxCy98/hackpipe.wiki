---

# Shortcut Using Pipeline in Pentesting

## Definition

In the context of **penetration testing**, a **pipeline** is a technique for passing the output of one command into the input of the next command using the `|` character.

The term **shortcut** refers to the use of a **one-liner**, which is a short chain of commands that combines several tools at once to speed up the workflow without the need to manually save temporary files.

---

## Use Cases

Shortcuts with pipelines are often used for:

* **Time efficiency**
  Processing large amounts of data, such as domains or IPs, quickly.

* **Workflow automation**
  Combining the stages of reconnaissance, validation, and output filtering in a single command.

* **System cleanliness**
  Reducing temporary files because the process runs directly in memory and the output can be saved as needed.

* **Flexibility**
  Making it easier to adjust the output of third-party tools to match analysis needs.

---

## Usage Example

### [TAG] Reconnaissance: Subdomain Enumeration

Subdomain enumeration is part of the early reconnaissance stage.
At this stage, the tester collects subdomains that will later be used for further processes.

A commonly used tool is **subfinder**.
Example shortcut pipeline:

```bash
export t="targetdomain"; subfinder -d "$t" -silent | tee "${t}-sub.txt" | httpx -silent | tee "${t}_live.txt"
```

---

## Command Explanation

### `export t="target.com"`

Creates an environment variable to store the target.

The purpose is so the target does not need to be typed repeatedly in every command, making it more efficient, reducing typos, and making the command more dynamic.

### `subfinder`

Used to find subdomains of the target.

The `-silent` option is used so the output is cleaner and only shows relevant results.

### `tee`

Used to display output in the terminal while also saving it to a file.

This method is more practical because the result remains visible in real time and is also documented.

### `httpx`

Used for **HTTP probing** and host validation.

After subdomains are found, `httpx` helps confirm which hosts are actually active and accessible.

### Tool Downloads

[[subfinder by ProjectDiscovery](https://github.com/projectdiscovery/subfinder)](https://github.com/projectdiscovery/subfinder)

[[httpx by ProjectDiscovery](https://github.com/projectdiscovery/httpx)](https://github.com/projectdiscovery/httpx)

[[tee documentation](https://www.kernel.org/doc/html/v6.6/staging/tee.html)](https://www.kernel.org/doc/html/v6.6/staging/tee.html)

---

# Reconnaissance: Website Directory Enumeration

What is directory enumeration? Directory enumeration is a technique for viewing directories on a website. It commonly uses waybackurls, katana, and gau. We will use all of these techniques.

---

## [waybackurls](https://github.com/tomnomnom/waybackurls)

[waybackurls](https://github.com/tomnomnom/waybackurls) What is it? A command-line tool used to fetch URLs from the Wayback Machine.

### Techniques commonly used with waybackurls

```bash
cat domains.txt | xargs -I {} -P 1 sh -c 'waybackurls "{}" >> wayback_raw.txt; sleep 0.3'
```

What happens? What happens is that we will run the scanning process with [[xargs](https://github.com/gruntwork-io/git-xargs)](https://github.com/gruntwork-io/git-xargs), which will control the wayback process so it does not hit a [[rate limit](https://docs.gitlab.com/security/rate_limits/)](https://docs.gitlab.com/security/rate_limits/).

### Second technique: combining waybackurls with gf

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

[gau](https://github.com/lc/gau) What is it? A tool for getting all URLs. gau has a twin sibling, but gau is more proper. gau’s sibling is [[getallurls](https://www-kali-org.translate.goog/tools/getallurls/)](https://www-kali-org.translate.goog/tools/getallurls/), similar to gau but different.

There are many techniques for using gau. You can build your own pipeline, but here I will share a few techniques.

```bash
cat domains.txt | gau --subs --threads 10 | sort -u > all.txt
```

This technique is similar to [[waybackurls](https://github.com/tomnomnom/waybackurls)](https://github.com/tomnomnom/waybackurls). It will fetch all URLs. There are also other techniques for gau and similar tools.

### 1. Clean

This technique is cleaner because it filters out almost all junk files or blacklisted files in several cases.

```bash
gau --blacklist png,jpg,jpeg,gif,svg,css,js,woff,woff2,ttf,eot,ico target.com > clean.txt
```

### 2. Full Pipe

This technique combines the blacklist with httpx.

```bash
cat domains.txt | gau --subs --blacklist png,jpg,jpeg,gif,svg,css,js | sort -u | httpx -silent -o live.txt
```

### 3. Finding Unique Parameters

This technique combines [[gau](https://github.com/lc/gau)](https://github.com/lc/gau) and [[uro](https://github.com/s0md3v/uro)](https://github.com/s0md3v/uro). Why? Because using uro here is very useful for filtering compared to grep and can filter parameters for [[IDOR](https://cheatsheetseries.owasp.org/cheatsheets/Insecure_Direct_Object_Reference_Prevention_Cheat_Sheet.html)](https://cheatsheetseries.owasp.org/cheatsheets/Insecure_Direct_Object_Reference_Prevention_Cheat_Sheet.html), [[XSS](https://owasp.org/www-community/attacks/xss/)](https://owasp.org/www-community/attacks/xss/), [[SQLI](https://owasp.org/www-community/attacks/SQL_Injection)](https://owasp.org/www-community/attacks/SQL_Injection), and many others.

```bash
gau target.com | uro | grep "=" | sort -u > clean.txt
```

That is all for the tricks. You can explore on your own or wait for an update from the admin.

---

## [katana](https://github.com/projectdiscovery/katana)

[katana](https://github.com/projectdiscovery/katana) What is it? Katana is similar to the ones above, both are used to get all URLs.

In short, katana can almost do the job better than the ones above. One example of katana’s function is combining [GAU]() and [WAYBACKURLS](). The technique looks like this:

```bash
cat gau.txt wayback.txt | sort -u | katana -list - -jc -silent > combined.txt
```

And this is often used for better results. The technique I am sharing here is similar to the one above.

### 1. Finding JS (JavaScript) and extracting hidden files

Works as a hidden file finder.

```bash
katana -u target.com -jc -kf js -silent | grep "\.js" | httpx -silent | xargs -I {} curl -s "{}" | grep -Ei "api_key|token|endpoint|url"
```

Or it can also be combined with GF.

```bash
katana -u target.com -jc -silent | gf xss > xsskatana.txt
```

```bash
katana -u target.com -jc -silent | gf sqli > sqlikatana.txt
```

---