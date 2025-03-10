# Mitigation Strategy

## Acronyms

PE: Prompt Engineering
CoT: Chain-of-thought
RAG: Retrieval-Augmented Generation
SFT: Supervised Fine-Tuning
RLHF: Reinforcement Learning from Human Feedback
RLAIF: Reinforcement Learning from AI Feedback
DPO: Direct Preference Optimization

## Our Definition

- **Data**
  - Bias Mitigation
  - Annotation Enrichment
  - Data Filtering and Cleansing
  - **RAG**: [Paper](https://arxiv.org/pdf/2312.10997)
- **Model**
  - Vision Encoder
    - Scaling-up Resolution
    - Perceptual Enhancement
  - Connection Module
  - LLM
    - Decoding
    - **Alignment**: [Paper](https://arxiv.org/pdf/2407.16216)
- **Training**
  - Supervision
    - SFT
  - DPO
  - Reinforcement Learning
    - Automatic Metric-based Optimization
    - **RLHF**: [Paper](https://arxiv.org/pdf/2407.16216)
    - **RLAIF**: [Paper](https://arxiv.org/pdf/2407.16216)
- **Inference**
  - Generation Intervention
    - Decoding
      - Factuality Enhanced Decoding
      - Faithfulness Enhanced Decoding
    - **CoT**: [Paper](https://arxiv.org/pdf/2409.12183)
    - External Knowledge - 1
  - Post-hoc Correction / Post-processing
    - External Knowledge - 2

## Questions

- How do seperate things listed in **Model** part from those in **Training** and **Inference**?
  - Can we just assume it's all about *Model Editing*? Then it will work for both Vision Encoder and LLM?
  - But most **Training** and **Inference** related papers (for example, decoding and alignment) are aimed for LLMs, not LVLMs.
- Hard to tell whether to treat DPO as part of RLHF.
- We have External Knowledge in both generating and post-hoc processes.

## Related Examples

### Siren’s Song in the AI Ocean

It categorizes mitigation works based on the timing of their application within the LLM life cycle.

![sources and mitigation strategies](./img/Siren’s%20Song%20in%20the%20AI%20Ocean,%20Fig%202.png)

- **Pre-training**
- **SFT**
- **RLHF**: [Paper](https://arxiv.org/pdf/2407.16216)
- **Inference**
  - Designing Decoding Strategies
  - Resorting to External Knowledge
    ![resorting to external knowledge](./img/Siren’s%20Song%20in%20the%20AI%20Ocean,%20Tab%2010.png)
  - Exploiting Uncertainty
- **Others**
  - Multi-Agent Interaction
  - **PE**: [Paper](https://arxiv.org/pdf/2402.07927)
  - Analyzing LLMs’ Internal States
  - HITL (Human-in-the-Loop)
  - Optimizing Model Architecture

### A Survey on Hallucination in Large Language Models

It categorizes mitigation methods based on the underlying causes of hallucinations.

![hallucination mitigation structure](./img/A%20Survey%20on%20Hallucination%20in%20LLMs,%20Fig%201.png)

- **Data**
  - Data Filtering
  - Model Editing
  - **RAG**: [Paper](https://arxiv.org/pdf/2312.10997)
- **Training**
  - Pre-training
  - **Alignment**: SFT & RLHF; [Paper](https://arxiv.org/pdf/2407.16216)
- **Inference**
  - Factuality Enhanced Decoding
  - Faithfulness Enhanced Decoding

### Survey of Hallucination in Natural Language Generation

- **Data**:
  - Pretraining
  - Instruction-tuning
  - Reward Model Training
  - **RAG**: [Paper](https://arxiv.org/pdf/2312.10997)
- **Modeling and Inference**
  - SFT & **RLHF**: [Paper](https://arxiv.org/pdf/2407.16216)
  - Model Editing
  - Decoding
  - **CoT**: [Paper](https://arxiv.org/pdf/2409.12183)
  - Post-processing
  - Ensemble

### Hallucination of Multimodal Large Language Models

It systematically categorizes mitigation methods based on their properties and perspectives.

![hallucination mitigation structure](./img/Hallucination%20of%20Multimodal%20LLMs,%20Fig%201.png)

- **Data**
- **Model**
  - Scale-up Resolution
  - Versatile Vision Encoders
  - Dedicated Module
- **Training**
  - Supervision
  - Reinforcement Learning
    - Automatic Metric-based Optimization
    - **RLHF**: [Paper](https://arxiv.org/pdf/2407.16216)
    - **RLAIF**: [Paper](https://arxiv.org/pdf/2407.16216)
  - Unlearning
- **Inference**
  - Generation Intervention
    - Contrastive Decoding
    - Guided Decoding
    - Others
  - Post-hoc Correction

### A Survey on Hallucination in Large Vision-Language Models

![causes and mitigation strategies](./img/A%20Survey%20on%20Hallucination%20in%20Large%20VLMs,%20Fig%203.png)

- **Data**
  - Bias Mitigation
  - Annotation Enrichment
- **Vision Encoder**
  - Scaling-up Resolution
  - Perceptual Enhancement
- **Connection Module**
  - Connection Module
  - Alignment
- **LLM**
  - Decoding
  - **Alignment**: [Paper](https://arxiv.org/pdf/2407.16216)
- **Post-processing**

### A Comprehensive Survey of Hallucination Mitigation Techniques in Large Language Models

![hallucination mitigation techniques](./img/A%20Comprehensive%20Survey%20of%20Hallucination%20Mitigation%20Tech%20in%20LLMs,%20Fig%201.png)

- **PE**: [Paper](https://arxiv.org/pdf/2402.07927)
  - **RAG**: [Paper](https://arxiv.org/pdf/2312.10997)
  - Self-refinement through feedback and reasoning
  - Prompt Tuning
- **Model**
  - Decoding
  - Knowledge Graph
  - Faithfulness based loss function
  - SFT
