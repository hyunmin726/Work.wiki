<html>
<body>
<!--StartFragment--><h1><span>Development Guide</span></h1><h2><span>1. Development Workflow</span></h2><p><span>StudyInsight는 Feature Branch 전략을 기반으로 개발합니다.</span></p><ol start="1"><li><p><span>GitHub Issue 확인</span></p></li><li><p><span>Feature Branch 생성</span></p></li><li><p><span>기능 개발</span></p></li><li><p><span>Conventional Commits 적용</span></p></li><li><p><span>GitHub Push</span></p></li><li><p><span>Pull Request 생성</span></p></li><li><p><span>Code Review</span></p></li><li><p><span>Merge</span></p></li></ol><h2><span>2. Branch Naming Convention</span></h2>
Branch | Description
-- | --
main | 안정적인 코드
feature/* | 신규 기능
fix/* | 버그 수정
docs/* | 문서 수정
refactor/* | 코드 개선

<p><span>Example:</span></p><pre><code><span>git commit -m "feat: add study record management"</span></code></pre><h2><span>4. Pull Request Rules</span></h2><ul><li><p><span>작업 완료 후 PR 생성</span></p></li><li><p><span>변경 사항과 테스트 결과 작성</span></p></li><li><p><span>관련 Issue 연결</span></p></li><li><p><span>팀원 리뷰 진행</span></p></li><li><p><span>리뷰 피드백 반영 후 Merge</span></p></li></ul><h2><span>5. Code Review Convention</span></h2><h3><span>[MUST]</span></h3><p><span>반드시 수정해야 하는 문제</span></p><ul><li><p><span>기능 오류</span></p></li><li><p><span>데이터 처리 오류</span></p></li><li><p><span>보안 문제</span></p></li><li><p><span>데이터 누수</span></p></li></ul><h3><span>[SHOULD]</span></h3><p><span>개선을 권장하는 사항</span></p><ul><li><p><span>코드 가독성</span></p></li><li><p><span>변수명 개선</span></p></li><li><p><span>중복 코드 제거</span></p></li><li><p><span>예외 처리 개선</span></p></li></ul><h2><span>6. Development Rules</span></h2><ul><li><p><span>기존 프로젝트 구조를 최대한 유지합니다.</span></p></li><li><p><span>기능별로 책임을 분리합니다.</span></p></li><li><p><span>변경 사항에 대한 테스트를 수행합니다.</span></p></li><li><p><span>불필요한 코드 및 파일을 Commit하지 않습니다.</span></p></li></ul><h2><span>7. Related Documents</span></h2><ul><li><p><a href="Getting-Started"><span>Getting Started</span></a></p></li><li><p><a href="Troubleshooting"><span>Troubleshooting</span></a></p></li></ul><!--EndFragment-->
</body>
</html># Development Guide

## 1. Development Workflow

StudyInsight는 Feature Branch 전략을 기반으로 개발합니다.

1. GitHub Issue 확인
2. Feature Branch 생성
3. 기능 개발
4. Conventional Commits 적용
5. GitHub Push
6. Pull Request 생성
7. Code Review
8. Merge

## 2. Branch Naming Convention

| Branch | Description |
|---|---|
| main | 안정적인 코드 |
| feature/* | 신규 기능 |
| fix/* | 버그 수정 |
| docs/* | 문서 수정 |
| refactor/* | 코드 개선 |

Example:

```bash
git switch main
git pull origin main
git switch -c feature/study-record
```

## 3. Commit Convention

| Type | Description |
|---|---|
| feat | 기능 추가 |
| fix | 버그 수정 |
| docs | 문서 수정 |
| refactor | 코드 개선 |
| test | 테스트 추가 |
| chore | 기타 작업 |

Example:

```bash
git commit -m "feat: add study record management"
```

## 4. Pull Request Rules

- 작업 완료 후 PR 생성
- 변경 사항과 테스트 결과 작성
- 관련 Issue 연결
- 팀원 리뷰 진행
- 리뷰 피드백 반영 후 Merge

## 5. Code Review Convention

### [MUST]
반드시 수정해야 하는 문제

- 기능 오류
- 데이터 처리 오류
- 보안 문제
- 데이터 누수

### [SHOULD]
개선을 권장하는 사항

- 코드 가독성
- 변수명 개선
- 중복 코드 제거
- 예외 처리 개선

## 6. Development Rules

- 기존 프로젝트 구조를 최대한 유지합니다.
- 기능별로 책임을 분리합니다.
- 변경 사항에 대한 테스트를 수행합니다.
- 불필요한 코드 및 파일을 Commit하지 않습니다.

## 7. Related Documents

- [[Getting Started](https://github.com/hyunmin726/Work/wiki/Getting-Started)](Getting-Started)
- [[Troubleshooting](https://github.com/hyunmin726/Work/wiki/Troubleshooting)](Troubleshooting)