---
description: 'ERC-20 토큰을 지정한 시점까지 잠그고 만기 후 해제해 돌려받기. 기간 연장과 추가 잠금 수량 지원.'
---

# 토큰 락 생성

토큰 락은 지정한 수량의 토큰을 락업 컨트랙트에 넣어 해제 시점 전에는 누구도 미리 인출할 수 없게 하는 것입니다. 팀 지분, 커뮤니티 금고, 투자자 물량처럼 공개 약속이 필요한 상황에 자주 쓰입니다.

락 기록은 온체인에 기록되어 커뮤니티가 블록 탐색기에서 확인할 수 있습니다. 만기 후 [내 락 기록](https://www.gtokentool.com/lockrecords?chainId=56)에서 해제하면 돌려받을 수 있습니다.



## 준비 사항

1. EVM 지갑([MetaMask 설치 튜토리얼](https://docs.gtokentool.com/fu-zhu-xin-xi/metamask-installation))과 Gas를 낼 네이티브 코인.
2. 잠글 ERC-20 토큰과 잠금 수량을 충분히 커버하는 잔액.
3. 미래의 해제 시점.

{% hint style="warning" %}
토큰에 이체세, 배당(LP 배당 포함), 주소당 최대 보유 제한이 있다면 먼저 현재 네트워크의 락업 컨트랙트 주소를 화이트리스트나 제외 목록에 추가하세요. 그렇지 않으면 락업 이체에 세금이 부과되거나 배당이 비정상이 되거나 주소당 보유 한도를 넘어 락업이 실패할 수 있습니다.
{% endhint %}

페이지에 현재 네트워크의 락업 컨트랙트 주소가 표시되며 네트워크마다 다릅니다.

## 진행 단계

### 1. 지갑 연결 및 네트워크 선택

[https://www.gtokentool.com/tokenlock?chainId=56](https://www.gtokentool.com/tokenlock?chainId=56)을 열고 지갑을 연결해 네트워크를 선택합니다.

<figure><img src="../.gitbook/assets/en-lock2-connect-2026-12.png" alt=""><figcaption><p>지갑 연결 시 Injected 선택</p></figcaption></figure>

<figure><img src="../.gitbook/assets/en-mx-tokenlock-form.png" alt=""><figcaption><p>토큰 락 파라미터 입력</p></figcaption></figure>

### 2. 잠금 정보 입력

* **토큰 주소**: 잠글 ERC-20 토큰 컨트랙트 주소. 입력하면 토큰 이름, 심볼, 소수점, 지갑 잔액을 읽습니다.
* **잠금 수량**: 잠글 토큰 수량이며 지갑 잔액을 넘을 수 없습니다. 옆의 `최대`로 전액을 한 번에 입력할 수 있습니다.
* **해제 시간**: 반드시 미래 시점이어야 하며 만기 후에만 해제할 수 있습니다.
* **락 이름**: 컨트랙트에 기록되며 비워 둘 수 있습니다. 예: '팀 락업'. 최대 200자.

<figure><img src="../.gitbook/assets/en-lock2-token-form-2026-12.png" alt=""><figcaption><p>토큰 주소, 잠금 수량, 해제 시간, 락 이름 입력</p></figcaption></figure>

### 3. 제출

처음 잠글 때는 토큰을 락업 컨트랙트에 먼저 승인해야 하며, 승인 한도가 충분하면 승인을 건너뛰고 바로 잠급니다.

<figure><img src="../.gitbook/assets/en-lock2-token-submit-2026-12.png" alt=""><figcaption><p>'잠금 확인'을 누르고 지갑에서 승인과 잠금 완료</p></figcaption></figure>

`잠금 확인`을 누르고 지갑에서 승인과 잠금 거래를 완료합니다. 성공하면 [내 락 기록](https://www.gtokentool.com/lockrecords?chainId=56)에서 이 락을 볼 수 있습니다.

## 결과와 주의사항

* [내 락 기록](https://www.gtokentool.com/lockrecords?chainId=56)에서 잠금 중, 해제 가능, 해제 완료 수량과 해제 시간을 볼 수 있습니다.
* 만기 후 `해제`를 눌러 토큰을 돌려받습니다.
* 만기 전에도 다음이 가능합니다.
  * `잠금 기간 연장`: 해제 시간을 더 늦게 변경;
  * `잠금 수량 추가`: 토큰 추가. 컨트랙트는 잠금 수량 증가만 지원하고 감소는 지원하지 않습니다.

더 자세한 설명은 [내 락 기록: 해제, 연장, 추가 잠금](lock-records.md)을 참고하세요.

<figure><img src="../.gitbook/assets/en-lock2-records-2026-12.png" alt=""><figcaption><p>생성 후 '내 락 기록'에서 확인</p></figcaption></figure>

## 자주 묻는 질문

### Q: 잠근 뒤 미리 해제할 수 있나요?

**A:** 불가능합니다. 해제 시간이 락업 컨트랙트에 기록되어 만기 전에는 누구도 미리 인출할 수 없으며, 이것이 커뮤니티에 설득력이 있는 이유입니다.

### Q: 잠금 시간을 바꿀 수 있나요?

**A:** 연장은 가능하고 앞당길 수는 없습니다. '내 락 기록'에서 '잠금 기간 연장'을 눌러 더 늦은 시간을 선택하면 됩니다.

### Q: 여러 번 나눠 잠글 수 있나요?

**A:** 가능합니다. 잠금마다 독립 기록이 생기며 기존 기록에서 '잠금 수량 추가'로 수량을 더할 수도 있습니다.

### Q: 락업 데이터가 공개되나요?

**A:** 공개됩니다. 락업 컨트랙트 주소, 해제 시간, 수량이 온체인에 기록되어 커뮤니티가 블록 탐색기에서 확인할 수 있습니다.

### Q: 토큰에 세금이나 배당이 있으면 왜 화이트리스트를 먼저 추가해야 하나요?

**A:** 락업 컨트랙트가 일반 주소처럼 토큰을 받기 때문입니다. 이체 시 세금 부과, 배당, 주소당 보유 제한이 있으면 락업이 세금을 맞거나 배당이 비정상이 되거나 실패할 수 있습니다. 락업 컨트랙트를 화이트리스트나 제외 목록에 추가한 뒤 잠그세요.

### Q: 해제 시간을 잊으면 어떻게 하나요?

**A:** 잠글 때 사용한 지갑으로 연결해 [내 락 기록](https://www.gtokentool.com/lockrecords?chainId=56)을 열면 각 기록에 해제 시간과 현재 상태가 표시됩니다.

## GTokenTool 연결 <a href="#lian-jie-gtokentool" id="lian-jie-gtokentool"></a>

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
