---
description: 'Sui 일괄 수거: 여러 지갑 자산을 한 주소로 모으기.'
---

# Sui 일괄 수거 튜토리얼

GTokenTool 일괄 분배의 '다대일'은 **여러 지갑**의 자산을 **하나의 대상 주소**로 모읍니다. 원본 지갑 개인키를 가져오고 수거 수취 주소를 입력하면 일괄 실행되며 분산된 SUI나 토큰을 회수하는 데 적합합니다.

플랫폼 서비스 요금은 **0.1 SUI/원본 지갑**, 네트워크 Gas는 별도입니다. 각 원본 지갑에는 최소 0.102 SUI(0.1 서비스 요금 + 0.002 Gas 예약)가 필요하며 이보다 적으면 건너뜁니다.

## 영상 튜토리얼

{% embed url="https://www.youtube.com/watch?v=DC1uqo8N6UU" %}

## 준비 사항

1. Sui Wallet(현재 이름 Slush) 설치: [Sui Wallet 설치 사용 튜토리얼](sui-wallet-qian-bao-an-zhuang-shi-yong-jiao-cheng.md).
2. 수거할 지갑 개인키(한 줄에 하나).
3. 수거 수취 주소(모든 원본 지갑 자산이 여기로 전송).
4. 각 원본 지갑에 Gas와 서비스 요금을 낼 소량 SUI.

## 진행 단계

### 1. 다대일 페이지 열기

일괄 수거: [https://sui.gtokentool.com/zh-CN/batchTool/batchTransfer/manyToOne](https://sui.gtokentool.com/zh-CN/batchTool/batchTransfer/manyToOne)

오른쪽 위 네트워크가 '메인넷'인지 확인하거나 오른쪽 '이 모듈'에서 다른 모드에서 전환할 수 있습니다.

<figure><img src="../.gitbook/assets/en-sui3-sui-header.png" alt="오른쪽 위 지갑 연결"><figcaption><p>오른쪽 위 메인넷 확인 후 '지갑 연결' 클릭</p></figcaption></figure>

### 2. 토큰 선택 및 수거 수취 주소 입력

* **토큰**: 수거할 SUI 또는 특정 토큰;
* **수거 수취 주소**: 모든 지갑의 자산이 전송될 주소;
* **지갑당 수거 수량**: 비우면 전액, 비울 경우 네이티브 SUI는 Gas를 먼저 차감.

<figure><img src="../.gitbook/assets/en-sui3-sweep-settings.png" alt="수거 설정"><figcaption><p>수거 설정: 토큰, 수취 주소, 지갑당 수량</p></figcaption></figure>

### 3. 서비스 요금 확인

서비스 요금은 원본 지갑 기준(0.1 SUI/개)으로 해당 지갑의 수거 거래와 함께 지불됩니다. 페이지에 예상 서비스 요금 총액이 표시되며 잔액 부족·건너뜀·실패 지갑은 요금을 받지 않습니다.

<figure><img src="../.gitbook/assets/en-sui3-sweep-fee.png" alt="서비스 요금"><figcaption><p>서비스 요금: 0.1 SUI/원본 지갑</p></figcaption></figure>

### 4. 원본 지갑 가져오기

'원본 지갑 가져오기'에 한 줄에 개인키 하나를 붙여 넣거나 파일을 업로드합니다. `suiprivkey…`, Base64, Hex 형식을 지원하며 개인키는 로컬 메모리 서명에만 쓰이고 업로드되거나 브라우저 저장소에 기록되지 않습니다.

<figure><img src="../.gitbook/assets/en-sui3-sweep-import.png" alt="원본 지갑 가져오기"><figcaption><p>원본 지갑 가져오기: 개인키는 로컬 서명만</p></figcaption></figure>

### 5. 수거 시작

'수거 시작'을 누르면 배치별로 로컬 서명 후 전송하며 페이지에 인식된 지갑 수와 실행 결과가 표시됩니다.

## 결과와 주의사항

* 수거 성공 후 수취 주소 잔액이 늘고 Suiscan에서 거래를 찾을 수 있습니다.
* 서비스 요금은 **0.1 SUI/원본 지갑**이며 각 원본 지갑에 최소 0.102 SUI가 필요하고 미만이면 건너뜁니다.
* 네이티브 SUI는 실제 Gas를 시뮬레이션해 정확히 차감하며 원본 지갑 잔액을 0으로 스캔하는 것이 목표입니다.
* 수거 거래를 성공적으로 시작한 지갑만 요금을 받으며 잔액 부족·건너뜀·실패 지갑은 요금이 없습니다.
* 개인키는 로컬에서만 사용되지만 전용 임시 지갑을 쓰고 소액으로 시험한 뒤 일괄 작업하세요.

## 자주 묻는 질문

### Q: 수거 후 원본 지갑 잔액이 0인가요?

**A:** 네이티브 SUI 수거 시 Gas를 시뮬레이션해 정확히 차감하며 원본 잔액을 0으로 스캔하는 것이 목표입니다.

### Q: 일부 지갑이 건너뛰어지는 이유는 무엇인가요?

**A:** 원본 지갑 잔액이 0.102 SUI(서비스 요금 + Gas 예약) 미만이면 건너뜁니다. 잔액을 보충한 뒤 재시도하세요.

### Q: 개인키가 업로드되나요?

**A:** 아닙니다. 개인키는 이 페이지 메모리에서 로컬 서명에만 쓰이고 업로드되거나 브라우저 저장소에 기록되지 않습니다.

## GTokenTool 연결

* **Telegram 커뮤니티**: [공식 그룹 참여하기](https://t.me/gtokentool)
* **Twitter (X)**: [최신 소식 팔로우하기](https://x.com/gtokentool)
* **공식 문서**: [GitBook 문서 보기](https://docs.gtokentool.com/)
* **오픈소스 코드**: [GitHub 저장소 방문하기](https://github.com/Gtokentool/docs/blob/master/SUMMARY.md)
* **영상 튜토리얼**: [YouTube 채널 구독하기](https://www.youtube.com/@GTokenTool)

> **리스크 안내 및 면책 조항**
>
> GTokenTool은 사전 통지 없이 언제든지 전적인 재량으로 본 공지를 수정, 변경 또는 취소할 권리를 보유합니다.
>
> 위 정보는 참고용이며, GTokenTool은 본 플랫폼의 어떠한 가상 자산, 제품 또는 프로모션에 대해서도 추천이나 보증을 하지 않습니다. 가상 자산의 가격 변동성은 매우 크며, 가상 자산 투자·거래에는 큰 리스크가 따릅니다. **신중하게 투자하세요.**
