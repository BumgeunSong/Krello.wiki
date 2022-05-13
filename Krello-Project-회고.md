# Krello 프로젝트에서 배운 것


## 1. 단위 테스트 


### 1-1. 단위 테스트의 기초 (@Eddy)

**의사결정**
- 모든 객체의 퍼블릭 인터페이스에 대해서 테스트를 작성한다.
- 테스트 커버리지를 확인하고, 빈 곳에 대한 테스트를 작성한다.
- Github Actions로 테스트를 자동화한다.
- XCTestCase 객체는 테스트하는 객체마다 하나씩 작성한다. ( `~~Tests` )
- 테스트 메서드 이름은 `test_테스트 오퍼레이션(메서드)_테스트할 상황_기대하는 결과`
- 조건문 + XCTFail 대신 적절한 Assert 문을 사용한다.
- Given, When, Then 구조로 테스트를 구조화한다.
- Side Effect를 막기 위해 Setup과 TearDown을 활용하고, 테스트에 필요한 객체는 implicit unwrapped optional로 선언한다.
- Application Launch 시 AppDelegate를 바꿔치기한다.

[🔗 iOS 단위 테스트](https://bumgeunsong.notion.site/iOS-Unit-testing-by-Example-d2b5fb9bdd014fc9b131e15a1f4e12b0)

**의사결정의 근거**

- 


**배운 점**

- 



### 1-2. 네트워크 통신 테스트 (@Kai)

**의사결정**

- 

**의사결정의 근거**

- 

**배운 점**

- 


### 1-3. 뷰 관련 메서드 테스트 (@Rosa)

**의사결정**

- 

**의사결정의 근거**

- 

**배운 점**

- 


## 2. 코드로 뷰 구현하기

### 1-1. View와 ViewController의 결합도 낮추기 (@Rosa)

**의사결정**

- 

**의사결정의 근거**

- 

**배운 점**

- 



### 1-2. SwiftUI Preview (@Eddy)

**의사결정**

- 

**의사결정의 근거**

- 

**배운 점**

- 


### 1-3. Layout 헬퍼 함수 & 타입 구현 (@Eddy)
- Layout Anchor를 enum으로 구현해서 layout code 줄이기
- 왜 사용했는지

**의사결정**

- 

**의사결정의 근거**

- 

**배운 점**

- 


### 1-4. Compositional Layout 사용하기 (@Kai)
- 섹션, 그룹, 아이템 개념
- 가로 스크롤 centered 구현 어떻게 했는지

**의사결정**

- 

**의사결정의 근거**

- 

**배운 점**

- 


### 1-5. Drag & Drop API 사용하기 (@Eddy)

**의사결정**

- 

**의사결정의 근거**

- 

**배운 점**

- 


## 3. Firebase 벡엔드 사용하기

### 3-1. FireAuth, FireStore, Firebase real-time 개념 & 역할 & 선택 이유

**의사결정**

- 

**의사결정의 근거**

- 

**배운 점**

- 


### 3-2. Firestore DB 구조 설계하기

**의사결정**

- 

**의사결정의 근거**

- 

**배운 점**

- 




