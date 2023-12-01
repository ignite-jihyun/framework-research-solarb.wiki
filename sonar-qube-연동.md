부분에 [1]과 같이 
[1] 이런식에 참조

# SonarQube 서버 설정

### sonar cloud 로 진행 [1]

### sonar cloud 계정생성
- https://www.sonarsource.com/products/sonarcloud/signup/
  - 개인 계정 organization 생성 (ignite-solarb )

### Choose a plan
- organization 내 모든 repository 가 public  경우 free plan 지정 가능
  - (private project Price per 100k lines of code€10 / MONTH)

### Set analysis
- Import repositories
- Choose your new code definition
  - Previous version
  - Number of days
  - 관리자 권한으로 항시 수정 가능

### Analysis methods
- Automatic analysis
  - GitHub repositories 에서만 가능
- CI-based analysis


# GitHub Actions <sup><a href="#ref2">2</a></sup>

### Analyze method -> gitHub action > Analysis Method

github secret

build file

- settings > action > Environment secrets
  - SONAR_TOKEN
    - sonar cloud > organization > security > Generate token
  - SONAR_ORGANIZATION
    - sonar cloud > organization > setting > organization key

- Analysis Parameters 적용

```
The 'sonarqube' task depends on compile tasks. This behavior is now deprecated and will be removed in version 5.x. To avoid implicit compilation, set property 'sonar.gradle.skipCompile' to 'true' and make sure your project is compiled, before analysis has started.
The 'sonar' task depends on compile tasks. This behavior is now deprecated and will be removed in version 5.x. To avoid implicit compilation, set property 'sonar.gradle.skipCompile' to 'true' and make sure your project is compiled, before analysis has started.
```
=> `property("sonar.gradle.skipCompile", true)` 적용

3. SonarQube 서버 설정:
-  https://www.sonarsource.com/products/sonarcloud/signup/
2. SonarQube 프로젝트 생성:
3. GitHub Actions 설정:
4. Pull Request 분석 설정:

# GitLab과 SonarQube 연동

1. SonarQube 서버 설정:
2. GitLab CI/CD 설정:
3. Merge Request 분석 설정:
4. 품질 게이트 설정:

# 머지 차단 설정

SonarQube의 품질 게이트 설정을 통해 관리

# reference
[1]: https://docs.sonarsource.com/sonarcloud/getting-started/github/">SonarCloud GitHub integration
[2]: https://docs.sonarsource.com/sonarcloud/advanced-setup/ci-based-analysis/github-actions-for-sonarcloud/

<p>1. <a href="https://docs.sonarsource.com/sonarcloud/getting-started/github/">SonarCloud GitHub integration</a></p>
<p>2. <a href="https://docs.sonarsource.com/sonarcloud/advanced-setup/ci-based-analysis/github-actions-for-sonarcloud/">Analyze your repository with GitHub Actions</a></p>

<p><a href="https://docs.sonarsource.com/sonarcloud/improving/clean-as-you-code/">Clean as You Code</a></p>
<p><a href="https://docs.sonarqube.org/latest/analysis/github-integration/">GitHub integration</a></p>
<p><a href="https://docs.sonarsource.com/sonarqube/latest/devops-platform-integration/gitlab-integration/">GitLab integration</a></p>
<p><a href="https://docs.sonarsource.com/sonarcloud/improving/quality-gates/">SonarCloud Quality gates</a></p>