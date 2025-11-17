# Quick Setup Guide

## Overview
The Self-Correcting RAG Agent has been updated to use OpenAI-compatible APIs instead of local models for better quality and reliability.

## Changes Made

### 1. Removed Dependencies
- Removed `transformers`, `torch`, `bitsandbytes`, `accelerate`
- These were used for local model loading (DeepSeek)

### 2. Added Dependencies
- Added `langchain-openai` for OpenAI API integration
- Added `openai` for API client

### 3. New Configuration System
The app now uses environment variables for configuration:
- `API_KEY`: Your API key
- `LLM_MODEL_NAME`: Model to use (default: gpt-3.5-turbo)
- `BASE_URL`: API endpoint URL

## Installation Steps

### Step 1: Install Dependencies
```bash
pip install -r requirements.txt
```

### Step 2: Create Environment File
Copy the example environment file:
```bash
# Windows
copy .env.example .env

# macOS/Linux
cp .env.example .env
```

### Step 3: Configure Your Settings
Edit the `.env` file with your actual values:

```env
API_KEY=sk-your-actual-api-key-here
LLM_MODEL_NAME=gpt-3.5-turbo
BASE_URL=https://api.openai.com/v1
```

### Step 4: Run the Application
```bash
streamlit run app.py
```

## Supported Providers

### OpenAI
```env
API_KEY=sk-your-openai-key
LLM_MODEL_NAME=gpt-3.5-turbo
BASE_URL=https://api.openai.com/v1
```

### Azure OpenAI
```env
API_KEY=your-azure-key
LLM_MODEL_NAME=gpt-35-turbo
BASE_URL=https://your-resource.openai.azure.com/
```

### Custom/Local Endpoints
```env
API_KEY=your-custom-key
LLM_MODEL_NAME=your-model-name
BASE_URL=http://localhost:8000/v1
```

### Other Compatible Services
Any service with OpenAI-compatible API endpoints:
- LocalAI
- Ollama (with OpenAI compatibility)
- vLLM
- Text Generation Inference (TGI)
- FastChat

## Benefits of This Change

### Before (Local Model)
- Large model download (1-2 GB)
- High memory usage (4-8 GB RAM)
- Slow startup time (2-5 minutes)
- Poor quality responses (hallucinations)
- GPU recommended

### After (API-based)
- No model download
- Low memory usage (<1 GB)
- Fast startup (<10 seconds)
- High quality responses
- No GPU needed

## Testing

### Quick Test
1. Start the app: `streamlit run app.py`
2. Ask: "What did the President say about the PRO Act?"
3. You should get a relevant, accurate answer

### Test Rewrite Feature
1. Ask: "weather" (intentionally irrelevant)
2. Check "View Workflow Steps"
3. You should see RETRIEVE → GRADE → REWRITE → RETRIEVE → GRADE → GENERATE

## Troubleshooting

### Issue: AuthenticationError
**Cause**: Invalid or missing API key
**Solution**: Check your `.env` file has correct `API_KEY`

### Issue: Connection timeout
**Cause**: Cannot reach API endpoint
**Solution**:
- Check internet connection
- Verify `BASE_URL` is correct
- Try pinging the endpoint

### Issue: Model not found
**Cause**: Model name doesn't exist on your endpoint
**Solution**:
- For OpenAI, use: `gpt-3.5-turbo` or `gpt-4`
- For custom endpoints, verify model availability

### Issue: Rate limit errors
**Cause**: Too many requests to API
**Solution**:
- Wait a few minutes
- Upgrade your API plan
- Use a different model

## Cost Estimates

Using OpenAI API (as of 2024):
- **GPT-3.5-turbo**: ~$0.001 per query
- **GPT-4**: ~$0.03 per query

Typical session (10 queries):
- With GPT-3.5-turbo: ~$0.01
- With GPT-4: ~$0.30

## Next Steps

1. Test with different models
2. Customize prompts in `app.py`
3. Add your own documents
4. Deploy to cloud (Streamlit Cloud, Heroku, etc.)

## Support

For issues:
1. Check this guide
2. Review [README.md](README.md)
3. Check [COLAB_SETUP.md](COLAB_SETUP.md) for Colab-specific setup
