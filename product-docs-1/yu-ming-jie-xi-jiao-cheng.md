---
description: GoDaddy에서 도메인을 구매하고 IDO 사이트로 연결하는 방법.
---

# 도메인 연결 튜토리얼

이 글은 두 부분으로 나뉩니다. 먼저 GoDaddy에서 도메인을 구매하고, 도메인을 GTokenTool IDO 사이트로 연결한 뒤, 마지막으로 IDO 콘솔에서 도메인을 바인딩합니다.

## 준비 사항

1. GoDaddy 계정과 사용 가능한 결제 수단.
2. 이미 생성한 IDO 프로젝트(콘솔에서 '도메인 설정'을 열 수 있어야 함).
3. 미리 정한 도메인. 예: `내브랜드.com`.

## 1. GoDaddy에서 도메인 구매

### 1. GoDaddy 공식 웹사이트를 열고 계정 가입

[GoDaddy 공식 웹사이트 바로가기](https://www.godaddy.com/)

### 2. 페이지 맨 아래로 내려 결제 수단 선택

<figure><img src="../.gitbook/assets/image (384).png" alt=""><figcaption><p>결제 수단 선택</p></figcaption></figure>

### 3. 원하는 도메인을 선택해 장바구니에 담기

<figure><img src="../.gitbook/assets/image (383).png" alt=""><figcaption><p>도메인 선택</p></figcaption></figure>

### 4. 계속을 눌러 장바구니로 이동

<figure><img src="../.gitbook/assets/image (385).png" alt=""><figcaption><p>장바구니로 이동</p></figcaption></figure>

### 5. '결제 준비 완료' 클릭

<figure><img src="../.gitbook/assets/image (388).png" alt=""><figcaption><p>결제 준비</p></figcaption></figure>

### 6. 결제 완료

페이지 안내에 따라 결제를 마치면 도메인이 '내 제품'에 표시됩니다.

## 2. 도메인을 IDO 사이트로 연결

### 1. '내 제품' 페이지 열기

[내 제품 페이지 바로가기](https://account.godaddy.com/products?go_redirect=disabled)

<figure><img src="../.gitbook/assets/image (389).png" alt=""><figcaption><p>내 제품</p></figcaption></figure>

### 2. 방금 구매한 도메인을 선택하고 DNS 클릭

<figure><img src="../.gitbook/assets/image (390).png" alt=""><figcaption><p>DNS 설정으로 이동</p></figcaption></figure>

### 3. '새 레코드 추가' 클릭

<figure><img src="../.gitbook/assets/image (391).png" alt=""><figcaption><p>새 레코드 추가</p></figcaption></figure>

### 4. 그림과 같이 레코드를 입력하고 저장

* 유형: `CNAME`
* 이름: `ido`
* 값: `dns.gtokentool.com`

<figure><img src="../.gitbook/assets/image (393).png" alt=""><figcaption><p>CNAME 레코드 입력</p></figcaption></figure>

### 5. IDO 콘솔에서 도메인 바인딩

IDO 콘솔의 '도메인 설정'을 열고 `ido.내도메인`(예: `ido.example.com`)을 입력한 뒤 확인을 누릅니다.

<figure><img src="../.gitbook/assets/image (394).png" alt=""><figcaption><p>콘솔 도메인 바인딩</p></figcaption></figure>

### 6. DNS 적용 대기

새로 구매한 도메인은 적용에 약 1시간이 걸릴 수 있으며 보통 10분 정도입니다. 적용 후 `ido.내도메인`을 열면 IDO 사이트에 접속할 수 있습니다.

## 결과와 주의사항

* 레코드 유형은 `CNAME`을 사용하고 A 레코드로 입력하지 마세요. 값은 고정적으로 `dns.gtokentool.com`입니다.
* 레코드 이름에는 `ido`만 입력하고 도메인 접미사를 붙이지 마세요. 콘솔에는 전체 주소 `ido.내도메인`을 바인딩합니다.
* 새 도메인의 DNS 적용에는 시간이 걸리며 10분~1시간은 정상입니다. 그동안 접속이 안 된다고 레코드를 반복해서 바꾸지 마세요.
* 1시간이 지나도 접속되지 않으면 CNAME이 저장되었는지 먼저 확인하고 공식 Telegram 커뮤니티에 문의하세요.

## 자주 묻는 질문

### Q: DNS 적용은 얼마나 걸리나요?

**A:** 보통 10분 정도이며 새 도메인은 최대 1시간이 걸릴 수 있습니다.

### Q: CNAME 값에는 무엇을 입력하나요?

**A:** `dns.gtokentool.com`을 고정 입력하고 레코드 이름에는 `ido`를 입력합니다.

### Q: 바인딩 후에도 접속이 안 되는 이유는 무엇인가요?

**A:** DNS 적용을 기다린 뒤 콘솔에 `ido.내도메인`이 바인딩되어 있는지, CNAME 레코드가 다른 레코드에 덮이지 않았는지 확인하세요.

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
