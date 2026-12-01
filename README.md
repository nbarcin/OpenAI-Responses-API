# OpenAI Responses API – AI Assistant Projects

## Overview

This repository explores how to build AI-powered assistants using Python, the OpenAI Responses API, and prompt engineering.

The goal is to develop personalized AI applications using large language models (LLMs) without fine-tuning or training a model from scratch.

## Project 01: AI Recipe Assistant

A simple AI-powered recipe assistant designed to provide detailed, beginner-friendly cooking instructions based on user requests.

### Features

- Step-by-step cooking instructions
- Ingredient lists with measurements
- Number of servings
- Preparation and cooking times
- Alternative ingredient suggestions
- Serving suggestions and cooking tips
- Friendly and supportive responses
- Secure API key input using `getpass()`

## Technologies Used

- Python
- OpenAI Responses API
- GPT model (`gpt-6.2-astra`)
- Large Language Models (LLMs)
- Generative AI
- Prompt Engineering
- Google Colab / Jupyter Notebook

## Architecture

```mermaid
flowchart TD
    A[User Input] --> B[Python Application]
    C[Assistant Instructions] --> B
    B --> D[OpenAI Responses API]
    D --> E[GPT Model]
    E --> F[Generated Recipe]
```

## Repository Structure

```text
OpenAI-Responses-API/
├── 01_Recipe_Assistant_Responses_API.ipynb
└── README.md
```

## Getting Started

1. Clone the repository:

   ```bash
   git clone https://github.com/nbarcin/OpenAI-Responses-API.git
   cd OpenAI-Responses-API
   ```

2. Open the notebook in Google Colab or Jupyter Notebook.
3. Install the required library:

   ```python
   %pip install -U openai
   ```

4. Obtain an API key from [OpenAI API Keys](https://platform.openai.com/api-keys).
5. Run the notebook and enter your API key when prompted. API access, billing, and access to the selected model are required.

## API Implementation

### Connect to the OpenAI API

```python
from openai import OpenAI
from getpass import getpass

OPENAI_API_KEY = getpass("Enter your OpenAI API Key: ")
client = OpenAI(api_key=OPENAI_API_KEY)
```

### Generate a Recipe

The notebook defines assistant instructions describing the desired role, response format, and tone before making the API request.

```python
response = client.responses.create(
    model="gpt-6.2-astra",
    instructions=instructions,
    input="Could you recommend a delicious dessert recipe?"
)

print(response.output_text)
```

## Example Use Case

**User input:** Could you recommend a delicious dessert recipe?

**Expected response:** A beginner-friendly dessert recipe with ingredients, measurements, preparation and cooking times, step-by-step instructions, and cooking tips.

## Key Learning Outcomes

- Connecting Python applications to the OpenAI API
- Defining assistant behavior through instructions
- Generating personalized responses using prompt engineering
- Extracting generated text from API responses
- Handling API credentials without hardcoding them

## Future Improvements

- [ ] Multi-turn conversations
- [ ] Conversation memory
- [ ] Function calling
- [ ] Structured outputs
- [ ] File search and RAG
- [ ] AI agents
- [ ] Streamlit user interface
- [ ] Docker containerization

## Security and Limitations

Never commit API keys to GitHub. The notebook uses `getpass()` to avoid hardcoding credentials. API usage may incur charges. The current implementation handles a single request and does not implement persistent conversation memory, external tools, or fine-tuning. Generated recipes should be checked for dietary restrictions, allergens, and food safety.

## Conclusion

This project demonstrates how the OpenAI Responses API and prompt engineering can be used to build a simple AI assistant. It provides a foundation for developing more advanced generative AI applications with conversation management and tool integration.
