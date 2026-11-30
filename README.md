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

## 🚀 Cara Menggunakan Template Ini (`autoreview-workflow.json`)
1. Buka dashboard **n8n** → **Create Workflow** → menu (`⋮`) → **Import from File...** → pilih `autoreview-workflow.json`.
2. Isi kredensial pada node berikut (gunakan fitur **Credentials** n8n, jangan di-*hardcode*):
   * **`Fetch PR Files & Diff`** & **`Post GitHub PR Comment`**: Hubungkan dengan **GitHub API** credential (Personal Access Token dengan scope `repo`).
   * **`Google Gemini Chat Model`**: Hubungkan dengan **Google Gemini (PaLM) API** credential.
   * **`Send Discord Notification`**: Ganti URL placeholder dengan Webhook URL channel Discord Anda.
3. Klik **Publish** di n8n, salin **Production Webhook URL**, lalu pasang di repositori GitHub Anda pada **Settings → Webhooks → Add webhook** (`Content type: application/json`, event: **Pull requests**).
