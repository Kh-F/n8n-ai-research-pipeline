# 🔬 AI Research-to-PDF Pipeline (n8n)

An advanced n8n workflow that automates the entire academic research process: from topic brainstorming to generating a 3,000-word report and delivering a styled PDF via Gmail.

---

## 🇮🇷 راهنمای فارسی (Persian)
این یک اتوماسیون هوشمند در n8n است که یک موضوع تحقیق را از شما می‌گیرد، آن را به زیربخش‌های تخصصی تقسیم کرده و یک گزارش کامل (بیش از ۲۰۰۰ کلمه) تولید می‌کند. در نهایت فایل را به صورت PDF به ایمیل شما ارسال می‌کند.

---

## 🚀 How it Works
1. **Topic Expansion:** GPT-4o-mini breaks down the input into 5 research subtopics.
2. **Massive Generation:** Generates comprehensive academic content for each section.
3. **HTML Templating:** Formats the content into a professional document using CSS.
4. **PDF Conversion:** Converts the HTML to a high-quality PDF.
5. **Email Delivery:** Sends the final document via Gmail API.



## 🛠 Setup
1. Download the `workflowsai_research_to_pdf_email.json` file from this repo.
2. Import it into your **n8n** instance.
3. Configure credentials for:
   - **OpenAI** (GPT-4o-mini)
   - **PDF Generator API**
   - **Gmail OAuth2**
4. Run the workflow and start a chat!

## 📄 License
This project is under the MIT License.
