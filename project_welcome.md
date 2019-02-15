### Background
해당 프로잭트는 머신러닝을 구현할때 좀더 통찰력을 가지고 싶은 목적으로 하는 개인적인 프로젝트이다 

하지만 "나는 왜 이론은 알고 있는것 같은데 머신러닝 학습 구현을 잘 못하지?" 라는 질문을 가지고 있는 사람들이 참고할수 있는 프로젝트 이기도하다.

잘 구현을 못하는 이유는 아마도 아래의 2가지일 가능성이 크다.

- 실제로 구현할때 일반적인 이론 외에도 처리 되야 하는 부가적인 문제사항들에 대해서 이해와 경험이 필요하다
- 스스로 이해한다고 생각하지만 정말 이해하지 못한것이다. 

어찌 되었든 이것을 극복하는 방법은 Just Do it ! 직접 구현해보고 경험하는 것이다.

여기서 중요한건 단순히 구현만 하는것이 아니라 내가 구현한 것을 스스로 설명할줄도 알아야 한다.

이 프로젝트는 이런것들을 하는 프로젝트이다.

### 프로젝트 구성

- 구현 소스코드와 이것의 이론과 구성을 설명하는 wiki 문서로 구성된다. 프로젝트는 basic 부분과 application 부분으로 구분된다 <br />
  - basic <br />
    [linear regression](https://github.com/HOLAAI/intuition_learning/wiki/LinearRegression) <br />
    [logistic regression](https://github.com/HOLAAI/intuition_learning/wiki/LogisticRegression) <br />
    [inaccurate neural network](https://github.com/HOLAAI/intuition_learning/wiki/inaccurate_neural_network) <br />


  - 리뷰 <br />
    [vanilla RNN 코드리뷰](https://blog.naver.com/pdc222/221392083706)  <br />
    [vanilla LSTM Backword 리뷰](https://blog.naver.com/pdc222/221466954641)
     

  - application 


### Notes

- 구현표준

  실제로 구현을 하기위해 이론들을 수집해 보니 생각보다 구현 방법이 다양하였다. 즉 유명한 블로그의 글이나 인터넷상의 여러 구현 방법을 참고해 보니 구현하는 사람의 기호와 사항에 따라 약간식 변형이 있었다. 이것은 아주 간단한 변형 이지만 전체적인 이론에 대한 통찰력을 학습하고 구현 경험을 학습하려는 사람들에게는 아주 큰 혼란과 오해를 줄수 있다.
예를 들어 DNN에 가장 기초가 되는 구현인 Backpropagation 구현사례를 생각해 보자. 실제로 구현을 참고하기 위해 여러사례를 살펴 보면 마지막 ouput node 에 active function 을 사용한 사례와 사용하지 않은 사례를 발견할수 있었다. 이것은 아주 사소한 차이지만 전체 Backpropagation 수식과 구현에 약간의 차이를 보여준다. 만약에 Backpropagation 프로세스에 모든 것을 이해하고 수식에 대하여 통찰력을 가지면 상관 없지만 그렇지 못한 사람들에게는 상당한 혼란과 오해를 줄수 있다.
따라서 구현에 참고하는 수식이나 구성은 사실상 업계 표준 이론이 되어버린 Ng교수나 CS231N과 같은 스탠포드 강의를 참고했으며 여기에서도 부족한 내용은 wikipedia에 있는 사항을 따르려고 노력했다.

- vectorization implement

  이것은 지극히 개인적인 필요에 의해서 그렇게 했다. 조금더 개인적으로 Vectorization 방식으로 구현을 연습해 보고 싶었고 이해하고 싶었다.

- pure implement 

  scikit-learn이나, tensorflow 등 머신러닝의 알고리즘이나 여러기능을 구현한 훌룡한 wapper library 들이 많이 있다. 이런 library를 사용하면 빠르고 오류없이 성능이 좋게 머신러닝 모델 구성과 학습을 구현할 수 있지만 전체구조에 대한 직관성과 통찰력을 가지기는 힘들다. 실제로 머신러닝 이론에는 잘 설명되지 않고 구현 할때 학습할 수 있는 내용도 이런 wapper library를 사용하면 잘 학습할 수 없다. 따라서 아주 직관력이나 통찰력을 가져야 하는 basic 프로젝트 부분 구현은 pure 하게 구현한다.
 
    
