# Restaurant AI Support Chatbot 🍕🤖

An AI-powered customer support chatbot built for **Bella Notte Kitchen** — 
an authentic Italian-American restaurant. The chatbot answers customer 
questions instantly using a RAG (Retrieval Augmented Generation) 
architecture powered by n8n, Google Gemini, and Pinecone.

## 🎥 Demo
[▶️ Watch Demo Video](https://drive.google.com/file/d/1Vy5qghV3EtQ71eoH0WHtU-YzNoCq1tj8/view?usp=sharing)

## 🛠️ Tech Stack
- **n8n** - Workflow automation platform
- **Google Gemini 2.5 Flash** - AI language model
- **Gemini Embedding 2** - For vector embeddings
- **Pinecone** - Vector database for FAQ knowledge base
- **Google Drive** - FAQ document storage
- **Webhook** - Real-time chat integration
- **RAG Architecture** - Accurate knowledge retrieval

## ⚙️ How It Works

### Knowledge Base Pipeline
1. FAQ documents uploaded to Google Drive
2. Google Drive Trigger detects new files
3. Files downloaded and converted to embeddings
4. Embeddings stored in Pinecone vector database

### Chat Pipeline
1. Customer sends message via website chat
2. Webhook receives the message
3. AI Agent searches Pinecone knowledge base
4. Google Gemini generates accurate response
5. Response sent back to customer instantly

## 🤖 AI Agent Behavior
- Always checks FAQ knowledge base before answering
- Keeps responses short, clear and friendly
- If answer not found → escalates to human support
- Never guesses or makes up information
- Maintains conversation memory per session

## 📸 Screenshots
> Check the `/Screenshot-Image` folder for website and workflow screenshots

## 🔧 Workflow
The complete n8n workflow is available in `Workflow.json`

## 💼 Use Case
Perfect for restaurants, cafes, and food businesses wanting to:
- Automate customer support 24/7
- Answer FAQs instantly
- Reduce support team workload
- Improve customer experience

## 👨‍💻 Author
**Omi Mojumdar** - AI Automation Developer
- GitHub: [@omi-mojumdar](https://github.com/omi-mojumdar)