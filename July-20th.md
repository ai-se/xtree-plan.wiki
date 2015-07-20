# **This week's summary**
### [Issue #31: CROSSTREES for models?](https://github.com/ai-se/Transfer-Learning/issues/38)
#### *Remarks*
+ Detects non-defective classes accurately, as the number of defects increases, the prediction accuracy, pd and pf gets worse. 
+ My Solution: Use raw bugs on;y while building the trees, otherwise use boolean values.

#### ant
| Bugs | Pd   | Pf   |
|------|------|------|
| 0    | 0.71 | 0.33 |
| 1    | 0.27 | 0.76 |
| 2    | 0.03 | 0.95 |
| 3    | 0.19 | 0.88 |
| 4    | 0.07 | 0.97 |
| 5    | 0.00 | 1.00 |
| 6    | 0.00 | 1.00 |

#### ivy
| Bugs | Pd    | Pf   |
|------|-------|------|
| 0    | 0.77  | 0.34 |
| 1    | 0.35  | 0.77 |
| 2    | 0.03  | 0.99 |
| 3    | 0.12  | 0.92 |
| 4    | 0.067 | 0.99 |
| 5    | 0.0   | 0.99 |
| 6    | 0.0   | 0.99 |
#### jedit
| Bugs | Pd   | Pf   |
|------|------|------|
| 0    | 0.67 | 0.34 |
| 1    | 0.27 | 0.74 |
| 2    | 0.10 | 0.91 |
| 3    | 0.19 | 0.88 |
| 4    | 0.07 | 0.97 |
#### lucene
| Bugs | Pd   | Pf   |
|------|------|------|
| 0    | 0.75 | 0.31 |
| 1    | 0.27 | 0.79 |
| 2    | 0.03 | 0.97 |
| 3    | 0.19 | 0.89 |
| 4    | 0.07 | 0.97 |
| 5    | 0.00 | 1.00 |
| 6    | 0.00 | 1.00 |
#### poi
| Bugs | Pd   | Pf   |
|------|------|------|
| 0    | 0.79 | 0.37 |
| 1    | 0.34 | 0.77 |
| 2    | 0.00 | 0.99 |
| 3    | 0.19 | 0.94 |
| 4    | 0.07 | 0.99 |
| 5    | 0.00 | 1.00 |
| 6    | 0.00 | 1.00 |


+ [Issue #38: Is it Clear SMOTE is working?](https://github.com/ai-se/Transfer-Learning/issues/38)