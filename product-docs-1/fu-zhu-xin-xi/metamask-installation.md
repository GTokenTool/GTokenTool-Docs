---
description: 공식 웹사이트에서 MetaMask 지갑을 설치하고, 지갑을 생성·가져오기하고, 니모닉을 백업한 뒤 BNB Chain 네트워크를 추가하는 방법.
---

# MetaMask 지갑 설치 튜토리얼

MetaMask는 Chrome, Edge, Brave, Firefox를 지원하는 브라우저 확장 지갑이며 모바일 앱도 있습니다. 개인키와 니모닉은 사용자의 기기에만 저장되며 GTokenTool은 이를 보관하지 않으며 보관할 수도 없습니다.

이 글은 데스크톱 브라우저에서 처음부터 설치하고, 설치 후 **BNB Chain** 네트워크를 추가하는 과정을 다룹니다. 모바일 앱 관련 주의사항은 글 끝에 정리했습니다.

## 영상 튜토리얼

{% embed url="https://youtu.be/LWRh4G8Bxkc" %}

## 준비 사항

1. Chrome, Edge, Brave 또는 Firefox 브라우저가 설치된 PC.
2. 약 10분의 시간과 니모닉을 **오프라인**으로 기록할 곳(종이와 펜이면 충분).
3. 이후 온체인 작업에 쓸 약간의 BNB(Gas). 지갑 설치 자체는 무료입니다.

{% hint style="warning" %}
공식 웹사이트 `metamask.io` 또는 브라우저의 공식 앱 스토어에서만 설치하세요. 검색 결과에 이름이 같은 가짜 확장 프로그램이 섞일 수 있으므로 설치 전에 게시자 **metamask.io**를 확인하세요.
{% endhint %}

## 진행 단계

### 1. 브라우저 확장 프로그램 설치

[MetaMask 공식 다운로드 페이지](https://metamask.io/download/)를 열고 사용하는 브라우저를 선택하거나, Chrome 웹 스토어에서 **MetaMask**를 검색합니다.

여우 아이콘과 게시자 `metamask.io`를 확인하고 'Add to Chrome' → '확장 프로그램 추가'를 누릅니다. 설치가 끝나면 브라우저 툴바에 아이콘을 고정해 두면 다음에 열기 편합니다.

<figure><img src="../.gitbook/assets/en-aux-metamask-webstore-search.png" alt=""><figcaption><p>Chrome 웹 스토어에서 MetaMask 검색, 게시자 metamask.io 확인</p></figcaption></figure>

<figure><img src="../.gitbook/assets/en-aux-metamask-download-chrome.png" alt=""><figcaption><p>'Add to Chrome'을 눌러 확장 프로그램 설치</p></figcaption></figure>

<figure><img src="../.gitbook/assets/3 (1).png" alt=""><figcaption><p>브라우저 팝업에서 '확장 프로그램 추가' 클릭</p></figcaption></figure>

<figure><img src="../.gitbook/assets/4 (1).png" alt=""><figcaption><p>설치 후 MetaMask 아이콘을 툴바에 고정</p></figcaption></figure>

### 2. 새 지갑 생성 또는 기존 지갑 가져오기

MetaMask를 처음 열면 다음 중에서 선택합니다.

* **새 지갑 생성**: 완전히 새로운 지갑을 만들며 처음 사용하는 경우에 적합합니다.
* **지갑 가져오기**: 니모닉이나 개인키가 이미 있을 때 선택하며, 안내에 따라 니모닉 12단어를 입력하면 기존 지갑이 복구됩니다.

새 지갑을 만들 때는 **로그인 비밀번호**를 설정합니다. 이 비밀번호는 본 기기의 MetaMask 잠금 해제에만 쓰이며 니모닉도 온체인 비밀번호도 아닙니다. 비밀번호를 잊어버리면 니모닉으로 다시 가져올 수 있습니다.

### 3. 니모닉 백업

지갑을 만들면 MetaMask가 영문 단어 12개를 보여 줍니다. 이것이 **니모닉(Secret Recovery Phrase)**이며 지갑의 유일한 증표입니다.

* 순서대로 종이에 적어 본인만 접근할 수 있는 곳에 보관하세요.
* 스크린샷을 찍거나 클라우드에 저장하거나 메신저로 보내지 마세요.
* 이 12단어를 가진 사람은 누구든 지갑의 모든 자산을 옮길 수 있습니다.
* 안내에 따라 단어를 차례로 클릭해 확인한 뒤 지갑 홈으로 들어갑니다.

{% hint style="danger" %}
니모닉을 잃으면 지갑과 자산을 되찾을 수 없고, 유출되면 지갑을 남에게 넘긴 것과 같습니다. GTokenTool 고객센터는 니모닉이나 개인키를 요구하지 않습니다.
{% endhint %}

### 4. BNB Chain 네트워크 추가

MetaMask는 기본적으로 Ethereum 네트워크를 표시합니다. 지갑 상단의 네트워크 선택기를 눌러 목록에서 **Binance Smart Chain / BNB Chain**을 찾습니다.

* '추가'가 표시되면 누르고, 지갑 팝업에서 '승인'을 누릅니다.
* 이미 활성화되어 있으면 바로 선택하면 됩니다.

추가에 성공하면 BNB Chain으로 전환되며 지갑 주소는 그대로이고 잔액 단위가 BNB로 바뀝니다.

<figure><img src="../.gitbook/assets/5 (30).png" alt=""><figcaption><p>지갑 상단의 네트워크 선택기 클릭</p></figcaption></figure>

<figure><img src="../.gitbook/assets/6 (29).png" alt=""><figcaption><p>목록에서 Binance Smart Chain을 찾아 '추가' 클릭</p></figcaption></figure>

<figure><img src="../.gitbook/assets/7 (22).png" alt=""><figcaption><p>지갑 팝업에서 네트워크 정보를 확인하고 '승인' 클릭</p></figcaption></figure>

<figure><img src="../.gitbook/assets/8 (17).png" alt=""><figcaption><p>Binance Smart Chain으로 전환</p></figcaption></figure>

<figure><img src="../.gitbook/assets/9 (15).png" alt=""><figcaption><p>전환 후 주소는 그대로, 잔액은 BNB로 표시</p></figcaption></figure>

{% hint style="info" %}
네트워크 목록에 BNB Chain이 없다면 '사용자 정의 네트워크 추가'를 눌러 아래를 입력하세요.

* 네트워크 이름: BNB Chain
* RPC URL: `https://bsc-dataseed.binance.org/`
* Chain ID: `56`
* 통화 기호: `BNB`
* 블록 탐색기: `https://bscscan.com`

저장한 뒤 해당 네트워크로 전환하면 됩니다.
{% endhint %}

### 5. 모바일 앱(선택)

모바일에서는 App Store나 Google Play에서 **MetaMask**를 검색해 배포자를 확인하거나, 공식 다운로드 페이지에서 QR 코드를 스캔합니다.

휴대폰과 PC는 같은 지갑을 함께 쓸 수 있습니다. 휴대폰에서 '지갑 가져오기'를 선택하고 같은 니모닉 12단어를 입력하면 같은 주소와 자산이 보입니다. 다른 사람의 휴대폰이나 신뢰할 수 없는 기기에서는 니모닉을 가져오지 마세요.

## 결과와 주의사항

* 브라우저 툴바에 여우 아이콘이 나타나고 네트워크가 **BNB Chain**으로 전환되며 주소가 `0x`로 시작합니다.
* 거래소에서 이 주소로 BNB를 출금할 때 네트워크를 **BNB Chain(BEP-20)**으로 선택해야 합니다. 네트워크를 잘못 고르면 자산이 도착하지 않을 수 있습니다.
* 니모닉은 오프라인에만 보관하세요. 유출이 의심되면 즉시 새 지갑을 만들고 자산을 옮기세요.
* 지갑 설치는 무료이며 온체인 작업에만 BNB를 Gas로 사용합니다.

## 자주 묻는 질문

### Q: 설치 후 여우 아이콘을 찾을 수 없습니다.

**A:** 브라우저 오른쪽 위의 확장 프로그램 아이콘을 눌러 목록에서 MetaMask를 찾고 옆의 고정 버튼을 누르세요. `chrome://extensions`를 열어 확장 프로그램이 활성화되어 있는지 확인할 수도 있습니다.

### Q: 로그인 비밀번호를 잊었습니다.

**A:** 로그인 비밀번호는 본 기기 잠금 해제에만 쓰입니다. MetaMask 로그인 페이지에서 '비밀번호 찾기'를 선택하고 니모닉으로 지갑을 다시 가져와 새 비밀번호를 설정하면 됩니다.

### Q: 니모닉을 잃으면 되찾을 수 있나요?

**A:** 아닙니다. 니모닉은 지갑의 유일한 증표이며 MetaMask와 GTokenTool 모두 되찾을 수 없습니다. 반드시 생성 시 오프라인으로 백업하세요.

### Q: 지갑에 0 BNB가 표시되는 이유는 무엇인가요?

**A:** 새 지갑에 잔액이 없는 것은 정상입니다. 거래소나 다른 지갑에서 BNB를 입금해야 표시되며, 이체 시 네트워크를 BNB Chain으로 선택해야 합니다.

### Q: 반드시 BNB Chain을 추가해야 하나요?

**A:** GTokenTool의 BSC 도구를 사용할 때 필요합니다. 최신 MetaMask는 BNB Chain이 네트워크 목록에 이미 있을 수 있으며 선택하거나 '추가'를 누르면 됩니다.

### Q: PC와 휴대폰은 같은 지갑인가요?

**A:** 같은 니모닉을 가져오면 같은 지갑, 같은 주소입니다. 가져오지 않으면 서로 다른 두 지갑입니다.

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
