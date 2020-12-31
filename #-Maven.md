<br />

# MAVEN

- 아파치 소프트웨어 재단에서 만든 ***JAVA***용 프로젝트 관리 도구 또는 플러그인 실행 프레임워크. 정식 명칭은 아파치 메이븐 ( Apache Maven )

- ***POM***( project object model )에 기반하여 프로젝트를 관리한다.




<br /><br />

#### # 참고 사이트 

- [Creating a Multi Module Project](https://spring.io/guides/gs/multi-module/)

- [Maven by Example](https://books.sonatype.com/mvnex-book/reference/multimodule-sect-simple-parent.html)

<br /><br /><br />

## # Maven 실행


- 메이븐으로 구성된 프로젝트는 mvn 으로 시작하는 명령어들을 가지고 프로젝트를 빌드, 배포할 수 있다. 

- 메이븐은 기본적으로 ***default***, ***clean*** 그리고 ***site*** 3가지의 내장된 빌드 작동방식이 존재한다. 
[ - Lifecycle-Reference - ](http://maven.apache.org/guides/introduction/introduction-to-the-lifecycle.html#Lifecycle_Reference)

- 예를 들어 default( mvn verify ) 작동방식은 validate, compile, test, package, verify, install, deploy 순서로 실행된다. 

- 여러 단계로 메이븐을 실행할 수도 있다. ex/ mvn clean test install deploy.




<br /><br />

## # POM.xml ( Project Object Model )

- 메이븐은 현재위치(./)의 pom.xml을 기준으로 프로젝트를 빌드, 배포하기 때문에 pom에 메이븐의 역할들을 작성 한다.

- 따로 POM의 특정 요소들을 설정하지 않는다면, POM은 메이븐의 ***Super POM*** 을 상속받는다. 

- POM 의 최소한 project, modelVersion, groupId, artifactId, version 총 5가지 구성요소로 이루어져야 한다.

```
<!-- 필수 POM 요소 -->
<project>
  <modelVersion>4.0.0</modelVersion>

  <groupId>com.mycompany.app</groupId>
  <artifactId>my-app</artifactId>
  <version>0.0.1</version>
</project>
```
<br />

- Super POM을 상속받는 것 처럼 메이븐으로 만들어진 프로젝트들 사이에서 상속이 가능하다. 

- 상속을 받는 프로젝트는 ***module POM***이 되며 상속을 주는 프로젝트는 ***parent POM***이 된다. 상속을 위한 설정은 아래의 예제에서 보듯이 packaging을 pom으로 변경하고 <modules>에 module POM의 ***artifactId***를 적어넣으면 된다. 이 때 parent pom.xml 파일과 module(my-module) 폴더가 같은 경로에 있어야 한다. 만약 경로가 다르다면, ***module pom*** 에서는 <relativePath>를 통해 부모 pom의 위치를 찾아주고 ***parent pom***에서는  <module>../my-module</module> 와 같은 형태로 모듈 위치를 찾아준다.

```
// parent POM과 module POM 파일 경로 
.
 |-- my-module
 |   `-- pom.xml ( module POM )
 `-- pom.xml ( parent POM )
```

```
<!-- parent POM.xml -->
<project>
  <modelVersion>4.0.0</modelVersion>
 
  <groupId>com.mycompany.app</groupId>
  <artifactId>my-app</artifactId>
  <version>1</version>
  <packaging>pom</packaging>
 
  <modules>
    <module>my-module</module>
    <!-- <module>../my-module</module> -->
  </modules>
</project>
```

```
<!-- module POM.xml -->
<project>
  <modelVersion>4.0.0</modelVersion>
 
  <parent>
    <groupId>com.mycompany.app</groupId>
    <artifactId>my-app</artifactId>
    <version>1</version>
    <!-- <relativePath>../parent/pom.xml</relativePath> -->
  </parent>
 
  <artifactId>my-module</artifactId>
</project>
```
 
<br />

#### - 왜 POM을 상속하면서 모듈로 사용할까 ?

- [Maven Guide](http://maven.apache.org/guides/introduction/introduction-to-the-pom.html#project-inheritance-vs-project-aggregation) 에서 설명한 이유로는 코드 중복을 피하기 위해서이다. 여러 프로젝트에서 공통적으로 사용되는 부분을 묶어 하나의 공통 모듈로 관리하고 각각의 서비스들을 따로 만들어 공통 모듈을 상속하여 사용한다.



