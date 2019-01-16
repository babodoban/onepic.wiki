#### Structure
![onepic_structure](https://user-images.githubusercontent.com/45378185/51220090-30150f80-1977-11e9-9053-718660af50e3.png)
#### Gamemanager
- game에 필요한 이미지을 Unsplash API 를 호출하여 획득하고 localstorage에 저장한다.
- tournament의 기본 정보를 가지고 있다.
- tournament 시작시 필요한 이미지 정보를 제공한다.
- tournament 종료시 결과를 전달 받아 localstorage에 저장한다
#### tournamentmanager
- 후보 이미지를 가지고 있다.
- 선택된 이미지를 저장한다
- tournament 종료시 결과를 전달한다