# Focus On/Off

> 뇌파 집중도로 조작하고 결과를 그래프로 돌려주는 뉴로피드백 게임

![Focus On/Off 게임과 결과 화면](../assets/portfolio/focus-on-off.png)

| 기간         | 인원 | 역할                      | 성과                                                     |
| ------------ | ---- | ------------------------- | -------------------------------------------------------- |
| 2024.09 ~ 12 | 4명  | 팀장 · Web · Unity 연동 | - 사용자 테스트 50명 장애 없이 완료<br />- 최종 성적 A+ |

**기술** · Unity · NeuroSky MindWave EEG · Node.js · Express · React · Chart.js · Vercel

## 한눈에 보기

| 무엇을                     | 결과                                     |
| -------------------------- | ---------------------------------------- |
| 사용자 테스트              | 50명, 장애 없이 완료                     |
| 게임 한 판의 집중도 데이터 | 117개 시점을 결과 그래프로 표시          |
| 결과 이미지 전송 실패      | 수신 제한 10MB 조정 + 타입 검증으로 해결 |

## 개요

MindWave 헤드셋으로 측정한 Attention · Meditation 값으로 경로를 고르는 게임입니다. 게임이 끝나면 시간대별 집중도 그래프와 결과 이미지를 웹에서 보여 줘, 플레이어가 자신의 집중 변화를 확인할 수 있게 했습니다.

## 주요 화면

<table>
  <tr>
    <td width="55%"><img src="../assets/focus-on-off/game.png" alt="결과 화면: 뉴로피드백 설명과 집중도 추이 그래프" /></td>
    <td width="45%"><img src="../assets/focus-on-off/result-image.jpg" alt="게임 결과 이미지" /></td>
  </tr>
  <tr>
    <td align="center"><sub>웹 결과 화면 · 집중도 추이</sub></td>
    <td align="center"><sub>게임 결과 이미지</sub></td>
  </tr>
</table>

## 시스템 구조

![Focus On/Off 구조](../assets/focus-on-off/architecture.png)

**직접 맡은 부분** · Unity ↔ Express API JSON 규격 · Express 서버 · React 결과 페이지

## 담당 역할

### Web · 연동

- Unity WebRequest와 Express REST API 사이 JSON 규격 설계 (집중도 배열 + Base64 결과 이미지)
- React 결과 페이지에서 Chart.js로 시간대별 집중도 그래프와 결과 이미지 표시

### 팀장

- 팀 일정 · 역할 조율, 발표와 시연

## 문제 해결

### 1. 결과 이미지 전송 실패

- **문제** Unity에서 Base64 결과 이미지를 보내면 요청이 실패했습니다.
- **원인** Express 기본 JSON Body 크기 제한을 넘었습니다.
- **해결** 전시형 1인 플레이라 동시 전송이 적다는 점을 확인하고 수신 제한을 10MB로 조정한 뒤, 배열·이미지 타입 검증을 추가했습니다.
- **결과** Unity부터 결과 페이지까지 연결해 사용자 테스트 50명을 장애 없이 진행했습니다.

## 배운 점

- 전시 환경의 실제 동시성과 데이터 크기를 먼저 확인하고 전송 구조를 골랐습니다.
- 게임과 웹 사이 규격은 사용자 결과 화면까지 이어서 검증해야 합니다.
