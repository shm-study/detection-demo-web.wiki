![](https://flask.palletsprojects.com/en/1.1.x/_images/flask-logo.png)



안녕하세요. 오늘 Wiki에서는 Python 기반 웹 개발 프레임워크(Framework)인 Flask에 대해서 간략하게 알아보겠습니다. 


**Flask는 무엇인가요? (What is flask?)**


Flask는 위에서 설명한대로 Python 기반 웹 프레임워크입니다. 

웹 사이트 개발 프레임 워크라는 뜻은, Flask가 Python을 이용하여 웹을 개발하는데 필요한 Tool, Library 그리고 기술적인 지원을 제공한다는 의미를 뜻합니다. 

웹 프레임워크가 제공하는 모듈과 라이브러리들은 프로토콜과 같은 Low-Level에 대한 기술적 지원을 포함합니다. 

플라스크는 micro-framework의 한 종류라고 하는데요, 그 뜻은 주로 자체 프레임워크 이외의 추가적인 모듈이 거의 필요하지 않다는 것을 뜻합니다. 


**Flask의 장점은 무엇이 있을까요? (Why is Flask a good web framework choice?)**


또 다른 Python 기반 웹 프레임워크인 Django와 달리 Flask는 Pythonic한 문법을 지원하기 때문에 Python에 익숙한 개발자라면 상대적으로 쉽게 익힐 수 있다는 장점이 있습니다. 

또한 문법이 매우 분명해서 개발 후 가독성이 높다는 장점이 있습니다.

이에 대한 구체적인 예시는 아래 Tutorial에서 알아보도록 하겠습니다. 


**Template 기반 웹 프레임워크 (Template-based Web Framework)**

Flask의 또 다른 장점으로는 template에 기반한 웹 프레임워크라는 점입니다. 

혹시 웹 개발 경험이 있으신 분이라면 여러 페이지의 웹사이트를 만들다가 어려움을 겪으신 분들이 계실거라고 생각합니다. 

이 때 Flask처럼 template을 사용하고 각 페이지에서 필요한 요소만 그 때 그 때 바꿔서 사용하는 방식을 채택한다면 더 빠른 개발을 기대할 수 있습니다. 


**Flask 튜토리얼 (Tutorial)**


그럼 개략적으로 Flask에 대해서 알아봤으니 튜토리얼을 진행해야겠죠? 

먼저 모든 언어 공통 튜토리얼 'Hello, World'를 진행해보도록 하겠습니다. 


'''python

from flask import Flask
app = Flask(__name__)

@app.route('/')
def hello_world():
    return 'Hello World!'

if __name__ == '__main__':
    app.run()

'''

Flask tutorials

A “Hello world” application in flask

Using arguments in Flask

Intermediate to advanced Flask resources

Open source Flask example projects

Flask project templates

Open source code for learning Flask

Additional work



