---
description: 'Sui 지갑 일괄 생성: 로컬에서 주소와 개인키를 생성하고 Excel로 백업.'
---

# Sui 일괄 지갑 생성 튜토리얼

수동으로 여러 Sui 지갑을 만들고 니모닉을 백업하는 일은 매우 번거롭습니다. GTokenTool의 일괄 지갑 생성 도구는 수량만 입력하면 브라우저 로컬에서 지갑 주소와 개인키를 생성하고 Excel 표로 내보내 일괄 전송이나 마켓 메이킹 도구에 가져오기 편합니다.

일괄 생성은 전 과정이 브라우저 로컬에서 완료되어 서버를 거치지 않고 요금도 없습니다.

## 영상 튜토리얼

{% embed url="https://www.youtube.com/watch?v=DC1uqo8N6UU" %}

## 준비 사항

1. 신뢰할 수 있는 PC. 생성 전 네트워크를 끊는 것을 권장합니다.
2. Chrome, Edge 등 주요 브라우저로 [https://sui.gtokentool.com](https://sui.gtokentool.com/) 접속.
3. 이 도구는 지갑 연결이 필요 없고 SUI도 소모하지 않습니다.
4. 생성 후 즉시 Excel로 내보내 개인키를 오프라인 백업하세요. 페이지를 새로고침하면 내보내지 않은 지갑은 복구할 수 없습니다.

## 진행 단계

### 1. 일괄 지갑 생성 페이지 열기

[https://sui.gtokentool.com/zh-CN/walletManagement/batchCreateWallet](https://sui.gtokentool.com/zh-CN/walletManagement/batchCreateWallet)을 엽니다.

<figure><img src="../.gitbook/assets/en-sui3-wallet-batch-form.png" alt="일괄 지갑 생성 페이지"><figcaption><p>일괄 지갑 생성 페이지: 수량 입력</p></figcaption></figure>

### 2. 수량 입력 및 지갑 생성

생성할 지갑 수를 입력하고 '지갑 생성'을 누릅니다. 브라우저가 로컬에서 주소와 개인키를 생성해 아래 표에 표시합니다.

<figure><img src="../.gitbook/assets/en-sui3-wallet-batch-generated.png" alt="지갑 생성 결과"><figcaption><p>지갑 생성: 주소와 개인키 목록</p></figcaption></figure>

### 3. Excel 내보내기 및 백업

'Excel 내보내기'를 눌러 주소와 개인키를 로컬에 저장합니다. 오프라인 백업을 권장하며 클라우드나 메신저에 업로드하지 마세요.

## 결과와 주의사항

* 일괄 지갑 생성은 공익 기능으로 **요금이 없습니다**.
* 개인키는 생성과 이후 가져오기에만 쓰이며 생성 과정이 브라우저 로컬에서 완료되어 플랫폼은 저장하지 않습니다.
* 생성한 지갑은 임시 지갑으로 사용하고 핵심 자산을 넣지 마세요.
* 페이지를 새로고침하거나 닫으면 내보내지 않은 지갑을 복구할 수 없으므로 반드시 먼저 내보내 백업하세요.
* 일괄 전송, 시가총액 봇 등 도구에 가져온 뒤 소액으로 먼저 테스트하세요.

## 자주 묻는 질문

### Q: 지갑이 로컬에서 생성되나요?

**A:** 그렇습니다. 주소와 개인키가 브라우저 로컬에서 생성되고 서버를 거치지 않습니다. 그래도 네트워크를 끊고 신뢰할 수 있는 기기에서 사용하는 것을 권장합니다.

### Q: 내보낸 개인키 형식은 무엇인가요?

**A:** 표에 지갑 주소와 Base64 개인키 두 열이 포함되며 플랫폼 일괄 도구에 바로 가져올 수 있습니다.

### Q: 일괄 지갑 생성은 안전한가요?

**A:** 생성 과정이 로컬에서 완료되고 플랫폼은 개인키를 저장하지 않습니다. 위험은 주로 기기 환경과 개인키 보관에서 비롯되므로 전용 기기를 쓰고 즉시 내보내 오프라인 저장하며 스크린샷이나 전달을 피하세요.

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
