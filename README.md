# AI-Powered Job Search Assistant 🤖

An intelligent automation tool that helps you find and apply for jobs using AI. This project automates job searches, application processes, and tracks your applications.

[![Python Version](https://img.shields.io/badge/python-3.13+-blue.svg)](https://www.python.org/downloads/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

## ✨ Features

- **Resume Parsing**: Reads your resume in Markdown format
- **Job Search**: Finds relevant job postings based on your profile
- **Auto-Application**: Automatically applies to matching positions
- **Application Tracking**: Saves applied jobs to a CSV file
- **Multi-Platform**: Works with various job boards and company career pages
- **Customizable**: Easy to configure search criteria and target companies

## 🚀 Quick Start
### Prerequisites

- Python 3.13 or higher
- Google Chrome browser
- OpenAI API key
- [UV](https://github.com/astral-sh/uv) - Python package manager (recommended)

### Installation

1. Clone the repository:
   ```bash
   git clone https://github.com/TheoOliveira/find_me_a_job.git
   cd find_me_a_job
   ```

2. Install UV (if not already installed):
   ```bash
   curl -LsSf https://astral.sh/uv/install.sh | sh
   ```

3. Set up the environment and install dependencies:
   ```bash
   # Create and activate a virtual environment
   uv venv
   source .venv/bin/activate  # On Windows: .venv\Scripts\activate
   
   # Install the package in development mode with all dependencies
   uv pip install -e ".[dev]"
   ```

4. Create a `.env` file with your OpenAI API key:
   ```env
   OPENAI_API_KEY=your-api-key-here
   ```

## 🛠 Usage
1. **Prepare Your Resume**
   - Create a `resume.md` file in the project root with your resume in Markdown format.
   - See `resume.md` for an example format.

2. **Configure Your Search**
   Edit the `ground_task` in `main.py` to customize your job search:
   ```python
   ground_task = (
       'You are a professional job finder. '
       '1. Read my cv with read_cv\n'
       '2. Find Frontend Developer for remote positions for Mid to Senior level\n'
       '3. Save them to a file\n'
       '4. Search at any company or sites that has remote jobs\n'
   )
   ```

3. **Run the Job Search**
   ```bash
   python main.py
   ```

## 📁 Project Structure

```
find_me_a_job/
├── .env.example          # Example environment variables
├── .gitignore            # Git ignore file
├── main.py               # Main application code
├── pyproject.toml        # Project dependencies
├── README.md             # This file
└── resume.md             # Your resume in Markdown format
```

## 🔧 Configuration

### Environment Variables

| Variable          | Description                           | Required |
|-------------------|---------------------------------------|----------|
| `OPENAI_API_KEY` | Your OpenAI API key                   | Yes      |

### Customizing Job Search

Modify the `ground_task` in `main.py` to change search parameters:
- Job title
- Experience level
- Location preferences
- Target companies
- Application preferences

## 🤖 How It Works

1. The AI reads your resume to understand your skills and experience
2. It searches for relevant job postings based on your criteria
3. For each matching job, it can:
   - Save the job details
   - Auto-fill application forms
   - Submit applications
   - Track application status

## 📝 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🙏 Acknowledgments

- Built with [browser-use](https://github.com/your-org/browser-use)
- Uses OpenAI's GPT models for natural language understanding
- Inspired by the need for more efficient job searching