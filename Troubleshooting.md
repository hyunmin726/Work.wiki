# Troubleshooting

## 1. Git Issues

### 1-1. Push Rejected

**Problem**

```text
! [rejected] main -> main (fetch first)
```

**Cause**

원격 저장소에 로컬에 없는 새로운 Commit이 존재할 수 있습니다.

**Solution**

```bash
git pull --rebase origin main
git push origin main
```

작업 브랜치에서는 해당 브랜치 이름을 사용합니다.

### 1-2. Merge Conflict

**Problem**

```text
CONFLICT (content): Merge conflict
```

**Cause**

동일한 파일의 같은 부분을 여러 작업자가 수정한 경우 발생할 수 있습니다.

**Solution**

1. 충돌 파일 확인
2. 충돌 부분 수정
3. 해결된 파일 Stage
4. Commit 또는 Rebase 진행

## 2. Spring Boot Issues

### 2-1. Port Already in Use

**Problem**

```text
Web server failed to start.
Port 8080 was already in use.
```

**Solution**

Windows에서 포트 사용 프로세스를 확인합니다.

```bash
netstat -ano | findstr :8080
```

필요한 경우 해당 프로세스를 종료하거나
application.properties에서 포트를 변경합니다.

```properties
server.port=8081
```

### 2-2. Database Connection Error

**Cause**

- DB 서버가 실행되지 않음
- 연결 주소 오류
- 계정 또는 비밀번호 오류

**Solution**

application.properties의 데이터베이스 설정을 확인합니다.

## 3. Machine Learning Issues

### 3-1. Missing Values

**Problem**

학습 데이터에 결측값이 존재하여 모델 학습이 실패할 수 있습니다.

**Solution**

```python
print(df.isnull().sum())
```

데이터 특성에 따라 결측값을 제거하거나 적절한 방식으로 처리합니다.

### 3-2. Data Leakage

**Problem**

테스트 데이터 정보가 학습 과정에 포함되어
모델 평가 결과가 왜곡될 수 있습니다.

**Solution**

데이터 분리 후 학습 데이터만을 기준으로
전처리와 모델 학습을 진행합니다.

## 4. Related Documents

- [[Getting Started](https://github.com/hyunmin726/Work/wiki/Getting-Started)](Getting-Started)
- [[Development Guide](https://github.com/hyunmin726/Work/wiki/Development-Guide)](Development-Guide)