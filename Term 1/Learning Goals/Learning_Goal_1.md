# Learning Goal 1

**Title:** Creating and developing a unique AI chatbot

## 1. What will you achieve?

I want to learn how to create and develop an AI chatbot using existing Large Language Models (LLMs), datasets and different AI techniques. My goal is to understand how chatbots work and how I can customise one to offer something different from a standard chatbot that mainly answers questions or provides information.

I want to explore how AI models can be adapted to create more genuine conversations and develop a chatbot with its own personality, memory and conversational behaviour.

**I will be finished when:**

I have developed a functional chatbot prototype using an existing language model, with customised instructions, personality, memory and conversational behaviour. I also want to understand the technical decisions behind its development and be able to explain how its different components work together.

## 2. Why do you want to achieve it?

I am very interested in understanding how artificial intelligence works and how these technologies are created. I don't want to limit myself to using existing AI tools. I also want to learn how to build and customise something of my own.

Coming from an audiovisual media background, I have more experience with creative projects than with programming. I see this as an opportunity to challenge myself and develop technical skills that could be useful for my future career.

I am especially interested in discovering how existing AI models can be adapted to create unique experiences and more natural conversations.

## 3. How will you achieve it?

1. Research how LLMs and AI chatbots work.
2. Explore different AI platforms, APIs and development tools.
3. Learn the basics of Python and how to connect an application to an AI model.
4. Collect, analyse and prepare existing conversational datasets.
5. Explore different techniques such as prompt engineering, embeddings, Retrieval-Augmented Generation (RAG) and fine-tuning.
6. Develop a memory system that allows the chatbot to remember relevant information.
7. Experiment with different models, instructions and configurations.
8. Test the chatbot, evaluate its performance and improve its functionality.

## 4. Who or what do you need?

**People:**

- My project teammates, to share technical knowledge and help solve problems.
- My instructors, for guidance and feedback.
- People with experience in AI development and programming, if possible.

**Tools & software:**

- Large Language Models (LLMs) and AI APIs.
- Python and Visual Studio Code.
- GitHub for version control and documentation.
- Conversational datasets.
- Database and semantic search tools.
- AI-assisted programming tools.

**Data & resources:**

- Tutorials and guides about AI development and Python.
- Official documentation about LLMs, APIs and machine learning.
- Existing conversational datasets and research papers.
- Examples of AI chatbots and their architectures.

**Possible obstacles, and what I will do about them:**

I may find some technical concepts difficult because I don't have much experience in AI development or programming.

I will start with existing models and simple implementations, gradually introducing more advanced features as I understand how they work.

I may also experience API limitations, technical errors and performance issues. I will explore different models, local alternatives and testing methods to understand these limitations and find suitable solutions.

## 5. Timeline

**Start date:** 2026-11-20

**Target completion date:** 2027-01-22

| Milestone | What is done by then | Deadline |
|---|---|---|
| 1 | Understand the basics of LLMs and AI chatbots | 2026-11-27 |
| 2 | Choose the development tools and explore existing AI models | 2026-12-11 |
| 3 | Build a basic chatbot connected to an AI API | 2026-12-18 |
| 4 | Experiment with datasets, memory and conversational behaviour | 2026-12-31 |
| 5 | Integrate the main components and evaluate their performance | 2027-01-15 |
| 6 | Refine the prototype and document what I learned | 2027-01-22 |

### Gantt chart

```mermaid
gantt
    title Learning Goal 1 - Timeline
    dateFormat YYYY-MM-DD
    axisFormat %b %d

    section Research
    Understand LLMs and chatbots :a1, 2026-11-20, 2026-11-27
    Explore AI models and tools :a2, 2026-11-27, 2026-12-11

    section Development
    Build a basic chatbot :b1, 2026-12-11, 2026-12-18
    Prepare conversational datasets :b2, 2026-12-15, 2026-12-24
    Develop memory and personalisation :b3, 2026-12-18, 2026-12-31
    Experiment with embeddings and RAG :b4, 2026-12-20, 2027-01-08

    section Testing
    Compare models and evaluate performance :c1, 2026-12-27, 2027-01-15
    Refine and document the prototype :c2, 2027-01-15, 2027-01-22
```

## 6. Progress log

| Date | What I did | Where I am now |
|---|---|---|
| 27/11/2026 | Researched how LLMs work and how they can be adapted to create a chatbot with a specific personality. | I understand the basic differences between prompting, fine-tuning and using external datasets. |
| 15/12/2026 | Researched and downloaded four datasets focused on humour, natural conversations, empathy and emotional support. | I have a better understanding of how conversational datasets are structured and how they could contribute to the development of a chatbot. |
| 17/12/2026 | Set up the Python environment in VS Code and connected the Gemini API to my chatbot. | I have a working chatbot with its own instructions and a basic interface. |
| 20/12/2026 | Developed and tested an automatic memory system using Python and SQLite. | The AI can remember relevant information, update existing memories and personalise conversations in the original prototype. |
| 20/12/2026 | Explored how to integrate external datasets using embeddings and Retrieval-Augmented Generation (RAG). | I understand how semantic search could help the chatbot retrieve relevant examples during a conversation. |
| 23/12/2026 | Analysed the structure, quality and content of conversational datasets, including DailyDialog, EmpatheticDialogues, ESConv and AI WIT. | I learned that datasets can contain inconsistent, irrelevant or inappropriate examples and that reviewing their quality is an important part of AI development. |
| 24/12/2026 | Combined, cleaned and filtered the four datasets. I also used Gemini to review the quality of selected examples. | I have 7,125 selected conversation examples ready for the next stage of development. |
| 24/12/2026 | Tested Gemini embeddings and explored how semantic search and RAG work. After experiencing API limitations, I decided to explore local AI models. | I understand the advantages and limitations of using external APIs compared to running models locally. |
| 24/12/2026 | Installed PyTorch with GPU acceleration and implemented a local multilingual embedding model using my NVIDIA RTX 4050. I successfully indexed 7,125 conversation examples. | I have a working local semantic search system that can retrieve relevant conversations without depending on external embedding APIs. |
| 24/12/2026 | Integrated the retrieval system into the original chatbot and experimented with different approaches to conversational adaptation. | I learned that retrieving similar conversations does not automatically guarantee better responses. I need to evaluate which components actually improve the experience. |
| 27/12/2026 | Developed a behavioural evaluation system with 12 different conversation scenarios. I compared several Gemini models, implemented performance monitoring and investigated API errors and response times. I also introduced automatic model switching. | The AI selected the expected response category in all 12 scenarios during the latest evaluation. I now understand better how API limits, model selection and automatic retries affect performance. Further testing is still needed. |
| 28/12/2026 | Connected the new visual interface to the existing Gemini backend and continued working on automatic model switching. I prepared a blind comparison between four Gemini models to evaluate their response quality and speed. | I have a functional visual chatbot connected to Gemini. However, the comparison was interrupted by a runtime error, so I still need to complete the evaluation. I also need to reconnect the persistent memory system and fully evaluate the integration of the conversational datasets in the new interface. |
