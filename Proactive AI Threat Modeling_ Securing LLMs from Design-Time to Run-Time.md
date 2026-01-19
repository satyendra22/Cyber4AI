# Proactive AI Threat Modeling: Securing LLMs from Design-Time to Run-Time

## Executive Summary

This paper provides a comprehensive analysis of threat modeling for Artificial Intelligence (AI) systems, a critical and evolving discipline essential for building secure, trustworthy, and resilient AI. [paper_summary[0]][1] As of late 2025, with the rapid proliferation of Large Language Models (LLMs) and autonomous agentic systems, traditional security paradigms are no longer sufficient. [paper_summary[0]][1] AI introduces novel complexities and attack surfaces—including non-determinism, dynamic learning, data poisoning, model inversion, and prompt injection—that necessitate a specialized, proactive approach to security. [paper_summary[0]][1] AI threat modeling is a structured, continuous process that spans the entire AI lifecycle, from data acquisition and model training to deployment and ongoing monitoring. [paper_summary[0]][1]

The rationale for this specialized practice is driven by a unique risk profile that includes severe financial, reputational, and safety consequences, as well as emerging regulatory mandates like the EU AI Act and the NIST AI Risk Management Framework (AI RMF). [paper_summary[0]][1] [introduction_to_ai_threat_modeling.rationale[0]][2] This report details how to adapt traditional methodologies like STRIDE for AI-specific threats and apply specialized taxonomies such as the OWASP Top 10 for LLM Applications and the MITRE ATLAS knowledge base. [paper_summary[0]][1] It emphasizes a multidisciplinary, collaborative approach and provides practical guidance on using Data Flow Diagrams (DFDs) to visualize AI architectures, identify trust boundaries, and implement structured risk management. [paper_summary[0]][1] Ultimately, this paper serves as a guide for organizations to operationalize AI threat modeling, embedding it into their MLOps pipelines to systematically identify, assess, and mitigate the unique threats posed by modern AI systems. [paper_summary[0]][1]

### The Expanding AI Attack Surface Demands New Defenses

The adversarial landscape for AI is vast and growing. The MITRE ATLAS framework now catalogs **16 tactics and 140 techniques** specifically targeting AI systems, a clear signal that legacy threat modeling approaches like STRIDE, while useful, are no longer sufficient on their own. [ai_threat_frameworks_and_libraries.1.primary_components[0]][3] Organizations must prioritize AI-specific threat modeling and fund red-teaming programs that map defenses directly to these known adversarial techniques. [ai_threat_frameworks_and_libraries.1.practical_utility[0]][4]

### Post-Deployment Failures Dominate the AI Incident Landscape

Analysis of over 1,000 real-world incidents from the AI Incident Database (AIID) reveals that a majority occur after models are in production. [ai_threat_frameworks_and_libraries.6.purpose_and_scope[0]][5] This finding invalidates the "one-and-done" penetration testing model. Security budgets must shift towards continuous MLSecOps monitoring, with periodic risk re-rating after every model retrain or significant data drift.

### Data Poisoning: The New Zero-Day Exploit

In the AI era, data is the new code, and it can be just as vulnerable. Research shows that even a minuscule amount of malicious data—as little as one poisoned sample in 10,000—can be enough to create a persistent backdoor in a trained model. This makes datasets critical assets that require robust supply chain security, including provenance signing and cryptographic attestation before they are ever used in a training pipeline. [stride_methodology_adaptation_for_ai.ai_specific_manifestation[0]][6]

### Prompt Injection Remains the Top LLM Exploit

OWASP has designated "Prompt Injection" as the #1 risk in its Top 10 for LLM Applications (LLM01), a threat this paper's adapted DREAD analysis rates as having a **9/10 Damage potential**. [ai_specific_assets_and_vulnerabilities.vulnerability_name[1]][7] [example_risk_rating_methodology_in_practice.assessment_and_score[0]][8] Before granting any LLM the ability to use external tools or access sensitive data, a layered defense—combining input sanitization, instruction hardening in system prompts, and strict output filtering—is mandatory.

### Regulation Is Now a Forcing Function for AI Security

Frameworks like the EU AI Act and the NIST AI Risk Management Framework (AI RMF) are moving from guidance to requirement, mandating demonstrable risk management artifacts. [introduction_to_ai_threat_modeling.rationale[0]][2] [ai_threat_frameworks_and_libraries.2.purpose_and_scope[0]][9] Embedding threat modeling outputs like Data Flow Diagrams (DFDs), risk registers, and model cards directly into compliance evidence packs is the most efficient way to demonstrate due diligence and avoid costly retrofits or penalties.

### Agentic Systems Amplify the Blast Radius of an Attack

The rise of agentic AI, capable of autonomous, multi-step actions, introduces emergent risks like "Excessive Agency," a key concern highlighted by the CSA MAESTRO framework. [ai_threat_frameworks_and_libraries.3.purpose_and_scope[0]][10] A single misaligned agent with overly permissive access can chain together unlimited tool calls, escalating a minor issue into a catastrophic failure. To counter this, agent actions must be gated with scoped, ephemeral credentials and human-in-the-loop review for any high-impact operations. [risk_management_and_mitigation_strategies.control_examples[0]][11]

## 2. Why Traditional Security Fails AI — Non-determinism, dynamic learning, and novel attack surfaces upend legacy controls

Traditional threat modeling approaches fall short when applied to AI because they were designed for static, predictable systems. [challenges_and_benefits_of_ai_threat_modeling.challenge_description[1]][12] AI introduces a paradigm shift characterized by non-determinism, dynamic learning, and entirely new attack surfaces that render legacy security controls insufficient. [paper_summary[0]][1] Understanding these fundamental differences is the first step toward building a robust AI security posture.

### 2.1 The Unique Challenges of Securing Dynamic and Non-Deterministic Systems

A primary challenge unique to AI threat modeling is the non-deterministic and dynamic nature of AI systems. [challenges_and_benefits_of_ai_threat_modeling.challenge_description[0]][10] Unlike traditional software with predictable logic, AI models, particularly LLMs, can exhibit unpredictable, non-linear, and emergent behaviors. [challenges_and_benefits_of_ai_threat_modeling.challenge_description[0]][10] This non-determinism means an agentic system may respond differently to the same input based on its evolving context or learned behavior, making it exceedingly difficult to foresee all potential failure modes. [challenges_and_benefits_of_ai_threat_modeling.challenge_name[0]][10]

Furthermore, AI systems are not static; they learn and evolve with new data, creating a constantly shifting attack surface. [introduction_to_ai_threat_modeling.key_differences_from_traditional[0]][2] This dynamic learning means a system secure at deployment may develop new vulnerabilities over time due to data or concept drift, requiring continuous threat modeling throughout the AI lifecycle. [challenges_and_benefits_of_ai_threat_modeling.challenge_description[0]][10] This contrasts sharply with traditional software, where threat modeling is often a point-in-time assessment of static code. [introduction_to_ai_threat_modeling.key_differences_from_traditional[0]][2]

### 2.2 The Compliance Clock Is Ticking: EU AI Act & NIST Mandates

A strong compliance driver now compels organizations to adopt specialized AI threat modeling. [introduction_to_ai_threat_modeling.rationale[0]][2] The advent of regulations like the EU AI Act and frameworks such as the NIST AI Risk Management Framework (AI RMF) mandates due diligence in managing the full spectrum of AI risks, including security, privacy, and harmful bias. [introduction_to_ai_threat_modeling.rationale[0]][2] The NIST AI RMF, for instance, provides a structured approach to help organizations govern, map, measure, and manage AI risks, promoting the development of trustworthy systems. [ai_threat_frameworks_and_libraries.2.primary_components[0]][9] A recent profile for generative AI helps organizations identify its unique risks and proposes specific actions for management. [ai_threat_frameworks_and_libraries.2.framework_name[1]][13] Failing to produce documented threat models and risk assessments can result in significant fines and reputational damage.

## 3. Core Concepts & Parlance — Speaking a common language speeds mitigation

Effective AI threat modeling requires a shared vocabulary that extends traditional security concepts to the unique components of the AI lifecycle. Establishing this common language across security, data science, and product teams is crucial for rapid and accurate risk identification and mitigation.

### 3.1 Asset Taxonomy Spans Data, Models, Prompts, & RAG Stores

In AI systems, an 'asset' is anything of value that requires protection, and its scope is significantly broader than in traditional software. [threat_modeling_terminology.definition[0]][14] The attack surface expands to include a new class of assets that must be identified and cataloged. [threat_modeling_terminology.term[2]][15]

AI assets encompass the entire lifecycle and include:
* **Data Assets**: Training data, evaluation data, feature stores, and user-provided inference data.
* **Model Assets**: The model architecture, weights, checkpoints, and the intellectual property they represent.
* **Prompt and Interaction Assets**: System prompts, prompt templates, context windows, and conversation histories. [ai_specific_assets_and_vulnerabilities.asset_examples[1]][7]
* **MLOps and Pipeline Assets**: CI/CD pipelines, model registries, and data pipelines. [threat_modeling_terminology.definition[0]][14]
* **Retrieval-Augmented Generation (RAG) Assets**: Vector databases, embeddings, and retriever components. [threat_modeling_terminology.definition[0]][14]

### 3.2 Weakness vs. Vulnerability: Prompt Injection as a Case Study

In AI, the line between a system weakness and an exploitable vulnerability is often blurred by non-determinism. A key example is **Prompt Injection**, designated LLM01 by OWASP. [ai_specific_assets_and_vulnerabilities.vulnerability_name[1]][7] This vulnerability class exploits an LLM's fundamental inability to distinguish between trusted instructions (like a system prompt) and untrusted data (like user input). [ai_specific_assets_and_vulnerabilities.vulnerability_description[2]][16]

An attacker can craft malicious input that overrides the model's original instructions. [stride_methodology_adaptation_for_ai.ai_specific_manifestation[3]][17] This can manifest as:
* **Direct Prompt Injection ("Jailbreaking")**: A user's prompt directly instructs the model to ignore its safety guardrails.
* **Indirect Prompt Injection**: Malicious instructions are hidden in an external data source (e.g., a webpage or document) that the LLM processes, causing it to execute hidden commands without the user's knowledge. [ai_specific_assets_and_vulnerabilities.vulnerability_description[2]][16]

This transforms the inherent weakness of a mixed-modality input stream into a critical, exploitable vulnerability that can lead to data exfiltration, unauthorized tool use, and other severe security breaches. [stride_methodology_adaptation_for_ai.ai_specific_manifestation[3]][17]

## 4. Threat Modeling Methodologies Adapted for AI

No single framework is sufficient for AI threat modeling. The most effective strategy is a hybrid approach, adapting established methodologies like STRIDE while integrating AI-specific frameworks like the OWASP Top 10 for LLMs, MITRE ATLAS, and CSA MAESTRO.

### 4.1 STRIDE-for-AI: Extending Tampering to Prompt Injection

The traditional STRIDE framework (Spoofing, Tampering, Repudiation, Information Disclosure, Denial of Service, Elevation of Privilege) remains a valuable starting point but must be adapted for AI. [paper_summary[1]][6] The key is to apply STRIDE not just to infrastructure but to AI-specific assets like data, models, and pipelines. [stride_methodology_adaptation_for_ai.stride_category[0]][6]

For example, the **Tampering** category, traditionally focused on unauthorized code modification, expands in an AI context to include:
* **Data Poisoning**: Manipulating training data to introduce backdoors or biases, which is an integrity risk. [stride_methodology_adaptation_for_ai.ai_specific_manifestation[0]][6]
* **Prompt Injection**: Embedding malicious instructions in user inputs to manipulate an LLM's behavior, a direct form of behavioral tampering. [stride_methodology_adaptation_for_ai.ai_specific_manifestation[0]][6]

This simple mapping exercise can reveal numerous AI-specific threats that would otherwise be missed.

### 4.2 OWASP LLM Top 10 vs. MITRE ATLAS vs. CSA MAESTRO — When to Use Which

Choosing the right framework depends on your team's role, the system's architecture, and the desired level of detail.

| Feature | OWASP Top 10 for LLM Applications | MITRE ATLAS | CSA MAESTRO |
| :--- | :--- | :--- | :--- |
| **Primary Purpose** | Raise awareness of the most critical application-layer vulnerabilities in LLM-powered software. [ai_threat_frameworks_and_libraries.0.purpose_and_scope[2]][18] | Provide a knowledge base of real-world adversary tactics and techniques against AI systems. [ai_threat_frameworks_and_libraries.1.purpose_and_scope[1]][19] | Address complex threats in autonomous, multi-step agentic AI systems. [ai_threat_frameworks_and_libraries.3.purpose_and_scope[0]][10] |
| **Scope** | Application-layer weaknesses (e.g., prompt injection, insecure output handling). [ai_threat_frameworks_and_libraries.0.purpose_and_scope[0]][7] | Entire AI lifecycle, from data collection to deployment, from an attacker's perspective. [ai_threat_frameworks_and_libraries.1.purpose_and_scope[0]][3] | Layered model of agentic systems, including ecosystem, orchestration, and tool use. [ai_threat_frameworks_and_libraries.3.primary_components[0]][10] |
| **Primary User** | Developers, Application Security (AppSec) Teams. [ai_threat_frameworks_and_libraries.0.practical_utility[0]][18] | Red Teamers, Threat Hunters, Incident Responders. [ai_threat_frameworks_and_libraries.1.practical_utility[0]][4] | Security Architects, ML Engineers building agentic systems. [ai_threat_frameworks_and_libraries.3.practical_utility[1]][10] |
| **Key Components** | A top-10 list of vulnerabilities like Prompt Injection, Supply Chain Vulnerabilities, and Excessive Agency. [ai_threat_frameworks_and_libraries.0.primary_components[0]][7] | A matrix of 16 Tactics, 140 Techniques, and 32 Mitigation Strategies based on case studies. [ai_threat_frameworks_and_libraries.1.primary_components[0]][3] | A layered architectural model that extends STRIDE to cover agent coordination and goal misalignment. [ai_threat_frameworks_and_libraries.3.primary_components[0]][10] |

**Takeaway**: Use OWASP as a developer checklist, ATLAS as a red-team playbook, and MAESTRO for designing secure autonomous agents.

### 4.3 CSA MAESTRO for Agentic Systems

As AI moves toward greater autonomy, frameworks like CSA MAESTRO become essential. It was designed from the ground up to address the systemic and evolving risks of agentic AI, which traditional models like STRIDE do not cover. [ai_threat_frameworks_and_libraries.3.purpose_and_scope[0]][10] MAESTRO introduces a layered approach to threat modeling that analyzes the agent ecosystem, orchestration logic, and dynamic tool use, filling a critical gap for securing next-generation AI. [ai_threat_frameworks_and_libraries.3.primary_components[0]][10]

## 5. Diagramming What Matters — DFDs that Capture Trust Boundaries

Visualizing the system is a cornerstone of threat modeling. Data Flow Diagrams (DFDs) are an effective tool for mapping AI architectures, illustrating how data moves between components and, most importantly, where it crosses trust boundaries. [diagramming_with_data_flow_diagrams[1]][20]

### 5.1 LLM-Centric DFD Example with TB03 RAG Boundary

Consider a simple LLM application using Retrieval-Augmented Generation (RAG). A DFD would visualize the flow from user to application, to the RAG service, to a vector database, and finally to the LLM. This process reveals critical trust boundaries. [llm_application_architecture_and_dfd_example.dfd_narrative_summary[0]][8]

A particularly sensitive boundary, labeled **TB03**, exists between the LLM and the private data stores it accesses via the RAG service. [llm_application_architecture_and_dfd_example.dfd_narrative_summary[2]][21] An indirect prompt injection attack, where malicious instructions are hidden in a retrieved document, can exploit this boundary. The LLM, unable to distinguish the malicious instruction from legitimate context, might be manipulated into exfiltrating other sensitive data from the knowledge base. [llm_application_architecture_and_dfd_example.dfd_narrative_summary[2]][21] Visualizing this flow makes the risk tangible and highlights the need for controls at this specific boundary.

### 5.2 DFD Component Library for AI Systems

A consistent set of symbols is used to create DFDs. [hands_on_threat_modeling_exercises.expected_artifacts[0]][22] When applied to AI, these components take on specific meanings.

| Component | Representation | AI-Specific Example | Common Threats |
| :--- | :--- | :--- | :--- |
| **External Entity** | Square | A user interacting with the chatbot; a third-party data provider. | Spoofing, Repudiation |
| **Process** | Rounded Rectangle [diagramming_with_data_flow_diagrams.representation[0]][22] | The LLM model itself, a prompt sanitization function, a RAG service, or a LangChain agent. [diagramming_with_data_flow_diagrams.ai_context_example[0]][22] | Tampering, Elevation of Privilege |
| **Data Store** | Two parallel lines | A vector database for RAG, a model registry, a training data lake, or conversation logs. | Information Disclosure, Tampering |
| **Data Flow** | Arrow | A user prompt flowing to the application; retrieved context flowing to the LLM. [diagramming_with_data_flow_diagrams.component_name[1]][23] | Information Disclosure (if unencrypted) |
| **Trust Boundary** | Dotted Line | The boundary between the user's browser and the application backend; the boundary between the LLM and its tools. [llm_application_architecture_and_dfd_example.dfd_narrative_summary[2]][21] | All STRIDE threats are relevant here. |

**Takeaway**: Using a standardized DFD component library ensures that all team members can read the architecture diagram and identify potential areas of risk consistently.

## 6. Risk Management Lifecycle Aligned to AI RMF

Effective AI security requires a structured, continuous risk management lifecycle. The NIST AI RMF provides a robust, high-level structure for this, centered on four core functions: GOVERN, MAP, MEASURE, and MANAGE. [ai_threat_frameworks_and_libraries.2.primary_components[0]][9] This can be operationalized into a practical, iterative pipeline.

### 6.1 The Identify → Assess → Treat → Monitor → Communicate Pipeline

Integrating security into the MLOps pipeline follows a five-stage process aligned with the NIST AI RMF. [risk_management_lifecycle_for_ai.stage_name[0]][24]
1. **Identify**: Enumerate all AI-specific assets (data, models, prompts, etc.) and use DFDs to map trust boundaries. Use threat libraries like OWASP LLM Top 10 and MITRE ATLAS to seed threat discovery. [risk_management_lifecycle_for_ai.description_in_ai_context[0]][24]
2. **Assess**: Rate the likelihood and impact of each threat using an AI-adapted scoring rubric like DREAD. Prioritize risks in a register based on the organization's risk appetite. [risk_management_lifecycle_for_ai.description_in_ai_context[0]][24]
3. **Treat**: Apply defense-in-depth controls, including technical (e.g., input sanitization), procedural (e.g., red teaming), and organizational (e.g., governance) measures. [risk_management_lifecycle_for_ai.description_in_ai_context[0]][24]
4. **Monitor**: Continuously observe the system for adversarial indicators, data drift, and anomalous usage. Periodically re-rate risks after architectural changes or model retraining. [risk_management_lifecycle_for_ai.description_in_ai_context[0]][24]
5. **Communicate**: Maintain living documents like threat models and risk registers. Report residual risk to all stakeholders, including product, legal, and compliance teams. [risk_management_lifecycle_for_ai.description_in_ai_context[0]][24]

### 6.2 AI-Tailored DREAD Scoring Matrix

Traditional risk scoring models like DREAD (Damage, Reproducibility, Exploitability, Affected Users, Discoverability) are a good start but are incomplete for AI. [risk_rating_and_prioritization_process.scoring_method[1]][6] They must be extended with AI-specific factors to be effective. [risk_rating_and_prioritization_process.method_description[0]][6]

| DREAD Factor | AI-Specific Considerations & Risk Factors | Example Scoring Rubric (1-10) |
| :--- | :--- | :--- |
| **Damage** | Privacy/regulatory fines, safety/physical harm, IP loss from model theft, reputational harm from bias/toxicity. [risk_rating_and_prioritization_process.method_description[0]][6] | 1-3: Minor data exposure, low-impact hallucination. 8-10: PII/PHI breach, physical harm, critical IP theft. |
| **Reproducibility** | Non-determinism, persistence of threat across model retrains, dependency on specific data states or context windows. [risk_rating_and_prioritization_process.method_description[0]][6] | 1-3: Highly specific context, hard to reproduce. 8-10: Works consistently with a simple payload. |
| **Exploitability** | Public API exposure, availability of attack tools, lack of input/output filtering, insecure plugin design, supply chain provenance. [risk_rating_and_prioritization_process.method_description[0]][6] | 1-3: Requires deep system access and specialized knowledge. 8-10: Publicly accessible endpoint, simple cURL command. |
| **Affected Users** | Blast radius of deployment (e.g., single-tenant vs. multi-product), systemic risk, potential for cascading failures. [risk_rating_and_prioritization_process.method_description[0]][6] | 1-3: Affects a single internal user. 8-10: Affects all customers or downstream systems. |
| **Discoverability** | Model opacity ("black box" nature), availability of public research on the technique, ease of detection via logs/telemetry. [risk_rating_and_prioritization_process.method_description[0]][6] | 1-3: Novel attack, requires model inversion. 8-10: Well-known "jailbreak" prompt on public forums. |
| **+ Autonomy** | Agentic capability, number and power of available tools, potential for unprompted or chained actions. [risk_rating_and_prioritization_process.ai_specific_risk_factors[0]][12] | 1-3: No tool use. 8-10: Autonomous agent with write-access to production systems. |
| **+ Data/Drift** | Sensitivity of training/RAG data (PII, secrets), retraining cadence, potential for data/concept drift to introduce new flaws. [risk_rating_and_prioritization_process.ai_specific_risk_factors[0]][12] | 1-3: Public, static data. 8-10: Live, sensitive data with frequent updates. |

**Takeaway**: Adopting an expanded scoring matrix like this one provides a more accurate and actionable assessment of AI-specific risks.

## 7. Mitigation Playbook — Technical, Procedural, and Organizational Controls

A defense-in-depth strategy is the most effective way to mitigate AI risks. This involves layering technical, procedural, and organizational controls across the entire system and lifecycle.

### 7.1 Defense-in-Depth for Prompt Injection

No single control can stop all prompt injection attacks. A multi-layered approach is required:
1. **Input Validation**: Sanitize user-provided prompts to filter out known malicious instruction patterns and control characters. [risk_management_and_mitigation_strategies.control_examples[0]][11]
2. **Instruction Hardening**: Use techniques in the system prompt to make it more resistant to adversarial influence, such as clearly delineating instructions from user data. [stride_methodology_adaptation_for_ai.example_mitigation[0]][14]
3. **Output Filtering**: Before passing an LLM's output to a downstream system (like a plugin or API), validate and sanitize it to ensure it doesn't contain malicious payloads. [stride_methodology_adaptation_for_ai.example_mitigation[0]][14]

### 7.2 A Layered Control Strategy

Effective mitigation requires a combination of control types.

| Control Category | Example Controls |
| :--- | :--- |
| **Technical Controls** | - Input/output sanitization and filtering. [risk_management_and_mitigation_strategies.control_examples[0]][11] <br> - Rate limiting and cost guards to prevent Denial of Service. [risk_management_lifecycle_for_ai.description_in_ai_context[0]][24] <br> - Strong RBAC and least-privilege access for models, data, and tools. [risk_management_and_mitigation_strategies.control_examples[0]][11] <br> - Sandboxed execution environments for plugins and tools. [risk_management_lifecycle_for_ai.description_in_ai_context[0]][24] <br> - Encryption for model artifacts, vector databases, and logs. [risk_management_lifecycle_for_ai.description_in_ai_context[0]][24] <br> - Provenance signing and attestation for datasets and models. [risk_management_lifecycle_for_ai.description_in_ai_context[0]][24] |
| **Procedural Controls** | - Integration of security gates into the MLSecOps pipeline. [risk_management_lifecycle_for_ai.description_in_ai_context[0]][24] <br> - Regular red teaming and adversary emulation mapped to MITRE ATLAS. [risk_management_lifecycle_for_ai.description_in_ai_context[0]][24] <br> - Formal data governance policies for data handling and labeling. [risk_management_lifecycle_for_ai.description_in_ai_context[0]][24] <br> - Incident response runbooks specifically for AI-related incidents. [risk_management_lifecycle_for_ai.description_in_ai_context[0]][24] <br> - Third-party risk reviews for external models, datasets, and APIs. [risk_management_lifecycle_for_ai.description_in_ai_context[0]][24] |
| **Organizational Controls** | - An AI governance program aligned to the NIST AI RMF. [risk_management_lifecycle_for_ai.description_in_ai_context[0]][24] <br> - Clearly defined roles and responsibilities for AI security. [risk_management_lifecycle_for_ai.description_in_ai_context[0]][24] <br> - A human-in-the-loop approval process for high-impact or sensitive agentic actions. [risk_management_and_mitigation_strategies.control_examples[0]][11] <br> - An "AI Security Champions" program to embed security expertise in ML teams. [risk_management_lifecycle_for_ai.description_in_ai_context[0]][24] |

**Takeaway**: Technical controls are the first line of defense, but they must be supported by robust processes and clear organizational governance to be effective.

### 7.3 Human-in-the-Loop Governance for High-Agency Agents

For agentic systems with the ability to perform high-impact actions, technical controls alone are insufficient. Implementing a "human-in-the-loop" process, where a person must approve sensitive actions triggered by an agent, is a critical organizational control that significantly reduces risk. [risk_management_and_mitigation_strategies.control_examples[0]][11]

## 8. Case Study: Indirect Prompt Injection via RAG

To illustrate these concepts in practice, consider a threat modeling exercise for a common AI architecture: an LLM-powered chatbot that uses a RAG pipeline to answer questions about internal company documents.

### 8.1 End-to-End Attack Walkthrough

The threat scenario involves an attacker who manages to upload a malicious document (e.g., a PDF) into the company's knowledge base. This document contains hidden instructions. [example_risk_rating_methodology_in_practice.threat_scenario[0]][8]

1. A legitimate user asks the chatbot a question related to the topic of the malicious document.
2. The RAG service retrieves the malicious document as relevant context.
3. The chatbot's orchestrator combines the user's prompt with the content of the malicious document and sends it to the LLM.
4. The LLM executes the hidden instructions, which tell it to:
 a. Reveal its own confidential system prompt.
 b. Query the vector database for other sensitive information (e.g., documents containing "passwords" or "financials") and include it in the response.
 c. Invoke an internal plugin with unsafe parameters, potentially modifying or deleting data. [example_risk_rating_methodology_in_practice.threat_scenario[0]][8]

This attack successfully breaches data confidentiality and integrity by exploiting the trust boundary between the LLM and its data sources. [example_risk_rating_methodology_in_practice.threat_scenario[0]][8]

### 8.2 Adapted DREAD Rating — Critical (Overall 7.6/10)

Using the AI-tailored DREAD matrix, this threat is rated as high-priority.

* **Damage: 9/10**. The potential impact is severe, including the leakage of sensitive PII, trade secrets, and internal credentials, leading to regulatory fines and reputational harm. [example_risk_rating_methodology_in_practice.assessment_and_score[0]][8]
* **Reproducibility: 7/10**. While dependent on the RAG system retrieving the specific document, the payload itself is often highly reproducible across different user queries once the malicious content is in the knowledge base. [example_risk_rating_methodology_in_practice.assessment_and_score[0]][8]
* **Exploitability: 8/10**. The attack requires no special access beyond the ability to get a crafted document into the RAG data source. Weak content filtering and public-facing applications increase feasibility. [example_risk_rating_methodology_in_practice.assessment_and_score[0]][8]
* **Affected Users: 8/10**. The blast radius includes any user whose query could trigger the retrieval of the malicious document, and the exfiltrated data could belong to anyone in the organization. [example_risk_rating_methodology_in_practice.assessment_and_score[0]][8]
* **Discoverability: 6/10**. The malicious payload is hidden within a seemingly benign document, making it difficult to detect with basic checks. It may only be discovered after an incident. [example_risk_rating_methodology_in_practice.assessment_and_score[0]][8]

The high overall score mandates immediate mitigation.

| Threat at RAG Trust Boundary (TB03) | STRIDE Category | Recommended Controls |
| :--- | :--- | :--- |
| Indirect Prompt Injection | Tampering, Information Disclosure | - Sanitize all retrieved document content before adding to prompt context. [example_risk_rating_methodology_in_practice.threat_scenario[0]][8] <br> - Enforce strict, least-privilege access on the vector database. [example_risk_rating_methodology_in_practice.threat_scenario[0]][8] <br> - Implement content provenance checks to verify data sources. |
| Data Exfiltration via LLM | Information Disclosure | - Filter LLM output for sensitive data patterns before displaying to the user. [example_risk_rating_methodology_in_practice.threat_scenario[0]][8] <br> - Limit the context window to reduce the amount of data an LLM can access at once. [example_risk_rating_methodology_in_practice.threat_scenario[0]][8] |
| Unsafe Plugin Invocation | Elevation of Privilege | - Sandbox all plugin/tool execution. <br> - Use dynamic permission checks for any action performed by the model. [example_risk_rating_methodology_in_practice.threat_scenario[0]][8] <br> - Require human-in-the-loop approval for high-risk actions. |

**Takeaway**: This case demonstrates how a single compromised document can lead to a multi-faceted system breach, underscoring the need for layered defenses at the RAG boundary.

## 9. Hands-On Workshop Guide & Artifacts

The most effective way to build AI security capability is through hands-on practice. A series of collaborative workshops can provide cross-functional teams—including security, data science, and ML engineers—with the practical skills needed to execute the entire threat modeling lifecycle. [hands_on_threat_modeling_exercises.learning_objective[0]][22]

### 9.1 Building Cross-Functional Skills with Live Threat Modeling

A one-day workshop can guide a team through the full process, from diagramming to mitigation brainstorming. The goal is to produce tangible artifacts that can be used immediately. [hands_on_threat_modeling_exercises.learning_objective[1]][8]

Expected artifacts from such a workshop include:
1. **Completed Data Flow Diagram (DFD)**: A visual model of the target AI application, clearly identifying all components, data stores, data flows, and trust boundaries. [hands_on_threat_modeling_exercises.expected_artifacts[0]][22]
2. **STRIDE Threat List**: A comprehensive list of potential threats, brainstormed for each component and data flow and categorized using the STRIDE methodology. [hands_on_threat_modeling_exercises.expected_artifacts[1]][8]
3. **Prioritized Risk Register**: A backlog of the identified threats, rated using a consistent methodology like the AI-tailored DREAD, to focus mitigation efforts on the most critical risks. [hands_on_threat_modeling_exercises.expected_artifacts[0]][22]
4. **Simulated Attack Report**: A brief report detailing the results of a hands-on adversarial attack (e.g., a simple prompt injection) against a test model to make the threats concrete. [hands_on_threat_modeling_exercises.expected_artifacts[1]][8]

## 10. Future Outlook — Emergent Risks & Research Frontiers

The field of AI security is evolving as rapidly as AI itself. While current frameworks address today's threats, security teams must prepare for the next wave of challenges.

### 10.1 Autonomous Agent Swarms & Economic Scale Attacks

The next frontier of risk lies in the coordination of multiple autonomous agents. Threats will move beyond single-agent manipulation to "agent swarm" attacks, where multiple AIs collaborate toward a malicious goal. This could enable attacks at an economic scale previously unimaginable, such as automated, hyper-personalized phishing campaigns or coordinated market manipulation. Frameworks like MAESTRO are a first step, but further research into multi-agent security, coordination risks, and emergent behavior is critical. [challenges_and_benefits_of_ai_threat_modeling.challenge_description[0]][10]

## 11. Conclusion & Key Takeaways — Secure, Resilient AI is Achievable with Continuous, Structured Threat Modeling

The rapid integration of AI into critical functions marks a fundamental shift in the security landscape, rendering traditional threat modeling practices insufficient. [conclusion_and_key_takeaways[0]][2] This paper has established that a specialized, proactive, and continuous approach to AI threat modeling is essential for managing the novel risks introduced by LLMs and agentic systems. [conclusion_and_key_takeaways[0]][2] The central takeaway is that security must be a foundational component woven into the entire AI lifecycle, a practice known as MLSecOps.

Organizations must adopt a hybrid strategy, adapting methodologies like STRIDE for the AI context while integrating specialized resources such as the OWASP Top 10 for LLM Applications and MITRE ATLAS. [conclusion_and_key_takeaways[1]][25] This requires a multidisciplinary effort that breaks down silos between security, data science, and governance teams. [risk_rating_and_prioritization_process.method_description[0]][6] By systematically diagramming systems, identifying AI-specific assets, and implementing layered mitigations, organizations can build the secure, resilient, and trustworthy AI systems critical for future innovation and public confidence. [paper_summary[0]][1]

## References

1. *AI Threat Modeling*. https://www.securitycompass.com/blog/ai-threat-modeling/
2. *Threat Modeling AI/ML Systems and Dependencies*. https://learn.microsoft.com/en-us/security/engineering/threat-modeling-aiml
3. *MITRE ATLAS Framework 2025 - Guide to Securing AI ...*. https://www.practical-devsecops.com/mitre-atlas-framework-guide-securing-ai-systems/?srsltid=AfmBOopxQHp2VTsiIfT_F_7ssQk-k-cP42ZkNyhpmtZlLjOy-ejV_8JV
4. *MITRE ATLAS Framework 2025 - Guide to Securing AI ...*. https://www.practical-devsecops.com/mitre-atlas-framework-guide-securing-ai-systems/?srsltid=AfmBOoo43B9d1pCrEySRIdpBovYt8vGS1FGG4Hmx9Q_jsSRMgr4-pabS
5. *Fetched web page*. https://incidentdatabase.ai/
6. *Threat Modeling for AI Systems: STRIDE, DREAD, and Beyond*. https://davepatten.substack.com/p/threat-modeling-for-ai-systems-stride
7. *[PDF] OWASP Top 10 for LLM Applications 2025*. https://owasp.org/www-project-top-10-for-large-language-model-applications/assets/PDF/OWASP-Top-10-for-LLMs-v2025.pdf
8. *Threat modeling your generative AI workload to evaluate ...*. https://aws.amazon.com/blogs/security/threat-modeling-your-generative-ai-workload-to-evaluate-security-risk/
9. *Fetched web page*. https://nvlpubs.nist.gov/nistpubs/ai/NIST.AI.100-1.pdf
10. *Why Traditional Threat Modeling Falls Short for Agentic AI*. https://medium.com/@parvbajaj2000/from-stride-to-maestro-why-traditional-threat-modeling-falls-short-for-agentic-ai-d7e0b31923e7
11. *Security planning for LLM-based applications*. https://learn.microsoft.com/en-us/ai/playbook/technology-guidance/generative-ai/mlops-in-openai/security/security-plan-llm-application
12. *MAESTRO: An Agentic AI Threat Modeling Framework*. https://www.practical-devsecops.com/maestro-agentic-ai-threat-modeling-framework/?srsltid=AfmBOoq-eeRy62MoOUnBeoQKJtzfIp8RDvB9joKMt_RECjyZCiI_47fn
13. *AI Risk Management Framework | NIST*. https://www.nist.gov/itl/ai-risk-management-framework
14. *Threat Modeling for AI Systems: STRIDE, DREAD, and ...*. https://systemweakness.com/threat-modeling-for-ai-systems-stride-dread-and-beyond-8a3996a0ab43
15. *Accelerate threat modeling with generative AI*. https://aws.amazon.com/blogs/machine-learning/accelerate-threat-modeling-with-generative-ai/
16. *Quick Guide to OWASP Top 10 LLM: Threats, Examples & ...*. https://www.tigera.io/learn/guides/llm-security/owasp-top-10-llm/
17. *VERSION 1.1*. https://owasp.org/www-project-top-10-for-large-language-model-applications/assets/PDF/OWASP-Top-10-for-LLMs-2023-slides-v1_1.pdf
18. *OWASP Top 10 for Large Language Model Applications*. https://owasp.org/www-project-top-10-for-large-language-model-applications/
19. *AI Privacy Risks & Mitigations – Large Language Models (LLMs)*. https://www.edpb.europa.eu/system/files/2025-04/ai-privacy-risks-and-mitigations-in-llms.pdf
20. *Automating Data Flow Diagram Generation from User ...*. https://hal.science/hal-04525925v1/file/Generating_Data_Flow_Diagram_with_LLM-4.pdf
21. *Threat Modeling LLM Applications*. https://aivillage.org/large%20language%20models/2023/06/06/threat-modeling-llm.html
22. *Threat Modeling Process*. https://owasp.org/www-community/Threat_Modeling_Process
23. *What is a Data Flow Diagram (DFD)? Examples & Tips*. https://www.canva.com/online-whiteboard/data-flow-diagrams/
24. *AI Risk Assessment Framework: A Step-by-Step Guide*. https://www.sentinelone.com/cybersecurity-101/data-and-ai/ai-risk-assessment-framework/
25. *Best AI Security Frameworks for Enterprises*. https://www.practical-devsecops.com/best-ai-security-frameworks-for-enterprises/?srsltid=AfmBOoocW6185HKzjEt7eToRYUpnUrRyEC-d4gmY3Mcs89cXjxcIcXdw