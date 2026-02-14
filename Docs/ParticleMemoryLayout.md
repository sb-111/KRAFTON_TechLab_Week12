# 파티클 메모리 레이아웃

## 1. 전체 메모리 구조 (단일 메모리 블록)

```
_aligned_malloc(MemBlockSize, 16) 으로 한 번에 할당

┌─────────────────────────────────────────────────────────────────────────────────────┐
│                            MemBlockSize (전체 메모리 블록)                           │
├─────────────────────────────────────────────────────────┬───────────────────────────┤
│              ParticleData (앞부분)                       │  ParticleIndices (뒷부분) │
│              ParticleDataNumBytes                        │  IndicesBytes             │
├─────────────────────────────────────────────────────────┼───────────────────────────┤
│                                                         │                           │
│  ┌────────┐ ┌────────┐ ┌────────┐ ┌────────┐           │  ┌───┬───┬───┬───┬───┐   │
│  │ P[0]   │ │ P[1]   │ │ P[2]   │ │ P[3]   │  ...      │  │ 0 │ 1 │ 2 │ 3 │...│   │
│  │96 bytes│ │96 bytes│ │96 bytes│ │96 bytes│           │  └───┴───┴───┴───┴───┘   │
│  └────────┘ └────────┘ └────────┘ └────────┘           │   uint16 배열 (2B each)   │
│                                                         │                           │
│  ←Stride→   ←Stride→   ←Stride→   ←Stride→             │                           │
│                                                         │                           │
└─────────────────────────────────────────────────────────┴───────────────────────────┘
│                                                         │
│← ─ ─ ─ ─ ─ ParticleDataNumBytes ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ →│
│                                                                                     │
│← ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ MemBlockSize ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ →│

• ParticleData = 메모리 블록 시작 주소
• ParticleIndices = ParticleData + ParticleDataNumBytes (별도 할당 X, 같은 블록)
• Free 시 ParticleData만 해제 (ParticleIndices는 같은 블록이라 자동 해제)
```

## 2. 단일 파티클 내부 구조

```
┌───────────────────────────────────────────────────────────────────────┐
│                      하나의 Particle (96 bytes)                        │
├───────────────────────────────────┬─────────────────┬─────────────────┤
│           FBaseParticle           │     Payload     │     Padding     │
│            (80 bytes)             │   (12 bytes)    │    (4 bytes)    │
├───────────────────────────────────┼─────────────────┼─────────────────┤
│                                   │                 │                 │
│  Location      (12 bytes) FVector │  MeshRotation   │   0x00 패딩     │
│  OldLocation   (12 bytes) FVector │  (FVector)      │   (16B 정렬)    │
│  Velocity      (12 bytes) FVector │                 │                 │
│  RelativeTime  (4 bytes)  float   │                 │                 │
│  Lifetime      (4 bytes)  float   │                 │                 │
│  BaseVelocity  (12 bytes) FVector │                 │                 │
│  Rotation      (4 bytes)  float   │                 │                 │
│  RotationRate  (4 bytes)  float   │                 │                 │
│  Size          (12 bytes) FVector │                 │                 │
│  Color         (16 bytes) FLinear │                 │                 │
│  Flags         (4 bytes)  int32   │                 │                 │
│                                   │                 │                 │
└───────────────────────────────────┴─────────────────┴─────────────────┘
│                                   │
│← ─ ─ ─ PayloadOffset (80B) ─ ─ ─ →│
│                                                                       │
│← ─ ─ ─ ─ ─ ─ ─ ─ ─ ─ ParticleStride (96B, 16B 정렬) ─ ─ ─ ─ ─ ─ ─ ─ →│
```

## 3. 핵심 개념

### ParticleStride
```
ParticleStride = sizeof(FBaseParticle) + Payload + Padding
               = 80 + 12 + 4 = 96 bytes (16의 배수)
```

### PayloadOffset
```
PayloadOffset = sizeof(FBaseParticle) = 80 bytes

모듈 데이터 접근:
  uint8* PayloadPtr = ParticlePtr + PayloadOffset;
  FMeshRotationPayload* Data = (FMeshRotationPayload*)PayloadPtr;
```

### 16바이트 정렬
```cpp
// SIMD 최적화를 위한 정렬
const int32 Alignment = 16;
ParticleStride = (ParticleStride + (Alignment - 1)) & ~(Alignment - 1);

// 예: 60 bytes → 64 bytes
// 60 + 15 = 75 = 0100 1011
// ~15      = 1111 0000
// 75 & ~15 = 0100 0000 = 64
```

## 4. Swap-and-Pop 파티클 관리

```
ParticleIndices 배열 (활성 파티클 추적)

[초기 상태]                    ActiveParticles = 5
┌─────┬─────┬─────┬─────┬─────┐
│  0  │  1  │  2  │  3  │  4  │    ← 인덱스 0~4 모두 활성
└─────┴─────┴─────┴─────┴─────┘


[KillParticle(2) 호출]         2번 파티클 제거 요청
┌─────┬─────┬─────┬─────┬─────┐
│  0  │  1  │  X  │  3  │  4  │    ← 2번 위치가 비게 됨
└─────┴─────┴─────┴─────┴─────┘


[Swap 실행]                    마지막(4번)과 교환
┌─────┬─────┬─────┬─────┬─────┐
│  0  │  1  │  4  │  3  │  2  │    ← 4번이 2번 자리로 이동
└─────┴─────┴─────┴─────┴─────┘


[Pop 완료]                     ActiveParticles = 4
┌─────┬─────┬─────┬─────┐─ ─ ─
│  0  │  1  │  4  │  3  │ (2) │    ← 범위 밖으로 제외
└─────┴─────┴─────┴─────┘─ ─ ─
      ↑ 활성 영역 ↑       ↑ 비활성


장점:
  • O(1) 삭제 - 배열 재정렬 불필요
  • 메모리 연속성 - 중간에 빈 공간 없음
  • 풀 재사용 - 죽은 슬롯 즉시 재활용 가능
```

## 5. 메모리 접근 매크로

```cpp
// DECLARE_PARTICLE_PTR - 현재 파티클 포인터 계산
#define DECLARE_PARTICLE_PTR \
    uint16 CurrentIndex = ParticleIndices[ActiveParticles]; \
    uint8* ParticlePtr = ParticleData + (CurrentIndex * ParticleStride); \
    FBaseParticle& Particle = *((FBaseParticle*)ParticlePtr);

// BEGIN_UPDATE_LOOP - 역순 순회 (Kill 안전)
#define BEGIN_UPDATE_LOOP \
    for (int32 i = ActiveParticles - 1; i >= 0; i--) { \
        uint16 CurrentIndex = ParticleIndices[i]; \
        uint8* ParticlePtr = ParticleData + (CurrentIndex * ParticleStride); \
        FBaseParticle& Particle = *((FBaseParticle*)ParticlePtr);

#define END_UPDATE_LOOP }
```

## 6. 시각적 요약

```
┌─────────────────────────────────────────────────────────────────────────┐
│                         파티클 메모리 시스템                             │
├─────────────────────────────────────────────────────────────────────────┤
│                                                                         │
│   ParticleData          ParticleIndices                                 │
│   (실제 데이터)          (활성 추적)                                     │
│                                                                         │
│   ┌────┬────┬────┐      ┌───┬───┬───┐                                  │
│   │ P0 │ P1 │ P2 │      │ 0 │ 2 │ 1 │  ← 활성 순서                     │
│   └────┴────┴────┘      └───┴───┴───┘                                  │
│     ↑         ↑           │       │                                     │
│     │         └───────────┼───────┘                                     │
│     └─────────────────────┘                                             │
│                                                                         │
│   • 데이터는 고정 위치                                                   │
│   • 인덱스 배열로 활성/비활성 관리                                        │
│   • Kill 시 인덱스만 Swap (데이터 이동 X)                                │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```
