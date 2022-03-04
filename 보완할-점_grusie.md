# 수정사항들

---

## 비동기 처리

```kotlin
private fun insertUser(){
    val documentName = MyApplication.auth.currentUser?.email
    userData.clear()

    // 내 정보 첫 번째 항목으로 출력
    MyApplication.db.collection("profile")
        .whereEqualTo("email", documentName)
        .get()
        .addOnSuccessListener{myDocument->
for (myField in myDocument) {
                val myProfileData = UserData(
                    myField["email"] as String,
                    myField["name"] as String,
                    myField["statusMsg"] as String,
                    myField["profileMusic"] as String)

                userData.add(myProfileData)

                // 성공 시 나머지 항목들 출력
                MyApplication.db.collection("profile")
                    .whereNotEqualTo("email", documentName)
                    .get()
                    .addOnSuccessListener{document->
for (field in document) {
                            userData.add(
                                UserData(
                                    field["email"] as String,
                                    field["name"] as String,
                                    field["statusMsg"] as String,
                                    field["profileMusic"] as String
                                )
                            )
                        }
                        adapter.notifyDataSetChanged()
}
}
}
}
```

문제점) 파이어베이스에서 내 정보를 받아오기 전에는 다른 항목들을 출력하지 않는다.

해결 방안 1) - 비동기 처리방식을 사용해, 여러 개의 루틴을 동시에 처리하는 방법

- 코루틴을 사용하여 비동기 처리를 할 수 있다.

```kotlin
CoroutineScope(Dispatchers.쓰레드종류).동기/비동기 {
 
}
```

스레드의 종류

1. Main: 메인 스레드. 화면 UI 작업 등을 하는 곳
2. IO: 네트워크, DB 등 백그라운드에서 필요한 작업을 하는 곳
3. Default: 정렬이나 무거운 계산 작업 등을 하는 곳

동기/비동기
  lanuch: 동기 
  async: 비동기

```kotlin

CoroutineScope(Dispatchers.IO).async {
 
}
```

네트워크 작업을 하는 스레드를 비동기로 돌린다는 뜻

해결 방안 2) - 내 프로필 리싸이클러뷰와 친구 리싸이클러뷰를 따로 지정해놓는 방법

- 아예 리싸이클러뷰를 따로 지정해서, 동시에 처리 할 수 있도록 함
- 본인 프로필과 친구 프로필의 디자인 등 유지 보수도 수월할 것으로 예상

## 로컬 저장소

- 각 사용자의 채팅 기록을 로컬 저장소에 저장하는 방법
- 실제로 카카오톡을 재설치를 할 경우, 채팅 내용이 다 지워지는 것으로 미루어 보아 로컬 저장소에 저장되는 것을 알 수 있다.
- 안드로이드에서 데이터를 로컬에 저장하는 방법에는 File, SharedPreference, SQLite 등이 있다.
1. **File** - 텍스트 파일 등의 파일을 생성하여 **파일 입출력**으로 관리한다.
2. **SharedPreference** - **Key, Value 쌍**으로 데이터를 관리한다.
3. **SQLite** - MySQL, PostgreSQL과 같은 **DB 시스템**이지만 응용 프로그램에서 사용하는 가벼운 DB이다.

**이 중 SQLite를 사용하는 것이 좋다고 생각한다.**

출처:[https://dunchi.tistory.com/94](https://dunchi.tistory.com/94)

## 클린 아키텍처

- Model - ViewModel - View *MVVM 구조

 → Model : 디자인 패턴에서는 데이터와 데이터에 관련된 행위를 모두 합쳐 Model 이라 부른다. 즉,             데이터와 데이터를 가져오는 로직자체를 Model 이라고 생각할 수 있다.

 → View : 사용자에게 화면으로 보여지는 모든 구조, 레이아웃을 View 라 부른다. View 는 model 을 시각적으로 표현하고, 사용자의 상호작용을 받는다.

 → ViewModel : ViewModel 은 View 의 추상화된 형태이다. View 에 보여져야하는 데이터와 명령들을 가지고 있다. View 가 ViewModle 을 observe(관찰) 하는 형태로 binding 되어 있기 때문에, data 의 갱신을 View 가 자동으로 받을 수 있게 되어있다는 것이다.

## 데이터 구조

- 1:다 채팅을 할 시에 데이터 구조...(수정필요)

## 디자인

- Theme와 style을 사용해서, 다크모드 일 때의 디자인도 구현 할 것
- size, margin, padding 등 dimen으로 처리 할 것
- 아이콘 등을 png 파일이 아닌 xml파일을 사용 할 것

## 개인정보처리(토큰)

- 파이어베이스 데이터 접근을 회원가입 되어있는 user에게만 가능하게 한다면 큰 문제는 없는 듯

참고 : [Flutter 강좌 - [Firebase] FCM(Firebase Cloud Messasing) 사용법 (tistory.com)](https://here4you.tistory.com/232#:~:text=Firestore%EC%97%90%20FCM%20%ED%86%A0%ED%81%B0%20%EC%A0%80%EC%9E%A5%2F%EA%B0%B1%EC%8B%A0%20FCM%EC%97%90%EC%84%9C%EB%8A%94%20%EC%82%AC%EC%9A%A9%EC%9E%90%20%28%ED%81%B4%EB%9D%BC%EC%9D%B4%EC%96%B8%ED%8A%B8%29%EC%9D%98%20%EC%8B%9D%EB%B3%84%EC%9E%90%EB%A1%9C,FirebaseMessaging%20%ED%81%B4%EB%9E%98%EC%8A%A4%EC%9D%98%20getToken%20%EB%A9%94%EC%84%9C%EB%93%9C%EB%A5%BC%20%ED%86%B5%ED%95%B4%20%EA%B5%AC%ED%95%A0%20%EC%88%98%20%EC%9E%88%EB%8B%A4.)

> FCM에서는 사용자(클라이언트)의 식별자로 token을 이용한다. FCM을 수신할 장치마다 고유의 토큰을 가지는데 FirebaseMessaging 클래스의 getToken 메서드를 통해 구할 수 있다. 토큰을 users 컬렉션에 문서로 등록하여 FCM을 전송할 상대를 선택하는 데 사용한다.
>