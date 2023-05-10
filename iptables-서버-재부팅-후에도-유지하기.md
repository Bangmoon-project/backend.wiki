Ubuntu에서 iptables 규칙은 시스템이 재부팅되면 기본적으로 유지되지 않습니다.
따라서 규칙을 영구적으로 유지하려면 규칙을 저장하고 재부팅할 때 자동으로 로드되도록 설정해야 합니다.

규칙을 저장하려면 다음 명령어를 사용합니다

```bash
sudo sh -c "iptables-save > /etc/iptables.rules"
```

이 명령어는 iptables 규칙을 `/etc/iptables.rules` 파일에 저장합니다.
그런 다음, `/etc/network/if-pre-up.d/iptablesload` 라는 새 파일을 만들어 다음 내용을 입력합니다.

```bash
#!/bin/sh
iptables-restore < /etc/iptables.rules
exit 0
```

이 파일은 네트워크 인터페이스가 시작될 때마다 iptables 규칙을 자동으로 로드합니다.

마지막으로, 이 새 파일을 실행 가능하도록 만들어야 합니다. 다음 명령어를 사용하여 권한을 변경합니다:

```bash
sudo chmod +x /etc/network/if-pre-up.d/iptablesload
```

이제 시스템을 재부팅하면 iptables 규칙이 유지되어야 합니다.