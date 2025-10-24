# Shor's Algorithm

This is an implementation of Shor's algorithm, written for the course DD2367
Quantum Computing for Computer Scientists taken at KTH Royal Institute of
Technology in the academic year 2025/2026, Fall Semester. 

Under `src/`, one can find two Jupyter notebooks:

- `shoralg_dev`: This is where we wrote the majority of the code and developed
  the algorithm. In it, there are two versions: the "classical" method, using
  $4n+2$ qubits, and another proposed by
  [Stéphane Beauregard](https://arxiv.org/pdf/quant-ph/0205095), using only $2n+3$
  qubits
- `shoralg_main`: This is the file which contains only the implementation of the
  classical version. It also includes unit tests for every single gate, to ensure
  that each works as intended

Under `docs/`, there is a Markdown file, where we wrote down some general notes
that we used to understand the overall algorithm better, namely the initial part
regarding the _Adder Gate_. Additionally, there is also the report we wrote
about the project, especially the objectives and results.

Finally, `tests/` is where we tested our implementation. We compared both
implementations in regards to accuracy (how often they were unable to factorize
a given integer) and efficiency (how fast they were). In it, there is a folder,
`results/`, where we share our results.

Authors:

- Diogo Costa
- Nils Jordan
- Tomás Fonseca
