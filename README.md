# NetworkNotes

백엔드 개발을 하면서 자주 부딪히는 **네트워크 기초**를 정리한 노트입니다.
계층 구조와 주소 체계(IP, MAC)에서 시작해, 주소를 찾고 나눠 주는 프로토콜(ARP, DHCP, DNS), 진단(ICMP), 주소 변환(NAT)까지 다룹니다. 끝으로 개발할 때 늘 쓰는 `localhost`와 리눅스의 이름 해석 구조를 따로 깊게 팠습니다.

![TCP/IP](https://img.shields.io/badge/TCP%2FIP-5A4FCF)
![Linux](https://img.shields.io/badge/Linux-FCC624?logo=linux&logoColor=black)
![systemd-resolved](https://img.shields.io/badge/systemd--resolved-2A2A2A)
![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white)

> 2025년 6월부터 2026년 7월까지 정리했습니다.

<br>

## 목차

- [한눈에 보기](#한눈에-보기)
- [먼저 읽어 볼 만한 글](#먼저-읽어-볼-만한-글)
- [노트](#노트)

<br>

## 한눈에 보기

<p align="center">
  <img src="docs/images/overview.png" alt="TCP/IP 계층별 노트: 응용(DNS · DHCP · localhost) → 인터넷(IP · ICMP · NAT) → 링크(MAC · ARP), 그리고 리눅스의 이름 해석" width="100%">
</p>

<br>

## 먼저 읽어 볼 만한 글

**[리눅스의 이름 해석: "자기 자신을 위한 DNS"](<linux-dns-local-resolver.md>)**

- 기본 상태의 리눅스가 DNS 서버가 아니라 스텁 리졸버라는 점
- `systemd-resolved`가 `127.0.0.53`에만 바인딩되는 이유
- `/etc/resolv.conf`가 환경에 따라 세 가지 모습을 갖는 이유
- Docker 내장 DNS(`127.0.0.11`)가 같은 패턴을 반복하는 방식
- 이 구조가 `HOSTS.TXT` 시대에서 이어져 온 흐름

<br>

## 노트

| 노트 | 내용 |
|---|---|
| [OSI 7계층과 TCP/IP 4계층](<osi7 and tcip4 layers.md>) | 두 모델의 계층 대응과 각 계층의 역할 |
| [IP](<ip.md>) | 주소 체계, 사설 IP 대역, 패킷 전달 |
| [MAC 주소](<mac.md>) | 2계층 식별자의 구조와 쓰임 |
| [ARP](<arp.md>) | IP로 MAC을 찾는 과정, ARP 캐시와 ARP 스푸핑 |
| [DHCP](<dhcp.md>) | IP 주소가 자동으로 할당되는 4단계(DORA) |
| [DNS](<dns.md>) | 도메인 이름이 IP로 바뀌는 과정과 레코드 종류 |
| [ICMP](<icmp.md>) | ping과 traceroute가 쓰는 진단·오류 메시지 |
| [NAT](<nat.md>) | 사설 IP와 공인 IP 변환, 포트 변환(PAT) |
| [localhost와 loopback](<localhost domain and loopback.md>) | 이름(`localhost`)과 인터페이스(loopback)의 차이 |
| [리눅스의 이름 해석](<linux-dns-local-resolver.md>) | 스텁 리졸버, `systemd-resolved`, 컨테이너 DNS |
