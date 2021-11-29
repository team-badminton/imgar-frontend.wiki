## 진행 상황
### 1. 지난 데일리 스크럼부터 지금까지 내가 완수한 것
<table>
<tr>
<td>김정원</td>
<td>중간발표, Favorites 탭 구현(lazy컴포넌트 문제 해결), Posts탭 구현완료, Comments 부분 구현 완료</td>
</tr>
<tr>
<td>김영종</td>
<td> 중간발표준비, rtk query를 활용하여 무한 스크롤을 어떻게 구현할 것인지 조사 </td>
</tr>
<tr>
<td>조현정</td>
<td>중간 발표 준비 및 발표, 카테고리 리렌더링 오류를 해결하기 위해 DropDownList 컴포넌트를 SelectBox 컴포넌트로 수정 후 적용</td>
</tr>
</table>

### 2. 다음 데일리 스크럼까지 하기로 한 것
<table>
<tr>
<td>김정원</td>
<td>Profile 페이지 모두 구현완료</td>
</tr>
<tr>
<td>김영종</td>
<td>모든 기능 구현 마무리(댓글 및 좌사이드 우사이드)</td>
</tr>
<tr>
<td>조현정</td>
<td>Masonry Gallery 무한 스크롤 기능 구현 완료</td>
</tr>
</table>

### 3. 현재 문제가 되고 있는 것
<table>
<tr>
<td>김정원</td>
<td>Comments에서 인피니티 스크롤 구현중 Instersection Observer에서 계속해서 요청을 2번 이상 보내는 문제, momentjs가 deprecated되었기 때문에 다른 라이브러리 사용해야 하는 문제</td>
</tr>
<tr>
<td>김영종</td>
<td>1. 댓글의 다음 댓글이 존재하는지를 서버에서 보내주지 않는 경우에 어떻게 구현할 것인가? 2. rtk-query에서 제공하는 createApi는 이전에 응답받은 데이터를 저장하는 기능이 없다. 따라서 무한스크롤 처럼 이전 페이지의 데이터가 필요한 경우에 어떻게 구현할 것인가? 3. image를 요청할 때 요청 주소가 gallery와 image로 나뉘는 문제(#167)</td>
</tr>
<tr>
<td>조현정</td>
<td>-</td>
</tr>
</table>