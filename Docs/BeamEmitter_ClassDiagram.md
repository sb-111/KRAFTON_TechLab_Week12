# Beam Emitter 클래스 다이어그램

```mermaid
classDiagram
    class FParticleEmitterInstance {
        <<abstract>>
        +UParticleEmitter* Template
        +UParticleSystemComponent* Component
        +Init()
        +Tick()
        +GetDynamicData()
    }

    class FParticleBeamEmitterInstance {
        +UParticleModuleTypeDataBeam* BeamTypeData
        +UParticleModuleBeamSource* BeamSourceModule
        +UParticleModuleBeamTarget* BeamTargetModule
        +UParticleModuleBeamNoise* BeamNoiseModule
        +TArray~FBeamPoint~ BeamPoints
        +float NoiseTime
        +CalculateBeamPoints()
        +ApplyNoiseToBeamPoints()
        +GetSourcePosition()
        +GetTargetPosition()
    }

    class UParticleModuleTypeDataBeam {
        +FFloatDistribution BeamWidth
        +int32 Segments
        +bool bTaperBeam
        +float TaperFactor
        +int32 Sheets
        +float UVTiling
    }

    class UParticleModuleBeamSource {
        +FVector SourceOffset
    }

    class UParticleModuleBeamTarget {
        +FVector TargetOffset
    }

    class UParticleModuleBeamNoise {
        +bool bEnabled
        +float Strength
        +float Frequency
        +float Speed
        +bool bLockEndpoints
    }

    FParticleEmitterInstance <|-- FParticleBeamEmitterInstance
    FParticleBeamEmitterInstance --> UParticleModuleTypeDataBeam : uses
    FParticleBeamEmitterInstance --> UParticleModuleBeamSource : uses
    FParticleBeamEmitterInstance --> UParticleModuleBeamTarget : uses
    FParticleBeamEmitterInstance --> UParticleModuleBeamNoise : uses
```

## 핵심 차이점

```
┌─────────────────────────────────────────────────────────────────┐
│  Sprite/Mesh Emitter          │  Beam Emitter                   │
├───────────────────────────────┼─────────────────────────────────┤
│  FBaseParticle 배열            │  TArray<FBeamPoint> 사용        │
│  개별 파티클 Spawn/Kill        │  Source→Target 세그먼트 연결    │
│  ActiveParticles 관리          │  BeamPoints 동적 계산           │
└───────────────────────────────┴─────────────────────────────────┘
```
