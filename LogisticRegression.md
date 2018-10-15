### 기본개념

logistic regression은 classification을 한다. <br />
classification 은 1 or 0 이나 스팸메일 or 정상메일 처럼 특정 카테고리(class)중 어디에 속하는지 구별하는 문제이다. <br />

### 구현구조 

- 가설함수 <br />
linear한 y = wx + b 구조는 classification 문제에 비효율적이고 정확하지 않다.<br />
띠리서 logistic regression 에서는 sigmoid 혹은 logistic function 이라고 불리는 함수를 사용한다. <br />
hθ = 1 / exp(-θx)

- cost function <br />
classification 문제에 맞는 아래와 같은 수식을 사용한다. <br />
−1/m[∑ y(i)loghθ(x)+(1−y(i))log(1−hθ(x))]

- Gradient Descent <br />
재미있는것은 linear regression 구조와 동일하다 <br />
θj = θj - σ∑(hθ(xi) - yi)xij



### [구현notebook 링크](https://github.com/HOLAAI/intuition_learning/blob/master/LogisticRegression.ipynb)   
 
