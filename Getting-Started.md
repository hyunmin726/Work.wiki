# Getting Started

## 1. Project Introduction

StudyInsight는 학습 데이터를 활용하여 사용자의 학습 패턴을 분석하고 성적 예측 및 학습 인사이트를 제공하는 서비스입니다.

주요 목표는 학습 시간, 수면 시간 등의 데이터를 활용하여 학습 습관과 성적 사이의 관계를 분석하는 것입니다.

## 2. Main Features

- 학습 데이터 입력 및 관리
- 학습 패턴 분석
- 머신러닝 기반 성적 예측
- 분석 결과 시각화

## 3. Development Environment

- Language: Java / Python
- Backend: Spring Boot
- Frontend: HTML5, CSS3, Vanilla JavaScript, Chart.js 4.4.4
- Database: 별도 데이터베이스 없음
  - 학습 기록은 브라우저 `localStorage`에 저장
  - 성적 예측 및 학습 습관 분석은 저장된 `localStorage` 데이터를 사용
- Version Control: Git / GitHub
- Machine Learning: Python 기반 분석 및 예측

## 4. Getting the Project

GitHub 저장소를 Clone합니다.

```bash
git clone https://github.com/hyunmin726/Work
```

프로젝트 디렉터리로 이동합니다.

```bash
cd Work
```

## 5. Running the Project

프로젝트의 실제 실행 환경과 설정에 따라
Spring Boot 및 분석 모듈을 실행합니다.

## 6. Documentation

- [[Development Guide](https://github.com/hyunmin726/Work/wiki/Development-Guide)](Development-Guide)
- [[Troubleshooting](https://github.com/hyunmin726/Work/wiki/Troubleshooting)](Troubleshooting)

## 7. Contribution

새로운 기능을 개발할 때는 Feature Branch 전략을 사용합니다.

작업 완료 후 Pull Request를 생성하고
팀원의 코드 리뷰를 거쳐 병합합니다.