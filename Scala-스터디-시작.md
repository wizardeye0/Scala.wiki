PIS(Programmming In Scala) 1장

1.1 스칼라에서 모든 객체는 확장하고 변경 가능하다. default Map 구현을 사용할 수 있지만 필요하다면 새로운 기능을 구현하는 SubMap 을 만들거나, override 하거나, 확장 기능이 이미 구현된 trait 를 mix in 할 수 있다. Inheritance/Composition 은 C++ 에서도 익숙한 개념이지만, 12 장의 trait 를 이용한 인터페이스 확장, 변경 쌓아올리기 예제는 스칼라만의 장점을 잘 보여주는 것 같다.

[trait 확장 적용]
<img width="631" alt="2017-07-20 1 09 34" src="https://user-images.githubusercontent.com/11926091/28377847-19907b0a-6ce9-11e7-877c-3ae279316034.png">

[출력 예]
<img width="251" alt="2017-07-20 1 11 37" src="https://user-images.githubusercontent.com/11926091/28377879-33d4b666-6ce9-11e7-9a24-986744aabd75.png">
