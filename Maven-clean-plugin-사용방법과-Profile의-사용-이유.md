## Maven Clean plugin을 왜 쓸까?

* 메이븐에는 여러가지 goal이 있다 그 중에서 하나는 바로 clean인데 이는 maven이 빌드를 하면서 기존에 삭제하고 추가하고 했던 내용의 싱크를 맞추기 위해서 이전에 빌드했던 내용을 모두 지우고 다시 빌드를 하기 위해서 제공하는데 이는 빌드 시에는 mvn clean package 정도만 설정해도 target(기본으로는 빌드된 내용은 target이다. 개발자가 직접 build되는 경로를 수정해 줬다면 바뀔 수 있는 경로이다.)폴더 안의 빌드된 내용은 내가 작업한 환경과 동일한 환경으로 남아있다.

* 하지만! 빌드만 할게 아니고 배포를 하기 위한 빌드라면 이야기는 전혀 달라진다. 기본적으로 maven에서는 package라는 goal을 실행시키면 target폴더 안에 빌드를 진행하고 그 내용을 deploy 폴더로 고스라안~~히 복사를 해간다. 그리고 우리는 mvn clean package를 했기 때문에 씽크가 맞을것이라 생각하고 그대로 배포를 진행하게 되는데 이는 매우 위험한 행동이다.

![이미지](https://github.com/wooseok01/study/blob/master/VCS%20%EA%B4%80%EB%A0%A8%20%EA%B3%B5%EB%B6%80/resources/capture.PNG?raw=true)

* 위의 그림은 사소한 실수가 야근을 부르는 무서운 그림이다. 반은 농담이지만 놓친다면 누구든지 실수 할 수 있는 부분이다. 우리가 maven의 goal을 이용해서 clean하는 행위는 배포되는 deploy 폴더의 내용과 싱크를 맞추는게 아니라 build하는 과정에서의 싱크를 맞추기 위함이라는 것에 명심해야 한다. 위의 그림처럼 자칫 잘못 생각해서 deploy폴더와의 싱크도 맞을거라고 생각하면 충분히 발생할 수 있는 실수이다.

* 그러면 우리는 특정한 deploy 하는 파일을 build되는 파일과 싱크를 맞추고 싶다면 어떤 작업을 해야 할까? 바로 maven에서 제공하는 clean plugin을 사용해서 deploy 폴더 내부를 maven이 동작하면서 자연스럽게 지워서 싱크를 맞출 수 있도록 설정하는 것이다.

```
    <plugin>
        <artifactId>maven-clean-plugin</artifactId>
        <version>${maven.version}</version>
        <configuration>
            <filesets>
                <fileset>
                    <directory>${deploy.directory}</directory>
                    <includes>
                        <include>**/*</include>
                    </includes>
                </fileset>
            </filesets>
        </configuration>
    </plugin>
```

* 위의 경우는 실제로 pom.xml에서 maven clean plugin을 적용하고 있는 모습이다.
  (매우 간단히 작성한 내용이므로 자세한 내용은 링크를 통해 직접 학습해 주길 권장한다.)
  [apache-clean-plugin-document](https://maven.apache.org/plugins/maven-clean-plugin/) 
  내용을 해석하면 다음과 같다.
* * 특정한 maven version을 적용하여서
* * deploy.directory라는 폴더의 위치에 있는
* * includes안의 모든 내용(**/* 이기 때문에 깡그리 지운다.)을 지우고 deploy와 build 폴더의 싱크를 맞추는 작업을 진행하라!

## Profile
* 하지만 우리는 local에서 모든 작업이 이루어 지지 않는다. 대부분의 경우는 로컬에서 작업을 한 후에 원격 서버에 배포를 해야 하는데 이렇게 되면 clean plugin에서 적용해야 하는 fileset의 directory 경로가 달라지게 되는데 이를 위해서 우리는 profile이라고 하는 설정을 통해서 원하는 환경에서 원하는 설정으로 maven이 동작하도록 설정을 걸어줄 수 있다.

```
    <profiles>
        <profile>
            <id>local</id>
            <activation>
                <activeByDefault>true</activeByDefault> // profile 설정이 없는 경우의 default profile
            </activation>
            <properties> // properties 안의 xml은 임의로 설정할 수 있으나 profile 별로 동일한 주제인 경우 이름을 맞춰야 한다.
                <deploy.directory>배포하기 위한 경로</deploy.directory>
                <deploy.resource>리소스의 경로</deploy.resource>
            </properties>
        </profile>
        <profile>
            <id>dev</id>
            <properties>
                <deploy.directory>배포하기 위한 경로</deploy.directory>
                <deploy.resource>리소스의 경로</deploy.resource>
            </properties>
        </profile>
    </profiles>
```

* 위의 경우에는 profile을 통해서 local과 dev(개발용 서버) 2개로 환경을 분할해서 적용하고 있구나! 라는 부분을 캐치할 수 있다. 따라서 로컬과 서버에서의 배포 환경이 서로 다르구나! 라는 내용도 같이 확인이 가능할 것이다.

<pre><code>mvn clean package -P local(혹은 dev)</code></pre>
* 실행하기 위해서는 위의 형태로 실행하면 된다.
