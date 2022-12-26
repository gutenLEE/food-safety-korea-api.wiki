## 2022.12.18
- 클라이언트의 요구사항(기업명으로 조회 후 결과 저장)에 맞게 설계했다.  
  요청 날짜와 페이지 번호로 최신 등록된 자료를 구별하기 위해 API Request 정보를 저장용 테이블 필요하다.
![식품안전나라api (1)](https://user-images.githubusercontent.com/61870748/208298566-b16ff4a8-13d6-4f2a-a16e-de51135f718f.png)

## 2022.12.18-2
- 식품(첨가물)품목제조보고API 의 최종수정일자를 알기 위해선 식품(첨가물)품목제조보고API가 필요하다.
![식품안전나라api](https://user-images.githubusercontent.com/61870748/208299593-caac2571-80aa-407a-a90f-6caa646695ad.png)

## 2022.12.26
- request_history 테이블과 api response 테이블 참조 관계 중간 테이블을 생성함. 
![식품안전나라api (1)](https://user-images.githubusercontent.com/61870748/209555967-3f46cfff-5081-4a01-ac1e-db552d380054.png)
