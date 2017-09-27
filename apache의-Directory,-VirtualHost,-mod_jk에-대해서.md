## VirtualHost란
* VirtualHost란 하나의 서버에서 2개의 도메인을 이용해서 서로 다른 서비스를 런칭하려고 하는 경우에 사용될 수 있는 가상 호스트이다. 기본적으로 하나의 서버에서 하나의 서비스 혹은 도메인만을 사용한다고 하면 VirtualHost를 반드시 써야 하는 것은 아니며 DocumentRoot와 Directory 설정만을 이용하는 것도 가능하다.

```
    NameVirtualHost *:80 //80번 포트로 들어오는 모든 접근은 이 가상호스트가 담당하겠다

    <VirtualHost *:80>
        DocumentRoot "내 프로젝트의 루트 경로"
        ServerName example.com
        ServerAlias www.example.com example.com
    </VirtualHost>

    <VirtualHost *:80>
        DocumentRoot "내 프로젝트의 루트 경로"
        ServerName example2.com
        ServerAlias www.example2.com example2.com
    </VirtualHost>
```

* 위의 내용은 하나의 서버에서 example.com과 example2.com 두개의 도메인을 서로 다른 프로젝트로 연동하고 있는 내용을 보고 있다.
기본적으로 80번 포트는 http가 사용하는 예약 포트로 루트의 권한이 없는 일반 유저는 해당 포트에 대한 접근 혹은 사용이 불가능하도록 막혀있는 경우가 많기 때문에 이를 다른 포트로 포워딩 하는 경우나 각자 서로 다른 파일로 포워딩 하는 경우에 매우 설정이 까다롭고 보안에 취약해질 가능성이 있지만 아파치는 이러한 설정을 VirtualHost라는 기능을 이용해서 보다 편리하고 강력한 보안성을 띈 기능을 제공한다.

* 위는 서로 같은 포트로 들어오는 경우이지만 어떤 도메인으로 들어왔는가에 따라서 두가지로 분기를 하고 있는 모습이다. 이는 ServerName과 ServerAlias를 나타내며 ServerName은 해당 서버의 도메인 이름을 이야기하고 ServerAlias에서 설정한 값으로 요청이 들어오면 ServerName으로 요청을 돌려주겠다는 의미이다. 또한 DocumentRoot는 실제로 내가 연결해주고자 하는 프로젝트의 루트 경로이다.

## Directory

```
    <Directory />
        Options FollowSymLinks // 심볼릭 링크는 허용한다.
        AllowOverride None // override를 허용하지 않는다.
        Order deny,allow // 접근 제한 -> 허용의 순서를 적용한다.
        Deny from all // 모든 외부에서의 접근은 거부한다.
    </Directory>
```

* 위의 내용은 기본적으로 apache를 설정했을 경우 config 폴더에서 찾아볼 수 있는 내용이다. 의미인 즉슨 DocumentRoot에서 설정한 경로의 아래부터 모든 디렉토리는 이러한 설정을 갖는다! 라는 의미이다.

* 아파치의 위와 같은 설정은 보안상의 이유가 가장 크다. 우리가 배포하고자 하는 웹 서비스의 모든 파일은 DocumentRoot에 들어가 있다. 그런데 이 경로를 아파치가 외부에서 접근할 수 있도록 열어두게 되면 외부(웹,ftp)에서 접근하면 그 내용이 훤히 다 보이게 되고 그렇게 되면 프로젝트 내부에서 보안상 중요하다고 여겨질 수 있는 정보(디비 접속 정보)를 외부에서 보는 것이 가능해지게 되기 때문에 기본적으로 내가 특별하게 허용하지 않은 Directory의 접근은 제한해두는 것이 바람직하다.

## mod_jk
* 기본적으로 정적인 페이지만을 처리한다고 하면 아파치만을 사용하겠지만 동적이 서비스를 제작하고 있다면 WAS를 따로 두고 개발을 했을 것이다. 따라서 우리는 정적인 리소스와 동적인 서비스를 분할해서 WS와 WAS의 부하를 각각 분할시켜서 안정적인 서비스를 만드는 것을 목표로 두고 있다.

* 그중에서 mod_jk는 apache-tomcat-connector라고도 불리는데 이 모듈은 별도의 설치를 요구하며 apache와 톰캣을 연동시켜주는 역할을 한다. 아파치와 톰캣의 버전에 따라서 받아야 하는 모듈의 버전이 다를 수 있으니 반드시 아파치와 톰캣의 버전을 확인해 줄것을 요청한다.
다운로드 링크 : [mod_jk](https://www.apachelounge.com/download/)

* 위에서 VirtualHost와 Directory를 통해서 간단한 배포를 진행했으나 지금은 조금 더 복잡하다. 이유는 아파치가 그냥 단순히 요청이 들어온 파일만을 제공하는 것이 아니라 해당 요청 경로를 톰캣에게 직접 요청을 보내야 하기 때문이다. 따라서 톰캣 컨테이너에 올라가 있는 프로젝트의 정보 혹은 톰캣 자체의 정보를 아파치에게도 전달해줘야할 필요가 있다.

* **httpd.config 파일에서 JkWorkersFile 에 workers.properties의 경로를 절대 경로로 넣어주어야 한다.**

_workers.properties_
```
    worker.list=sample // 톰캣 하나당 하나의 이름을 부여하는 곳.
    worker.sample.port=8001 // 연동하고자 하는 톰캣이 가지는 ajp 포트번호
    worker.sample.host=localhost // 톰캣을 가지고 있는 곳!(보통 자기 자신)
    worker.sample.type=ajp13 // ajp프로토콜을 이용해서 ws(아파치)와 was(톰캣)이 서로 통신하겠다는 내용.
```

* 위의 내용은 apache와 톰캣을 연동할때 가장 중요하게 여겨지는 workers.properties 파일이다. 이 안에는 아파치와 연동되고자 하는 톰캣의 정보가 들어가 있으며 가장 중요하게 봐야 하는 점은 ajp가 무엇인가이다.

* 나머지의 설정은 위의 VirtualHost와 Directory와 동일하게 적용할 수 있다.

### AJP(Apache JServ Protocol)이란?
* AJP는 웹서버 뒤에서 동작하고 있는 컨테이너인 톰캣이 웹서버인 아파치에게 웹에서 들어오는 요청에 대한 권한을 위임하는 프로토콜이다.
* 주로 여러 웹 서버로부터 여러개의 어플리케이션 서버로 로드 밸런싱을 유지하기 위해서 사용한다.(이건 조금 더 공부를 해야...) 만일 이러한 경우로 사용되는 경우 리버스 프록시로써 동작시키게 되도록 하기 위해서 AJP프로토콜을 많이 이용한다고 한다.


참고
1. [WEBTERROR.net](http://webterror.net/?p=1609)
2. [IT 지식 데이터베이스](http://itmemo.tistory.com/238)
3. [Toward the Developer](http://joont.tistory.com/46)