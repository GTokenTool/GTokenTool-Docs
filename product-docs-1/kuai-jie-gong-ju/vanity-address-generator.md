---
description: '컨트랙트 배니티 주소 도구: CREATE2 salt를 스캔해 지정한 접두사·접미사가 붙은 컨트랙트 주소를 배포 전에 확인.'
---

# 컨트랙트 배니티 주소 도구

안내: 먼저 MetaMask 지갑 확장 프로그램을 설치하세요. 튜토리얼: [https://docs.gtokentool.com/fu-zhu-xin-xi/metamask-installation](https://docs.gtokentool.com/fu-zhu-xin-xi/metamask-installation)

## 준비 사항

* 컨트랙트를 배포할 지갑 주소와 팩토리 파라미터(페이지 표시 기준).
* 원하는 주소 접두사 또는 접미사.
* 배니티 주소 스캔은 로컬에서 계산되며 무료입니다.

## 진행 단계

### 1. 도구 접속 및 지갑 연결

[컨트랙트 배니티 주소 도구](https://gtokentool.com/tool/vanity?chainId=56)를 열고 지갑을 연결해 네트워크를 확인합니다.

<figure><img src="../.gitbook/assets/batch2-vanity-top.png" alt=""><figcaption><p>지갑 연결 후 컨트랙트 배니티 주소 도구로 진입</p></figcaption></figure>

### 2. 접두사·접미사 설정 후 스캔

원하는 주소 접두사나 접미사를 입력하고 스캔을 누릅니다. 스캔은 로컬에서 계산되며 무료입니다.

<figure><img src="../.gitbook/assets/batch2-vanity-scan.png" alt=""><figcaption><p>undefined</p></figcaption></figure>

### 3. Bytecode 복사 후 배포

원하는 주소를 찾으면 페이지가 제시한 Bytecode를 복사해 배포 도구에서 사용합니다(배포에는 Gas가 필요).

## 결과와 주의사항

* 도구가 CREATE2 salt를 스캔해 지정한 접두사/접미사가 붙은 컨트랙트 주소를 생성하며 주소만 바뀌고 컨트랙트 로직은 바뀌지 않습니다.
* 스캔은 로컬에서 계산되어 플랫폼 요금이 없으며 조건이 길수록 시간이 오래 걸립니다.
* 결과를 찾으면 salt / 주소를 해당 컨트랙트 생성 페이지에 입력한 뒤 배포합니다.
* 조건이 너무 길어 찾지 못하면 접두사/접미사를 줄이거나 조건을 바꿔 다시 시도하세요.

## 자주 묻는 질문

### Q: 배니티 주소 도구에 요금이 있나요?

**A:** 무료이며 로컬 계산만 사용합니다.

### Q: 접두사와 접미사를 모두 설정할 수 있나요?

**A:** 페이지가 지원하는 필드를 기준으로 하며 조건이 길수록 오래 걸립니다.

### Q: 생성 후 어떻게 사용하나요?

**A:** salt / 주소 결과를 해당 컨트랙트 생성 페이지에 입력합니다.

### Q: 반드시 찾을 수 있나요?

**A:** 조건이 길수록 어려우며 찾지 못하면 접두사/접미사를 줄이거나 조건을 바꾸세요.
