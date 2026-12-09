# Samsung AI System Challenge (CSC 2027)

삼성전자 SAIT에서 개최하는 **Samsung AI System Challenge** 참가용 LLM 추론 시스템 최적화 저장소입니다.

## Overview

- **대회명:** Samsung AI System Challenge (2027 컴퓨터시스템 소사이어티 동계학술대회)
- **목표:** 제한된 GPU 메모리 용량에서 Long Context를 안정적으로 지원하고, 정확도 및 응답 지연시간(Latency) 요구사항을 충족하면서 시스템 처리량(Throughput) 극대화
- **팀 / 작성자:** `[TBD]`
- **GHCR Image:** `ghcr.io/<owner>/<image-name>`

## Schedule

- **1차 온라인 경진:** 2026.12.01 ~ 2027.01.02
- **2차 현장 경진 (발표 및 심사):** 2027.01.17 (모나용평리조트 그린피아콘도)

## Key Optimization Areas

대회 방향에 맞춰 아래 영역을 중심으로 시스템 전반을 최적화할 예정입니다.

- **KV Cache Management:** Long Context 환경에서의 메모리 사용량 절감 및 캐시 관리 최적화
- **Memory Hierarchy Utilization:** 제한된 GPU 메모리 한계를 극복하기 위한 계층적 메모리 활용
- **Inference Computation & Scheduling:** 추론 연산 효율화 및 동시 요청 스케줄링 최적화

## Environment & Specifications

> 공식 규칙 및 평가 환경 확인 후 업데이트 예정

- **Target Model:** `[TBD]`
- **Hardware / GPU:** `[TBD]`
- **Base Framework:** `[TBD]` (예: vLLM / SGLang / Custom Engine)

## Project Structure

```text
.
├── README.md
├── Dockerfile          # [TBD] GHCR 빌드용 컨테이너 설정
└── src/                # [TBD] 추론 서버 및 최적화 구현 코드