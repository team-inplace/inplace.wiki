<h1>Commit Convention</h1>

Tag Name | Description
-- | --
feat | 새로운 기능을 추가
fix | 버그 수정
design | CSS 등 사용자 UI 디자인 변경
HOTFIX | 급하게 치명적인 버그를 고쳐야하는 경우
style | 코드 포맷 변경, 세미 콜론 누락, 코드 수정이 없는 경우
refactor | 코드 리팩토링
comment | 필요한 주석 추가 및 변경
docs | 문서 수정
test | 테스트 코드, 리펙토링 테스트 코드 추가
chore | 빌드 업무 수정, 패키지 매니저 수정, 패키지 관리자 구성 등 업데이트
rename | 파일 혹은 폴더명을 수정하거나 옮기는 작업만인 경우
remove | 파일을 삭제하는 작업만 수행한 경우


<h3>예시</h3>
<p>[feat] 로그인 기능 구현</p>
<p>JWT 기반 로그인 기능을 추가했습니다.
로그인 성공 시 JWT 토큰을 발급하며, 이후 요청에 대한 인증 절차를 추가할 예정입니다.</p>
<p>관련 이슈: #12</p>
<pre><code class="language-markdown">[feat] 로그인 기능 구현

JWT 기반 로그인 기능을 추가했습니다.
로그인 성공 시 JWT 토큰을 발급하며, 이후 요청에 대한 인증 절차를 추가할 예정입니다.

관련 이슈: #12
</code></pre>
<h3>커밋 시 주의사항</h3>
<ul>
<li><strong>커밋 단위를 작게 유지</strong>
<ul>
<li>커밋은 하나의 기능이나 수정 사항을 반영하도록 합니다.</li>
</ul>
</li>
<li><strong>명확하고 간결한 메시지 작성</strong>
<ul>
<li>해당 변경 사항을 명확히 설명합니다. 핵심을 담은 간결한 메시지를 작성하도록 합니다.</li>
</ul>
</li>
<li><strong>태그의 일관성 유지</strong>
<ul>
<li>태그를 통해 커밋의 목적을 쉽게 파악할 수 있도록 일관되게 사용합니다.</li>
</ul>
</li>
</ul>
<!-- notionvc: c9fb7220-a7ab-423c-8d26-f5bcb65bc31e -->