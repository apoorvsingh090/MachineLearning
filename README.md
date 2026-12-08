# MachineLearning — Coursera ML Exercise 1 (Octave/MATLAB, 2018)

Solutions to *Machine Learning* (Andrew Ng, Coursera) Exercise 1:
linear regression on housing prices — cost functions, gradient descent
(single + multivariate), feature normalization, and the normal equation.

## Run

Needs Octave or MATLAB. From `coursera/ex1/`:

- `ex1.m` — single-variable regression (exits data1, plots data2)
- `ex1_multi.m` — multivariate version (uses `featureNormalize.m`)
- `warmUpExercise.m` — 5×5 identity matrix warm-up (in `submit.m`'s set)

Audit fix (2026): `featureNormalize.me` renamed to `featureNormalize.m` —
`ex1_multi.m` calls it as a function, and Octave ignores the `.me` suffix.

Data files (`ex1data1.txt`, `ex1data2.txt`) are included. Keep as a
learning artifact; Octave prints figures interactively.

MIT licensed (solutions; exercise text/data © Coursera).
