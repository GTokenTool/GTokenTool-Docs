---
description: 'Sui 유동성 잠금: LP 토큰을 블랙홀 주소로 보내 영구 잠금.'
---

# Sui 유동성 잠금 튜토리얼

유동성 잠금은 유동성 풀의 LP 토큰을 블랙홀 주소로 보내 이후 누구도 되찾을 수 없게 함으로써 커뮤니티에 유동성이 제거되지 않음을 증명하는 방법입니다. 이 튜토리얼은 지갑에서 직접 전송하는 예시이며 작업 전에 네트워크가 맞고 Gas 잔액이 충분한지 확인하세요.

## 영상 튜토리얼

{% embed url="https://www.youtube.com/watch?v=DC1uqo8N6UU" %}

## 준비 사항

1. Sui Wallet(현재 이름 Slush) 설치 및 백업 완료: [Sui Wallet 설치 사용 튜토리얼](sui-wallet-qian-bao-an-zhuang-shi-yong-jiao-cheng.md).
2. 지갑에 잠글 LP 토큰(유동성 추가 후 받은 새 토큰).
3. 지갑에 Gas용 충분한 SUI.
4. 블랙홀 주소 확인: `0x0000000000000000000000000000000000000000000000000000000000000000`

## 진행 단계

### 1. 지갑을 열고 전송 선택

지갑을 열고 `send`를 눌러 유동성 추가 후 받은 LP 토큰을 찾습니다.

<figure><img src="../.gitbook/assets/image (342).png" alt=""><figcaption></figcaption></figure>

### 2. 전송할 LP 토큰 선택

잠글 LP 토큰을 선택하고 `Next Step`을 누릅니다.

<figure><img src="../.gitbook/assets/image (343).png" alt=""><figcaption></figcaption></figure>

### 3. 블랙홀 주소 입력

전송 대상 주소에 블랙홀 주소(준비 사항 참고)를 입력하고 `Next Step`을 누릅니다.

<figure><img src="../.gitbook/assets/image (344).png" alt=""><figcaption></figcaption></figure>

### 4. 수량 선택 및 확인

전송할 수량(잠글 유동성 비율)을 선택하고 `confirm`을 눌러 지갑에서 거래를 확인합니다.

<figure><img src="../.gitbook/assets/image (346).png" alt=""><figcaption></figcaption></figure>

{% hint style="warning" %}
**주의: 이 작업은 취소할 수 없습니다.** 블랙홀 주소로 보낸 LP 토큰은 영구히 되찾을 수 없습니다.
{% endhint %}

## 결과와 주의사항

* 거래 확인 후 LP 토큰이 블랙홀 주소로 들어가 유동성이 영구히 잠깁니다.
* 잠금은 **취소할 수 없으므로** 토큰과 수량을 확인한 뒤 서명하세요.
* 블랙홀 주소는 모두 0인 주소로 어떤 개인키도 통제할 수 없으니 주소를 정확히 확인하세요.
* 잠금은 LP 토큰 소유권에만 영향을 주며 풀의 거래 기능은 바뀌지 않습니다.

## 자주 묻는 질문

### Q: 잠금 후 해제할 수 있나요?

**A:** 불가능합니다. 블랙홀 주소에는 대응 개인키가 없어 전송 후 영구히 되찾을 수 없습니다.

### Q: 잠금 비율은 어떻게 조절하나요?

**A:** 전송 수량으로 조절하며 LP 토큰 전부를 보내면 100% 잠금, 일부를 보내면 해당 비율만 잠깁니다.

### Q: 잠금 후 풀에서 거래할 수 있나요?

**A:** 가능합니다. 잠금은 LP 토큰 상환만 제한하며 풀의 정상 교환에는 영향이 없습니다.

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
