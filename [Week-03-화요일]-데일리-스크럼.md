## 진행 상황
### 1. 지난 데일리 스크럼부터 지금까지 내가 완수한 것
<table>
<tr>
<td>김정원</td>
<td>Header 컴포넌트를 MainContainer 컴포넌트로 변경(헤더와 본문을 하나로 묶어야 레이아웃이 구성될 수 있음), MainContainer 컴포넌트 애니메이션 구현</td>
</tr>
<tr>
<td>김영종</td>
<td>Button 컴포넌트 interface부분에서 $(transient)를 사용하지 않도록 수정, 새로운 룰에 따른 상식선에 알 수 없는 defaultProp 모두 제거, Avatar, Button, Image, PostHeader 리펙토링 </td>
</tr>
<tr>
<td>조현정</td>
<td>ImageCard 컴포넌트 피드백 및 일부 수정, Masonry 레이아웃 구현(일단 동작하는 코드)</td>
</tr>
</table>

### 2. 다음 데일리 스크럼까지 하기로 한 것
<table>
<tr>
<td>김정원</td>
<td>야무님 수정사항 반영하기, 프로필 페이지 만들기</td>
</tr>
<tr>
<td>김영종</td>
<td>1차 pullrequest 피드백 사항 모두 반영하기, PostComponents 구현 시작</td>
</tr>
<tr>
<td>조현정</td>
<td>Masonry 레이아웃 코드 리팩토링 및 uniform 레이아웃 구현, ImageCard 컴포넌트 피드백 및 수정</td>
</tr>
</table>

### 3. 현재 문제가 되고 있는 것
<table>
<tr>
<td>김정원</td>
<td>선언형 으로 작성한 애니메이션 개선사항 없을지 생각 해보기 (라이브러리 사용 등)</td>
</tr>
<tr>
<td>김영종</td>
<td>Avatar 컴포넌트를 구현하며, 확장에 용이한 컴포넌트를 설계하는 방법에 대해 깊게 고민하였다. 확장에 용이하면 컴포넌트 설계 난이도가 높아지고, 도메인을 제거함에 따라 interface가 복잡해질 가능성이 있다. 프로젝트를 완수하기 위한 시간이 한정적이기 때문에 너무 복잡하지 않은 적당선에서 컴포넌트를 구현하자.</td>
</tr>
<tr>
<td>조현정</td>
<td>Masonry 레이아웃 코드 리팩토링(css의 값을 ts에서 상수로 사용하려는 것과 그에 따른 타입 정의)</td>
</tr>
</table>