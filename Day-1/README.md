# Day 1 – How LLMs Work and Your First API Call

**Workshop:** AI Agents Workshop – Level 1 Fundamentals  
**Day:** 1  
**Duration:** 2 Hours  
**Platform:** Google Colab  
**Case Study:** Sweet Crumbs Home Bakery

## 1. Objective

The objective of this task is to understand the fundamentals of Large Language Models (LLMs), learn how AI APIs work, and build a basic AI-powered customer support assistant using the Groq API.

## 2. Concepts Learned

- **Artificial Intelligence APIs:** Using ready-made AI models through APIs instead of training models from scratch.
- **Large Language Models (LLMs):** Understanding how LLMs generate responses by predicting the next token.
- **Tokens:** Understanding how text is divided into smaller units called tokens.
- **Temperature:** Controlling the creativity and randomness of AI-generated responses.
- **Memory:** Understanding why chat history must be sent with each API request.
- **Context Window:** Understanding the token limit for input and output.
- **Hallucination:** Understanding how AI can generate incorrect or imaginary information and how providing facts helps reduce it.
- **AI Engineering:** Building applications using existing AI models and APIs.

## 3. Technologies Used

- Python
- Google Colab
- Groq API
- OpenAI Python SDK

## 4. API Configuration

A Groq API key is required to communicate with the language model.

1. Create an API key from [Groq Console](https://console.groq.com/keys).
2. Open Google Colab.
3. Add a secret named `GROQ_API_KEY`.
4. Enable Notebook access.
5. Access the key securely using Google Colab Secrets.

**Security:** The API key is stored securely and is not included in the source code or GitHub repository.

## 5. Implementation

### First API Call

Connected to the Groq API using the OpenAI-compatible Python SDK and generated a response from an LLM.

### Sweet Crumbs Home Bakery AI Assistant

Developed a basic AI customer support assistant using the following business information:

**Business Facts:**
- Orders are made to order.
- Orders require 24 hours' notice.
- All cakes have eggless versions.
- Plum Cake – ₹500.
- Chocolate Cake – ₹650.
- Cupcake – ₹80.

**Assistant Rules:**
- Never promise a delivery time.
- If information is unavailable, respond: "I'll check with the owner."
- Keep responses under 50 words.
- Respond in English or Telugu according to the customer's language.

The assistant uses a low temperature setting of `0.2` to produce focused and consistent responses.

## 6. Experiments Performed

### Experiment 1 – Temperature
Compared AI responses using temperature values of `0.2` and `1.2` to observe differences in creativity and randomness.

### Experiment 2 – Hallucination
Tested how an AI model may generate unsupported information when business facts are not provided.

### Experiment 3 – Memory
Compared separate API calls with calls that resend the previous chat history to understand how conversational memory works.

### Experiment 4 – Token Comparison
Compared token usage for English and Telugu prompts.

### Experiment 5 – Custom Business Assistant
Created a customized assistant using business facts and rules and tested it with customer questions.

## 7. Learning Outcomes

After completing Day 1, I learned:

- How Large Language Models generate responses.
- How to connect Python applications with an AI model using an API.
- How to securely manage API keys in Google Colab.
- How temperature affects AI-generated responses.
- Why chat history is required to maintain conversational context.
- How to reduce hallucinations by providing relevant information.
- How to build a simple AI-powered business assistant.

## 8. How to Run

1. Open the Google Colab notebook.
2. Configure the `GROQ_API_KEY` secret.
3. Install the required dependency:

   ```bash
   pip install openai
   ```

4. Run the Python code.
5. Observe the generated responses and experiment outputs.

## 9. Files Included

```text
Day-1/
├── task.py
└── README.md
```

## 10. Conclusion

Day 1 provided a practical introduction to Large Language Models and AI API integration. By building the Sweet Crumbs Home Bakery assistant, I gained hands-on experience in connecting an LLM with Python, controlling its responses, managing conversation history, and understanding the limitations of AI-generated answers.

**Status:** Day 1 – Completed
