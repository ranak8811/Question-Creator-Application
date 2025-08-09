# Interview Question Creator

## Project Overview

The Interview Question Creator is a powerful web application designed to help coders and programmers prepare for their technical interviews and coding tests. This tool generates practice questions and answers based on PDF documents you upload, leveraging the capabilities of Google Gemini's large language models. It's an excellent resource for anyone looking to solidify their understanding of technical concepts from documentation or study materials.

## Features

- **PDF Document Processing**: Upload PDF files containing coding materials, documentation, or study notes.
- **AI-Powered Question Generation**: Automatically generates relevant interview questions based on the content of your uploaded PDFs using the `gemini-1.5-flash` model.
- **Contextual Answer Generation**: Provides accurate answers to the generated questions by retrieving information directly from the source PDF.
- **CSV Export**: Download the generated questions and answers in a convenient CSV format for offline review.
- **User-Friendly Web Interface**: A simple and intuitive web interface built with FastAPI and Jinja2 templates.

## Screenshot

Here's a glimpse of the application in action:

![Interview Question Creator Web App](static/images/Interview-Question-Creator.png)

## Technologies Used

- **Python**: The core programming language for the backend.
- **FastAPI**: A modern, fast (high-performance) web framework for building APIs with Python 3.7+.
- **LangChain**: A framework for developing applications powered by language models.
- **Google Gemini API**: Utilized for advanced natural language processing, question generation, and answer retrieval (`gemini-1.5-flash` model and `models/embedding-001` for embeddings).
- **Uvicorn**: An ASGI server for running the FastAPI application.
- **Jinja2**: A modern and designer-friendly templating language for Python.
- **PyPDF2 / PyPDFLoader**: For loading and processing PDF documents.
- **FAISS**: For efficient similarity search and clustering of dense vectors (used for vector store).
- **python-dotenv**: For managing environment variables.

## Setup and Installation

Follow these steps to get the project up and running on your local machine.

### Prerequisites

- Python 3.8+
- A Google Gemini API Key. You can obtain one from the [Google AI Studio](https://aistudio.google.com/app/apikey).

### 1. Clone the Repository

```bash
git clone https://github.com/ranak8811/Question-Creator-Application.git
cd Question-Creator-Application
```

### 2. Create a Virtual Environment

It's highly recommended to use a virtual environment to manage project dependencies.

```bash
python -m venv quesEnv
```

### 3. Activate the Virtual Environment

- **On macOS/Linux:**
  ```bash
  source quesEnv/bin/activate
  ```
- **On Windows:**
  ```bash
  .\quesEnv\Scripts\activate
  ```

### 4. Install Dependencies

Install all the required libraries using `pip`:

```bash
pip install -r requirements.txt
```

### 5. Configure Environment Variables

Create a `.env` file in the root directory of the project (if it doesn't already exist) and add your Google Gemini API Key:

```
GEMINI_API_KEY="YOUR_GEMINI_API_KEY_HERE"
```

Replace `"YOUR_GEMINI_API_KEY_HERE"` with your actual Gemini API Key.

## Usage

### Running the Application

Once the setup is complete, you can run the FastAPI application:

```bash
uvicorn app:app --host 0.0.0.0 --port 8080 --reload
```

The `--reload` flag will automatically restart the server when code changes are detected, which is useful for development.

### Accessing the Web Interface

Open your web browser and navigate to:

```
http://127.0.0.1:8080/
```

### How to Use

1.  **Upload PDF**: On the web interface, click "Choose File" and select a PDF document you wish to analyze.
2.  **Generate Q&A**: Click the "Generate Q&A" button. The application will process the PDF, generate questions, and find answers.
3.  **Download CSV**: Once the process is complete, a download button will appear, allowing you to download a CSV file containing all the generated questions and their corresponding answers.

## Contributing

Contributions are welcome! If you have suggestions for improvements or new features, please open an issue or submit a pull request.

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.
