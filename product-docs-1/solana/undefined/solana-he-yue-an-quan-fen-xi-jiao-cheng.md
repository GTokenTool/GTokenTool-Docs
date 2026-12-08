---
description: 지갑 없이 토큰 주소만 입력해 권한·메타데이터·보유 집중도·유동성 풀 등 위험을 확인합니다.
icon: shield-check
---

# Solana 컨트랙트 보안 분석

컨트랙트 보안 분석은 Solana 토큰의 권한·보유 집중도·유동성 풀·기본 정보를 읽고 위험 항목을 표시합니다. 매수·협업 전 1차 점검용이며, 중요 결론은 온체인·공식 출처에서 다시 확인하세요.

무료이며 지갑 연결이 필요 없습니다. 결과는 참고용이며 투자 자문이 아닙니다.

## 준비물

1. 분석할 토큰 컨트랙트 주소. 공식 채널에서 받고 오타를 확인하세요.
2. 지갑 연결·수수료 불필요.

## 단계

### 1. 보안 분석 페이지를 열고 올바른 네트워크 선택

GTokenTool Solana 도구에서 「컨트랙트 보안 분석」(우측 토큰 관리의 「컨트랙트 보안 위험」)을 엽니다. 우측 상단이 **Solana Mainnet**인지 확인합니다. 지갑 없이도 됩니다.

<figure><img src="../../.gitbook/assets/ko-LlCZJkgXoyPH1LfETxDA-image.png" alt=""><figcaption><p>올바른 네트워크 선택</p></figcaption></figure>

### 2. 토큰 주소를 입력하고 「분석」

「토큰 주소」에 Mint를 붙여넣고 「분석」을 클릭합니다.

<figure><img src="../../.gitbook/assets/ko-HBu0ZGgKlYkPCPsZ84wy-image.png" alt=""><figcaption><p>토큰 입력 후 분석</p></figcaption></figure>

### 3. 기본 정보와 위험 분석 확인

**기본 정보**: 이름·티커·컨트랙트·총공급, 체인, 소수자리, 토큰 모드(예: SPL Token 2022), 생성자, 설명. 공식 정보와 일치하는지 먼저 확인하세요. 아이콘만 같다고 같은 토큰은 아닙니다.

**위험 분석**: 우측 상단에 「안전」「위험」 건수. 항목별 안전/위험:

* **컨트랙트 오픈소스**: 토큰 프로그램은 체인에 배포되며 발행 후 계약 본체를 바꿀 수 없습니다.
* **민트 권한**: 활성 시 생성자가 언제든 추가 민트 가능.
* **프리즈 권한**: 활성 시 임의 보유 계정 동결 가능.
* **메타데이터 변경 가능**: 이름·티커·아이콘이 나중에 바뀔 수 있음.
* **상위 10 보유 비율**: 상위 10 합산 비율. 높을수록 집중·덤프 위험이 큼.

<figure><img src="../../.gitbook/assets/ko-bLU0LcSVen0BuvOmN62x-image.png" alt=""><figcaption><p>기본 정보와 위험 분석</p></figcaption></figure>

### 4. 유동성 풀과 보유 분포

**유동성 풀**: 풀 목록과 개수. 없으면 「데이터 없음」.

**보유 분포**: 보유 주소 수, 상위 10 비율, 상위 10 순위·주소·비율·잔액.

<figure><img src="../../.gitbook/assets/ko-XuihcAQXAieA62aetTFs-image.png" alt=""><figcaption><p>유동성 풀과 보유 분포</p></figcaption></figure>

## 결과 해석

* 민트·프리즈·메타 권한이 살아 있으면 공급 변경·계정 동결·메타 수정이 가능합니다. 민트 가능·수수료율 변경 가능 토큰은 위험이 큽니다.
* 상위 10 비율이 높을수록 매도 충격이 큽니다.
* 1차 점검만일 뿐 투자 자문이 아닙니다.

## FAQ

### Q: 지갑이 필요한가요?

**A:** 아니요. 주소만 입력하면 됩니다.

### Q: 유료인가요?

**A:** 무료입니다.

### Q: 「안전」이면 사도 되나요?

**A:** 아니요. 1차 위험 점검일 뿐이며 투자 자문이 아닙니다.

## GTokenTool 연결 <a href="#connect-gtokentool" id="connect-gtokentool"></a>

* **Telegram 커뮤니티**: [공식 그룹 참여](https://t.me/gtokentool)
* **Twitter (X)**: [최신 소식 팔로우](https://x.com/gtokentool)
* **공식 문서**: [GitBook 문서 보기](https://docs.gtokentool.com/)
* **오픈소스**: [GitHub 저장소](https://github.com/Gtokentool/docs/blob/master/SUMMARY.md)
* **영상 튜토리얼**: [YouTube 채널 구독](https://www.youtube.com/@GTokenTool)

> **위험 고지 및 면책**
>
> GTokenTool은 사유를 불문하고 사전 통지 없이 본 고지를 변경·수정·취소할 권리를 보유합니다.
>
> 위 정보는 참고용입니다. GTokenTool은 본 플랫폼의 가상자산·제품·프로모션에 대해 추천하거나 보장하지 않습니다. 가상자산 가격은 크게 변동하며 거래에는 상당한 위험이 따릅니다. **신중히 투자하세요.**
