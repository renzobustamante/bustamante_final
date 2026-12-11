Final Project - Renzo Bustamante
CS410 - Text Information Systems.

In this Project we will use Retrieval-Augmente Generation 
This repository demonstrates how to construct a **Retrieval-Augmented Generation (RAG)** agent using **LangGraph** and **Ollama** dedicated to answer Question regarding inter-operability of 3 DOE supercomputers (Frontier, Aurora, El capitan)

*********************** Building Process *****************************************
Code relies on Pyserini, LangGraph and Ollama

Installing Pyserini:

Best instructions to Insall Pyserini are located https://github.com/castorini/pyserini/blob/master/docs/installation.md#pypi-installation-walkthrough . Please follow the Linux section. 


conda create -n pyserini python=3.12 -y
conda activate pyserini

conda install -c conda-forge openjdk=21 maven -y
conda install -c conda-forge pytorch -y
conda install -c pytorch -c conda-forge faiss-cpu=1.16.0 -y

pip install 'pyserini[optional]'

# Needed for multimodal retrieval
pip install git+https://github.com/openai/CLIP.git


Before you continue, please make sure Pyerini is working by testing out this example:

python -m pyserini.search.lucene \
  --index beir-v1.0.0-nfcorpus.flat \
  --topics beir-v1.0.0-nfcorpus-test \
  --output run.beir.bm25-flat.nfcorpus.txt \
  --output-format trec \
  --hits 1000 --bm25 --remove-query

python -m pyserini.eval.trec_eval -c -m ndcg_cut.10 beir-v1.0.0-nfcorpus-test run.beir.bm25-flat.nfcorpus.txt
python -m pyserini.eval.trec_eval -c -m recall.100 beir-v1.0.0-nfcorpus-test run.beir.bm25-flat.nfcorpus.txt
python -m pyserini.eval.trec_eval -c -m recall.1000 beir-v1.0.0-nfcorpus-test run.beir.bm25-flat.nfcorpus.txt

Expected Results:
ndcg_cut_10             all     0.3218
recall_100              all     0.2457
recall_1000             all     0.3704

Once Pyserini is installed we can Install Langgraph RAG Agent with Ollama



First we install the requirements:

   pip install -r requirements.txt

Then we install Ollama 

   Follow the official instructions at https://ollama.com/download/. 
   For example, on linux:


   curl -fsSL https://ollama.com/install.sh | sh
   

Finally we pull the Llama3.2 model (or another model of your choice):

   
   ollama pull llama3.2:3b
   

## Configuration

1. Create a `.env` file in the project root directory.

2. Set the following environment variables in the `.env` file:

   - `PYSERINI_CNAME`: The dataset we want to use to build indexes and retrieve documents (e.g., DATA_final_project)
   - `OLLAMA_MODEL`: llama3.2:3b as default. You can change to the model you pull.
   - `RETRIEVER_K`: set the amount of docs u want to retrieve per query
   - `PYSERINI_K1`: The hyperparameter of bm25
   - `PYSERINI_B`: The hyperparameter of bm25

In this case your .env should be: 

PYSERINI_CNAME=DATA_final_project
OLLAMA_MODEL=llama3.2:3b
RETRIEVER_K=10
PYSERINI_K1=2
PYSERINI_B=0.6


## Usage

The Dataset contains ~120 documents .txt that will be indexed by Pyserini. 

Ensure your dataset is placed under the `data/` directory, then run:

    
   python3 main.py 
   

The agent will prompt you to enter a question. If you encounter an error such as `connection refused`, it means the Ollama service is not running.
Start it manually by running:

   ``` 
   ollama serve
   ```

Then, rerun the command above in a new terminal window.

After you run the code, two new folder will appear:

indexes - Where the indexes for our data will be
processed_corpus - Where our documents will be in json format. 


If successful then you will see: 

Index built successfully at indexes/DATA_final_project
INFO:utils.retriever:PyseriniBM25Retriever ready — index=indexes/DATA_final_project, k=10, k1=2.0, b=0.6
INFO:utils.retriever:BM25 retriever created on indexes/DATA_final_project
INFO:utils.retriever:Full retriever created successfully.
Please enter your question (or type 'exit' to quit):


That's where you input your question. 


If you want to create a new index, please delete folders: indexes, processed_corpus
If you want to add more .txt files, plese add them in data/DATA_final_project 

## Project Structure

```
RAG-agents-Langgraph-demo/
├── data/               # Local document corpus (e.g., MP1 docs)
├── main.py             # Entry point
├── agent.py            # LangGraph agent logic
├── utils/
│   ├── config.py       # Configuration management
│   ├── llm.py          # Ollama LLM integration
│   ├── retriever.py    # Document retrieval using Pyserini
│   └── state.py        # State management for LangGraph
└── requirements.txt

```

## Acknowledgement

Part of the code in this repository is adapted from [RAG-agents-Langgraph](https://github.com/Feed-dev/RAG-agents-Langgraph/tree/main), 
which is licensed under the [MIT License](https://opensource.org/licenses/MIT).

We sincerely thank the original authors for their open-source contribution.
