# 1주차: VLAN, 트렁크, VLAN 간 라우팅

## 장비
2911 라우터 1대(R1), 2960 스위치 3대(SW1~SW3), PC 3대, 서버 1대

## 케이블
| 시작 | 끝 | 종류 |
| --- | --- | --- |
| R1 G0/0 | SW1 G0/1 | Straight-Through |
| SW1 Fa0/1 | SW2 Fa0/24 | Cross-Over |
| SW1 Fa0/2 | SW3 Fa0/24 | Cross-Over |
| PC1 | SW2 Fa0/1 | Straight-Through |
| PC2 | SW2 Fa0/2 | Straight-Through |
| PC3 | SW2 Fa0/11 | Straight-Through |
| Server | SW3 Fa0/1 | Straight-Through |

## 단말 IP (마스크 255.255.255.0)
| 단말 | IP | 게이트웨이 |
| --- | --- | --- |
| PC1 | 192.168.10.11 | 192.168.10.1 |
| PC2 | 192.168.10.12 | 192.168.10.1 |
| PC3 | 192.168.20.11 | 192.168.20.1 |
| Server | 192.168.30.11 | 192.168.30.1 |

## 순서
1. VLAN 생성과 액세스 포트: `show vlan brief`
2. 트렁크: `show interfaces trunk`
3. R1 서브인터페이스: `show ip interface brief`
4. PC1에서 PC2, PC3, Server로 ping

설정 예제는 `configs/`에 있습니다. 먼저 직접 입력해 보고 비교합니다.

## 스스로 답하기
- 액세스 포트와 트렁크 포트는 무엇이 다른가?
- 라우터가 없으면 PC1에서 PC3로 왜 통신할 수 없는가?
- `encapsulation dot1Q 10`은 무슨 일을 하는가?
