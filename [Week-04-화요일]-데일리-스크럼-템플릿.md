## 진행 상황
### 1. 지난 데일리 스크럼부터 지금까지 내가 완수한 것
<table>
<tr>
<td>김정원</td>
<td>Profile About 페이지 완료, 폰트 설정, Tooltip 접근성 관련 수정, 라우팅 Suspense추가 및 Loading컴포넌트 구현, MainContainer 컴포넌트 개선</td>
</tr>
<tr>
<td>김영종</td>
<td>댓글 컴포넌트 구현중(#31)</td>
</tr>
<tr>
<td>조현정</td>
<td>DropDownList 컴포넌트를 gallery 페이지에서도 쓸 수 있도록 리팩토링(#120)
</td>
</tr>
</table>

### 2. 다음 데일리 스크럼까지 하기로 한 것
<table>
<tr>
<td>김정원</td>
<td>야무님 피드백 개선하기, Profile Favorite 완성하기! 제발!</td>
</tr>
<tr>
<td>김영종</td>
<td>야무님 피드백 개선하기, 댓글 구현 완료</td>
</tr>
<tr>
<td>조현정</td>
<td>MasonryGalleryHeader 완성(#141, #140, #136, #135)
DropDownList 컴포넌트 storybook 세분화(#139)
DropDownList 컴포넌트와 MasonryGalleryHeader 컴포넌트 스타일 완성(#118)

</td>
</tr>
</table>

### 3. 현재 문제가 되고 있는 것
<table>
<tr>
<td>김정원</td>
<td>-</td>
</tr>
<tr>
<td>김영종</td>
<td>Button 컴포넌트에서 img prop에 svg를 Node로 입력 받았을 경우 class를 지정하여 styled component에서 css를 적용하고 있다. 하지만, svg의 css를 외부에서 수정해야하는 경우에 요소를 선택하는 점수가 class가 더 높기 때문에 적용이 안되는 문제가 발생했다. 이 구조를 어떻게 바꾸어 해결할 수 있을지 고민중이다.</td>
</tr>
<tr>
<td>조현정</td>
<td>내가 만든 컴포넌트를 어떻게 다름 사람이 이해하기 좋게 문서화할 지 고민,
DropDownList 컴포넌트의 경우 스타일은 비슷한데 기능이 다를 때, 이벤트 핸들러를 어떻게 처리해줄지 고민, React에서 이벤트 핸들러에 매개변수 받는 법?</td>
</tr>
</table>