# 📃 메인 페이지
## 📌 인기 많은 SNS 보기, 여러 사람들이 만든 창작물 보기
### 슬라이드
- 슬라이드 이동은 페이지 로딩이 없는 ajax 로 처리, 슬라이드 하나 당 나오는 sns 개수는 jsp 에서 forEach 로 반복문을 돌림
- 슬라이드에서 sns 팔로우 시 색깔 변환 ajax 로 처리, 로그인 할 경우에만 팔로우가 가능하고 로그인 시 본인이 팔로우 했으면 색깔 유지
- Json 으로 데이터를 보내주기 위해 Gson 사용

## 💻 코드

### 슬라이드
<details>
<summary> MainFollowOKController.java </summary>
````java
//슬라이드 - MainFollowOKController 
