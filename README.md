 RAG-Based Customer Support Agent

 Description:
 **Retrieval-Augmented Generation (RAG)** customer support chatbot for TechKart.
 An Agentic AI customer support agent that identifies the
 customer’s intent and collects the required details.
 The agent retrieve order information and return policies using tools or a sample database.

The application:

* Loads the company policy from `company_policy.txt`
* Splits the policy into searchable text chunks
* Converts the chunks into vector embeddings
* Stores them in a local FAISS vector database
* Retrieves the most relevant policy sections for each customer query
* Sends the retrieved context and user question to an LLM
* Generates answers using only the provided company policy

## Folder Structure

| File | Purpose |
|---|---|
| `build_vector_db.py` | Creates and saves the FAISS vector database |
| `exp.py` | Runs the interactive RAG-based customer support agent |
| `company_policy.txt` | Contains TechKart’s return, shipping, warranty, payment, and support policies |
| `vector_db/index.faiss` | Serialized FAISS vector index |
| `vector_db/index.pkl` | Stored document metadata |

## Technologies Used

| Technology | Usage |
|---|---|
| Python | Primary programming language |
| LangChain | Document loading, text splitting, vector storage, and retrieval |
| FAISS | Efficient similarity search and local vector database |
| Hugging Face Sentence Transformers | Embedding generation |
| `all-MiniLM-L6-v2` | Sentence embedding model |
| OpenAI Python SDK | Communicates with the LLM API |
| OpenRouter | Hosts and provides access to the OpenAI GPT-4o Mini model |
| GPT-4o Mini | Generates customer support responses |
| python-dotenv | Loads the API key from environment variables |
| Text Chunking | Splits policies into 300-character chunks with 50-character overlap |
| RAG | Retrieves relevant policy context before generating responses |

## Execution Flow

```text
Company Policy
     ↓
Document Loader
     ↓
Text Chunking
     ↓
Hugging Face Embeddings
     ↓
FAISS Vector Database
     ↓
Customer Query
     ↓
Similarity Search
     ↓
Relevant Policy Context
     ↓
GPT-4o Mini
     ↓
Customer Support Response
```
