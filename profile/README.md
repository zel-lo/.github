# zello

**회의에서 정한 작업부터 코드 검토와 변경 소식까지 연결하는 팀 협업 도구**

## Overview

zello는 여러 GitHub 저장소에 흩어진 **작업과 Pull Request(PR)를 한 프로젝트에서 관리하는 협업 서비스**입니다. 회의에서 정한 작업을 팀 보드에 등록하고 담당자를 지정하면, 담당자는 해당 작업에서 GitHub 이슈와 개발 브랜치를 만들 수 있습니다.

팀원은 작업에 연결된 PR을 보며 어떤 코드가 바뀌었고 누구의 검토가 필요한지 확인합니다. 검토를 마친 뒤에는 여러 저장소에 반영된 변경 사항을 하나의 패치노트로 묶어 팀에 공유합니다.

## Background

로그인 오류 하나를 고치기 위해 웹 화면과 서버를 함께 수정하는 경우가 있습니다. 회의에서는 한 가지 작업으로 논의했지만, 개발을 시작하면 각 저장소에 별도의 이슈와 PR이 생깁니다. 웹 화면 수정이 끝나도 서버 쪽 검토가 남아 있다면 팀에 로그인 오류를 해결했다고 알리기에는 이릅니다.

| 구분 | 작업 담당자가 겪는 어려움 | 진행 상황을 확인하는 팀원이 겪는 어려움 |
| --- | --- | --- |
| 작업 배정 | 회의에서 맡은 일을 다시 찾아 관련 저장소에 이슈를 등록해야 합니다. | 회의에서 정한 일 중 담당자가 빠진 항목을 찾으려면 회의록과 이슈를 대조해야 합니다. |
| 코드 검토 | 여러 저장소를 오가며 내가 검토할 PR과 수정 요청을 받은 PR을 구분해야 합니다. | 한 작업에 PR이 여러 개 연결되면 어떤 검토가 남았는지 파악하기 어렵습니다. |
| 변경 공유 | 여러 PR에 나뉜 변경 내용을 모아 팀에 공유할 글을 다시 작성해야 합니다. | PR 제목만으로는 이번 주에 어떤 기능이 달라졌는지 알기 어렵습니다. |

## Key Features

### 01. 팀 작업 보드

회의에서 정한 작업을 등록하고 저장소와 담당자를 지정합니다. 여러 저장소의 작업을 한 보드에서 관리하고, 담당자가 없거나 아직 PR이 연결되지 않은 작업만 골라 볼 수 있습니다.

<details>
<summary>화면 보기</summary>

![여러 저장소의 작업을 할 일, 진행 중, 검토 중, 완료로 나눈 팀 작업 보드](https://raw.githubusercontent.com/zel-lo/.github/main/profile/assets/01-issues.png)

</details>

### 02. 내 작업과 검토 요청

내가 맡은 작업, 동료가 검토를 요청한 PR, 내가 올린 PR을 탭별로 확인합니다. 맡은 작업 옆에 진행 상태와 연결된 PR이 표시돼 작업 목록에서 바로 코드 검토로 이어갈 수 있습니다.

<details>
<summary>화면 보기</summary>

![맡은 작업의 진행 상태와 연결된 PR을 보여 주는 내 작업 화면](https://raw.githubusercontent.com/zel-lo/.github/main/profile/assets/02-my-work.png)

</details>

### 03. 작업과 연결된 코드 검토

개발자는 GitHub 이슈에 연결된 작업에서 브랜치를 만들고, 코드를 수정한 뒤 PR을 열어 관련 작업을 연결합니다. 검토자는 변경 내용을 살펴보고 수정을 요청하거나 승인할 수 있습니다. 검토와 병합 결과는 팀 보드의 작업 상태에 반영됩니다.

<details>
<summary>화면 보기</summary>

![저장소별 PR의 검토 상태와 담당자를 함께 보여 주는 코드 검토 화면](https://raw.githubusercontent.com/zel-lo/.github/main/profile/assets/03-pull-requests.png)

</details>

### 04. 주간 전체 현황

이번 주 작업의 완료율과 이전 주에서 넘어온 미완료 작업 수를 확인합니다. 담당자가 없는 작업, 검토가 지연된 PR, 수정 요청을 받은 PR을 모아 보여 줘 팀 회의에서 먼저 다룰 일을 정할 수 있습니다.

<details>
<summary>화면 보기</summary>

![이번 주 완료율과 먼저 확인할 일, 팀원별 업무 분담을 보여 주는 전체 현황 화면](https://raw.githubusercontent.com/zel-lo/.github/main/profile/assets/04-overview.png)

</details>

### 05. 변경 소식과 패치노트

완료한 작업과 병합된 PR에서 팀에 알릴 변경 사항을 골라 패치노트 초안을 만듭니다. 각 항목의 제목을 팀원이 이해하기 쉽게 다듬어 공개하고, 변경 과정을 확인하고 싶을 때는 개발 기록을 살펴볼 수 있습니다.

<details>
<summary>화면 보기</summary>

![새 기능과 개선 사항, 오류 수정으로 나뉜 팀 업데이트 화면](https://raw.githubusercontent.com/zel-lo/.github/main/profile/assets/05-changes.png)

</details>

## System Architecture

zello는 **여러 저장소의 작업을 한곳에 보여 주는 React 클라이언트**와 **프로젝트 권한과 GitHub 연동을 관리하는 Spring Boot 서버**로 구성됩니다. NGINX는 웹 화면을 제공하고 API와 로그인 요청을 서버로 전달합니다. 서버는 GitHub API로 이슈와 PR을 조회하고, 프로젝트 데이터와 로그인 세션을 MySQL에 저장합니다.

[![React 클라이언트에서 NGINX와 Spring Boot를 거쳐 GitHub와 MySQL로 이어지는 요청 경로](https://raw.githubusercontent.com/zel-lo/.github/main/profile/assets/architecture.png)](https://raw.githubusercontent.com/zel-lo/.github/main/profile/assets/architecture.png)

[아키텍처 원본 크게 보기](https://raw.githubusercontent.com/zel-lo/.github/main/profile/assets/architecture.png)

## Engineering

### 팀 작업과 GitHub 기록의 연결

회의에서 작업을 정하는 시점과 개발자가 실제로 코드를 수정하는 시점은 다릅니다. 팀은 GitHub 이슈를 만들기 전에도 작업을 배정할 수 있고, 개발자는 작업을 시작할 때 이슈와 브랜치를 연결합니다.

| 처리 대상 | 데이터 흐름 |
| --- | --- |
| 작업 등록 | 서버가 프로젝트 멤버와 저장소를 확인하고 작업 내용과 담당자를 MySQL에 저장합니다. |
| 개발 시작 | GitHub에 이슈를 등록하고 발급받은 번호와 주소를 작업에 기록합니다. 브랜치를 만들 때 같은 이름의 브랜치가 있으면 기존 브랜치를 사용합니다. |
| 코드 검토 | 같은 저장소의 이슈와 PR을 연결합니다. 서버는 PR 상태가 바뀌면 연결된 이슈별로 작업 상태를 다시 계산합니다. |

### 여러 PR을 반영한 작업 상태 계산

한 작업에 PR이 두 개 연결돼 있다면 하나를 병합해도 다른 하나의 검토가 남아 있을 수 있습니다. 서버는 아직 열려 있는 PR 중 초안이거나 수정 요청을 받은 PR이 하나라도 있으면 작업을 **진행 중**으로 표시합니다. 열린 PR이 모두 검토 단계라면 **검토 중**으로 표시하고, 열린 PR이 없고 병합된 PR이 있으면 **완료**로 처리합니다.

### 패치노트 공동 편집과 충돌 처리

패치노트 초안을 저장할 때 클라이언트가 읽어 둔 버전과 서버에 저장된 버전을 비교합니다. 다른 팀원이 먼저 수정했다면 저장을 중단하고 최신 내용을 확인하도록 안내합니다. 공개한 뒤에는 패치노트에 연결된 변경 항목과 항목 제목을 고정합니다.

## Tech Stack

- **Frontend** — React, TypeScript, Vite, Tailwind CSS, React Router, dnd kit
- **Backend** — Java 25, Spring Boot, Spring Data JPA, Spring Security, Spring Session JDBC
- **Database** — MySQL, Flyway
- **Infrastructure** — Docker, NGINX
- **Integration** — GitHub OAuth, GitHub REST API
- **Testing** — Vitest, React Testing Library, JUnit, H2
- **CI/CD** — GitHub Actions, GitHub Container Registry

## Repositories

| 저장소 | 담당 기능 |
| --- | --- |
| [client](https://github.com/zel-lo/client) | 팀 작업 보드, 내 작업, 코드 검토, 주간 전체 현황과 패치노트 화면 |
| [server](https://github.com/zel-lo/server) | GitHub 로그인과 저장소 연동, 프로젝트 권한 관리, 이슈·PR 동기화와 작업 상태 계산 |
