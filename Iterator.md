* Iterator : 컨테이너에 저장되어 있는 원소들을 훑어 나갈 때 사용하는 객체
    * NULL을 가리킬 수 없다.

* range : 반복자
    * end() 멤버 함수는 마지막 원소가 아닌 past-the-end 반복자 
    * input iterator
    * output interator
    * forward iterator
    * bidirectional iterator
    * random access iterator

|STL Container|Iterator supproted|
|-|-|
| Vector |Random-Access|
| List |Bidirectional|
| Dequeue |Random-Access|
| Map |Bidirectional|
| Multimap |Bidirectional|
| Set |Bidirectional|
| MultiSet |Bidirectional|
| Stack | Does not support|
| Queue | Does not support|
| Priority-Queue | Does not support|