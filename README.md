# Hidden Markov Model and Viterbi Algorithm

## Overview
This project implements a Hidden Markov Model (HMM) and the Viterbi Algorithm for decoding hidden biological states in a DNA sequence.

The project demonstrates how probabilistic models can be used to identify regions such as exons and introns in genomic sequences.

---

## Objectives

- Understand Hidden Markov Models
- Implement transition and emission probabilities
- Apply the Viterbi dynamic programming algorithm
- Decode the most probable hidden state sequence
- Visualize probability matrices

---

## Technologies Used

- Python
- NumPy
- Pandas
- Matplotlib
- Jupyter Notebook

---

## Hidden States Used

| State | Meaning |
|------|------|
| s | Start State |
| E | Exon |
| 5 | Splice Site |
| I | Intron |
| e | End State |

---

## Viterbi Algorithm

The Viterbi algorithm computes the most probable sequence of hidden states for a given observation sequence.

Main recurrence relation:

V_t(j) = max_i(V_(t-1)(i) * a_ij) * b_j(o_t)

The implementation uses logarithmic probabilities to avoid numerical underflow.

---

## Results

The algorithm successfully:
- initialized the Viterbi matrices,
- computed optimal transition paths,
- reconstructed the hidden state sequence,
- and visualized probability distributions.

---

## Output Visualization

The heatmap below shows how the probability values evolve across different hidden states during Viterbi decoding.

![Viterbi Heatmap](images/heatmap.png)

---

## Applications

Hidden Markov Models are widely used in:
- Bioinformatics
- Speech Recognition
- Natural Language Processing
- Computational Biology

---

## Conclusion

This project provided practical understanding of dynamic programming and probabilistic sequence analysis using Hidden Markov Models and the Viterbi Algorithm.