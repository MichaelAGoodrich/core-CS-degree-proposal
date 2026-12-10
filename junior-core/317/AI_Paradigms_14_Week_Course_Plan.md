# **CS 317: Algorithmic Paradigms of AI — 14-Week Course Teaching Plan**

## **Course Overview**

Course Goal: Build strong mental models of key AI paradigms — how they work, when they apply, what their limits are, and how to reason ethically about their use in real systems.

Prerequisite: CS 270. This course builds on its introduction to machine learning rather than repeating a survey of supervised learning and neural networks.

Course Format:  
• Three lectures per week.  
• Students complete Jupyter notebooks and labs out of class on alternating weeks.  
• Ethics integrated through brief lecture discussions and five short written reflections.  
• One midterm exam in Week 7 and a comprehensive final exam.

Course Philosophy: Treat learning AI more as a laboratory science where students experiment with AI concepts and algorithms than as a development program where students implement a range of AI algorithms.

## **Learning Outcomes**

By the end of the course, students will be able to:  
1\. Explain and experiment with core AI paradigms using Jupyter notebooks and lab exercises: search, planning, probabilistic reasoning, optimization, learning, and multiagent systems.  
2\. Compare and evaluate the strengths and limitations of different paradigms when solving a common problem.  
3\. Interpret visualizations and experimental results to refine hypotheses about algorithmic behavior.  
4\. Identify paradigms in an AI system and explain how their representations, constraints, and components affect its behavior.  
5\. Model a simple multiagent interaction as a general-sum game, identify best responses and Nash equilibria, and compare task-allocation mechanisms.  
6\. Analyze ethical and sociotechnical issues (including bias, fairness, and explainability) by engaging with technical examples and popular sources.

## **14-Week Instructional Schedule**

Each instructional week includes three lectures focused on conceptual understanding and discussion. Jupyter notebooks and labs are completed outside class, alternating across the twelve instructional weeks. Ethics discussions are woven throughout the semester; the instructor selects five for written reflection.

| Week | Focus / Mode | Key Technical Topics | Connections to Practice | Out-of-Class Work | Ethics / Reflection Focus |
| :---- | :---- | :---- | :---- | :---- | :---- |
| 1 | Lectures + Notebook 1 | AI agents and paradigms: reflex, model-based, deliberative, goal-directed systems. | An agent's behavior depends on its observations and memory; an LLM's context window limits what it can use at a given moment. | Notebook 1: Gridworld simulation of agent types; hypothesis–experiment–reflection cycle. | Autonomy and accountability; the "problem holder" concept. |
| 2 | Lectures + Lab 1 | Principles of AI search: state spaces, BFS, DFS, A*, heuristics, completeness, optimality, and resource tradeoffs. | Heuristics guide search (e.g., LLM-based agents ranking candidate solutions) and can trade computation for solution quality; their guarantees depend on their assumptions. | Lab 1: Compare pathfinding methods and experiment with heuristic admissibility. | Efficiency versus safety in path planning. |
| 3 | Lectures + Notebook 2 | Local and stochastic search: hill climbing, random restart, and beam search. Planning in changing environments: **placeholder — select a suitable planning algorithm**, potentially for a time-varying world. | Local search can get stuck; restarts and maintaining alternatives explore other possibilities. A changing world can make an earlier plan obsolete. | Notebook 2: Compare local search, random restarts, and beam search; add a changing-world planning exercise once an algorithm is selected. | Goal drift, changing conditions, and automation errors. |
| 4 | Lectures + Lab 2 | Knowledge representation, ontologies, logical reasoning, and constraint satisfaction problems (CSPs). | Representations determine which facts and risks are visible; explicit constraints can rule out unsafe actions but depend on the rules being complete and correct. | Lab 2: Build and visualize a CSP solver; explore constraint density and contradictions. | Representational bias and the limits of encoded safety rules. |
| 5 | Lectures + Notebook 3 | Probabilistic reasoning and uncertainty: Bayes rule, Naïve Bayes, and entropy. | An AI system can communicate confidence that is not well calibrated to available evidence. | Notebook 3: Update probability visualizations and predict posterior outcomes. | Overconfidence and uncertainty communication. |
| 6 | Lectures + Lab 3 | Decision theory and reinforcement learning: MDPs, utility, and Q-learning concepts. | Reward misspecification can encourage unintended behavior; responses that please a user can be examined as a possible example without assuming a specific training mechanism. | Lab 3: Explore a Gridworld MDP by varying rewards and discount factors. | Reward hacking and unintended outcomes. |
| 7 | Midterm Exam Week | Review of Weeks 1–6; integration of search, symbolic, probabilistic, and decision paradigms. | Compare how representations, uncertainty, and objectives shape system behavior. | Midterm exam in class. No notebook or lab this week. | Trust, accountability, and system reliability. |
| 8 | Lectures + Notebook 4 | Optimization as search: gradient descent, stochastic gradient descent, loss functions, step size, and regularization. | During training, initialization, step size, local optima, saddle points, and noisy gradients can change the learned model and its later behavior; this search occurs during learning rather than when the trained model is used to solve a problem. | Notebook 4: Experiment with loss surfaces, initialization, learning rates, and stochastic gradients. | Metric choice and fairness in optimization. |
| 9 | Lectures + Lab 4 | Multiagent systems: coordination, general-sum games, payoff matrices, best responses, and Nash equilibria. | Agents with different modeled objectives can settle on individually stable outcomes that are not best for the group. Even agents assigned a shared goal can work at cross-purposes if their interpretations or actions drift. | Lab 4: Model a task or resource-sharing interaction; identify best responses and equilibria and compare outcomes. | Fairness and tradeoffs between individual and collective outcomes. |
| 10 | Lectures + Notebook 5 | Multiagent task allocation and simple mechanism design: assignments, bids, shared budgets, and incentives. | Agentic development can delegate implementation to agents using specifications of goals, constraints, and acceptance criteria. Allocation rules and incentives shape agent behavior; permissions, verification, escalation, and human oversight can limit failures. | Notebook 5: Compare simple allocation mechanisms under different agent objectives and information. | Accountability, incentives, and human oversight in agent teams. |
| 11 | Lectures + Lab 5 | Representation learning: embeddings, autoencoders, and latent structure. | Embeddings capture some relationships while omitting others and can preserve biases; visualizing embeddings provides evidence to investigate, not proof on its own. | Lab 5: Train or examine embeddings, visualize projections, and investigate possible biases. | Representation harm and fairness in vector spaces. |
| 12 | Lectures + Notebook 6 | Transformers, attention, and retrieval-augmented generation (RAG). | Next-token generation responds to available context; a system with memory, tools, or planning can go beyond a simple reflex-agent analogy. Retrieval can supply evidence but does not guarantee correctness. | Notebook 6: Explore attention visualizations and compare answers with and without retrieval against reference evidence. | Attribution, misinformation, and responsible use of LLMs. |
| 13 | Lectures + Lab 6 | Hybrid systems and safety: symbolic, probabilistic, and neural components; representations, constraints, and verification. | A generative component can be paired with explicit constraints and checks, but each safeguard can fail or miss risks. | Lab 6: Build a small hybrid pipeline with a constraint or verification step; analyze performance, cost, reliability, and failure cases. | Governance, responsibility, and limitations of safeguards. |
| 14 | Final Exam Week | Integration of all paradigms and ethical reasoning. | Synthesize how paradigms shape practical system choices and limitations. | Final exam (comprehensive). | End-of-course review discussion. |

## **Assessment Plan**

• 6 Guided Notebooks – 25%  
• 6 Labs – 30%  
• 5 Ethics Reflections – 10%  
• Midterm Exam (Week 7\) – 15%  
• Final Exam – 20%

## **Course Material**

• Replace textbook with reading modules written by faculty in conjunction with ChatGPT  
• Some of the reading will be inside Jupyter notebooks  
• Jupyter notebooks would be written by faculty in conjunction with ChatGPT

