# 개요
본 문서는 제주 테크노 파크의 지역주도형 과학기술 R&D사업으로 주식회사 링커버스에서 기술 개발한 손톱 및 손 데이터 이미지 NFT 화 및 거래 마켓플레이스에 대한 이용자 및 테스트 가이드입니다.

# 기능설명
## 유저인증
### 1. 회원가입
> (1) 메인페이지 상단 로그인하기 버튼을 클릭합니다.
![image](https://user-images.githubusercontent.com/90954655/193968998-d67e3bca-e00f-42bd-907f-9e5550b7f599.png)

> (2) 로그인 화면 하단의 회원가입하기 버튼을 클릭합니다.
![image](https://user-images.githubusercontent.com/90954655/193969037-f128fc01-cc24-429f-9e2a-09e997a7f4da.png)

> (3) 이름, 이메일, 패스워드, 패스워드 확인을 작성하고 회원가입 버튼을 누릅니다.
![image](https://user-images.githubusercontent.com/90954655/193969052-0b492474-0d81-47d2-9349-577b097a39ff.png)
(실제 서비스하는 이메일 주소가 아니어도 회원가입하여 테스트할 수 있습니다.)


### 2. 로그인
> (1) 메인페이지 상단 로그인하기 버튼을 클릭합니다.
![image](https://user-images.githubusercontent.com/90954655/193968980-fba798b1-94ae-4760-bc04-314ade63701e.png)

> (2) 회원가입 된 이메일, 패스워드를 입력하고 로그인 버튼을 누릅니다.
![image](https://user-images.githubusercontent.com/90954655/193968938-43f7313f-e415-468b-b528-2f04d4015c26.png)

## NFT 관련기능
### 1. NFT 생성(Mint)
> (1) 로그인을 하고, 메타마스크를 실행하여 로그인합니다.([메타마스크 사용 가이드 참조](https://github.com/linkerverse/nft_marketplace/wiki/%EB%A9%94%ED%83%80%EB%A7%88%EC%8A%A4%ED%81%AC-%EC%84%A4%EC%B9%98-%EB%B0%8F-%EC%9D%B4%EC%9A%A9-%EA%B0%80%EC%9D%B4%EB%93%9C))
![image](https://user-images.githubusercontent.com/90954655/193976781-961b907d-41ca-4bb9-b42c-68d473c5e289.png)
![image](https://user-images.githubusercontent.com/90954655/193976800-b9ffbd36-900d-4905-b651-544b7c10b855.png)

> (2) 페이지 상단 Mint 버튼을 클릭합니다.
![image](https://user-images.githubusercontent.com/90954655/193976673-2cee4cd7-25bf-40e1-a414-6fb4b3b04d52.png)

> (3) NFT로 만들고자 하는 데이터를 선택합니다. (1-2. NFT 생성을 위한 임시 데이터 생성 참고)
![image](https://user-images.githubusercontent.com/90954655/193976842-9d6a6f40-ec1e-45da-880f-a2660d53b153.png)

> (4) NFT 생성 버튼을 클릭합니다.
![image](https://user-images.githubusercontent.com/90954655/193976963-b78cff14-caf7-41de-bb20-e6e13878e8ad.png)

> (5) 대기 화면에서 잠시 기다립니다.
![image](https://user-images.githubusercontent.com/90954655/193977046-f76209e9-b7e7-493a-9cd4-efd4b1abd8d8.png)

> (6) MetaMask 창을 통해 NFT 생성 및 요금 지불을 진행합니다.
![image](https://user-images.githubusercontent.com/90954655/193977107-84fdd341-f9c6-4134-9ca2-d08dff3bdb7e.png)

> (7) 잠시 기다리면, NFT로 저장한 데이터 카드를 확인할 수 있습니다.
![image](https://user-images.githubusercontent.com/90954655/193977208-32e3bc52-23c5-4dd7-ac77-026c1442dfa9.png)
![image](https://user-images.githubusercontent.com/90954655/193977219-b5282923-96ad-436e-a2ca-740693ccee2d.png)

### 1-2. NFT 생성을 위한 임시 데이터 생성
테스트 페이지에서는 NFT 생성을 위해서 임시 데이터가 필요로 합니다. 기존 서비스에서 누적한 데이터로 치환하여 사용할 수 있습니다.

> (1) 로그인을 상태에서 메인페이지 중앙에 검사결과 생성하기 버튼을 클릭합니다.
![image](https://user-images.githubusercontent.com/90954655/193977452-b650d769-397c-40f4-aa65-92bdd811ebb8.png)

> (2) 검사결과 생성 완료 창이 나오면, 확인을 누릅니다.
![image](https://user-images.githubusercontent.com/90954655/193977497-77dfb253-f8c4-49e7-b0e1-40502b4bb5cf.png)

> (3) 해당 임시 데이터는 NFT 생성 페이지(Mint)에서 확인 가능합니다.
<img width="794" alt="image" src="https://user-images.githubusercontent.com/90954655/193977596-bbf7dfc4-e5d3-4a7a-8ccf-1ab9f8f68a41.png">

### 2. NFT 보유목록 확인 및 판매등록

> (1) 페이지 상단의 My Page 버튼을 클릭합니다.
<img width="735" alt="image" src="https://user-images.githubusercontent.com/90954655/209514695-b0909d14-9cfe-46e8-be09-ae86daf8ccec.png">

> (2) 연결 되어있는 메타마스크 계정이 보유한 NFT 목록을 페이지에서 확인할 수 있습니다.
<img width="788" alt="image" src="https://user-images.githubusercontent.com/90954655/209514939-df04a4db-7a81-4440-b276-91cb03bce9b9.png">

> (3) Sale Status가 True 상태일 때 판매등록이 가능합니다. False 상태일 경우 Approve를 눌러 거래 권한을 부여해야 합니다.
<img width="770" alt="image" src="https://user-images.githubusercontent.com/90954655/209515206-7e923ab9-eea8-454c-b94d-2a49e9a85373.png">
<img width="353" alt="image" src="https://user-images.githubusercontent.com/90954655/209515329-49ec4a4e-d83f-406c-b3fc-4936e7537b07.png">
<img width="784" alt="image" src="https://user-images.githubusercontent.com/90954655/209515435-f2d145f3-73e4-4d66-a46a-838e5e51f35e.png">

> (4) 원하는 판매금액을 작성하고 판매버튼을 누르면, 소정의 가스비를 지출하여 판매등록을 할 수 있습니다.
<img width="774" alt="image" src="https://user-images.githubusercontent.com/90954655/209515645-8af9d688-1a98-4d10-b243-9d5c12ec7d29.png">
<img width="766" alt="image" src="https://user-images.githubusercontent.com/90954655/209515770-f9ac6a57-d381-4536-8235-6f126be12864.png">

### 3. 판매 중인 NFT 목록 확인 및 구매

> (1) 페이지 상단의 Sale Page 버튼을 클릭합니다.
<img width="670" alt="image" src="https://user-images.githubusercontent.com/90954655/209516542-2cb285ed-00fe-492b-b121-2b7e3d0cedc4.png">

> (2) 현재 네트워크에 판매등록 되어있는 NFT 목록을 페이지에서 확인할 수 있습니다.
<img width="696" alt="image" src="https://user-images.githubusercontent.com/90954655/209517060-8352c498-ea85-4b9a-8eae-fcddbea99964.png">

> (3) 각 카드에는 가격과 구매버튼이 있습니다. 단, 본인이 판매등록한 카드는 구매할 수 없습니다.
<img width="745" alt="image" src="https://user-images.githubusercontent.com/90954655/209517033-6b3a2ec1-3063-4cd6-88c8-6b987473e9c2.png">

> (4) 구매한 카드는 My Page에서 확인할 수 있으며, 해당 NFT를 다시 판매할 수도 있습니다.
<img width="728" alt="image" src="https://user-images.githubusercontent.com/90954655/209517389-10548931-57a9-458b-8612-723eb6ea548c.png">
<img width="816" alt="image" src="https://user-images.githubusercontent.com/90954655/209517455-1f48f964-3478-454b-ad93-5c59efd6b00c.png">
