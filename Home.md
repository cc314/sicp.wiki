# **SICP读书笔记**
## **1.16 conditional expressions and predicates**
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


## **applicative order versus normal order**  

- applicative order 
   + first evaluate the operator and operands
   + then applies the procedure to the resulting arguments    
 
- normal order  
   + substitute operand expressions for parameters until it obtained an expression involving only primitive operators  
   + then perform the evaluation    


 **Note**
 另一个需要说明的地方是『形式参数』和『实际参数』两个名词。
对于一个函数来说，它接受的参数的局部名被称为形式参数。而调用函数时传入的表达式，被称为实际参数。比如说，对于函数 (define (square x) (* x x)) 来说， x 就是形式参数，当进行调用 (square 2) 时， 2 就是形式参数 x 的实际参数。当人们只说『参数』而不说明它是『形式参数』还是『实际参数』时，他们一般指的是『形式参数』，但是具体还是要看上下文来决定。 

