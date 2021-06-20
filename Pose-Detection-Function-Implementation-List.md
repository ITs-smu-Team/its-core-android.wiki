API : MLKit-PoseDetection

### 구현목록
* MLKit-PoseDetection API 사용
 * 특정 부위의 각도와 몸의 특정 부분의 좌표를 추출
 * 특정 포즈에 대한 각도를 기반으로 틀린 자세의 부분을 붉은색 선으로 표시
 * 특정 포즈를 kNN방식으로 분류하여 횟수를 카운트 (Up->Down->Up)

* FrontEnd와 연결하여 특정버튼 클릭 시 해당 API가 사용됨
 * 특정버튼은 [운동하기] 버튼이 됨


#### Server & DB
AWS를 이용한 서버 구축
* 회원정보 및 운동목록과 내용을 Reqeust & Response가 가능하도록 설정
* MYSQL DB 사용