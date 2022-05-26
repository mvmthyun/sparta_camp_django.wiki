# 파이썬 장고 실무 기초 1주차

파이썬 웹 프레임워크란?
- 웹프레임워크는 개발을 도와주는 하나의 틀!!

파이썬 웹 프레임워크의 종류
- 최소한의 기능만 제공하는 형태
  - flask
  - Framework
- 이미 많은 기능들을 제공하고 있는 형태
  - Django

![image style="width= 600px;"](https://user-images.githubusercontent.com/102156247/170485944-4d37f030-4a1b-4011-a956-d474d888b5de.png)


# Django 알아보기

Django의 MVT 패턴
![image](https://user-images.githubusercontent.com/102156247/170486404-f7baacd7-a514-49d6-a2e4-9b253a53120d.png)

M(Model)
- 데이터베이스의 모델(ORM)
- 저장되고 사용되는 데이터의 형태

T(Template)
- 사용자에게 보여지는 부분
- 화면

V(View)
- 실질적으로 프로그램이 동작하는 부분
- url 을 요청하고 응답하는 그 사이에 일어나는 '서비스'들이 존재하는 곳

ORM 이란?
- Django의 ORM 은 python 으로 데이터베이스 클래스 모델을 만들고, 만든 모델을 바탕으로 자동으로 데이터베이스를 다룰 수 있도록 도와줌.
- 글쓰기 모델 예제(대표적)
  - class Post:  
    id = IntegerField()  
    title = CharField()  
    author = CharField()  
    context = TextField()  

# Django 프로젝트 만들기

Django 구조
![image](https://user-images.githubusercontent.com/102156247/170486962-92bc99a9-f923-4dbf-a4cc-378cdcb6fed5.png)

중요 포인트
- settings.py
  - INSTALLED_APPS - 장고에 설치 된 앱들
  - MIDDLEWARE - 사용자 요청/응답 사이에서 작동하는 시스템들
  - TEMPLATES - 나의 html파일을 자동으로 인식
  - DATABASES - 내가 사용할 데이터베이스 연동 설정
  - AUTH_PASSWORD_VALIDATORS - 패스워드 보안 수준 검증
  - LANGUAGE_CODE - 화면에 어떤 언어를 보여줄것인지
  - TIME_ZONE - 우리가 어떤 시간에 있는지

- urls.py
  - from django.contrib import admin  
    from django.urls import path

    urlpatterns = [  
       path('admin/', admin.site.urls),  
    ]


