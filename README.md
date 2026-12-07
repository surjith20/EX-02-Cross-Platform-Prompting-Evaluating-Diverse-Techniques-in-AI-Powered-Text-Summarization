# NAME : SURJITH D
# Reg No: 212223043006

# **EX-02 – Cross-Platform Prompting: Evaluating Diverse Techniques in AI-Powered Text Summarization**

## **AIM**

To evaluate and compare the effectiveness of different prompting techniques (Zero-Shot, Few-Shot, Chain-of-Thought, and Role-Based Prompting) across various AI platforms such as ChatGPT, Google Gemini, Claude AI, and Microsoft Copilot for summarizing technical articles.

## **SCENARIO**

An educational content curation team wants to provide short, accurate, and easy-to-understand summaries of technical research articles for undergraduate students.

The selected 500-word technical article is **"The Basics of Blockchain Technology".**

The article covers blockchain fundamentals, decentralized ledger technology, blocks, cryptographic hashing, consensus mechanisms, real-world applications, advantages, and challenges.

The objective is to identify the best combination of AI platform and prompting technique based on:

- Accuracy
- Coherence
- Simplicity
- Speed
- User Experience

## **ALGORITHM**

**Step 1: Select the Topic**

Choose a technical article titled "The Basics of Blockchain Technology" for summarization.

The article includes:

- Definition of blockchain.
- Decentralized ledger concept.
- Blocks and cryptographic hashing.
- Consensus mechanisms.
- Applications of blockchain.
- Advantages and challenges.

**Step 2: Choose AI Platforms**

Select the following four AI platforms:

1. ChatGPT
2. Google Gemini
3. Claude AI
4. Microsoft Copilot

**Step 3: Prepare Prompting Techniques**

Use four different prompting strategies:

**A. Zero-Shot Prompting**

Directly instruct the AI to summarize the article without providing examples.

Example: "Summarize the blockchain article in simple English for undergraduate students."

**B. Few-Shot Prompting**

Provide sample input and output examples to guide the AI in generating a structured summary.

Example: Provide summaries of Cloud Computing and Machine Learning before asking for a blockchain summary.

**C. Chain-of-Thought Prompting**

Instruct the AI to identify the main concepts, technical details, and applications before generating the final summary.

Example: "Identify the important concepts and working principles of blockchain, then prepare a concise summary."

**D. Role-Based Prompting**

Assign a specific role to the AI to generate an audience-oriented summary.

Example: "Act as a university professor and explain blockchain technology to undergraduate students."

**Step 4: Generate Responses**

Provide the same blockchain article to all four AI platforms. Apply the selected prompting techniques individually and collect the generated summaries.

**Step 5: Evaluate Generated Summaries**

Evaluate each summary based on accuracy, coherence, simplicity, speed, and user experience.

**Step 6: Compare and Identify Results**

Prepare a comparison table and identify the most effective combination of prompting technique and AI platform.

## **RESULT**

### **1. ChatGPT + Zero-Shot Prompting**

**Prompt Used**

Summarize the 500-word technical article on "The Basics of Blockchain Technology" into a concise and easy-to-understand summary for undergraduate students. Highlight the key concepts, working principles, advantages, challenges, and real-world applications of blockchain technology. Use simple English and maintain technical accuracy.

**Summary Generated**

Blockchain is a decentralized digital ledger that records transactions securely across multiple computers without requiring a central authority. It stores information in blocks connected through cryptographic hashes, ensuring data integrity and making unauthorized modifications difficult. Transactions are verified using consensus mechanisms such as Proof of Work and Proof of Stake. Blockchain provides transparency, security, and traceability. It is widely used in cryptocurrency, banking, healthcare, supply chain management, digital identity, and smart contracts. However, scalability, energy consumption, and privacy remain important challenges.

**Evaluation**

- Accuracy: High
- Coherence: Excellent
- Simplicity: Excellent
- Speed: Very Fast
- User Experience: Excellent

### **2. Gemini + Few-Shot Prompting**

**Prompt Used**

You are an expert educational content summarizer.

Follow these examples:

Example 1:\
Topic: Cloud Computing\
Summary: Cloud computing provides on-demand access to computing resources over the internet.

Example 2:\
Topic: Machine Learning\
Summary: Machine learning enables computers to learn patterns from data and make predictions.

Now summarize the 500-word technical article on "The Basics of Blockchain Technology". Follow the same style and provide a clear, concise summary highlighting its important concepts, working principles, advantages, and applications.

**Summary Generated**

**Topic: The Basics of Blockchain Technology**

**Summary:** Blockchain is a decentralized digital ledger that securely records transactions across multiple computers without depending on a central authority. It stores information in connected blocks using cryptographic hashes to protect data integrity. Consensus mechanisms such as Proof of Work and Proof of Stake help verify transactions. Blockchain provides transparency, security, and reliability. Its applications include cryptocurrencies, healthcare, banking, supply chain management, and smart contracts. However, scalability, energy consumption, and regulatory challenges affect its wider adoption.

**Evaluation**

- Accuracy: Very High
- Coherence: Excellent
- Simplicity: Good
- Speed: Fast
- User Experience: Very Good

### **3. Claude AI + Chain-of-Thought Prompting**

**Prompt Used**

Analyze the 500-word technical article on "The Basics of Blockchain Technology" and prepare a structured summary for undergraduate students.

Follow these stages:

1. Identify the main topic and objective.
2. Extract the fundamental blockchain concepts.
3. Identify its architecture and working mechanism.
4. Highlight the major advantages and applications.
5. Identify the important challenges.
6. Generate the final summary in clear and simple English.

Present only the final summary without unnecessary technical complexity.

**Summary Generated**

Blockchain is a distributed digital ledger technology that records and verifies information across multiple computers without a central authority. Information is stored in blocks containing transaction details, timestamps, and cryptographic hashes that connect them securely. Transactions are validated by network participants through consensus mechanisms such as Proof of Work and Proof of Stake. Blockchain offers decentralization, transparency, security, and data integrity. Its applications include banking, healthcare, cryptocurrency, supply chain management, and smart contracts. However, challenges such as scalability, energy consumption, transaction delays, and regulatory issues must be addressed for wider adoption.

**Evaluation**

- Accuracy: Excellent
- Coherence: Excellent
- Simplicity: Very Good
- Speed: Moderate
- User Experience: Excellent

### **4. Microsoft Copilot + Role-Based Prompting**

**Prompt Used**

Act as an experienced technical writer and blockchain educator. Summarize the 500-word technical article on "The Basics of Blockchain Technology" for undergraduate students.

Explain complex technical concepts in simple English while maintaining technical accuracy. Focus on blockchain fundamentals, decentralized architecture, cryptographic hashing, working mechanisms, advantages, challenges, and real-world applications. Make the summary informative, concise, and easy to understand.

**Summary Generated**

Blockchain is a modern digital technology that records information securely across multiple computers without depending on a central authority. It works as a shared digital ledger where information is stored in connected blocks. Each block contains transaction data and a cryptographic hash that helps protect the information from unauthorized changes. Transactions are verified using mechanisms such as Proof of Work and Proof of Stake. Blockchain improves transparency, security, and traceability. It is used in cryptocurrencies, banking, healthcare, supply chain management, and smart contracts. However, scalability, energy consumption, and regulatory issues remain major challenges.

**Evaluation**

- Accuracy: High
- Coherence: Excellent
- Simplicity: Excellent
- Speed: Fast
- User Experience: Excellent

## **COMPARISON TABLE**

| Platform  | Prompting Technique | Accuracy  | Coherence | Simplicity | Speed     | User Experience |
| --------- | ------------------- | --------- | --------- | ---------- | --------- | --------------- |
| ChatGPT   | Zero-Shot           | High      | Excellent | Excellent  | Very Fast | Excellent       |
| Gemini    | Few-Shot            | Very High | Excellent | Good       | Fast      | Very Good       |
| Claude AI | Chain-of-Thought    | Excellent | Excellent | Very Good  | Moderate  | Excellent       |
| Copilot   | Role-Based          | High      | Excellent | Excellent  | Fast      | Excellent       |

Note: The summaries and ratings above are illustrative sample observations for the lab record, not independently measured results from live platform testing.

## **FINAL RESULT**

Thus, the experiment successfully demonstrates the comparison of four different prompting techniques (Zero-Shot, Few-Shot, Chain-of-Thought, and Role-Based Prompting) across four AI platforms: ChatGPT, Google Gemini, Claude AI, and Microsoft Copilot for summarizing the technical article **"The Basics of Blockchain Technology".**

The observations indicate that:

1. **Claude AI + Chain-of-Thought Prompting** produces detailed, technically accurate, and logically structured summaries.
2. **ChatGPT + Zero-Shot Prompting** provides a strong balance of simplicity, speed, clarity, and readability.
3. **Gemini + Few-Shot Prompting** generates consistent and well-structured summaries by following the given examples.
4. **Microsoft Copilot + Role-Based Prompting** produces simple, informative, and beginner-friendly explanations.

**Overall Conclusion:** ChatGPT with Zero-Shot Prompting is identified as the most suitable sample combination for undergraduate educational summarization because it provides a good balance of accuracy, coherence, simplicity, speed, and user experience. Claude with Chain-of-Thought Prompting is particularly useful when more detailed technical accuracy and structured explanations are required.

The experiment highlights that selecting the appropriate prompting technique and AI platform plays an important role in improving the quality, effectiveness, and usefulness of AI-powered text summarization.
