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
<br>

4. postman을 따라서 api를 실행해봅니다.(예시입니다)  
https://documenter.getpostman.com/view/16450899/2s7YtTEuaX

<br>
<br>

