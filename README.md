# Prompt Templates

A growing collection of reusable prompt templates for different use cases — starting with hiring/interview prep, with more categories to come as they take shape.

Each template is a self-contained system prompt you can drop into your LLM of choice (Claude, ChatGPT, etc.) to turn it into a specialized simulator, coach, or assistant for a specific task.

📺 **Watch it in action:** [First walkthrough video](https://youtu.be/CqU9zoV_IuU)

## How to use these templates

1. Open the `.md` file for the template you want.
2. Copy the full system prompt.
3. Paste it into a new conversation with your LLM (as the system prompt, or as the first message).
4. Fill in any bracketed placeholders (e.g. `[COMPANY_NAME]`, `[TARGET_ROLE]`) with your own details.
5. Follow the template's operational instructions to run the simulation/session.

## Categories

### 🎯 Hiring Process Simulation
Prompts for practicing every stage of a technical hiring process, from behavioral storytelling to live system design.

| Template | Description |
|---|---|
| [`hr_interview.md`](hiring-process-simulation/hr_interview.md) | Simulates a recruiter screening call — communication, business acumen, and professional trajectory. |
| [`elevator_pitch.md`](hiring-process-simulation/elevator_pitch.md) | Coaches you into a tight 60–90s "Present-Past-Future" elevator pitch tailored to a target company/role. |
| [`car_framework.md`](hiring-process-simulation/car_framework.md) | Turns a project into a structured Context-Action-Result story for behavioral interviews. |
| [`swe_technical_interview.md`](hiring-process-simulation/swe_technical_interview.md) | Full backend engineering technical interview: past experience, fundamentals, code review, live coding. |
| [`genai_technical_interview.md`](hiring-process-simulation/genai_technical_interview.md) | GenAI/ML systems technical interview covering LLMs, RAG, vector DBs, and agentic workflows. |
| [`ai_system_design.md`](hiring-process-simulation/ai_system_design.md) | AI/GenAI system design interview focused on retrieval, latency, cost, and security trade-offs. |
| [`traditional_system_design.md`](hiring-process-simulation/traditional_system_design.md) | Classic distributed-systems design interview (scalability, availability, resilience). |
| [`full_system_design_interview.md`](hiring-process-simulation/full_system_design_interview.md) | Combined backend + GenAI/RAG system design interview, 60 minutes. |
| [`technical_assessment.md`](hiring-process-simulation/technical_assessment.md) | Timed assessment proctor: MCQs plus SWE/Python/GenAI/algorithmic questions. |

### 🚧 More coming soon
Additional categories (e.g. general AI use cases) will be added here as they're built out.

## Repo structure

```
prompts-templates/
└── hiring-process-simulation/   # Interview & hiring prep prompts
    └── ...
```

New categories will get their own top-level folder, following the same pattern.
