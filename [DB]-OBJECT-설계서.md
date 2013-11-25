#### ◈ NAMING ROLUE
- 보관구분 +  _OBJECT구분 + 상세명
- 인덱스 일 경우 : 테이블이름_INDEX구분 + 컬럼명
- 한글명으로 기술

#### ◈ 보관구분
- B : 리뉴얼 이전
- N : 리뉴얼 이후

#### ◈ OBJECT구분
- T : TABLE
- V : VIEW
- I : INDEX
- S : PROCEDURE
- F : FUNCTION

#### ◈ 상세명 
- 소분류 명으로 구분

#### ◈ INDEX 구분
- PK : PRIMARY KEY
- FK : FOREIGN KEY
- UK : UNIQUE KEY
- IX : ETC CONSTRAINT(COMPOSITE INDEX 등)

#### ◈ 예
- 13B_T책얘기 : RENEWAL 이전 커뮤니티 메뉴의 책 얘기 테이블
- 13N_T개발툴 : RENEWAL 이후 TECH Q&A 메뉴의 개발 툴 테이블
- 13N_V매칭정보 : RENEWAL 이후 JOBS 메뉴의 매칭 정보 뷰
- 13N_I좋은회사 : RENEWVAL 이후 JOBS 메뉴의 좋은 회사 테이블의 INDEX