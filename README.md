# mini-rag

This is a minimal implementation of the RAG model for question answering.

## Requirements

- Python 3.8 or later

## Install Python using MiniConda

1. Download and install MiniConda from [here](https://docs.conda.io/en/latest/miniconda.html)

2. Create a new environment using the following command:

```bash
conda create -n mini-rag python=3.8
```

## installation

### install the require packages;

```bash
pip install -r requirments.txt
```

### setup the environment variables

```bash
cp .env.example .env
```

set your environment variables in the .env file.Like 'OPENAI_API_KEY'value.

## Run the fast api server

```bash
uvicorn main:app --reload --host 0.0.0.0 --port 5000
```
