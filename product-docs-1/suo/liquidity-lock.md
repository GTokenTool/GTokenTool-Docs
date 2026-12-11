---
description: 'DEX 유동성 증서(LP 토큰)를 잠그고 유동성 약속을 공개, 만기 후 해제해 돌려받기.'
---

# 유동성 잠금(LP Lock)

유동성 잠금은 DEX의 LP 토큰(유동성 증서)을 잠급니다. LP 토큰이 잠기면 누구도 해제 전에 풀을 제거할 수 없어 프로젝트 팀이 커뮤니티에 유동성 약속을 공개할 수 있습니다.

잠그는 것은 LP 토큰 자체이며 풀 안의 두 자산이 아닙니다. 잠금 기간에도 사용자는 정상적으로 매매할 수 있고 유동성만 인출할 수 없습니다.



## 준비 사항

1. EVM 지갑([MetaMask 설치 튜토리얼](https://docs.gtokentool.com/fu-zhu-xin-xi/metamask-installation))과 Gas를 낼 네이티브 코인.
2. 이미 만든 유동성 풀과 해당 LP 토큰.
3. 미래의 해제 시점.

{% hint style="warning" %}
토큰에 이체세, 배당(LP 배당 포함), 주소당 최대 보유 제한이 있다면 먼저 현재 네트워크의 락업 컨트랙트 주소를 화이트리스트나 제외 목록에 추가하세요. 그렇지 않으면 락업 이체에 세금이 부과되거나 배당이 비정상이 되거나 주소당 보유 한도를 넘어 락업이 실패할 수 있습니다.
{% endhint %}

## 진행 단계

### 1. 지갑 연결 및 네트워크 선택

[https://www.gtokentool.com/lplock?chainId=56](https://www.gtokentool.com/lplock?chainId=56)을 열고 지갑을 연결해 네트워크를 선택합니다.

토큰 콘솔의 유동성 입구로 들어왔다면 페이지가 현재 풀의 LP 토큰 주소를 자동 입력하므로 3단계로 바로 넘어갈 수 있습니다.

<figure><img src="../.gitbook/assets/en-lock2-connect-2026-12.png" alt=""><figcaption><p>지갑 연결 시 Injected 선택</p></figcaption></figure>

<figure><img src="../.gitbook/assets/en-mx-lplock-form.png" alt=""><figcaption><p>거래 쌍 선택 및 LP 토큰 주소 분석</p></figcaption></figure>

### 2. LP 토큰 주소 분석

* **DEX 라우트**: 유동성을 만들 때 사용한 DEX를 선택합니다. 예: PancakeSwap V2.
* **토큰 주소 / 거래 쌍 토큰 주소**: 거래 쌍의 두 토큰을 입력합니다. 자주 쓰는 기본 풀 코인을 고르거나 임의 토큰 주소를 붙여 넣을 수 있습니다.
* `LP 주소 분석`을 누르면 페이지가 선택한 DEX의 factory에서 LP 토큰 주소를 도출하고 이름과 소수점을 표시합니다.

수동 모드로 전환해 LP 토큰 컨트랙트 주소를 직접 입력할 수도 있습니다.

### 3. 잠금 파라미터 입력

* **잠금 수량(LP 토큰)**: 잠글 LP 토큰 수량이며 지갑 잔액을 넘을 수 없습니다.
* **해제 시간**: 반드시 미래 시점.
* **락 이름**: 컨트랙트에 기록되며 비워 둘 수 있습니다. 예: '유동성 2년 잠금'.

<figure><img src="../.gitbook/assets/en-lock2-lp-form-2026-12.png" alt=""><figcaption><p>거래 쌍 선택, LP 주소 분석, 잠금 파라미터 입력</p></figcaption></figure>

### 4. 제출

처음 잠글 때는 LP 토큰을 락업 컨트랙트에 먼저 승인해야 하며 승인 한도가 충분하면 건너뜁니다.

`유동성 잠금 확인`을 누르고 지갑에서 승인과 잠금 거래를 완료합니다. 성공하면 [내 락 기록](https://www.gtokentool.com/lockrecords?chainId=56)에서 이 LP 락을 볼 수 있습니다.

<figure><img src="../.gitbook/assets/en-lock2-lp-submit-2026-12.png" alt=""><figcaption><p>확인 후 '제출'을 눌러 지갑에서 승인 및 잠금</p></figcaption></figure>

## 결과와 주의사항

* [내 락 기록](https://www.gtokentool.com/lockrecords?chainId=56)에서 토큰 락과 LP 락이 함께 나열되며 잠금 수량, 해제 완료 수량, 해제 시간, 상태를 볼 수 있습니다.
* 만기 후 `해제`를 눌러 LP 토큰을 돌려받습니다.
* 만기 전에는 `잠금 기간 연장`이나 `잠금 수량 추가`가 가능하며 컨트랙트는 수량 감소를 지원하지 않습니다.
* 잠금은 거래에 영향을 주지 않으며 사용자는 정상적으로 매매할 수 있고 풀의 유동성만 해제 전까지 인출할 수 없습니다.

<figure><img src="../.gitbook/assets/en-lock2-records-2026-12.png" alt=""><figcaption><p>생성 후 '내 락 기록'에서 확인</p></figcaption></figure>

## 자주 묻는 질문

### Q: 토큰을 잠그나요, BNB를 잠그나요?

**A:** LP 토큰을 잠급니다. LP 토큰은 풀에서의 지분을 나타내므로 이를 잠그면 해당 비율의 유동성을 잠그는 것과 같습니다.

### Q: 유동성 잠금이 사용자 거래에 영향을 주나요?

**A:** 아니요. 사용자는 계속 정상적으로 매매할 수 있고 프로젝트 팀이 해제 전에 잠긴 유동성을 인출할 수 없을 뿐입니다.

### Q: 미리 해제할 수 있나요?

**A:** 불가능합니다. 해제 시간이 컨트랙트에 기록되어 만기 전에는 인출할 수 없습니다.

### Q: 잠금 시간을 바꿀 수 있나요?

**A:** 연장은 가능하고 앞당길 수 없습니다. '내 락 기록'에서 '잠금 기간 연장'을 누르면 됩니다.

### Q: LP 주소가 분석되지 않는 이유는 무엇인가요?

**A:** DEX를 올바르게 선택했는지, 두 토큰 주소가 맞는지, 해당 거래 쌍이 실제로 그 DEX에서 유동성을 만든 적이 있는지 확인하세요. 분석에 실패하면 LP 토큰 주소를 직접 입력할 수 있습니다.

### Q: 해제 시간을 잊으면 어떻게 하나요?

**A:** 잠글 때 사용한 지갑으로 연결해 [내 락 기록](https://www.gtokentool.com/lockrecords?chainId=56)을 열면 각 기록에 해제 시간과 현재 상태가 표시됩니다.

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
