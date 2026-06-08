# Interview Simulator

A Python-based interview simulator that creates customized interview questions
from a job title, job description, and resume. It lets users practice answers,
move between questions, receive scores, and get improvement tips.

The project includes both a command-line version and a Jupyter Notebook GUI
version.

## Features

- Generate interview questions from job title, job description, and resume text.
- Ask technical, behavioral, HR/role-fit, or balanced interview questions.
- Upload resumes in `.txt`, `.md`, `.csv`, `.docx`, and `.pdf` formats.
- Extract text from `.docx` resumes using Python standard libraries.
- Extract text from normal text-based PDFs using `pypdf`.
- Navigate questions with Previous and Next buttons.
- Save and review answers.
- Score answers out of 10.
- Show scoring breakdown for relevance, structure, impact, and clarity.
- Detect important job-description keywords.
- Identify possible resume gaps.
- Give personalized tips to improve answers.
- Save the final interview report as a `.txt` file.

## Project Files

```text
interv/
|-- interview_simulator.py          # Command-line interview simulator
|-- interview_simulator_gui.ipynb   # Jupyter Notebook GUI version
|-- requirements.txt                # Python packages for PDF/Jupyter support
|-- .gitignore                      # Files ignored by Git
`-- README.md                       # Project documentation
```

## Requirements

- Python 3.9 or newer
- Jupyter Notebook or JupyterLab for the GUI notebook
- `pypdf` for PDF resume extraction

Tkinter is used for the GUI and is included with most standard Python
installations.

## Installation

Clone the repository:

```bash
git clone <your-repository-url>
cd interv
```

Install dependencies:

```bash
python -m pip install -r requirements.txt
```

## How To Run

### Command-Line Version

```bash
python interview_simulator.py
```

On Windows, you can also run:

```bash
py interview_simulator.py
```

### GUI Notebook Version

```bash
jupyter notebook interview_simulator_gui.ipynb
```

Then run all notebook cells from top to bottom. A Tkinter window will open for the interview
simulator.

The command-line version and notebook GUI both support role-based question
generation, resume text extraction, answer scoring, feedback tips, keyword gap
detection, and final report saving. The GUI adds visual navigation with a
sidebar and buttons.

## Resume Upload Support

Supported formats:

- `.txt`
- `.md`
- `.csv`
- `.docx`
- `.pdf`

PDF extraction works for text-based PDFs. Scanned image-only PDFs may not
extract correctly unless OCR is applied first.

## How It Works

1. The user enters a job title.
2. The user pastes a job description.
3. The user pastes or uploads a resume.
4. The app extracts important keywords from the job description and resume.
5. The app generates interview questions based on the selected interview mode.
6. The user answers each question.
7. The app scores answers and gives improvement tips.
8. A final report shows overall score, strengths, gaps, and suggestions.

## Interview Modes

- **Balanced**: Mix of technical, behavioral, and role-fit questions.
- **Technical**: Focuses on architecture, debugging, testing, edge cases,
  performance, and project implementation.
- **Behavioral**: Focuses on teamwork, conflict, feedback, learning, and
  problem-solving examples.
- **HR / Role Fit**: Focuses on motivation, role match, strengths, and career
  readiness.

## Scoring Criteria

Each answer is scored using simple rule-based heuristics:

- **Relevance**: How well the answer matches the question and role keywords.
- **Structure**: Whether the answer has enough detail and organization.
- **Impact**: Whether the answer includes action words and measurable results.
- **Clarity**: Whether the answer is understandable and concise.

## Limitations

This project does not use a paid AI API by default. Question generation and
scoring are based on keyword extraction and rule-based logic.

For more advanced behavior, the project can be extended with:

- OpenAI API or another AI model
- Web search APIs
- OCR for scanned PDF resumes
- Speech-to-text for spoken interview practice
- Database storage for interview history

## Future Improvements

- Add voice-based interview practice.
- Export final report as PDF.
- Add difficulty levels.
- Add company-specific interview preparation.
- Add coding-round question support.
- Save previous interview sessions.

## License

This project is for learning and practice. Add your preferred license before
publishing it publicly.
