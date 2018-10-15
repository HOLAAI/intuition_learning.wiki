### 기본개념 
이번 과제는 2 layer 의 Neural Network를 구현하는 한다. <br />
2 layer 는 input layer - hidden layer - output layer 로 1 layer 의 hidden layer로 구성된다. <br />
XOR 문제를 풀수 있는지 확인해 본다. <br />

### 구현구조
inaccurate 이라는 키워드가 붙은 이유는 의도적으로 처음구현시 혼란을 주는 부분을 돋보이게 하고 vectorization 과 backpropagation 에게 집중해서 구현하기 위해서 아래와 같은 확장성이 없고 불안정하게 구현했기 때문이다.

- output layer 에 sigmoid function 을 사용했다. 일반적으로 수를 예측하는 문제는 output 값을 그대로 사용하고 classification 문제는 softmax 같은 function을 사용한다. 여기서는 큰 문제가 없기 때문에 sigmoid function을 사용한다.
-   



