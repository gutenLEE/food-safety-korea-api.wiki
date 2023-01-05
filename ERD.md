## 2022.12.18
- 클라이언트의 요구사항(기업명으로 조회 후 결과 저장)에 맞게 설계했다.  
  요청 날짜와 페이지 번호로 최신 등록된 자료를 구별하기 위해 API Request 정보를 저장용 테이블 필요하다.
![식품안전나라api (1)](https://user-images.githubusercontent.com/61870748/208298566-b16ff4a8-13d6-4f2a-a16e-de51135f718f.png)

## 2022.12.18-2
- 식품(첨가물)품목제조보고API 의 최종수정일자를 알기 위해선 식품(첨가물)품목제조보고API가 필요하다.
![식품안전나라api](https://user-images.githubusercontent.com/61870748/208299593-caac2571-80aa-407a-a90f-6caa646695ad.png)

## 2022.12.26 
테이블 참조 관계 중간 테이블을 생성함. 
품목제조번호는 모든 API에 공통된 필드여서 중간 테이블을 만듬.  
api 요청의 응답의 품목제조번호 (1:N) 관계의 중간테이블, 품목제조번호와 (1:1) 관계의 품목원재료정보 테이블 구조.  
API 요청 정보와 원재료 정보를 조인하는 것보다는 품목 제조번호와 조인하는 것이 도메인 연관성이 더 높기 때문이다.
![식품안전나라api (2)](https://user-images.githubusercontent.com/61870748/209556426-a025dde8-9a42-42b3-8b91-89186664df1e.png)

## 2022.01.05
사용자 입장에서 다시 생각해봤음. 사용자는 주로 원재료 아니면 기업명으로 검색 기능을 주로 사용할 것이다.  
앞서서는 API 기준으로 테이블을 설계했는데 착오였다.

![image](https://user-images.githubusercontent.com/61870748/210788942-0bd22196-37a1-4018-bd44-6593f6ee2f75.png)
![식품안전나라api - Entity relationship diagram example (UML notation)](https://user-images.githubusercontent.com/61870748/210792254-cf67cc9e-7126-481c-9226-bb3ddaaca929.jpeg)

