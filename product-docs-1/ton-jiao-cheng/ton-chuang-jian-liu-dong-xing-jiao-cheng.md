---
description: 'STON.fi에서 TON 토큰 유동성 풀을 만들고 초기 가격 설정.'
---

# TON 유동성 생성 튜토리얼

유동성 생성 도구는 STON.fi에서 TON과 특정 Jetton의 거래 쌍을 만듭니다. 토큰을 고르고 양쪽 수량을 입력하면 첫 예치 비율이 초기 가격을 결정하며 확인 후 지갑 서명으로 풀을 만들고 LP를 받습니다. 발행 후 첫 출시에 적합합니다.

플랫폼 서비스 요금은 **2 TON/지갑 작업**, 온체인 Gas 별도이며 지갑 연결 또는 개인키·니모닉 가져오기로 로컬 서명을 지원합니다.

## 준비 사항

1. Tonkeeper 지갑([Tonkeeper 지갑 설치 튜토리얼](https://docs.gtokentool.com/ton-jiao-cheng/tonkeeper-qian-bao-an-zhuang-jiao-cheng)) 또는 가져올 개인키/니모닉.
2. 지갑에 충분한 TON과 페어링할 Jetton, 양쪽 가치를 계획한 출시가에 맞춰 준비.
3. 대상 Jetton 마스터 컨트랙트 주소.
4. 플랫폼 서비스 요금 2 TON/지갑 작업, 온체인 Gas 별도이며 여러 지갑을 가져오면 지갑 수 기준으로 과금.

## 진행 단계

### 1. 유동성 생성 페이지 열기

페이지 [https://ton.gtokentool.com/fluidity/create](https://ton.gtokentool.com/fluidity/create)을 엽니다.

<figure><img src="../.gitbook/assets/ton-liq-create-open-2026-12.png" alt="유동성 생성"><figcaption><p>유동성 생성 페이지</p></figcaption></figure>

### 2. 지갑 준비

* **연결된 지갑**: 오른쪽 위 연결 지갑을 그대로 사용하고 개인키를 다시 입력하지 않습니다.
* **개인키/니모닉**: 지갑 영역에서 가져오며 키는 로컬 서명에만 쓰이고 업로드되지 않습니다.

가져오면 페이지에 지갑 주소와 TON 잔액이 표시됩니다.

<figure><img src="../.gitbook/assets/ton-liq-create-wallet-2026-12.png" alt="지갑 준비"><figcaption><p>지갑 연결 또는 아래에서 개인키/니모닉 가져오기</p></figcaption></figure>

### 3. DEX 선택

'DEX 선택'에서 **STON.fi**를 확인합니다. 현재 STON.fi만 지원하며 다른 DEX는 연동 중입니다.

<figure><img src="../.gitbook/assets/ton-liq-create-dex-2026-12.png" alt="DEX 선택"><figcaption><p>빨간 상자: STON.fi 선택</p></figcaption></figure>

### 4. Token A와 Token B 설정

* **Token A**: 기본 TON 네이티브, 풀에 넣을 TON 수량 입력;
* **Token B**: 검색 또는 Jetton 마스터 컨트랙트 주소 붙여 넣기, 풀에 넣을 토큰 수량 입력;
* 페이지가 양쪽 수량으로 **예상 초기 가격**과 **예상 LP**를 계산합니다.

첫 예치 비율이 풀의 초기 가격입니다. 예를 들어 100 TON과 토큰 10,000개를 넣으면 초기 가격은 1 TON = 토큰 100개입니다.

<figure><img src="../.gitbook/assets/ton-liq-create-tokens-2026-12.png" alt="Token A/B 설정"><figcaption><p>빨간 상자: Token B 선택 후 양쪽 수량 입력</p></figcaption></figure>

### 5. 슬리피지와 요금 확인

* **슬리피지(%)**: 기본 1%, 예상 LP를 이 비율로 낮춰 최소 LP로 사용;
* **서비스 요금**: 지갑 작업당 2 TON에 온체인 Gas 별도;
* 지갑의 TON과 Jetton 잔액이 충분한지 확인.

<figure><img src="../.gitbook/assets/ton-liq-create-slippage-2026-12.png" alt="슬리피지와 요금"><figcaption><p>빨간 상자: 슬리피지, 아래는 서비스 요금 설명</p></figcaption></figure>

### 6. 유동성 생성

'유동성 생성'을 누르고 지갑에서 거래를 확인합니다. 온체인 반영 후 풀이 STON.fi에 나타나고 LP가 지갑으로 들어옵니다.

<figure><img src="../.gitbook/assets/ton-liq-create-submit-2026-12.png" alt="유동성 생성 버튼"><figcaption><p>빨간 상자: 유동성 생성, 지갑 연결·정보 입력 후 버튼 활성</p></figcaption></figure>

## 결과와 주의사항

* 지갑 확인 후 페이지에 풀 정보와 LP 수량이 표시되면 생성 성공이며 STON.fi나 TON 블록 탐색기에서 확인할 수 있습니다.
* 초기 가격은 첫 예치 비율로 결정되며 풀 생성 후 유동성 추가·제거와 거래로 비율이 바뀔 수 있지만 가격을 직접 바꿀 수는 없습니다.
* 플랫폼 서비스 요금 2 TON/지갑 작업에 온체인 Gas 별도이며 여러 지갑 가져오기 시 지갑 수로 과금합니다.
* 풀 생성 전 토큰 컨트랙트 주소와 수량을 확인하고 생성 후 풀 자산은 지분으로 잠기며 인출은 유동성 제거로 해야 합니다.

## 자주 묻는 질문

### Q: 초기 가격은 어떻게 정하나요?

**A:** 첫 예치 양쪽 수량 비율이 결정합니다. 100 TON과 10,000개를 넣으면 1 TON = 100개입니다.

### Q: 풀 생성 비용은 얼마인가요?

**A:** 플랫폼 서비스 요금 2 TON/지갑 작업에 온체인 Gas 별도이며 지갑 확인 화면 금액을 기준으로 합니다.

### Q: STON.fi에서 직접 만드는 것과 무엇이 다른가요?

**A:** 여기서는 토큰 선택, 수량 입력, 초기 가격·LP 계산을 한 페이지에 모으고 지갑 가져오기 일괄 작업을 지원하며 2 TON/지갑 작업 서비스 요금을 받습니다. STON.fi 직접 작업은 이 요금이 없지만 단계가 더 많습니다.

### Q: 생성 후 초기 가격을 바꿀 수 있나요?

**A:** 직접 바꿀 수 없습니다. 가격은 풀의 현재 양쪽 자산 비율이 결정하며 이후 유동성 추가·제거와 거래로 비율을 바꿉니다.

### Q: 다른 DEX를 지원하나요?

**A:** 현재 STON.fi만 지원하며 다른 DEX는 연동 중입니다.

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
