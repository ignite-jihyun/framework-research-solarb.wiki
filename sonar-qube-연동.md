# SonarQube 서버 설정

### sonar cloud 로 진행 <sup>[1]</sup>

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

# GitHub Actions

### Analyze method -> gitHub action > Analysis Method <sup>[2]</sup>

- https://sonarcloud.io/project/overview

sonarcloud 에서 Administration / Analysis 이동.

- With GitHub Actions 선택 하는 경우 SONAR_TOKEN, GRADLE 설정 파일, .github/workflows/build.yml 노출
- SONAR_TOKEN github secret 등록 <sup>[3]</sup>
  - settings > Security> action > Repository secrets
    - .github/workflows/build.yml 수정 필요 없음
  - ~~settings > Security> action > Environment secrets~~
  - ~~.github/workflows/build.yml environment 적용 필요~~

https://github.com/ignite-jihyun/framework-research-solarb/pull/2

4. Pull Request 분석 설정:

# GitLab과 SonarQube 연동

1. SonarQube 서버 설정:
2. GitLab CI/CD 설정:
3. Merge Request 분석 설정:
4. 품질 게이트 설정:

# 머지 차단 설정

SonarQube의 품질 게이트 설정을 통해 관리

# reference
[sonar cloud getting start github](https://docs.sonarsource.com/sonarcloud/getting-started/github/)
[sonar cloud github action](https://docs.sonarsource.com/sonarcloud/advanced-setup/ci-based-analysis/github-actions-for-sonarcloud/)

<p><a href="https://docs.sonarsource.com/sonarcloud/improving/clean-as-you-code/">Clean as You Code</a></p>
<p><a href="https://docs.sonarqube.org/latest/analysis/github-integration/">GitHub integration</a></p>
<p><a href="https://docs.sonarsource.com/sonarqube/latest/devops-platform-integration/gitlab-integration/">GitLab integration</a></p>
<p><a href="https://docs.sonarsource.com/sonarcloud/improving/quality-gates/">SonarCloud Quality gates</a></p>

<!--Reference links in article-->
[1]: https://docs.sonarsource.com/sonarcloud/getting-started/github/
[2]: https://docs.sonarsource.com/sonarcloud/advanced-setup/ci-based-analysis/github-actions-for-sonarcloud/

[3]: https://docs.github.com/en/actions/security-guides/using-secrets-in-github-actions