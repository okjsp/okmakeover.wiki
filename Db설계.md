#### MariaDB 5.5 installation on CentOS 6.4 Manual ####
* 이종진(@dbjongjin)님께서 MakeOver 프로젝트에서 MariaDB를 설치하신 내용을 문서로 정리해 주셨습니다.
* 워드파일로 되어있는데 추후에 제가 Github Wiki에 내용으로 다시 업데이트 하겠습니다.
* [MS Word File : MariaDB 5.5 installation on CentOS 6.4](https://github.com/okjsp/okmakeover/blob/master/docs/%5BMakeover%5D%20MariaDB%205.5%20installation%20on%20CentOS%206.4_V1.0.0_20131120.docx)

#### DB설계도(참고용) ####
![DB설계도(참고용)](https://github.com/okjsp/okmakeover/diff_blob/27dff2f164020a0cea6cfb829112abb4fd7d5798/docs/20131119_%EA%B0%9C%EB%85%90%EC%84%A4%EA%B3%84_v001.png?raw=true)

|번호|Domain|Property|컬럼명|자료형|비고|
|:-:|:---------:| ----- |  ----- | ----- |:--:|
|1|구인|제목|offer_title|varchar||
|2||회사이름|company_name|varchar||
|3||담당자(이름)|clerk_name|varchar|회원 > Member|
|4||담당자(전화번호)|clerk_tel|varchar||
|5||담당자(이메일주소)|clerk_email|varchar||
|6||근무지역|work_region|varchar||
|7||고용형태|employment_type|varchar||
|8||근무기간|work_period|varchar||
|9||복리후생|welfare|varchar||
|10||기술키워드(tag)|tech_keyword|varchar|공통 > 테그|
|11||내용(업무소개)|work_intro|varchar||
|12||내용(회사소개)|compay_intro|varchar||
|13||작성일|write_date|date||
|14||수정일|update_date|date||
|15||조회수|hit|int||
|16||댓글수|comment_quantity|int|공통 > 댓글|
|17||댓글|comment|text||
|18||매칭률|maching_percent|int||
|19||삭제여부|del_yn|varchar||
|20|구직|제목|job_title|varchar||
|21||작성자(이름)|writer_name|varchar|회원 > Member|
|22||작성자(이메일주소)|writer_email|varchar||
|23||작성자(생년월일)|writer_birth|varchar||
|24||근무지역|work_region|varchar||
|25||고용형태|employment_type|varchar||
|26||근무기간|work_period|varchar||
|10||기술키워드(tag)|tech_keyword|varchar|공통 > 테그|
|28||내용(업무소개)|work_intro|varchar||
|29||내용(자기소개)|self_intro|varchar||
|30||작성일|write_date|date||
|31||수정일|update_date|date||
|32||조회수|hit|int||
|33||댓글수|comment_quantity|int|공통 > 댓글|
|34||댓글|comment|text||
|35||매칭률|maching_percent|int||
|36||삭제여부|del_yn|varchar||