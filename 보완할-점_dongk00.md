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
하지만 종종 firebase에서 받아온 데이터를 