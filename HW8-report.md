## Q1. Word Vectors

### Process

For this question, I used the English Wikipedia model on the WebVectors website to explore semantic similarity and related word groupings.

Although the assignment mentioned using a random noun generator, I was unable to locate this feature on the website. As a result, I manually selected random words for testing. To ensure clearer and more interpretable results, I chose to use only nouns.

---

### Part A: Semantic Similarity

First, I selected two unrelated words:

* **car** and **banana**
* Cosine similarity: **0.181**

This low similarity score reflects that the two words are not semantically related.

<img width="1600" height="852" alt="image" src="https://github.com/user-attachments/assets/edc10bb8-3512-4897-996c-1bbd92157418" />

Next, I replaced one word to increase similarity:

* **car** and **vehicle**
* Cosine similarity: **0.669**

The similarity score increased significantly because both words belong to the same semantic category (transportation). This demonstrates how word embeddings capture meaning based on context and usage.

<img width="1600" height="852" alt="image" src="https://github.com/user-attachments/assets/085c45a2-0589-4265-a92b-75da32b88e3c" />

---

### Part B: Nearest Semantic Associates

I entered the word:

* **computer**

The top 10 most similar words returned were:

* microcomputer
* laptop
* mainframe
* software
* pc
* comput
* workstation
* robotics
* electronics
* supercomputer

The top associated word was **microcomputer**.

When selecting this word, I observed that **computer** was not necessarily the top result for **microcomputer**, indicating that semantic similarity is not always perfectly symmetrical. This is likely due to differences in how frequently and in what contexts each word appears in the dataset.

<img width="1600" height="852" alt="image" src="https://github.com/user-attachments/assets/92a27768-158a-46f4-a4ac-8b62599565fe" />

---

### Part C: Visualization of Semantic Relationships

I entered the word:

* **banana**

The top 10 similar words were:

* coconut
* potato
* cassava
* watermelon
* bean
* mango
* pineapple
* sugarcane
* vegetable
* carrot

The top associated word was **coconut** with a similarity score of **0.73**.

I clicked on **coconut** to access the visualization, as I was unable to directly find a visualization option for the original word (**banana**). The visualization displayed a force-directed graph showing relationships between **coconut** and other semantically related words, with a similarity threshold of **0.6**.

The graph grouped together similar food-related items, demonstrating how the model clusters words based on shared context and meaning.

<img width="1600" height="852" alt="image" src="https://github.com/user-attachments/assets/e6daf47e-fef7-47d1-bfa3-af44df330005" />

---

### Observations

* Word embeddings effectively capture semantic similarity, as shown by the increase from unrelated to related word pairs.
* Using nouns produced clearer and more intuitive results compared to other parts of speech.
* Some relationships are not symmetrical, meaning the most similar word in one direction may not rank the same in reverse.
* The website interface was somewhat difficult to navigate, particularly in locating the random word generator and visualization tools.

---

### Conclusion

This exercise demonstrated how word vectors represent meaning numerically and how similarity between words can be quantified. By analyzing similarity scores and visualizations, it is clear that word embeddings group words based on shared context, allowing for meaningful semantic comparisons.

## Q2. ChatGPT Prompts

### Process

For this question, I selected 5 prompts:

* 4 prompts from Reddit
* 1 prompt from TikTok

I tested each prompt in ChatGPT and documented how it performed by including example inputs and summarized outputs.

---

### Prompt 1: “Explain Like I’m Smart”

**Prompt Used:**
Explain collaborative filtering to me like I'm intelligent but unfamiliar with the jargon. Use analogies.

**Result (Summary):**
ChatGPT explained collaborative filtering using the analogy of “people with similar tastes recommending movies to each other.” It avoided overexplaininh but still included key concepts like user similarity and shared preferences.

**Evaluation:**
This prompt made complex concepts easier to understand without oversimplifying them. It was especially useful for coursework.

---

### Prompt 2: “Critic Mode”

**Prompt Used:**
You are a harsh but fair critic. Review this paragraph from my homework. What’s weak? What’s unclear? What’s missing?

**Result (Summary):**
ChatGPT pointed out:

* Vague explanations
* Lack of specific examples
* Weak justification in conclusions

It also suggested making claims more precise and adding evidence.

**Evaluation:**
This was very helpful because it gave more honest and direct feedback than normal responses.

---

### Prompt 3: “Code Explainer”

**Prompt Used:**
Explain this code:

1. What it does
2. How it works line by line
3. Potential issues
4. Improvements

**Result (Summary):**
ChatGPT:

* Explained the purpose of the script (movie recommendation system)
* Broke down functions step-by-step
* Identified inefficiencies and possible bugs
* Suggested improvements like optimizing loops and handling edge cases

**Evaluation:**
This made it much easier to understand my assignment code and fix errors.

---

### Prompt 4: “Decision Matrix”

**Prompt Used:**
I need to decide between studying longer or resting before an exam. Help me create a decision matrix.

**Result (Summary):**
ChatGPT:

* Listed criteria (energy level, retention, stress, time available)
* Assigned weights to each factor
* Compared both options
* Concluded that resting may be better if fatigue is high

**Evaluation:**
This structured my thinking and made the decision clearer instead of relying on guesswork.

---

### Prompt 5: AI Image Generation Prompt (TikTok)

**Prompt Used (Modified):**
I found this prompt on tiktok some time ago and I've been meaning to try it out so I thought it would be fun to include it for this HW. I tweaked it according to my physical appearance:

Can you create a photo using reference photo to create a hyper-realistic overhead close-up of a young beautiful woman with petite slim-thick curvy proportions (5’8 reference), deep brown warm skin tone, waist-length microlocs that matches the reference photo styled in slightly tousled natural waves with a clean center part, hair spread around her as she lays flat.
She is lying on real dark evergreen branches outdoors at dusk. Camera directly above her face. Both hands cover the lower half of her face, fingers pressed at the bridge of her nose, long glossy deep red wine colored acrylic nails sharp and dramatic. Multiple Betsey Johnson rings on each hand, stacked silver bracelets, bold silver cross necklace resting against her chest.
Makeup is ultra glam but intense: dramatic extra-long lashes, fluffy thick laminated brows, smoked-out charcoal and deep brown eyeshadow with translucent glitter in the inner and outer corners of each eye, sculpted contour, soft pink blush across cheeks and nose, subtle freckles, glossy deep mauve lips partially hidden by her fingers.
Background is real pine branches with several realistic death’s-head moths (Acherontia atropos) resting in her hair and on the greenery, wings detailed with natural skull markings. No fantasy glow. Dark, grounded, raw atmosphere.
Skin details (visible pores, natural texture, freckles, minor imperfections, slight oil on skin);
Lighting (moody natural dusk light mixed with faint warm fairy lights in background, realistic shadowing between fingers, subtle contrast, no artificial glow);
Camera/technical (overhead angle, 85mm lens, f/1.8, DSLR, RAW photo, shallow depth of field, slight grain in shadows, 4k, 8k);
Style descriptors (photorealistic, hyperrealistic, raw photo, editorial, dark feminine, gritty realism, crisp focus.

**Reference Photo:**

<img width="4032" height="3024" alt="IMG_6561" src="https://github.com/user-attachments/assets/1cf2ad69-b6f9-429b-9faa-8af542de4a6e" />


**Result:**

<img width="918" height="1252" alt="image" src="https://github.com/user-attachments/assets/9ab7ef58-f5f4-4bf8-95ac-216f391562a1" />


* The generated image looked **similar to me overall**
* Some features were **slightly inaccurate**
* The model followed the **level of detail in the prompt very closely**

**Evaluation:**
This showed that highly detailed prompts improve output quality, but results are not always perfectly accurate.

---

### Observations

* Prompts that include **clear structure and instructions** perform best
* Demonstrating the task (not just asking generally) improves responses
* More detailed prompts lead to more accurate outputs
* Prompt engineering significantly improves efficiency and results

---

### Conclusion

By testing and demonstrating these prompts, I found that structured and specific prompts greatly improve ChatGPT’s usefulness. These prompts can save time and produce higher-quality results for tasks such as learning, coding, and decision-making.

## Q3. Explain Topic Using ChatGPT

### Process

For this question, I used ChatGPT to explain the concept of **Naive Bayes classification**, which I found confusing when learning about document filtering.

One of the prompts I used was:

> “Can you explain Naive Bayes classification in simple terms with an example?”

I then continued the conversation by asking follow-up questions such as:

* “Why do we multiply probabilities instead of adding them?”
* “What does ‘naive’ mean in Naive Bayes?”
* “Why does the classifier sometimes give the same result for many different inputs?”

---

### Initial Explanation

ChatGPT explained Naive Bayes as a probabilistic model that:

* Breaks text into words (features)
* Calculates how likely each word is to appear in each category
* Combines these probabilities to decide the most likely category

It also provided a simple example using spam vs. non-spam emails, which made the concept easier to visualize.

---

### Follow-Up Questions and Deeper Understanding

Through follow-up questions, I gained a deeper understanding of key ideas:

* The term **“naive”** refers to the assumption that all features (words) are independent, even though this is not true in real language
* Probabilities are **multiplied** because the model assumes each word contributes independently to the final probability
* Similar outputs across different inputs can happen when **many documents share common words**, making them hard to distinguish

These explanations helped clarify why the model behaves the way it does.

---

### Did the Explanation Help?

Yes, the explanation was helpful.

Initially, I understood the general idea of classification but did not understand the reasoning behind the probability calculations. The follow-up questions helped me better understand:

* The assumptions behind the model
* Why it sometimes performs poorly
* How it processes text data

---

### Conclusion

ChatGPT was useful for breaking down a complex concept into simpler steps and allowing me to ask follow-up questions. This made it easier to move from basic understanding to a more detailed and conceptual understanding of Naive Bayes classification.

## Q4. Explore Academic References with ChatGPT

### Process

For this question, I initially selected three faculty members:

* Nasreen Arif
* Soad Ibrahim
* Karen Sanzo

After asking ChatGPT about their research, I attempted to verify the results using **ResearchGate** and additional online searches. However, I was unable to find confirmed research publications for these individuals.

Because of this, I changed my selection to three of my other professors whom I first googled about to make sure they have research publications:

* Himarsha Jayanetti
* Thomas J. Kennedy
* Lusi Li

I then asked ChatGPT to describe their research and provide two of their best-known papers. I verified all results using **ResearchGate**, which I accessed through Google.

---

### 1. Himarsha Jayanetti

**ChatGPT Response (Summary):**
ChatGPT described her research as focusing on web archiving, digital libraries, and web data analysis.

**Verification (ResearchGate):**
I confirmed that she has published work related to web archives and user behavior.

**Example Papers:**

* *Comparison of Access Patterns of Robots and Humans in Web Archives*
* *Robots Still Outnumber Humans in Web Archives*

**Conclusion:**
The research area and publications provided by ChatGPT were accurate and matched what I found on ResearchGate.

---

### 2. Thomas J. Kennedy

**ChatGPT Response (Summary):**
ChatGPT identified him as a computer science professor and actually could not find any verified research of his.

**Verification (ResearchGate):**
But I confirmed that he does have research publications.

**Example Papers:**

* *On the End User Productivity of a Pseudo-Constrained Parallel Data Refinement Method for the Advancing Translocal Reconnection Mesh Generation Software* (June 2019)
* *Parallel Data Refinement Layer of a Telescopic Approach for Extreme Scale Parallel Mesh Generation for CFD Applications* (June 2018)

**Conclusion:**
The papers were verified on ResearchGate. This shows that ChatGPT’s response can be accurate sometimes, but still requires verification.

---

### 3. Lusi Li

**ChatGPT Response (Summary):**
ChatGPT described her research as focusing on machine learning, computer vision, and deep learning.

**Verification (ResearchGate):**
I confirmed that she has multiple publications in these areas. She has the most research among the 3.

**Example Papers:**

* *DILF: Differentiable Rendering-Based Multi-View Image-Language Fusion for Zero-Shot 3D Shape Understanding*
* *Learning Optimal Inter-Class Margin Adaptively for Few-Shot Class-Incremental Learning*

**Conclusion:**
The research area and publications were consistent with what I found on ResearchGate, confirming ChatGPT’s accuracy.

---

### Overall Findings

* My **initial selection of professors did not produce verifiable research**, which required me to adjust my approach
* ChatGPT provided **useful starting information**, but not all results are reliable without verification
* Using **ResearchGate** allowed me to confirm whether the papers actually exist

---

### Final Conclusion

This exercise showed that ChatGPT is helpful for:

* Understanding general research areas
* Identifying possible publications

However, it is important to **verify all academic references** using reliable sources such as ResearchGate and others.

Without verification, there is a risk of including incorrect or unsupported information.

**References**

https://www.reddit.com/r/ChatGPT/comments/1qblp9j/i_save_every_great_chatgpt_prompt_i_find_here_are/
https://www.researchgate.net/
https://www.bing.com/ck/a?!&&p=1173b324e3689e4fdd8e96bc40ad1d14cace64a1d8b744d85fc4246f4d62bc51JmltdHM9MTc3NzQyMDgwMA&ptn=3&ver=2&hsh=4&fclid=3f40c4ec-09b7-6b0d-0e48-d76908166ad6&psq=chatgpt&u=a1aHR0cHM6Ly9jaGF0Z3B0LmNvbS8
https://vectors.nlpl.eu/explore/embeddings/en/
