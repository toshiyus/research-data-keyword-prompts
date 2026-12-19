# Prompts for Research Data Keyword Recommendation

This repository contains the prompts used in the experiments described in the following paper:

> **LLM-Based Keyword Recommendation for Improving Research Data Discoverability and Its Evaluation**  
> Toshiyuki Shimizu, Zijin Liu, and Yoichi Tomiura  
> 2027 IEEE International Conference on Big Data and Smart Computing (IEEE BigComp 2027)

## Prompt Files

| File | Description |
|---|---|
| [`prompts/common_system.txt`](prompts/common_system.txt) | Common system prompt used for all LLM calls |
| [`prompts/initial_generation.txt`](prompts/initial_generation.txt) | Initial generation of potential research use cases and keywords |
| [`prompts/researcher_a.txt`](prompts/researcher_a.txt) | Researcher A in Multi-view Deliberation (MD): Information Retrieval |
| [`prompts/researcher_b.txt`](prompts/researcher_b.txt) | Researcher B in MD: Metadata and Scholarly Communication |
| [`prompts/researcher_c.txt`](prompts/researcher_c.txt) | Researcher C in MD: Research Data Usage |
| [`prompts/researcher_sd.txt`](prompts/researcher_sd.txt) | Researcher in Single-view Deliberation (SD) |
| [`prompts/moderator.txt`](prompts/moderator.txt) | Moderator for integrating Researcher reviews in MD and SD |

The common system prompt is used for all LLM calls, while the other prompts are used in the corresponding processes.
