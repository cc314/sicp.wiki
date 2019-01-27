# **SICP读书笔记**
## **1.16 conditional expressions and predicts**
the general form of the conditional expressions:
```
(cond(<p1> <e1>)  
     (<p2> <e2>)  
     (<p3> <e3>)  
     ...  
     (<pn> <en>))
```

p is a predicate--an expression whose value is interpreted as either true or false

evalute the first, then the second , then the third... until the value of the predicate is true, then the interpreter return the value of the corresponding consequent expression e as the value of the conditional expression

**example: absolute-value procedure**  
```
1.(define (abs x)  
  (cond ((> x 0) x)  
  ((= x 0) 0)  
  ((< x 0) -x)))

2.(define (abs x)  
    (cond ((< x 0) (-x))  
         (else x))) 
 
3.(define (abs x)  
    (if (< x 0)  
        (- x)  
        x))
```  
**the general form of a *if* expression is**  
(if &lt;predicate&gt; &lt;consequent&gt; &lt;alternative&gt;)
 
- (and &lt;e1&gt; &lt;e2&gt; &lt;e3&gt; ... &lt;en&gt;)  
- (or ...)  
- (not &lt;e&gt;) 
 
***and* and *or* are special forms not procedures because their subexpressions may not be totally evaluated**

