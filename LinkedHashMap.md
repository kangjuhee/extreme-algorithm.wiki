### HashMap vs. LinkedHashMap

LinkedHashMap은 일반적인 HashMap과 사용 방법이 똑같고, 다른 점은 입력 순서대로 출력을 한다는 점이다.

예제를 살펴보면서 이야기해보자!

```
Map<Integer, String> hashMap = new HashMap<>();
hashMap.put(1, "one");
hashMap.put(3, "three");
hashMap.put(2, "two");
hashMap.put(4, "four");
hashMap.put(5, "five");

Map<Integer, String> linkedHashMap = new LinkedHashMap<>();
linkedHashMap.put(1, "one");
linkedHashMap.put(3, "three");
linkedHashMap.put(2, "two");
linkedHashMap.put(4, "four");
linkedHashMap.put(5, "five");

Iterator<String> itrHashMap = hashMap.values().iterator();
while (itrHashMap.hasNext()) {
    System.out.print(itrHashMap.next() + " ");
}

// 출력 결과: one two three four five

Iterator<String> itrLinkedHashMap = hashMap.values().iterator();
while (itrLinkedHashMap.hasNext()) {
    System.out.println(itrLinkedHashMap.next() + " ");
}

// 출력 결과: one three two four five

```

일반 HashMap의 경우 Element(key, value)를 put()메소드를 통해 Map에 추가하고, iterator를 통해 출력하는 경우
key값을 기준으로 정렬되어 출력된다.

반면, LinkedHashMap의 경우 입력하는 순서에 따라 그대로 출력된다.