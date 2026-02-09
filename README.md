# 🔬 Massive AI Research-to-PDF Pipeline (8000 Tokens)

An end-to-end **AI-powered academic research automation pipeline** built with **n8n**.  
This workflow transforms a single research topic into a **structured, long-form academic document** and delivers it as a **professional PDF**, fully automated.

Unlike lightweight AI automations, this pipeline is explicitly optimized for **high-volume generation**, leveraging an **8,000-token output limit** to produce **semi-book-length research reports** suitable for serious academic exploration.

---

## 🇮🇷 راهنمای فارسی (Persian)
این مخزن شامل یک گردش‌کار پیشرفته در n8n است که از مدل‌های زبانی بزرگ برای تولید تحقیقات علمی بسیار حجیم استفاده می‌کند. این اتوماسیون، یک موضوع تحقیقاتی را دریافت کرده، آن را به بخش‌های ساختاریافته گسترش می‌دهد، خروجی را به‌صورت PDF حرفه‌ای تولید می‌کند و در نهایت فایل را از طریق جیمیل ارسال می‌نماید.

---

## 🔁 Workflow Overview

1. The user submits a research topic via an **n8n Chat Trigger**
2. A first LLM expands the topic into **five structured subtopics**
3. A second LLM generates a **long-form academic research document**
4. **Custom JavaScript nodes** sanitize, validate, and parse JSON outputs
5. The content is rendered using **HTML/CSS** and converted into a **styled PDF**
6. The final document is **automatically delivered via Gmail API**

---

## 🚀 Key Features

- **High-Volume Research Generation**  
  Configured for **8,000 max tokens**, enabling deep, exhaustive research outputs (2,000–4,000+ words per run)

- **Automated Academic Structuring**  
  Automatically decomposes a topic into **five specialized sub-sections** for systematic analysis

- **Professional PDF Output**  
  Uses a custom **HTML/CSS template** to produce clean, publication-ready PDF documents

- **Robust Data Sanitization**  
  Includes **custom JavaScript nodes** to clean LLM responses and safely handle JSON parsing errors

- **End-to-End Automation**  
  Fully integrated with **Gmail API** for instant, hands-free delivery of final research reports

---

## 🛠 Setup & Installation

1. **Download** the `workflowsai_research_to_pdf_email.json` file  
2. **Import** it into your n8n instance  
3. **Configure Credentials:**
   - **OpenAI API** – for content generation (GPT-4o-mini)
   - **PDF Generator API** – for high-quality PDF rendering
   - **Gmail OAuth2** – for automated email delivery
4. **Run the workflow:**  
   Send a research topic through the Chat Trigger and receive the generated PDF in your inbox

---

## 👤 Intended Users

- Academic researchers
- Graduate and PhD students
- Research assistants
- AI automation and DevOps engineers
- Anyone working with long-form research synthesis

---

## ⚠️ Notes & Limitations

- This workflow is optimized for **large token outputs** and may incur higher API costs  
- Designed for **research synthesis and structuring**, not citation verification or peer review  
- Best suited for exploratory and draft-stage academic research

---

## 📄 License

This project is licensed under the **MIT License**.
