# 🔬 Massive AI Research-to-PDF Pipeline (8000 Tokens)

A powerful **n8n workflow** designed to generate exhaustive, professional-grade research papers. Unlike standard automations, this pipeline is optimized for maximum output, leveraging an **8,000-token limit** to produce semi-book-length academic documents.

---

## 🇮🇷 راهنمای فارسی (Persian)
این یک اتوماسیون پیشرفته در n8n است که برای تولید تحقیق‌های علمی بسیار حجیم تنظیم شده است. با استفاده از سقف خروجی ۸۰۰۰ توکن، این ابزار گزارش‌های مفصل و چند‌صفحه‌ای را تولید کرده، به PDF تبدیل می‌کند و از طریق جیمیل برای شما ارسال می‌کند.

---

## 🚀 Key Features
* **High-Volume Output:** Configured with **8,000 Max Tokens** for deep, exhaustive research (2,000-4,000+ words per run).
* **Advanced Structuring:** Automatically expands a single topic into 5 complex sub-sections.
* **Academic Formatting:** Uses a custom HTML/CSS template to generate professional PDF layouts.
* **Data Sanitization:** Includes custom JavaScript nodes to clean LLM responses and handle JSON parsing errors.
* **Automated Delivery:** Fully integrated with Gmail API for instant document delivery.



## 🛠 Setup & Installation
1. **Download** the `workflowsai_research_to_pdf_email.json` file.
2. **Import** it into your n8n instance.
3. **Configure Credentials:**
   - **OpenAI API:** For content generation (GPT-4o-mini).
   - **PDF Generator API:** For high-quality PDF rendering.
   - **Gmail OAuth2:** For automated email delivery.
4. **Trigger:** Send your research topic via the Chat Trigger and wait for the PDF in your inbox!

## 📄 License
This project is licensed under the MIT License.
