# Langchain
My hands-on journey learning LangChain and Generative AI from scratch—covering data ingestion, text splitters, embeddings, and vector databases.

# Learning LangChain from Scratch

Welcome to my LangChain learning repository! I am documenting my journey as I learn Generative AI and LangChain concepts from the ground up. Feel free to explore, download, and run these notebooks if you are also starting out.

---

## 📚 What I've Learned So Far

This repository contains beginner-friendly Jupyter Notebooks covering the basics:

1. **Data Ingestion & Text Splitting (`1.Langchain/3.2Dataingestion`)**
   * Loading data from different file formats like PDFs (`sample.pdf`, `mysample.pdf`) and text files (`speech.txt`).
   * Breaking large documents into smaller chunks using Text Splitters, HTML Splitters, and Recursive JSON Splitters.

2. **Embeddings (`1.Langchain/3.3Embeddings`)**
   * Converting text into numerical vectors using **Hugging Face** models.
   * Running local embedding models using **Ollama**.

3. **Storing into Vector Databases (`1.Langchain/3.4StoringintoDB`)**
   * Saving and querying vector embeddings locally using **ChromaDB** and **FAISS**.

---

## 🚀 How to Download and Run These Notebooks

If you want to run these examples on your own computer, follow these simple steps:

### 1. Prerequisites
* **Python 3.10** installed on your machine *(this is the version used to build and test these notebooks)*.
* **Git** (or you can simply download the repository as a ZIP file from GitHub).
* *(Optional)* **[Ollama](https://ollama.com)** installed locally if you want to test the `ollamaembeddings.ipynb` notebook.

### 2. Download the Repository
Clone the repo using your terminal:
```bash
git clone <your-repository-url>
cd <your-repository-folder>
```
*(Alternatively, click the green **Code** button at the top of this page and select **Download ZIP**, then extract it).*

### 3. Create a Virtual Environment
Set up an isolated Python 3.10 environment so packages don't conflict with your system:

**Windows:**
```bash
py -3.10 -m venv venv
venv\Scripts\activate
```

**macOS / Linux:**
```bash
python3.10 -m venv venv
source venv/bin/activate
```

### 4. Install Required Libraries
Install all the dependencies listed in `requirements.txt`:
```bash
pip install -r requirements.txt
```

### 5. Set Up Environment Variables
1. Create a file named `.env` in the main folder (if it doesn't exist).
2. Add any required API keys inside it (for example, your Hugging Face token):
   ```env
   HF_TOKEN="your_huggingface_token_here"
   ```

### 6. Open and Run the Notebooks
* **In VS Code (Recommended):**
  1. Open the downloaded folder in VS Code.
  2. Install the **Python** and **Jupyter** extensions if you haven't already.
  3. Open any `.ipynb` file, select the `venv` environment as your kernel in the top-right corner, and run the cells!

* **In Your Browser:**
  Run the following command in your terminal to launch Jupyter:
  ```bash
  jupyter notebook
  ```

---

Happy Learning! 🚀
