---
description: "OKLink 탐색기에서 X Layer 토큰 소스 공개"
---

# X Layer 토큰 소스 공개 검증 튜토리얼

GTokenTool에서 토큰을 만든 뒤 소스 공개 방법을 몰라 막히는 경우가 많습니다. 이 튜토리얼은 X Layer(OK 체인) 토큰의 소스 공개 검증 방법을 안내합니다.

## **소스 공개란?** <a href="#shen-me-shi-kai-yuan" id="shen-me-shi-kai-yuan"></a>

소스 공개는 토큰 컨트랙트 코드를 그대로 전부 공개해 누구나 블록 탐색기에서 코드를 볼 수 있게 하는 것입니다. 그러면 코드에 백도어가 있는지 한눈에 알 수 있고, 사용자가 안심할 수 있다는 것이 소스 공개의 목적입니다.

## **X Layer 토큰 소스 공개 단계** <a href="#ru-he-kai-yuan" id="ru-he-kai-yuan"></a>

### **1. 토큰 관리 페이지 열기** 먼저 토큰 관리 페이지로 이동합니다: [https://www.gtokentool.com/managetokens?chainId=196](https://www.gtokentool.com/managetokens?chainId=196)

페이지에서 X Layer 체인을 선택하고 지갑을 연결합니다.

<figure><img src="../.gitbook/assets/en-aux-xlayer-manage-tokens.png" alt=""><figcaption><p>지갑을 연결하고 X Layer 체인 선택</p></figcaption></figure>

### **2. 토큰을 선택해 콘솔로 이동**

### **3. 「블록 탐색기로 이동」 클릭**

### **4. 「컨트랙트」 클릭**

### **5. 「컨트랙트 검증하기」 클릭**

### 6. 파라미터 입력

**컨트랙트 주소:** 토큰 컨트랙트 주소를 입력합니다.

**컴파일러 유형:** Solidity(SingleFile)

**컴파일러 버전:** v0.8.6+commit.11564f7e

입력을 마친 뒤 「`다음`」을 누릅니다.

<figure><img src="../.gitbook/assets/en-aux-xlayer-verify-parameters.png" alt=""><figcaption><p>파라미터 입력</p></figcaption></figure>

### 7. 세부 파라미터 선택

**최적화 여부:** 예

**최적화:** 200

**IR 기반 여부:** 아니요

**소스 공개 라이선스:** MIT License (MIT)

**가상 머신 버전:** default

<figure><img src="../.gitbook/assets/en-aux-xlayer-verify-compiler-options.png" alt=""><figcaption><p>세부 파라미터 선택</p></figcaption></figure>

### 8. 소스 코드 복사

콘솔 페이지로 돌아가 「`소스 코드 복사`」를 누릅니다.

<figure><img src="../.gitbook/assets/Snipaste_2025-09-09_19-43-21.png" alt=""><figcaption><p>소스 코드 복사</p></figcaption></figure>

복사한 뒤 소스 공개 페이지에 붙여넣습니다.

<figure><img src="../.gitbook/assets/en-aux-xlayer-verify-source-code.png" alt=""><figcaption><p>컨트랙트 소스 붙여넣기</p></figcaption></figure>

### 9. 「제출」 클릭

<figure><img src="../.gitbook/assets/en-aux-xlayer-verify-submit.png" alt=""><figcaption><p>「제출」 클릭</p></figcaption></figure>

잠시 기다리면 소스 공개가 완료됩니다.

<figure><img src="../.gitbook/assets/Snipaste_2025-09-09_19-47-41.png" alt=""><figcaption><p>소스 공개 완료</p></figcaption></figure>

컨트랙트 주소를 누르고 「`컨트랙트`」를 클릭하면 소스가 공개된 것을 볼 수 있습니다.

<figure><img src="../.gitbook/assets/en-aux-xlayer-contract-verified.png" alt=""><figcaption><p>컨트랙트 소스 검증 완료</p></figcaption></figure>

### GTokenTool 연결 <a href="#lian-jie-gtokentool" id="lian-jie-gtokentool"></a>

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
