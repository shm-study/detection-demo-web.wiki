이벤트는 한국 사람들에게 아주 친숙한 단어입니다. 

예를들어 한국 학생들에게 가장 큰 행사 중 하나인 수능이 끝나면 수많은 곳에서 '이벤트'가 열립니다. '이벤트'가 열리는 곳에서는 온갖 할인 혜택을 수험생들에게 제공하죠. 

그럼 이런 이벤트의 사전적 의미, 본래 의미는 어떤 뜻을 가지고 있을까요? 

> event 
    *noun*
        : a thing that happens,
          especially one of 
          importance

영어로 event는 그저 '일어난 일'을 말합니다. 물론 뒤에 중요한 일이라는 뜻이 사회적인 행사와 이어지기도하지만, 기본적으로는 일어난 일이라는 뜻이 가장 기본이 되는 것이죠. 

### Event란?

오늘 살펴볼 web 개발에서의 event도 비슷한 뜻을 가지고 있습니다. 

**Event의 정의**

프로그래밍에서 event는 컴퓨터가 인식 가능한 어떤 동작, 혹은 상태변화를 말합니다. 

예를들어, 네이버 메인에서 더보기 창을 열기 위해서 '클릭'하는 것도 이벤트에 속합니다. 

![https://s3-us-west-2.amazonaws.com/secure.notion-static.com/fea59e66-d958-4fab-a057-62025ee0da69/Untitled.png](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/fea59e66-d958-4fab-a057-62025ee0da69/Untitled.png)

더보기를 클릭하여 메뉴 확장 

단연, 웹페이지를 사용할 때 우리가 클릭만 사용하지는 않겠죠, 스크롤, 드래그, 키보드 입력 등 수 많은 동작을 웹 페이지에서 수행합니다. 

그럼 이렇게 많은 동작들을 컴퓨터는 어떻게 인식하고 반응하는 것일까요? 

발생한 이벤트를 인식하는 함수를 

event listener, 

인식한 이벤트에 반응하는 함수를 

event handler라고 말합니다. 

오늘은 event linstener를 집중하여 다루도록 하겠습니다. 

### Event listener

아래와 같은 예시 코드가 있다고 합시다. 

```html
<!DOCTYPE html>
<html>
<body>

<h2>JavaScript addEventListener()</h2>

<p>This example uses the addEventListener() method to attach a click event to a button.</p>

<button id="myBtn">Try it</button>

<p id="demo"></p>

</body>
</html>
```

위에 작성된 코드를 웹브라우저로 실행하면 아래와 같은 화면을 보실 수 있습니다. 여기서 Try it 버튼을 눌러도 아무런 반응이 없습니다. 왜냐면 button에는 클릭이라는 event를 인식할 수 있는 event listener가 없기 때문입니다. 

![https://s3-us-west-2.amazonaws.com/secure.notion-static.com/aaee5d52-0754-4197-8b03-db58043ff824/Untitled.png](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/aaee5d52-0754-4197-8b03-db58043ff824/Untitled.png)

이벤트를 추가하는 방식은 아래와 같습니다. JavaScript에서 이벤트 리스너를 추가하는 method는 addEventListener입니다. 입력으로 event와 function을 받습니다. 오늘은 useCapture에 대해서는 다루지 않겠습니다. 

```jsx
element.addEventListener(event, function, useCapture)
```

그럼 아래와 같이 event listener를 추가해 볼까요? 

```jsx
<script>
	document.getElementById("myBtn").addEventListener("click");
</script>
```

여기서 getElementById는 어떤 객체에 발생한 이벤트를 불러올지 설정합니다. 여기서는 위 코드에 작성되어 있던 "myBtn"에 발생한 '클릭(click)' 이벤트를 불러오려고 합니다. 작성된 코드를 기존 코드에 삽입하고 다시 실행해 봅시다.

**짜짠!** 기대하셨을지 모르겠지만, 아무 일도 일어나지 않았습니다. 왜냐하면, 이벤트가 발생한 뒤 어떤 동작을 수행할지 지정해주지 않았기 때문이죠. 

위에 나타난대로 addEventListener의 동작을 수행할 함수 function을 지정해 줍시다.  여기서 함수 이름은 myFunction, 'Hello World!'를 알림창에 보입니다.

```jsx
<script>
	document.getElementById("myBtn").addEventListener("click", myFunction);

	function myFunction() {
	  alert ("Hello World!");
	}
</script>
```

자 이제! 버튼을 누르면 아래와 같이 Hello World!가 알림창에 나타납니다! 

![https://s3-us-west-2.amazonaws.com/secure.notion-static.com/8ce97b53-79cf-4eeb-b157-c03f6752de7f/Untitled.png](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/8ce97b53-79cf-4eeb-b157-c03f6752de7f/Untitled.png)

오늘은 간단하게 event와 event listener에 대해서 알아보았습니다. 

event에는 언급된 click뿐 아니라, mouse over, resize 등 아주 다양한 방법들이 있습니다. 또한, Listener가 사용할 함수도 개발자의 의도에 따라 다양하게 작성될 수 있습니다. 

오늘 위키는 여기까지 ~ 다음에 또 찾아오겠습니다 ㅎㅎ