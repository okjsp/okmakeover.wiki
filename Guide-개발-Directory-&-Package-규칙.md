### 기본 Directory 구조

현재 커밋된 소스는 일반적인 Maven Web Project 구조입니다.
개발 소스는 src/main 밑에 존재를 하구요.
하위로 크게 세개의 Directory를 가집니다.

- **java** (Java sources)
- **resources** (Property files)
- **webapp** (Web Document Root)


### Java Packages

Base Package는 net.okjsp 이고 하위로 프로그램 단위로 Package를 나누고,
각 Package 하위에 service/model/dao Package 가 존재하고, Package Root 에 Controller Class 가 존재합니다.
메뉴 단위로 업무분장을 하는 방식에는 이와 같은 Packaging 이 작업간 충돌도 줄이고 업무 협의 및 커뮤니케이션에도 편리하다고 판단하였습니다.
그리고 화면단위에 포함되지 않는 공통적인 모듈 및 프로그램들(예 : Util, Cont) 은 common Package에 구현합니다.

아래는 하나의 메뉴 단위 프로그램에 대한 Packaging 예제 입니다.

- **java**
  - **net**
    - **okjsp**
      - **common**
        - **exception**
          * CustomException.java
        - **model**
          * Paging.java
        - **component**
          * StringUtil.java
      - **sample** (메뉴 단위 프로그램)
        - **model** 
          * Sample.java
          * SampleExt.java
        - **service** 
          * SampleService.java
          * SampleServiceImpl.java
          * SampleServiceExt.java
          * SampleServiceExtImpl.java
        - **dao**
          * SampleDao.java
          * SampleExtDao.java
        * SampleController.java
        * SampleExtController.java
- **resources**
  - **mapper**
    - **sample**
       * SampleDao.xml


### wabapp Directory 구조

wabapp 는 WAR Build 시 Document Root가 되는 Directory 입니다.
이곳에는 기본적으로 WEB-INF와 javascript, 기타 Static resrources 가 포함됩니다.


- **webapp**
  - **app** (implements js sources)
  - **assets**
    - **css**
    - **images**
  - **components** (JS libraries)
  - **tmpl**
  - **WEB-INF**
    - **config** (Spring 등 각종 Config files)
    - **pages** (JSP view pages)


### pages Directory 구조

WEB-INF 하위의 pages Directory는 JSP file 들이 포함 됩니다.
pages 도 역시 화면 단위로 Directory를 나누어 구현합니다. 
각 화면단위에 필요한 include file 은 각 Directory에 구현하고 구분을 위해 prefix 로 _ 를 이용합니다.
- **webapp**
  - **pages**
    - **layouts** (Sitemesh decorator files)
      * basic.jsp
    - **includes**
      * _navigation.jsp
    - **samples** (화면 단위 프로그램)
      * list.jsp
      * view.jsp
      * create.jsp
      * modify.jsp
      * _form.jsp
    * main.jsp (Index page)