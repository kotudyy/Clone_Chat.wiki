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
1대1 채팅 구조를 구성했기 때문에 1대다 채팅 구조를 위해서는 데이터 구조를 수정해야 한다.

1대1 채팅 구조에서 까다로웠던 점은 읽은 사람 수를 파악하는 것이었다. 현재는 해당 User가 채팅방을 들어왔는지의 여부에 따라 읽음 표시를 처리하게 된다.

위에서처럼 local DB에 읽은 채팅 기록들을 넣게 된다면 각각의 메세지에 대한 읽음 표시 정보도 넣어야 하는데, 메세지 읽음 표시는 실시간으로 갱신되기 때문에 몇 명이 읽었는지를 알려주는 정보가 firebase에 있어야 한다.

## 토큰 보안
fcm messaging을 사용하면 기기에서 처음 앱이 실행될 때 token이 발급되고, token은 그 기기의 고유 구별자가 되고 메세지 알림은 해당 token으로 구별해서 사용자에게 전달된다. 이 token을 잘 관리해야 하는데, 현재 앱에는 server를 따로 두지 않아서 firebase db에 user의 token이 있는데 이는 보안상의 문제가 있다.

FCM 등록 토큰 관리 : https://firebase.google.com/docs/cloud-messaging/manage-tokens?hl=ko

## Recyclerview notifyDataSetChanged()
Recyclerview의 list 내용이 바뀔 때 notifyDataSetChanged()를 통해 adapter 에 정보가 바뀌었음을 알렸다. 이는 현재 거의 쓰이지 않는 방식으로, 코드 작성 시에도 오류가 발생해 @SuppressLint("NotifyDataSetChanged") 어노테이션을 추가해야 한다. notifyDataSetChanged()는 모든 데이터를 다시 덮어씌우기 때문에 list가 길어지면 길어진 만큼 데이터를 처리하는 것이다.

DiffUtilCallback을 통해 변화가 없는 항목은 건들지 않고 기존 list와 비교했을 때 다른 값을 가진 항목만 notify 할 수 있다.
~~~
private val differCallBack = object : DiffUtil.ItemCallback<T>() {
    override fun areItemsTheSame(oldItem: T, newItem: T): Boolean {
        return oldItem.id == newItem.id
    }

    override fun areContentsTheSame(oldItem: T, newItem: T): Boolean {
        return oldItem == newItem
    }
}

val differ = AsyncListDiffer(this, differCallBack)
~~~
areItemsTheSame 의 id는 제네릭 타입 T에 있는 필드 중 하나로, 각 데이터를 구별할 수 있는 필드이면 된다.

DiffUtil.ItemCallback을 사용하면 list를 adapter에 따로 전달하지 않고, 
~~~
adapter.differ.submitlist(리사이클러뷰 데이터)
~~~
처럼 differ의 함수를 이용하고 viewHolder 내에서는 differ.currentList로 submitList() 로 전달받은 list에 접근할 수 있다.

## 버튼 중복클릭 방지
리사이클러뷰 항목을 빠르게 두 번 누르면 종종 앱이 죽는 일이 발생한다. 이를 해결하기 위해, 항목이 눌려서 이벤트를 완료하는 시점까지 중복클릭을 방지할 방법이 필요하다.

여러 방법이 있지만, 코틀린 확장 함수를 이용하는 방법이 제일 간단해 보인다.
~~~
class OnSingleClickListener(private val onSingleClick: (View) -> Unit) : View.OnClickListener {
    companion object {
        private const val CLICK_INTERVAL = 500
    }

    private var lastClickedTime: Long = 0L

    override fun onClick(v: View?) {
        if (isSafe() && v != null) {
            lastClickedTime = System.currentTimeMillis()
            onSingleClick(v)
        }  
    }

    private fun isSafe(): Boolean {
        return System.currentTimeMillis() - lastClickedTime > CLICK_INTERVAL
    }
}

fun View.setOnSingleClickListener(onSingleClick: (View) -> Unit) {
    val singleClickListener = OnSingleClickListener { onSingleClick(it) }
    setOnClickListener(singleClickListener)
}
~~~
View에 setOnClickListener 대신 setOnSingleClickListener를 사용하면 된다.