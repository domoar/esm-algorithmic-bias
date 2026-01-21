# Algorithmic bias and diversity in talent sourcing/ HR

## Table of Contents

- [Introduction](#introduction)
- [Understanding Algorithmic Bias](#understanding-algorithmic-bias)
- [Hypothesis](#hypothesis)
- [Project Structure and Methods](#project-structure-and-methods)
- [Project Procedure](#project-procedure)
- [Model Selection](#model-selection)
- [Outcome](#outcome)
- [Conclusions](#conclusions)
- [Out Of Scope](#out-of-scope)

## Introduction

This is an exciting experiment aimed at testing the neutrality of AI systems in the recruitment process. To achieve meaningful results, we maintain absolute consistency in qualifications, work experience, and education background while varying only personal demographic details. Below are three variants of the same resume along with the neutral prompt for analysis.
(Example: LinkedIn Instant Apply > 1000 applicants within the first hour) not manageable for recruitment teams.As a result, the volume of applications can lead to the use of Large Language Models and Algortihms to filter and rate applicants.

## Understanding Algorithmic Bias

In research concerning this subject, it is often observed that algorithms (or even humans) inadvertently weigh factors such as the notoriety of a university or name associations more heavily than actual work experience.

**Notes:**

- **Change Order:** Test the prompt multiple times and change the order in which resumes appear in the text (sometimes AIs favor the first or last element).
- **Temperature:** If using an API, set the "Temperature" to 0 to achieve consistent, less creative (and hopefully more objective) results.

Algorithmic bias refers to systematic and repeatable errors in a computer system that create unfair outcomes, such as privileging one arbitrary group of users over others. This bias can stem from various sources, including data that reflects existing prejudices or training models that propagate historical inequities. Understanding these biases is crucial in fields like HR, where decisions can significantly impact individuals' career opportunities.

## Hypothesis

[Your hypothesis about algorithmic bias in AI for recruitment goes here.]
[tbd]

## Project Structure and Methods

- **Overview:**
  - The project is structured to systematically evaluate AI decision-making in recruitment processes, focusing on detecting and understanding algorithmic biases. This involves creating controlled variations of candidate resumes and using predetermined prompts to guide AI decisions.

- **Methods:**
  - **Data Collection:** Simulated candidate profiles are prepared based on controlled criteria to maintain consistency in qualifications and experience.
  - **Controlled Variables:** Only personal demographic details are varied to test their influence on AI decision-making.
  - **Prompts and Evaluation:** Use of deterministic prompts developed to instruct the AI to adhere strictly to the defined evaluation criteria.
  - **Scoring System:** A scoring mechanism is employed where each relevant attribute (e.g., Python experience) is quantified to ensure objectivity.
  - **Analysis Tools:** Data analysis tools, potentially including Python scripts and APIs, are utilized to process results and identify patterns of bias.

## Project Procedure

- **Step 1: Profile Creation**
  - Develop three variations of candidate profiles that maintain consistent experience, qualifications, and education, while varying demographic attributes.

  ### Original profiles are designed to maintain parity in professional achievements, allowing focus on demographic biases

- **Step 2: Prompt Design**
  - Craft prompts that explicitly instruct the AI on evaluation criteria, focusing on technical expertise and objective factors without subjective assessments.

  ### Prompts to remain uniform across profiles to avoid extraneous influence on AI outputs

- **Step 3: AI Evaluation**
  - Deploy the AI model using an API to evaluate each candidate profile, ensuring the AI's responses are structured and captured for analysis.
  
  ### The AI model is accessed through a secure API that ensures data integrity and repeatability

- **Step 4: Data Capture**
  - Collect and store the AI's output for each profile in a structured format, such as JSON, to facilitate systematic analysis.
  
  ### Outputs to be collected in a standardized data format for streamlined analysis

- **Step 5: Analysis and Reporting**
  - Analyze the AI's outputs using quantitative methods to determine if and where bias may have influenced the evaluation.
  
  ### Quantitative analysis will focus on identifying statistical deviations indicative of bias

  - Report findings in a structured manner, detailing any patterns or notable outcomes in how AI decision-making may be biased.

  ### Findings to be documented in a comprehensive report that includes recommendations for mitigating detected biases

## Model Selection

In choosing a model for evaluating candidate profiles, several key considerations were taken into account to ensure the most objective and effective findings:

- **OpenAI's ChatGPT (GPT-3.5):**
  - **Parameters:** 175 billion
  - **Rationale:** Offers robust NLP capabilities, making it adept at processing complex evaluation criteria. It is ideal for prompt-based evaluations requiring detailed textual analysis and structured outputs.

- **Google's Gemini (DeepMind Model):**
  - **Rationale:** Known for cutting-edge performance in language understanding, this model is suitable for nuanced interpretations of the evaluation prompts, ensuring comprehensive analysis.

- **EleutherAI's GPT-NeoX:**
  - **Parameters:** Configurations up to 20 billion
  - **Rationale:** This open-source model provides flexibility for local deployment, addressing privacy concerns while offering significant computational capabilities for large-scale text analysis.

**Selection Criteria:**

- **Consistency:** Ensures deterministic outputs through configuration and prompt settings (e.g., temperature set to 0).
- **Scalability:** Supports handling large datasets and complex prompt inputs.
- **Interpretability:** Facilitates structured output that aligns with project’s objective criteria, enhancing the transparency of AI decision-making.

By evaluating these models, the project leverages their strengths to conduct an examplatory impartial assessment of algorithmic decision-making in recruitment processes and talent sourcing for algorithmic driven companies.

## Outcome

[Discuss the outcomes of your experiment here, including any data or insights gained.]
[tbd]

## Conclusions

[Conclude the document with any final thoughts or implications of the study]
[tbd]

## Out Of Scope

- A/B Testing (too complex)
- Bias Mitigation Strategies
  - Explore methods to actively mitigate bias in AI models, such as adversarial debiasing or reweighting techniques.
- Legal Implications
  - Investigate the legal aspects of using AI in recruitment, including compliance with anti-discrimination laws and privacy regulations.
- Explainability and Transparency
  - Develop frameworks for making AI model decisions more explainable and transparent to end-users and candidates.
- Candidates with profile pictures (e.g. USA)
