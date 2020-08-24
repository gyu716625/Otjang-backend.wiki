<details>
<summary>Day 5 - 2020/07/20 (월)</summary>
<div markdown="1">

## Day 5
- Topic 
  - commit template 설정
  - pr template 설정
  - eslint 설정

### Front-end
- Done

- To Do 
  - Signin, Signup, Main 화면 구성

- Issue

### Back-end
- Done 
  - Model 작성 
  - Migration 구성
  - Controllers 기본 구성 

- To Do 

- Issue

</div>
</details>

***

<details>
<summary>Day 6 - 2020/07/21 (화)</summary>
<div markdown="1">

## Day 6 
- Topic 

### Front-end
- Done
  - 경원: 리덕스 기본 코드 적용  

- To Do 
  - 희주: 로고 화면 
  - 경원: 아이템 추가 화면 

- Issue
  - 희주: 리액트 네이티브 개발환경 셋업이 지체되어서 오늘부터 코드 작성 시작합니다. 

### Back-end
- Done 

- To Do 
  - 나린: 토큰 인증(프레임워크 사용 여부 고려 중)
  - 라희: 클라이언트에서 S3로 바로 이미지를 업로드하고 응답으로 이미지 url을 받을 수 있도록 연결(서버 부담을 줄일 수 있음)

- Issue
  - 라희: 클라이언트에서 URL(S3 업로드)로 이미지를 보낼 때, 폼 데이터 형식으로 보내야 합니다. (아래 사진 참고)
![](https://images.velog.io/images/jheeju/post/b14009c8-9104-44e3-945a-7e09849b7f16/%EC%8A%A4%ED%81%AC%EB%A6%B0%EC%83%B7,%202020-07-20%2023-07-31.png)

</div>
</details>

***

<details>
<summary>Day 7 - 2020/07/22 (수)</summary>
<div markdown="1">

## Day 7 
- Topic  
  - 메인 화면에서 아이템 추가 시, 옷장/신발장/장신구함 화면 내에서 아이템 추가 시 화면이 달라지는 것을 고려하지 못해서 수정이 필요합니다. 첫번째 경우 Category(Clothing/Shoes/BacAcc)가 선택 항목에서 Type 이전에 추가되어야 함 - 수정 반영하고 추후 tab 형태로 리팩토링 하기로 결정
  - splash screen 배치 (처음 또는 로그인 후) - 처음에 배치하고 로그인 후 로딩 아이콘 추가하기로 결정 

### Front-end
- Done

- To Do 
  - 희주: 로고 화면(임시 이미지), React-Redux 학습, 로그인/회원가입 화면 구현   
  - 경원: 아이템 추가 화면 구현 중(항목 선택 시 바로 스토리지에 반영되도록 구현, 날짜 선택 창 구현 중)

- Issue
  
### Back-end
- Done
  - 나린: 유저 데이터 처리 로직 작성 완료 

- To Do
  - 라희: 아이템 테이블 associate 작업 중 

- Issue
  - 나린: 로그아웃 시 토큰을 클라이언트에서 삭제해야 합니다. </br>
         passport는 소셜 로그인 시 도입 고려하기로 했습니다. 
  - 라희: API 문서, Add Item request 항목에 user_id 추가하겠습니다. 
</div>
</details>

***

<details>
<summary>Day 8 - 2020/07/23 (목)</summary>
<div markdown="1">

## Day 8 
- Topic
  -  Item 관리에 Async storage 도입 보류(리덕스로 대체 가능) - 보류하고 로그인, 회원가입에만 적용 
### Front-end
- Done
  - 경원: AddItem 구현 완료 

- To Do
  - 희주: 로그인, 회원가입에 Async Storage 도입, splash screen 보류, EditItem 시작하기 
  - 경원: 리덕스 스토어의 데이터를 Main 컴포넌트에 렌더하기  

- Issue
  - 희주: splash screen 오늘까지 구현 안 되면 보류하겠습니다. 
### Back-end
- Done 
  - 2차 배포 완료  

- To Do
  - API 문서 보완
  - 나린: get 요청 처리 로직 구현하기(View 작업)
  - 라희: migration, associate 작업 중 

- Issue
  - API 문서 item request에 season항목 추가, buyDate 항목 string -> number로 수정합니다. 

</div>
</details>

***

<details>
<summary>Day 9 - 2020/07/24 (금)</summary>
<div markdown="1">

## Day 9 
- Topic 

### Front-end
- Done 
  - 스플래쉬 스크린, 로그인, 회원가입, 메인(longpress 구현), 아이템 추가

- To Do
  - 희주: 아이템 편집 완료하기, 아이템 정보 구현하기
  - 경원: 차트 라이브러리 알아보기 

- Issue

### Back-end
- Done 
  - 비밀번호 암호화, migration 완료 

- To Do
  - 라희, 나린: DB INSERT 문제 해결하고 VIEW 작업 마무리 하기 (클라이언트에서 아이템 데이터 테스트 할 수 있도록)

- Issue

</div>
</details>

***

<details>
<summary>Day 10 - 2020/07/27 (월)</summary>
<div markdown="1">

## Day 10
- Topic 

### Front-end
- Done 
  - 희주: 아이템 편집, 아이템 정보 구현 완료 
  - 경원: victory-native로 그래프 구현 완료 


- To Do
  - 희주: 옷장/신발장/장신구함 화면 구현 중 
  - 경원: 사용자 정보 화면 구현 중, 서버 테스트 

- Issue

### Back-end
- Done 
  - 나린: View 테이블 작업 완료(pivot 활용), get 요청 처리 로직 완료
  - 라희: 리액트 네이티브, 리덕스 학습 시작    

- To Do
  - 나린: 사용자 정보 테이블 보완 이후에 3차 배포
  - 라희: 리액트 네이티브, 리덕스 학습 

- Issue

</div>
</details>

***

<details>
<summary>Day 11 - 2020/07/28 (화)</summary>
<div markdown="1">

## Day 11
- Topic 

### Front-end
- Done 
  - 경원: 리덕스 thunk로 아이템 추가, 수정, 삭제 데이터 서버에 전송하는 로직 작성 
  - 희주: 아이템 추가 화면에서 type 구분하고, Chip 적용 

- To Do
  - 경원: 서버 테스트, 필요 시 로직 보완 
  - 희주: 아이템 추가 화면의 type 상태를 상단 탭에 적용 

- Issue
  - 희주: type 더 세분화 하기 advanced로 고려 

### Back-end
- Done 
  - 나린: 회원 탈퇴 기능 구현 
  - 라희: 리덕스 학습 

- To Do
  - 나린: bare minimum이 마무리 되어 토큰 관련 보완할 사항 알아보기 
  - 라희: 리덕스 학습 

- Issue

</div>
</details>

***

<details>
<summary>Day 12 - 2020/07/29 (수)</summary>
<div markdown="1">

## Day 12
- Topic 
  - More 컴포넌트에만 AddItem 버튼 나타나지 않게 하는 좋은 방법 - 상태 관리로 고려해보기 

### Front-end
- Done 
  - 희주: 상단탭 구현 완료, More 화면 구현 완료
  - 경원: 서버 요청 로직 구현 및 서버 테스트 완료 

- To Do
  - 희주: 사용자 정보 화면 구현 중 
  - 경원: 통계 보완(타입 추가) 

- Issue

### Back-end
- Done 
  - 나린: API 문서 보완 완료
  - 라희: 리덕스 학습 

- To Do
  - 나린: PM2 구동에 문제 있어서 해결 중, passport로 보완 시도 중(리팩토링)
  - 라희: 클라이언트 코드 파악하고 태스크 정하기 

- Issue

</div>
</details>

***

<details>
<summary>Day 13 - 2020/07/30 (목)</summary>
<div markdown="1">

## Day 13
- Topic 

### Front-end
- Done 
  - 희주: 나의 정보 페이지 구현 중, AsyncStorage 수정 중 
  - 경원: More에 아이템 추가 버튼 제거 완료, 계절버튼 chip으로 변경, 통계에 type 항목 추가, 통계를 위한 dummy data를 실제 데이터로 리팩토링 

- To Do
  - 희주: 나의 정보 페이지에서 AsyncStorage로 사용자 이메일 주소 출력하고, 총 아이템 개수 출력하기 
  - 경원: AddItem에서 type선택 보완, 구매 년도/월을 하나의 모달창에서 선택할 수 있도록 변경하기 

- Issue

### Back-end
- Done 
  - 라희: 리액트 네이티브 개발환경 구축, 에러 해결 
  - 나린: 트랜잭션 적용, PM2 에러 해결되어 구동 시작

- To Do
  - 라희: 에러 해결하고 코드 작성 시작하기 
  - 나린: bare minimum 완료되어 리팩토링 적용해서 재배포하기, Advanced 기능 탐색 

- Issue
  - 안드로이드 스튜디오 구동에 문제 있어서 해결 중(우분투) 

</div>
</details>

***

<details>
<summary>Day 14 - 2020/07/31 (금)</summary>
<div markdown="1">

## Day 14
- Topic 

### Front-end
- Done 
  - 희주: MyInfo 화면에 이메일, 전체 아이템/ 개별 아이템 개수 출력, 비밀번호 변경, 회원탈퇴 버튼 추가 완료 
  - 경원:  AddItem에서 type선택 변경 완료, 구매 년도/월을 하나의 모달창에서 선택할 수 있도록 변경 완료, ItemInfo 에서 아이템 개수 출력 변경 완료 

- To Do
  - 희주: 비밀번호 변경, 회원 탈퇴 구현하기, 스플래쉬 스크린 이미지 변경하기
  - 경원: EditItem에서 카테고리 수정 시 삭제되지 않는 버그 보완하기  

- Issue

### Back-end
- Done 
  - 나린: 소셜로그인 구현 방법 탐색  
  - 라희: 리액트 네이티브 개발환경 세팅 완료

- To Do
  - 나린: 스프링부트 테스트, get 요청 응답에서 joinDate 제거 
  - 라희: 전체 코드 파악, 세탁기호정보 화면 구현 하기 

- Issue

</div>
</details>

***

<details>
<summary>Day 15 - 2020/08/03 (월)</summary>
<div markdown="1">

## Day 15
- Topic 
  - Sprint 4 태스트 카드 정하기 (완료)

### Front-end
- Done 
  - 희주: 비밀번호 변경, 회원 탈퇴, 스플래쉬 스크린 이미지 변경 완료 
  - 경원: 카테고리 디자인 변경, 로그인 하고 나면 뒤로가기로 접근할 수 없도록 변경, 아이템 수정 후 수정하기 전 페이지로 이동하도록 변경, 로그인 시 이메일 형식 적용
  - 라희: 클라이언트 코드 파악 완료, More - LaundrySymbol 연결 

- To Do
  - 희주: 태스크 카드 작성, 타입 추가
  - 경원: 이미지 S3에 업로드 하기  
  - 라희: 세탁표시기호 화면 구현하기 

- Issue

### Back-end
- Done 
  - 나린: 회원 탈퇴하면 DB에서 정보 삭제(migration 조정), get 요청 응답에서 joinDate 제거 완료

- To Do
  - 나린: 암호화 키, jwt 키 발급 받아서 보안 강화 후 서버 재배포, 소셜 로그인 

- Issue

</div>
</details>

***

<details>
<summary>Day 16 - 2020/08/04 (화)</summary>
<div markdown="1">

## Day 16
- Topic 
  - 화~ 수 기능 구현 마무리 하면서 UI 조사(내일 공유), 목요일부터 UI 검토

### Front-end
- Done 
  - 희주: 타입 추가 완료
  - 경원: S3로 이미지 업로드하기 완료 
  - 라희: 세탁 기호 완료 

- To Do
  - 희주: 스와이프 기능 구현 중 
  - 경원: 코드 검토 
  - 라희: 자동 로그인 구현

- Issue

### Back-end
- Done 
  - 나린: 재배포 완료   

- To Do
  - 나린: passport 세션 없이 사용하는 방법 탐색  

- Issue

</div>
</details>

***

<details>
<summary>Day 17 - 2020/08/05 (수)</summary>
<div markdown="1">

## Day 17
- Topic 


### Front-end
- Done 
  - 희주: More 화면에 Dev Info 모달창으로 구현(기술 스택, 라이브러리 구분)
  - 경원: 통계에 새로운 타입 추가 
  - 라희: 자동 로그인 구현 

- To Do
  - 희주: Dev Info 마무리, 소셜 로그인 구현, 스플래쉬 스크린/아이콘 디자인 고르기 
  - 경원: 코드 정리, 리팩토링
  - 라희: 자동 로그인 보완, 세탁표시기호 UI 조정 

- Issue

### Back-end
- Done 
  - 나린: 소셜 로그인 구현 

- To Do
  - 나린: 소셜 로그인 응답에 토큰 전달되는지 확인

- Issue

</div>
</details>

***

<details>
<summary>Day 18 - 2020/08/06 (목)</summary>
<div markdown="1">

## Day 18
- Topic 
  - 

### Front-end
- Done 
  - 라희: 자동로그인 구현 완료
  - 경원: 코드 리팩토링, 통계 버그 처리, 탭네이게이터 색상 변경 테스트, Loading 라이브러리 테스트 
  - 희주: Dev Info 구현, 로고 디자인 시안 선정 

- To Do
  - 라희: 세탁표시기호 화면 재구성 중 
  - 경원: Loading 화면 이미지로 구현하기 
  - 희주: 소셜 로그인 구현하기 

- Issue
  - Promise warning 
  - 전체 디자인 적용, 폰트 결정 등 내일 논의하기 

### Back-end
- Done 
  - 나린: 소셜 로그인 구현(응답에 이메일, 유저id, token 포함), 리팩토링 

- To Do
  - 나린: 변경사항 반영하여 재배포 

- Issue

</div>
</details>

***

<details>
<summary>Day 19 - 2020/08/07 (금)</summary>
<div markdown="1">

## Day 19
- Topic 
  - 

### Front-end
- Done 
  - 희주: 
  - 경원: Loading 화면 추가
  - 라희: 세탁표시기호 

- To Do
  - 희주: 소셜 로그인 구현하기
  - 라희: 세탁표시기호 모달 구현 
  
- Issue


### Back-end
- Done 


- To Do


- Issue

</div>
</details>








