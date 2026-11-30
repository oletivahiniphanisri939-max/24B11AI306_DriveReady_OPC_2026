# 🌱 ReCraft AI – Day 6: Workflows, Planning and LangGraph

##  Project Overview

ReCraft AI is an AI-powered recycling and upcycling assistant that helps users discover creative ways to reuse waste materials and convert them into useful products.

Day 6 focuses on implementing **AI workflows using LangGraph**. The workflow identifies the user's intent and automatically routes the message to the appropriate processing node.

## Purpose of the Project

The main purpose of ReCraft AI is to:

- Promote recycling and waste management.
- Encourage creative reuse of waste materials.
- Suggest useful products from waste materials.
- Provide recycling instructions and safety precautions.
- Make recycling information easily accessible through an AI assistant.

##  Technologies Used

- Python
- Google Colab
- LangChain
- LangGraph
- Groq LLM (`openai/gpt-oss-120b`)
- FAISS Vector Database
- Hugging Face Embeddings
- Pydantic
- TypedDict

##  Day 6 – Key Concepts Implemented

1. **TypedDict State:** Defines the workflow state using message, intent and reply.
2. **Intent Classification:** Identifies the user's message using structured output.
3. **Workflow Nodes:** Creates separate nodes for product ideas, recycling FAQs and other messages.
4. **Conditional Routing:** Routes messages according to the detected intent.
5. **LangGraph Workflow:** Connects nodes using START, END and conditional edges.
6. **Graph Visualization:** Displays the workflow structure.
7. **Workflow Testing:** Tests different user messages, including Telugu-English messages.
8. **RAG Integration:** Uses the ReCraft AI knowledge base to provide relevant recycling information.
9. **Conversation Memory:** Integrates the previous memory assistant into the workflow.

## Workflow Diagram

```text
                 START
                   |
                   v
          USER MESSAGE INPUT
                   |
                   v
          INTENT CLASSIFICATION
                   |
                   v
           CONDITIONAL ROUTING
                   |
          +--------+--------+
          |        |        |
          v        v        v
      PRODUCT   RECYCLING   OTHER
       IDEA       FAQ      / GREETING
          |        |        |
          v        v        v
      PRODUCT   RAG-BASED  FRIENDLY
      SUGGESTION ANSWER    RESPONSE
          |        |        |
          +--------+--------+
                   |
                   v
                  END
```

## How the Workflow Works

**Step 1 – User Input**

The user enters a message related to recycling, waste materials or general conversation.

**Step 2 – Intent Classification**

The LLM classifies the message into one of three categories:

- `product_idea`
- `recycling_faq`
- `other`

**Step 3 – Conditional Routing**

LangGraph checks the detected intent and selects the appropriate workflow node.

**Step 4 – Response Generation**

- Product Idea Node: Suggests useful products that can be created from waste materials.
- Recycling FAQ Node: Uses the RAG-based ReCraft AI assistant to answer recycling questions.
- Other Node: Handles greetings and unrelated messages with a friendly response.

**Step 5 – Final Output**

The selected node generates a response and the workflow reaches the END state.

## 🧪 Testing

The workflow is tested using different types of messages.

| Test Message | Expected Intent |
|---|---|
| Give me ideas to reuse plastic bottles | product_idea |
| How can I recycle old newspapers? | recycling_faq |
| Hi, how are you? | other |
| Plastic bottles tho em useful things cheyochu? | product_idea |

##  Project Structure

```text
Day-6/
│
├── ReCraft_AI_Day6_LangGraph.ipynb
│
└── README.md
```

## How to Run

1. Open the notebook using Google Colab.
2. Install the required Python libraries.
3. Add the Groq API key in Google Colab Secrets using the name `GROQ_API_KEY`.
4. Enable notebook access for the secret.
5. Run the notebook cells in order.
6. Create the ReCraft AI knowledge base and FAISS vector store.
7. Initialize the memory assistant.
8. Create the LangGraph workflow and conditional routes.
9. Visualize the workflow.
10. Run the test messages and check the generated responses.

##  API Key Security

The Groq API key is stored securely using Google Colab Secrets.

**Never upload API keys or other confidential credentials to GitHub.**

## Expected Outcome

A working LangGraph-based ReCraft AI workflow that classifies user messages, routes them to appropriate nodes and generates relevant recycling and upcycling responses.

## Real-World Impact

ReCraft AI encourages sustainable living by helping people understand how everyday waste materials can be reused creatively. It supports environmental awareness and promotes responsible waste management.

## 📌 Conclusion

Day 6 demonstrates the implementation of workflow automation using LangGraph. By integrating intent classification, conditional routing, RAG and conversation memory, ReCraft AI becomes a structured recycling and upcycling assistant.

**Project: ReCraft AI – Turning Waste into Useful Creations! 🌱**
