## 1. 프로젝트 계획
- Must to have(핵심 기능)
    - 회원 가입 / 로그인 / 로그아웃
    - 회원 정보 조회 / 수정
    - 날짜 선택, 상품 선택 후 장바구니 담기
    - 장바구니 확인
    - 장바구니 수정(삭제, 수량 변경, 초기화)
    - 장바구니에서 주문 페이지로 이동
    - 주문 페이지에서 결제
    - 주문 조회

- Good to have(부가 기능)
    - 비회원 장바구니 담기, 상품 주문, 주문 조회(비회원 로그인)
    - 날짜 별로 장바구니 담기(현재는 마지막 선택 날짜로 덮어씌워짐)
    - 홈 화면에서 메뉴 수량 조절 기능 구현
    - 각 메뉴 상세 화면 : 홈 화면 메뉴 클릭 시 상세 화면으로 이동
    - 아이디 / 비밀번호 찾기
    - OAuth 로그인(네이버, 카카오)

- Nice to have(확장 기능)
    - 세트 메뉴
    - 고객 센터
    - 결제 버튼 클릭 시 결제 기능 구현
    - 관리자/일반 유저 로그인 분류
        - 공지사항
        - 자주하는 질문
    - 1:1 문의
    - 자동 로그인 / 아이디 저장

<br/>

## 2. API 정의

- UserController
  - 회원 가입 (POST)
    - /auth/signUpProc
  - 로그인 요청 (POST)
    - /auth/signInProc
  - 토큰 재발급 요청 (POST)
    - /auth/refreshToken
  - 회원 정보 조회 (GET)
    - /user/myPage
  - 회원 정보 수정 페이지 조회 (GET)
    - /user/profile/update
  - 회원 정보 수정 (PUT)
    - /user/profile/update
- ProductController
  - 홈 상품 리스트 조회 (GET)
    - /
  - 장바구니 담기 (POST)
    - /cart
  - 장바구니 조회 (GET)
    - /cart
  - 장바구니 상품 수량 추가 (PUT)
    - /cart/product/plus/${productSeq}
  - 장바구니 상품 수량 차감 (PUT)
    - /cart/product/minus/${productSeq}
  - 장바구니 상품 개별 삭제 (DEL)
    - /cart/delete/${cartSeq}
  - 장바구니 초기화 (DEL)
    - /cart/deleteAll
  - 주문 페이지 조회 (GET)
    - /order
  - 결제(주문 처리) (POST)
    - /order/pay

<br/>

## 3. ERD

![ERD](https://user-images.githubusercontent.com/62868465/158101987-ca0fb5a1-5327-4ea9-85e0-6e6373696ebd.png)

