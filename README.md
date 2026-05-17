# MMC Recent Knowledge Base

3DGS + epipolar geometry 기반 markerless motion capture 연구 내용을 정리하는 지식 저장소입니다.

현재 초점은 야구 투구처럼 빠르고 회전이 큰 동작에서 joint-center-only markerless pose의 한계를 보완하는 것입니다.

```text
7-view RGB video
-> dense surface anchors
-> epipolar confidence
-> segment-local axes
-> 3DGS/GART render-back consistency
-> gap-aware adaptive smoothing
-> OpenSim-compatible TRC
-> Vicon/OpenSim validation
```

## Start Here

- [HTML Dashboard](index.html)
- [Knowledge Base Home](knowledge_base/00_HOME.md)
- [Method Map](knowledge_base/01_MOC/Method_Map.md)
- [Pipeline Map](knowledge_base/01_MOC/Pipeline_Map.md)
- [Current Findings](knowledge_base/05_Results/Current_Findings.md)
- [Next V2 Experiment](knowledge_base/03_Pipeline/Set002_V2_Plan.md)

## Research Position

3DGS/GART는 최종 목적이 아닙니다. 이 연구에서 3DGS/GART는 가려짐, epipolar ambiguity, segment rotation uncertainty를 줄이는 re-observation module입니다.

성공 기준은 예쁜 렌더링이 아니라 OpenSim/Vicon biomechanical gate입니다.
