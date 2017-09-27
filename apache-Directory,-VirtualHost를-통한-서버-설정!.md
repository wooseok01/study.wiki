## VirtualHost란
* VirtualHost란 하나의 서버에서 2개의 도메인을 이용해서 서로 다른 서비스를 런칭하려고 하는 경우에 사용될 수 있는 가상 호스트이다. 기본적으로 하나의 서버에서 하나의 서비스 혹은 도메인만을 사용한다고 하면 VirtualHost를 반드시 써야 하는 것은 아니며 DocumentRoot와 Directory 설정만을 이용하는 것도 가능하다.

```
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

* 위의 내용은 하나의 서버에서 example.com과 example2.com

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

