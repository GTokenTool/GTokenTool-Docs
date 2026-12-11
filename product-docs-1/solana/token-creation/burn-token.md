---
description: '현재 지갑에서 지정 수량의 토큰을 소각해 총 공급량 감소. 소각은 취소 불가.'
---

# Solana 토큰 소각 튜토리얼

GTokenTool의 토큰 소각 도구는 본인 지갑의 토큰을 소각합니다. 소각 후 해당 토큰은 지갑에서 영구 제거되고 총 공급량이 줄어듭니다. 컨트랙트를 작성할 필요 없이 토큰을 고르고 수량을 입력해 지갑에서 확인하면 됩니다.

프로젝트 팀은 디플레이션 계획이나 소각 이벤트에 사용해 커뮤니티에 장기 약속을 보여 줍니다. 다만 소각 자체가 가격 상승을 보장하지는 않습니다.

## 준비 사항

1. Solana 지갑(Phantom 등)([Phantom 지갑 설치 튜토리얼](https://docs.gtokentool.com/solana/auxiliary-tutorial/phantom-wallet-installation)).
2. 지갑에 충분한 SOL. 소각 요금은 0.01 SOL이며 온체인 네트워크 수수료는 현재 연결된 지갑이 별도로 지불합니다.
3. 소각할 토큰 컨트랙트 주소와 계획 수량. 토큰은 현재 연결된 지갑에 있어야 합니다.

## 진행 단계

### 1. 지갑 연결

[GTokenTool](https://www.gtokentool.com) 토큰 소각 페이지 [https://sol.gtokentool.com/zh-CN/Token/management/actions/burn-token](https://sol.gtokentool.com/zh-CN/Token/management/actions/burn-token)을 엽니다.

오른쪽 위 지갑 연결을 누르고 Phantom을 선택한 뒤 네트워크 노드에서 **Main**(메인넷)을 선택합니다. 아래 그림은 테스트넷으로 설명하지만 실제 작업은 Main을 선택하세요.

<figure><img src="../../.gitbook/assets/en-soltokb-burn-connect.png" alt=""><figcaption><p>지갑 연결 및 네트워크 선택</p></figcaption></figure>

### 2. 소각할 토큰 입력

토큰 주소 입력란에 소각할 토큰 주소를 입력합니다. 로드가 끝나면 페이지에 해당 토큰 정보가 표시되므로 조작할 토큰이 맞는지 확인하세요.

<figure><img src="../../.gitbook/assets/en-solburn-loaded.png" alt=""><figcaption><p>토큰 입력 및 정보 로드</p></figcaption></figure>

### 3. 소각 수량 설정

'소각 수량'에 직접 입력하거나 25%, 50%, 75%, 전체를 눌러 비율대로 자동 입력합니다. 입력란 아래에 현재 지갑의 소각 가능 잔액이 표시되므로 대조할 수 있습니다.

{% hint style="warning" %}
소각은 취소할 수 없으며 소각된 토큰은 영구히 유통에서 빠지고 복구할 수 없습니다.
{% endhint %}

<figure><img src="../../.gitbook/assets/en-solburn-amount.png" alt=""><figcaption><p>소각 수량 입력 또는 선택</p></figcaption></figure>

### 4. 소각 제출

수량을 다시 확인하고 '`소각 확인`'을 누른 뒤 지갑 창에서 거래를 승인합니다. 거래가 끝나면 페이지에 소각 성공이 표시됩니다.


<figure><img src="../../.gitbook/assets/en-solburn-confirm.png" alt=""><figcaption><p>지갑 확인</p></figcaption></figure>
<figure><img src="../../.gitbook/assets/en-solburn-success.png" alt=""><figcaption><p>소각 성공 안내</p></figcaption></figure>

## 결과와 주의사항

* 페이지에 소각 성공이 표시되면 지갑의 토큰 잔액과 총 공급량이 각각 줄어듭니다.
* 소각 전에 소각 목적과 프로젝트 경제 모델에 미치는 영향을 충분히 이해했는지 확인하세요.
* 소각은 되돌릴 수 없으며 실행되면 소각된 토큰은 영구히 유통에서 제거됩니다. 제출 전에 수량을 반드시 확인하세요. 수량을 잘못 입력하면 예상치 못한 경제적 손실이 발생할 수 있습니다.

## 자주 묻는 질문

### Q: 계정 닫기란 무엇인가요?

**A:** 새 토큰을 받을 때마다 Solana가 본인 주소 아래에 해당 토큰 저장 계정을 자동으로 만듭니다. '계정 닫기'는 그 계정의 토큰을 모두 소각하고 계정을 닫는 것입니다. 계정을 닫아도 지갑 자체에는 영향이 없으니 걱정하지 마세요.

### Q: NFT도 소각할 수 있나요?

**A:** 여기서는 풀에 넣어 받은 LP 증서를 말합니다. Orca에서 풀을 추가하면 NFT를 받으며 현재 소각(풀 소각)을 지원하지 않습니다. 현재 소각 가능한 것은 Raydium과 Meteora의 LP입니다.

### Q: 풀을 소각한 뒤 유동성을 회수할 수 있나요?

**A:** 불가능합니다. 풀을 소각하면 영구히 유동성을 인출할 수 없습니다.

### Q: 소각을 취소할 수 있나요?

**A:** 불가능합니다. 소각 후 토큰은 영구 제거되어 복구할 수 없습니다.

### Q: 소각이 가격을 바로 올리나요?

**A:** 소각 자체는 가격 상승을 보장하지 않지만 공급 감소가 희소성 효과를 낼 수 있습니다.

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
