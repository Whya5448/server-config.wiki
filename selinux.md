웹 서버같이 [DMZ](https://lesstif.gitbooks.io/web-service-hardening/content/firewall.html#%EB%B9%84%EB%AC%B4%EC%9E%A5%EC%A7%80%EB%8C%80dmz)에 위치하는 서버는 꼭 SELinux 를 사용하는게 좋습니다.

SELinux 보안 정책의 복잡도를 줄이기 위해 웹 서버는 static content 전송이나 Reverse Proxy 로만 사용하는 것을 권장하며 이럴 경우 SELinux 정책 수정이 거의 없이(필요시 port 컨텍스트 추가 정도) 사용할 수 있습니다.

서비스에 문제가 있고 SELinux 가 원인으로 짐작될 경우 끄는 것보다는 setenforce 0 로 잠시 허용 모드로 돌려 놓고 audit2why, ausearch, sealert 등을 활용하여 원인을 찾는 것이 좋습니다.

https://lesstif.gitbooks.io/web-service-hardening/content/selinux.html