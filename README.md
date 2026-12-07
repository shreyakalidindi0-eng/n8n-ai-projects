# AI Automation Projects – Shreya Sree Kalidindi

No-code AI automation projects built with **n8n**, **Google Gemini**, **Google Sheets** and **Data Studio**. Each project turns messy, manual work into a structured, automated process.

---

## 1. AI Customer Review Analyser

**Tools:** n8n · Google Gemini · Google Sheets · Data Studio

### The problem
Customer reviews contain valuable feedback, but reading and categorising them by hand is slow and inconsistent. A star rating alone also hides what customers are actually unhappy about.

### How it works
1. Customer reviews are stored in a Google Sheet.
2. n8n sends each unanalysed review to Google Gemini, which tags its **sentiment**, **main theme** and **key issue**.
3. n8n writes the results back into the same row. New reviews are analysed automatically within about a minute.
4. A Data Studio dashboard reads the sheet and shows the findings.

### Key insight
The dashboard showed that **31% of reviews were negative despite a 4.13 average rating**, with **Fit & Size** as the leading complaint. This was a problem the average rating alone would have hidden.

### Built for reliability
- Rate-limited processing, so the AI service is not overloaded
- Automatic retries if a request fails
- A resumable workflow that only processes reviews not yet analysed

### Screenshots
![n8n workflow](review-analyzer/review-analyzer-workflow.png)

▶️ **Video walkthrough:** https://drive.google.com/file/d/1VaHMR2-7ziTnrr4HFDayNwRxdxIaOsJ0/view?usp=sharing

---

## 2. AI Job Application Tracker

**Tools:** n8n · Google Gemini · Google Sheets

### The problem
When applying for many jobs, recording the key details of each advert by hand takes time and is easy to get wrong.

### How it works
1. A job advert is pasted into the workflow.
2. Google Gemini extracts 7 key fields: company, role, location, salary, contract type, visa sponsorship and security clearance.
3. n8n adds the results as a new row in a Google Sheet tracker.

### Design choice: no guessing
I designed extraction rules so the AI returns **"Not mentioned"** when a detail is missing from the advert, instead of guessing. I tested it on real adverts, including cases with and without salary, visa and clearance information.

### Screenshots
![n8n workflow](job-tracker/job-tracker-workflow.png)

▶️ **Video walkthrough:** https://drive.google.com/file/d/1hTW-cVicTa5AALNDaBfKROz9XY3iJodN/view?usp=sharing

---

## What I learned
- How to connect AI models to everyday tools to automate real tasks
- Why AI outputs need clear rules and testing before they can be trusted
- How to design workflows that are reliable, not just functional

📩 Connect with me on [LinkedIn](https://www.linkedin.com/in/shreyakalidindi)
