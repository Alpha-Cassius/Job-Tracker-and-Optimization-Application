# Application Tracking and Optimization System 🚀

A comprehensive, AI-powered desktop application built with Python and web technologies to supercharge your job search process. 

## ✨ Features

- **📊 Dashboard Overview**: Visualize your job hunt progress with stats for total applications, interviews, offers, and rejections.
- **💼 Job Tracker (CRUD)**: Easily track job applications, manage statuses, save salary details, and keep organized notes.
- **🪄 AI Resume Optimizer**: Paste a job description and your current resume. The local AI (`gemma3:4b`) analyzes them, returns a match percentage, highlights missing keywords, and gives actionable bullet points on how to improve.
- **📝 AI Cover Letter Generator**: With one click, draft a tailored cover letter customized perfectly to the job description and your background.
- **🏗️ AI Resume Builder**: Export your messy LinkedIn profile to text, paste it in, and watch the AI format it into a pristine, impact-driven, executive-level Markdown resume.

## 🛠️ Technology Stack
- **Backend**: Python, [Eel](https://github.com/python-eel/Eel) (Desktop App framework)
- **Frontend**: HTML5, Vanilla JavaScript, Tailwind CSS (via CDN)
- **AI Integration**: Local LLM (`gemma3:4b`) powered by [Ollama](https://ollama.com/)
- **Data Persistence**: Local JSON storage (`data.json`)

## 🚀 Getting Started

### Prerequisites
1. **Python 3.x**
2. **Ollama**: Download and install from [ollama.com](https://ollama.com/)

### Installation
1. Clone this repository or download the folder.
2. Install the required Python dependencies:
   ```bash
   pip install -r requirements.txt
   ```
3. Start your local Ollama instance and pull the model:
   ```bash
   ollama run gemma3:4b
   ```

### Running the App
Navigate to the project directory and run:
```bash
python main.py
```
A new desktop window will launch your personal application tracker!

## 🔒 Privacy First
Since this uses **Ollama**, all resume analysis, cover letter generation, and profile building happens **100% locally** on your machine. Your personal data is never sent to a cloud provider!

---
Made with 💖 by Vaibhav Pandey.
