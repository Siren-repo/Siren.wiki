# 🤝 Convention





<h2>Code Convention</h2>
<p><code>Google Java Format 사용</code></p>
<p><a href="https://github.com/google/google-java-format">https://github.com/google/google-java-format</a></p>
<h2>Git Branch Strategy</h2>
<ul>
<li>
<p>GitLab Flow</p>

branch | des
-- | --
main | 배포용 브랜치
develop | 개발 머지용 브랜치(from main branch)
feature | 기능 개발용 브랜치(from develop branch)
hotfix | 버그 처리 브랜치(from main branch)


</li>
</ul>
<h2>ISSUE Template</h2>

<pre><code class="language-yaml">
name: ISSUE
description: 새로운 이슈 추가
body:
  - type: textarea
    attributes:
      label: 📄 Describe
      description: 해당 이슈에 대한 설명을 상세히 적어주세요
      placeholder: 오른쪽에 Assignees, Label, Project, MileStone 모두 체크
    validations:
      required: true
  - type: textarea
    attributes:
      label: ✅ Tasks
      description: 해야 하는 작업을 task 별로 상세히 작성해주세요
      placeholder: |
        - [ ] task1
        - [ ] task2
    validations:
      required: true
</code></pre>
<ul>
<li>title은 20자 이내 명사로 끝내는 문장으로 간단히 작성 (커밋헤더 포함 안시킴)</li>
<li>오른쪽에 해당 이슈 배당자, 라벨, 프로젝트, 마일스톤 반드시 표시</li>
</ul>
<h2>PR Template</h2>
<pre><code class="language-yaml">

## 🎯 What is this PR  
- 코드 변경 사유 및 목적 설명 

## 📄 Changes Made
- 구현 내용 설명

## 📸 Screenshot
- 스크린 샷 첨부

## 🙋🏻‍ Review Point  
- 리뷰어가 확인해야 할 사항 코멘트

## ✅ Test Checklist 
- [ ] 완료한 테스트 내용 작성 

## 🔗 Reference
Issue #{이슈번호}
</code></pre>
<ul>
<li>title은 20자 이내 명사로 끝내는 문장으로 간단히 작성 (커밋헤더 포함 안시킴)</li>
<li>오른쪽에 리뷰어, 라벨, 프로젝트, 마일스톤 반드시 지정</li>
<li>반드시 merge할 base 브랜치를 develop으로 변경해줘야함 (main ❌)</li>
</ul>