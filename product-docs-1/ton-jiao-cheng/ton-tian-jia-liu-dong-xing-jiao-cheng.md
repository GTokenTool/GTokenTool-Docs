---
description: '기존 STON.fi 풀에 유동성 추가, 풀 비율로 반대쪽 자동 매칭.'
---

# TON 유동성 추가 튜토리얼

유동성 추가 도구는 **이미 존재하는** STON.fi 풀에 유동성을 넣습니다. 거래 쌍을 고르고 한쪽 수량을 입력하면 페이지가 현재 풀 비율로 반대쪽을 자동 매칭하고 확인 후 LP를 받습니다. 풀 생성 후 추가 매수에 적합합니다.

플랫폼 서비스 요금은 **2 TON/지갑 작업**, 온체인 Gas 별도이며 지갑 연결 또는 개인키·니모닉 가져오기 로컬 서명을 지원합니다.

## 준비 사항

1. Tonkeeper 지갑([Tonkeeper 지갑 설치 튜토리얼](https://docs.gtokentool.com/ton-jiao-cheng/tonkeeper-qian-bao-an-zhuang-jiao-cheng)) 또는 가져올 개인키/니모닉.
2. 대상 풀이 이미 있고 추가할 거래 쌍(예: TON / USD₮)을 알고 있어야 합니다.
3. 지갑에 TON과 해당 Jetton, 풀 비율에 맞춘 양쪽 자산.
4. 플랫폼 서비스 요금 2 TON/지갑 작업, 온체인 Gas 별도.

## 진행 단계

### 1. 유동성 추가 페이지 열기

페이지 [https://ton.gtokentool.com/fluidity/add](https://ton.gtokentool.com/fluidity/add)을 엽니다.

<figure><img src="../.gitbook/assets/ton-liq-add-open-2026-12.png" alt="유동성 추가"><figcaption><p>유동성 추가 페이지</p></figcaption></figure>

### 2. 거래 쌍 선택

'거래 쌍 선택'에서 기초·기준 토큰을 확인하고 해당 STON.fi 풀을 선택합니다.

<figure><img src="../.gitbook/assets/ton-liq-add-pair-2026-12.png" alt="거래 쌍 선택"><figcaption><p>빨간 상자: TON / USD₮ 등 거래 쌍 확인</p></figcaption></figure>

### 3. 투입 수량 설정

'투입 수량 설정'에서 한쪽 수량을 입력합니다.

* **자동 계산**: 한쪽을 입력하면 다른 쪽이 현재 풀 비율로 자동 매칭;
* **수동 입력**: 양쪽을 직접 입력하며 비율이 풀과 크게 벗어나면 페이지가 안내.

추가 후 LP 지분에 따라 LP 토큰을 받습니다.

<figure><img src="../.gitbook/assets/ton-liq-add-amount-2026-12.png" alt="투입 수량 설정"><figcaption><p>빨간 상자: TON 또는 USD₮ 한쪽에 수량 입력</p></figcaption></figure>

### 4. 거래 미리보기 확인

오른쪽 '거래 미리보기'에 이번 투입 양쪽 수량, 예상 LP, 추가 후 LP 비율, 슬리피지, 서비스 요금, 네트워크 Gas가 표시됩니다.

<figure><img src="../.gitbook/assets/ton-liq-add-preview-2026-12.png" alt="거래 미리보기"><figcaption><p>거래 미리보기: 투입 수량, 예상 LP, 슬리피지, 서비스 요금</p></figcaption></figure>

### 5. 유동성 추가

'유동성 추가'를 눌러 지갑에서 거래를 확인합니다. 온체인 반영 후 LP가 지갑으로 들어오고 풀 양쪽 준비금이 함께 늘어납니다.

<figure><img src="../.gitbook/assets/ton-liq-add-submit-2026-12.png" alt="유동성 추가 버튼"><figcaption><p>빨간 상자: 지갑 연결 후 '유동성 추가'</p></figcaption></figure>

## 결과와 주의사항

* 지갑 확인 후 페이지에 거래 성공과 LP 수량이 표시되면 추가 완료이며 STON.fi나 TON 블록 탐색기에서 확인할 수 있습니다.
* 양쪽 자산은 풀의 현재 비율로 매칭되며 한쪽만 입력하면 다른 쪽을 페이지가 자동 계산합니다.
* 플랫폼 서비스 요금 2 TON/지갑 작업에 온체인 Gas 별도이며 페이지와 지갑 확인 화면을 기준으로 합니다.
* 추가 후 LP 가치는 풀 자산 비율에 따라 변하며 비영구적 손실 요인이 포함되고 수수료 수익은 LP 가치에 반영됩니다.

## 자주 묻는 질문

### Q: 양쪽 수량 가치가 같아야 하나요?

**A:** 페이지가 현재 풀 비율로 반대쪽을 매칭해 양쪽 가치를 대략 같게 유지하며 수동 입력이 비율에서 크게 벗어나면 안내합니다.

### Q: 유동성 추가 서비스 요금은 얼마인가요?

**A:** 2 TON/지갑 작업에 온체인 Gas 별도이며 지갑 확인 화면 금액을 기준으로 합니다.

### Q: 추가 후 어떻게 인출하나요?

**A:** [TON 유동성 제거 튜토리얼](https://docs.gtokentool.com/ton-jiao-cheng/ton-yi-chu-liu-dong-xing-jiao-cheng)에서 LP 포지션과 인출 비율을 선택해 양쪽 자산을 상환합니다.

### Q: 수익은 어디서 나오나요?

**A:** 풀의 거래 수수료에서 나오며 LP 토큰 가치 상승으로 반영됩니다. 페이지는 일일 수익을 따로 표시하지 않습니다.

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
