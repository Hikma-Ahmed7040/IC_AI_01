# 🎓 Personalized AI Tutor — Knowledge + Context Memory Chatbot

> **Goal:** Build a persistent, personalized AI tutor that *learns the learner* — not a static FAQ bot.

---

##  Project Overview
This project aims to develop an **educational chatbot** that can:
- Answer questions from study materials or lecture notes (Knowledge Retrieval)
- Maintain **context** across conversations (Context Memory)
- Adapt responses to each learner’s needs (Personalization foundation)

The final version will act as a **virtual AI tutor** capable of holding natural, multi-turn conversations and improving over time.

---

## 🎯 Objectives
1. **Define chatbot use-cases and domain**  
   - Focus: Education (Knowledge + Context Memory)
2. **Collect and clean dataset**  
   - Lecture notes, course summaries, or educational articles
3. **Design conversation flow diagram**  
   - Visualize user → retriever → model → memory → output
4. **Implement baseline QA pipeline**  
   - Using Hugging Face `transformers` pipeline
5. **Integrate LangChain memory**  
   - Enable the bot to remember prior turns
6. **Create simple UI with Gradio**  
   - Let users chat with the AI tutor interactively
7. **Iterate on evaluation and improvements**

---

##  Tech Stack
| Component | Library/Tool | Purpose |
|------------|--------------|----------|
| NLP Models |  Transformers | Question-answering, generation |
| Chain Logic | LangChain | Context handling & memory |
| UI | Gradio | Chat interface |
| Data | Custom Notes / Docs | Knowledge base |
| Environment | Python ≥ 3.9 | Development runtime |


