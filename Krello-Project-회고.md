# Krello 프로젝트에서 배운 것


## 1. 단위 테스트 


### 1-1. 단위 테스트의 우선순위 높이기

**의사결정**
- Unit test를 이번 프로젝트의 우선 목표 중 하나로 잡았다.
  - Unit test 작성을 의무로 하고, Github action으로 테스트를 자동화했다.
- Unit Test를 잘하기 위해서 [여러 규칙](https://github.com/BumgeunSong/Krello/wiki/Krello-%ED%94%84%EB%A1%9C%EC%A0%9D%ED%8A%B8-%EB%8B%A8%EC%9C%84-%ED%85%8C%EC%8A%A4%ED%8A%B8-%EA%B7%9C%EC%B9%99)을 팀원들과 합의했다.



**의사결정을 한 이유**

- 이전에 아무 테스트도 없었던 MVC 앱을 MVVM으로 리팩토링하면서 시간과 비용이 너무 많이 들었고, 테스트가 얼마나 중요한지 느꼈다.
- '빠르게 가려면 제대로 가야한다는' 말에 매우 공감이 되었다.
- 테스트를 잘 작성하려고 하다보니, 결합도를 낮추는 객체 지향 설계에 대해서도 많이 배울 수 있다는 생각이 들었다.
- 리팩터링에 대한 연습도 주요 목표 중 하나였기 때문에, 필수라고 생각했다.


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
- 네트워크 통신 Layer 를 Testable 하게 구현한다. 
- Dummy response 를 작성하여 네트워크 응답에따라 구현될 로직을 테스트한다.    

**의사결정의 근거**
- 네트워크 통신 Layer 를 Testable 하게 만듦으로써 다른 객체와의 의존성을 낮출수있다.
- Test 코드를 작성함으로 프로젝트를 일부러 실행하여 해당 네트워크 로직이 예상한대로 실행되는지 확인하는 상황을 피할수 있다.  

**배운 점**
- 테스트 에 관해 공부하면서 테스트는 총 3가지 계층 구조로 이루어져 있다는것을 알았다. 
### 1. Unit Test 
- 하나의 객체가 가지고 있는 함수를 테스트 한다
- 각 unit test 는 input 에 의한 결과가 예상한 값이 맞는지 체크한다. 
- 자주 실행되고, 테스트 시간은 대게 `miliseconds` 단위로 걸린다.

### 2. Integration Test 
- 서로 다른 시스템들의 상호작용이 잘 이루어 지는지 테스트한다. 
- 앱이 외부 API 와 통신이 잘이루어 지는지 테스트하는것도 Integration Test 에 포함한다. 

### 3. UITest 
- 앱과 사용자의 상호작용이 잘이루어 지고 있는지 테스트 한다. 

-----
- 내가 지금까지 네트워크 테스트는 서버에 API 요청한뒤 예상한 값이 응답해오는지 체크하는 테스트를 진행했었다. 
- 네트워크 로직을 Unit Test 하게 하려면 어떻게 해야할지 고민해보고 아래와 같이 구현하였다. 
  
- 프로젝트 에서 네트워크 Layer 안에 있는 객체들을 아래와 같이 부르기로 하였다.
  - 서버와 직접 통신하는 로직을 가지고 클래스 = Service
  - 통신 응답을 받아 요구사항에 맞게 로직을 처리해주는 클래스 = Manager

  - Manager 안에 `authenticationEngine` 이라는 프로퍼티를 선언하고, 이는 `AuthenticationService` 타입으로 선언해준다.
```swift
class AuthenticationManager {
    // AuthenticatableEngine 을 만들면서 Testable 한 AuthenticationManager 을 구현할수 있게됨.
    private let authenticationEngine: AuthenticationService

    network Methods..
}
```
  - `AuthenticationService` 은 프로토콜로, 실제 API 호출 함수들을 가지고 있다. 

```swift
protocol AuthenticationService {
    func registerUser(info: AuthenticationInfo, completion : @escaping  (Result<AuthDataResult, AuthErrorCode>) -> Void)
    func login(info: AuthenticationInfo, completion : @escaping  (Result<AuthDataResult, AuthErrorCode>) -> Void)
    func resignUser(completion : @escaping  (Result<Bool, AuthErrorCode>) -> Void)
}
```

  - `AuthenticationServiceMock` 에 원하는 서버에서 올 응답을 미리 각 메소드에 구현해놓는다. 

```swift
//AuthenticationServiceMock
private class AuthenticationServiceMock: AuthenticationService {

    func registerUser(info: AuthenticationInfo, completion: @escaping (Result<AuthDataResult, AuthErrorCode>) -> Void) {
        let errorCode: AuthErrorCode = AuthErrorCode(.emailAlreadyInUse)
        completion(.failure(errorCode))
    }

    func login(info: AuthenticationInfo, completion: @escaping (Result<AuthDataResult, AuthErrorCode>) -> Void) {
        let errorCode: AuthErrorCode = AuthErrorCode(.wrongPassword)
        completion(.failure(errorCode))
    }

    func resignUser(completion: @escaping (Result<Bool, AuthErrorCode>) -> Void) {
        let errorCode: AuthErrorCode = AuthErrorCode(.nullUser)
        completion(.failure(errorCode))
    }

}
```
이렇게 해주면 `Manager` 은 `AuthenticationServiceMock` 을 자신의 `authenticationEngine` 프로퍼티 에 이니셜라이져를 통해 주입시켜줄수 있게되고, Unit test 에서 가짜 API 호출 응답을 `completion` 클로저에 넘겨줄수 있게된다. 
따라서 `Manager` 에 구현되어 있는 로직을 서버와의 통신 없이 테스트를 할수 있게된다. 


### 1-3. 뷰 관련 메서드 테스트 (@Rosa)

**의사결정**

- 

**의사결정의 근거**

- 

**배운 점**

- 


## 2. 뷰 구현과 테스트
@Eddy

### 1-1. View를 코드로 작성하기

**의사결정**
- 이번 프로젝트에서는 View를 코드로 작성하기로 했다.
- SwiftUI Preview를 도입해 Code 기반 뷰의 단점을 보완하기로 했다.

**그 이유**
- 코드로 만든 뷰는 의존성 주입이 Storyboard보다 조금 더 편리하다. 단위 테스트를 철저하게 하기로 결정했기 때문에, 중요한 부분이었다.
- 코드로 만든 뷰는 코드를 리뷰하고 머지하기가 쉽다. PR을 통해 서로 코드 리뷰를 하기로 결정했기 때문에 이 부분도 장점이었다.

**배운 점**
- 코드로 만든 뷰는 분명한 단점들도 존재한다.
  - Storyboard보다 직관적이지 않고, 익숙하지 않을 경우 시간이 더 오래 걸린다.
  - 휴먼 에러도 많이 개입되는 경향이 있다. (autoResize 설정 등)
- 생각보다 View Code를 이해하고 리뷰하는 것이 어렵다.
  - Code-based View가 코드 리뷰에 더 좋을 것 같았는데, 막상 크게 느끼지 못했다. 
  - 코드 자체를 가독성 있게 구성하려는 노력이 없으면 코드를 봐도 View Hierarchy를 이해하기 쉽지 않다.
  - 별도의 헬퍼 함수를 만들거나, View 코드를 구조화하는 규칙을 만들거나, 외부 라이브러리를 통해서 중복을 줄이고 코드를 봐도 뷰가 이해될 수 있게 별도의 노력이 꼭 필요하다고 느꼈다.
  - 관련해서 [이 글](https://pedroalvarez-29395.medium.com/view-code-em-ios-a-control-framework-to-eliminate-interface-builders-449fa1884958)을 봤는데 이 노하우를 따라서 리팩토링 시도해봐야겠다.
- SwiftUI 프리뷰도 도움은 되지만 완벽하지 않다.
  - 확실히 도움이 되지만, 프리뷰 렌더링을 하는데 이유를 알 수 없는 자잘한 에러를 많이 일으켰다.


### 1-2. Compositional Layout 사용하기 (@Kai)

**의사결정**
- Board View 는 하나의 Collection View 로 이루어져있고 `todo`, `inProgress`, `done` Task 들을 보여주는 화면이다.
- Collection view 의 Cell 하나하나에 task 를 보여줄 `tableView` 가 들어가 있고, Collection View 의 layOut 을 통해 Cell, Header, Footer 를 설정해 주어야한다.
- 이 요구사항을 충족해줄 `layout` 을 구현해야하는 과정중, `compositional layout` 을 사용해봤다.

**의사결정의 근거**
- `Compositional Layout` 에서  `group` 이라는 게 도입되었다. 기존 `Flowlayout`에서 section 과 item 의 어트리뷰트를 사용해서 레이아웃을 진행했던 반면, `compositional layout` 은 item 들을 하나의 그룹으로 묶어서 section 에 어떤 item 들이 담긴 group 들을 넣을지 사용자가 직접 지정할수 있게 되었다.
- 따라서 사용자는 더욱 직관적으로 레이아웃을 구성할수 있게 되고, 하나의 collection 뷰에 여러 개의 scroll 이 들어가 있는형태나,  group 의 크기를 설정해서 하나의 섹션안에 크기가 각각 다른 item 들을 조금 더 쉽게 구현할수 있게 되었다.
- 사실 BoardView 의 레이아웃은 하나의 horizontal scroll 과 각각 item 들의 크기만 미리 정해주면 되어서 `FlowLayout` 을 사용해서 충분히 구현 가능하다. 하지만 한번 `Compositional Layout` 을 사용해보고, 사용법을 한번 익히고 싶어서 `Compositional Layout` 을 사용해서 구현해보았다.

**배운 점**
- Compositional Layout 은 Item, Group, Section 으로 CollectionView 의 레이아웃 컴포넌트 들을 분류 시킨다. 
<img width="450" alt="image" src="https://user-images.githubusercontent.com/36659877/168462434-1d0a0a60-2d71-4fe1-bc3f-590b65172d13.png">

- 위 그림과 같이, item 들은 group 에 속하고, 여러개의 group 들이 하나의 section 을 구성하여 Collection View layout 을 만들수있게 된다. 
- 뿐만아니라, 색션마다 다른 header 와 footer 의 크기를 지정해 줄수 있는 기능도 제공해준다.


- Composition Layout 을 이용하여 Layout 을 만드는 간단한 방법. 
```swift 
   //NSCollectionLayoutSize 로 item 의 크기를 정해줄수 있다. 
   //여기서 fractionalWidth 와 fractionalHeight 는 아이템이 들어갈 group 의 크기에 어떤 ratio 로 크기를 차지할지 를 의미. 
   let itemSize = NSCollectionLayoutSize(widthDimension: .fractionalWidth(1.0), heightDimension: .fractionalHeight(1.0))

   let item = NSCollectionLayoutItem(layoutSize: itemSize)
   item.contentInsets = NSDirectionalEdgeInsets(top: 0.0, leading: 12.0, bottom: 0.0, trailing: 12.0)

   let groupSize = NSCollectionLayoutSize(widthDimension: .fractionalWidth(0.8), heightDimension: .fractionalHeight(0.9))

   let group = NSCollectionLayoutGroup.vertical(layoutSize: groupSize, subitems: [item])

   let section = NSCollectionLayoutSection(group: group)

   let layout = UICollectionViewCompositionalLayout(section: section)

```





## 3. Firebase 벡엔드 사용하기

### 3-1. FireAuth, FireStore, Firebase real-time 개념 & 역할 & 선택 이유
## FireBase
- 백엔드가 없는상태에서 간편하게 서버를 구현할 수 있게해주는 서비스이다.
- 로그인, 데이터 베이스를 담당해주는 서비스와 API 가 따로 나누어 져있고, 사용자 로그인은 Authentication, 데이터베이스는 realtimeDatabase 과 Cloud Firebase DataStore 등이 있다.

## Cloud FireStore VS Realtime DataBase

→ RealtimeDatabase 의 데이터 구조는 거대한 JSON 안에 tree 형식으로 데이터가 기준없이 저장 되어 있다.

→ FireStore 는 Collection, document 형식으로 구조가 되어 있다.

- 이 구조의 차이에서 부터 두가지 DB 의 효율성의 차이가 난다.

### FireStore (Collection, document)

- 주어진 쿼리를 빠르게 처리하기위해 indexing 이라는 것을 사용하는데 Database 는 indexing 을 수동적으로 처리해야함.
- 수동적으로 indexing 을 지정해 주어야할시 indexing 이 처리될 field 를 따로 지정해주어야하고 여러개의 field 를 거처 쿼리가 처리되어야한다면 데이터를 `denormailzing` 하는 과정에 많은 과정을 거쳐야한다.
- FireStore 는 쿼리를 날릴시 자동으로 indexing 을 처리해주기 때문에, 쿼리 자체가 단순해지고, 사용하기가 쉬워짐. (Add composite index 로 어떤 collection 의 field 에 indexing 을 처리해줄지 지정할수있음)

<img width="896" alt="image" src="[https://user-images.githubusercontent.com/36659877/168233158-6000ca45-454b-462a-bfff-4f9d3f7b22da.png](https://user-images.githubusercontent.com/36659877/168233158-6000ca45-454b-462a-bfff-4f9d3f7b22da.png)">

[🔗 참조](https://firebase.blog/posts/2017/10/cloud-firestore-for-rtdb-developers)


**의사결정**

- 로그인 API 로 Firebase Authentication 을 채택 
- Database 로 Firebase firestore 을 채택

**의사결정의 근거**
- Firebase firestore 의 데이터구조는 한눈에 알아보기 쉽고, realDatBase 보다 쉽게 데이터를 가져올수있다. 

**배운 점**


### 3-2. Firestore DB 구조 설계하기

**의사결정**

- 

**의사결정의 근거**

- 

**배운 점**

- 




