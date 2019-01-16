#### Structure
![onepic_structure](https://user-images.githubusercontent.com/45378185/51220090-30150f80-1977-11e9-9053-718660af50e3.png)
#### gameManager
- game에 필요한 이미지을 Unsplash API 를 호출하여 획득하고 localstorage에 저장한다. `getImages()``gameImages`
- tournament의 기본 정보를 가지고 있다.`tournamentInfo`
- tournament 시작시 필요한 이미지 정보를 제공한다.`candidateImages`
- tournament 종료시 결과를 localstorage에 저장한다. `tournamentResultImages`
- tournament 시작시 필요한 이미지 정보를 획득한다. `getTournamentImages()`
- round에서 선택된 이미지를 저장한다. `selectedImages`
- tournament 종료시 결과를 저장한다. `saveTournamentResult()`
#### roundManager
- `candidateImages`에서 round에 필요한 이미지 정보를 획득하여 표시한다.
- round에서 선택된 이미지를 저장한다. `