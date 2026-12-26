
# Behrooz Razeghi

**Machine Learning · Information Theory · Data Privacy · Trustworthy AI**

I am a researcher and engineer with a background in electrical engineering, mathematics, and computer science. My work combines theoretical analysis, algorithm development, and empirical evaluation in machine learning, information theory, and signal processing, with a focus on data privacy and trustworthy AI.

[Website](https://www.behroozrazeghi.com/) · [Google Scholar](https://scholar.google.com/citations?user=MR0G8WgAAAAJ) · [ORCID](https://orcid.org/0000-0001-9568-4166) · [LinkedIn](https://www.linkedin.com/in/behroozrazeghi/)

## Research Interests

- **Core Areas:** Machine Learning, Information Theory, Signal Processing
- **Focused Topics:** Data Privacy, Trustworthy AI, AI Safety and Alignment, AI Agents, Federated Learning
- **Application Domains:** Healthcare and Digital Medicine, Biometrics, Communication Systems

## Selected Research

### DP-SPIN

A summary of private text, such as complaints or reviews, can reveal information about individual records. DP-SPIN first releases a differentially private plan: a list of themes with noisy weights. A language model or a template then writes the summary from the plan alone, so the summary has the same privacy guarantee as the plan.

[Paper](https://arxiv.org/abs/2609.16283) · [Code](https://github.com/BehroozRazeghi/dp-spin)

### ScoreShield

Systems for search and face recognition return similarity scores between embeddings, and these scores can reveal whether a particular record is in the database. ScoreShield releases them with differential privacy: it adds calibrated Gaussian noise, then projects the result onto the set of valid cosine similarities.

[Paper](https://arxiv.org/abs/2607.25041) · [Code](https://github.com/BehroozRazeghi/scoreshield)

### Deep Privacy Funnel

Face recognition embeddings can encode attributes such as gender or race in addition to identity. This work trains discriminative and generative models that limit the information an embedding carries about a chosen attribute, with a parameter that controls the trade-off against utility.

[Paper](https://arxiv.org/abs/2404.02696) · [Code](https://github.com/BehroozRazeghi/DeepPrivacyFunnelModel)

### Bottlenecks CLUB

A learned representation can be described by three quantities: how much information it keeps about the data (complexity), about a sensitive attribute (leakage), and about the task (utility). CLUB optimizes utility and leakage under a complexity constraint, and includes the information bottleneck and the privacy funnel as special cases.

[Paper](https://arxiv.org/abs/2207.04895) · [Code](https://github.com/BehroozRazeghi/Bottlenecks-CLUB)

### Soft GRAND under Channel Uncertainty

Guessing Random Additive Noise Decoding (GRAND) corrects transmission errors by testing candidate noise patterns, most likely first, until it finds a valid codeword. When the channel is not known exactly, the most likely order is ambiguous. This work derives a testing order that is minimax over the possible channels for a rank-based criterion, and gives conditions under which the error exponent of the known-channel order is preserved.

[Paper](https://arxiv.org/abs/2609.29688) · [Data](https://github.com/BehroozRazeghi/soft-grand-channel-uncertainty)

## Contact

For research inquiries and collaborations: **behrooz [dot] razeghi [at] gmail [dot] com**
