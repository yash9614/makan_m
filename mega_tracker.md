# Mega Tracker: 7-Day Plan

A one-week plan that combines **Python** and **SQL** practice from the trackers in this repo with a daily **interview questions** section (Striver, StrataScratch and LeetCode problems, plus conceptual stats, ML and DL questions) and one concept a day from each of five learning repos. Every problem line is copied from its tracker, and every concept links to the exact file and section on GitHub.

**Practice trackers in this repo**

- [Python tracker](python_tracker): 142 problems in 10 stages, from input/output to easy array and string problems.
- [SQL tracker](question_tracker.md): 120 StrataScratch and LeetCode SQL questions.
- [Pandas tracker](pandas_tracker): 58 pandas problems, many of them the same problems as the SQL tracker.

**Concept repos**

- Statistics: [st_aats1](https://github.com/yash9614/st_aats1), following its [roadmap](https://github.com/yash9614/st_aats1/blob/main/ROADMAP.md).
- Machine learning: [ml-core-notes](https://github.com/yash9614/ml-core-notes), following its [roadmap](https://github.com/yash9614/ml-core-notes/blob/main/ROADMAP.md).
- Deep learning: [lear_deepintodl](https://github.com/yash9614/lear_deepintodl), following its [roadmap](https://github.com/yash9614/lear_deepintodl/blob/main/ROADMAP.md).
- Agentic AI: [agentic-ai-learning-path](https://github.com/yash9614/agentic-ai-learning-path), following its [roadmap](https://github.com/yash9614/agentic-ai-learning-path/blob/main/ROADMAP.md).
- Generative AI: [generative-ai-learning-path](https://github.com/yash9614/generative-ai-learning-path), following the stages in its [README](https://github.com/yash9614/generative-ai-learning-path/blob/main/README.md) and [unified learning map](https://github.com/yash9614/generative-ai-learning-path/blob/main/UNIFIED-LEARNING-MAP.md).

## How to use this plan

**Daily loop**

1. **Warm-up (10 min):** re-solve one problem from the day before without looking at your solution.
2. **Practice (about 90 min):** solve the day's Python problems, then the SQL problems. Try each one yourself for 15–20 minutes before opening the solution pointer.
3. **Concept study (60–90 min):** read the five concept topics of the day, and run the linked script or notebook where there is one.
4. **Interview questions (20–30 min):** solve the day's interview problems as if asked in an interview, then answer the conceptual questions out loud.
5. **Review (15 min):** answer the end-of-day self-test questions out loud, then check the linked answers. Tick the boxes you finished and update the progress table.

**Suggested time per day:** about 3 hours, split into Python ~45 min, SQL ~45 min, concepts ~60–90 min and interview questions ~20–30 min. This is adjustable: if a day runs long, carry unfinished problems to the next day rather than skipping the review.

**Legend**

- `- [ ]` not done yet; change it to `- [x]` when done. Tick the same problem in its own tracker too, so the tracker totals stay right.
- Problem lines keep the tracker's format: source and ID, linked title, level, topic and the skill it practises. Tags such as *(from practice board)* and *(from iNeuron thread)* are kept as in the tracker.
- **Solution:** at the end of a line says where to find a solution or explanation:
  - HackerRank: the problem's editorial page.
  - LeetCode: the community solutions page, plus the official editorial when it is free. Some official editorials are Premium.
  - Striver (takeUforward): the problem page itself includes the solution.
  - StrataScratch: the Solution and Discussion tabs on the question page.
  - **Board**, **Drill** and **iNeuron** items have no platform solution, so they say self-check: compare with the sample in the line, or test edge cases.
- *Optional pandas:* the same SQL problem solved in pandas, from the pandas tracker. Optional items are not counted in the progress table.
- Day 7 is a review day, so some of its problems repeat earlier days on purpose. No problem appears on two of Days 1–6.
- **🎯 Interview questions:** a separate block on each day with classic interview problems from Striver (takeUforward), StrataScratch and LeetCode, each linked directly to its platform page, plus conceptual interview questions for that day's stats, ML and DL topics with links to the answers. *(from tracker)* marks a problem that is also in one of the trackers. Days 6–7 may include standard Mediums, marked **stretch**.
- **Specific concepts:** the stats, ML and DL topics of each day list the named sub-concepts and formulas to learn, each linked to the section of your notes that explains it.

## Progress

| Day | Python done/total | SQL done/total | Interview questions done/total | Concepts done/total | Notes |
| --- | --- | --- | --- | --- | --- |
| [Day 1](#day-1-python-basics-sql-joins-and-foundations) | 0 / 6 | 0 / 3 | 0 / 10 | 0 / 5 |  |
| [Day 2](#day-2-loops-and-patterns-sql-aggregation-and-probability-and-prompting) | 0 / 6 | 0 / 3 | 0 / 11 | 0 / 5 |  |
| [Day 3](#day-3-basic-maths-and-strings-sql-ranking-and-distributions-and-graphs) | 0 / 6 | 0 / 3 | 0 / 10 | 0 / 5 |  |
| [Day 4](#day-4-strings-and-lists-sql-dates-and-inference-classification-and-rag) | 0 / 6 | 0 / 3 | 0 / 10 | 0 / 5 |  |
| [Day 5](#day-5-dictionaries-and-recursion-sql-self-joins-and-evaluation) | 0 / 6 | 0 / 4 | 0 / 10 | 0 / 5 |  |
| [Day 6](#day-6-frequency-counting-and-arrays-mixed-medium-sql-and-experiments-ensembles-and-agents) | 0 / 6 | 0 / 4 | 0 / 10 | 0 / 5 |  |
| [Day 7](#day-7-review-timed-sql-and-mock-interviews) | 0 / 6 | 0 / 4 | 0 / 10 | 0 / 5 | Review day |
| **Total** | **0 / 42** | **0 / 24** | **0 / 71** | **0 / 35** |  |

Python and SQL totals count only the problems listed on that day. Interview question totals count the coding and conceptual questions in that day's interview block. Concept totals count the five repo topics of the day.

## Concept map

| Day | Statistics | Machine learning | Deep learning | Agentic AI | Generative AI |
| --- | --- | --- | --- | --- | --- |
| Day 1 | Descriptive statistics, spread and outliers (Roadmap Phase 1) | The ML landscape and EDA for features (Roadmap Stage 1) | Neurons, layers and activation functions (Roadmap Phase 1) | Foundations: what makes a system agentic (Roadmap Phase 1) | Tokenization and first LLM API calls (Stage 1: Foundations) |
| Day 2 | Probability, conditional probability and Bayes (Roadmap Phase 2) | Sampling, data leakage and overfitting (Roadmap Stage 2) | Loss functions, forward pass and backpropagation (Roadmap Phase 1) | LangChain building blocks: messages, prompts, parsers and LCEL (Stage 1) | Prompt engineering patterns and structured outputs (Stage 2: LangChain Basics) |
| Day 3 | Probability distributions (Roadmap Phase 3) | Linear regression and regularization (Roadmap Stage 3) | Optimizers, weight initialization and learning-rate schedules (Roadmap Phase 2) | LangGraph basics: state, nodes, edges and reducers (Roadmap Phase 2) | LangChain building blocks, chains and memory (Stage 2) |
| Day 4 | Sampling, the CLT, the bootstrap and confidence intervals (Roadmap Phases 4–5) | Logistic regression and classification (Roadmap Stage 4) | Regularization and normalization (Roadmap Phase 3) | Tool calling and the ReAct loop (Roadmap Phase 3) | RAG basics: chunking, embeddings, retrieval and citations (Stage 3: RAG Systems) |
| Day 5 | Hypothesis testing, p-values and error types (Roadmap Phase 6) | Model evaluation: metrics, thresholds and cross-validation (Roadmap Stage 5) | Evaluation metrics and class imbalance (Roadmap Phase 9) | Agentic RAG and RAG evaluation (Roadmap Phase 4) | Production RAG and evaluation with LangSmith and RAGAS (Stage 3) |
| Day 6 | A/B testing and experiments (Roadmap Phase 7) | Trees and ensembles: bagging vs boosting (Roadmap Stage 6) | Attention and Transformers (Roadmap Phase 7) | Human-in-the-loop: interrupts and durable checkpoints (Roadmap Phase 5) | Agents and LangGraph: tools, state and memory (Stage 4) |
| Day 7 | Review and interview Q&A | Review and interview Q&A | Review and interview Q&A | JPMorgan and Wipro interview guides | Mock interviews, Track D |

Each repo follows its own order. Day 5 lines the repos up on one theme, **evaluation**: hypothesis testing in statistics, model metrics in ML, evaluation metrics in deep learning, and RAG and agent evaluation in the GenAI and agentic repos.

---

## Day 1: Python basics, SQL joins, and foundations

### Day 1 · Python

**Focus:** Stage 1: input, output and data types. Problems are copied from the [Python tracker](python_tracker).

- [ ] **HackerRank** · [Say "Hello, World!" With Python](https://www.hackerrank.com/challenges/py-hello-world/problem) · Easy · Output · `print()` · Solution: [HackerRank editorial](https://www.hackerrank.com/challenges/py-hello-world/editorial)
- [ ] **HackerRank** · [Arithmetic Operators](https://www.hackerrank.com/challenges/python-arithmetic-operators/problem) · Easy · Arithmetic · `+`, `-`, `*`, reading two integers · Solution: [HackerRank editorial](https://www.hackerrank.com/challenges/python-arithmetic-operators/editorial)
- [ ] **iNeuron PB-A1-Q3** · [Write a Python program to find the area of a triangle?](https://github.com/amanovishnu/ineuron-full-stack-data-science-assignments/blob/main/Python/Python%20Programming%20Basic%20Assignment/01.Programming%20Assignment_01.ipynb) · Basic · Arithmetic · input, `float()`, formula `0.5 * base * height` · (from iNeuron thread) · Solution: self-check: write it yourself, compare with the sample in the line if there is one, and test edge cases
- [ ] **iNeuron PB-A1-Q4** · [Write a Python program to swap two variables?](https://github.com/amanovishnu/ineuron-full-stack-data-science-assignments/blob/main/Python/Python%20Programming%20Basic%20Assignment/01.Programming%20Assignment_01.ipynb) · Basic · Variables · tuple assignment `a, b = b, a`, or a temp variable · (from iNeuron thread) · Solution: self-check: write it yourself, compare with the sample in the line if there is one, and test edge cases
- [ ] **iNeuron PB-A2-Q2** · [Write a Python program to convert Celsius to Farenheit?](https://github.com/amanovishnu/ineuron-full-stack-data-science-assignments/blob/main/Python/Python%20Programming%20Basic%20Assignment/02.Programming%20Assignment_02.ipynb) · Basic · Arithmetic · formula, `float()` input, rounding · (from iNeuron thread) · Solution: self-check: write it yourself, compare with the sample in the line if there is one, and test edge cases
- [ ] **HackerRank** · [Mod Divmod](https://www.hackerrank.com/challenges/python-mod-divmod/problem) · Easy · Division and modulo · `divmod()`, `%`, tuple unpacking · Solution: [HackerRank editorial](https://www.hackerrank.com/challenges/python-mod-divmod/editorial)

### Day 1 · SQL

**Focus:** Joins: LEFT JOIN and NULL handling. Problems are copied from the [SQL tracker](question_tracker.md).

- [ ] **#175** · [Combine Two Tables](https://leetcode.com/problems/combine-two-tables/) · Easy · LEFT JOIN, keep unmatched rows · (from practice board) · Solution: [LeetCode solutions](https://leetcode.com/problems/combine-two-tables/solutions/) · [official editorial](https://leetcode.com/problems/combine-two-tables/editorial/)
- [ ] **9891** · [Customer Details](https://platform.stratascratch.com/coding/9891-customer-details) · Easy · LEFT JOIN customers to orders · Amazon · (from practice board) · Solution: Solution and Discussion tabs on the StrataScratch question page
- [ ] **#577** · [Employee Bonus](https://leetcode.com/problems/employee-bonus/) · Easy · LEFT JOIN, NULL handling · (from practice board) · Solution: [LeetCode solutions](https://leetcode.com/problems/employee-bonus/solutions/) · [official editorial](https://leetcode.com/problems/employee-bonus/editorial/)

*Optional pandas:* solve the same problem in pandas, from the [pandas tracker](pandas_tracker):

- [ ] (optional pandas) **LeetCode #175** · [Combine Two Tables](https://leetcode.com/problems/combine-two-tables/) · Easy · Left merge, keep unmatched rows · `merge(..., how='left')` · (from practice board)
- [ ] (optional pandas) **StrataScratch 9891** · [Customer Details](https://platform.stratascratch.com/coding/9891-customer-details) · Easy · Left merge of customers to orders · `merge(..., how='left')`, select columns · (also in SQL tracker) · (from practice board)

### Day 1 · Concepts of the day

- [ ] **Statistics: Descriptive statistics, spread and outliers (Roadmap Phase 1)**
  - Specific concepts:
    - **Mean, median and mode**, and when the median beats the mean: [Measures of Central Tendency](https://github.com/yash9614/st_aats1/blob/main/descriptive_statistics_outliers.md#measures-of-central-tendency)
    - **Variance and standard deviation, population vs sample**: $\sigma^2=\frac{1}{N}\sum (x_i-\mu)^2$ vs $s^2=\frac{1}{n-1}\sum (x_i-\bar x)^2$ (the $n-1$ makes $s^2$ unbiased); range and IQR: [Measures of dispersion](https://github.com/yash9614/st_aats1/blob/main/descriptive_statistics_extras.md#measures-of-dispersion) · [Measures of Spread](https://github.com/yash9614/st_aats1/blob/main/descriptive_statistics_outliers.md#measures-of-spread)
    - **Percentiles, quartiles and the five-number summary** (min, $Q_1$, median, $Q_3$, max): [Percentiles, quartiles and the five-number summary](https://github.com/yash9614/st_aats1/blob/main/descriptive_statistics_extras.md#percentiles-quartiles-and-the-five-number-summary)
    - **IQR outlier rule**: flag points outside $[Q_1-1.5\,\text{IQR},\ Q_3+1.5\,\text{IQR}]$: [IQR method](https://github.com/yash9614/st_aats1/blob/main/descriptive_statistics_outliers.md#iqr-method)
    - **z-score** $z=(x-\mu)/\sigma$ and the $|z|>3$ rule: [Z-score method](https://github.com/yash9614/st_aats1/blob/main/descriptive_statistics_outliers.md#z-score-method)
    - **Modified z-score (MAD)** $M=0.6745\,(x-\text{median})/\text{MAD}$, flag $|M|>3.5$: [Modified z-score (Median Absolute Deviation)](https://github.com/yash9614/st_aats1/blob/main/descriptive_statistics_outliers.md#modified-z-score-median-absolute-deviation)
    - **Skewness**: right-skewed means mean > median, left-skewed means median > mean: [Skewness](https://github.com/yash9614/st_aats1/blob/main/descriptive_statistics_outliers.md#skewness)
    - **Excess kurtosis** $\frac{1}{n}\sum\left(\frac{x_i-\bar x}{s}\right)^4-3$ (0 for the normal) measures tail heaviness: [Formulas cheatsheet, Round 3 additions](https://github.com/yash9614/st_aats1/blob/main/formulas_cheatsheet.md#round-3-additions-krish-naik-complete-statistics--psds-deep-dives)
  - You should be able to explain:
    - When the median is a better summary than the mean, and what skewness does to both.
    - How the IQR rule, the z-score rule and the modified z-score (MAD) flag outliers, and why the z-score rule can miss them.
  - Run: [code/01_eda_location_variability.py](https://github.com/yash9614/st_aats1/blob/main/code/01_eda_location_variability.py) · [code/11_descriptive_five_number_skew.py](https://github.com/yash9614/st_aats1/blob/main/code/11_descriptive_five_number_skew.py)
- [ ] **Machine learning: The ML landscape and EDA for features (Roadmap Stage 1)**
  - Specific concepts:
    - **Supervised, unsupervised and reinforcement learning**, plus semi-supervised and self-supervised: [The three settings](https://github.com/yash9614/ml-core-notes/blob/main/notes/01-ml-landscape.md#the-three-settings)
    - **Instance-based vs model-based** (KNN stores rows; linear regression stores weights): [Instance-based vs model-based](https://github.com/yash9614/ml-core-notes/blob/main/notes/01-ml-landscape.md#instance-based-vs-model-based)
    - **Parametric vs non-parametric** (fixed number of parameters vs capacity that grows with the data): [Parametric vs non-parametric](https://github.com/yash9614/ml-core-notes/blob/main/notes/01-ml-landscape.md#parametric-vs-non-parametric)
    - **Numeric vs categorical columns**, nominal vs ordinal, and why a zip code stored as an integer is categorical: [Rectangular data and column types](https://github.com/yash9614/ml-core-notes/blob/main/docs/book_notes/practical_statistics_for_data_scientists/01-eda-for-features.md#rectangular-data-and-column-types)
    - **Location estimates**: mean, trimmed mean, median, weighted mean; a large mean–median gap signals skew: [Location](https://github.com/yash9614/ml-core-notes/blob/main/docs/book_notes/practical_statistics_for_data_scientists/01-eda-for-features.md#location-pick-an-estimate-that-survives-the-data)
    - **Variability**: variance and SD with $n-1$, robust MAD and IQR, scaled MAD $1.4826\times\text{MAD}$: [Variability](https://github.com/yash9614/ml-core-notes/blob/main/docs/book_notes/practical_statistics_for_data_scientists/01-eda-for-features.md#variability)
    - **Outliers: error or signal?** and why the $|z|>3$, robust-z and IQR rules disagree on skewed data: [Outliers: error or signal?](https://github.com/yash9614/ml-core-notes/blob/main/docs/book_notes/practical_statistics_for_data_scientists/01-eda-for-features.md#outliers-error-or-signal)
    - **Pearson vs Spearman correlation**, and correlation is not causation: [Relationships between variables](https://github.com/yash9614/ml-core-notes/blob/main/docs/book_notes/practical_statistics_for_data_scientists/01-eda-for-features.md#relationships-between-variables)
  - You should be able to explain:
    - The difference between supervised and unsupervised learning, and between instance-based and model-based methods.
    - Which summary statistics survive skewed data, and how EDA decides feature transforms.
  - Run: [code/15_eda_for_features.py](https://github.com/yash9614/ml-core-notes/blob/main/code/15_eda_for_features.py)
- [ ] **Deep learning: Neurons, layers and activation functions (Roadmap Phase 1)**
  - Specific concepts:
    - **One neuron**: $z=\mathbf{w}^\top\mathbf{x}+b$, $a=\phi(z)$; a layer $\mathbf{a}^{(l)}=\phi(W^{(l)}\mathbf{a}^{(l-1)}+\mathbf{b}^{(l)})$: [§1: Neuron, layer, network](https://github.com/yash9614/lear_deepintodl/blob/main/docs/DL_CONCEPTS_CHEATSHEET.md#1-neuron-layer-network)
    - **Why activations must be non-linear**: stacked linear layers collapse into one linear layer: [§1: Neuron, layer, network](https://github.com/yash9614/lear_deepintodl/blob/main/docs/DL_CONCEPTS_CHEATSHEET.md#1-neuron-layer-network)
    - **Parameter count** of a dense layer, $n_{in}\cdot n_{out}+n_{out}$: [§1: Neuron, layer, network](https://github.com/yash9614/lear_deepintodl/blob/main/docs/DL_CONCEPTS_CHEATSHEET.md#1-neuron-layer-network)
    - **Sigmoid** $\sigma(z)=1/(1+e^{-z})$ and **tanh**: both saturate, so gradients vanish: [§2: Activation functions](https://github.com/yash9614/lear_deepintodl/blob/main/docs/DL_CONCEPTS_CHEATSHEET.md#2-activation-functions)
    - **ReLU** $\max(0,z)$ and dead units: [§2: Activation functions](https://github.com/yash9614/lear_deepintodl/blob/main/docs/DL_CONCEPTS_CHEATSHEET.md#2-activation-functions)
    - **Softmax** $e^{z_i}/\sum_j e^{z_j}$ for multi-class outputs, vs sigmoid; regression outputs use no activation: [§2: Activation functions](https://github.com/yash9614/lear_deepintodl/blob/main/docs/DL_CONCEPTS_CHEATSHEET.md#2-activation-functions)
  - You should be able to explain:
    - What one neuron computes, and why a network needs non-linear activations.
    - When to use ReLU, sigmoid, tanh and softmax.
  - Run: [concepts_code/01_mlp_from_scratch_numpy.py](https://github.com/yash9614/lear_deepintodl/blob/main/concepts_code/01_mlp_from_scratch_numpy.py)
- [ ] **Agentic AI: Foundations: what makes a system agentic (Roadmap Phase 1)**
  - Read: [01-foundations-agents/README.md: Core Concepts](https://github.com/yash9614/agentic-ai-learning-path/blob/main/01-foundations-agents/README.md#core-concepts) · [AI Agents vs Agentic AI](https://github.com/yash9614/agentic-ai-learning-path/blob/main/01-foundations-agents/CUSTOMIZATION-RAG-PHASES-AND-AGENTIC-AI.md#4-ai-agents-vs-agentic-ai-1-aiagentsvsagenticaipdf)
  - You should be able to explain:
    - The difference between a plain LLM call, a chain, an AI agent and agentic AI.
    - The core parts of an agent: model, instructions, tools, memory and a loop.
  - Run: [01-foundations-agents/examples/01_lcel_and_structured.py](https://github.com/yash9614/agentic-ai-learning-path/blob/main/01-foundations-agents/examples/01_lcel_and_structured.py)
- [ ] **Generative AI: Tokenization and first LLM API calls (Stage 1: Foundations)**
  - Read: [Tokenization: How Text Becomes Numbers](https://github.com/yash9614/generative-ai-learning-path/blob/main/01-Foundations/TOKENIZATION-AND-LLM-APIS.md#1-tokenization--how-text-becomes-numbers) · [First LLM Call](https://github.com/yash9614/generative-ai-learning-path/blob/main/01-Foundations/TOKENIZATION-AND-LLM-APIS.md#2-first-llm-call--openai-sdk) · [Message roles](https://github.com/yash9614/generative-ai-learning-path/blob/main/01-Foundations/TOKENIZATION-AND-LLM-APIS.md#message-roles)
  - You should be able to explain:
    - What a token is, and why token count drives cost, context limits and latency.
    - The system, user and assistant message roles in a chat completion call.

### Day 1 · 🎯 Interview questions

Classic interview problems for today's topics (Python basics, SQL joins), kept separate from the practice above. Try each one as if it were asked in an interview: say your approach out loud before coding. Easy and simple Medium only, like the trackers.

**Coding interview problems**

- [ ] **Striver** · [Largest of Two Numbers](https://takeuforward.org/practice/dsa/largest-of-two-numbers) · Basic · Conditionals · compare two inputs with `if`/`else` or `max()` · Solution: solution on the takeUforward problem page
- [ ] **Striver** · [Check whether a Given Number is Even or Odd](https://takeuforward.org/practice/dsa/check-whether-a-given-number-is-even-or-odd) · Basic · Modulo · `n % 2 == 0` · Solution: solution on the takeUforward problem page
- [ ] **StrataScratch 10308** · [Salaries Differences](https://platform.stratascratch.com/coding/10308-salaries-differences) · Easy · Join, conditional max · LinkedIn, Dropbox · (from tracker) · Solution: [Solution tab](https://platform.stratascratch.com/coding/10308-salaries-differences/official-solution)
- [ ] **StrataScratch 9913** · [Order Details](https://platform.stratascratch.com/coding/9913-order-details) · Easy · JOIN, filter by name · Amazon, Shopify · (from tracker) · Solution: [Solution tab](https://platform.stratascratch.com/coding/9913-order-details/official-solution)
- [ ] **LeetCode 1068** · [Product Sales Analysis I](https://leetcode.com/problems/product-sales-analysis-i/) · Easy · INNER JOIN sales to products · Solution: [LeetCode solutions](https://leetcode.com/problems/product-sales-analysis-i/solutions/) · [official editorial](https://leetcode.com/problems/product-sales-analysis-i/editorial/)
- [ ] **LeetCode 1378** · [Replace Employee ID With The Unique Identifier](https://leetcode.com/problems/replace-employee-id-with-the-unique-identifier/) · Easy · LEFT JOIN, keep unmatched rows · Solution: [LeetCode solutions](https://leetcode.com/problems/replace-employee-id-with-the-unique-identifier/solutions/) (the official editorial is Premium)

**Conceptual interview questions (stats, ML, DL)**

- [ ] **Statistics:** When do you use the mean, and when the median? Answer: [descriptive_statistics_extras.md](https://github.com/yash9614/st_aats1/blob/main/descriptive_statistics_extras.md#interview-style-qa) (Q1) · StrataScratch: [Mean and Median](https://platform.stratascratch.com/technical/2397-mean-and-median) (Google): “When do you use mean vs median?” · [Solutions tab](https://platform.stratascratch.com/technical/2397-mean-and-median/solutions)
- [ ] **Statistics:** Why divide by $n-1$ for the sample variance? Answer: [descriptive_statistics_extras.md](https://github.com/yash9614/st_aats1/blob/main/descriptive_statistics_extras.md#interview-style-qa) (Q2) · StrataScratch: [Sample vs Population Variance](https://platform.stratascratch.com/stats-coding/10658-sample-vs-population-variance) (OpenAI, Waymo): “Compute the variance and standard deviation of a list of values.”
- [ ] **Machine learning:** Parametric vs non-parametric models? Answer: [questions.md](https://github.com/yash9614/ml-core-notes/blob/main/interview/questions.md#01-landscape) (Q3)
- [ ] **Deep learning:** What can a single perceptron not learn, and why? Answer: [DL_INTERVIEW_QUESTIONS.md](https://github.com/yash9614/lear_deepintodl/blob/main/docs/DL_INTERVIEW_QUESTIONS.md#b1-foundations) (B1 Q1)

### Day 1 · End-of-day review

- [ ] **Statistics:** Why can the z-score rule miss obvious outliers? Answer: [interview_qa_complete_statistics.md](https://github.com/yash9614/st_aats1/blob/main/interview_qa_complete_statistics.md#descriptive-statistics-and-outliers-813) (Q10)
- [ ] **Machine learning:** Supervised vs unsupervised, and instance-based vs model-based? Answer: [questions.md](https://github.com/yash9614/ml-core-notes/blob/main/interview/questions.md#01-landscape) (Q1–Q2)
- [ ] **Deep learning:** ReLU vs Leaky ReLU vs GELU? Answer: [DL_INTERVIEW_QUESTIONS.md](https://github.com/yash9614/lear_deepintodl/blob/main/docs/DL_INTERVIEW_QUESTIONS.md#b1-foundations) (B1 Q3)
- [ ] **Agentic AI:** What makes a system an agent rather than a chain? Answer: [DEBUGGING-SCENARIOS.md](https://github.com/yash9614/agentic-ai-learning-path/blob/main/08-projects-and-interview/DEBUGGING-SCENARIOS.md#agents--tool-calling) (Q1)
- [ ] **Generative AI:** What is a token, and why does token count matter? Answer: [IMPORTANT-QUESTIONS.md](https://github.com/yash9614/generative-ai-learning-path/blob/main/IMPORTANT-QUESTIONS.md#1-foundations-tokenization-llm-apis-multimodal) (Q1–Q2)

---

## Day 2: Loops and patterns, SQL aggregation, and probability and prompting

### Day 2 · Python

**Focus:** Stages 2–3: conditionals, loops and pattern printing. Problems are copied from the [Python tracker](python_tracker).

- [ ] **HackerRank** · [Python If-Else](https://www.hackerrank.com/challenges/py-if-else/problem) · Easy · Conditionals · `if`/`elif`/`else`, `%`, chained comparisons · Solution: [HackerRank editorial](https://www.hackerrank.com/challenges/py-if-else/editorial)
- [ ] **HackerRank** · [Loops](https://www.hackerrank.com/challenges/python-loops/problem) · Easy · Loops · `for` loop over `range()`, squares · Solution: [HackerRank editorial](https://www.hackerrank.com/challenges/python-loops/editorial)
- [ ] **LeetCode 412** · [Fizz Buzz](https://leetcode.com/problems/fizz-buzz/) · Easy · Loops with conditions · loop, `%`, `str()` conversion, building a list · (from iNeuron thread) · Solution: [LeetCode solutions](https://leetcode.com/problems/fizz-buzz/solutions/) (the official editorial is Premium)
- [ ] **iNeuron PB-A4-Q2** · [Write a Python Program to display the multiplication table?](https://github.com/amanovishnu/ineuron-full-stack-data-science-assignments/blob/main/Python/Python%20Programming%20Basic%20Assignment/04.Programming%20Assignment_04.ipynb) · Basic · Loops · `for` loop, f-strings · (from iNeuron thread) · Solution: self-check: write it yourself, compare with the sample in the line if there is one, and test edge cases
- [ ] **iNeuron PB-A3-Q3** · [Write a Python program to check Leap Year?](https://github.com/amanovishnu/ineuron-full-stack-data-science-assignments/blob/main/Python/Python%20Programming%20Basic%20Assignment/03.Programming%20Assignment_03.ipynb) · Basic · Conditionals · `%`, `and`/`or`, nested conditions · (from iNeuron thread) · Solution: self-check: write it yourself, compare with the sample in the line if there is one, and test edge cases
- [ ] **Striver** · [Pattern 2](https://takeuforward.org/practice/dsa/pattern-2) · Basic · Pattern printing: left-aligned increasing triangle of stars · nested loops, row index controls count · Solution: solution on the takeUforward problem page

### Day 2 · SQL

**Focus:** Joins with aggregation, GROUP BY and HAVING. Problems are copied from the [SQL tracker](question_tracker.md).

- [ ] **10183** · [Total Cost Of Orders](https://platform.stratascratch.com/coding/10183-total-cost-of-orders) · Easy · JOIN, SUM per customer · (from practice board) · Solution: Solution and Discussion tabs on the StrataScratch question page
- [ ] **#182** · [Duplicate Emails](https://leetcode.com/problems/duplicate-emails/) · Easy · GROUP BY with HAVING · Solution: [LeetCode solutions](https://leetcode.com/problems/duplicate-emails/solutions/)
- [ ] **9917** · [Average Salaries](https://platform.stratascratch.com/coding/9917-average-salaries) · Easy · Group average vs each row · (from practice board) · Solution: Solution and Discussion tabs on the StrataScratch question page

*Optional pandas:* solve the same problem in pandas, from the [pandas tracker](pandas_tracker):

- [ ] (optional pandas) **StrataScratch 9917** · [Average Salaries](https://platform.stratascratch.com/coding/9917-average-salaries) · Easy · Group-relative comparison · `groupby().transform('mean')`, compare each row with its group · (also in SQL tracker) · (from practice board)

### Day 2 · Concepts of the day

- [ ] **Statistics: Probability, conditional probability and Bayes (Roadmap Phase 2)**
  - Specific concepts:
    - **Classical probability** $P(E)=\frac{\text{favourable outcomes}}{\text{total outcomes}}$, between 0 and 1: [Probability Basics](https://github.com/yash9614/st_aats1/blob/main/probability_theory.md#probability-basics)
    - **Addition rule**: $P(E\cup F)=P(E)+P(F)$ for mutually exclusive events, $P(E)+P(F)-P(E\cap F)$ for overlapping ones: [Addition Rule](https://github.com/yash9614/st_aats1/blob/main/probability_theory.md#addition-rule)
    - **Multiplication rule**: $P(E\cap F)=P(E)\,P(F)$ when independent, $P(E)\,P(F\mid E)$ when dependent: [Multiplication Rule](https://github.com/yash9614/st_aats1/blob/main/probability_theory.md#multiplication-rule)
    - **Complement rule** $P(E')=1-P(E)$: [Complement Rule](https://github.com/yash9614/st_aats1/blob/main/probability_theory.md#complement-rule)
    - **Conditional probability** $P(E\mid F)=\frac{P(E\cap F)}{P(F)}$: [Conditional Probability](https://github.com/yash9614/st_aats1/blob/main/probability_theory.md#conditional-probability)
    - **Bayes' theorem** $P(E\mid F)=\frac{P(F\mid E)\,P(E)}{P(F)}$, with prior $P(E)$, likelihood $P(F\mid E)$ and posterior $P(E\mid F)$: [Bayes' Theorem](https://github.com/yash9614/st_aats1/blob/main/probability_theory.md#bayes-theorem)
    - **Law of total probability**, used to compute $P(F)$ in the denominator: [Law of total probability](https://github.com/yash9614/st_aats1/blob/main/probability_theory.md#law-of-total-probability)
    - **Base rates**: a positive result on a rare event can still mean a low posterior: [Worked Bayes example (rare events)](https://github.com/yash9614/st_aats1/blob/main/probability_theory.md#worked-bayes-example-rare-events)
    - **Independence vs mutually exclusive**: [Independence vs mutually exclusive](https://github.com/yash9614/st_aats1/blob/main/probability_theory.md#independence-vs-mutually-exclusive)
  - You should be able to explain:
    - The difference between P(A|B) and P(B|A), and how Bayes' theorem flips them.
    - Why a positive result on a rare event can still mean a low probability (base rates).
- [ ] **Machine learning: Sampling, data leakage and overfitting (Roadmap Stage 2)**
  - Specific concepts:
    - **Random vs biased sampling**: bias does not shrink as $n$ grows, so a large non-random sample can be worse than a small random one: [Sampling and bias](https://github.com/yash9614/ml-core-notes/blob/main/docs/book_notes/practical_statistics_for_data_scientists/02-sampling-leakage-and-experiments.md#sampling-and-bias)
    - **Stratified sampling**, and stratified splits or stratified K-fold for a rare class: [Sampling and bias](https://github.com/yash9614/ml-core-notes/blob/main/docs/book_notes/practical_statistics_for_data_scientists/02-sampling-leakage-and-experiments.md#sampling-and-bias)
    - **Regression to the mean** and the **vast search effect** (one of many tried models looks good by luck): [Sampling and bias](https://github.com/yash9614/ml-core-notes/blob/main/docs/book_notes/practical_statistics_for_data_scientists/02-sampling-leakage-and-experiments.md#sampling-and-bias)
    - **Data leakage**: preprocessing fit before the split, a target in disguise, future information, the same entity in train and test, and tuning on the test set: [Data leakage](https://github.com/yash9614/ml-core-notes/blob/main/docs/book_notes/practical_statistics_for_data_scientists/02-sampling-leakage-and-experiments.md#data-leakage)
    - **Underfitting (high bias) vs overfitting (high variance)**, read from training vs validation error: [Intuition](https://github.com/yash9614/ml-core-notes/blob/main/notes/overfitting-underfitting.md#intuition)
    - **Learning curves** to diagnose the fit: [Visual diagnosis](https://github.com/yash9614/ml-core-notes/blob/main/notes/overfitting-underfitting.md#visual-diagnosis)
    - **Fixes**: regularisation, more data, early stopping, pruning, ensembles and dropout for overfitting; more features or a more complex model for underfitting: [Common causes and fixes](https://github.com/yash9614/ml-core-notes/blob/main/notes/overfitting-underfitting.md#common-causes-and-fixes)
  - You should be able to explain:
    - Common kinds of data leakage and how a train/test split done in the wrong order causes it.
    - How to tell overfitting from underfitting using train vs validation scores.
  - Run: [code/16_sampling_leakage_experiments.py](https://github.com/yash9614/ml-core-notes/blob/main/code/16_sampling_leakage_experiments.py)
- [ ] **Deep learning: Loss functions, forward pass and backpropagation (Roadmap Phase 1)**
  - Specific concepts:
    - **Binary cross-entropy** $-\big[y\log\hat y+(1-y)\log(1-\hat y)\big]$: [§3: Loss functions](https://github.com/yash9614/lear_deepintodl/blob/main/docs/DL_CONCEPTS_CHEATSHEET.md#3-loss-functions)
    - **Categorical cross-entropy** $-\sum_k y_k\log\hat y_k$, the negative log-likelihood of the correct class: [§3: Loss functions](https://github.com/yash9614/lear_deepintodl/blob/main/docs/DL_CONCEPTS_CHEATSHEET.md#3-loss-functions)
    - **MSE vs MAE** for regression; `CrossEntropyLoss` already applies log-softmax, so do not softmax first: [§3: Loss functions](https://github.com/yash9614/lear_deepintodl/blob/main/docs/DL_CONCEPTS_CHEATSHEET.md#3-loss-functions)
    - **Forward pass**: predictions layer by layer, then the loss $L$: [§4: Forward pass, backpropagation, gradient descent](https://github.com/yash9614/lear_deepintodl/blob/main/docs/DL_CONCEPTS_CHEATSHEET.md#4-forward-pass-backpropagation-gradient-descent)
    - **Backpropagation** by the chain rule: $\delta^{(l)} = \big(W^{(l+1)\top}\delta^{(l+1)}\big)\odot\phi'(z^{(l)})$ and $\frac{\partial L}{\partial W^{(l)}} = \delta^{(l)}\,\mathbf{a}^{(l-1)\top}$: [§4: Forward pass, backpropagation, gradient descent](https://github.com/yash9614/lear_deepintodl/blob/main/docs/DL_CONCEPTS_CHEATSHEET.md#4-forward-pass-backpropagation-gradient-descent)
    - **Gradient descent** $\theta \leftarrow \theta - \eta\,\nabla_\theta L$, and minibatch gradients: [§4: Forward pass, backpropagation, gradient descent](https://github.com/yash9614/lear_deepintodl/blob/main/docs/DL_CONCEPTS_CHEATSHEET.md#4-forward-pass-backpropagation-gradient-descent)
    - **PyTorch loop**: `zero_grad()`, forward and loss, `backward()`, `step()`; gradients accumulate if you forget `zero_grad()`: [§4: Forward pass, backpropagation, gradient descent](https://github.com/yash9614/lear_deepintodl/blob/main/docs/DL_CONCEPTS_CHEATSHEET.md#4-forward-pass-backpropagation-gradient-descent)
    - **Vanishing and exploding gradients**: a product of many small activation derivatives shrinks toward zero; gradient clipping helps exploding gradients: [§4: Forward pass, backpropagation, gradient descent](https://github.com/yash9614/lear_deepintodl/blob/main/docs/DL_CONCEPTS_CHEATSHEET.md#4-forward-pass-backpropagation-gradient-descent)
  - You should be able to explain:
    - Which loss goes with regression, binary classification and multi-class classification.
    - How backpropagation uses the chain rule to get a gradient for every weight.
  - Run: [NeuralNetworks_PyTorch_Exercise/Neural_Networks_PyTorch_Solutions_Clean.ipynb](https://github.com/yash9614/lear_deepintodl/blob/main/NeuralNetworks_PyTorch_Exercise/Neural_Networks_PyTorch_Solutions_Clean.ipynb)
- [ ] **Agentic AI: LangChain building blocks: messages, prompts, parsers and LCEL (Stage 1)**
  - Read: [Messages](https://github.com/yash9614/agentic-ai-learning-path/blob/main/01-foundations-agents/LANGCHAIN-CORE-BUILDING-BLOCKS.md#2-messages) · [Prompt templates](https://github.com/yash9614/agentic-ai-learning-path/blob/main/01-foundations-agents/LANGCHAIN-CORE-BUILDING-BLOCKS.md#3-prompt-templates) · [LCEL: composing with |](https://github.com/yash9614/agentic-ai-learning-path/blob/main/01-foundations-agents/LANGCHAIN-CORE-BUILDING-BLOCKS.md#5-lcel-composing-with-) · [Pydantic for reliable agent data](https://github.com/yash9614/agentic-ai-learning-path/blob/main/01-foundations-agents/LANGCHAIN-CORE-BUILDING-BLOCKS.md#9-pydantic-for-reliable-agent-data)
  - You should be able to explain:
    - How prompt templates, models and output parsers chain together with LCEL.
    - Why agents use Pydantic structured output instead of parsing free text.
- [ ] **Generative AI: Prompt engineering patterns and structured outputs (Stage 2: LangChain Basics)**
  - Read: [Pattern Overview](https://github.com/yash9614/generative-ai-learning-path/blob/main/02-LangChain-Basics/PROMPT-ENGINEERING-PATTERNS.md#pattern-overview) · [Few-Shot Prompting + Structured JSON Output](https://github.com/yash9614/generative-ai-learning-path/blob/main/02-LangChain-Basics/PROMPT-ENGINEERING-PATTERNS.md#2-few-shot-prompting--structured-json-output) · [Structured Outputs Cheat Sheet](https://github.com/yash9614/generative-ai-learning-path/blob/main/02-LangChain-Basics/PROMPT-ENGINEERING-PATTERNS.md#6-structured-outputs-cheat-sheet)
  - You should be able to explain:
    - When zero-shot, few-shot, chain-of-thought and persona prompts help.
    - How to get reliable JSON out of an LLM and validate it.

### Day 2 · 🎯 Interview questions

Classic interview problems for today's topics (loops and patterns, SQL aggregation), kept separate from the practice above. Easy and simple Medium only, like the trackers.

**Coding interview problems**

- [ ] **Striver** · [Pattern 1](https://takeuforward.org/practice/dsa/pattern-1) · Basic · Pattern printing: solid square of stars · nested loops, string repetition · (from tracker) · Solution: solution on the takeUforward problem page
- [ ] **Striver** · [Pattern 3](https://takeuforward.org/practice/dsa/pattern-3) · Basic · Pattern printing: number triangle (1 / 12 / 123) · nested loops, printing numbers in a row · (from tracker) · Solution: solution on the takeUforward problem page
- [ ] **StrataScratch 9861** · [Total Employees in Each Department](https://platform.stratascratch.com/coding/9861-find-the-number-of-employees-in-each-department) · Easy · GROUP BY count · Apple, Google, Amazon · (from tracker) · Solution: [Solution tab](https://platform.stratascratch.com/coding/9861-find-the-number-of-employees-in-each-department/official-solution)
- [ ] **StrataScratch 9921** · [Department Salaries](https://platform.stratascratch.com/coding/9921-department-salaries) · Medium · Aggregation · LinkedIn, Glassdoor, Apple · (from tracker) · Solution: [Solution tab](https://platform.stratascratch.com/coding/9921-department-salaries/official-solution)
- [ ] **LeetCode 1693** · [Daily Leads and Partners](https://leetcode.com/problems/daily-leads-and-partners/) · Easy · GROUP BY with COUNT(DISTINCT ...) · Solution: [LeetCode solutions](https://leetcode.com/problems/daily-leads-and-partners/solutions/) (the official editorial is Premium)
- [ ] **LeetCode 1148** · [Article Views I](https://leetcode.com/problems/article-views-i/) · Easy · Self-comparison in WHERE, DISTINCT, ORDER BY · Solution: [LeetCode solutions](https://leetcode.com/problems/article-views-i/solutions/) (the official editorial is Premium)

**Conceptual interview questions (stats, ML, DL)**

- [ ] **Statistics:** State Bayes' theorem, and what are the prior, likelihood and posterior? Answer: [probability_theory.md](https://github.com/yash9614/st_aats1/blob/main/probability_theory.md#interview-style-qa) (Q1–Q2) · StrataScratch: [Bayes' Rule for a Rare-Event Detector](https://platform.stratascratch.com/stats-coding/10702-bayes-rule-for-a-rare-event-detector) (Scale AI, Waymo): “A detector flags a rare event”
- [ ] **Statistics:** Independent vs dependent events? Answer: [probability_theory.md](https://github.com/yash9614/st_aats1/blob/main/probability_theory.md#interview-style-qa) (Q4)
- [ ] **Machine learning:** Why should you never tune on the final test set? Answer: [questions.md](https://github.com/yash9614/ml-core-notes/blob/main/interview/questions.md#12-metrics-and-validation) (Q10)
- [ ] **Machine learning:** What is the bias-variance tradeoff? Answer: [questions.md](https://github.com/yash9614/ml-core-notes/blob/main/interview/questions.md#12-metrics-and-validation) (Q5) · StrataScratch: [Bias-Variance Tradeoff](https://platform.stratascratch.com/technical/2324-bias-variance-tradeoff) (Amazon): “Explain what is meant by the bias-variance tradeoff.” · [Solutions tab](https://platform.stratascratch.com/technical/2324-bias-variance-tradeoff/solutions)
- [ ] **Deep learning:** Show that the gradient of softmax + cross-entropy with respect to the logits is $\hat{\mathbf p}-\mathbf y$. Answer: [DL_INTERVIEW_QUESTIONS.md](https://github.com/yash9614/lear_deepintodl/blob/main/docs/DL_INTERVIEW_QUESTIONS.md#c1-math-and-derivations) (C1 Q2)

### Day 2 · End-of-day review

- [ ] **Statistics:** Explain Bayes' theorem with a rare-event example. Answer: [probability_theory.md](https://github.com/yash9614/st_aats1/blob/main/probability_theory.md#worked-bayes-example-rare-events)
- [ ] **Machine learning:** What is data leakage, and how do you prevent it? Answer: [questions.md](https://github.com/yash9614/ml-core-notes/blob/main/interview/questions.md#12-metrics-and-validation) (Q7)
- [ ] **Deep learning:** Why is Binary Cross Entropy preferred over MSE for binary classification? Answer: [DL_INTERVIEW_QUESTIONS.md](https://github.com/yash9614/lear_deepintodl/blob/main/docs/DL_INTERVIEW_QUESTIONS.md#a1-neural-networks-and-pytorch-basics-ch7) (A1 Q1)
- [ ] **Agentic AI:** Why use structured outputs (Pydantic) for agent steps? Answer: [DEBUGGING-SCENARIOS.md](https://github.com/yash9614/agentic-ai-learning-path/blob/main/08-projects-and-interview/DEBUGGING-SCENARIOS.md#agents--tool-calling) (Q3)
- [ ] **Generative AI:** Zero-shot vs few-shot prompting, and JSON mode vs Structured Outputs? Answer: [IMPORTANT-QUESTIONS.md](https://github.com/yash9614/generative-ai-learning-path/blob/main/IMPORTANT-QUESTIONS.md#2-prompt-engineering--structured-outputs) (Q1, Q6)

---

## Day 3: Basic maths and strings, SQL ranking, and distributions and graphs

### Day 3 · Python

**Focus:** Stages 4–5: basic maths, then strings. Problems are copied from the [Python tracker](python_tracker).

- [ ] **Striver** · [Count all Digits of a Number](https://takeuforward.org/practice/dsa/count-all-digits-of-a-number) · Basic · Digits · `while` loop, `// 10`, or `len(str(n))` · Solution: solution on the takeUforward problem page
- [ ] **LeetCode 9** · [Palindrome Number](https://leetcode.com/problems/palindrome-number/) · Easy · Palindrome number · reversing digits or comparing `str(n)` with its reverse · (from practice board) · (from iNeuron thread) · Solution: [LeetCode solutions](https://leetcode.com/problems/palindrome-number/solutions/) (the official editorial is Premium)
- [ ] **Striver** · [Check for Prime Number](https://takeuforward.org/practice/dsa/check-for-prime-number) · Core · Prime numbers · loop up to the square root, `%` · (from iNeuron thread) · Solution: solution on the takeUforward problem page
- [ ] **Board** · Prime Numbers (1-100): print all prime numbers from 1 to 100 · Easy · Prime numbers · loop over the range, helper check with `%`, nested loop · (from practice board) · (from iNeuron thread) · Solution: self-check: compare against the sample in the line if there is one, otherwise test a few inputs by hand
- [ ] **iNeuron PB-A5-Q1** · [Write a Python Program to find LCM?](https://github.com/amanovishnu/ineuron-full-stack-data-science-assignments/blob/main/Python/Python%20Programming%20Basic%20Assignment/05.Programming%20Assignment_05.ipynb) · Basic · LCM · loop or LCM from GCD, `math.lcm()` · (from iNeuron thread) · Solution: self-check: write it yourself, compare with the sample in the line if there is one, and test edge cases
- [ ] **HackerRank** · [String Split and Join](https://www.hackerrank.com/challenges/python-string-split-and-join/problem) · Easy · String methods · `split()`, `join()` · Solution: [HackerRank editorial](https://www.hackerrank.com/challenges/python-string-split-and-join/editorial)

### Day 3 · SQL

**Focus:** Ranking and window functions. Problems are copied from the [SQL tracker](question_tracker.md).

- [ ] **#178** · [Rank Scores](https://leetcode.com/problems/rank-scores/) · Medium · DENSE_RANK · Solution: [LeetCode solutions](https://leetcode.com/problems/rank-scores/solutions/)
- [ ] **10549** · [Top Customers With Dense Ranking](https://platform.stratascratch.com/coding/10549-top-customers-with-dense-ranking) · Easy · DENSE_RANK with ties · Solution: Solution and Discussion tabs on the StrataScratch question page
- [ ] **9897** · [Highest Salary In Department](https://platform.stratascratch.com/coding/9897-highest-salary-in-department) · Medium · Top per group · (from practice board) · Solution: Solution and Discussion tabs on the StrataScratch question page

*Optional pandas:* solve the same problem in pandas, from the [pandas tracker](pandas_tracker):

- [ ] (optional pandas) **StrataScratch 9897** · [Highest Salary In Department](https://platform.stratascratch.com/coding/9897-highest-salary-in-department) · Medium · Top per group · `groupby('department')['salary'].transform('max')`, keep matching rows · (also in SQL tracker) · (from practice board)

### Day 3 · Concepts of the day

- [ ] **Statistics: Probability distributions (Roadmap Phase 3)**
  - Specific concepts:
    - **Choosing a distribution**: Bernoulli or binomial for a fixed number of trials, Poisson for events per interval, exponential for time between events, normal for means, Student's t for a mean with small $n$ and unknown $\sigma$: [Choosing a distribution](https://github.com/yash9614/st_aats1/blob/main/distributions.md#choosing-a-distribution)
    - **PMF vs PDF vs CDF**: the PMF $P(X=x)$ for discrete variables, the PDF $f(x)$ for continuous ones (where $P(X=a)=0$), and the CDF $F(x)=P(X\le x)$, whose slope is the PDF: [Random variables, PMF, PDF and CDF](https://github.com/yash9614/st_aats1/blob/main/distributions.md#random-variables-pmf-pdf-and-cdf)
    - **z-score** $z=\frac{x-\mu}{\sigma}$ and the **empirical rule** (about 68%, 95% and 99.7% within 1, 2 and 3 SDs): [Normal and standard normal: standardization worked](https://github.com/yash9614/st_aats1/blob/main/distributions.md#normal-and-standard-normal-standardization-worked)
    - **t vs normal**: the t has fatter tails (2.23 at 10 d.f. vs 1.96) and approaches the normal as d.f. grow: [Key ideas](https://github.com/yash9614/st_aats1/blob/main/distributions.md#key-ideas)
    - **QQ-plot** to check normality, and long tails shown by excess kurtosis above 0: [Key ideas](https://github.com/yash9614/st_aats1/blob/main/distributions.md#key-ideas)
    - **Poisson and exponential link**: Poisson($\lambda$) counts per hour mean gaps that are exponential with mean $1/\lambda$: [Key ideas](https://github.com/yash9614/st_aats1/blob/main/distributions.md#key-ideas)
    - **Binomial to normal** approximation when $np$ and $n(1-p)$ are both reasonably large: [Key ideas](https://github.com/yash9614/st_aats1/blob/main/distributions.md#key-ideas)
  - You should be able to explain:
    - Which distribution fits counts, waiting times, proportions and measurements.
    - What a z-score is, and how the PMF, PDF and CDF differ.
  - Run: [code/02_distributions.py](https://github.com/yash9614/st_aats1/blob/main/code/02_distributions.py)
- [ ] **Machine learning: Linear regression and regularization (Roadmap Stage 3)**
  - Specific concepts:
    - **Ordinary least squares** minimises $J(w)=\sum_i (y_i-\hat y_i)^2$: [How the weights are found](https://github.com/yash9614/ml-core-notes/blob/main/notes/02-linear-regression.md#how-the-weights-are-found)
    - **Normal equation** $w=(X^\top X)^{-1}X^\top y$, and gradient descent when the matrix is large or singular: [How the weights are found](https://github.com/yash9614/ml-core-notes/blob/main/notes/02-linear-regression.md#how-the-weights-are-found)
    - **Assumptions**: roughly linear relationship, constant error spread, independent errors, and no perfect multicollinearity: [Assumptions that actually matter](https://github.com/yash9614/ml-core-notes/blob/main/notes/02-linear-regression.md#assumptions-that-actually-matter)
    - **Coefficients, $R^2$ and adjusted $R^2$**, and residual plots (a curve means the linear form is wrong, a funnel means variance is not constant): [Reading the fit](https://github.com/yash9614/ml-core-notes/blob/main/notes/02-linear-regression.md#reading-the-fit)
    - **MAE, MSE and RMSE**: MAE is robust to outliers, RMSE penalises large errors: [Regression metrics, quick reminder](https://github.com/yash9614/ml-core-notes/blob/main/notes/02-linear-regression.md#regression-metrics--quick-reminder)
    - **Polynomial regression** is still linear in its weights; too high a degree memorises the sample: [Polynomial regression](https://github.com/yash9614/ml-core-notes/blob/main/notes/03-regularization.md#polynomial-regression)
    - **Ridge (L2)** penalty $\lambda\|w\|_2^2$ shrinks weights but does not zero them; **Lasso (L1)** penalty $\lambda\|w\|_1$ can zero weights and select features; **Elastic Net** combines both: [Why regularize](https://github.com/yash9614/ml-core-notes/blob/main/notes/03-regularization.md#why-regularize)
    - **Scale features** before Ridge or Lasso, because the penalty treats weights on different scales alike: [Why regularize](https://github.com/yash9614/ml-core-notes/blob/main/notes/03-regularization.md#why-regularize)
  - You should be able to explain:
    - How least squares and gradient descent find the weights, and what RMSE and R² tell you.
    - Why Ridge and Lasso reduce overfitting, and how they differ.
  - Run: [code/01_linear_regression_inference.py](https://github.com/yash9614/ml-core-notes/blob/main/code/01_linear_regression_inference.py)
- [ ] **Deep learning: Optimizers, weight initialization and learning-rate schedules (Roadmap Phase 2)**
  - Specific concepts:
    - **SGD** $\theta\leftarrow\theta-\eta g$, **momentum** $v\leftarrow\beta v+g$, **RMSProp** per-parameter scaling, **Adam** (momentum plus RMS scaling with bias correction) and **AdamW** (decoupled weight decay): [§5: Optimizers](https://github.com/yash9614/lear_deepintodl/blob/main/docs/DL_CONCEPTS_CHEATSHEET.md#5-optimizers)
    - **Adam update** $\theta_t=\theta_{t-1}-\eta\,\frac{\hat m_t}{\sqrt{\hat v_t}+\epsilon}$: [§5: Optimizers](https://github.com/yash9614/lear_deepintodl/blob/main/docs/DL_CONCEPTS_CHEATSHEET.md#5-optimizers)
    - **Learning rate** is the most sensitive hyperparameter; sweep it on a log scale: [§5: Optimizers](https://github.com/yash9614/lear_deepintodl/blob/main/docs/DL_CONCEPTS_CHEATSHEET.md#5-optimizers)
    - **Xavier/Glorot** $\mathrm{Var}(w)=\frac{2}{n_{in}+n_{out}}$ for tanh or sigmoid, **Kaiming/He** $\mathrm{Var}(w)=\frac{2}{n_{in}}$ for ReLU: [§15: Weight initialization and gradient flow](https://github.com/yash9614/lear_deepintodl/blob/main/docs/DL_CONCEPTS_CHEATSHEET.md#15-weight-initialization-and-gradient-flow)
    - **All-zero initialisation** leaves every unit in a layer identical; weights too small vanish, too large explode: [§15: Weight initialization and gradient flow](https://github.com/yash9614/lear_deepintodl/blob/main/docs/DL_CONCEPTS_CHEATSHEET.md#15-weight-initialization-and-gradient-flow)
    - **Gradient clipping** $g \leftarrow g\cdot\min\left(1,\frac{c}{\lVert g\rVert}\right)$: [§15: Weight initialization and gradient flow](https://github.com/yash9614/lear_deepintodl/blob/main/docs/DL_CONCEPTS_CHEATSHEET.md#15-weight-initialization-and-gradient-flow)
    - **Schedules**: StepLR, cosine annealing, linear warmup plus cosine, OneCycle and ReduceLROnPlateau: [§16: Learning-rate schedules](https://github.com/yash9614/lear_deepintodl/blob/main/docs/DL_CONCEPTS_CHEATSHEET.md#16-learning-rate-schedules)
  - You should be able to explain:
    - How SGD, momentum and Adam differ.
    - Why initialization matters for vanishing or exploding gradients, and what a learning-rate schedule does.
  - Run: [concepts_code/03_optimizers_and_lr_schedules.py](https://github.com/yash9614/lear_deepintodl/blob/main/concepts_code/03_optimizers_and_lr_schedules.py)
- [ ] **Agentic AI: LangGraph basics: state, nodes, edges and reducers (Roadmap Phase 2)**
  - Read: [02-langgraph-basics/README.md: Core Concepts](https://github.com/yash9614/agentic-ai-learning-path/blob/main/02-langgraph-basics/README.md#core-concepts) · [Advanced Concepts](https://github.com/yash9614/agentic-ai-learning-path/blob/main/02-langgraph-basics/README.md#advanced-concepts-telusko--external-tutorials) · [Conditional edges for evaluation / fallback](https://github.com/yash9614/agentic-ai-learning-path/blob/main/02-langgraph-basics/STATE-ROUTING-CHECKPOINTING.md#2-conditional-edges-for-evaluation--fallback-chat_2py)
  - You should be able to explain:
    - What state, nodes, edges and conditional edges are in a StateGraph.
    - Why parallel nodes that write the same state field need a reducer.
  - Run: [02-langgraph-basics/examples/01_state_nodes_edges.py](https://github.com/yash9614/agentic-ai-learning-path/blob/main/02-langgraph-basics/examples/01_state_nodes_edges.py)
- [ ] **Generative AI: LangChain building blocks, chains and memory (Stage 2)**
  - Read: [Chains: LCEL Replaces LLMChain](https://github.com/yash9614/generative-ai-learning-path/blob/main/02-LangChain-Basics/LANGCHAIN-BUILDING-BLOCKS-AND-MEMORY.md#3-chains-lcel-replaces-llmchain) · [Memory Types](https://github.com/yash9614/generative-ai-learning-path/blob/main/02-LangChain-Basics/LANGCHAIN-BUILDING-BLOCKS-AND-MEMORY.md#5-memory-types)
  - You should be able to explain:
    - How LCEL chains pass the output of one step into the next.
    - The difference between buffer, window and summary memory, and per-session message history.

### Day 3 · 🎯 Interview questions

Classic interview problems for today's topics (basic maths and strings, SQL ranking), kept separate from the practice above. Easy and simple Medium only, like the trackers.

**Coding interview problems**

- [ ] **Striver** · [Reverse a number](https://takeuforward.org/practice/dsa/reverse-a-number) · Core · Reverse number · building a number with `* 10` and `% 10` · (from tracker) · Solution: solution on the takeUforward problem page
- [ ] **Striver** · [Check if the Number is Armstrong](https://takeuforward.org/practice/dsa/check-if-the-number-if-armstrong) · Basic · Armstrong number · digit extraction, powers, `len(str(n))` · (from tracker) · Solution: solution on the takeUforward problem page
- [ ] **StrataScratch 9892** · [Second Highest Salary](https://platform.stratascratch.com/coding/9892-second-highest-salary) · Medium · Ranking · Amazon, Dropbox · (from tracker) · Solution: [Solution tab](https://platform.stratascratch.com/coding/9892-second-highest-salary/official-solution)
- [ ] **StrataScratch 2141** · [Most Recent Employee Login Details](https://platform.stratascratch.com/coding/2141-most-recent-employee-login-details) · Easy · Latest row per employee (rank) · Amazon · (from tracker) · Solution: [Solution tab](https://platform.stratascratch.com/coding/2141-most-recent-employee-login-details/official-solution)
- [ ] **LeetCode 202** · [Happy Number](https://leetcode.com/problems/happy-number/) · Easy · Digits: sum of squares, `set()` to detect a cycle · (from tracker) · Solution: [LeetCode solutions](https://leetcode.com/problems/happy-number/solutions/) (the official editorial is Premium)
- [ ] **LeetCode 177** · [Nth Highest Salary](https://leetcode.com/problems/nth-highest-salary/) · Medium · Nth highest with a function · (from tracker) · Solution: [LeetCode solutions](https://leetcode.com/problems/nth-highest-salary/solutions/) (the official editorial is Premium)

**Conceptual interview questions (stats, ML, DL)**

- [ ] **Statistics:** What is the difference between a PMF and a PDF? Answer: [distributions.md](https://github.com/yash9614/st_aats1/blob/main/distributions.md#interview-style-qa) (Q1)
- [ ] **Statistics:** Why standardize a variable? Answer: [distributions.md](https://github.com/yash9614/st_aats1/blob/main/distributions.md#interview-style-qa) (Q2) · StrataScratch: [Z and t distributions](https://platform.stratascratch.com/technical/2371-z-and-t-distributions) (State Farm, SAP): “What is the difference between the standard normal distribution (Z-distribution) and the Student's t-distribution?” · [Solutions tab](https://platform.stratascratch.com/technical/2371-z-and-t-distributions/solutions)
- [ ] **Machine learning:** What is the OLS closed form, and what does multicollinearity do to the coefficients? Answer: [questions.md](https://github.com/yash9614/ml-core-notes/blob/main/interview/questions.md#02-linear-regression) (Q2, Q5) · StrataScratch: [Variance Inflation Factor](https://platform.stratascratch.com/stats-coding/10683-variance-inflation-factor) (Scale AI, OpenAI): “Detect multicollinearity by computing each predictor's variance inflation factor.”
- [ ] **Deep learning:** Xavier vs Kaiming initialization? Answer: [DL_INTERVIEW_QUESTIONS.md](https://github.com/yash9614/lear_deepintodl/blob/main/docs/DL_INTERVIEW_QUESTIONS.md#b2-initialization-and-gradient-flow) (B2 Q8)

### Day 3 · End-of-day review

- [ ] **Statistics:** Which distribution fits a given problem, and how do you standardise a normal variable? Answer: [distributions.md](https://github.com/yash9614/st_aats1/blob/main/distributions.md#choosing-a-distribution)
- [ ] **Machine learning:** Ridge vs Lasso, and why scale features before using them? Answer: [questions.md](https://github.com/yash9614/ml-core-notes/blob/main/interview/questions.md#03-regularization) (Q1, Q3)
- [ ] **Deep learning:** SGD with Momentum vs RMSProp vs Adam? Answer: [DL_INTERVIEW_QUESTIONS.md](https://github.com/yash9614/lear_deepintodl/blob/main/docs/DL_INTERVIEW_QUESTIONS.md#a2-optimizers-ch8) (A2 Q1)
- [ ] **Agentic AI:** What does a conditional edge function return, and what does the `add_messages` reducer do? Answer: [DEBUGGING-SCENARIOS.md](https://github.com/yash9614/agentic-ai-learning-path/blob/main/08-projects-and-interview/DEBUGGING-SCENARIOS.md#langgraph) (Q9–Q10)
- [ ] **Generative AI:** ConversationBufferMemory vs ConversationBufferWindowMemory? Answer: [IMPORTANT-QUESTIONS.md](https://github.com/yash9614/generative-ai-learning-path/blob/main/IMPORTANT-QUESTIONS.md#9-langchain-building-blocks-chains--memory-types) (Q6)

---

## Day 4: Strings and lists, SQL dates, and inference, classification and RAG

### Day 4 · Python

**Focus:** Stages 5–6: strings, then lists. Problems are copied from the [Python tracker](python_tracker).

- [ ] **HackerRank** · [String Validators](https://www.hackerrank.com/challenges/string-validators/problem) · Easy · String methods · `isalnum()`, `isalpha()`, `isdigit()`, `islower()`, `isupper()`, `any()` · Solution: [HackerRank editorial](https://www.hackerrank.com/challenges/string-validators/editorial)
- [ ] **iNeuron PB-A13-Q5** · [Write a program that accepts a sentence and calculate the number of letters and digits. (`hello world! 123` → `LETTERS 10`, `DIGITS 3`)](https://github.com/amanovishnu/ineuron-full-stack-data-science-assignments/blob/main/Python/Python%20Programming%20Basic%20Assignment/13.Programming%20Assignment_13.ipynb) · Basic · Character checks · `isalpha()`, `isdigit()`, counters · (from iNeuron thread) · Solution: self-check: write it yourself, compare with the sample in the line if there is one, and test edge cases
- [ ] **iNeuron PB-A15-Q4** · [Assuming that we have some email addresses in the "username@companyname.com" format, please write program to print the user name of a given email address. (`john@google.com` → `john`)](https://github.com/amanovishnu/ineuron-full-stack-data-science-assignments/blob/main/Python/Python%20Programming%20Basic%20Assignment/15.Programming%20Assignment_15.ipynb) · Basic · String methods · `split('@')`, slicing, `index()` · (from iNeuron thread) · Solution: self-check: write it yourself, compare with the sample in the line if there is one, and test edge cases
- [ ] **HackerRank** · [Lists](https://www.hackerrank.com/challenges/python-lists/problem) · Easy · Lists · `append()`, `insert()`, `remove()`, `pop()`, `sort()`, `reverse()` · Solution: [HackerRank editorial](https://www.hackerrank.com/challenges/python-lists/editorial)
- [ ] **HackerRank** · [List Comprehensions](https://www.hackerrank.com/challenges/list-comprehensions/problem) · Easy · Lists · list comprehensions with conditions, nested loops · Solution: [HackerRank editorial](https://www.hackerrank.com/challenges/list-comprehensions/editorial)
- [ ] **Drill** · List slicing and reversing: from a list of daily temperatures, get the first 7 days, the last 7 days, every 3rd day, the reversed list and a shallow copy, using only slicing · Easy · Lists · slicing `[:7]`, `[-7:]`, `[::3]`, `[::-1]`, `[:]` · (from iNeuron thread) · Solution: self-check: compare against the sample in the line if there is one, otherwise test a few inputs by hand

### Day 4 · SQL

**Focus:** Dates: monthly grouping, date self-joins and date filters. Problems are copied from the [SQL tracker](question_tracker.md).

- [ ] **2056** · [Number of Shipments Per Month](https://platform.stratascratch.com/coding/2056-number-of-shipments-per-month) · Easy · Monthly counts, composite key · Amazon · Solution: Solution and Discussion tabs on the StrataScratch question page
- [ ] **#197** · [Rising Temperature](https://leetcode.com/problems/rising-temperature/) · Easy · Self-join on consecutive dates · Solution: [LeetCode solutions](https://leetcode.com/problems/rising-temperature/solutions/) · [official editorial](https://leetcode.com/problems/rising-temperature/editorial/)
- [ ] **9782** · [Customer Revenue In March](https://platform.stratascratch.com/coding/9782-customer-revenue-in-march) · Medium · Date filter, SUM per customer · Meta/Facebook · Solution: Solution and Discussion tabs on the StrataScratch question page

### Day 4 · Concepts of the day

- [ ] **Statistics: Sampling, the CLT, the bootstrap and confidence intervals (Roadmap Phases 4–5)**
  - Specific concepts:
    - **Sampling distribution**: the distribution of a statistic such as $\bar x$ across repeated samples: [Sampling distribution and the CLT](https://github.com/yash9614/st_aats1/blob/main/sampling_bootstrap_clt.md#sampling-distribution-and-the-clt)
    - **Central limit theorem**: $\bar X_n \approx N\!\left(\mu,\ \frac{\sigma^2}{n}\right)$ for large $n$, for i.i.d. data with finite variance: [Sampling distribution and the CLT](https://github.com/yash9614/st_aats1/blob/main/sampling_bootstrap_clt.md#sampling-distribution-and-the-clt)
    - **Standard error** $SE=\frac{s}{\sqrt n}$; quadrupling $n$ halves the SE: [Sampling distribution and the CLT](https://github.com/yash9614/st_aats1/blob/main/sampling_bootstrap_clt.md#sampling-distribution-and-the-clt)
    - **Bootstrap**: resample with replacement, then take the SD of the bootstrap statistics as the SE and percentiles as the interval; works for any statistic: [The bootstrap](https://github.com/yash9614/st_aats1/blob/main/sampling_bootstrap_clt.md#the-bootstrap)
    - **Bootstrap limits**: it cannot fix a tiny or biased sample, and it is unreliable for extreme quantiles; bagging is bootstrap plus aggregated predictions: [The bootstrap](https://github.com/yash9614/st_aats1/blob/main/sampling_bootstrap_clt.md#the-bootstrap)
    - **t-interval for a mean** $\bar x \pm t_{\alpha/2,\,n-1}\,\frac{s}{\sqrt n}$ and **Wald interval for a proportion** $\hat p \pm z_{\alpha/2}\sqrt{\frac{\hat p(1-\hat p)}{n}}$: [Confidence intervals](https://github.com/yash9614/st_aats1/blob/main/sampling_bootstrap_clt.md#confidence-intervals)
    - **Interpretation**: across many repeated samples, about $x\%$ of the intervals contain the true value; higher confidence widens the interval, larger $n$ narrows it: [Confidence intervals](https://github.com/yash9614/st_aats1/blob/main/sampling_bootstrap_clt.md#confidence-intervals)
  - You should be able to explain:
    - What the central limit theorem says about sample means, and what it does not say.
    - How to interpret a 95% confidence interval correctly, and how the bootstrap builds one.
  - Run: [code/03_bootstrap_ci_clt.py](https://github.com/yash9614/st_aats1/blob/main/code/03_bootstrap_ci_clt.py)
- [ ] **Machine learning: Logistic regression and classification (Roadmap Stage 4)**
  - Specific concepts:
    - **Sigmoid** $\sigma(z)=\frac{1}{1+e^{-z}}$, and its stable form $\frac{1}{2}\bigl(1+\tanh(z/2)\bigr)$: [Sigmoid](https://github.com/yash9614/ml-core-notes/blob/main/notes/04-logistic-regression.md#sigmoid)
    - **Log loss (binary cross-entropy)**, computed from logits for stability; do not use squared error on the probability: [Loss](https://github.com/yash9614/ml-core-notes/blob/main/notes/04-logistic-regression.md#loss)
    - **Coefficients are changes in log-odds**, and $\exp(w_j)$ is an odds ratio: [Coefficients](https://github.com/yash9614/ml-core-notes/blob/main/notes/04-logistic-regression.md#coefficients)
    - **Multiclass**: one-vs-rest (one binary model per class) vs softmax (one joint model whose probabilities sum to 1): [Multiclass](https://github.com/yash9614/ml-core-notes/blob/main/notes/04-logistic-regression.md#multiclass)
    - **Decision threshold**: 0.5 is not sacred; tune it on a precision-recall curve when classes are imbalanced or error costs differ: [Threshold](https://github.com/yash9614/ml-core-notes/blob/main/notes/04-logistic-regression.md#threshold)
  - You should be able to explain:
    - How the sigmoid turns a linear score into a probability, and what log-loss measures.
    - Why 0.5 is not always the right decision threshold.
  - Run: [code/06_logistic_regression_glm.py](https://github.com/yash9614/ml-core-notes/blob/main/code/06_logistic_regression_glm.py)
- [ ] **Deep learning: Regularization and normalization (Roadmap Phase 3)**
  - Specific concepts:
    - **Overfitting** shows as low training loss with rising validation loss: [§6: Regularization and normalization](https://github.com/yash9614/lear_deepintodl/blob/main/docs/DL_CONCEPTS_CHEATSHEET.md#6-regularization-and-normalization)
    - **Early stopping** keeps the best weights when validation loss stops improving: [§6: Regularization and normalization](https://github.com/yash9614/lear_deepintodl/blob/main/docs/DL_CONCEPTS_CHEATSHEET.md#6-regularization-and-normalization)
    - **Dropout** zeroes activations with probability $p$ (typically 0.2 to 0.5) and is off in eval mode; PyTorch scales survivors by $1/(1-p)$ during training: [§6: Regularization and normalization](https://github.com/yash9614/lear_deepintodl/blob/main/docs/DL_CONCEPTS_CHEATSHEET.md#6-regularization-and-normalization)
    - **L2 / weight decay** $L+\frac{\lambda}{2}\lVert W\rVert_2^2$ vs **L1** $\lambda\lVert W\rVert_1$; L2 and weight decay are equivalent for SGD but not for Adam, which is why AdamW exists: [§6: Regularization and normalization](https://github.com/yash9614/lear_deepintodl/blob/main/docs/DL_CONCEPTS_CHEATSHEET.md#6-regularization-and-normalization)
    - **Batch normalisation** $\hat x=\frac{x-\mu_B}{\sqrt{\sigma_B^2+\epsilon}}$, $y=\gamma\hat x+\beta$: [§6: Regularization and normalization](https://github.com/yash9614/lear_deepintodl/blob/main/docs/DL_CONCEPTS_CHEATSHEET.md#6-regularization-and-normalization)
    - **BatchNorm vs LayerNorm**: BatchNorm normalises over the batch per feature and differs between train and eval; LayerNorm normalises over features per sample and is the Transformer choice: [§17: BatchNorm vs LayerNorm](https://github.com/yash9614/lear_deepintodl/blob/main/docs/DL_CONCEPTS_CHEATSHEET.md#17-normalization-layers-batchnorm-vs-layernorm)
    - **Train vs eval**: call `model.eval()` so dropout is off and BatchNorm uses running averages: [§6: Regularization and normalization](https://github.com/yash9614/lear_deepintodl/blob/main/docs/DL_CONCEPTS_CHEATSHEET.md#6-regularization-and-normalization)
  - You should be able to explain:
    - How dropout, weight decay and early stopping fight overfitting.
    - How BatchNorm and LayerNorm differ, and how training curves show overfitting.
  - Run: [concepts_code/04_batchnorm_layernorm_dropout.py](https://github.com/yash9614/lear_deepintodl/blob/main/concepts_code/04_batchnorm_layernorm_dropout.py)
- [ ] **Agentic AI: Tool calling and the ReAct loop (Roadmap Phase 3)**
  - Read: [From Chain-of-Thought to an Agent](https://github.com/yash9614/agentic-ai-learning-path/blob/main/03-react-and-tool-calling/FROM-SCRATCH-TOOL-AGENT.md#1-from-chain-of-thought-to-an-agent) · [The pieces of the loop](https://github.com/yash9614/agentic-ai-learning-path/blob/main/03-react-and-tool-calling/FROM-SCRATCH-TOOL-AGENT.md#2-the-pieces-of-the-loop) · [Prompted loop vs native tool calling vs LangGraph](https://github.com/yash9614/agentic-ai-learning-path/blob/main/03-react-and-tool-calling/FROM-SCRATCH-TOOL-AGENT.md#4-prompted-loop-vs-native-tool-calling-vs-langgraph)
  - You should be able to explain:
    - The ReAct loop: reason, call a tool, observe, repeat.
    - How native tool calling differs from a prompted loop, and how to stop runaway loops.
  - Run: [03-react-and-tool-calling/examples/01_manual_tool_loop.py](https://github.com/yash9614/agentic-ai-learning-path/blob/main/03-react-and-tool-calling/examples/01_manual_tool_loop.py)
- [ ] **Generative AI: RAG basics: chunking, embeddings, retrieval and citations (Stage 3: RAG Systems)**
  - Read: [Chunking](https://github.com/yash9614/generative-ai-learning-path/blob/main/03-RAG-Systems/SIMPLE-RAG-PROJECT-GUIDE.md#1-chunking) · [Embeddings](https://github.com/yash9614/generative-ai-learning-path/blob/main/03-RAG-Systems/SIMPLE-RAG-PROJECT-GUIDE.md#2-embeddings) · [Retrieval](https://github.com/yash9614/generative-ai-learning-path/blob/main/03-RAG-Systems/SIMPLE-RAG-PROJECT-GUIDE.md#3-retrieval) · [The simple pipeline](https://github.com/yash9614/generative-ai-learning-path/blob/main/03-RAG-Systems/SIMPLE-RAG-PROJECT-GUIDE.md#the-simple-pipeline)
  - You should be able to explain:
    - The RAG pipeline from documents to chunks, embeddings, retrieval and a grounded answer.
    - Why chunk size and overlap change retrieval quality, and why answers should cite sources.
  - Run: [starter-templates/01_rag_chroma_citations.py](https://github.com/yash9614/generative-ai-learning-path/blob/main/starter-templates/01_rag_chroma_citations.py) (needs an API key to run)

### Day 4 · 🎯 Interview questions

Classic interview problems for today's topics (strings and lists, SQL dates), kept separate from the practice above. Easy and simple Medium only, like the trackers.

**Coding interview problems**

- [ ] **Striver** · [Reverse a String](https://takeuforward.org/practice/dsa/reverse-a-string) · Basic · Strings · two pointers or slicing `[::-1]` · Solution: solution on the takeUforward problem page
- [ ] **Striver** · [Count Vowels, Consonants, and Spaces in a String](https://takeuforward.org/practice/dsa/count-vowels-consonants-and-spaces-in-a-string) · Basic · Strings · loop over characters, membership test · Solution: solution on the takeUforward problem page
- [ ] **StrataScratch 9844** · [Employees Who Joined in February 2014](https://platform.stratascratch.com/coding/9844-find-all-workers-who-joined-on-february-2014) · Easy · Date filtering · Amazon · (from tracker) · Solution: [Solution tab](https://platform.stratascratch.com/coding/9844-find-all-workers-who-joined-on-february-2014/official-solution)
- [ ] **StrataScratch 10363** · [Weekly Orders Report](https://platform.stratascratch.com/coding/10363-weekly-orders-report) · Easy · Weekly order aggregation · Amazon · (from tracker) · Solution: [Solution tab](https://platform.stratascratch.com/coding/10363-weekly-orders-report/official-solution)
- [ ] **LeetCode 125** · [Valid Palindrome](https://leetcode.com/problems/valid-palindrome/) ([NeetCode](https://neetcode.io/problems/is-palindrome/question)) · Easy · Strings: `isalnum()`, `lower()`, compare with the reverse · (from tracker) · Solution: [LeetCode solutions](https://leetcode.com/problems/valid-palindrome/solutions/) (the official editorial is Premium)
- [ ] **LeetCode 58** · [Length of Last Word](https://leetcode.com/problems/length-of-last-word/) · Easy · String methods: `split()`, `strip()`, `len()` · (from tracker) · Solution: [LeetCode solutions](https://leetcode.com/problems/length-of-last-word/solutions/) (the official editorial is Premium)

**Conceptual interview questions (stats, ML, DL)**

- [ ] **Statistics:** State the central limit theorem. Answer: [sampling_bootstrap_clt.md](https://github.com/yash9614/st_aats1/blob/main/sampling_bootstrap_clt.md#interview-style-qa) (Q1) · StrataScratch: [Standard Error of the Mean](https://platform.stratascratch.com/technical/2361-standard-error-of-the-mean) (Google): “What is the standard error of the mean?” · [Solutions tab](https://platform.stratascratch.com/technical/2361-standard-error-of-the-mean/solutions)
- [ ] **Statistics:** What happens to a confidence interval if $n$ is quadrupled? Answer: [sampling_bootstrap_clt.md](https://github.com/yash9614/st_aats1/blob/main/sampling_bootstrap_clt.md#interview-style-qa) (Q4) · StrataScratch: [Margin of Error](https://platform.stratascratch.com/technical/2315-margin-of-error) (Google): “For sample size n, the margin of error is 3. How many more samples do we need to bring the margin of error down to 0.3?” · [Solutions tab](https://platform.stratascratch.com/technical/2315-margin-of-error/solutions)
- [ ] **Machine learning:** Why use the sigmoid in logistic regression, and what does a coefficient mean? Answer: [questions.md](https://github.com/yash9614/ml-core-notes/blob/main/interview/questions.md#04-logistic-regression) (Q2, Q4)
- [ ] **Deep learning:** L1 vs L2 regularization: when is L1 preferred? Answer: [DL_INTERVIEW_QUESTIONS.md](https://github.com/yash9614/lear_deepintodl/blob/main/docs/DL_INTERVIEW_QUESTIONS.md#a3-regularization-ch9) (A3 Q2)

### Day 4 · End-of-day review

- [ ] **Statistics:** A 95% CI for the mean is (480.8, 559.2). Interpret it correctly. Answer: [interview_qa_complete_statistics.md](https://github.com/yash9614/st_aats1/blob/main/interview_qa_complete_statistics.md#estimation-and-tests-1430) (Q14)
- [ ] **Machine learning:** When is 0.5 the wrong threshold for logistic regression? Answer: [questions.md](https://github.com/yash9614/ml-core-notes/blob/main/interview/questions.md#04-logistic-regression) (Q5)
- [ ] **Deep learning:** How does Dropout prevent overfitting, and BatchNorm vs LayerNorm? Answer: [DL_INTERVIEW_QUESTIONS.md](https://github.com/yash9614/lear_deepintodl/blob/main/docs/DL_INTERVIEW_QUESTIONS.md#b4-normalization-and-regularization) (B4 Q18)
- [ ] **Agentic AI:** Prompted agent loop vs native tool calling, and how do you stop infinite loops? Answer: [DEBUGGING-SCENARIOS.md](https://github.com/yash9614/agentic-ai-learning-path/blob/main/08-projects-and-interview/DEBUGGING-SCENARIOS.md#agents--tool-calling) (Q4–Q5)
- [ ] **Generative AI:** Explain the RAG pipeline, and how do chunk size and overlap affect RAG? Answer: [IMPORTANT-QUESTIONS.md](https://github.com/yash9614/generative-ai-learning-path/blob/main/IMPORTANT-QUESTIONS.md#3-rag-systems--queued-rag) (Q1, Q4)

---

## Day 5: Dictionaries and recursion, SQL self-joins, and evaluation

### Day 5 · Python

**Focus:** Stages 6–7: lists, dictionaries, functions and recursion. Problems are copied from the [Python tracker](python_tracker).

- [ ] **HackerRank** · [Find the Runner-Up Score!](https://www.hackerrank.com/challenges/find-second-maximum-number-in-a-list/problem) · Easy · Lists · `set()`, `sorted()`, `max()` · Solution: [HackerRank editorial](https://www.hackerrank.com/challenges/find-second-maximum-number-in-a-list/editorial)
- [ ] **HackerRank** · [Finding the percentage](https://www.hackerrank.com/challenges/finding-the-percentage/problem) · Easy · Dictionaries · dict lookup, averages, formatted output · Solution: [HackerRank editorial](https://www.hackerrank.com/challenges/finding-the-percentage/editorial)
- [ ] **iNeuron PB-A12-Q3** · [Write a Python program to Merging two Dictionaries?](https://github.com/amanovishnu/ineuron-full-stack-data-science-assignments/blob/main/Python/Python%20Programming%20Basic%20Assignment/12.Programming%20Assignment_12.ipynb) · Basic · Dictionaries · `update()`, `{**d1, **d2}`, or `|` · (from iNeuron thread) · Solution: self-check: write it yourself, compare with the sample in the line if there is one, and test edge cases
- [ ] **Drill** · Tuple unpacking: for records like `("Amit", "Engineering", 75000)`, print "Amit works in Engineering and earns 75000", and build separate lists of names and salaries · Easy · Tuples · unpacking in a `for` loop, f-strings, `zip(*records)` · (from iNeuron thread) · Solution: self-check: compare against the sample in the line if there is one, otherwise test a few inputs by hand
- [ ] **HackerRank** · [Map and Lambda Function](https://www.hackerrank.com/challenges/map-and-lambda-expression/problem) · Easy · Functions · functions, `lambda`, `map()`, `list()` · Solution: [HackerRank editorial](https://www.hackerrank.com/challenges/map-and-lambda-expression/editorial)
- [ ] **Drill** · Flatten a nested list with recursion: `[[1,2],[3,[4,5]]]` → `[1,2,3,4,5]` · Easy · Recursion on nested lists · recursion, `isinstance(x, list)`, extending a result list · (from iNeuron thread) · Solution: self-check: compare against the sample in the line if there is one, otherwise test a few inputs by hand

### Day 5 · SQL

**Focus:** Self-joins and anti-joins. Problems are copied from the [SQL tracker](question_tracker.md).

- [ ] **10816** · [Employees Earning More Than Their Manager](https://platform.stratascratch.com/coding/10816-employees-earning-more-than-their-manager) · Easy · Self-join: employee vs manager salary · Solution: Solution and Discussion tabs on the StrataScratch question page
- [ ] **9894** · [Employee and Manager Salaries](https://platform.stratascratch.com/coding/9894-employee-and-manager-salaries) · Medium · Self-join · (from practice board) · Solution: Solution and Discussion tabs on the StrataScratch question page
- [ ] **#1978** · [Employees Whose Manager Left the Company](https://leetcode.com/problems/employees-whose-manager-left-the-company/) · Easy · Anti-join on manager id · Solution: [LeetCode solutions](https://leetcode.com/problems/employees-whose-manager-left-the-company/solutions/)
- [ ] **2043** · [Employees' Without Annual Review](https://platform.stratascratch.com/coding/2043-employees-without-annual-review) · Easy · Anti-join: employees never reviewed · Solution: Solution and Discussion tabs on the StrataScratch question page

*Optional pandas:* solve the same problem in pandas, from the [pandas tracker](pandas_tracker):

- [ ] (optional pandas) **StrataScratch 9894** · [Employee and Manager Salaries](https://platform.stratascratch.com/coding/9894-employee-and-manager-salaries) · Medium · Self-merge (employee to manager) · `merge(df, df, ...)`, compare salaries · (also in SQL tracker) · (from practice board)

### Day 5 · Concepts of the day

- [ ] **Statistics: Hypothesis testing, p-values and error types (Roadmap Phase 6)**
  - Specific concepts:
    - **The testing steps**: state $H_0$ and $H_1$, choose $\alpha$ and one or two tails, compute the statistic, compare with the critical value or compare the p-value with $\alpha$, then reject or fail to reject $H_0$: [The testing mechanism](https://github.com/yash9614/st_aats1/blob/main/hypothesis_testing_worked_examples.md#the-testing-mechanism)
    - **Never say "accept $H_0$ as true"**: [The testing mechanism](https://github.com/yash9614/st_aats1/blob/main/hypothesis_testing_worked_examples.md#the-testing-mechanism)
    - **z statistic** $z=\frac{\bar x-\mu_0}{\sigma/\sqrt n}$: [The testing mechanism](https://github.com/yash9614/st_aats1/blob/main/hypothesis_testing_worked_examples.md#the-testing-mechanism)
    - **z-test or t-test**: use t with $s$ and $df=n-1$ when $\sigma$ is unknown; paired t-test for paired measurements, Welch t-test for two groups: [z-test or t-test?](https://github.com/yash9614/st_aats1/blob/main/hypothesis_testing_worked_examples.md#z-test-or-t-test)
    - **p-value**: the tail area beyond the observed statistic under $H_0$; reject $H_0$ when $p<\alpha$: [The p-value in one picture](https://github.com/yash9614/st_aats1/blob/main/hypothesis_testing_worked_examples.md#the-p-value-in-one-picture)
    - **Type I error** (false positive, probability $\alpha$) and **Type II error** (false negative, probability $\beta$); power is $1-\beta$: [Type I and Type II errors](https://github.com/yash9614/st_aats1/blob/main/hypothesis_testing_worked_examples.md#type-i-and-type-ii-errors)
    - **Trade-off**: lowering $\alpha$ reduces Type I errors but raises $\beta$, unless $n$ increases: [Type I and Type II errors](https://github.com/yash9614/st_aats1/blob/main/hypothesis_testing_worked_examples.md#type-i-and-type-ii-errors)
  - You should be able to explain:
    - What a p-value is, and what it is not.
    - The difference between Type I and Type II errors, and when to use a z-test vs a t-test.
  - Run: [code/12_z_t_tests_worked_examples.py](https://github.com/yash9614/st_aats1/blob/main/code/12_z_t_tests_worked_examples.py)
- [ ] **Machine learning: Model evaluation: metrics, thresholds and cross-validation (Roadmap Stage 5)**
  - Specific concepts:
    - **Accuracy** is misleading when one class dominates: [Classification metrics, intuition](https://github.com/yash9614/ml-core-notes/blob/main/notes/12-metrics-and-validation.md#classification-metrics--intuition)
    - **Precision** $=\frac{TP}{TP+FP}$ when false alarms are costly; **recall** $=\frac{TP}{TP+FN}$ when misses are costly; **F1** is their harmonic mean: [Classification metrics, intuition](https://github.com/yash9614/ml-core-notes/blob/main/notes/12-metrics-and-validation.md#classification-metrics--intuition)
    - **ROC-AUC vs PR-AUC**: ROC-AUC measures ranking across thresholds, PR-AUC focuses on the positive class and suits rare events; **log loss** penalises confident wrong predictions: [Classification metrics, intuition](https://github.com/yash9614/ml-core-notes/blob/main/notes/12-metrics-and-validation.md#classification-metrics--intuition)
    - **Precision-recall trade-off**: a lower threshold raises recall and lowers precision: [Precision-recall tradeoffs](https://github.com/yash9614/ml-core-notes/blob/main/notes/12-metrics-and-validation.md#precision-recall-tradeoffs)
    - **K-fold, stratified K-fold**, and rolling or expanding windows for time series: [Cross-validation, intuition](https://github.com/yash9614/ml-core-notes/blob/main/notes/12-metrics-and-validation.md#cross-validation--intuition)
  - You should be able to explain:
    - When precision, recall, F1 or ROC-AUC is the right metric, especially with imbalanced classes.
    - How cross-validation estimates performance, and why the test set stays untouched.
  - Run: [code/07_classification_metrics.py](https://github.com/yash9614/ml-core-notes/blob/main/code/07_classification_metrics.py)
- [ ] **Deep learning: Evaluation metrics and class imbalance (Roadmap Phase 9)**
  - Specific concepts:
    - **Precision, recall and F1** formulas, and when each matters: [§21: Evaluation metrics and class imbalance](https://github.com/yash9614/lear_deepintodl/blob/main/docs/DL_CONCEPTS_CHEATSHEET.md#21-evaluation-metrics-and-class-imbalance)
    - **ROC-AUC** as the probability that a random positive scores above a random negative; **PR-AUC** is more informative for rare positives: [§21: Evaluation metrics and class imbalance](https://github.com/yash9614/lear_deepintodl/blob/main/docs/DL_CONCEPTS_CHEATSHEET.md#21-evaluation-metrics-and-class-imbalance)
    - **MAE, RMSE and $R^2$** for regression: [§21: Evaluation metrics and class imbalance](https://github.com/yash9614/lear_deepintodl/blob/main/docs/DL_CONCEPTS_CHEATSHEET.md#21-evaluation-metrics-and-class-imbalance)
    - **Imbalance**: always predicting "negative" can score 95% accuracy: [§21: Evaluation metrics and class imbalance](https://github.com/yash9614/lear_deepintodl/blob/main/docs/DL_CONCEPTS_CHEATSHEET.md#21-evaluation-metrics-and-class-imbalance)
    - **Fixes**: class weights (`pos_weight=neg/pos`), resampling, focal loss, and tuning the threshold on the validation set, never the test set: [§21: Evaluation metrics and class imbalance](https://github.com/yash9614/lear_deepintodl/blob/main/docs/DL_CONCEPTS_CHEATSHEET.md#21-evaluation-metrics-and-class-imbalance)
  - You should be able to explain:
    - Why accuracy misleads on imbalanced data, and what to report instead.
    - How class weights, resampling and threshold choice change a classifier's errors.
  - Run: [concepts_code/11_metrics_and_overfitting.py](https://github.com/yash9614/lear_deepintodl/blob/main/concepts_code/11_metrics_and_overfitting.py)
- [ ] **Agentic AI: Agentic RAG and RAG evaluation (Roadmap Phase 4)**
  - Read: [Family Overview](https://github.com/yash9614/agentic-ai-learning-path/blob/main/04-agentic-rag/CORRECTIVE-ADAPTIVE-AGENTIC-RAG-GRAPHS.md#1-family-overview-from-the-35-39-rags-slides) · [Which Pattern When](https://github.com/yash9614/agentic-ai-learning-path/blob/main/04-agentic-rag/CORRECTIVE-ADAPTIVE-AGENTIC-RAG-GRAPHS.md#5-which-pattern-when) · [RAGAS: What RAGAS measures](https://github.com/yash9614/agentic-ai-learning-path/blob/main/04-agentic-rag/RAGAS-EVALUATION-RUNNABLE.md#1-what-ragas-measures) · [Evaluating agents, not just RAG](https://github.com/yash9614/agentic-ai-learning-path/blob/main/04-agentic-rag/RAGAS-EVALUATION-RUNNABLE.md#6-evaluating-agents-not-just-rag)
  - You should be able to explain:
    - How corrective and adaptive RAG grade retrieved documents and retry or reroute.
    - What faithfulness, answer relevancy and context precision/recall measure.
  - Run: [04-agentic-rag/examples/01_corrective_rag_mini.py](https://github.com/yash9614/agentic-ai-learning-path/blob/main/04-agentic-rag/examples/01_corrective_rag_mini.py)
- [ ] **Generative AI: Production RAG and evaluation with LangSmith and RAGAS (Stage 3)**
  - Read: [Hybrid Search](https://github.com/yash9614/generative-ai-learning-path/blob/main/03-RAG-Systems/PRODUCTION-RAG-GUIDE.md#1-hybrid-search-dense--bm25--rrf) · [Reranking](https://github.com/yash9614/generative-ai-learning-path/blob/main/03-RAG-Systems/PRODUCTION-RAG-GUIDE.md#2-reranking) · [Evaluation with Numbers](https://github.com/yash9614/generative-ai-learning-path/blob/main/03-RAG-Systems/PRODUCTION-RAG-GUIDE.md#3-evaluation-with-numbers) · [RAGAS Metrics](https://github.com/yash9614/generative-ai-learning-path/blob/main/03-RAG-Systems/LANGSMITH-AND-RAGAS-EVALUATION.md#6-ragas-metrics)
  - You should be able to explain:
    - Why hybrid search and reranking beat plain vector search.
    - How to evaluate retrieval and generation separately, with numbers.
  - Run: [examples/langsmith-rag-eval/rag_eval.py](https://github.com/yash9614/agentic-ai-learning-path/blob/main/examples/langsmith-rag-eval/rag_eval.py) (in the agentic AI repo)

### Day 5 · 🎯 Interview questions

Classic interview problems for today's topics (recursion, SQL self-joins and anti-joins), kept separate from the practice above. Easy and simple Medium only, like the trackers.

**Coding interview problems**

- [ ] **Striver** · [Sum of First N Numbers](https://takeuforward.org/practice/dsa/sum-of-first-n-numbers) · Basic · Recursion · base case, recursive call · (from tracker) · Solution: solution on the takeUforward problem page
- [ ] **Striver** · [Factorial of a Given Number](https://takeuforward.org/practice/dsa/factorial-of-a-given-number-ii) · Basic · Recursion · recursive factorial · (from tracker) · Solution: solution on the takeUforward problem page
- [ ] **StrataScratch 9856** · [Employees With the Same Salary](https://platform.stratascratch.com/coding/9856-find-employees-with-the-same-salary) · Medium · Self-join: duplicate salaries · Amazon · (from tracker) · Solution: [Solution tab](https://platform.stratascratch.com/coding/9856-find-employees-with-the-same-salary/official-solution)
- [ ] **StrataScratch 2109** · [Products with No Sales](https://platform.stratascratch.com/coding/2109-products-with-no-sales) · Easy · Anti-join: products with no sales · Salesforce, Amazon · (from tracker) · Solution: [Solution tab](https://platform.stratascratch.com/coding/2109-products-with-no-sales/official-solution)
- [ ] **LeetCode 509** · [Fibonacci Number](https://leetcode.com/problems/fibonacci-number/) · Easy · Recursion, or a simple loop · (from tracker) · Solution: [LeetCode solutions](https://leetcode.com/problems/fibonacci-number/solutions/) (the official editorial is Premium)
- [ ] **LeetCode 1581** · [Customer Who Visited but Did Not Make Any Transactions](https://leetcode.com/problems/customer-who-visited-but-did-not-make-any-transactions/) · Easy · Anti-join, count per user · (from tracker) · Solution: [LeetCode solutions](https://leetcode.com/problems/customer-who-visited-but-did-not-make-any-transactions/solutions/) · [official editorial](https://leetcode.com/problems/customer-who-visited-but-did-not-make-any-transactions/editorial/)

**Conceptual interview questions (stats, ML, DL)**

- [ ] **Statistics:** What is a p-value? Answer: [hypothesis_testing_worked_examples.md](https://github.com/yash9614/st_aats1/blob/main/hypothesis_testing_worked_examples.md#interview-style-qa) (Q1) · StrataScratch: [Interpret P-value](https://platform.stratascratch.com/technical/2166-interpret-p-value) (Amazon): “How would you explain to an engineer how to interpret a p-value?” · [Solutions tab](https://platform.stratascratch.com/technical/2166-interpret-p-value/solutions)
- [ ] **Statistics:** Explain Type I vs Type II errors with the court analogy. Answer: [interview_qa_extended.md](https://github.com/yash9614/st_aats1/blob/main/interview_qa_extended.md#inference-and-testing) (Q23)
- [ ] **Machine learning:** ROC-AUC vs PR-AUC? Answer: [questions.md](https://github.com/yash9614/ml-core-notes/blob/main/interview/questions.md#12-metrics-and-validation) (Q4) · StrataScratch: [Precision and Recall](https://platform.stratascratch.com/technical/2327-precision-and-recall) (Intuit): “Provide formulas for precision and recall.” · [Solutions tab](https://platform.stratascratch.com/technical/2327-precision-and-recall/solutions)
- [ ] **Deep learning:** Why can 95% accuracy be useless, and how should you choose a classification threshold? Answer: [DL_INTERVIEW_QUESTIONS.md](https://github.com/yash9614/lear_deepintodl/blob/main/docs/DL_INTERVIEW_QUESTIONS.md#b9-evaluation-and-imbalanced-data) (B9 Q47, Q49)

### Day 5 · End-of-day review

- [ ] **Statistics:** Why is 'we accept the null hypothesis' wrong? Answer: [interview_qa_complete_statistics.md](https://github.com/yash9614/st_aats1/blob/main/interview_qa_complete_statistics.md#bias-design-and-communication-3138) (Q37)
- [ ] **Machine learning:** When is accuracy useless, and precision vs recall? Answer: [questions.md](https://github.com/yash9614/ml-core-notes/blob/main/interview/questions.md#12-metrics-and-validation) (Q2–Q3)
- [ ] **Deep learning:** Which evaluation metrics matter for imbalanced data? Answer: [DL_INTERVIEW_QUESTIONS.md](https://github.com/yash9614/lear_deepintodl/blob/main/docs/DL_INTERVIEW_QUESTIONS.md#b9-evaluation-and-imbalanced-data)
- [ ] **Agentic AI:** How do RAGAS faithfulness and answer relevancy differ, and when separate retrieval from generation evaluation? Answer: [DEBUGGING-SCENARIOS.md](https://github.com/yash9614/agentic-ai-learning-path/blob/main/08-projects-and-interview/DEBUGGING-SCENARIOS.md#interview-questions-q43q54) (Q50)
- [ ] **Generative AI:** Which metrics for retrieval vs generation, and offline vs online evaluation? Answer: [INTERVIEW-MUST-ANSWERS.md](https://github.com/yash9614/generative-ai-learning-path/blob/main/INTERVIEW-MUST-ANSWERS.md#e-evaluation) (Q22, Q24)

---

## Day 6: Frequency counting and arrays, mixed Medium SQL, and experiments, ensembles and agents

### Day 6 · Python

**Focus:** Stages 8–9: frequency counting and basic arrays. Problems are copied from the [Python tracker](python_tracker).

- [ ] **HackerRank** · [collections.Counter()](https://www.hackerrank.com/challenges/collections-counter/problem) · Easy · Frequency counting · `Counter`, iterating counts · Solution: [HackerRank editorial](https://www.hackerrank.com/challenges/collections-counter/editorial)
- [ ] **Drill** · Word frequency counter from a sentence: split the sentence and count each word with a dict (no `Counter` first), then redo it with `Counter` · Easy · Word frequency · `split()`, `lower()`, dict `.get()`, `Counter` · (from iNeuron thread) · Solution: self-check: compare against the sample in the line if there is one, otherwise test a few inputs by hand
- [ ] **Board** · Top city by revenue: list of order dicts (`Pune` 120, `Mumbai` 80, `Pune` 200, `Mumbai` 300) → `"Mumbai"` (380 > 370) · Easy · Dictionaries · dict of sums per city, `max(..., key=...)` · (from practice board) · Solution: self-check: compare against the sample in the line if there is one, otherwise test a few inputs by hand
- [ ] **Striver** · [Largest Element](https://takeuforward.org/practice/dsa/largest-element) · Basic · Arrays · running maximum, `max()` · (from practice board) · (from iNeuron thread) · Solution: solution on the takeUforward problem page
- [ ] **LeetCode 1480** · [Running Sum of 1d Array](https://leetcode.com/problems/running-sum-of-1d-array/) · Easy · Arrays · running total · Solution: [LeetCode solutions](https://leetcode.com/problems/running-sum-of-1d-array/solutions/) (the official editorial is Premium)
- [ ] **Drill** · Remove duplicates from a list while preserving order (do it manually first, then compare with a set-based version): `[1, 2, 2, 3, 4, 3, 5]` → `[1, 2, 3, 4, 5]` · Easy · Lists and sets · loop with a `seen` set, appending only new values · (from iNeuron thread) · Solution: self-check: compare against the sample in the line if there is one, otherwise test a few inputs by hand

### Day 6 · SQL

**Focus:** Mixed Medium: running totals, conditional aggregation, top-N with ties. Problems are copied from the [SQL tracker](question_tracker.md).

- [ ] **#1204** · [Last Person to Fit in the Bus](https://leetcode.com/problems/last-person-to-fit-in-the-bus/) · Medium · Running total · (from practice board) · Solution: [LeetCode solutions](https://leetcode.com/problems/last-person-to-fit-in-the-bus/solutions/)
- [ ] **#1193** · [Monthly Transactions I](https://leetcode.com/problems/monthly-transactions-i/) · Medium · Conditional aggregation by month · Solution: [LeetCode solutions](https://leetcode.com/problems/monthly-transactions-i/solutions/)
- [ ] **10354** · [Most Profitable Companies](https://platform.stratascratch.com/coding/10354-most-profitable-companies) · Medium · Top 3 by profit with ties · (from practice board) · Solution: Solution and Discussion tabs on the StrataScratch question page
- [ ] **10353** · [Workers With The Highest Salaries](https://platform.stratascratch.com/coding/10353-workers-with-the-highest-salaries) · Medium · Join, max with ties · (from practice board) · Solution: Solution and Discussion tabs on the StrataScratch question page

*Optional pandas:* solve the same problem in pandas, from the [pandas tracker](pandas_tracker):

- [ ] (optional pandas) **LeetCode #1204** · [Last Person to Fit in the Bus](https://leetcode.com/problems/last-person-to-fit-in-the-bus/) · Medium · Running total · `sort_values`, `cumsum()`, filter by the limit, take the last row · (also in SQL tracker) · (from practice board)
- [ ] (optional pandas) **StrataScratch 10354** · [Most Profitable Companies](https://platform.stratascratch.com/coding/10354-most-profitable-companies) · Medium · Top 3 with ties · `rank(method='dense', ascending=False)`, keep rank <= 3, sort · (also in SQL tracker) · (from practice board)

### Day 6 · Concepts of the day

- [ ] **Statistics: A/B testing and experiments (Roadmap Phase 7)**
  - Specific concepts:
    - **Control (A) vs treatment (B)**, with units randomly assigned and a pre-specified metric: [What is A/B Testing?](https://github.com/yash9614/st_aats1/blob/main/ab_testing.md#what-is-ab-testing)
    - **Two-sample z statistic for continuous metrics** $Z=\frac{\bar x_B-\bar x_A}{\sqrt{\frac{s_A^2}{n_A}+\frac{s_B^2}{n_B}}}$: [Continuous metrics](https://github.com/yash9614/st_aats1/blob/main/ab_testing.md#continuous-metrics-time-on-page-revenue-latency)
    - **Two-proportion z-test** with pooled proportion $p_{pool}=\frac{x_A+x_B}{n_A+n_B}$: [Proportions](https://github.com/yash9614/st_aats1/blob/main/ab_testing.md#proportions-conversion-rate-click-through-rate)
    - **Sample size** $n \approx \frac{(z_{\alpha/2}+z_\beta)^2 \cdot 2\bar p(1-\bar p)}{\delta^2}$, from the minimum detectable effect $\delta$, $\alpha$ and power: [Sample size / power calculation](https://github.com/yash9614/st_aats1/blob/main/ab_testing.md#sample-size--power-calculation)
    - **Trustworthy design**: random assignment and the must-have conditions: [Designing a trustworthy experiment](https://github.com/yash9614/st_aats1/blob/main/ab_testing.md#designing-a-trustworthy-experiment)
    - **Pitfalls**: peeking, changing the metric after seeing results, interference, underpowered tests, and significance without effect size: [Common pitfalls](https://github.com/yash9614/st_aats1/blob/main/ab_testing.md#common-pitfalls)
  - You should be able to explain:
    - How to size an A/B test from power, significance level and minimum detectable effect.
    - Pitfalls such as peeking, multiple testing and network effects.
  - Run: [code/06_power_sample_size_bandit.py](https://github.com/yash9614/st_aats1/blob/main/code/06_power_sample_size_bandit.py)
- [ ] **Machine learning: Trees and ensembles: bagging vs boosting (Roadmap Stage 6)**
  - Specific concepts:
    - **Bagging** fits the same model on bootstrap samples and averages them, which lowers variance while bias stays about the same: [Bagging and Random Forests](https://github.com/yash9614/ml-core-notes/blob/main/notes/09-ensembles.md#bagging-and-random-forests)
    - **Random forest**: bagged trees plus a random subset of features at each split, which decorrelates the trees: [Bagging and Random Forests](https://github.com/yash9614/ml-core-notes/blob/main/notes/09-ensembles.md#bagging-and-random-forests)
    - **Out-of-bag evaluation**: score each row with the trees that did not see it: [Bagging and Random Forests](https://github.com/yash9614/ml-core-notes/blob/main/notes/09-ensembles.md#bagging-and-random-forests)
    - **Boosting** builds models sequentially, each focusing on the previous mistakes: [Boosting, intuition](https://github.com/yash9614/ml-core-notes/blob/main/notes/09-ensembles.md#boosting--intuition)
    - **AdaBoost** reweights misclassified samples, with learner weight $\alpha=0.5\times\log((1-err)/err)$; it is sensitive to label noise: [AdaBoost](https://github.com/yash9614/ml-core-notes/blob/main/notes/09-ensembles.md#adaboost)
    - **Gradient boosting** fits the next tree to the negative gradient of the loss, scaled by a learning rate; XGBoost, LightGBM and CatBoost add regularisation and speed: [Gradient Boosting](https://github.com/yash9614/ml-core-notes/blob/main/notes/09-ensembles.md#gradient-boosting)
    - **Bagging vs boosting side by side**: [Bagging vs boosting, as the course draws it](https://github.com/yash9614/ml-core-notes/blob/main/notes/09-ensembles.md#bagging-vs-boosting-as-the-course-draws-it)
  - You should be able to explain:
    - How random forests reduce variance, and how boosting reduces bias.
    - When a gradient-boosted model beats a random forest, and what to tune.
  - Run: [code/11_boosting.py](https://github.com/yash9614/ml-core-notes/blob/main/code/11_boosting.py)
- [ ] **Deep learning: Attention and Transformers (Roadmap Phase 7)**
  - Specific concepts:
    - **Attention weights** $\alpha_{t,i}=\operatorname{softmax}_i(\operatorname{score}(s_t,h_i))$ and context $c_t=\sum_i\alpha_{t,i}h_i$, which remove the fixed-vector bottleneck: [§10: Seq2Seq and attention](https://github.com/yash9614/lear_deepintodl/blob/main/docs/DL_CONCEPTS_CHEATSHEET.md#10-seq2seq-and-attention)
    - **Scaled dot-product attention** $\operatorname{Attention}(Q,K,V)=\operatorname{softmax}\!\left(\frac{QK^\top}{\sqrt{d_k}}\right)V$; dividing by $\sqrt{d_k}$ stops the softmax saturating: [§11: Transformers and fine-tuning](https://github.com/yash9614/lear_deepintodl/blob/main/docs/DL_CONCEPTS_CHEATSHEET.md#11-transformers-and-fine-tuning)
    - **Multi-head attention** and **positional encodings**, since attention ignores order: [§11: Transformers and fine-tuning](https://github.com/yash9614/lear_deepintodl/blob/main/docs/DL_CONCEPTS_CHEATSHEET.md#11-transformers-and-fine-tuning)
    - **Transformer block**: multi-head attention, add and norm, feed-forward, add and norm: [§11: Transformers and fine-tuning](https://github.com/yash9614/lear_deepintodl/blob/main/docs/DL_CONCEPTS_CHEATSHEET.md#11-transformers-and-fine-tuning)
    - **Encoder-only (BERT), decoder-only (GPT) and encoder-decoder (T5)**: [§11: Transformers and fine-tuning](https://github.com/yash9614/lear_deepintodl/blob/main/docs/DL_CONCEPTS_CHEATSHEET.md#11-transformers-and-fine-tuning)
    - **Fine-tuning**: small learning rate (about $10^{-5}$) with AdamW, and the attention mask so padding is ignored; attention cost grows as $O(n^2)$: [§11: Transformers and fine-tuning](https://github.com/yash9614/lear_deepintodl/blob/main/docs/DL_CONCEPTS_CHEATSHEET.md#11-transformers-and-fine-tuning)
  - You should be able to explain:
    - How scaled dot-product attention and multi-head attention work, and why we divide by √d_k.
    - The difference between encoder-only (BERT) and decoder-only (GPT) models.
  - Run: [concepts_code/08_transformer_from_scratch.py](https://github.com/yash9614/lear_deepintodl/blob/main/concepts_code/08_transformer_from_scratch.py)
- [ ] **Agentic AI: Human-in-the-loop: interrupts and durable checkpoints (Roadmap Phase 5)**
  - Read: [05-human-in-the-loop/README.md: Core Concepts](https://github.com/yash9614/agentic-ai-learning-path/blob/main/05-human-in-the-loop/README.md#core-concepts) · [Patterns Covered in the Course](https://github.com/yash9614/agentic-ai-learning-path/blob/main/05-human-in-the-loop/README.md#patterns-covered-in-the-course)
  - You should be able to explain:
    - How `interrupt()` pauses a graph for human approval and how it resumes.
    - Why durable checkpoints matter when a paused agent must survive a restart.
  - Run: [05-human-in-the-loop/examples/14_hitl_sqlite.py](https://github.com/yash9614/agentic-ai-learning-path/blob/main/05-human-in-the-loop/examples/14_hitl_sqlite.py)
- [ ] **Generative AI: Agents and LangGraph: tools, state and memory (Stage 4)**
  - Read: [04-Agents-and-LangGraph/README.md: Key Ideas](https://github.com/yash9614/generative-ai-learning-path/blob/main/04-Agents-and-LangGraph/README.md#key-ideas) · [What you should be able to do](https://github.com/yash9614/generative-ai-learning-path/blob/main/04-Agents-and-LangGraph/README.md#what-you-should-be-able-to-do)
  - You should be able to explain:
    - How a tool-calling agent differs from a fixed chain.
    - How LangGraph state, checkpoints and interrupts support memory and human approval.
  - Run: [examples/codebasics-companions/langgraph/05_tool_agent.py](https://github.com/yash9614/generative-ai-learning-path/blob/main/examples/codebasics-companions/langgraph/05_tool_agent.py)

### Day 6 · 🎯 Interview questions

Classic interview problems for today's topics (frequency counting and arrays, mixed Medium SQL), kept separate from the practice above. Days 6–7 may include standard Mediums, marked **stretch**.

**Coding interview problems**

- [ ] **Striver** · [Highest Occurring Element in an Array](https://takeuforward.org/practice/dsa/highest-occurring-element-in-an-array) · Core · Frequency counting · frequency dict or `Counter`, tie-breaking · (from tracker) · Solution: solution on the takeUforward problem page
- [ ] **Striver** · [Second Largest Element](https://takeuforward.org/practice/dsa/second-largest-element) · Basic · Arrays · tracking largest and second largest · (from tracker) · Solution: solution on the takeUforward problem page
- [ ] **StrataScratch 9896** · [Customers Without Orders](https://platform.stratascratch.com/coding/9896-customers-without-orders) · Medium · Anti-join · Apple, Amazon · (from tracker) · **stretch** · Solution: [Solution tab](https://platform.stratascratch.com/coding/9896-customers-without-orders/official-solution)
- [ ] **StrataScratch 2140** · [Third Highest Total Transaction](https://platform.stratascratch.com/coding/2140-third-highest-total-transaction) · Medium · DENSE_RANK, third-highest total · American Express · (from tracker) · **stretch** · Solution: [Solution tab](https://platform.stratascratch.com/coding/2140-third-highest-total-transaction/official-solution)
- [ ] **LeetCode 217** · [Contains Duplicate](https://leetcode.com/problems/contains-duplicate/) ([NeetCode](https://neetcode.io/problems/duplicate-integer/question)) · Easy · Arrays, sets: `set()`, comparing lengths · (from tracker) · Solution: [LeetCode solutions](https://leetcode.com/problems/contains-duplicate/solutions/) (the official editorial is Premium)
- [ ] **LeetCode 180** · [Consecutive Numbers](https://leetcode.com/problems/consecutive-numbers/) · Medium · Consecutive rows, self-join or LAG/LEAD · (from tracker) · **stretch** · Solution: [LeetCode solutions](https://leetcode.com/problems/consecutive-numbers/solutions/) · [official editorial](https://leetcode.com/problems/consecutive-numbers/editorial/)

**Conceptual interview questions (stats, ML, DL)**

- [ ] **Statistics:** How do you design and analyze a standard A/B test? Answer: [stratascratch_stats_ab_causal.md](https://github.com/yash9614/st_aats1/blob/main/stratascratch_stats_ab_causal.md#ab-testing-and-experimentation) (Q1) · StrataScratch: [A/B Testing](https://platform.stratascratch.com/technical/2417-ab-testing) (Meta): “How do you do AB testing?” · [Solutions tab](https://platform.stratascratch.com/technical/2417-ab-testing/solutions)
- [ ] **Statistics:** What is statistical power? Answer: [hypothesis_testing_worked_examples.md](https://github.com/yash9614/st_aats1/blob/main/hypothesis_testing_worked_examples.md#interview-style-qa) (Q4) · StrataScratch: [P-Value, Power, and Sample Size in A/B Testing](https://platform.stratascratch.com/technical/2546-p-value-power-and-sample-size-in-ab-testing) (eBay): “Explain the relationship between p-value, statistical power, and sample size in A/B testing.” · [Solutions tab](https://platform.stratascratch.com/technical/2546-p-value-power-and-sample-size-in-ab-testing/solutions)
- [ ] **Machine learning:** What is out-of-bag evaluation, and how do Random Forest and Gradient Boosting differ? Answer: [questions.md](https://github.com/yash9614/ml-core-notes/blob/main/interview/questions.md#09-ensembles) (Q2, Q7)
- [ ] **Deep learning:** How does multi-head attention work, and why does it help? How do positional encodings work? Answer: [DL_INTERVIEW_QUESTIONS.md](https://github.com/yash9614/lear_deepintodl/blob/main/docs/DL_INTERVIEW_QUESTIONS.md#a7-transformers-and-attention-ch13) (A7 Q2, Q6)

### Day 6 · End-of-day review

- [ ] **Statistics:** In an A/B test, time on page differs significantly but conversion doesn't. What do you tell the business? Answer: [interview_qa_complete_statistics.md](https://github.com/yash9614/st_aats1/blob/main/interview_qa_complete_statistics.md#bias-design-and-communication-3138) (Q35)
- [ ] **Machine learning:** Bagging vs boosting in one line? Answer: [questions.md](https://github.com/yash9614/ml-core-notes/blob/main/interview/questions.md#09-ensembles) (Q6)
- [ ] **Deep learning:** Self-attention with Q, K, V, and why divide attention scores by √d_k? Answer: [DL_INTERVIEW_QUESTIONS.md](https://github.com/yash9614/lear_deepintodl/blob/main/docs/DL_INTERVIEW_QUESTIONS.md#a7-transformers-and-attention-ch13) (A7 Q1)
- [ ] **Agentic AI:** What does `interrupt()` return, and why does the graph need a checkpointer? Answer: [DEBUGGING-SCENARIOS.md](https://github.com/yash9614/agentic-ai-learning-path/blob/main/08-projects-and-interview/DEBUGGING-SCENARIOS.md#approvals-and-hitl-code-reading) (Q240)
- [ ] **Generative AI:** What are LangGraph's state, nodes, edges and conditional edges, and what does a checkpointer do? Answer: [IMPORTANT-QUESTIONS.md](https://github.com/yash9614/generative-ai-learning-path/blob/main/IMPORTANT-QUESTIONS.md#4-agents--langgraph) (Q5, Q8)

---

## Day 7: Review, timed SQL and mock interviews

A lighter learning day and a heavier practice day. Mix problems from the week with a few new easy ones, then practise explaining concepts out loud.

### Day 7 · Python mixed set

**Review from this week** (repeats are intended on review day):

- [ ] **LeetCode 412** · [Fizz Buzz](https://leetcode.com/problems/fizz-buzz/) · Easy · Loops with conditions · loop, `%`, `str()` conversion, building a list · (from iNeuron thread) · Solution: [LeetCode solutions](https://leetcode.com/problems/fizz-buzz/solutions/) (the official editorial is Premium)
- [ ] **LeetCode 9** · [Palindrome Number](https://leetcode.com/problems/palindrome-number/) · Easy · Palindrome number · reversing digits or comparing `str(n)` with its reverse · (from practice board) · (from iNeuron thread) · Solution: [LeetCode solutions](https://leetcode.com/problems/palindrome-number/solutions/) (the official editorial is Premium)
- [ ] **Striver** · [Largest Element](https://takeuforward.org/practice/dsa/largest-element) · Basic · Arrays · running maximum, `max()` · (from practice board) · (from iNeuron thread) · Solution: solution on the takeUforward problem page

**New, from Stage 10 (easy, simple DSA)** of the [Python tracker](python_tracker):

- [ ] **NeetCode 1** · [Two Sum](https://leetcode.com/problems/two-sum/) ([NeetCode](https://neetcode.io/problems/two-integer-sum/question)) · Easy · Arrays, hashing · dict of seen values to indices · (from practice board) · (from iNeuron thread) · Solution: [LeetCode solutions](https://leetcode.com/problems/two-sum/solutions/) · [official editorial](https://leetcode.com/problems/two-sum/editorial/)
- [ ] **NeetCode 242** · [Valid Anagram](https://leetcode.com/problems/valid-anagram/) ([NeetCode](https://neetcode.io/problems/is-anagram/question)) · Easy · Strings, hashing · `Counter` or `sorted()` on both strings · (from iNeuron thread) · Solution: [LeetCode solutions](https://leetcode.com/problems/valid-anagram/solutions/) (the official editorial is Premium)
- [ ] **NeetCode 283** · [Move Zeroes](https://leetcode.com/problems/move-zeroes/) ([NeetCode](https://neetcode.io/problems/move-zeroes/question)) · Easy · Arrays · building the non-zero part, then filling zeroes · (from iNeuron thread) · Solution: [LeetCode solutions](https://leetcode.com/problems/move-zeroes/solutions/) · [official editorial](https://leetcode.com/problems/move-zeroes/editorial/)

Coding practice from the interview guides: [Wipro Q17 second-largest element](https://github.com/yash9614/agentic-ai-learning-path/blob/main/08-projects-and-interview/WIPRO-AI-ML-INTERVIEW.md#q17-find-the-second-largest-element-in-a-list), [Q18 flatten a nested list](https://github.com/yash9614/agentic-ai-learning-path/blob/main/08-projects-and-interview/WIPRO-AI-ML-INTERVIEW.md#q18-flatten-a-nested-list) and [Q19 maximum element](https://github.com/yash9614/agentic-ai-learning-path/blob/main/08-projects-and-interview/WIPRO-AI-ML-INTERVIEW.md#q19-find-the-maximum-element-in-an-array).

### Day 7 · SQL timed block (45 minutes)

Set a 45-minute timer and solve these four without looking at solutions. They revisit joins, aggregation, ranking and running totals. Afterwards, check each solution and note which pattern slowed you down.

- [ ] **#175** · [Combine Two Tables](https://leetcode.com/problems/combine-two-tables/) · Easy · LEFT JOIN, keep unmatched rows · (from practice board) · Solution: [LeetCode solutions](https://leetcode.com/problems/combine-two-tables/solutions/) · [official editorial](https://leetcode.com/problems/combine-two-tables/editorial/)
- [ ] **#182** · [Duplicate Emails](https://leetcode.com/problems/duplicate-emails/) · Easy · GROUP BY with HAVING · Solution: [LeetCode solutions](https://leetcode.com/problems/duplicate-emails/solutions/)
- [ ] **9897** · [Highest Salary In Department](https://platform.stratascratch.com/coding/9897-highest-salary-in-department) · Medium · Top per group · (from practice board) · Solution: Solution and Discussion tabs on the StrataScratch question page
- [ ] **#1204** · [Last Person to Fit in the Bus](https://leetcode.com/problems/last-person-to-fit-in-the-bus/) · Medium · Running total · (from practice board) · Solution: [LeetCode solutions](https://leetcode.com/problems/last-person-to-fit-in-the-bus/solutions/)

### Day 7 · Concepts of the day: review

- [ ] **Statistics:** revise the week's topics with the [must-know concepts](https://github.com/yash9614/st_aats1/blob/main/MUST_KNOW_CONCEPTS.md) and the roadmap's [interview prep phase](https://github.com/yash9614/st_aats1/blob/main/ROADMAP.md#phase-13--interview-prep).
  - Specific concepts to re-explain from memory:
    - Mean vs median, variance with $n-1$, the IQR and z-score outlier rules: [descriptive statistics](https://github.com/yash9614/st_aats1/blob/main/descriptive_statistics_outliers.md#measures-of-central-tendency)
    - Conditional probability, Bayes' theorem and base rates: [probability theory](https://github.com/yash9614/st_aats1/blob/main/probability_theory.md#bayes-theorem)
    - PMF, PDF, CDF and the z-score: [distributions](https://github.com/yash9614/st_aats1/blob/main/distributions.md#random-variables-pmf-pdf-and-cdf)
    - Standard error $s/\sqrt n$, the CLT, the bootstrap and confidence intervals: [sampling and intervals](https://github.com/yash9614/st_aats1/blob/main/sampling_bootstrap_clt.md#sampling-distribution-and-the-clt)
    - p-values, Type I and Type II errors, z-test vs t-test: [hypothesis testing](https://github.com/yash9614/st_aats1/blob/main/hypothesis_testing_worked_examples.md#type-i-and-type-ii-errors)
    - A/B test sample size and peeking: [A/B testing](https://github.com/yash9614/st_aats1/blob/main/ab_testing.md#sample-size--power-calculation)
- [ ] **Machine learning:** revise with the [must-know concepts](https://github.com/yash9614/ml-core-notes/blob/main/docs/MUST_KNOW_CONCEPTS.md) and answer questions from [interview questions by module](https://github.com/yash9614/ml-core-notes/blob/main/interview/questions.md).
  - Specific concepts to re-explain from memory:
    - Supervised vs unsupervised, parametric vs non-parametric: [ML landscape](https://github.com/yash9614/ml-core-notes/blob/main/notes/01-ml-landscape.md#the-three-settings)
    - Data leakage, overfitting vs underfitting, bias-variance: [data leakage](https://github.com/yash9614/ml-core-notes/blob/main/docs/book_notes/practical_statistics_for_data_scientists/02-sampling-leakage-and-experiments.md#data-leakage)
    - Normal equation, $R^2$, Ridge vs Lasso: [regularisation](https://github.com/yash9614/ml-core-notes/blob/main/notes/03-regularization.md#why-regularize)
    - Sigmoid, log loss, odds ratios and the decision threshold: [logistic regression](https://github.com/yash9614/ml-core-notes/blob/main/notes/04-logistic-regression.md#loss)
    - Precision, recall, F1, ROC-AUC vs PR-AUC, stratified K-fold: [metrics and validation](https://github.com/yash9614/ml-core-notes/blob/main/notes/12-metrics-and-validation.md#classification-metrics--intuition)
    - Bagging, random forests, out-of-bag evaluation and boosting: [ensembles](https://github.com/yash9614/ml-core-notes/blob/main/notes/09-ensembles.md#bagging-and-random-forests)
- [ ] **Deep learning:** revise with the [must-know concepts](https://github.com/yash9614/lear_deepintodl/blob/main/docs/MUST_KNOW_CONCEPTS.md) and the [interview questions](https://github.com/yash9614/lear_deepintodl/blob/main/docs/DL_INTERVIEW_QUESTIONS.md).
  - Specific concepts to re-explain from memory:
    - Neuron equation, ReLU, sigmoid, tanh and softmax: [activations](https://github.com/yash9614/lear_deepintodl/blob/main/docs/DL_CONCEPTS_CHEATSHEET.md#2-activation-functions)
    - Cross-entropy vs MSE, backpropagation and the chain rule: [backpropagation](https://github.com/yash9614/lear_deepintodl/blob/main/docs/DL_CONCEPTS_CHEATSHEET.md#4-forward-pass-backpropagation-gradient-descent)
    - SGD, momentum, Adam, Xavier vs Kaiming init, LR schedules: [optimizers](https://github.com/yash9614/lear_deepintodl/blob/main/docs/DL_CONCEPTS_CHEATSHEET.md#5-optimizers)
    - Dropout, weight decay, early stopping, BatchNorm vs LayerNorm: [regularization](https://github.com/yash9614/lear_deepintodl/blob/main/docs/DL_CONCEPTS_CHEATSHEET.md#6-regularization-and-normalization)
    - Metrics for imbalanced data and threshold tuning: [evaluation](https://github.com/yash9614/lear_deepintodl/blob/main/docs/DL_CONCEPTS_CHEATSHEET.md#21-evaluation-metrics-and-class-imbalance)
    - Scaled dot-product attention, multi-head attention, positional encodings, BERT vs GPT: [Transformers](https://github.com/yash9614/lear_deepintodl/blob/main/docs/DL_CONCEPTS_CHEATSHEET.md#11-transformers-and-fine-tuning)
- [ ] **Agentic AI:** work through the [JPMorgan Applied AI/ML interview guide](https://github.com/yash9614/agentic-ai-learning-path/blob/main/08-projects-and-interview/JPMORGAN-APPLIED-AI-ML-INTERVIEW.md), starting with [Round 1](https://github.com/yash9614/agentic-ai-learning-path/blob/main/08-projects-and-interview/JPMORGAN-APPLIED-AI-ML-INTERVIEW.md#round-1--technical-ml--deep-learning).
- [ ] **Generative AI:** run a mock interview with [Track A: Foundations & Prompting](https://github.com/yash9614/generative-ai-learning-path/blob/main/MOCK-INTERVIEWS-AND-RUBRICS.md#track-a--foundations--prompting-30-min) and score it with the [rubric](https://github.com/yash9614/generative-ai-learning-path/blob/main/MOCK-INTERVIEWS-AND-RUBRICS.md#scoring-rubric-per-question).

### Day 7 · Mock interviews

- [ ] [Generative AI mock interviews and rubrics](https://github.com/yash9614/generative-ai-learning-path/blob/main/MOCK-INTERVIEWS-AND-RUBRICS.md): [Track B: RAG & Agents Systems Design](https://github.com/yash9614/generative-ai-learning-path/blob/main/MOCK-INTERVIEWS-AND-RUBRICS.md#track-b--rag--agents-systems-design-45-min) and [Track D: LangGraph, MCP & Behavioral](https://github.com/yash9614/generative-ai-learning-path/blob/main/MOCK-INTERVIEWS-AND-RUBRICS.md#track-d--langgraph-mcp--behavioral-45-min).
- [ ] [JPMorgan Applied AI/ML interview guide](https://github.com/yash9614/agentic-ai-learning-path/blob/main/08-projects-and-interview/JPMORGAN-APPLIED-AI-ML-INTERVIEW.md): [Round 2 system design](https://github.com/yash9614/agentic-ai-learning-path/blob/main/08-projects-and-interview/JPMORGAN-APPLIED-AI-ML-INTERVIEW.md#round-2--applied-ai--system-design) and [Round 3 behavioral](https://github.com/yash9614/agentic-ai-learning-path/blob/main/08-projects-and-interview/JPMORGAN-APPLIED-AI-ML-INTERVIEW.md#round-3--hiring-manager--behavioral).
- [ ] [Wipro AI/ML interview guide](https://github.com/yash9614/agentic-ai-learning-path/blob/main/08-projects-and-interview/WIPRO-AI-ML-INTERVIEW.md): [Round 1](https://github.com/yash9614/agentic-ai-learning-path/blob/main/08-projects-and-interview/WIPRO-AI-ML-INTERVIEW.md#round-1--technical-python--aiml), [Round 2 GenAI, RAG & coding](https://github.com/yash9614/agentic-ai-learning-path/blob/main/08-projects-and-interview/WIPRO-AI-ML-INTERVIEW.md#round-2--genai-rag--coding) and [Round 3 client discussion](https://github.com/yash9614/agentic-ai-learning-path/blob/main/08-projects-and-interview/WIPRO-AI-ML-INTERVIEW.md#round-3--client--managerial-discussion).

### Day 7 · 🎯 Interview questions

Review day: re-solve these interview problems from earlier in the week without looking, and add a few unused tracker problems. Repeats are intended on review day only. Standard Mediums are marked **stretch**.

**Coding interview problems**

- [ ] **Striver** · [Second Largest Element](https://takeuforward.org/practice/dsa/second-largest-element) · Basic · Arrays · tracking largest and second largest · (from tracker) · (review of Day 6) · Solution: solution on the takeUforward problem page
- [ ] **Striver** · [Reverse a number](https://takeuforward.org/practice/dsa/reverse-a-number) · Core · Reverse number · building a number with `* 10` and `% 10` · (from tracker) · (review of Day 3) · Solution: solution on the takeUforward problem page
- [ ] **StrataScratch 10308** · [Salaries Differences](https://platform.stratascratch.com/coding/10308-salaries-differences) · Easy · Join, conditional max · LinkedIn, Dropbox · (from tracker) · (review of Day 1) · Solution: [Solution tab](https://platform.stratascratch.com/coding/10308-salaries-differences/official-solution)
- [ ] **StrataScratch 9892** · [Second Highest Salary](https://platform.stratascratch.com/coding/9892-second-highest-salary) · Medium · Ranking · Amazon, Dropbox · (from tracker) · (review of Day 3) · **stretch** · Solution: [Solution tab](https://platform.stratascratch.com/coding/9892-second-highest-salary/official-solution)
- [ ] **LeetCode 136** · [Single Number](https://leetcode.com/problems/single-number/) ([NeetCode](https://neetcode.io/problems/single-number/question)) · Easy · Arrays, hashing: `Counter`, or XOR · (from tracker) · Solution: [LeetCode solutions](https://leetcode.com/problems/single-number/solutions/) (the official editorial is Premium)
- [ ] **LeetCode 121** · [Best Time to Buy and Sell Stock](https://leetcode.com/problems/best-time-to-buy-and-sell-stock/) ([NeetCode](https://neetcode.io/problems/buy-and-sell-crypto/question)) · Easy · Arrays: one pass keeping the minimum price so far · (from tracker) · Solution: [LeetCode solutions](https://leetcode.com/problems/best-time-to-buy-and-sell-stock/solutions/) (the official editorial is Premium)

**Conceptual interview questions (stats, ML, DL)**

- [ ] **Statistics:** Population parameter vs sample statistic, and why can a huge convenience sample be worse than a small random one? Answer: [interview_qa_complete_statistics.md](https://github.com/yash9614/st_aats1/blob/main/interview_qa_complete_statistics.md#data-sampling-and-missing-values-17) (Q1, Q5)
- [ ] **Statistics:** What are the three ways to report a hypothesis test result besides "significant"? Answer: [interview_qa_complete_statistics.md](https://github.com/yash9614/st_aats1/blob/main/interview_qa_complete_statistics.md#estimation-and-tests-1430) (Q38)
- [ ] **Machine learning:** What is the $R^2$ trap, and what does multicollinearity do? Answer: [questions.md](https://github.com/yash9614/ml-core-notes/blob/main/interview/questions.md#02-linear-regression) (Q7, Q5) · StrataScratch: [R^2 Value](https://platform.stratascratch.com/technical/2153-r2-value) (Southwest Airlines): “What is $R^2$ value? Why do we need it? How to calculate it? What is the difference between $R^2$ and adjusted $R^2$?” · [Solutions tab](https://platform.stratascratch.com/technical/2153-r2-value/solutions)
- [ ] **Deep learning:** Why not initialize all weights to zero, and how do you detect vanishing or exploding gradients? Answer: [DL_INTERVIEW_QUESTIONS.md](https://github.com/yash9614/lear_deepintodl/blob/main/docs/DL_INTERVIEW_QUESTIONS.md#b2-initialization-and-gradient-flow) (B2 Q7, Q9)

### Day 7 · End-of-day review

- [ ] **Statistics:** cross-validation vs bootstrap? Answer: [interview_qa_complete_statistics.md](https://github.com/yash9614/st_aats1/blob/main/interview_qa_complete_statistics.md#estimation-and-tests-1430) (Q29)
- [ ] **Machine learning:** what is the bias-variance tradeoff in one sentence? Answer: [questions.md](https://github.com/yash9614/ml-core-notes/blob/main/interview/questions.md#01-landscape) (Q5)
- [ ] **Deep learning:** explain the complete training process of a neural network. Answer: [JPMorgan guide, R1-Q1](https://github.com/yash9614/agentic-ai-learning-path/blob/main/08-projects-and-interview/JPMORGAN-APPLIED-AI-ML-INTERVIEW.md#r1-q1-explain-the-complete-training-process-of-a-neural-network)
- [ ] **Generative AI:** how do you evaluate RAG applications? Answer: [Wipro guide, Q15](https://github.com/yash9614/agentic-ai-learning-path/blob/main/08-projects-and-interview/WIPRO-AI-ML-INTERVIEW.md#q15-how-do-you-evaluate-rag-applications)
- [ ] **Agentic AI:** how would you implement evaluation and guardrails for agents? Answer: [JPMorgan guide, R2-Q5](https://github.com/yash9614/agentic-ai-learning-path/blob/main/08-projects-and-interview/JPMORGAN-APPLIED-AI-ML-INTERVIEW.md#r2-q5-how-would-you-implement-evaluation-and-guardrails-for-ai-agents)

---

## Week 2 and after

**Practice**

- **Python:** finish any Stage 1–9 problems from the [Python tracker](python_tracker) that this week skipped, then do the rest of Stage 10 (easy, simple DSA). Keep the same rule as the tracker: no Hard problems and nothing that needs heavy algorithmic logic yet.
- **SQL:** continue in the [SQL tracker](question_tracker.md) with the remaining Easy questions, then the Medium ones, topic by topic (joins, aggregation, window functions, dates, self-joins). Leave the Hard questions until the Medium ones feel comfortable.
- **Pandas:** work through Part 1 (Easy–Medium) of the [pandas tracker](pandas_tracker), starting with the problems marked *(also in SQL tracker)* so you can compare the SQL and pandas solutions.
- **Repeat misses:** any problem you could not solve without the solution goes on a redo list and comes back two or three days later.

**Concepts: next steps in each repo**

- **Statistics:** [regression and correlation (Phase 8)](https://github.com/yash9614/st_aats1/blob/main/ROADMAP.md#phase-8--regression-and-correlation), [Bayesian methods (Phase 9)](https://github.com/yash9614/st_aats1/blob/main/ROADMAP.md#phase-9--bayesian-methods), then classification, statistical ML and unsupervised learning (Phases 10–12).
- **Machine learning:** Stage 6 continues with KNN, decision trees and SVM, then Stage 7 unsupervised learning ([clustering](https://github.com/yash9614/ml-core-notes/blob/main/notes/10-clustering.md#k-means) and PCA), followed by the interview sprint.
- **Deep learning:** [Phase 4 CNNs](https://github.com/yash9614/lear_deepintodl/blob/main/ROADMAP.md#phase-4-convolutional-neural-networks) and [Phase 5 transfer learning](https://github.com/yash9614/lear_deepintodl/blob/main/ROADMAP.md#phase-5-transfer-learning), [Phase 6 sequence models](https://github.com/yash9614/lear_deepintodl/blob/main/ROADMAP.md#phase-6-sequence-models-rnn-lstm-gru), then generative models and the capstone.
- **Agentic AI:** [workflows and routing (Stage 6)](https://github.com/yash9614/agentic-ai-learning-path/blob/main/06-workflows-and-routing/README.md#core-concepts), [MCP integration (Stage 7)](https://github.com/yash9614/agentic-ai-learning-path/blob/main/07-mcp-integration/README.md#core-concepts), then the two priority projects.
- **Generative AI:** finish Stage 4 (agents and LangGraph, including [MCP and A2A](https://github.com/yash9614/generative-ai-learning-path/blob/main/04-Agents-and-LangGraph/MCP-AND-A2A.md)), then Stage 5 advanced projects and the optional Stage 6 fine-tuning ([LoRA and QLoRA](https://github.com/yash9614/generative-ai-learning-path/blob/main/06-Fine-tuning-HuggingFace/FINE-TUNING-QLORA-AND-CLASSIFICATION.md#1-why-parameter-efficient-fine-tuning)).

**Logging progress**

- Tick each finished item here and in its own tracker.
- At the end of each day, fill in that day's row of the progress table (for example `5 / 6`) and write one line in Notes: what was hard, and what to redo.
- At the end of the week, list the problems to redo and the concepts you could not explain out loud. Start Week 2 with those.
