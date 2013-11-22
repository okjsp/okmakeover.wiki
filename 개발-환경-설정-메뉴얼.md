## 버전정보
* JDK 7
* Tomcat 7
* MariaDB 5.5
* Sevlet 2.5
* Spring Framework 3.2.0
 * Spring MVC 3.2.0
 * Spring Security 3.1.4
* Mybatis 3.2.3
* Sitemesh 2.4.2
* Log4j 1.2.17

## 서버 설정

1. Tomcat 7 설치
 - Download : [http://tomcat.apache.org/download-70.cgi](http://tomcat.apache.org/download-70.cgi)
1. JDBC Driver 설치
 - MariaDB JDBC Driver Download : [https://mariadb.com/kb/en/about-the-mariadb-java-client/](https://mariadb.com/kb/en/about-the-mariadb-java-client/)
 - 다운로드한 jar 파일을 $TOMCAT_HOME/lib 에 복사
1. JNDI 설정
 - $TOMCAT_HOME/conf/context.xml 에 Resource 추가
 ```xml
<Resource name="jdbc/okjspWebDB" auth="Container" type="javax.sql.DataSource"
               maxActive="100" maxIdle="30" maxWait="10000"
               username="username" password="<b>userpassword</b>" driverClassName="org.mariadb.jdbc.Driver"
               url="jdbc:mariadb://0.0.0.0:3306/dbname"/>
 ```

## 프로젝트 Import

1. [Maven 설치](http://programmaticponderings.wordpress.com/2013/10/21/spring-integration-with-eclipse-using-maven/)
1. [Maven Integration for Eclipse 설치](http://mrdingku.tistory.com/53)
1. 프로젝트 import
 1. eclipse에서 file>import...
 1. Maven 아래에 **Check out Maven Projects form SCM** 선택
 1. SCM URL에 비어있으면 창 우측 하단에 **Find more SCM connectors in the m2e Marketplace** 링크 클릭
 1. git 주소(_git://github.com/okjsp/okmakeover.git_) 입력하고 import 
 1. pom.xml 선택 완료
