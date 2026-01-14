# LangChain Terminal Chatbot

A simple terminal-based chatbot built with **LangChain** and **OpenAI**.
The project demonstrates how to maintain chat history using system, user,
and assistant roles.

## Features
- System prompt for behavior control
- Conversation memory using message history
- Clean prompt construction with `ChatPromptTemplate`
- Text output parsing

## How to run
1. Install dependencies:
pip install -r requirements.txt

2. Create a `.env` file:

OPENAI_API_KEY=your_api_key_here
OPENAI_MODEL=gpt-4.1-mini

3. Run the script or notebook and start chatting.

Type `exit` to end the conversation.

## Notes
This project is intended for learning and prompt engineering practice.