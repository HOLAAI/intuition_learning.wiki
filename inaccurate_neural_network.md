### 기본개념 
이번 과제는 2 layer 의 Neural Network를 구현하는 한다. <br />
2 layer 는 input layer - hidden layer - output layer 로 1 layer 의 hidden layer로 구성된다. <br />
XOR 문제를 풀수 있는지 확인해 본다. <br />

### 구현구조
inaccurate 이라는 키워드가 붙은 이유는 의도적으로 처음구현시 혼란을 주는 부분을 돋보이게 하고 vectorization 과 backpropagation 에게 집중해서 구현하기 위해서 아래와 같은 확장성이 없고 불안정하게 구현했기 때문이다.

- output layer 에 sigmoid function 을 사용했다. 일반적으로 수를 예측하는 문제는 output 값을 그대로 사용하고 classification 문제는 softmax 같은 function을 사용한다. 여기서는 큰 문제가 없기 때문에 sigmoid function을 사용한다.
- bais는 input layer 와 hidden layer 사이에만 주었다. 다른 이유는 없고 구현하다보니 이렇게 되었다. 일반적으로 bais 를 주는 방법은 자료들을 찾아보면 hidden layer 별로 각각 bais를 주는 방식인것 같다. 여기서도 그렇게 구현이 되었다. 하지만 layer 별로 공통 bais를 주는 변형 같은것도 구현할 수 있을것 같다. 만약 hidden layer 와 output layer에도 bais를 설정하려면 hidden layer 출력 값의 앞열에 1개의 열을 추가 하고 1로 설정 하고 W2 가중치 값을 l개의 행을 추가하여 초기화 한후 학습시키면 될것이다.   


### [구현 notebook링크](https://github.com/HOLAAI/intuition_learning/blob/master/unaccurate_neural_network.ipynb)

