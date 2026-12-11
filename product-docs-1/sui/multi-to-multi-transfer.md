---
description: 'Sui 다대다 전송: 발신 지갑과 수취 주소를 자유롭게 조합.'
---

# Sui 다대다 전송 튜토리얼

GTokenTool 일괄 분배의 '다대다 전송'은 **여러 발신 지갑과 여러 수취 주소를 자유롭게 조합**하며 금액 통일, 수취 주소별 사용자 정의 금액, 발신 지갑 전액 전송을 지원합니다. 한 프로젝트 팀이 여러 배치의 지갑과 주소를 동시에 관리하는 데 적합합니다.

플랫폼 서비스 요금은 페이지 표시 기준, 네트워크 Gas는 별도입니다.

## 영상 튜토리얼

{% embed url="https://www.youtube.com/watch?v=DC1uqo8N6UU" %}

## 준비 사항

1. Sui Wallet(현재 이름 Slush) 설치: [Sui Wallet 설치 사용 튜토리얼](sui-wallet-qian-bao-an-zhuang-shi-yong-jiao-cheng.md).
2. 발신 지갑 개인키(한 줄에 하나, Ed25519 Sui 개인키만 지원).
3. 수취 주소 목록(한 줄에 하나, 자동 중복 제거).
4. 각 발신 지갑에 Gas를 낼 소량 SUI.

## 진행 단계

### 1. 다대다 페이지 열기

다대다 전송: [https://sui.gtokentool.com/zh-CN/batchTool/batchTransfer/manyToMany](https://sui.gtokentool.com/zh-CN/batchTool/batchTransfer/manyToMany)

오른쪽 위 네트워크가 '메인넷'인지 확인하거나 오른쪽 '이 모듈'에서 전환합니다. 페이지는 '준비 → 확정 → 일괄 전송' 세 단계입니다.

<figure><img src="../.gitbook/assets/en-sui3-sui-header.png" alt="오른쪽 위 지갑 연결"><figcaption><p>오른쪽 위 메인넷 확인 후 '지갑 연결' 클릭</p></figcaption></figure>

### 2. 토큰과 금액 모드 선택

* **토큰**: 전송할 SUI 또는 특정 토큰;
* **금액 모드**:
  * **고정 금액**: 모든 수취 주소에 같은 수량;
  * **사용자 정의 금액**: 수취 주소마다 금액 개별 설정;
  * **전액 사용**: 발신 지갑의 사용 가능 잔액 전부 전송.

### 3. 발신 지갑과 수취 주소 입력

* **발신 지갑(개인키)**: 한 줄에 개인키 하나 붙여 넣기 또는 파일 업로드, Ed25519 Sui 개인키만 지원;
* **수취 주소**: 한 줄에 하나 또는 파일 업로드, 주소는 자동 중복 제거.

<figure><img src="../.gitbook/assets/en-sui3-multisender-setup.png" alt="다대다 설정"><figcaption><p>금액 모드, 발신 지갑, 수취 주소</p></figcaption></figure>

<figure><img src="../.gitbook/assets/en-sui3-multisender-amounts.png" alt="수량과 전송"><figcaption><p>수취 주소별 수량, 잔액 조회, 발수신 매핑</p></figcaption></figure>

### 4. 수취 주소별 수량 설정

'수취 주소별 수량'에 발신 지갑이 각 수취 주소로 보낼 수량을 입력합니다(고정 금액 모드).

### 5. 잔액 조회 후 전송

'잔액 조회'를 눌러 발신 지갑 잔액과 발수신 내역을 확인하고 '확정 → 일괄 전송'으로 진행해 지갑에서 건별로 확인합니다.

## 결과와 주의사항

* 전송 후 Suiscan에서 건별로 확인할 수 있으며 페이지에 발수신 매핑과 결과가 표시됩니다.
* 개인키는 브라우저 로컬 서명에만 쓰이고 업로드되지 않으며 시작 전 내보내 백업하세요.
* 발신 지갑 잔액이 Gas를 감당하지 못하면 해당 지갑 거래가 실패할 수 있으며 보충 후 재시도하세요.
* 서비스 요금과 패키징 방식은 페이지 표시 기준이며 네트워크 Gas는 별도입니다.

## 자주 묻는 질문

### Q: 발신 지갑과 수취 주소 수가 같아야 하나요?

**A:** 아닙니다. 자유롭게 조합할 수 있으며 금액 모드와 '수취 주소별 수량'으로 전송 관계를 정합니다.

### Q: 개인키는 어떤 형식을 지원하나요?

**A:** Ed25519 Sui 개인키만 지원하며(한 줄에 하나) 지갑에서 내보내 붙여 넣거나 파일로 업로드할 수 있습니다.

### Q: 주소가 중복되면 어떻게 되나요?

**A:** 수취 주소는 자동으로 중복 제거되어 직접 처리할 필요가 없습니다.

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
