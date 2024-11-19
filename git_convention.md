<table>
  <tr>
    <th>Tag Name</th>
    <th>Description</th>
    <th>Body</th>
    <th>Footer(작업번호 작성 #{num})</th>
  </tr>
  <tr>
    <td>Feat</td>
    <td>새로운 기능을 추가</td>
    <td>본문은 한 줄당 72자 내로 작성한다.</td>
    <td></td>
  </tr>
  <tr>
    <td>Fix</td>
    <td>버그 수정</td>
    <td>양식에 구애받지 않고 최대한 상세히 작성한다.</td>
    <td>"유형: #이슈 번호" 형식으로 작성한다.</td>
  </tr>
  <tr>
    <td>Design</td>
    <td>CSS 등 사용자 UI 디자인 변경</td>
    <td rowspan="10">어떻게 변경했는지 보다 무엇을 변경했는지 또는 왜 변경했는지를 설명한다.</td>
    <td>Fixes: 이슈 수정 중 (아직 해결되지 않은 경우)</td>
  </tr>
  <tr>
    <td>!BREAKING CHANGE</td>
    <td>커다란 API 변경의 경우</td>
    <td rowspan="2"></td>
  </tr>
  <tr>
    <td>!HOTFIX</td>
    <td>급하게 치명적인 버그를 고쳐야하는 경우</td>
  </tr>
  <tr>
    <td>Refactor</td>
    <td>프로덕션 코드 리팩토링</td>
    <td>Resolves: 이슈를 해결한 경우</td>
  </tr>
  <tr>
    <td>Comment</td>
    <td>필요한 주석 추가 및 변경</td>
    <td>Related to: 해당 커밋에 관련된 이슈 번호(아직 해결되지 않은 경우)</td>
  </tr>
  <tr>
    <td>Docs</td>
    <td>문서 수정</td>
    <td>여러 개의 이슈 번호를 적을 때는 쉼표(,)로 구분한다.</td>
  </tr>
  <tr>
    <td>Test</td>
    <td>테스트 코드, 리펙토링 테스트 코드 추가, Production Code(실제로 사용하는 코드) 변경 없음</td>
    <td rowspan="2">Ref: 참고할 이슈가 있을 경우</td>
  </tr>
  <tr>
    <td>Chore</td>
    <td>빌드 업무 수정, 패키지 매니저 수정, 패키지 관리자 구성 등 업데이트, Production Code 변경 없음, 기타 등등</td>
  </tr>
  <tr>
    <td>Rename</td>
    <td>파일 혹은 폴더명을 수정하거나 옮기는 작업만인 경우</td>
    <td rowspan="2">ex) Fixes: #45 Related to: #34, #23</td>
  </tr>
  <tr>
    <td>Remove</td>
    <td>파일을 삭제하는 작업만 수행한 경우</td>
  </tr>
</table>