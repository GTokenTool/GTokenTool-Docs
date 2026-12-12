---
description: '여러 지갑 주소의 BNB 또는 BEP20 토큰을 원클릭으로 지정한 주소에 모아 자산을 효율적으로 통합 관리.'
---

# 일괄 수거

**GTokenTool**의 **일괄 수거 도구**는 여러 지갑 자산을 원클릭으로 빠르게 모으는 강력한 자금 통합 도구입니다. **특정 자산 수거, 다중 주소 개인키 가져오기, 전 과정 자동 실행**을 지원해 흩어진 자산을 즉시 한곳에 모읍니다. 자금 관리를 단순화하고 통합 효율을 크게 높이며 진입 장벽이 매우 낮습니다. 다수의 서브 지갑을 보유한 **Web3 투자자, 에어드롭 전문가, 자산 관리 팀**에게 특히 적합한 지갑 매트릭스 최적화 및 자금 회수 필수 도구입니다.

## 동영상 튜토리얼

{% embed url="https://youtu.be/56z-yi6AK6I" %}

## 준비 사항

* 수거할 원본 지갑 개인키, 한 줄에 하나.
* 수취 주소와 수거할 자산.
* 각 원본 지갑에 Gas를 낼 소량의 네이티브 코인.

## 진행 단계

### 1. 수거 설정 입력

[일괄 수거](https://gtokentool.com/collection?chainId=56)를 열고 토큰 주소를 비우면 네이티브 코인을 수거합니다. '수거 대상'에 목표 주소를 입력하고 '지갑당 이체량'을 비우면 Gas를 남기고 전액을 보냅니다.

<figure><img src="../.gitbook/assets/en-ft-sweep-settings.png" alt=""><figcaption><p>토큰 주소, 수거 대상, 지갑당 수량</p></figcaption></figure>

### 2. 원본 지갑 가져오기

지갑마다 한 줄에 개인키를 입력하거나 쉼표/공백으로 구분합니다. 개인키는 페이지 메모리에서 로컬 서명에만 쓰이고 업로드·저장되지 않으며, 가져오면 인식된 지갑과 잔액이 나열됩니다.

<figure><img src="../.gitbook/assets/en-ft-sweep-wallets.png" alt=""><figcaption><p>가져온 뒤 인식된 지갑과 잔액 표시</p></figcaption></figure>

### 3. 수거 시작 및 지갑 확인

목표 주소와 지갑 수를 확인하고 '수거 시작'을 누릅니다. 각 지갑이 Gas를 직접 부담하며 잔액이 부족한 지갑은 건너뛰고 이유를 설명합니다.

<figure><img src="../.gitbook/assets/en-ft-sweep-submit.png" alt=""><figcaption><p>확인 후 수거 시작</p></figcaption></figure>

## 결과와 주의사항

* 도구가 여러 원본 지갑의 자산을 한 수취 주소로 모읍니다.
* 개인키는 로컬에서만 서명합니다. 수거 전용 서브 지갑을 사용하고 장기 자산 지갑은 쓰지 마세요.
* 수거 전에 소액으로 시험해 자산과 주소가 맞는지 확인하세요.

## 자주 묻는 질문

### Q: 일괄 수거는 어떤 자산을 지원하나요?

**A:** BSC의 BNB와 모든 BEP20 표준 토큰을 지원하며 한 번에 한 가지 자산만 수거할 수 있습니다.

### Q: 주소를 잘못 입력하면 자산을 되찾을 수 있나요?

**A:** 온체인 거래는 되돌릴 수 없으며 주소가 온체인에 제출되면 취소·변경할 수 없으므로 사용 전에 수취 주소를 반드시 확인하세요.

### Q: 수수료는 얼마인가요?

**A:** EVM 사이트(BNB Chain, Ethereum, Base 등)의 일괄 수거는 현재 플랫폼 서비스 요금이 없고 각 지갑의 온체인 Gas만 지불합니다. 따라서 각 지갑에 네이티브 코인을 조금 남겨야 하며 그렇지 않으면 거래가 실패합니다. Solana, TON, Sui, Tron 사이트의 수거는 각자 기준으로 요금을 받으며 [서비스 요금](../fu-wu-fei-yong.md)을 참고하세요.

### GTokenTool 연결 <a href="#lian-jie-gtokentool" id="lian-jie-gtokentool"></a>

* **Telegram 커뮤니티**: [공식 그룹 참여하기](https://t.me/gtokentool)
* **Twitter (X)**: [최신 소식 팔로우하기](https://x.com/gtokentool)
* **공식 문서**: [GitBook 문서 보기](https://docs.gtokentool.com/)
* **오픈소스 코드**: [GitHub 저장소 방문하기](https://github.com/GTokenTool/GTokenTool-Docs)
* **영상 튜토리얼**: [YouTube 채널 구독하기](https://www.youtube.com/@GTokenTool)

> 리스크 안내 및 면책 조항
>
> GTokenTool은 사전 통지 없이 언제든지 전적인 재량으로 본 공지를 수정, 변경 또는 취소할 권리를 보유합니다.
>
> 위 정보는 참고용이며, GTokenTool은 본 플랫폼의 어떠한 가상 자산, 제품 또는 프로모션에 대해서도 추천이나 보증을 하지 않습니다. 가상 자산의 가격 변동성은 매우 크며, 가상 자산 투자·거래에는 큰 리스크가 따릅니다. **신중하게 투자하세요.**

