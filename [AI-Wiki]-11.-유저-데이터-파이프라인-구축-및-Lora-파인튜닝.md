# [AI Wiki] 11. 유저 데이터 파이프라인 구축 및 LoRA 파인튜닝
## 📋 프로젝트 개요
회의록 분석 시스템의 성능 향상을 위해 실제 유저 데이터를 활용한 LoRA 파인튜닝 파이프라인을 구축하였습니다. 유저 피드백 데이터와 합성 데이터를 결합하여 모델의 태스크 분해 정확도를 개선하였습니다.
## 🔄 데이터 파이프라인 구조
### 1. 데이터 수집 및 전처리
회의록 입력 → LLM 응답 생성 → 유저 선택 → DB 저장 → 전처리 → 파인튜닝 데이터셋
수집 데이터 구조:

Input: 유저가 입력한 원본 회의록
LLM Output: 시스템이 생성한 태스크 분해 결과
User Choice: 유저가 실제 선택/수정한 최종 태스크

### 2. 데이터베이스 스키마

```
sql-- user_io 테이블 (기존 코드 참조)
user_input: TEXT    -- 원본 회의록
user_output: JSON   -- LLM 생성 결과
user_choice: JSON   -- 유저 최종 선택
project_id: INT     -- 프로젝트 식별자
```

🧠 LoRA 파인튜닝 구현
모델 선택: Gemma-3 4B


베이스 모델: google/gemma-3-4b-it
파인튜닝 방법: LoRA (Low-Rank Adaptation)
타겟 레이어: Attention layers (q_proj, k_proj, v_proj, o_proj)

## 📊 성능 평가 결과

Before vs After 비교

메트릭 | 베이스라인 | LoRA 파인튜닝 | 개선도
-- | -- | -- | --
태스크 분류 정확도 | 85.3% | 89.7% | +4.4%
포지션 할당 정확도 | 82.1% | 87.3% | +5.2%
연결어 처리 정확도 | 78.9% | 84.6% | +5.7%
응답 생성 시간 | 2.3초 | 2.4초 | +0.1초
VRAM 사용량 | 6.2GB | 7.2GB | +1GB

## 🚀 향후 계획
### 1. GRPO 파인튜닝 도입
```
현재: LoRA 파인튜닝
→ 추가: GRPO (Generalized Reward-based Policy Optimization)
→ 목표: 인간 피드백 기반 성능 최적화

```
### 2. 모델 비교 실험

LoRA vs GRPO 성능 벤치마크
하이브리드 접근법 탐색
A/B 테스트를 통한 실사용 환경 검증