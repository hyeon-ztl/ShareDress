<img src="./docs/readme/cover-light.svg#gh-light-mode-only" width="100%" alt="ShareDress · 친구와 코디를 주고받는 디지털 옷장">
<img src="./docs/readme/cover-dark.svg#gh-dark-mode-only" width="100%" alt="ShareDress · 친구와 코디를 주고받는 디지털 옷장">

옷을 디지털 옷장에 등록하고, 공유 링크로 친구에게 코디를 추천받는 패션 SNS.

<h2>비회원 코디 추천 흐름 개선</h2>

<img src="./docs/readme/results-light.svg#gh-light-mode-only" width="100%" alt="추천 완료 전 이탈률 66.4%에서 27.6%로 감소. 비회원 가입 전환율 9.0%에서 21.3%로 상승.">
<img src="./docs/readme/results-dark.svg#gh-dark-mode-only" width="100%" alt="추천 완료 전 이탈률 66.4%에서 27.6%로 감소. 비회원 가입 전환율 9.0%에서 21.3%로 상승.">

<h3>출발점 · 가입 전에 친구의 옷장부터</h3>

초기 MVP에서 홍보로 유입된 사용자의 가입률은 **4%**였습니다. 비회원은 가입하기 전까지 서비스를 둘러볼 수 없었습니다. 친구와 어떤 코디를 주고받을 수 있는지 알기 전에 가입부터 해야 하는 흐름이 진입 장벽이라고 봤습니다.

그래서 **프로필 공유 기능**을 도입했습니다. 링크를 받은 친구는 가입 없이 옷장을 둘러보고, 친구가 등록한 옷을 볼 수 있게 됐습니다. 다음 과제는 이렇게 들어온 방문자가 코디 추천을 시작하고 가입까지 이어지도록 돕는 일이었습니다.

<br>

<h3>01. 코디 추천을 완료한 뒤 가입 안내</h3>

- **기존** · 공유 링크로 친구의 옷장을 볼 수 있지만, 코디 추천을 누르면 가입부터 안내
- **변경** · 비회원도 코디를 만들 수 있게 하고, 추천 완료 후 가입 안내
- **결과** · 가입 전환율 **12.3% → 9.0%** 하락

<table width="100%">
  <thead><tr>
    <th width="50%" align="center">변경 전 · 추천 시작 시 가입</th>
    <th width="50%" align="center">변경 후 · 추천 완료 후 가입</th>
  </tr></thead>
  <tbody><tr>
    <td align="center"><img src="./docs/readme/signup-before-try.webp" width="285" alt="친구의 옷장에서 코디 추천 버튼을 누르면 바로 가입 안내가 뜨는 시연"></td>
    <td align="center"><img src="./docs/readme/try-before-signup.webp" width="285" alt="비회원이 먼저 코디를 만들고 완료 후 가입 안내를 받는 시연"></td>
  </tr></tbody>
</table>

<br>

<h3>02. 추천을 시작하고도 완료하지 못한 이유 확인</h3>

- **퍼널** · `추천 진입 → 추천 완료 → 회원가입`에서 두 구간의 이탈률이 각각 약 70%
- **판단** · 추천 버튼을 누르고도 완료하지 못한 **진입 → 완료** 구간을 우선 분석
- **인터뷰** · 아이템을 선택해 코디를 만드는 방법을 몰라 중단

<img src="./docs/readme/funnel-before-light.svg#gh-light-mode-only" width="100%" alt="가이드 추가 전 퍼널. 추천 진입 100%, 추천 완료 33.6%, 회원가입 9.0%.">
<img src="./docs/readme/funnel-before-dark.svg#gh-dark-mode-only" width="100%" alt="가이드 추가 전 퍼널. 추천 진입 100%, 추천 완료 33.6%, 회원가입 9.0%.">

<br>

<h3>03. 추천 화면에 사용법 가이드 추가</h3>

- **변경** · 추천 화면에 들어오면 아이템을 골라 코디를 만드는 예시 표시
- **결과** · 추천 완료율 **33.6% → 72.4%** (**+38.8%p**), 가입 전환율 **9.0% → 21.3%**

<p align="center">
  <img src="./docs/readme/recommendation-guide.webp" width="340" alt="아이템 선택 방법과 코디 예시를 보여주는 사용법 가이드 시연">
  <br>
  <sub>코디 추천 화면 진입 시 보여주는 사용법 가이드</sub>
</p>

<img src="./docs/readme/funnel-after-light.svg#gh-light-mode-only" width="100%" alt="가이드 추가 후 퍼널. 추천 진입 100%, 추천 완료 72.4%, 회원가입 21.3%.">
<img src="./docs/readme/funnel-after-dark.svg#gh-dark-mode-only" width="100%" alt="가이드 추가 후 퍼널. 추천 진입 100%, 추천 완료 72.4%, 회원가입 21.3%.">
