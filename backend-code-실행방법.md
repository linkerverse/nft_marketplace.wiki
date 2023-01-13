## Python 3.9.13 을 기준으로 코드를 작성하였습니다.

<br>

1. pip3이 설치되어 있는지 확인합니다.

```
pip3 
```

pip3이 설치되어있지 않다면, 아래와 같이 따라합니다.

```
python3 get-pip.py
```

다시 pip3 설치를 확인합니다.
```
pip3
```

그리고 pip 업그레이드를 해줍니다.

```
pip install --upgrade pip
```

<br>
<br>

2. 설치된 패키지를 따라서 모두 설치해줍니다.

```
pip install -r requirement.txt
```

<br>
<br>

3. Database를 선택해줍니다.
이 프로젝트는 mac m1 그리고 mysql를 사용했습니다.

mac m1 기준으로 homebrew가 설치되어있다고 가정하겠습니다.
우선 mysql을 설치해줍니다.


```
brew install mysql
```

mysql을 실행부터 해줍니다.


```
mysql.server start 
```

mysql로 접속합니다. 만약 mysql 설치할 때, 비밀번호를 입력하셨다면 비밀번호를 입력하셔야합니다.

```
mysql -u root -p
```

database 생성을 해줍니다.

```
create database 'name' character set utf8mb4 collate utf8mb4_general_ci;
```

<br>

4. django secrets.json file과 db_settings.py 에 값을 입력하세요.

```
# secrets.json
{
    "SECRET_KEY":"example11111", # 예시입니다.
    "REFRESH_TOKEN_SECRET" : "example22222" # 예시입니다.
}

# db_settings.py

LV_MYSQL = {
    'default': {
        'ENGINE': 'django.db.backends.mysql', 
        'NAME': '', # 3번의 create database name
        'USER': '', # default값은 root, 그 외에는 개인적으로 설정한 pc username
        'PASSWORD': '', # default값은 빈값, 그 외에는 개인적으로 설정한 pc password
        'HOST': '127.0.0.1', 
        'PORT': '3306', 
        'OPTIONS': {
            'init_command': "SET sql_mode='STRICT_TRANS_TABLES'",
            # 'sql_mode': 'traditional',
        }
    }
}
```
<br>

5. DB migration 작업

backend 디렉토리에 들어가서 명령어로 생성한 데이터베이스에 마이그레이션 작업 실행
```
python manage.py migrate 
```

<br>

6. local pc ip 주소 알기

- mac 기준입니다. 아래의 ip 값을 리액트 코드에 삽입하셔야합니다.

```
ipconfig getifaddr en0
```

<br>

7. Django 서버 실행하시면 됩니다.

```
python manage.py runserver
```

<br>

8. 이제 리액트를 실행시키시고 테스트를 실행합니다.

<br>

9. postman을 따라서 api를 실행해봅니다.(예시입니다)  
https://documenter.getpostman.com/view/16450899/2s7YtTEuaX

<br>
<br>

