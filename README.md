# AI-Powered UX Testing
## Tutorial dan Kajian Implementasi AI Agent untuk Simulasi Pengguna dan Evaluasi UX Aplikasi

**Kategori:** Software Engineering / Quality Engineering / AI Agent  
**Format:** Technical Tutorial & Team Study  
**Status:** Draft Kajian  
**Versi:** 1.0

---

# 1. Pendahuluan

## 1.1 Latar Belakang

Pengujian aplikasi umumnya berfokus pada aspek fungsional, seperti:

- Apakah tombol berfungsi?
- Apakah form dapat disubmit?
- Apakah API mengembalikan response yang benar?
- Apakah proses bisnis berjalan sesuai requirement?
- Apakah aplikasi menampilkan data yang benar?

Namun, keberhasilan fungsional tidak selalu berarti aplikasi mudah digunakan.

Sebuah fitur mungkin berfungsi dengan benar, tetapi pengguna bisa mengalami kesulitan karena:

- Navigasi tidak intuitif.
- Informasi sulit ditemukan.
- Istilah yang digunakan terlalu teknis.
- Alur penggunaan terlalu panjang.
- Feedback sistem tidak jelas.
- Pengguna tidak mengetahui tindakan berikutnya.

Di sinilah AI-Powered UX Testing dapat digunakan.

AI Agent dapat berperan sebagai pengguna dengan karakteristik, pengalaman, pengetahuan, dan tanggung jawab tertentu. Agent berinteraksi langsung dengan aplikasi menggunakan browser automation, kemudian mengevaluasi pengalaman penggunaan berdasarkan persona dan skenario yang diberikan.

## 1.2 Tujuan

Kajian ini bertujuan untuk:

1. Memahami konsep AI-Powered UX Testing.
2. Memanfaatkan AI Agent sebagai simulasi pengguna aplikasi.
3. Menggunakan browser automation untuk melakukan interaksi nyata dengan aplikasi.
4. Mengevaluasi usability berdasarkan berbagai persona pengguna.
5. Menghasilkan laporan UX yang dilengkapi bukti interaksi.
6. Mengintegrasikan UX Testing ke dalam Software Development Lifecycle (SDLC).

## 1.3 Ruang Lingkup

Pembahasan mencakup:

- Persona-based UX Testing.
- AI Agent dan browser automation.
- Playwright.
- User journey simulation.
- UX heuristic evaluation.
- Multi-persona testing.
- UX reporting.
- Integrasi dengan workflow development dan QA.

---

# 2. Konsep Dasar AI-Powered UX Testing

## 2.1 Apa Itu AI-Powered UX Testing?

AI-Powered UX Testing adalah pendekatan pengujian pengalaman pengguna dengan memanfaatkan AI untuk mensimulasikan perilaku pengguna dalam menjalankan tugas tertentu pada sebuah aplikasi.

AI tidak hanya memeriksa apakah suatu elemen UI berfungsi, tetapi juga mengevaluasi pengalaman ketika menggunakan aplikasi tersebut.

Contoh:

Instruksi kepada AI:

> Kamu adalah seorang Pipeline Developer yang baru pertama kali menggunakan aplikasi ETL Management. Buat pipeline baru yang terdiri dari Collector, Parser, dan Distributor. Jangan membaca dokumentasi aplikasi. Gunakan aplikasi berdasarkan informasi yang tersedia pada UI. Setelah menyelesaikan tugas, evaluasi pengalaman penggunaanmu.

AI kemudian:

1. Membuka aplikasi.
2. Mengidentifikasi navigasi.
3. Mencari fitur pembuatan pipeline.
4. Mencoba membuat pipeline.
5. Mengidentifikasi kesulitan yang ditemukan.
6. Mengevaluasi pengalaman penggunaan.
7. Menghasilkan laporan UX.

## 2.2 Perbedaan Functional Testing dan UX Testing

| Aspek | Functional Testing | AI UX Testing |
|---|---|---|
| Fokus | Fungsi aplikasi | Pengalaman pengguna |
| Pendekatan | Test case | Persona dan user journey |
| Validasi | Expected result | Kemudahan penggunaan |
| Interaksi | Langkah yang sudah ditentukan | Simulasi perilaku pengguna |
| Hasil | Pass / Fail | UX findings dan rekomendasi |
| Perspektif | Sistem | Pengguna |

Keduanya saling melengkapi dan tidak saling menggantikan.

## 2.3 Mengapa Menggunakan Persona?

Persona adalah representasi karakteristik pengguna yang menjadi dasar simulasi.

Setiap persona memiliki kebutuhan, kemampuan, pengalaman, dan tujuan yang berbeda.

Contoh:

| Persona | Karakteristik | Fokus Evaluasi |
|---|---|---|
| Developer | Memahami teknologi dan konfigurasi | Efisiensi workflow |
| Operator | Bertanggung jawab menjalankan sistem | Monitoring dan operasional |
| Manager | Membutuhkan informasi ringkas | Dashboard dan reporting |
| Beginner | Belum familiar dengan aplikasi | Learnability |
| Administrator | Mengelola konfigurasi dan pengguna | Administration dan access control |

Satu aplikasi bisa memberikan pengalaman yang sangat berbeda untuk masing-masing persona.

---

# 3. Teknologi yang Digunakan

## 3.1 Playwright

Playwright adalah browser automation framework yang dikembangkan oleh Microsoft.

Website resmi:

https://playwright.dev/

Playwright memungkinkan program mengontrol browser secara otomatis.

Kemampuan utamanya:

- Membuka halaman web.
- Mengklik tombol.
- Mengisi form.
- Memilih dropdown.
- Melakukan navigasi.
- Membaca elemen DOM.
- Mengambil screenshot.
- Memeriksa kondisi halaman.
- Melakukan browser testing.
- Melakukan API testing.

Dalam arsitektur AI UX Testing, Playwright berperan sebagai execution layer.

AI menentukan tindakan, sedangkan Playwright menjalankan interaksi pada browser.

## 3.2 AI Agent

AI Agent bertanggung jawab untuk:

- Memahami persona.
- Memahami tujuan pengguna.
- Menentukan langkah interaksi.
- Menginterpretasikan informasi dari browser.
- Mengevaluasi pengalaman.
- Mengidentifikasi hambatan UX.
- Menghasilkan rekomendasi.

AI Agent dapat menggunakan model bahasa seperti Claude atau GPT.

## 3.3 Browser Automation Integration

Ada beberapa pendekatan integrasi AI dengan Playwright:

| Pendekatan | Penjelasan |
|---|---|
| Playwright Test | AI menghasilkan atau menjalankan script pengujian |
| Playwright MCP | AI Agent berinteraksi dengan browser melalui MCP |
| Custom Browser Agent | Mengembangkan agent sendiri menggunakan Playwright API |

Untuk tahap eksplorasi, Playwright MCP dapat menjadi pilihan menarik karena memungkinkan AI Agent menggunakan browser melalui mekanisme tool.

Referensi:

- Playwright: https://playwright.dev/
- Playwright MCP: https://github.com/microsoft/playwright-mcp
- Playwright Test: https://playwright.dev/docs/test-intro

Catatan: Playwright Test dan Playwright MCP mempunyai fungsi berbeda. Playwright Test merupakan test runner, sedangkan Playwright MCP menyediakan kemampuan browser interaction untuk AI Agent.

---

# 4. Arsitektur AI UX Testing

## 4.1 High-Level Architecture

```mermaid
flowchart TD
    A[UX Testing Orchestrator]
    B[Persona Definition]
    C[User Journey / Scenario]
    D[AI Persona Agent]
    E[Browser Automation Layer]
    F[Web Application]
    G[Interaction Evidence]
    H[UX Evaluator Agent]
    I[UX Testing Report]

    A --> B
    A --> C
    B --> D
    C --> D
    D --> E
    E --> F
    F --> E
    E --> G
    G --> H
    H --> I
```

## 4.2 Komponen Arsitektur

### A. UX Testing Orchestrator

Bertugas mengatur keseluruhan proses pengujian.

Tanggung jawab:

- Memilih persona.
- Memilih skenario.
- Menjalankan agent.
- Mengatur sesi browser.
- Mengumpulkan hasil.
- Mengirim hasil ke UX Evaluator.

### B. Persona Definition

Berisi informasi mengenai pengguna yang akan disimulasikan.

Contoh:

```yaml
persona:
  id: pipeline-developer
  name: Pipeline Developer
  role: Developer

  experience:
    technical: advanced
    application: beginner

  goals:
    - Create ETL pipeline
    - Configure pipeline nodes
    - Execute pipeline

  characteristics:
    - Understands ETL concepts
    - Familiar with REST APIs
    - Has no prior experience with this application

  constraints:
    - Must use visible UI
    - Cannot read application documentation
    - Must not assume undocumented behavior
```

### C. User Journey / Scenario

Mendefinisikan tugas yang harus diselesaikan oleh persona.

Contoh:

```yaml
scenario:
  id: create-etl-pipeline
  name: Create ETL Pipeline

  objective:
    Create a pipeline with Collector,
    Parser, and Distributor components.

  steps:
    - Open pipeline management
    - Create a new pipeline
    - Add Collector node
    - Add Parser node
    - Add Distributor node
    - Connect all nodes
    - Save the pipeline

  success_criteria:
    - Pipeline is saved
    - All required nodes exist
    - Connections are correct
```

### D. AI Persona Agent

Agent yang menjalankan simulasi pengguna.

Tanggung jawab:

- Memahami persona dan skenario.
- Mengamati tampilan aplikasi.
- Menentukan tindakan.
- Berinteraksi dengan aplikasi.
- Mencatat kesulitan dan kebingungan.
- Melaporkan hasil task.

### E. Browser Automation Layer

Menggunakan Playwright untuk menjalankan interaksi.

Contoh aktivitas:

- Navigate.
- Click.
- Fill.
- Select.
- Screenshot.
- Inspect DOM.
- Verify page state.

### F. UX Evaluator Agent

Agent terpisah yang mengevaluasi hasil simulasi.

Fokus evaluasi:

- Usability.
- Learnability.
- Navigation.
- Consistency.
- Feedback.
- Error Prevention.
- Efficiency.
- Accessibility.

Pemisahan Persona Agent dan UX Evaluator membantu mengurangi kecenderungan agent yang menjalankan tugas sekaligus membenarkan keputusannya sendiri.

### G. UX Testing Report

Menghasilkan dokumentasi temuan.

Informasi minimal:

- Persona.
- Scenario.
- Task completion.
- User journey.
- UX findings.
- Evidence.
- Severity.
- Recommendation.

---

# 5. Persiapan Environment

Contoh implementasi menggunakan Node.js dan Playwright.

## 5.1 Prerequisites

Pastikan sudah tersedia:

- Node.js.
- npm.
- VS Code.
- AI coding agent.
- Aplikasi web yang akan diuji.
- Akun testing untuk setiap role.

## 5.2 Membuat Project

```bash
mkdir ai-ux-testing
cd ai-ux-testing

npm init -y

npm install -D @playwright/test

npx playwright install chromium
```

## 5.3 Struktur Project

```text
ai-ux-testing/
│
├── personas/
│   ├── developer.yaml
│   ├── operator.yaml
│   ├── manager.yaml
│   └── beginner.yaml
│
├── scenarios/
│   ├── create-pipeline.yaml
│   ├── execute-pipeline.yaml
│   └── monitor-pipeline.yaml
│
├── prompts/
│   ├── persona-agent.md
│   └── ux-evaluator.md
│
├── tests/
│   └── smoke.spec.js
│
├── evidence/
│   ├── screenshots/
│   └── logs/
│
├── reports/
│
├── playwright.config.js
└── package.json
```

Struktur ini merupakan contoh awal dan dapat dikembangkan sesuai kebutuhan.

---

# 6. Membuat Persona untuk UX Testing

Persona harus dibuat berdasarkan karakteristik pengguna yang realistis, bukan sekadar memberikan nama role.

Contoh persona:

## 6.1 Pipeline Developer

```yaml
id: pipeline-developer

role: Pipeline Developer

description: >
  Engineer yang bertanggung jawab membuat,
  mengonfigurasi, dan memelihara ETL pipeline.

technical_knowledge: advanced
application_knowledge: beginner

goals:
  - Create pipeline
  - Configure nodes
  - Connect components
  - Execute pipeline

expectations:
  - Clear navigation
  - Consistent configuration
  - Easy component selection
  - Clear validation messages

pain_points:
  - Unclear terminology
  - Hidden configuration
  - Too many interaction steps
```

## 6.2 Operator

```yaml
id: pipeline-operator

role: Pipeline Operator

description: >
  Pengguna yang bertanggung jawab memonitor
  dan menjalankan pipeline yang sudah tersedia.

technical_knowledge: intermediate
application_knowledge: beginner

goals:
  - Find pipeline
  - Execute pipeline
  - Monitor execution
  - Investigate failures

expectations:
  - Clear execution status
  - Visible error information
  - Easy access to execution logs
```

## 6.3 Manager

```yaml
id: manager

role: Engineering Manager

description: >
  Pengguna yang membutuhkan informasi kondisi
  sistem dan performa pipeline.

technical_knowledge: basic
application_knowledge: beginner

goals:
  - View dashboard
  - Understand pipeline status
  - Review execution history

expectations:
  - Clear dashboard
  - Understandable metrics
  - Useful summaries
```

---

# 7. Membuat UX Testing Scenario

Skenario harus menggambarkan tujuan pengguna, bukan hanya daftar tombol yang harus diklik.

Contoh:

## Scenario: Create ETL Pipeline

**Persona:** Pipeline Developer

**Objective:**

Membuat pipeline baru yang terdiri dari Collector, Parser, dan Distributor.

**Starting Condition:**

- User sudah login.
- User memiliki akses membuat pipeline.
- Aplikasi berada pada halaman utama.

**Expected Outcome:**

Pipeline berhasil dibuat dan tersimpan.

**UX Evaluation Questions:**

1. Apakah pengguna mengetahui lokasi menu pipeline?
2. Apakah fungsi tombol Create mudah dipahami?
3. Apakah pengguna memahami cara menambahkan komponen?
4. Apakah hubungan antar-node mudah dibuat?
5. Apakah informasi konfigurasi cukup jelas?
6. Apakah proses penyimpanan memberikan feedback?
7. Apakah pengguna mengetahui bahwa pipeline berhasil dibuat?

Penting: jangan memberikan seluruh petunjuk navigasi kepada AI. Jika tujuan pengujian adalah discoverability, agent harus menemukan sendiri fitur tersebut melalui UI.

---

# 8. Implementasi Browser Automation dengan Playwright

## 8.1 Contoh Test Sederhana

Buat file:

`tests/smoke.spec.js`

```javascript
const { test, expect } = require('@playwright/test');

test('Application login page is accessible', async ({ page }) => {
    await page.goto('http://localhost:8080');

    await expect(page).toHaveTitle(/Workflow/);

    await page.screenshot({
        path: 'evidence/screenshots/login-page.png'
    });
});
```

Jalankan:

```bash
npx playwright test
```

Contoh tersebut merupakan functional smoke test, belum merupakan AI UX Testing.

## 8.2 Interaksi Browser

Contoh penggunaan Playwright API:

```javascript
await page.goto('http://localhost:8080');

await page.getByLabel('Username').fill('test-user');

await page.getByLabel('Password').fill('test-password');

await page.getByRole('button', {
    name: 'Login'
}).click();

await page.screenshot({
    path: 'evidence/screenshots/dashboard.png'
});
```

Playwright menyediakan berbagai locator, seperti:

- getByRole()
- getByText()
- getByLabel()
- getByPlaceholder()
- locator()

Prioritaskan locator berbasis role dan label karena lebih dekat dengan cara pengguna memahami antarmuka.

## 8.3 Integrasi AI Agent

Untuk membuat AI dapat mengendalikan browser secara dinamis, salah satu opsi adalah Playwright MCP.

Alur konseptual:

```text
AI Agent
   |
   v
MCP Client
   |
   v
Playwright MCP Server
   |
   v
Browser
   |
   v
Web Application
```

AI Agent dapat:

1. Meminta informasi halaman.
2. Mengidentifikasi elemen UI.
3. Memilih tindakan.
4. Menjalankan tindakan melalui browser.
5. Membaca hasilnya.
6. Menentukan langkah selanjutnya.

Berbeda dengan test script biasa, agent dapat menentukan tindakan berikutnya berdasarkan hasil interaksi sebelumnya.

---

# 9. Prompt untuk AI Persona Agent

Berikut contoh prompt yang dapat digunakan sebagai dasar implementasi.

```text
# ROLE

You are an AI UX Testing Agent.

Your task is to simulate a real application user
based on the provided persona and scenario.

# PERSONA

Role: Pipeline Developer

Experience:
- Advanced technical knowledge
- Beginner in this application

Characteristics:
- Understands ETL concepts
- Has experience with software applications
- Has never used this application before

# OBJECTIVE

Create an ETL pipeline containing:
- Collector
- Parser
- Distributor

# RULES

1. Interact with the application through the browser.
2. Do not read application source code.
3. Do not read application documentation.
4. Do not assume where a feature is located.
5. Use visible UI information to make decisions.
6. Do not invent successful interactions.
7. If you encounter an obstacle, record it.
8. Capture screenshots at important stages.
9. Do not bypass application permissions.
10. Stop if an action could cause destructive
    or unintended changes.

# UX OBSERVATION

During the interaction, observe:

- Navigation clarity
- Terminology
- Button labels
- Form usability
- Information hierarchy
- Feedback messages
- Error handling
- Number of steps required

# OUTPUT

Provide:

1. Task completion status.
2. Actual steps performed.
3. Confusing interactions.
4. UX problems encountered.
5. Screenshots and supporting evidence.
6. Suggestions for improvement.

Do not claim that the application is difficult
or confusing without supporting evidence.
```

Catatan: persona harus dikonfigurasi secara eksplisit. Jangan meminta AI berpura-pura memiliki pengalaman manusia yang tidak dimilikinya. Gunakan karakteristik yang dapat diamati dan diuji.

---

# 10. UX Evaluation Framework

Setelah Persona Agent menyelesaikan skenario, hasilnya dianalisis menggunakan UX Evaluator.

Salah satu pendekatan yang dapat digunakan adalah 10 Usability Heuristics dari Jakob Nielsen.

| No. | Heuristic | Penjelasan |
|---|---|---|
| 1 | Visibility of System Status | Sistem memberikan informasi kondisi yang jelas |
| 2 | Match Between System and Real World | Istilah sesuai pemahaman pengguna |
| 3 | User Control and Freedom | Pengguna dapat membatalkan atau kembali |
| 4 | Consistency and Standards | Pola UI konsisten |
| 5 | Error Prevention | Sistem mencegah kesalahan |
| 6 | Recognition Rather Than Recall | Pengguna tidak harus mengingat terlalu banyak |
| 7 | Flexibility and Efficiency | Workflow efisien |
| 8 | Aesthetic and Minimalist Design | Informasi tidak berlebihan |
| 9 | Help Users Recognize and Recover from Errors | Pesan error membantu pemulihan |
| 10 | Help and Documentation | Bantuan mudah ditemukan |

Referensi:

https://www.nngroup.com/articles/ten-usability-heuristics/

## 10.1 Contoh Evaluasi

Temuan:

Pengguna tidak mengetahui apakah pipeline sudah berhasil disimpan karena tidak ada notifikasi atau perubahan status yang terlihat.

Evaluasi:

| Parameter | Hasil |
|---|---|
| Heuristic | Visibility of System Status |
| Severity | Major |
| Evidence | Screenshot setelah klik Save |
| Impact | User tidak yakin apakah perubahan tersimpan |
| Recommendation | Tambahkan success notification dan status penyimpanan |

## 10.2 Severity Classification

Gunakan klasifikasi berikut:

| Severity | Definisi |
|---|---|
| Critical | Menghambat penyelesaian task atau berisiko menyebabkan tindakan serius |
| Major | Mengganggu workflow secara signifikan |
| Moderate | Menyebabkan kebingungan atau langkah tambahan |
| Minor | Masalah kecil yang tidak banyak memengaruhi task |
| Observation | Catatan atau peluang perbaikan |

Severity harus mempertimbangkan dampak terhadap pengguna, frekuensi kemunculan, dan kemampuan untuk melakukan workaround.

---

# 11. Multi-Persona UX Testing

Salah satu kelebihan pendekatan ini adalah kemampuan menguji aplikasi melalui beberapa perspektif.

Contoh pengujian:

| Scenario | Developer | Operator | Manager |
|---|---|---|---|
| Create Pipeline | Primary | - | - |
| Execute Pipeline | Primary | Primary | - |
| Monitor Execution | Secondary | Primary | Primary |
| View Dashboard | Secondary | Primary | Primary |
| Review Reports | - | Secondary | Primary |

Setiap persona memiliki task dan kriteria keberhasilan masing-masing.

## 11.1 Perbandingan Hasil

Contoh hasil simulasi:

| Temuan | Developer | Operator | Manager |
|---|---|---|---|
| Navigasi pipeline | Mudah | Mudah | Membingungkan |
| Status eksekusi | Jelas | Jelas | Kurang jelas |
| Informasi error | Cukup | Kurang | Tidak relevan |
| Dashboard | Cukup | Baik | Kurang informatif |

Hasil ini membantu tim menemukan masalah UX yang mungkin tidak terlihat ketika aplikasi hanya diuji menggunakan satu jenis pengguna.

Catatan: hasil dari beberapa persona bukan bukti statistik tentang populasi pengguna. Temuan harus divalidasi melalui usability testing dengan pengguna sebenarnya.

---

# 12. Format UX Testing Report

Setiap pengujian sebaiknya menghasilkan laporan terstruktur.

Contoh:

## UX Testing Report

### A. Test Information

| Field | Value |
|---|---|
| Application | Cakra Workflow Service |
| Persona | Pipeline Developer |
| Scenario | Create ETL Pipeline |
| Browser | Chromium |
| Test Date | 2026-12-14 |
| Result | Completed with UX Findings |

### B. Task Execution

| Step | Activity | Result |
|---|---|---|
| 1 | Open pipeline menu | Success |
| 2 | Create pipeline | Success |
| 3 | Add Collector | Success |
| 4 | Add Parser | Success |
| 5 | Connect nodes | Difficulty |
| 6 | Save pipeline | Success |

### C. UX Findings

**Finding UX-001**

Title: Unclear Node Connection Interaction

- Severity: Major
- Heuristic: Consistency and Standards
- Observation: Pengguna kesulitan memahami cara menghubungkan node.
- Impact: Menambah waktu penyelesaian task.
- Evidence: Screenshot pada tahapan koneksi node.
- Recommendation: Tambahkan visual affordance atau petunjuk interaksi.

### D. Overall Assessment

- Task completion: Completed.
- Navigation: Good.
- Learnability: Moderate.
- Interaction clarity: Needs Improvement.
- Feedback: Good.

### E. Recommendations

1. Perjelas mekanisme koneksi antar-node.
2. Tambahkan petunjuk interaksi.
3. Konsistenkan tampilan konfigurasi node.
4. Lakukan pengujian ulang setelah perbaikan.

---

# 13. Integrasi ke dalam SDLC

AI UX Testing dapat menjadi bagian dari tahapan Quality Engineering.

Contoh workflow:

```mermaid
flowchart TD
    A[Requirement / SRS]
    B[UX Design]
    C[Development]
    D[Functional Testing]
    E[AI Persona UX Testing]
    F[UX Evaluation]
    G[Human Review]
    H[Improvement]
    I[Release]

    A --> B
    B --> C
    C --> D
    D --> E
    E --> F
    F --> G
    G --> H
    H --> D
    G --> I
```

## 13.1 Hubungan dengan SDD

Dalam Spec Driven Development, sumber pengujian UX dapat berasal dari:

| Artifact | Kontribusi |
|---|---|
| SRS | Functional requirements |
| PRD | User goals dan product expectations |
| User Stories | User tasks |
| UI/UX Design | UI structure dan interaction patterns |
| Test Cases | Functional validation |
| Persona Definition | Simulasi karakteristik pengguna |
| UX Testing Scenario | User journey simulation |

Dengan demikian, AI UX Testing tidak harus dibuat dari nol setiap kali aplikasi berubah.

Persona dan skenario dapat menjadi artifact yang dipelihara bersama dokumentasi project.

---

# 14. Keamanan dan Batasan

Implementasi AI UX Testing harus memperhatikan aspek keamanan.

## 14.1 Test Environment

Prioritaskan penggunaan:

- Development environment.
- Staging environment.
- Dedicated testing account.
- Dummy data.

Hindari menggunakan production account atau data pelanggan.

## 14.2 Credential Management

Jangan memasukkan username dan password ke dalam prompt yang dikirim ke model AI.

Gunakan environment variables atau secret management.

## 14.3 Browser Permissions

Batasi kemampuan agent sesuai kebutuhan.

Contoh:

- Tidak boleh menghapus data penting.
- Tidak boleh mengubah konfigurasi production.
- Tidak boleh melakukan transaksi.
- Tidak boleh mengakses halaman di luar scope.
- Tidak boleh mengubah permission pengguna lain.

## 14.4 Evaluasi AI

Hasil evaluasi AI bersifat indikatif.

AI dapat:

- Salah menginterpretasikan desain.
- Tidak menyadari konteks bisnis.
- Menghasilkan rekomendasi yang tidak relevan.
- Mengalami inkonsistensi antar-run.
- Melewatkan masalah visual tertentu.

Karena itu, temuan perlu ditinjau oleh QA, UX Designer, atau pemilik produk.

---

# 15. Roadmap Implementasi

Disarankan implementasi dilakukan secara bertahap.

## Phase 1 — Proof of Concept

Tujuan: membuktikan AI dapat menggunakan browser dan menyelesaikan task.

Aktivitas:

- Setup Playwright.
- Integrasi AI Agent.
- Menguji satu aplikasi.
- Membuat satu persona.
- Membuat satu skenario.
- Mengumpulkan screenshot dan hasil interaksi.

Deliverables:

- Browser automation berjalan.
- Satu skenario berhasil dijalankan.
- Bukti interaksi tersedia.

## Phase 2 — Persona-Based Testing

Tujuan: menguji aplikasi menggunakan berbagai perspektif pengguna.

Aktivitas:

- Membuat persona library.
- Membuat scenario library.
- Menguji beberapa role.
- Membandingkan hasil pengujian.

Deliverables:

- Persona definitions.
- UX scenarios.
- Multi-persona test results.

## Phase 3 — UX Evaluation

Tujuan: menghasilkan evaluasi UX secara sistematis.

Aktivitas:

- Membuat UX Evaluator Agent.
- Menggunakan heuristic evaluation.
- Menentukan severity.
- Menghubungkan temuan dengan screenshot.
- Menghasilkan laporan Markdown.

Deliverables:

- UX evaluation report.
- UX findings.
- Improvement recommendations.

## Phase 4 — SDLC Integration

Tujuan: mengintegrasikan pengujian UX ke workflow development.

Aktivitas:

- Menghubungkan skenario dengan user stories.
- Menjalankan UX testing setelah deployment ke staging.
- Menghasilkan laporan otomatis.
- Melakukan regression UX testing.
- Menyimpan hasil pengujian per versi aplikasi.

Deliverables:

- Reusable UX testing framework.
- Integration dengan CI/CD.
- Historical UX testing reports.

---

# 16. Rekomendasi Pengembangan Framework

Jika pendekatan ini akan dikembangkan menjadi framework internal, beberapa komponen yang sebaiknya dipisahkan adalah:

```text
ai-ux-testing/
│
├── core/
│   ├── orchestrator/
│   ├── agent-runtime/
│   ├── browser-runtime/
│   └── evidence-collector/
│
├── definitions/
│   ├── personas/
│   ├── scenarios/
│   └── evaluation-rules/
│
├── agents/
│   ├── persona-agent/
│   └── ux-evaluator/
│
├── integrations/
│   ├── playwright/
│   ├── mcp/
│   └── reporting/
│
├── reports/
│
└── documentation/
```

Prinsip desain:

1. Persona tidak terikat pada satu aplikasi.
2. Scenario dapat digunakan ulang.
3. Browser runtime dapat diganti atau dikembangkan.
4. Evaluator terpisah dari Persona Agent.
5. Evidence harus dapat ditelusuri.
6. Hasil pengujian harus dapat dibandingkan antarversi aplikasi.

Dengan pemisahan ini, framework dapat digunakan untuk menguji berbagai aplikasi internal tanpa harus membuat sistem pengujian baru untuk setiap aplikasi.

---

# 17. Referensi dan Bahan Kajian

| Referensi | Kegunaan |
|---|---|
| https://playwright.dev/ | Dokumentasi Playwright |
| https://github.com/microsoft/playwright-mcp | Browser automation melalui MCP |
| https://www.nngroup.com/articles/ten-usability-heuristics/ | UX heuristic evaluation |
| https://www.nngroup.com/articles/persona/ | Konsep user persona |
| https://www.nngroup.com/articles/usability-testing-101/ | Dasar usability testing |

---

# 18. Kesimpulan

AI-Powered UX Testing membuka pendekatan baru dalam pengujian aplikasi.

Dengan menggabungkan AI Agent, persona definition, user journey, dan Playwright, aplikasi dapat diuji dari perspektif berbagai jenis pengguna.

Perbedaan utamanya dengan automated testing konvensional adalah AI tidak hanya menjalankan langkah yang sudah ditentukan, tetapi juga dapat menginterpretasikan kondisi UI dan menentukan tindakan selanjutnya berdasarkan konteks.

Pendekatan yang direkomendasikan:

- Playwright sebagai browser automation layer.
- AI Persona Agent sebagai simulated user.
- UX Evaluator Agent sebagai evaluator.
- UX Testing Orchestrator sebagai pengatur proses.
- Evidence Collector sebagai pengumpul bukti.
- Human Reviewer sebagai validator hasil.

**Target akhirnya bukan menggantikan usability testing dengan manusia, melainkan memperluas kemampuan QA untuk menemukan potensi masalah UX lebih awal, lebih konsisten, dan dengan cakupan persona yang lebih beragam.**
