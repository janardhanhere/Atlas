# Atlas

Atlas is a plug-and-play deep research agent built for the LangGraph and LangChain ecosystem.

It is easily configurable — tools, prompts, LLMs, and sub-agents can be swapped or composed with minimal setup.
Inspired by ChatGPT Deep Research and Perplexity Deep Research, Atlas enables structured, multi-step investigation with fast iteration and clear control over reasoning flow.

Designed to drop into existing LangGraph workflows and scale from simple queries to deep research tasks.
Open a PR to collaborate.

atlas deep research agent can run inside the lg-deploy runtime 

High level:

```mermaid
graph TB
    subgraph Runtime["lg-deploy Runtime"]
        Atlas["Atlas Deep Research Agent"]
    end

    subgraph Ecosystem["ecosystem"]
        LangGraph["LangGraph"]
        LangChain["LangChain"]
        Workflows["LangGraph Workflows"]
    end

    Atlas --> LangGraph
    Atlas --> LangChain
    LangGraph --> Workflows


