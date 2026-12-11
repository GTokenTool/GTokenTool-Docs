---
description: '현재 지갑 또는 가져온 지갑의 토큰을 대상 주소로 이전. 서비스 요금 약 0.001 SOL/지갑.'
---

# Solana 자산 이전 튜토리얼

GTokenTool의 **지갑 자산 이전** 도구는 원본 지갑의 토큰을 대상 수취 주소로 옮깁니다. **단일 지갑**(현재 연결 지갑)과 **다중 지갑**(가져온 뒤 일괄 이전)을 지원하며 지갑 교체, 수거, 위험 격리에 적합합니다.

플랫폼은 페이지에 임시로 **약 0.001 SOL/지갑**을 표시합니다(도움말은 토큰 계정 1개를 옮길 때 0.001 SOL, 페이지는 0.001 SOL/지갑으로 추정). 수취 측에 해당 토큰 계정이 없으면 발신 측이 계정마다 약 **0.00204 SOL** 렌트를 추가 지불합니다. 이 도구는 빈 토큰 계정을 **닫지 않고** 렌트를 **반환하지 않습니다**.

## 준비 사항

1. Solana 지갑([Phantom 지갑 설치 튜토리얼](https://docs.gtokentool.com/solana/auxiliary-tutorial/phantom-wallet-installation)).
2. 원본 지갑에 서비스 요금, 네트워크 수수료, 수취 측 신규 토큰 계정 렌트를 낼 SOL.
3. 정확한 수취 주소(반복 확인, 온체인 전송은 되돌릴 수 없음).
4. 네트워크는 **Solana Mainnet** 선택. 시연 스크린샷은 'Connect'로 표시되고 실제 연결이 안 되어 있을 수 있으므로 실제로는 연결하고 메인넷을 선택하세요.

## 진행 단계

### 1. 이전 페이지를 열고 지갑 연결

페이지 [https://sol.gtokentool.com/zh-CN/walletManagement/migrateAssets](https://sol.gtokentool.com/zh-CN/walletManagement/migrateAssets)을 엽니다.

오른쪽 위에서 **Solana Mainnet**을 선택하고 'Connect'로 지갑을 연결합니다.

<figure><img src="../../.gitbook/assets/en-solwal-migrate-source.png" alt="단일 지갑 자산 이전"><figcaption><p>원본 지갑: 단일 지갑 / 다중 지갑</p></figcaption></figure>

### 2. 단일 지갑: 자산 체크 후 수취 주소 입력

기본 '단일 지갑' 모드는 현재 연결 지갑을 스캔합니다. '목록 새로고침'을 누르고 '전체 선택' 또는 항목별 체크를 하며 필요하면 'SOL 이전 포함'을 켭니다.

'수취 주소를 입력하세요'에 대상 주소를 입력합니다. 하단에 선택 지갑 수, Token 수, 예상 요금이 집계됩니다.

<figure><img src="../../.gitbook/assets/en-solwal-migrate-list.png" alt="토큰 목록"><figcaption><p>목록 새로고침, 자산 체크, 'SOL 이전 포함'</p></figcaption></figure>

### 3. 다중 지갑: 가져온 뒤 이전(선택)

'다중 지갑'으로 전환하고 '지갑 가져오기'를 누르면 선택할 수 있습니다.

* **로컬 지갑 도우미**
* **지갑 수동 가져오기**

수동 가져오기 시 행별로 개인키를 붙여 넣거나 파일을 업로드하며 시스템이 중복을 제거합니다. '로컬 지갑 도우미에 함께 저장'을 체크할 수도 있습니다.

<figure><img src="../../.gitbook/assets/en-solwal-migrate-multi-wallet.png" alt="다중 지갑 모드"><figcaption><p>다중 지갑 모드: 가져온 뒤 일괄 이전</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/en-solwal-migrate-import-menu.png" alt="지갑 가져오기 메뉴"><figcaption><p>가져오기 메뉴: 로컬 지갑 도우미 / 수동 가져오기</p></figcaption></figure>

<figure><img src="../../.gitbook/assets/en-solwal-migrate-import-modal.png" alt="지갑 가져오기 팝업"><figcaption><p>수동 가져오기: 한 줄에 개인키 하나, 파일 업로드 가능</p></figcaption></figure>

{% hint style="warning" %}
개인키는 로컬 서명에만 사용됩니다. 개인키가 관련된 작업을 마친 뒤 지갑 교체를 권장하며 신뢰할 수 없는 환경에서 개인키를 붙여 넣지 마세요.
{% endhint %}

### 4. 요금 확인 후 이전

수취 주소와 체크한 자산이 맞는지 확인하고 이전 버튼을 눌러 지갑에서 서명을 확인합니다. 실제 네트워크 수수료는 약간 변동될 수 있으므로 온체인 결과를 기준으로 합니다.

<figure><img src="../../.gitbook/assets/en-solwal-migrate-receive.png" alt="수취 주소와 요금"><figcaption><p>수취 주소, 집계, 요금. Connect 후 서명</p></figcaption></figure>

## 결과와 주의사항

* 대상 주소에서 [Solscan](https://solscan.io)으로 해당 자산 입금을 볼 수 있으면 이전이 성공한 것입니다.
* 요금은 페이지 하단 안내를 기준으로 합니다(약 0.001 SOL/지갑; 수취 측 신규 ATA 약 0.00204 SOL/개, 발신 측 지불).
* 이전은 자산 이체만 하며 토큰 컨트랙트 권한을 바꾸지 않고 빈 계정을 닫거나 렌트를 돌려주지도 않습니다. 렌트를 회수하려면 [렌트 회수](rent-withdrawal.md)를 사용하세요.

## 자주 묻는 질문

### Q: 이전이 토큰 권한이나 에어드롭 권리에 영향을 주나요?

**A:** 일반적으로 없습니다. 보유 자산을 새 주소로 옮길 뿐이며 컨트랙트와 권한 구성은 그대로입니다. 소각·매도하지 않았다면 보유 관련 권리는 주소를 따라갑니다.

### Q: 예상 요금과 실제가 다른 이유는 무엇인가요?

**A:** 수취 측에 토큰 계정이 없으면 렌트를 더 내고 네트워크 수수료도 변동합니다. 거래 실행 후를 기준으로 하세요.

### Q: 빈 계정을 닫아 렌트를 돌려받을 수 있나요?

**A:** 이 도구는 빈 계정을 닫지 않습니다. 렌트 회수 페이지에서 처리하세요.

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
