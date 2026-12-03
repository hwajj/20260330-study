# 경력직 코딩테스트 4주 집중 학습 계획

- 기간: 4주 (28일), 하루 3시간, 총 84시간
- 주력 언어: JavaScript
- 전제: 실무 개발 경험이 있고 JS 기본 문법을 안다
- 목표: 프로그래머스 Lv.2 안정적 해결 + 빈출 유형(BFS, 구현, 이진 탐색, DP) Lv.3 입문
- 학습 방식: 문제 풀이 중심, 개념은 필요한 만큼만

---

# 0. 시작 전 확인

## 지원 기업별 전형 확인 (Day 01 전에)

경력 채용은 회사마다 전형이 크게 다르다. 일부는 코딩테스트 대신 AI 활용 과제를 본다.

| 확인 항목 | 기록 | 계획 조정 |
|---|---|---|
| 전형 형태 (온라인 코테 / 라이브 코딩 / 과제 / AI 활용 과제) | | 라이브·과제면 8장 비중 확대 |
| 문제 수와 제한 시간 | | 모의 코테를 같은 조건으로 |
| 사용 언어, 플랫폼 | | JS 입력 처리 방식 확인 |
| SQL 출제 여부 | | 출제되면 7장 진행 |
| 외부 검색·IDE 허용 여부 | | 연습 환경을 동일하게 |

## 진단 (Day 01에 포함)

아래를 40분씩 풀고 결과를 기록한다.

- [캐시](https://school.programmers.co.kr/learn/courses/30/lessons/17680)
- [게임 맵 최단거리](https://school.programmers.co.kr/learn/courses/30/lessons/1844)

- 둘 다 해결: 1주차 개념 학습을 줄이고 문제를 1개씩 추가한다.
- 하나만 해결: 계획대로 진행한다.
- 둘 다 실패: 4주는 Lv.2까지를 목표로 하고 Lv.3 표시 문제는 건너뛴다.

## 하루 학습 시간

| 학습 항목 | 시간 |
|---|---:|
| 개념 확인 (필요한 부분만) | 40분 |
| 시간 제한 문제 풀이 | 110분 |
| 오답 복습, 풀이 설명 연습 | 30분 |
| 합계 | 180분 |

## 교재 사용

- 교재 A: 이것이 취업을 위한 코딩 테스트다 with 파이썬 (나동빈, 한빛미디어) - 알고리즘 원리
- 교재 B: 자바스크립트로 하는 자료 구조와 알고리즘 (배세민, 에이콘출판사) - JS 구현 참고
- 통독하지 않는다. 문제를 먼저 풀고, 막히는 주제만 찾아 읽은 뒤 책을 덮고 다시 구현한다.
- DP, 다익스트라처럼 처음 배우거나 잊은 주제는 책을 먼저 읽는다.
- 표의 "참고할 장"에서 A3은 교재 A의 3장이다. "-"는 지정한 장이 없다는 뜻이다.

## 문제 풀이 규칙

- Lv.1은 15분, Lv.2는 40분, Lv.3은 60분을 상한으로 한다.
- 풀기 전에 입력 크기를 보고 허용 시간 복잡도를 먼저 적는다.
- 상한을 넘기면 힌트 → 재구현 → 해설 순으로 진행하고, 해설을 닫고 다시 짠다.
- 풀이 시간, 성공 여부, 실패 원인을 매번 기록한다.
- 시간이 남으면 목록의 다음 문제로, 모자라면 Lv.3부터 뒤로 미룬다.

---

# 1. 1주차 - 구현과 기본 패턴

| Day | 주제 | 핵심 내용 | 문제 | 참고할 장 (A / B) |
|---|---|---|---|---|
| 01 | 진단, 복잡도 | Big-O, 입력 크기별 허용 복잡도 | 진단 2문제 | A1 / B1 |
| 02 | 문자열, 파싱 | split, 정규식, 문자열 조립 | [문자열 압축](https://school.programmers.co.kr/learn/courses/30/lessons/60057), [파일명 정렬](https://school.programmers.co.kr/learn/courses/30/lessons/17686) | A4 / B4 |
| 03 | 해시, 정렬 | Map, Set, 비교 함수, 다중 조건 정렬 | [전화번호 목록](https://school.programmers.co.kr/learn/courses/30/lessons/42577), [가장 큰 수](https://school.programmers.co.kr/learn/courses/30/lessons/42746), [메뉴 리뉴얼](https://school.programmers.co.kr/learn/courses/30/lessons/72411) | A6 / B11 |
| 04 | 구현, 시뮬레이션 | 상태 관리, 시간·날짜 변환, 함수 분리 | [주차 요금 계산](https://school.programmers.co.kr/learn/courses/30/lessons/92341), [방금그곡](https://school.programmers.co.kr/learn/courses/30/lessons/17683) | A4 / - |
| 05 | 투 포인터, 슬라이딩 윈도우 | 구간 확장·축소, 빈도 관리 | [연속된 부분 수열의 합](https://school.programmers.co.kr/learn/courses/30/lessons/178870), [할인 행사](https://school.programmers.co.kr/learn/courses/30/lessons/131127), [보석 쇼핑](https://school.programmers.co.kr/learn/courses/30/lessons/67258) (Lv.3) | - |
| 06 | 그리디, 누적 합 | 정렬 후 선택, 반례 찾기, prefix sum | [구명보트](https://school.programmers.co.kr/learn/courses/30/lessons/42885), [귤 고르기](https://school.programmers.co.kr/learn/courses/30/lessons/138476), 누적 합 직접 구현 | A3 / - |
| 07 | 모의 1 (90분 2문제) + 복습 90분 | 구현 1, 해시·투 포인터 1 | 처음 보는 Lv.2 | - |

완료 기준: Lv.2 구현 문제를 40분 안에 해결한다.

---

# 2. 2주차 - 자료구조와 탐색

| Day | 주제 | 핵심 내용 | 문제 | 참고할 장 (A / B) |
|---|---|---|---|---|
| 08 | 스택, 큐 | head 인덱스 큐, 단조 스택 | [올바른 괄호](https://school.programmers.co.kr/learn/courses/30/lessons/12909), [주식가격](https://school.programmers.co.kr/learn/courses/30/lessons/42584), [다리를 지나는 트럭](https://school.programmers.co.kr/learn/courses/30/lessons/42583) | A5 / B12 |
| 09 | 힙 | JS에는 내장 힙이 없으므로 MinHeap 클래스를 암기 수준으로 | [더 맵게](https://school.programmers.co.kr/learn/courses/30/lessons/42626), [디스크 컨트롤러](https://school.programmers.co.kr/learn/courses/30/lessons/42627) (Lv.3) | A5 / B16 |
| 10 | 재귀, 완전탐색 | 순열, 조합, 부분집합 템플릿 | [소수 찾기](https://school.programmers.co.kr/learn/courses/30/lessons/42839), [피로도](https://school.programmers.co.kr/learn/courses/30/lessons/87946), [괄호 변환](https://school.programmers.co.kr/learn/courses/30/lessons/60058) | A5 / B8 |
| 11 | DFS | 인접 리스트, 방문 처리, 백트래킹 | [타겟 넘버](https://school.programmers.co.kr/learn/courses/30/lessons/43165), [네트워크](https://school.programmers.co.kr/learn/courses/30/lessons/43162), [무인도 여행](https://school.programmers.co.kr/learn/courses/30/lessons/154540) | A5 / B17 |
| 12 | 격자 BFS | 방향 배열, 거리 배열 | [게임 맵 최단거리](https://school.programmers.co.kr/learn/courses/30/lessons/1844), [미로 탈출](https://school.programmers.co.kr/learn/courses/30/lessons/159993), [리코쳇 로봇](https://school.programmers.co.kr/learn/courses/30/lessons/169199) | A5 / B17 |
| 13 | BFS 응용 | 상태 공간 탐색, 그래프 거리 | [단어 변환](https://school.programmers.co.kr/learn/courses/30/lessons/43163) (Lv.3), [가장 먼 노드](https://school.programmers.co.kr/learn/courses/30/lessons/49189) (Lv.3) | A5 / B17 |
| 14 | 모의 2 (120분 3문제) + 복습 60분 | 구현 1, 자료구조 1, 탐색 1 | 처음 보는 Lv.2 | - |

완료 기준: BFS, DFS, 조합, MinHeap을 빈 화면에서 20분 안에 각각 작성한다.

---

# 3. 3주차 - 핵심 알고리즘

| Day | 주제 | 핵심 내용 | 문제 | 참고할 장 (A / B) |
|---|---|---|---|---|
| 15 | 이진 탐색 | lower bound, upper bound | 두 함수 직접 구현, [시소 짝꿍](https://school.programmers.co.kr/learn/courses/30/lessons/152996) | A7 / B10 |
| 16 | 매개변수 탐색 | 결정 함수, 경계값, 큰 수(BigInt) 주의 | [입국심사](https://school.programmers.co.kr/learn/courses/30/lessons/43238) (Lv.3) | A7 / - |
| 17 | DP 기초 | 상태 정의, 점화식, 바텀업 | [정수 삼각형](https://school.programmers.co.kr/learn/courses/30/lessons/43105) (Lv.3), [가장 큰 정사각형 찾기](https://school.programmers.co.kr/learn/courses/30/lessons/12905) | A8 / B19 |
| 18 | DP 응용 | 경로 수, 배낭, 모듈러 연산 | [등굣길](https://school.programmers.co.kr/learn/courses/30/lessons/42898) (Lv.3), 교재 A의 효율적인 화폐 구성, 0/1 배낭 | A8 / B19 |
| 19 | 최단 경로 | 다익스트라 + 직접 만든 MinHeap | [배달](https://school.programmers.co.kr/learn/courses/30/lessons/12978) | A9 / B16·17 |
| 20 | 유니온 파인드 | 경로 압축, 최소 신장 트리 | [섬 연결하기](https://school.programmers.co.kr/learn/courses/30/lessons/42861) (Lv.3) | A10 / B17 |
| 21 | 모의 3 (120분 3문제) + 복습 60분 | 이진 탐색·DP·그래프 포함 | 처음 보는 Lv.2~3 | - |

위상 정렬, 트리 순회는 지원 기업 기출에 있을 때만 추가한다.

---

# 4. 4주차 - 실전

새 개념을 추가하지 않는다.

| Day | 내용 |
|---|---|
| 22 | 1~3주 실패 문제 재풀이 (해설 없이) |
| 23 | 템플릿 점검: 조합, BFS, DFS, MinHeap, 이진 탐색, 유니온 파인드 |
| 24 | 모의 4 (지원 기업 조건, 없으면 120분 3문제) + 복습 |
| 25 | 가장 약한 유형 2개 집중 보완 |
| 26 | 모의 5 + 복습 |
| 27 | 실패 문제 재풀이, 풀이 설명 연습 (8장) |
| 28 | 최종 모의 6 + 부족한 점 기록 |

모의 규칙: 처음 보는 문제, 시험에서 허용되지 않는 검색·AI·힌트 금지.

---

# 5. JavaScript 실수 방지 목록

- 숫자 정렬은 `(a, b) => a - b`
- 큐에서 `shift()` 반복 대신 head 인덱스
- 2차원 배열은 `Array.from({ length: n }, () => Array(m).fill(0))`
- 안전 정수 범위를 넘으면 BigInt
- 깊은 재귀는 호출 스택 초과 가능, 반복문으로 전환
- 객체 키는 문자열로 바뀌므로 필요하면 Map
- 표준 입력을 받는 시험 대비: `require("fs").readFileSync(0, "utf8")`로 파싱 연습

---

# 6. 오답 노트

- 문제 링크, 유형, 난이도, 걸린 시간
- 처음 접근
- 실패 원인: 문제 해석 / 알고리즘 선택 / 구현 / 시간 초과 / 예외 누락
- 올바른 접근과 선택 근거
- 재풀이: 1일 후, 3일 후, 7일 후 (기존 코드를 보지 않는다)

---

# 7. SQL (출제되는 경우만)

Day 04, 11, 18, 25의 복습 30분을 SQL로 바꾼다. [SQL 고득점 Kit](https://school.programmers.co.kr/learn/challenges?tab=sql_practice_kit)

| Day | 내용 |
|---|---|
| 04 | SELECT, WHERE, ORDER BY, NULL |
| 11 | GROUP BY, HAVING |
| 18 | JOIN |
| 25 | 서브쿼리, 윈도우 함수 |

SQL 비중이 큰 전형이면 시간을 더 배정한다.

---

# 8. 경력직 대비: 설명과 코드 품질

매일 복습 시간에 한 문제를 골라 5분 안에 말로 설명한다.

1. 요구사항과 가정, 입력 크기
2. 단순한 풀이와 그 한계
3. 개선한 풀이, 자료구조 선택 이유
4. 시간·공간 복잡도
5. 예외 케이스와 테스트
6. 실무라면 바꿀 점 (메모리 제한, 데이터 증가, 가독성)

코드 점검: 의미 있는 이름, 함수 분리, 중복 제거, 경계값 처리.

라이브 코딩이 있으면 주 1회 녹화하며 말하면서 푼다.
과제·AI 활용 과제 전형이면 이 계획만으로는 부족하다. 설계, 테스트, AI 결과 검증 연습을 별도로 편성한다.

---

# 9. 최종 평가 기준 (자체 기준)

| 평가 항목 | 목표 |
|---|---|
| Lv.2 | 처음 보는 문제를 40분 안에 해결, 최근 10문제 중 7문제 이상 |
| Lv.3 | 빈출 유형에서 접근법을 세우고 일부 해결 |
| 모의 코테 | 120분 3문제 중 2문제 이상 완전 해결 |
| 템플릿 | 6종을 참고 없이 작성 |
| 설명 | 풀이, 복잡도, 예외를 5분 안에 설명 |

이 기준은 특정 기업의 합격선을 보장하지 않는다.

---

# 10. 참고 링크

- [프로그래머스 고득점 Kit](https://school.programmers.co.kr/learn/challenges?tab=algorithm_practice_kit)
- [JavaScript MDN](https://developer.mozilla.org/ko/docs/Web/JavaScript)
