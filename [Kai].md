## FireBase 
- 백엔드가 없는상태에서 간편하게 서버를 구현할 수 있게해주는 서비스이다.
- 로그인, 데이터 베이스를 담당해주는 서비스와 API 가 따로 나누어 져있고, 사용자 로그인은 Authentication, 데이터베이스는 realtimeDatabase 과 Cloud Firebase  DataStore 등이 있다.

## Cloud FireStore VS Realtime DataBase


[참조](https://firebase.blog/posts/2017/10/cloud-firestore-for-rtdb-developers)

→ realtimeDatabase 의 데이터 구조는 거대한 JSON 안에 tree 형식으로 데이터가 기준없이 저장 되어 있다. 

→ FireStore 는 Collection, document 형식으로 구조가 되어 있다.

- 이 구조의 차이에서 부터 두가지 DB 의 효율성의 차이가 난다. 

### FireStore (Collection, document) 
 
- 주어진 쿼리를 빠르게 처리하기위해 indexing 이라는 것을 사용하는데 Database 는 indexing  을 수동적으로 처리해야함.
- 수동적으로 indexing 을 지정해 주어야할시 indexing 이 처리될 field 를 따로 지정해주어야하고 여러개의 field 를 거처 쿼리가 처리되어야한다면 데이터를 `denormailzing` 하는 과정에 많은 과정을 거쳐야한다.
- FireStore 는 쿼리를 날릴시 자동으로 indexing 을 처리해주기 때문에, 쿼리 자체가 단순해지고, 사용하기가 쉬워짐. (Add composite index 로 어떤 collection 의 field 에 indexing 을 처리해줄지 지정할수있음)

<img width="896" alt="image" src="https://user-images.githubusercontent.com/36659877/168233158-6000ca45-454b-462a-bfff-4f9d3f7b22da.png">
- 그외로 동시접속 사용자수, 가격 면에서 기존 database 에 비해 최적화 되어있음. 



## Testable 한 Network 만들기 
### Integrated test(통합 테스트) 
- 지금까지 Network 테스트는 서버와 비동기 통신을 하고 서버로 부터온 응답이 내가 예상 한 값이 맞는지 확인.

### 네트워크 유닛 테스트 
- 서버와 직접 통신하는 로직을 가지고 클래스 = Service 
- 통신 응답을 받아 사용자 의 요구에 맞게 로직을 처리해주는 클래스를 = Manager

### 구현 방법 
- Service 클래스는 프로토콜을 을 채택하여 Mock NetworkService 를 구현 할수 있게 함. 
- Mock NetworkService 에 서버에서 올수있는 응답을 미리 구현해 놓고 서버의 호출, 응답 없이 Manager 의 클라이언트 단위의 로직을 테스트 할수 있게함. 

```swift
//MARK: Manager
class AuthenticationManager {
    // AuthenticatableEngine 을 만들면서 Testable 한 AuthenticationManager 을 구현할수 있게됨.
    private let authenticationEngine: AuthenticationEngine

    network Methods..
}
//MARK: Service
protocol AuthenticationEngine {
    func registerUser(info: AuthenticationInfo, completion : @escaping  (Result<AuthDataResult, AuthErrorCode>) -> Void)
    func login(info: AuthenticationInfo, completion : @escaping  (Result<AuthDataResult, AuthErrorCode>) -> Void)
    func resignUser(completion : @escaping  (Result<Bool, AuthErrorCode>) -> Void)
}

//Mock NetworkService
private class AuthenticationFailureEngineMock: AuthenticationEngine {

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



