# TransfoMind — Transformer NLP Sentiment Analyzer

TransfoMind is a web-based Natural Language Processing (NLP) project that analyzes English text and predicts whether its sentiment is **Positive** or **Negative**. It uses a pre-trained DistilBERT Transformer model from Hugging Face.

## Features

- Simple web interface for entering text and viewing sentiment predictions.
- Positive/Negative sentiment classification.
- Displays the model's confidence score.
- Python backend built with FastAPI.
- HTML, CSS, and JavaScript frontend.
- Uses GPU acceleration when CUDA is available; otherwise, it runs on the CPU.
- Includes additional NLP learning materials and notebooks in the `nlp/` folder.

## Technology Stack

| Component | Technology |
|---|---|
| Programming language | Python |
| Backend/API | FastAPI, Uvicorn |
| NLP model | DistilBERT |
| Model library | Hugging Face Transformers |
| Frontend | HTML, CSS, JavaScript |
| Deep learning | PyTorch |

## Project Structure

```text
Transformer_NLP_Project/
├── app.py                  # FastAPI application and sentiment prediction
├── requirements.txt        # Python dependencies
├── run.bat                 # Windows setup and launch script
├── README.md               # Project documentation
├── static/
│   ├── index.html          # Web page
│   ├── style.css           # Page styling
│   └── script.js           # Frontend behavior and API calls
├── nlp/                    # NLP notebooks, scripts, datasets, and slides
├── 1.jpeg
├── 2.jpeg
└── 3.jpeg
```

## Requirements

- Windows, macOS, or Linux.
- Python 3.10 or 3.11 (64-bit recommended).
- Internet connection for installing dependencies and downloading the model the first time.
- No GPU is required; CPU inference is supported.

## Run the Project in Visual Studio Code

### 1. Extract and open the project

1. Extract `Transformer_NLP_Project.zip`.
2. Open Visual Studio Code.
3. Select **File → Open Folder**.
4. Choose the extracted `Transformer_NLP_Project` folder.

### 2. Open the VS Code terminal

Select **Terminal → New Terminal**. Make sure the terminal is in the project root—the folder containing `app.py` and `requirements.txt`.

### 3. Create a virtual environment

**Windows (PowerShell):**

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
```

If PowerShell blocks activation, you can use Command Prompt instead:

```bat
.venv\Scripts\activate.bat
```

**macOS/Linux:**

```bash
python3 -m venv .venv
source .venv/bin/activate
```

### 4. Install dependencies

```bash
python -m pip install --upgrade pip
pip install -r requirements.txt
```

### 5. Start the application

```bash
python -m uvicorn app:app --host 127.0.0.1 --port 8000
```

### 6. Open the web application

Open this address in your browser:

**http://127.0.0.1:8000**

Keep the VS Code terminal running while using the application. To stop the server, press `Ctrl+C` in the terminal.

### Windows quick start

You can also double-click `run.bat` from File Explorer. It creates a virtual environment if needed, installs the requirements, and starts the application.

## How It Works

1. The user enters English text in the web interface.
2. The frontend sends the text to the FastAPI backend.
3. The backend passes the text to the Hugging Face sentiment-analysis pipeline.
4. The DistilBERT model predicts a sentiment label and confidence score.
5. The API returns the result, and the frontend displays it.

The model used by this project is:

`distilbert/distilbert-base-uncased-finetuned-sst-2-english`

## API Endpoints

| Method | Endpoint | Description |
|---|---|---|
| GET | `/` | Opens the web application |
| GET | `/api/health` | Returns API status and model name |
| POST | `/api/analyze` | Predicts the sentiment of submitted text |

### Example API request

Send a POST request to `http://127.0.0.1:8000/api/analyze` with JSON:

```json
{
  "text": "I really enjoyed this experience!"
}
```

### Example API response

```json
{
  "sentiment": "Positive",
  "label": "POSITIVE",
  "confidence": 99.8,
  "model": "distilbert/distilbert-base-uncased-finetuned-sst-2-english",
  "text": "I really enjoyed this experience!"
}
```

The confidence value shown above is an example; actual predictions may differ.

Interactive API documentation is available at:

**http://127.0.0.1:8000/docs**

## Additional NLP Materials

The `nlp/` directory contains supplementary course/project materials, including notebooks and scripts covering topics such as:

- Bag of Words
- Word2Vec
- Tokenization
- Hugging Face Transformers
- Text classification with language models
- Web scraping and HTML parsing
- ChatGPT and assistant API examples

These are supplementary learning resources; the main web application is started using `app.py`.

## Important Notes and Limitations

- On the first run, Hugging Face downloads the model files. This may take some time and requires an internet connection.
- The model is intended for **English positive/negative sentiment classification**.
- It does not provide a separate Neutral category.
- Results may be less reliable for sarcasm, mixed opinions, ambiguous text, or languages other than English.
- The first prediction can take longer while the model loads into memory.
- The API accepts text between 2 and 5,000 characters. The model inference call truncates input to a maximum of 512 tokens.
- CPU execution is supported, although it may be slower than GPU execution.

## Troubleshooting

**`python` is not recognized**

Install Python and enable **Add Python to PATH** during installation. Restart VS Code after installing.

**The application cannot find a package**

Activate the virtual environment and run:

```bash
pip install -r requirements.txt
```

**The model does not download**

Check your internet connection and try starting the application again. The model is downloaded from Hugging Face.

**Port 8000 is already in use**

Run the server on another port:

```bash
python -m uvicorn app:app --host 127.0.0.1 --port 8001
```

Then open `http://127.0.0.1:8001`.

---

## License

No license information is specified in the supplied project files. Add a license before distributing or reusing the project publicly.
