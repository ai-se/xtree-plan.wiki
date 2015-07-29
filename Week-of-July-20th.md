## Defect Data

#### Summary 
|Data set|Baseline|Base+FSS|HOW|CART|XTREES|
|--------|-------|------|---------|--------|--------|
|**Ant**|||![](http://tinyurl.com/npt6ulr)|![](http://tinyurl.com/npt6ulr)|![](http://tinyurl.com/npt6ulr)|
|**Ivy**|||![](http://tinyurl.com/npt6ulr)||![](http://tinyurl.com/npt6ulr)|
|**Jedit**|||![](http://tinyurl.com/npt6ulr)||![](http://tinyurl.com/npt6ulr)|
|**Lucene**|||![](http://tinyurl.com/npt6ulr)||![](http://tinyurl.com/npt6ulr)|
|**Poi**|||![](http://tinyurl.com/npt6ulr)||![](http://tinyurl.com/npt6ulr)|

#### Quartile Charts
```
## ant

rank ,         name ,    med   ,  iqr 
----------------------------------------------------
   1 ,         CART ,    0.59  ,  0.59 (  -------------|-*            ), 0.10,  0.60,  0.70
   1 ,       xtrees ,    0.68  ,  0.46 (          -----|----*         ), 0.37,  0.68,  0.83
   1 ,          HOW ,    0.74  ,  0.44 (           ----|------*       ), 0.42,  0.75,  0.86
   2 ,         Base ,    0.84  ,  0.15 (               |     ----*    ), 0.74,  0.85,  0.89
   3 ,     Base+FSS ,    0.92  ,  0.04 (               |          -*  ), 0.91,  0.93,  0.95

## ivy

rank ,         name ,    med   ,  iqr 
----------------------------------------------------
   1 ,       xtrees ,    0.25  ,  0.15 (    ---*       |              ), 0.16,  0.26,  0.31
   1 ,          HOW ,    0.28  ,  0.14 (     ---*      |              ), 0.20,  0.29,  0.34
   2 ,         Base ,    0.77  ,  0.20 (               |     --*      ), 0.69,  0.77,  0.89
   2 ,         CART ,    0.80  ,  0.02 (               |        -*    ), 0.79,  0.81,  0.81
   3 ,     Base+FSS ,    0.91  ,  0.04 (               |           -* ), 0.88,  0.91,  0.92

## jedit

rank ,         name ,    med   ,  iqr 
----------------------------------------------------
   1 ,       xtrees ,    0.66  ,  0.27 (        -------|-*            ), 0.44,  0.66,  0.72
   1 ,          HOW ,    0.67  ,  0.16 (              -|-*            ), 0.58,  0.67,  0.74
   2 ,         CART ,    0.73  ,  0.19 (               |  --*         ), 0.69,  0.74,  0.89
   3 ,     Base+FSS ,    0.86  ,  0.04 (               |         *    ), 0.85,  0.86,  0.89
   3 ,         Base ,    0.87  ,  0.08 (               |       --*    ), 0.82,  0.87,  0.91

## lucene

rank ,         name ,    med   ,  iqr 
----------------------------------------------------
   1 ,          HOW ,    0.48  ,  0.29 (          -----*              ), 0.36,  0.49,  0.64
   1 ,       xtrees ,    0.48  ,  0.27 (           ----*              ), 0.39,  0.50,  0.66
   2 ,         CART ,    0.72  ,  0.12 (               |    ---*      ), 0.64,  0.73,  0.76
   3 ,     Base+FSS ,    0.85  ,  0.06 (               |          -*  ), 0.81,  0.85,  0.87
   3 ,         Base ,    0.85  ,  0.05 (               |          -*  ), 0.80,  0.85,  0.86

## poi

rank ,         name ,    med   ,  iqr 
----------------------------------------------------
   1 ,       xtrees ,    0.46  ,  0.53 (    ---------* |              ), 0.19,  0.51,  0.72
   1 ,          HOW ,    0.48  ,  0.45 (     --------* |              ), 0.23,  0.51,  0.68
   2 ,         CART ,    0.65  ,  0.13 (               |-*            ), 0.61,  0.67,  0.74
   3 ,         Base ,    0.78  ,  0.23 (               |   --*        ), 0.71,  0.79,  0.95
   3 ,     Base+FSS ,    0.80  ,  0.16 (               |  ----*       ), 0.70,  0.82,  0.86
```

## Config Data

#### Summary 
|Data set|Baseline|Base+FSS|HOW|CART|XTREES|
|--------|-------|------|---------|--------|--------|
|**Apache**||||![](http://tinyurl.com/npt6ulr)|![](http://tinyurl.com/npt6ulr)|
|**BDBC**||||![](http://tinyurl.com/npt6ulr)|![](http://tinyurl.com/npt6ulr)|
|**BDBJ**|||![](http://tinyurl.com/npt6ulr)|![](http://tinyurl.com/npt6ulr)|![](http://tinyurl.com/npt6ulr)|
|**LLVM**||||![](http://tinyurl.com/npt6ulr)|![](http://tinyurl.com/npt6ulr)|
|**x264**||||![](http://tinyurl.com/npt6ulr)||
|**SQL***|||![](http://tinyurl.com/npt6ulr)|||
** Negligible Improvement in SQL 

#### Quartile Charts
```
## Apache 

rank ,         name ,    med   ,  iqr 
----------------------------------------------------
   1 ,         CART ,    0.67  ,  0.07 (  -*           |              ), 0.65,  0.67,  0.72
   1 ,       xtrees ,    0.68  ,  0.07 (   -*          |              ), 0.67,  0.69,  0.74
   2 ,          HOW ,    0.78  ,  0.05 (        --*    |              ), 0.75,  0.78,  0.80
   3 ,     Base+FSS ,    1.02  ,  0.05 (               |         *    ), 1.01,  1.02,  1.06
   3 ,         Base ,    1.02  ,  0.04 (               |         -*   ), 1.01,  1.02,  1.05

## BDBC 

rank ,         name ,    med   ,  iqr 
----------------------------------------------------
   1 ,       xtrees ,    0.09  ,  0.03 (*              |              ), 0.08,  0.10,  0.12
   1 ,         CART ,    0.12  ,  0.04 (*              |              ), 0.08,  0.12,  0.12
   2 ,          HOW ,    0.20  ,  0.04 ( *             |              ), 0.18,  0.20,  0.23
   3 ,     Base+FSS ,    1.06  ,  0.04 (            -* |              ), 1.02,  1.06,  1.07
   4 ,         Base ,    1.49  ,  0.80 (               |  -*          ), 1.46,  1.49,  2.26

## BDBJ 

rank ,         name ,    med   ,  iqr 
----------------------------------------------------
   1 ,          HOW ,    0.65  ,  0.12 (    --*        |              ), 0.60,  0.65,  0.72
   1 ,         CART ,    0.72  ,  0.18 (    -----*     |              ), 0.62,  0.73,  0.80
   1 ,       xtrees ,    0.74  ,  0.18 (   -------*    |              ), 0.60,  0.74,  0.78
   2 ,     Base+FSS ,    0.89  ,  0.07 (               |-*            ), 0.85,  0.90,  0.93
   2 ,         Base ,    0.93  ,  0.10 (               |---*          ), 0.87,  0.94,  0.97

## LLVM 

rank ,         name ,    med   ,  iqr 
----------------------------------------------------
   1 ,         CART ,    0.89  ,  0.01 ( -*            |              ), 0.88,  0.89,  0.89
   1 ,       xtrees ,    0.89  ,  0.01 ( -*            |              ), 0.88,  0.89,  0.89
   2 ,          HOW ,    0.92  ,  0.01 (        --*    |              ), 0.91,  0.92,  0.93
   3 ,     Base+FSS ,    1.00  ,  0.00 (               |            * ), 1.00,  1.00,  1.00
   3 ,         Base ,    1.00  ,  0.00 (               |            * ), 1.00,  1.00,  1.00

## X264 

rank ,         name ,    med   ,  iqr 
----------------------------------------------------
   1 ,         CART ,    0.65  ,  0.10 (   --*         |              ), 0.62,  0.66,  0.72
   2 ,       xtrees ,    0.70  ,  0.08 (     ---*      |              ), 0.66,  0.70,  0.73
   2 ,          HOW ,    0.73  ,  0.06 (        -*     |              ), 0.70,  0.73,  0.76
   3 ,         Base ,    0.94  ,  0.12 (               |----*         ), 0.87,  0.95,  0.99
   3 ,     Base+FSS ,    0.99  ,  0.03 (               |      *       ), 0.98,  0.99,  1.01

## SQL 

rank ,         name ,    med   ,  iqr 
----------------------------------------------------
   1 ,          HOW ,    0.98  ,  0.00 (         *     |              ), 0.98,  0.98,  0.98
   2 ,         CART ,    0.99  ,  0.05 (       --------|*             ), 0.97,  1.00,  1.02
   2 ,       xtrees ,    1.00  ,  0.01 (              -*              ), 0.99,  1.00,  1.01
   3 ,         Base ,    1.01  ,  0.01 (               |  *           ), 1.00,  1.01,  1.02
   3 ,     Base+FSS ,    1.02  ,  0.03 (               |   -----*     ), 1.01,  1.02,  1.03
```

# Deltas
## Ant
![image](https://cloud.githubusercontent.com/assets/1433964/8920497/dfecd6a4-3497-11e5-859c-a2b8ddb530e2.png)
## Ivy
![image](https://cloud.githubusercontent.com/assets/1433964/8920640/91e0a1f0-3499-11e5-85d2-389ad0fecf89.png)

# Prediction Accuracies
```
### ant: Tuned
Pd, Pf
0.79, 0.69

### ant: Untuned
Pd, Pf
0.83, 0.53

### camel: Tuned
Pd, Pf
0.72, 0.50

### camel: Untuned
Pd, Pf
0.74, 0.46

### ivy: Tuned
Pd, Pf
0.69, 0.81

### ivy: Untuned
Pd, Pf
0.60, 0.86

### jedit: Tuned
Pd, Pf
0.69, 0.64

### jedit: Untuned
Pd, Pf
0.73, 0.62

### log4j: Tuned
Pd, Pf
0.80, 0.46

### log4j: Untuned
Pd, Pf
0.81, 0.42

### lucene: Tuned
Pd, Pf
0.75, 0.57

### lucene: Untuned
Pd, Pf
0.73, 0.49

### poi: Tuned
Pd, Pf
0.81, 0.61

### poi: Untuned
Pd, Pf
0.78, 0.48

### synapse: Tuned
Pd, Pf
0.72, 0.62

### synapse: Untuned
Pd, Pf
0.63, 0.61

### velocity: Tuned
Pd, Pf
0.34, 0.86

### velocity: Untuned
Pd, Pf
0.31, 0.79

### xalan: Tuned
Pd, Pf
0.91, 0.46

### xalan: Untuned
Pd, Pf
0.92, 0.43

### xerces: Tuned
Pd, Pf
0.72, 0.22

### xerces: Untuned
Pd, Pf
0.63, 0.20

```