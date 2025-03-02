# Mitigation Strategy

PE: Prompt Engineering
CoT: Chain-of-thought
RAG: Retrieval-Augmented Generation
SFT: Supervised Fine-Tuning
RLHF: Reinforcement Learning from Human Feedback
RLAIF: Reinforcement Learning from AI Feedback

## Definition

### Siren’s Song in the AI Ocean

It categorizes mitigation works based on the timing of their application within the LLM life cycle.

![sources and mitigation strategies](./img/Siren’s%20Song%20in%20the%20AI%20Ocean,%20Fig%202.png){: width="60%"}

- **Pre-training**
- **SFT**
- **RLHF**: [Paper](https://arxiv.org/pdf/2407.16216)
- **Inference**
  - Designing Decoding Strategies
  - Resorting to External Knowledge
    ![resorting to external knowledge](./img/Siren’s%20Song%20in%20the%20AI%20Ocean,%20Tab%2010.png){: WIDTH="70%"}
  - Exploiting Uncertainty
- **Others**
  - Multi-Agent Interaction
  - **PE**: [Paper](https://arxiv.org/pdf/2402.07927)
  - Analyzing LLMs’ Internal States
  - HITL (Human-in-the-Loop)
  - Optimizing Model Architecture

### A Survey on Hallucination in Large Language Models

It categorizes mitigation methods based on the underlying causes of hallucinations.

![hallucination mitigation structure](./img/A%20Survey%20on%20Hallucination%20in%20LLMs,%20Fig%201.png){: width="70%"}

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

![hallucination mitigation structure](./img/Hallucination%20of%20Multimodal%20LLMs,%20Fig%201.png){: width="70%"}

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

![causes and mitigation strategies](./img/A%20Survey%20on%20Hallucination%20in%20Large%20VLMs,%20Fig%203.png){: width="70%"}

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
