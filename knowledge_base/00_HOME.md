# MMC Recent Knowledge Base

## Core Question

야구 투구 markerless motion capture에서 3DGS + epipolar geometry를 어떻게 사용해야 OpenSim/Vicon 기준으로 의미 있는 회전과 분절 움직임을 복원할 수 있는가?

## Short Answer

관절 중심만 추정하는 방식은 위치 prior에는 유용하지만, shoulder external rotation, forearm twist, hand orientation, trunk rotation처럼 투구에서 중요한 회전 정보를 충분히 관측하지 못한다.

따라서 연구 방향은 다음과 같아야 한다.

```text
joint center AI
+ dense surface anchors
+ segment-local long/short/principal axes
+ multi-view epipolar consistency
+ 3DGS/GART render-back consistency
+ OpenSim/Vicon biomechanical validation
```

## Navigation

### HTML Dashboard

- [Research Dashboard](../index.html)

### Maps

- [Method Map](01_MOC/Method_Map.md)
- [Pipeline Map](01_MOC/Pipeline_Map.md)
- [Experiment Map](01_MOC/Experiment_Map.md)
- [Result Map](01_MOC/Result_Map.md)
- [Paper Map](01_MOC/Paper_Map.md)

### Concepts

- [3DGS + Epipolar Rationale](02_Concepts/3DGS_Epipolar_Rationale.md)
- [Segment-Local Axes](02_Concepts/Segment_Local_Axes.md)
- [Anchor Motion Energy](02_Concepts/Anchor_Motion_Energy.md)
- [Markerless Gap Filling](02_Concepts/Markerless_Gap_Filling.md)
- [Theia3D Public Implementation Reference](02_Concepts/Theia3D_Public_Implementation_Reference.md)
- [ML Intern Research Agent](02_Concepts/ML_Intern_Research_Agent.md)

### Pipeline

- [Current Pipeline](03_Pipeline/Current_Pipeline.md)
- [Evaluation Gates](03_Pipeline/Evaluation_Gates.md)
- [Set002 V2 Plan](03_Pipeline/Set002_V2_Plan.md)

### Experiments

- [Set002 Segment Axis Gapfill Motion V1](04_Experiments/Set002_Segment_Axis_Gapfill_Motion_V1.md)
- [Motion Energy Smoothing What-if](04_Experiments/Motion_Energy_Smoothing_Whatif.md)
- [Markerless Gapfill Strategy](04_Experiments/Markerless_Gapfill_Strategy.md)

### Results

- [Current Findings](05_Results/Current_Findings.md)
- [OpenSim and Vicon Gate Notes](05_Results/OpenSim_Vicon_Gate_Notes.md)

### Code and Artifacts

- [Local Artifact Index](06_Code_Index/Local_Artifacts.md)

### Reading Notes

- [Theia3D Notes](07_Reading_Notes/Theia3D_Notes.md)
- [Papers To Search](07_Reading_Notes/Papers_To_Search.md)

## Working Claim

> Multi-view epipolar dense anchors with segment-local axes and 3DGS/GART render-back consistency improve rotation-aware markerless motion capture for high-speed baseball pitching.

## Negative Results To Avoid

- Nice 3D avatar but no biomechanical validation.
- Smooth curves that erase pitching peaks.
- Joint-center-only MPJPE as the main success metric.
- Single-trial supervised fit without cross-trial or cross-subject validation.
- 3DGS render quality reported without OpenSim/Vicon gates.
