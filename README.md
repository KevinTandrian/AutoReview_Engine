# 🤖 Automated AI Code Review & PR Notifier

Sistem otomasi *first-pass code review* berbasis **n8n** yang menganalisis setiap *Pull Request* (PR) di GitHub secara instan menggunakan **Google Gemini AI**, memposting ulasan terstruktur langsung ke halaman PR, dan mengirimkan notifikasi ringkas ke **Discord** dengan indikator warna tingkat risiko otomatis (🟢/🟡/🔴).

---

## ✨ Fitur Utama
* **Pemicu Otomatis (GitHub Webhook):** Berjalan seketika saat PR dibuat (`opened`) atau diperbarui (`synchronize`), dan otomatis mengabaikan *Draft PR* agar tidak membuang kuota API.
* **Noise & Token Guard (JavaScript):** Menyaring file non-kode (`.lock`, gambar, aset statis, file minified) serta membatasi panjang *code diff* maksimal **15.000 karakter** agar efisien token.
* **Analisis AI Terstruktur (Gemini):** Meninjau perubahan kode dari 4 aspek (*Bug & Logic*, *Security*, *Clean Code & Readability*, dan *Ringkasan Perubahan*) dengan format komentar Markdown yang konsisten.
* **Notifikasi Discord Berbasis Risiko:** Mengirim *embed* otomatis dengan warna dinamis berdasarkan status rekomendasi AI:
  * 🟢 **Hijau:** `Aman untuk Review Lanjutan`
  * 🟡 **Oranye:** `Perlu Perbaikan Minor`
  * 🔴 **Merah:** `Perlu Perbaikan Kritis`
* **Keandalan (*Continue on Fail*):** Kegagalan pengiriman notifikasi Discord tidak akan menggagalkan proses komentar utama di GitHub.

---

## 🏗️ Arsitektur Workflow (n8n)

```text
[GitHub PR Event]
       │ (HTTP POST Webhook)
       ▼
[Webhook] ──► [IF: Filter Event & Non-Draft] ──(False)──► [Stop Workflow]
                       │ (True)
                       ▼
           [HTTP Request: Fetch PR Files & Diff]
                       │
                       ▼
           [Code: Filter Noise & Truncate 15k Chars]
                       │
                       ▼
           [IF: Check Reviewable Changes] ──(False)──► [Stop Workflow]
                       │ (True)
                       ▼
           [AI Code Reviewer (Basic LLM Chain + Gemini)]
                       │
                       ▼
           [HTTP Request: Post GitHub PR Comment]
                       │
                       ▼
           [HTTP Request: Send Discord Notification] (Continue on Fail)
```

---

## 🛠️ Tech Stack
* **Orchestration:** n8n
* **AI Model:** Google Gemini (`Gemini Flash-Lite Latest` / `Gemini 4 Hydrogen`)
* **Version Control API:** GitHub REST API & Webhooks
* **Notification:** Discord Incoming Webhooks
* **Data Processing:** JavaScript (n8n `Code` Node)

---

## 📸 Cuplikan Hasil (Screenshots)

### 1. Kanvas Workflow n8n
![n8n Workflow](screenshots/n8n-workflow.png)

### 2. Komentar AI Otomatis di GitHub Pull Request
![GitHub PR Comment](screenshots/github-pr-comment.png)

### 3. Notifikasi Discord dengan Indikator Risiko (🟢/🟡/🔴)
![Discord Notification](screenshots/discord-notifications.png)

---

## 🚀 Panduan Setup untuk Pengguna Baru

### Prasyarat
Siapkan 3 hal berikut sebelum memulai:
1. **n8n** (bisa menggunakan **n8n Cloud** atau **Self-Hosted/Localhost**).
2. **GitHub Personal Access Token (PAT):** Buat di GitHub → *Settings → Developer settings → Personal access tokens → Tokens (classic)* dengan scope **`repo`**.
3. **Google Gemini API Key:** Buat gratis di [Google AI Studio](https://aistudio.google.com/apikey).
4. **Discord Webhook URL:** Buat di Discord → *Server Settings → Integrations → Webhooks → New Webhook → Copy Webhook URL*.

---

### Langkah Instalasi

1. **Impor Workflow ke n8n**
   * Unduh file [`autoreview-workflow.json`](autoreview-workflow.json) dari repositori ini.
   * Buka dashboard **n8n** → **Create Workflow** → klik menu (`⋮`) di kanan atas → **Import from File...** → pilih `autoreview-workflow.json`.

2. **Hubungkan Kredensial (Aman via n8n Credentials)**
   * **`Fetch PR Files & Diff`** & **`Post GitHub PR Comment`**:
     * Pilih *Credential Type:* **`GitHub API`** → buat/pilih credential dengan **User** (username GitHub Anda) dan **Access Token** (PAT scope `repo`).
   * **`Google Gemini Chat Model`**:
     * Pilih/buat credential **Google Gemini(PaLM) Api** dengan API Key dari Google AI Studio.
     * Pada kolom **Model**, pilih model cepat terbaru yang tersedia (disarankan **`Gemini Flash-Lite Latest`** atau **`Gemini Flash Latest`** agar waktu review < 10 detik).
   * **`Send Discord Notification`**:
     * Ganti URL placeholder pada kolom **URL** dengan **Webhook URL Discord** Anda.

3. **Aktifkan Workflow & Siapkan URL Publik**
   * Klik **Publish** (atau aktifkan workflow) di kanan atas n8n.
   * Buka node **`Webhook`** dan salin **Production URL** (`.../webhook/github-pr-review`).
   * **Catatan untuk Localhost:** Jika n8n berjalan di `localhost:5678`, jalankan tunnel seperti **ngrok** (`ngrok http 5678`), lalu ganti `http://localhost:5678` dengan URL HTTPS dari ngrok.

4. **Pasang Webhook di Repositori GitHub Target**
   * Buka repositori GitHub Anda → **Settings → Webhooks → Add webhook**.
   * **Payload URL:** Tempel Production Webhook URL n8n Anda.
   * **Content type:** Pilih **`application/json`**.
   * **Events:** Pilih *Let me select individual events* → centang hanya **Pull requests**.
   * Klik **Add webhook**.

5. **Uji Coba**
   * Buat branch baru dengan perubahan kode, lalu buka **Pull Request**. Dalam beberapa detik, komentar ulasan AI akan muncul di halaman PR dan ringkasannya terkirim ke channel Discord Anda!
