PIS(Programmming In Scala)를 보면서 인상 깊었던 부분에 대해 글을 남기고 이야기를 나누는 것이 어떨까 해서 작성해 봅니다.

1.1 스칼라에서 모든 객체는 확장하고 변경 가능하다. default Map 구현을 사용할 수 있지만 필요하다면 새로운 기능을 구현하는 SubMap 을 만들거나, override 하거나, 확장 기능이 이미 구현된 trait 를 mix in 할 수 있다. Inheritance/Composition 은 C++ 에서도 익숙한 개념이지만, 12 장의 trait 를 이용한 인터페이스 확장, 변경 쌓아올리기 예제는 스칼라만의 장점을 잘 보여주는 것 같다.

[변경 쌓아올리기 예제]

/Users/seokki/Desktop/스크린샷 2017-07-20 오전 1.09.34.png

/Users/seokki/Desktop/스크린샷 2017-07-20 오전 1.11.37.png