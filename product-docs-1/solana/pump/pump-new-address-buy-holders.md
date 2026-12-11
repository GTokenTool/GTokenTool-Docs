---
description: '같은 신규 주소 매수 도구. 매수 후 메인 지갑 회수를 끄면 토큰이 새 주소에 남아 보유 주소 수 증가.'
---

# Pump 신규 주소 매수(↑Holders) 튜토리얼

이 페이지는 '매수 후 메인 지갑으로 회수'를 **끈** 상태의 사용법을 설명합니다. 매수한 토큰이 새 주소에 남아 거래 활발도와 독립 주소 매수 수가 늘고 보유 주소 수도 증가합니다. 수거(기본 ON)를 켠 방식은 Pump 신규 주소 매수(↑Makers) 튜토리얼을 참고하세요. [신규 주소 매수](https://sol.gtokentool.com/zh-CN/pump/pumpMakerBuyers)를 열 수 있습니다. 페이지 하단 요금은 **0.001 SOL**, 안내는 서비스 요금 **0.001 SOL/새 지갑**입니다.

## 준비 사항

1. PC 또는 휴대폰과 Solana 지갑([Phantom 지갑 설치 튜토리얼](../auxiliary-tutorial/phantom-wallet-installation)).
2. 자금 지갑 개인키(공식 페이지에서만 입력).
3. 매수할 토큰 컨트랙트 주소.
4. 자금 지갑에 자금 버퍼, 매수 금액, 팁, 서비스 요금, 네트워크 수수료를 충분히 남깁니다. 수거를 끄면 시스템이 새 주소에 소량 SOL을 남깁니다.
5. **요금**: **0.001 SOL**, 안내 '서비스 요금 0.001 SOL/새 지갑'. 뇌물 팁 등급 **0.0001 / 0.0003 / 0.0008** SOL.

## 진행 단계

### 1. 신규 주소 매수 열기

[https://sol.gtokentool.com/zh-CN/pump/pumpMakerBuyers](https://sol.gtokentool.com/zh-CN/pump/pumpMakerBuyers)을 엽니다.

페이지 제목은 '신규 주소 매수'입니다. '매수 후 메인 지갑으로 회수'를 끄면 이 페이지가 설명하는 상태가 됩니다.

<figure><img src="https://content.gitbook.com/content/aUD1j15UCzdjC6ftyzSr/blobs/m47Sohms1gaeBwdw671p/pump-holders-01-full.png" alt="신규 주소 매수 전체 페이지(수거 꺼짐)"><figcaption><p>여기서 '매수 후 메인 지갑으로 회수'를 껐고 토큰은 새 주소에 남습니다</p></figcaption></figure>

### 2. 매수 토큰과 DEX 선택

'01 매수 토큰'에 토큰 주소를 입력하고 DEX 선택은 기본 **Pump**입니다. 이 컨트롤은 수거 스위치와 무관합니다.

<figure><img src="https://content.gitbook.com/content/aUD1j15UCzdjC6ftyzSr/blobs/nSB45G8xdPzbcFWhNYYq/pump-holders-02-token-dex.png" alt="매수 토큰과 DEX"><figcaption><p>매수 토큰 입력, DEX는 Pump로 표시</p></figcaption></figure>

### 3. 자금 지갑 입력

'02 지갑'에서 '개인키'를 입력하고 '잔액 새로고침'으로 확인할 수 있습니다.

{% hint style="warning" %}
공식 페이지에서만 개인키를 입력하세요. 수거를 끄면 새 주소가 토큰과 예약 SOL을 보유하므로 첫 '시작'에서 다운로드될 수 있는 표를 더 잘 보관해야 합니다.
{% endhint %}

<figure><img src="https://content.gitbook.com/content/aUD1j15UCzdjC6ftyzSr/blobs/DEx7WLKPTLKO5IcdOIp0/pump-holders-03-payer-empty.png" alt="자금 지갑 빈 입력"><figcaption><p>자금 지갑 개인키 입력 영역. 빈 상태 주소·잔액은 --</p></figcaption></figure>

### 4. 수거 끄고 파라미터 설정

'03 매수 파라미터'에서 매수 주소 수, 매수 금액을 설정하고 '매수 후 메인 지갑으로 회수'를 **끕니다**. 끈 상태 설명: 매수한 토큰이 새 주소에 남아 거래 활발도와 독립 주소 매수 수가 늘고 보유 주소 수도 증가하며, 이후 거래나 수거를 위해 시스템이 소량 SOL을 남깁니다. 뇌물 팁 등급을 선택합니다.

<figure><img src="https://content.gitbook.com/content/aUD1j15UCzdjC6ftyzSr/blobs/oA8UZJeumhgIASGN5qC9/pump-holders-04-params.png" alt="수거 꺼짐 상태의 매수 파라미터"><figcaption><p>'매수 후 메인 지갑으로 회수' 끔, 매수 금액·뇌물 팁 확인</p></figcaption></figure>

### 5. '시작'으로 생성 후 거래 확인

현재 화면에는 '지갑 생성' 버튼이 **없습니다**. 동등한 컨트롤은 아직 누르지 않은 '시작'입니다. 옆 설명: 첫 클릭에서 새 지갑을 생성하고 표를 다운로드하며 두 번째 클릭 확인 후 거래가 시작됩니다. 요금 **0.001 SOL**.

페이지 FAQ에는 새 지갑 개인키를 저장하나요?/아니요. 새 지갑은 페이지에서 즉시 생성되고 로그에는 주소와 해시만 표시되며 개인키 파일을 내보내지 않습니다. 버튼 설명은 첫 클릭에서 표를 다운로드한다고 적습니다.

<figure><img src="https://content.gitbook.com/content/aUD1j15UCzdjC6ftyzSr/blobs/nDmjM8CZvI6D57fHuSVg/pump-holders-05-generate-btn.png" alt="누르지 않은 시작 버튼과 표 다운로드 설명"><figcaption><p>누르지 않은 '시작'과 '첫 클릭에서 새 지갑 생성 및 표 다운로드' 설명. 이 튜토리얼은 버튼을 누르지 않음</p></figcaption></figure>

## 결과와 주의사항

* Makers 튜토리얼과 차이는 '매수 후 메인 지갑으로 회수' 스위치뿐입니다.
* 수거를 끄면 보유 주소 수가 늘고 새 주소에 이후 거래·수거용 소량 SOL을 남겨야 합니다.
* 페이지 FAQ는 개인키 파일을 내보내지 않는다고 하고 버튼 설명은 첫 클릭에서 표를 다운로드한다고 합니다. 로컬 다운로드를 직접 보관하세요.

## 자주 묻는 질문

### Q: Makers 튜토리얼과 무엇이 다른가요?

**A:** 수거 스위치만 다릅니다. Makers는 기본 켜짐(토큰이 메인 지갑으로), 이 페이지는 끔(토큰이 새 주소에 남음). 요금, DEX, 시작 버튼 로직은 같습니다. 자세한 내용은 Makers 튜토리얼을 참고하세요.

### Q: '지갑 생성'이 있나요?

**A:** 없습니다. '시작'을 사용하세요. 첫 클릭에서 생성·표 다운로드, 두 번째 확인 후 거래입니다.

### Q: 개인키가 결국 내보내지나요?

**A:** FAQ는 개인키 파일을 내보내지 않는다고 하고 버튼 설명은 첫 클릭에서 표를 다운로드한다고 합니다. 로컬 다운로드 파일을 직접 보관하세요.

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
