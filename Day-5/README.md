# Day 5 – ReCraft AI: RAG-Based Recycling Assistant

## 1. Project Overview

**ReCraft AI** is an AI-powered recycling and upcycling assistant that helps users find creative ways to reuse waste materials.

It uses Retrieval-Augmented Generation (RAG), LangChain, FAISS, Hugging Face embeddings, and the Groq LLM to provide useful recycling ideas based on a custom knowledge base.

The chatbot can also remember previous conversation messages and understand follow-up questions.

## 2. Objectives

- Suggest creative reuse ideas for waste materials.
- Provide recycling instructions based on stored knowledge.
- Retrieve relevant information using FAISS.
- Generate helpful answers using the Groq LLM.
- Maintain conversation history to understand follow-up questions.

## 3. Technologies Used

| Technology | Purpose |
|---|---|
| Python | Main programming language |
| Google Colab | Development environment |
| Groq API | LLM response generation |
| LangChain | RAG and conversation workflow |
| Hugging Face | Text embeddings |
| all-MiniLM-L6-v2 | Embedding model |
| FAISS | Vector database |
| InMemoryChatMessageHistory | Conversation memory |

## 4. Key Features

1. **Waste Reuse Suggestions:** Provides ideas for reusing plastic bottles, newspapers, cardboard, glass jars, old clothes, tin cans, and plastic containers.
2. **Knowledge Base:** Stores recycling and upcycling information in documents.
3. **Text Embeddings:** Converts documents into numerical vectors using Hugging Face.
4. **Vector Search:** Uses FAISS to retrieve relevant information.
5. **RAG-Based Responses:** Combines retrieved information with the Groq LLM to generate answers.
6. **Conversation Memory:** Remembers previous messages during the current session.
7. **Follow-up Questions:** Understands questions such as "What can I make using them?" based on conversation history.

## 5. Project Workflow

```text
             USER QUESTION
                   |
                   v
          RECRAFT AI CHATBOT
                   |
                   v
           CONVERSATION MEMORY
                   |
                   v
          CREATE SEARCH QUERY
                   |
                   v
           FAISS VECTOR SEARCH
                   |
                   v
        RETRIEVE RELEVANT DOCUMENTS
                   |
                   v
          RETRIEVED CONTEXT
                   |
                   v
         LANGCHAIN RAG PROMPT
                   |
                   v
             GROQ LLM
                   |
                   v
          GENERATED RESPONSE
                   |
                   v
          DISPLAY TO USER
                   |
                   v
          UPDATE CHAT MEMORY
```

### Knowledge Base Preparation Workflow

```text
     RECYCLING KNOWLEDGE
              |
              v
       CREATE DOCUMENTS
              |
              v
      HUGGING FACE MODEL
              |
              v
       TEXT EMBEDDINGS
              |
              v
        FAISS DATABASE
              |
              v
       SIMILARITY SEARCH
```

## 6. How the Project Works

1. The user enters a question about a waste material.
2. The chatbot checks the conversation history to understand the context.
3. The question is converted into a search query.
4. FAISS searches the vector database for relevant recycling information.
5. The retrieved documents are passed as context to the RAG prompt.
6. The Groq LLM generates a response using the retrieved information.
7. The response is displayed to the user.
8. The conversation is stored in memory for future follow-up questions.

## 7. Example Interaction

User: How can I reuse plastic bottles?

ReCraft AI: Plastic bottles can be reused to make plant pots, hanging planters, and vertical gardens.

User:What can I make using them?

ReCraft AI: You can make hanging planters or small plant pots using those plastic bottles.

## 8. Knowledge Base Materials

The project includes information about:

- Plastic bottles
- Old newspapers
- Cardboard boxes
- Glass jars
- Old clothes
- Tin cans
- Plastic containers
- Waste separation

## 9. How to Run the Project

1. Open the `AI_Agent.ipynb` notebook in Google Colab.
2. Install the required Python packages.
3. Add your Groq API key securely using Google Colab Secrets.
4. Run the notebook cells in order.
5. Create the recycling knowledge base and FAISS vector database.
6. Test the chatbot with recycling-related questions.

Note:Never upload your actual API key or other secret credentials to GitHub.

## 10. Expected Outcome

ReCraft AI provides an interactive recycling assistant that retrieves relevant knowledge and generates useful upcycling suggestions. It demonstrates the practical use of RAG, vector databases, LLM integration, and conversation memory.

## 11. Conclusion

ReCraft AI demonstrates how Artificial Intelligence can support sustainable waste management by providing creative reuse ideas. It combines retrieval-based knowledge with LLM-generated responses to make recycling information more accessible and useful.



