## 비동기 처리
~~~
<UsersFragment.kt 중 일부 코드>
private fun insertUser(){
    val documentName = MyApplication.auth.currentUser?.email
    userData.clear()

    // 내 정보 첫 번째 항목으로 출력
    MyApplication.db.collection("profile")
        .whereEqualTo("email", documentName)
        .get()
        .addOnSuccessListener { myDocument ->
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
                    .addOnSuccessListener { document ->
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
~~~
firebase, firestore 에서 정보를 가져오는 API 통신의 경우 값을 가져오는데 조금의 딜레이가 발생한다.

addOnSuccessListener는 자체가 비동기 처리라고 한다. 요청 후 데이터 응답을 성공적으로 받으면 addOnSuccessListener 안에 있는 코드가 시행되고, 밖의 코드는 데이터 응답을 기다리지 않고 실행되기 때문이다.

하지만 종종 firebase에서 받아온 데이터로 코드를 구성해야 할 때 addOnSuccessListener안에 많은 코드가 들어가게 되거나, firebase API 통신을 더 하게 되면 addOnSuccessListener 안에 또 addOnSuccessListener가 들어가고, 반복되어 깔끔하지 못한 코드가 되는 일이 발생한다.

해결법으로는 Callback Interface 생성한다.
~~~
interface Callback<T>{
    fun callback(data: T)
}

...addOnSuccessListener{ data ->
Callback.callback(data)
}


~~~
생성한 interface를 비동기 처리되는 함수 안에 넣어주고 callback을 불러 data를 가져온다.
참고 링크 : https://stackoverflow.com/questions/42128909/return-value-from-valueeventlistener-java

## Local DB
firebase는 데이터 한도가 존재한다. firebase 공식문서에는 아래와 같이 적혀있다.
> Firebase 실시간 데이터베이스의 데이터 스토리지 및 작업 제한사항은 다음과 같습니다. 이러한 한도 이상으로 확장하려면 데이터베이스를 여러 개 사용하세요.
>
> 링크: https://developers.kakao.com/docs/latest/ko/message/common

물론 Clone_Chat의 경우 사용량이 극히 적어 데이터 한도를 걱정할 필요는 없지만, 모든 데이터를 firebase에 보관할 수는 없다.

카카오톡의 경우 일반 사용자 간의 대화 내용을 2~3일 보관하고, 스마트폰을 변경해서 앱을 다시 깔아야하는 경우 등을 위한 백업 기능도 있어 일반 사용자의 채팅 데이터를 local DB에 저장한다고 생각할 수 있다.

메세지 알림을 위한 읽지 않은 채팅 데이터만 firebase에 보관하고, 읽거나 보낸 데이터를 local db에 저장하면 firebase에 많은 데이터를 쌓지 않아도 될 것이다.

## MVVM Pattern
MVVM 구조는 View - ViewModel - Model 로 구성된 디자인 패턴이다. activity나 fragment에 모든 view와 view에 관한 로직들을 작성하다보니 코드가 무거워지게 되었다.

MVVM 패턴과 위에 언급한 Room DB와 같은 Local DB랑 같이 사용하여 화면 로딩 시간을 줄이고 편리한 사용성을 제공할 수 있을 것이다.

## 데이터 구조
