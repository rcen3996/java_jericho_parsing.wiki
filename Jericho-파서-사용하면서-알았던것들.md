```java
    List<Element> element = source.getAllElementsByClass("scrollingList");
    getAllElementsByClass메서드는 해당 이름의 class안의 요소들을 저장해준다.

    List<Element> Atag = element.get(0).getAllElements(HTMLElementName.A);
    위와같이 getAllElements메서드의 인자로 HTMLElementName.? 을 사용하면 해당 태그와 관련된 부분만 뽑아낼수있다.

    source.fullSequentialParse();
    fullSequentialParse() 메서드는 해당 url로 불러온 페이지를 가져오는 메서드다.
```