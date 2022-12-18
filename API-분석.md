## 제조 보고 & 제조 신고 차이   
(준의약품 = 건강기능식품 GMP 인증) -> 품목제조**신고** 필수  
식품 -> 품목제조**보고**

## 건강기능식품 품목제조신고(원재료)
- 1회 요청시 데이터 제한 수 1000개
- 요청인자

번호 | 변수명 | 타입 | 변수설명 | 값설명
-- | -- | -- | -- | --
1 | keyId | STRING(필수) | 인증키 | OepnAPI 에서 발급된 인증키
2 | serviceId | STRING(필수) | 서비스명 | 요청대상인 해당 서비스명
3 | dataType | STRING(필수) | 요청파일 타입 | xml : xml파일 , json : json파일
4 | startIdx | STRING(필수) | 요청시작위치 | 정수입력
5 | endIdx | STRING(필수) | 요청종료위치 | 정수입력
6 | CHNG_DT | STRING(선택) | 변경일자(YYYYMMDD) | 변경일자 기준 이후 자료를 출력한다.정수입력 : 20170101 (2017년 1월 1일)
7 | PRDLST_REPORT_NO | STRING(선택) | 품목제조번호 | 추가 파라미터값
8 | PRMS_DT | STRING(선택) | 보고일자(YYYYMMDD) | 추가 파라미터값
9 | PRDLST_NM | STRING(선택) | 품목명 | 추가 파라미터값
10 | BSSH_NM | STRING(선택) | 업소명 | 추가 파라미터값


- 출력항목

번호 | 항목 | 설명
-- | -- | --
1 | LCNS_NO | 인허가번호
2 | BSSH_NM | 업소명
3 | PRDLST_REPORT_NO | 품목제조번호
4 | PRDLST_NM | 품목명
5 | PRMS_DT | 보고일자
6 | POG_DAYCNT | 유통/소비기한
7 | DISPOS | 성상
8 | NTK_MTHD | 섭취방법
9 | PRIMARY_FNCLTY | 주된기능성
10 | IFTKN_ATNT_MATR_CN | 섭취시주의사항
11 | CSTDY_MTHD | 보관방법
12 | SHAP | 형태
13 | STDR_STND | 기준규격
14 | RAWMTRL_NM | 원재료
15 | CRET_DTM | 최초생성일시
16 | LAST_UPDT_DTM | 최종수정일시
17 | PRDT_SHAP_CD_NM | 제품형태



## 식품(첨가물)품목제조보고(원재료)
- 1회 요청시 데이터 제한 수 1000개
- 요청인자

번호 | 변수명 | 타입 | 변수설명 | 값설명
-- | -- | -- | -- | --
1 | keyId | STRING(필수) | 인증키 | OepnAPI 에서 발급된 인증키
2 | serviceId | STRING(필수) | 서비스명 | 요청대상인 해당 서비스명
3 | dataType | STRING(필수) | 요청파일 타입 | xml : xml파일 , json : json파일
4 | startIdx | STRING(필수) | 요청시작위치 | 정수입력
5 | endIdx | STRING(필수) | 요청종료위치 | 정수입력
6 | CHNG_DT | STRING(선택) | 변경일자(YYYYMMDD) | 변경일자 기준 이후 자료를 출력한다.정수입력 : 20170101 (2017년 1월 1일)
7 | PRDLST_REPORT_NO | STRING(선택) | 품목제조번호 | 추가 파라미터값
8 | PRDLST_NM | STRING(선택) | 품목명 | 추가 파라미터값
9 | BSSH_NM | STRING(선택) | 업소명 | 추가 파라미터값
10 | LCNS_NO | STRING(선택) | 인허가번호 | 추가 파라미터값
11 | RAWMTRL_NM | STRING(선택) | 원재료명 | 추가 파라미터값
12 | PRMS_DT | STRING(선택) | 보고일자 | 추가 파라미터값

- 출력항목
<div class="list-container" style="box-sizing: border-box; margin: 0px; padding: 0px; border-width: 2px 0px 0px; border-top-style: solid; border-right-style: initial; border-bottom-style: initial; border-left-style: initial; border-top-color: rgb(66, 66, 82); border-right-color: initial; border-bottom-color: initial; border-left-color: initial; border-image: initial; font-size: 15px; color: rgb(17, 17, 17); font-family: &quot;Nanum Gothic&quot;, &quot;맑은 고딕&quot;, &quot;Malgun Gothic&quot;, &quot;Apple Gothic&quot;, Arial, Helvetica, sans-serif; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: -0.75px; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><div class="tab-content" style="box-sizing: border-box; margin: 0px; padding: 0px; border: 0px; font-size: 15px;"><div class="tab-pane fade active in" id="tab3" style="box-sizing: border-box; margin: 0px; padding: 0px; border: 0px; font-size: 15px; display: block;"><section style="box-sizing: border-box; margin: 45px 0px 0px; padding: 0px; border: 0px; font-size: 15px; display: block;"><div class="tab-content" style="box-sizing: border-box; margin: 0px; padding: 0px; border: 0px; font-size: 15px;"><div class="tab-pane fade in active" id="view-item" style="box-sizing: border-box; margin: 0px; padding: 0px; border: 0px; font-size: 15px; display: block;">

번호 | 항목 | 설명
-- | -- | --
1 | LCNS_NO | 인허가번호
2 | BSSH_NM | 업소명
3 | PRDLST_REPORT_NO | 품목제조번호
4 | PRMS_DT | 보고일자
5 | PRDLST_NM | 품목명
6 | PRDLST_DCNM | 유형
7 | RAWMTRL_NM | 원재료명

</div></div></section></div></div></div><div class="board-footer" style="box-sizing: border-box; margin: 0px 0px 30px; padding: 0px; border: 0px; font-size: 15px; text-align: center; color: rgb(17, 17, 17); font-family: &quot;Nanum Gothic&quot;, &quot;맑은 고딕&quot;, &quot;Malgun Gothic&quot;, &quot;Apple Gothic&quot;, Arial, Helvetica, sans-serif; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: -0.75px; orphans: 2; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; background-color: rgb(255, 255, 255); text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><div class="api_btn_area taR" style="box-sizing: border-box; margin: 25px 0px 0px; padding: 0px; border: 0px; font-size: 15px; text-align: right !important;"><a href="javascript:fn_moveToDataList();" class="api_btn1 gray" role="button" style="box-sizing: border-box; margin: 0px; padding: 13px 30px 17px; border: 0px; font-size: 18px; text-decoration: inherit; color: rgb(255, 255, 255); display: inline-block; background: rgb(150, 155, 156); line-height: 18px;">목록</a></div></div>번호	항목	설명
1	LCNS_NO	인허가번호
2	BSSH_NM	업소명
3	PRDLST_REPORT_NO	품목제조번호
4	PRMS_DT	보고일자
5	PRDLST_NM	품목명
6	PRDLST_DCNM	유형
7	RAWMTRL_NM	원재료명

