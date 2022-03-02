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