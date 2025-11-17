# Self-Correcting RAG Agent - Streamlit UI

A powerful, modern web interface for interacting with an intelligent Self-Correcting Retrieval-Augmented Generation (RAG) Agent built with LangChain, LangGraph, and Streamlit.

![Python](https://img.shields.io/badge/Python-3.8+-blue.svg)
![Streamlit](https://img.shields.io/badge/Streamlit-1.28+-red.svg)
![LangChain](https://img.shields.io/badge/LangChain-Latest-green.svg)
![License](https://img.shields.io/badge/License-MIT-yellow.svg)

## Features

- **Self-Correcting AI**: Automatically rewrites queries when initial results are insufficient
- **Real-time Statistics**: Track queries, answers, rewrites, and document retrievals
- **Modern UI**: Professional, responsive interface with gradient styling
- **Workflow Visualization**: See the agent's decision-making process in real-time
- **Interactive Chat**: Natural conversation interface with chat history
- **Efficient Retrieval**: FAISS vector store for fast document search
- **Smart Grading**: AI-powered document relevance evaluation

## Architecture

The application uses a sophisticated multi-node workflow:

1. **Retrieve Node**: Searches the vector database for relevant documents
2. **Grade Node**: Evaluates document relevance using an LLM
3. **Decision Node**: Determines whether to generate an answer or rewrite the query
4. **Generate Node**: Creates the final answer from relevant documents
5. **Rewrite Node**: Reformulates unclear queries for better results

## Quick Start

### Running on Google Colab

Want to run this without installing anything locally? See [COLAB_SETUP.md](COLAB_SETUP.md) for detailed instructions on running this app on Google Colab for FREE.

### Running Locally

#### Prerequisites

- Python 3.8 or higher
- OpenAI API key or access to an OpenAI-compatible API endpoint

#### Installation

1. **Clone or download this repository**

2. **Create a virtual environment** (recommended):
   ```bash
   python -m venv venv

   # On Windows
   venv\Scripts\activate

   # On macOS/Linux
   source venv/bin/activate
   ```

3. **Install dependencies**:
   ```bash
   pip install -r requirements.txt
   ```

4. **Configure your API settings**:

   Copy the `.env.example` file to `.env`:
   ```bash
   # On Windows
   copy .env.example .env

   # On macOS/Linux
   cp .env.example .env
   ```

   Edit the `.env` file with your actual values:
   ```env
   API_KEY=your_actual_api_key
   LLM_MODEL_NAME=gpt-3.5-turbo
   BASE_URL=https://api.openai.com/v1
   ```

   **Configuration Options**:
   - `API_KEY`: Your OpenAI API key or custom endpoint key
   - `LLM_MODEL_NAME`: Model name (e.g., `gpt-3.5-turbo`, `gpt-4`, or custom model)
   - `BASE_URL`: API endpoint URL
     - OpenAI: `https://api.openai.com/v1`
     - Azure OpenAI: `https://your-resource.openai.azure.com/`
     - Custom/Local: `http://localhost:8000/v1`

#### Running the Application

Simply run:
```bash
streamlit run app.py
```

The application will open in your default web browser at `http://localhost:8501`

## Usage

### Asking Questions

1. **Enter your question** in the text input at the bottom of the page
2. **Click "Ask Question"** or press Enter
3. **Watch the workflow** unfold as the agent:
   - Retrieves relevant documents
   - Grades them for relevance
   - Decides whether to generate or rewrite
   - Produces a final answer

### Sample Questions

Try these questions based on the State of the Union dataset:

- "What did the President say about the PRO Act?"
- "What about infrastructure?"
- "How is the economy doing?"
- "What are the plans for education?"
- "What was mentioned about healthcare?"

### Understanding the Workflow

Click the **"View Workflow Steps"** expander under each answer to see:
- Which documents were retrieved
- How they were graded
- Whether query rewriting was needed
- The final decision path

## Dashboard Features

### Statistics Cards

Monitor your agent's performance:
- **Total Queries**: Number of questions asked
- **Answers Generated**: Successfully answered queries
- **Query Rewrites**: Times the agent improved the query
- **Documents Retrieved**: Total documents fetched

### Sidebar Controls

- **Reset System**: Clear chat history and statistics
- **How It Works**: Visual workflow explanation
- **Sample Questions**: Quick question templates
- **About Section**: Technical details

## UI Customization

The app features a modern, professional design with:

- **Gradient headers** with purple-blue theme
- **Distinct message bubbles** for user and AI
- **Status badges** with color-coded workflow steps
- **Responsive layout** that works on all screen sizes
- **Smooth animations** and transitions
- **Professional typography** and spacing

##  Technical Details

### Models Used

- **Embeddings**: `all-MiniLM-L6-v2` (HuggingFace)
- **LLM**: OpenAI-compatible API (configurable via environment variables)
  - Default: GPT-3.5-turbo
  - Supports: GPT-4, Azure OpenAI, custom endpoints
- **Vector Store**: FAISS with 49 document chunks
- **Framework**: LangGraph for workflow orchestration

### Performance Optimization

- **API-based LLM**: No local model loading, faster startup
- **Caching**: System components cached with `@st.cache_resource`
- **Efficient Retrieval**: FAISS enables fast similarity search
- **Smart Batching**: Document grading optimized for speed
- **Configurable models**: Easy switching between different LLM providers

##  Troubleshooting

### Common Issues

**Issue**: `AuthenticationError` or API key errors
- **Solution**: Check that your `.env` file has the correct `API_KEY` value

**Issue**: `Connection error` or timeout
- **Solution**: Verify your `BASE_URL` is correct and the API endpoint is accessible

**Issue**: Model not found error
- **Solution**: Ensure `LLM_MODEL_NAME` in `.env` matches an available model on your API endpoint

**Issue**: "Could not find relevant information" message
- **Solution**: Try rephrasing your question or asking about topics in the State of the Union

**Issue**: Slow responses
- **Solution**:
  - Check your internet connection
  - Consider using a faster model (e.g., gpt-3.5-turbo instead of gpt-4)
  - Verify your API endpoint is responding quickly

### Windows-Specific

If you encounter issues with symlinks:
```bash
# Run as administrator or enable Developer Mode in Windows Settings
```

##  Project Structure

```
AITask/
├── app.py                          # Main Streamlit application
├── requirements.txt                # Python dependencies
├── README.md                       # This file
└── Model_3_Section_3_Homework...  # Original Jupyter notebook
```

##  Security Notes

- The app runs locally and doesn't send data to external servers
- Model weights are downloaded from HuggingFace Hub
- Document data is loaded from a public GitHub repository

##  Contributing

Contributions are welcome! Feel free to:
- Report bugs
- Suggest new features
- Submit pull requests
- Improve documentation

##  License

This project is licensed under the MIT License.

##  Acknowledgments

- **LangChain**: For the amazing RAG framework
- **LangGraph**: For workflow orchestration
- **Streamlit**: For the beautiful UI framework
- **HuggingFace**: For the models and embeddings
- **DeepSeek**: For the efficient LLM

##  Support

If you encounter any issues or have questions:
1. Check the Troubleshooting section above
2. Review the Jupyter notebook for implementation details
3. Open an issue on the project repository

---

**Built with  using LangChain, LangGraph, and Streamlit**

 If you find this useful, please star the repository!
