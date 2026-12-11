---
description: '로컬에서 생성한 중계 주소를 여러 번 거쳐 SOL 전송. 서비스 요금 0.0001 SOL/중계 주소.'
---

# SOL 중계 전송 튜토리얼

GTokenTool의 **중계 전송**(플랫폼 사이드바의 **일괄 도구** 모듈)은 로컬에서 생성한 여러 중계 주소를 통해 SOL을 결제 지갑에서 몇 차례 홉을 거쳐 최종 수취 주소로 보냅니다. 직접 연관성을 낮춰야 하는 전송 경로에 적합합니다.

서비스 요금은 **0.0001 SOL/중계 주소**입니다. 홉마다 기본 네트워크 수수료 약 **0.000005 SOL**과 선택 Jito 뇌물 팁(기본 0.0001, 고속 0.0003, 초고속 0.0008, 사용자 정의)이 추가됩니다. 도착액은 대략 입력 금액 − 서비스 요금 × 중계 수 − 홉당 기본 수수료 − 홉당 Jito 팁입니다.

## 준비 사항

1. Solana 지갑([Phantom 지갑 설치 튜토리얼](https://docs.gtokentool.com/solana/auxiliary-tutorial/phantom-wallet-installation)) 또는 결제 개인키.
2. 최종 수취 주소(반복 확인, 출처 불명의 '최근 전송' 기록에서 복사하지 마세요).
3. 결제 지갑에 전송 원금, 서비스 요금, 네트워크 수수료, Jito 팁을 낼 충분한 SOL.
4. 네트워크는 **Solana Mainnet** 선택. 시연 스크린샷은 실제 연결이 안 되어 있을 수 있으므로 실제로는 메인넷을 선택하세요.

## 진행 단계

### 1. 중계 전송을 열고 결제 소스 선택

페이지 [https://sol.gtokentool.com/zh-CN/walletManagement/relayTransfer](https://sol.gtokentool.com/zh-CN/walletManagement/relayTransfer)을 엽니다.

결제 지갑은 '지갑' 또는 '개인키'를 선택할 수 있습니다. 연결하거나 가져온 뒤 '새로고침'을 누릅니다.

<figure><img src="../../.gitbook/assets/en-solwal-relay-source.png" alt="결제 소스"><figcaption><p>결제 소스: 지갑 또는 개인키. 오른쪽은 전송 경로</p></figcaption></figure>

### 2. 전송 수량, 횟수, 최종 수취 주소 입력

* **전송 수량**: 예: 기본 0.1 SOL.
* **최종 수취 지갑**: 종점 주소 입력.
* **전송 횟수**: 프리셋 10 / 50 / 100 / 200 / 500 또는 사용자 정의(중계 주소 개수).

아래에 예상 Gas 손실, 예상 서비스 요금, 예상 도착액이 표시됩니다. 예상 도착액이 너무 작으면 실패할 수 있으니 충분한지 확인하세요.

<figure><img src="../../.gitbook/assets/en-solwal-relay-params.png" alt="전송 파라미터"><figcaption><p>전송 수량, 최종 수취 지갑, 전송 횟수</p></figcaption></figure>

### 3. Jito 팁과 거래 롤백 설정(선택)

뇌물 팁은 기본 0.0001, 고속 0.0003, 초고속 0.0008 또는 사용자 정의입니다. '거래 롤백'은 기본 꺼짐이며 켜면 실패 시 Gas를 받지 않지만 더 높은 Jito 번들 팁(페이지 실측 약 0.0008 SOL 이상)을 내야 하므로 일반적으로 켜지 않는 것을 권장합니다.

<figure><img src="../../.gitbook/assets/en-solwal-relay-tip.png" alt="고급 설정"><figcaption><p>거래 롤백과 뇌물 팁</p></figcaption></figure>

### 4. 중계 지갑 생성 후 니모닉 반드시 저장

'중계 지갑 생성'을 누릅니다. 도구가 **로컬**에서 중계 경로를 생성합니다.

{% hint style="danger" %}
생성 후 즉시 중계 지갑 니모닉을 다운로드하거나 오프라인 저장하세요. 니모닉은 개인키와 같습니다. 저장하지 않고 전송하면 중단 시 자금이 중계 주소에 남아 복구가 어려울 수 있습니다. '기존 니모닉이 있나요? 작업 복구'로 중단 후 이어갈 수도 있습니다.
{% endhint %}

<figure><img src="../../.gitbook/assets/en-solwal-relay-generate.png" alt="중계 지갑 생성"><figcaption><p>중계 지갑 생성. '작업 복구'로 중단된 전송을 이어갈 수 있음</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/en-solwal-relay-restore-modal.png" alt="중단 작업 복구"><figcaption><p>중단 작업 복구: 12/24단어 붙여 넣기</p></figcaption></figure>

### 5. 경로 확인 후 전송 시작

경로 예시: 시작 → N개 중계 주소 → 종점. 니모닉을 저장했고 수취 주소가 맞는지 다시 확인한 뒤 전송을 시작하고 지갑에서 서명합니다. 요금 행: **0.0001 SOL/주소**.

<figure><img src="../../.gitbook/assets/en-solwal-relay-path.png" alt="전송 경로와 예상 요금"><figcaption><p>전송 경로와 예상 요금</p></figcaption></figure>

{% hint style="info" %}
이 도구는 로컬에서 실행됩니다. 중계 니모닉을 오프라인으로 저장하세요. 플랫폼이 대신 보관하지 않습니다.
{% endhint %}

## 결과와 주의사항

* 종점 주소가 예상에 가까운 SOL을 받고 [Solscan](https://solscan.io)에서 경로를 추적할 수 있으면 완료입니다.
* 실제 네트워크 수수료는 약간 변동될 수 있습니다.
* 중계 니모닉을 잃고 작업이 중단되면 이어가거나 남은 자금을 찾지 못할 수 있습니다.

## 자주 묻는 질문

### Q: 일반 전송과 무엇이 다른가요?

**A:** 일반 전송은 A에서 B로 바로 보내고 중계 전송은 로컬에서 생성한 여러 중계 주소를 거쳐 종점에 도착합니다.

### Q: 중계 주소마다 미리 SOL을 보내야 하나요?

**A:** 아닙니다. 도구가 경로대로 실행하며 결제 지갑 잔액이 모든 요금과 원금을 감당하면 됩니다.

### Q: 중간에 실패하면 어떻게 하나요?

**A:** 니모닉을 저장했다면 '기존 니모닉이 있나요? 작업 복구'로 이어갈 수 있습니다. 저장하지 않았다면 위험이 매우 큽니다.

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
