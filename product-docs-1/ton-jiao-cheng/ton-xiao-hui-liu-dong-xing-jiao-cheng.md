---
description: 'LP 토큰을 블랙홀 주소로 보내 유동성을 영구 소각.'
---

# TON 유동성 소각 튜토리얼

유동성 소각 도구는 지갑의 STON.fi LP 토큰을 블랙홀 주소로 보내 유통에서 영구히 제거합니다. 소각 후 누구도 이 LP를 상환할 수 없고 풀의 해당 유동성은 영구히 잠깁니다. **되돌릴 수 없는** 작업입니다.

플랫폼 서비스 요금은 **2 TON/지갑 작업**, 온체인 Gas 별도이며 지갑 연결 또는 개인키·니모닉 로컬 서명을 지원합니다.

## 준비 사항

1. LP를 보유한 지갑 또는 가져올 개인키/니모닉.
2. 이 LP를 더 이상 상환하지 않을 것인지 확인. 소각 후 복구할 수 없습니다.
3. 플랫폼 서비스 요금 2 TON/지갑 작업, 온체인 Gas 별도.
4. 소량 LP로 먼저 시험해 작업과 페이지 안내가 맞는지 확인하는 것을 권장합니다.

## 진행 단계

### 1. 유동성 소각 페이지 열기

페이지 [https://ton.gtokentool.com/fluidity/burn](https://ton.gtokentool.com/fluidity/burn)을 엽니다.

페이지 위에서 모드를 선택합니다.

* **지갑 작업**: 연결 지갑 사용, 단계마다 한 번 서명;
* **개인키 작업**: 개인키/니모닉 가져오기, 로컬 서명.

<figure><img src="../.gitbook/assets/ton-liq-burn-open-2026-12.png" alt="유동성 소각"><figcaption><p>유동성 소각 페이지</p></figcaption></figure>

### 2. LP 포지션 찾기 및 선택

지갑 연결 또는 가져온 뒤 '새로고침'을 누르면 '내 유동성'에 보유 풀, LP 잔액, 비율이 나열됩니다. 풀을 확인하고 '선택'을 누릅니다.

<figure><img src="../.gitbook/assets/ton-liq-burn-list-2026-12.png" alt="LP 포지션"><figcaption><p>빨간 상자: 소각할 LP 포지션 선택</p></figcaption></figure>

### 3. 소각 수량 입력 및 되돌릴 수 없음 확인

25%, 50%, 75%, 100% 또는 사용자 정의 LP 수량을 선택합니다. 페이지에 소각할 LP, 영구 잠금 가치, '소각은 LP를 블랙홀 주소로 보내 아무도 되찾을 수 없다'는 안내가 표시됩니다.

<figure><img src="../.gitbook/assets/ton-liq-burn-percent-2026-12.png" alt="소각 수량"><figcaption><p>빨간 상자: 100% 선택 또는 수량 입력, 아래는 불가역 안내</p></figcaption></figure>

### 4. 소각 서명

풀, LP 수량, 비영구적 손실 안내를 확인하고 '지갑 N개에서 LP 소각'을 눌러 지갑에서 거래를 확인합니다. 완료 후 TON 블록 탐색기에서 확인하면 LP 잔액이 줄어 있습니다.

<figure><img src="../.gitbook/assets/ton-liq-burn-submit-2026-12.png" alt="소각 버튼"><figcaption><p>빨간 상자: 확인 후 '지갑 1개에서 LP 소각'</p></figcaption></figure>

## 결과와 주의사항

* 거래 성공 후 LP 토큰이 블랙홀 주소로 전송되고 해당 유동성은 풀에 영구히 남아 상환할 수 없습니다.
* 플랫폼 서비스 요금 2 TON/지갑 작업에 온체인 Gas 별도이며 여러 지갑은 각각 서명·과금합니다.
* 소각은 풀의 토큰을 태우지 않고 해당 LP 증서만 소각하므로 풀 자산은 남지만 이 지분의 통제권을 영구히 포기합니다.
* 소각은 되돌릴 수 없으므로 서명 전 풀, LP 수량, 프로젝트에 미치는 영향을 확인하세요.

## 자주 묻는 질문

### Q: LP 소각이 풀의 토큰을 태우나요?

**A:** 아닙니다. 토큰은 풀에 남지만 해당 지분의 LP 증서가 영구 소각되어 이 유동성을 다시 상환할 수 없습니다.

### Q: 소각 후 복구할 수 있나요?

**A:** 불가능합니다. LP가 블랙홀 주소로 이동해 누구도 되찾을 수 없으며 작업은 되돌릴 수 없습니다.

### Q: 소각과 유동성 제거의 차이는 무엇인가요?

**A:** 제거는 LP를 소각하고 양쪽 자산을 상환하며, 소각은 LP만 소각해 해당 유동성을 풀에 영구히 잠급니다.

### Q: 소각 서비스 요금은 얼마인가요?

**A:** 2 TON/지갑 작업에 온체인 Gas 별도이며 지갑 확인 화면 금액을 기준으로 합니다.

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
