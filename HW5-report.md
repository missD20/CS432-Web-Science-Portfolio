## Q1. Color Nodes Based on Final Split

### Process

To visualize the final split of the Karate Club, I created a Python script (`hw5_q1.py`) using the NetworkX and Matplotlib libraries. The steps were:

1. Load the Karate Club graph using `networkx.karate_club_graph()`.
2. Assign colors to the nodes based on the faction they eventually joined: **Mr. Hi** or **John A**.
3. Count the number of nodes in each faction.
4. Generate a visual graph showing all nodes and edges, with node colors indicating the factions.
5. Save the graph as `hw5_q1_graph.png`.

During setup, I installed the required Python packages locally with:

```bash
python3 -m pip install --user networkx matplotlib
```

and verified they were available.

---

### Results

The script output the following counts for the factions:

| Faction | Number of Nodes |
| ------- | --------------- |
| Mr. Hi  | 17              |
| John A  | 17              |

---

### Graph

The Karate Club graph with nodes colored by faction is shown below:

![Karate Club Graph with Colored Factions](hw5_q1_graph.png)

Each node represents a club member, and edges represent social interactions. Node colors indicate which faction the member ultimately joined.

---

### Observations

* The Karate Club split evenly between the two factions, with 17 nodes in each.
* This graph serves as the baseline for comparing the actual split with the split predicted by the Girvan-Newman algorithm in Q2.

---

## Q2. Using the Girvan-Newman Algorithm to Illustrate the Split

For this question, I implemented the Girvan-Newman algorithm to simulate how the Karate Club graph could split based on social interactions. The algorithm works by repeatedly removing edges with the highest betweenness centrality, which often act as "bridges" between communities. After each iteration, I examined the connected components of the graph until it split into two distinct groups.

I ran the algorithm on the original Karate Club graph, keeping the node colors the same as in Q1 (Mr. Hi in red, John A in blue). The results of each iteration were saved as images. Below are selected iterations showing the progression of the split:

* **Iteration 1:** `hw5_q2_iter1.png`

![Iteration 1](hw5_q2_iter1.png)

* **Iteration 3:** `hw5_q2_iter3.png`

![Iteration 3](hw5_q2_iter3.png)

* **Iteration 5:** `hw5_q2_iter5.png`

![Iteration 5](hw5_q2_iter5.png)

* **Iteration 7:** `hw5_q2_iter7.png`

![Iteration 7](hw5_q2_iter7.png)

* **Iteration 10:** `hw5_q2_iter10.png`

![Iteration 10](hw5_q2_iter10.png)

*Note: I only picked a few as examples so the report wouldn't get too cluttered. I also used a different visual style for these graphs compared to Q1 because I wasn't seeing much changes in the previous format.*

After **10 iterations**, the graph split into two connected components:

* **Component 1:** `[0, 1, 3, 4, 5, 6, 7, 10, 11, 12, 13, 16, 17, 19, 21]`
* **Component 2:** `[2, 8, 9, 14, 15, 18, 20, 22, 23, 24, 25, 26, 27, 28, 29, 30, 31, 32, 33]`

**Observation:**
The Girvan-Newman algorithm successfully predicted the split of the club into two factions. Component 1 corresponds mostly to one group (Mr. Hi or John A), and Component 2 corresponds to the other, closely matching the actual factions identified in Q1. Some nodes may differ slightly due to the network’s structural nuances, but overall the mathematical model represents reality well.

**Conclusion:**
The iterative edge removal of Girvan-Newman highlights the edges that act as bridges between communities. By removing these high-betweenness edges, the algorithm reveals the underlying community structure, which in this case aligns closely with the real-world split of the Karate Club.

---

## Q3: Comparison of Actual Split vs. Girvan-Newman Split

**Goal:** Compare the connected components of the Girvan-Newman split graph (from Q2) with the actual factions in the Karate Club (from Q1).

**Actual Split (from Q1):**

* **Mr. Hi:** 17 nodes
* **John A:** 17 nodes

**Mathematical Split (from Q2 after 10 iterations):**

* **Component 1:** [0, 1, 3, 4, 5, 6, 7, 10, 11, 12, 13, 16, 17, 19, 21]
* **Component 2:** [2, 8, 9, 14, 15, 18, 20, 22, 23, 24, 25, 26, 27, 28, 29, 30, 31, 32, 33]

**Comparison Observations:**

* Most nodes in **Component 1** correspond to the original **Mr. Hi** group.
* Most nodes in **Component 2** correspond to the original **John A** group.
* There are minor differences due to the network structure and edge betweenness calculations:

  * Node **2** (originally Mr. Hi) ended up in Component 2.
  * Node **21** (originally John A) ended up in Component 1.
* Overall, the Girvan-Newman algorithm closely approximates the actual split but does not perfectly match every individual’s faction.

**Conclusion:**
The mathematical model using edge betweenness centrality effectively predicts the division of the Karate Club into two factions. However, slight mismatches highlight that real-world social behavior may include nuances not fully captured by the network model.

![Actual Split](hw5_q1_graph.png)
![Girvan-Newman Split](hw5_q2_iter10.png)

---

## Q4. Splitting into More Than Two Groups

To further analyze the structure of the Karate Club network, the Girvan-Newman algorithm was extended beyond two groups. Instead of stopping when the graph split into two components, edges with the highest betweenness centrality were continuously removed until the graph split into 3, 4, and 5 groups.

### Process

At each iteration, the edge with the highest betweenness centrality was removed. The process continued until the graph formed the desired number of connected components (3, 4, and 5). At each stage, the resulting groups and graph visualizations were recorded.

### Results

The graph split as follows:

**3 Groups (iteration 14):**
- Group 1: [0, 1, 3, 4, 5, 6, 7, 10, 11, 12, 13, 16, 17, 19, 21]
- Group 2: [2, 8, 14, 15, 18, 20, 22, 23, 24, 25, 26, 27, 28, 29, 30, 31, 32, 33]
- Group 3: [9]

**4 Groups (iteration 18):**
- Group 1: [0, 1, 3, 7, 11, 12, 13, 17, 19, 21]
- Group 2: [2, 8, 14, 15, 18, 20, 22, 23, 24, 25, 26, 27, 28, 29, 30, 31, 32, 33]
- Group 3: [4, 5, 6, 10, 16]
- Group 4: [9]

**5 Groups (iteration 24):**
- Group 1: [0, 1, 3, 7, 11, 12, 13, 17, 19, 21]
- Group 2: [2, 24, 25, 27, 28, 31]
- Group 3: [4, 5, 6, 10, 16]
- Group 4: [8, 14, 15, 18, 20, 22, 23, 26, 29, 30, 32, 33]
- Group 5: [9]

### Graphs

- **3 Groups:**  
  ![3 Groups](hw5_q4_3_groups.png)

- **4 Groups:**  
  ![4 Groups](hw5_q4_4_groups.png)

- **5 Groups:**  
  ![5 Groups](hw5_q4_5_groups.png)

### Observations

- Node 9 quickly becomes isolated, forming its own group early in the process.
- Larger communities continue to split into smaller clusters as more edges are removed.
- Some groups remain stable across splits, while others divide further, indicating weaker internal connections.

### Conclusion

The results show that the Karate Club network contains multiple layers of community structure. While the real-world split resulted in two groups, the algorithm reveals smaller subgroups within each faction. This highlights the complexity of social networks and how communities can be subdivided based on connection strength.

---

## Q5. D3 Visualization

For this task, I used D3.js to create a force-directed graph of the Karate Club network. Nodes are colored based on faction: blue for Mr. Hi and green for John A.

A button was implemented to simulate the split. When clicked, the graph separates into two groups by repositioning nodes horizontally.

[Karate Club Split](https://olddominion-my.sharepoint.com/:i:/g/personal/dkone002_odu_edu/IQDFuKwP3boLQI6YEtMHvSo0AcYJNMu7e3vZ-l76M2M82UE?e=519UIZ)

---

## References

[1. Zachary, W. W. (1977). *An Information Flow Model for Conflict and Fission in Small Groups*. Journal of Anthropological Research, 33(4), 452–473.  
](https://www.journals.uchicago.edu/doi/abs/10.1086/jar.33.4.3629752?journalCode=jar)

[2. Wikipedia contributors. (n.d.). *Zachary's Karate Club*. In *Wikipedia*. Retrieved March 2026, from [https://en.wikipedia.org/wiki/Zachary%27s_karate_club  ](https://en.wikipedia.org/wiki/Zachary's_karate_club)](https://en.wikipedia.org/wiki/Zachary's_karate_club)

[3. NetworkX Developers. (n.d.). *NetworkX Documentation*. Retrieved March 2026, from https://networkx.org/documentation/stable/  
](https://docs.google.com/presentation/d/1G9bY32EslxRdIq7znDZoGJd3-_Ock1FeJcqN3QgQuy4/edit#slide=id.p98)6. Bastian, M., Heymann, S., & Jacomy, M. (2009). *Gephi: An Open Source Software for Exploring and Manipulating Networks*. Retrieved March 2026, from https://gephi.org/  

[4. Observable. (n.d.). *D3.js Force-Directed Graph Examples*. Retrieved March 2026, from https://observablehq.com/@d3/force-directed-graph
](https://observablehq.com/@d3/force-directed-graph-component)

[5. https://github.com/gephi/gephi]

[6. https://networkx.org/documentation/stable/auto_examples/graph/plot_karate_club.html]
