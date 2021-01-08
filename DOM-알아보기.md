

안녕하세요 개발자 여러분 오늘은 현대 웹페이지 개발에 필수적인 요소 중 하나인 Document Object Model (DOM)에 대하여 함께 공부하는 시간을 가지려고 합니다. 

## DOM은 무엇일까요?

조금 어려운 말로 DOM을 정의하면 '[구조화된 문서를 표현하는 객체 지향 모델](https://ko.wikipedia.org/wiki/%EB%AC%B8%EC%84%9C_%EA%B0%9D%EC%B2%B4_%EB%AA%A8%EB%8D%B8)'입니다. 

사실 조금 와닿지 않는 표현일 수 있는데요. 한 단어씩 살펴보겠습니다. 

1. **구조화된 문서**
2. **객체** 

여기서 먼저 **구조화된 문서**는 말 그대로 특정 구조를 가지는 문서를 이야기합니다.

예로 html을 들 수 있을 것 같은데요.  아래에 예시에서 볼 수 있듯 html 문서는 html로 시작하여 하위에 head와 body, titel과 heading을 가지는 형태로 구성이 됩니다. 

```html
<!DOCTYPE html>
<html>
    <head>
        <title> Hello World! </title>
    </head>
    
    <body>
        <h1>
            Welcome to my webpage
        </h1>
    </body>
</html>
```

두번째로 **객체**는 주체(프로그래머, 사용자 등)에 의하여 명령을 받고 움직이는 실체입니다.  객체는 자신만의 속성을 가지고 있으며 주체의 명령에 따라 동작(Method)합니다.  

주변에서 쉽게 찾을 수 있는 객체의 예시로 바로 게임 케릭터가 있는데요. 왜냐면 게임 케릭터가 자기만의 속성(능력치, 체력 등)을 가지고 사용자의 명령에 따라 움직이기 때문이죠. 

리신vs카타리나 (출처: [롤 인벤](http://lol.inven.co.kr/dataninfo/champion/detail.php?code=34) )

![DOM%20%E1%84%8B%E1%85%A1%E1%86%AF%E1%84%8B%E1%85%A1%E1%84%87%E1%85%A9%E1%84%80%E1%85%B5%20008e0ec04fae42d2acd6269e11177f44/Untitled.png](DOM%20%E1%84%8B%E1%85%A1%E1%86%AF%E1%84%8B%E1%85%A1%E1%84%87%E1%85%A9%E1%84%80%E1%85%B5%20008e0ec04fae42d2acd6269e11177f44/Untitled.png)

따라서 앞에서 설명드린 두 가지 개념을 합치면,  DOM은 구조화된 문서가 자신만의 속성을 가지고, 주체에 의하여 동작할 수 있도록 만들어주는 도구로 이해할 수 있습니다. 

[DOM 관련 자료들 ](https://www.notion.so/DOM-630dd02d938745819ba204eef61e857a)