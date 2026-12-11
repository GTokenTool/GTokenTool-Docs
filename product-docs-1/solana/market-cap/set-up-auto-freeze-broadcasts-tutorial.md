---
description: '자동 동결 알림을 Telegram 그룹으로 전송.'
---

# 자동 동결 알림 설정 튜토리얼

자동 동결은 모니터링한 상황을 지정한 Telegram 그룹으로 보내 확인 후 처리할 수 있으며 자동 동결과 함께 사용할 수도 있습니다. 이 기능을 쓰려면 그룹 ID를 얻고 알림 봇을 그룹에 초대한 뒤 자동 동결 페이지로 돌아와 알림을 켜고 그룹 ID를 입력해야 합니다.

## 준비 사항

1. 사용 가능한 Telegram 계정과 알림을 받을 그룹(테스트 그룹 권장).
2. 그룹 ID. 봇으로 얻을 수 있으며 방법은 아래 단계 참고. 슈퍼그룹 ID는 보통 `-100`으로 시작합니다.
3. 자동 동결 페이지를 열어 '그룹 ID'를 입력할 준비. 설정 방법은 [Solana 자동 동결 튜토리얼](solana-auto-freeze-tutorial.md)을 참고하세요.

## 진행 단계

### 1. Telegram 그룹 ID 얻기

그룹에 <mark style="color:purple;">@raw\_data\_bot</mark>을 초대하고 `/start`를 보냅니다. 그룹 전체 정보에 그룹 ID가 포함되어 반환됩니다. 그룹 ID를 적어 두고 자동 동결 페이지에 입력하세요.

예시(숫자는 자리 표시자이므로 본인 그룹 ID로 교체):

```
P.S. Your ID: 123456789
This group ID: -100xxxxxxxxxx
```

`This group ID`가 입력할 그룹 ID입니다. 슈퍼그룹이면 보통 `-100`으로 시작합니다.

### 2. 자동 동결 알림 봇 초대

같은 그룹에 <mark style="color:purple;">@OfflineTxBot</mark>을 초대합니다. 초대 후 자동 동결 페이지에서 'Telegram 알림'을 켜고 그룹 ID를 입력해야 알림이 작동합니다.

### 3. 자동 동결 페이지에서 알림 켜고 그룹 ID 입력

자동 동결 페이지 [https://sol.gtokentool.com/zh-CN/market/autoFreeze](https://sol.gtokentool.com/zh-CN/market/autoFreeze)을 엽니다.

'모니터링 설정'에서 '고급 설정'을 엽니다(선택, 기본 접힘). 이 페이지의 'Telegram 알림'은 기본 꺼짐이므로 직접 켠 뒤 '그룹 ID'에 이전 단계에서 복사한 그룹 ID를 입력합니다. 자리 표시자는 'Telegram 그룹 ID 입력'입니다.

<figure><img src="../../.gitbook/assets/b3-autofreeze-telegram.png" alt="Telegram 알림 켜고 그룹 ID 입력"><figcaption><p>자동 동결 페이지는 Telegram 알림이 기본 꺼짐이며 켠 뒤 '그룹 ID' 입력</p></figcaption></figure>

자동 동결과 Telegram 알림은 독립 스위치입니다. 알림만 보내거나 자동 동결만 켜거나 둘 다 켤 수 있습니다. 입력 후 페이지를 열어 두세요. 아래 그림은 이전 알림 형식 예시이며 메시지 구조 참고용일 뿐 이번 작업 결과가 아닙니다.

<figure><img src="../../.gitbook/assets/Snipaste_2025-09-05_14-16-45.png" alt="Telegram 자동 동결 알림 예시"><figcaption><p>Telegram 알림 형식 예시(이번 작업 결과 아님)</p></figcaption></figure>

## 결과와 주의사항

* 그룹 ID가 틀리거나 <mark style="color:purple;">@OfflineTxBot</mark>을 초대하지 않았거나 'Telegram 알림'을 켜지 않으면 메시지를 받지 못할 수 있습니다.
* 자동 동결 페이지의 Telegram 알림은 기본 꺼짐이며 카피셀 페이지(기본 켜짐)와 다릅니다. 스위치를 먼저 켜고 그룹 ID를 입력하세요.
* 자동 동결 실행 중에는 페이지를 열어 두어야 하며 그렇지 않으면 모니터링과 알림이 중단될 수 있습니다.
* 실제 개인 ID나 그룹 ID를 공개 장소에 올리지 마세요.

## 자주 묻는 질문

### Q: 그래도 알림이 오지 않는 이유는 무엇인가요?

**A:** <mark style="color:purple;">@OfflineTxBot</mark>을 그룹에 초대했는지, 자동 동결 페이지에서 '고급 설정'을 열고 'Telegram 알림'을 켜고 올바른 그룹 ID를 입력했는지, 모니터링을 시작하고 페이지를 열어 두었는지 차례로 확인하세요.

### Q: 자동 동결 없이 Telegram 알림만 켜도 되나요?

**A:** 가능합니다. 페이지 설명대로 자동 동결과 Telegram 알림은 독립 스위치이며 알림만 보내거나 둘 다 켤 수 있습니다.

### Q: 자동 동결 페이지 어디에 그룹 ID를 입력하나요?

**A:** [Solana 자동 동결 튜토리얼](solana-auto-freeze-tutorial.md)의 해당 페이지에서 '고급 설정'을 열고 'Telegram 알림'과 '그룹 ID'를 사용합니다.

## GTokenTool 연결 <a href="#lian-jie-gtokentool" id="lian-jie-gtokentool"></a>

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
