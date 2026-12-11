---
description: 전 세계를 휩쓴 혁신 방식, 스왑 없이 교환 가능, 거래 쿨다운으로 샌드위치 공격 방지.
---

# ERC-314 토큰

## 영상 튜토리얼

{% embed url="https://youtu.be/EJruZv9vP_w" %}

## 1. 소개

314 프로토콜은 새로운 실험적 토큰 표준으로, 사용자가 거래할 때 드는 높은 수수료와 번거로운 승인 절차를 줄이는 것을 목표로 합니다. 기존 Swap과 달리 314 프로토콜은 '전송이 곧 거래'라는 새로운 효과를 구현했습니다.

* 매수: 사용자가 BNB를 컨트랙트 주소로 보내면 토큰을 받습니다.
* 매도: 사용자가 토큰을 컨트랙트 주소로 보내면 BNB를 받습니다.
* 거래 쿨다운: 사용자는 30초 안에 한 번만 거래할 수 있습니다.
* 풀 잠금: 설정한 블록 범위에서는 프로젝트 측이 풀을 제거할 수 없습니다.

## 2. 진행 단계

안내: 먼저 MetaMask 지갑 확장 프로그램을 설치하세요. 튜토리얼: [https://docs.gtokentool.com/fu-zhu-xin-xi/metamask-installation](https://docs.gtokentool.com/fu-zhu-xin-xi/metamask-installation)

### (1) 지갑 연결

생성 페이지 [https://token.gtokentool.com/#/](https://token.gtokentool.com/#/)에 들어가 오른쪽 위를 눌러 MetaMask 지갑을 연결하고 메인넷으로 전환합니다(여기서는 BSC 테스트넷을 예로 듭니다).

참고: 퍼블릭 체인은 기본적으로 지갑이 위치한 체인을 따릅니다.

완료하면 아래 그림처럼 '지갑 주소'가 표시됩니다.

<figure><img src="https://lh7-us.googleusercontent.com/2gNL5Tmk66SC-5n-yP0q19PqA9mMByVVBFVPL06RtlpuPGp4dEzc1c7pNFsAV9SFE-9jfi-XGST3CXL4XZ524Jd2rHHPLsjaObZ-2doNmmVO4DZvMmjZDrlrcwKdYdLDnH4a9hUHSpjFIUreeHG3dF4" alt=""><figcaption><p>지갑 연결</p></figcaption></figure>

### (2) 토큰 모드 선택

드롭다운을 눌러 'ERC314'를 선택합니다.

<figure><img src="https://lh7-us.googleusercontent.com/qvc8KnVqywG9WzZDdcABeWpjHI5qO6CEHBQbDGj4r3lxOMc7HRcIUpQeqBqp-OecfoB6W6m2fbnxEX1OuJfHmIPE1PKqx_9oI9DZGUrUTJfRWHC-2dmQi6oOytQRWcorwnctEYmX3mEAlXYV5Pd4PlI" alt=""><figcaption><p>ERC314 선택</p></figcaption></figure>

### (3) 토큰 정보 입력

토큰 정보를 차례로 입력합니다. 'G TOKEN'이라는 토큰을 만든다고 가정하면 다음과 같이 입력합니다.

* **토큰 전체 이름:**&#x47; TOKEN
* **토큰 심볼:**&#x47; T
* **소수점 자릿수:**&#x31;8(소수점 이하 자릿수)
* **총 공급량:**&#x31;0000(토큰 수량)
* **마케팅 수수료(%):**&#x32;(정수)
* **소각 수수료(%):**&#x32;(정수)
* **마케팅 지갑 주소:**&#x30;x89ed16F6BCb78d05d38E4765C10CF89e2a782D77
* **유동성 토큰 잔액 입력:**&#x32;000(풀에 추가할 토큰 수량, 총 공급량을 넘지 않도록)
* **N시간 잠금:**&#x33;7025
* **보유자 배당 수수료(%):**&#x33;(정수)
* **최소 보유자 배당 수량:**&#x31;000
* **매시간 기본 풀 소각(‰):**&#x35;

<figure><img src="https://lh7-us.googleusercontent.com/8b8YwuccKdRGR7aP1j0k-ae-xjdyBDw7Ylspd1UZQxkG86WRUVu49i5MNrK_ELZVMN3nT9rgsuXcSGAar794UxHt2rLLULRwZ9ovb1BLUmQFREvBTo2qtaAOWrej4rQOCxFalzf9LgOJfAACh_KEaHk" alt="" width="563"><figcaption><p>토큰 정보 입력</p></figcaption></figure>

입력이 끝나면 '`토큰 생성`'을 누르고 Gas를 지불하면 완료됩니다.

## 자주 묻는 질문

### Q: 전송은 되는데 거래는 안 되는 이유는 무엇인가요?

**A:** 토큰 생성 후에는 전송만 가능하고 거래는 안 됩니다. 거래하려면 PancakeSwap에서 유동성 풀을 만들어야 합니다. 튜토리얼: [https://docs.gtokentool.com/qu-zhong-xin-hua-jiao-yi/create-liquidity](https://docs.gtokentool.com/qu-zhong-xin-hua-jiao-yi/create-liquidity)

### Q: 마케팅 지갑과 보유자 배당은 어떤 코인으로 지급되나요?

**A:** 마케팅 지갑과 보유자 배당은 해당 체인의 Gas 코인으로 지급합니다(BNB Chain이면 BNB).

### Q: 권한을 포기해도 마케팅 지갑 기능이 남나요?

**A:** 마케팅 지갑과 권한 지갑이 같다고 가정할 때, 권한을 포기해도 마케팅 지갑 기능 사용에는 영향이 없으며 풀 추가, 풀 제거, 유동성 제어도 계속 가능합니다.

### Q: 초기 토큰 가격은 어떻게 계산하나요?

**A:** 초기 가격 = '유동성 토큰 잔액' : '최초 BNB 입금 수량'.

### Q: 314 프로토콜을 USDT나 WBNB로 거래하거나 페어링할 수 있나요?

**A:** 지원하지 않습니다. 314 프로토콜 거래는 BNB로만 가능합니다.

### Q: Ave에서 K선이 표시되지 않는 이유는 무엇인가요?

**A:** Ave에 지연이 있어 풀을 만든 뒤 여러 번 거래해야 K선이 표시됩니다.

### GTokenTool 연결 <a href="#lian-jie-gtokentool" id="lian-jie-gtokentool"></a>

* **Telegram 커뮤니티**: [공식 그룹 참여하기](https://t.me/gtokentool)
* **Twitter (X)**: [최신 소식 팔로우하기](https://x.com/gtokentool)
* **공식 문서**: [GitBook 문서 보기](https://docs.gtokentool.com/)
* **오픈소스 코드**: [GitHub 저장소 방문하기](https://github.com/Gtokentool/docs/blob/master/SUMMARY.md)
* **영상 튜토리얼**: [YouTube 채널 구독하기](https://www.youtube.com/@GTokenTool)

> 리스크 안내 및 면책 조항
>
> GTokenTool은 사전 통지 없이 언제든지 전적인 재량으로 본 공지를 수정, 변경 또는 취소할 권리를 보유합니다.
>
> 위 정보는 참고용이며, GTokenTool은 본 플랫폼의 어떠한 가상 자산, 제품 또는 프로모션에 대해서도 추천이나 보증을 하지 않습니다. 가상 자산의 가격 변동성은 매우 크며, 가상 자산 투자·거래에는 큰 리스크가 따릅니다. **신중하게 투자하세요.**
