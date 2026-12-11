---
description: 'Sui Wallet(현재 Slush) 지갑 설치와 사용: 확장 프로그램과 모바일.'
---

# Sui Wallet 지갑 설치 사용 튜토리얼

Sui Wallet은 Sui 공식 지갑으로 현재 **Slush**로 이름이 바뀌었고 브라우저 확장과 모바일 앱을 지원합니다. SUI와 각종 Sui 토큰을 관리하고 DApp에 연결하며 Mainnet, Testnet, Devnet을 전환할 수 있습니다.

이 글은 공식 확장과 모바일 설치 흐름을 보여 줍니다. 다른 확장 지갑을 쓰려면 Suiet가 2026년 11월 서비스를 종료했으므로 더 이상 권장하지 않습니다.

## 영상 튜토리얼

{% embed url="https://www.youtube.com/watch?v=DC1uqo8N6UU" %}

## 준비 사항

1. Chrome 또는 Chromium 기반 브라우저, 안드로이드 기기라면 Google Play.
2. Chrome 웹 스토어나 Google Play에 정상 접속할 수 있는 네트워크 환경.
3. 오프라인 니모닉 백업 수단. 비밀번호는 지갑 잠금 해제, 니모닉은 복구에 쓰이므로 둘 다 잘 보관하세요.

## 진행 단계

### 1. 공식 지갑 확장 설치

Chrome 웹 스토어에서 `Sui Wallet` 또는 `Slush`를 검색해 공식 버전을 선택하고 'Chrome에 추가'를 클릭합니다.

[https://chromewebstore.google.com/detail/sui-wallet/opcgpfmipidbgpenhmajoajpbobppdil](https://chromewebstore.google.com/detail/sui-wallet/opcgpfmipidbgpenhmajoajpbobppdil)

설치 후 브라우저 오른쪽 위 확장 프로그램 바에서 지갑을 엽니다.

<figure><img src="../.gitbook/assets/en-sui4-slush-welcome.png" alt="Slush 지갑 환영 페이지"><figcaption><p>Slush(구 Sui Wallet) 환영 페이지</p></figcaption></figure>

### 2. 계정 생성 또는 가져오기

`Get started`를 누른 뒤 휴대폰/이메일 로그인을 선택하거나 `Skip`으로 건너뛰고 계정 생성 방식을 선택합니다.

* **Social login**: Google, Apple, Facebook, Twitch 로그인
* **Passphrase**: 12단어 복구 문구 생성 또는 가져오기(권장, 지갑을 직접 통제)
* **Private key**: 개인키로 기존 계정 가져오기
* **Ledger**: 하드웨어 지갑 연결

<figure><img src="../.gitbook/assets/en-sui4-slush-choose-account.png" alt="계정 생성 방식 선택"><figcaption><p>계정 생성 방식: 소셜 로그인 / 12단어 / 개인키 / Ledger</p></figcaption></figure>

### 3. 니모닉 백업 및 비밀번호 설정

`Passphrase → Create`를 선택하면 지갑이 12단어 복구 문구를 생성합니다. 순서대로 오프라인에 적고 스크린샷을 찍거나 메신저로 보내지 마세요. 저장을 확인한 뒤 `I saved my passphrase`를 체크하고 `Next`를 누릅니다.

<figure><img src="../.gitbook/assets/sui-wallet-passphrase.png" alt="12단어 복구 문구 저장"><figcaption><p>12단어 복구 문구 저장(예시, 단어는 가림)</p></figcaption></figure>

이어서 지갑 비밀번호를 설정합니다. 비밀번호는 지갑 잠금 해제와 거래 확인에 쓰이며 니모닉 복구를 대신할 수 없습니다.

### 4. 지갑 메인 화면

생성 후 지갑 홈으로 들어가며 왼쪽에 `Home / Earn / Activity / Apps / Profile`이 있고 왼쪽 아래에 현재 주소가 표시되며 복사 아이콘을 누르면 전체 주소를 복사합니다.

<figure><img src="../.gitbook/assets/sui-wallet-home.png" alt="Slush 지갑 홈"><figcaption><p>지갑 메인 화면(예시는 Devnet 환경)</p></figcaption></figure>

### 5. 네트워크 전환(개발자)

왼쪽 아래 `Profile` → `Network`에서 `Mainnet / Testnet / Devnet`을 전환합니다.

<figure><img src="../.gitbook/assets/sui-wallet-network.png" alt="네트워크 전환"><figcaption><p>Profile → Network에서 메인넷/테스트넷/개발넷 전환</p></figcaption></figure>

* 실제 발행과 거래는 `Mainnet`을 사용하세요.
* 테스트넷/개발넷 테스트 SUI는 Sui 공식 수도꼭지 [https://faucet.sui.io/](https://faucet.sui.io/)에서 받을 수 있습니다.

### 6. 모바일 사용

공식 지갑은 **Slush**(구 Sui Wallet)로 전면 개명되었습니다.

* Android는 Google Play, iOS는 App Store에서 'Slush'를 검색해 내려받습니다.
* 구버전 Sui Wallet은 **2026년 2월 17일** 지원 종료되므로 새 Slush를 사용하세요.
* 모바일 계정 생성 흐름은 확장과 같습니다. 'Passphrase'로 12단어 계정을 만들거나 가져오고(소셜 로그인/개인키 가져오기도 가능) 니모닉을 저장하고 비밀번호를 설정합니다.
* 개발자는 'Profile → Network'에서 메인넷/테스트넷/개발넷을 전환하고 테스트 SUI는 Sui 공식 수도꼭지 [https://faucet.sui.io/](https://faucet.sui.io/)에서 받습니다.

<figure><img src="../.gitbook/assets/en-sui4-slush-mobile-welcome.png" alt="Slush 모바일 환영 페이지"><figcaption><p>Slush 모바일: 환영 페이지</p></figcaption></figure>

<figure><img src="../.gitbook/assets/en-sui4-slush-mobile-create.png" alt="Slush 모바일 계정 생성"><figcaption><p>Slush 모바일: 계정 생성 방식 선택</p></figcaption></figure>

## 결과와 주의사항

* 비밀번호와 니모닉을 모두 안전하게 보관하세요. 비밀번호는 잠금 해제, 니모닉은 복구용이며 잃으면 되찾을 수 없습니다.
* 확장 설치 후 GTokenTool 페이지로 돌아가 '지갑 연결'을 누르고 Sui Wallet(Slush)을 선택하면 연결됩니다.
* 테스트넷 SUI는 실제 가치가 없으며 메인넷 발행·거래에는 실제 SUI가 필요합니다.
* 공식 지갑이 Slush로 개명되었으므로 설치 시 `Sui Wallet` 또는 `Slush`를 검색해도 됩니다.
* 신뢰할 수 있는 기기에서 작업하고 시크릿 창이나 공용 PC에서는 지갑을 만들지 마세요.

## 자주 묻는 질문

### Q: Sui Wallet과 Slush의 관계는 무엇인가요?

**A:** 같은 공식 지갑이며 Slush가 새 브랜드명입니다. 확장과 모바일 모두 같은 팀이 유지합니다.

### Q: Suiet 지갑을 아직 쓸 수 있나요?

**A:** 아닙니다. Suiet는 2026년 11월 14일 서비스를 종료했고 Chrome 확장도 내려갔습니다. Sui Wallet(Slush) 또는 Sui를 지원하는 다른 지갑을 사용하세요.

### Q: 수도꼭지에서 받은 SUI를 쓸 수 있나요?

**A:** Testnet / Devnet에서만 쓸 수 있고 실제 가치는 없습니다. 메인넷 발행에는 실제 SUI가 필요합니다.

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
