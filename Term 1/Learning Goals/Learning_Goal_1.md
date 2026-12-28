# Learning Goal 1

**Title:** Creating and developing a unique AI chatbot

## 1. What will you achieve?

I want to learn how to create and develop an AI chatbot using existing language models (LLMs), tools and different techniques. My goal is to understand how chatbots work and how to customise one so that it offers something different from a standard chatbot that only answers questions, trying to make it as a human conversation as possible. 

**I will be finished when:**

When I have developed a basic working chatbot prototype with its own instructions, personality and conversational behaviour.

## 2. Why do you want to achieve it?

I am interested in understanding how artificial intelligence works and how these technologies are created. I don't want to limit myself to using existing AI tools; I want to learn how to build and customise something of my own with the goal of making its behaviour as genuenly human as posible. 
I also think this knowledge could be useful for my future career in audiovisual media and creative projects.

## 3. How will you achieve it?

1. Research how LLMs and AI chatbots work.
2. Explore different AI platforms, APIs and tools that allow me to create a chatbot.
3. Build a basic chatbot using an existing language model and dataset, but train it by myself also with my own data. 
4. Experiment with prompts, instructions and configurations to customise its behaviour and test the results.

## 4. Who or what do you need?

**People:**
- My project teammates, to share technical knowledge and help solve problems.
- Instructors or people with experience in AI development, if guidance is needed.

**Tools & software:**
- An existing LLM or AI API.
- Python or other tools required to connect and customise the model.
- Online platforms for chatbot development.

**Data & resources:**
- Tutorials and documentation about LLMs, APIs and prompt engineering.
- Examples of existing AI chatbots and their architectures.

**Possible obstacles, and what I will do about them:**

I may find some technical concepts difficult because I don't have much experience in AI development. I will start with existing models and beginner-friendly tools instead of trying to build an AI from scratch. I will also divide the process into small steps and use tutorials when necessary.

## 5. Timeline

**Start date:** 2026-11-20

**Target completion date:** 2027-01-22

| Milestone | What is done by then | Deadline |
|---|---|---|
| 1 | Understand the basics of LLMs and chatbots | 2026-11-27 |
| 2 | Choose the tools and create a basic chatbot | 2027-11-11 |
| 3 | Customise the chatbot and experiment with its behaviour | Christmas holidays |
| 4 | Have a working prototype and document what I learned | 2027-01-15 |

### Gantt chart

```mermaid
gantt
    title Learning Goal 1 - Timeline
    dateFormat YYYY-MM-DD
    axisFormat %b %d

    section Explore
    Research LLMs and chatbots :a1, 2026-11-20, 14d
    Choose tools and platforms :a2, after a1, 14d

    section Build
    Create a basic chatbot :b1, after a2, 14d
    Customise and experiment :b2, after b1, 21d

    section Finish
    Test the prototype :c1, after b2, 7d
    Document the results :c2, after c1, 7d
```

## 6. Progress log

## 6. Progress log

| Date | What I did | Where I am now |
|---|---|---|
| 27/11/2026 | Researched how LLMs work and how they can be adapted to create a chatbot with a specific personality. | I understand the basic differences between prompting, fine-tuning and using external datasets. |
| 15/12/2026 | Researched and downloaded four datasets focused on humour, natural conversations, empathy and emotional support. | I have a better understanding of how conversational datasets are structured. |
| 17/12/2026 | Set up the Python environment in VS Code and connected the Gemini API to my chatbot. | I have a working chatbot with its own personality and a basic interface. |
| 20/12/2026 | Developed and tested an automatic memory system using Python and SQLite. | The AI can remember relevant information, update memories and personalise its responses. |
| 20/12/2026 | Combined, cleaned and filtered the four datasets. I also used Gemini to review the quality of the examples. | I have 7,125 selected conversation examples ready for the next stage. |
| 20/12/2026 | Explored how to integrate the datasets using embeddings and RAG. | My next step is to connect the datasets to the chatbot and test whether they improve its responses. |
| 23/12/2026 | Tested Gemini embeddings and explored how semantic search and RAG work. After experiencing API limitations, I decided to explore local AI models. | I understand the advantages and limitations of using external APIs compared to running models locally. |
| 23/12/2026 | Installed PyTorch with GPU acceleration and implemented a local multilingual embedding model using my NVIDIA RTX 4050. I successfully indexed 7,125 conversation examples. | I have a working local semantic search system that can retrieve relevant conversations without depending on external embedding APIs. |
| 23/12/2026 | Integrated the retrieval system into the chatbot and experimented with different approaches to conversational adaptation. | I have a functional prototype, but I need to simplify its architecture and evaluate which components actually improve the experience. |
| 27/12/2026 | I developed a behavioural evaluation system with 12 different conversation scenarios. I compared several Gemini models, implemented a performance monitoring system and investigated API errors and response times. I also introduced automatic model switching to improve availability. | The AI correctly classified all 12 scenarios in the latest evaluation. I now understand better how API limits, model selection and automatic retries affect performance. I still need to improve reliability and validate the model switching system. |
