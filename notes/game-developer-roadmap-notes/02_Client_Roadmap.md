[← 이전: 공통 필수 역량](./01_Introduction_Common.md) | [로드맵 홈](./README.md) | [다음: 서버 로드맵 →](./03_Server_Roadmap.md)

---

# 02. 클라이언트 개발자 로드맵 (Client Roadmap)

> **학습 목표:** 게임 클라이언트 개발자가 **기초(Learn the Basics) → 심화(Getting Deeper) → 전문화(Maximize Your Skills!)** 3단계에 걸쳐 익혀야 할 수학, 물리, 엔진, 그래픽스, AI 영역의 전체 구조를 파악한다.

* 범례: ⭐ 핵심 추천 (`Personal Recommendation`) / ⚪ 선택 고려 (`Possibilities`) / 🔸 택1 (`Pick any`)

---

## 1단계. 기초 다지기 (`Learn the Basics`)

게임 월드를 수치적으로 표현하고 움직이며, 엔진과 프로그래밍 언어로 구현하는 기본 토대입니다.

### 1.1 게임 수학 (`Game Mathematics`) ⭐
* **기초 대수 및 공간**
  * `Vector` ⭐, `Matrix` ⭐, `Linear Algebra` ⭐
  * `Geometry` ⭐, `Linear Transformation` ⭐
  * `Affine Space` ⭐, `Affine Transformation` ⭐
* **회전과 방향 (`Orientation`)** ⭐
  * `Euler Angle` ⭐, `Quaternion` ⭐
* **투영 (`Projection`)** ⭐
  * `Perspective` (원근 투영) ⭐, `Orthogonal` (직교 투영) ⭐
* **곡선 (`Curve`)** ⭐
  * `Spline` ⭐ → `Bezier` ⭐, `Catmull-Rom` ⚪, `Hermite` 🔸

### 1.2 게임 물리 #1 — 동역학 (`Game Physics #1`) ⭐
* **동역학 #1 (`Dynamics #1`)** ⭐
  * `Linear Velocity` (선속도) ⭐, `Angular Velocity` (각속도) ⭐
  * `Force` (힘) ⭐, `Acceleration` (가속도) ⭐
  * `Center of Mass` (질량 중심) ⭐, `Moment of Inertia` (관성 모멘트) ⭐
* **동역학 #2 (`Dynamics #2`)** ⭐
  * `Joints` (조인트) ⭐, `Friction` (마찰) ⭐, `Restitution` (반발 계수) ⭐, `Buoyancy` (부력) ⭐

### 1.3 게임 엔진 (`Game Engine`) ⭐
* `Unreal` ⭐
* `Unity` ⭐
* `Godot` ⚪
* `Native` (자체 엔진 / 직접 구현) 🔸

### 1.4 프로그래밍 언어 (`Programming Languages`) ⭐
* `C/C++` ⭐, `C#` ⭐, `Assembly` ⭐
* `Python` ⚪, `Lua` ⚪
* `Rust` 🔸

### 1.5 게임 물리 #2 — 충돌 판정 (`Game Physics #2`) ⭐
* **충돌 감지 (`Collision Detection`)** ⭐
  * `CCD` (Continuous Collision Detection) 🔸
  * **Broad Phase (광역 단계)** ⭐
    * `Bounding Volume` ⭐ → `AABB` ⭐, `OBB` ⭐
    * `Spatial Partitioning` (공간 분할) ⭐ → `Sort and Sweep` ⭐, `BVH` ⭐ (`DBVT` 🔸)
  * **Narrow Phase (정밀 단계)** ⭐
    * `Intersection` (교차 판정) ⭐ → `SAT` ⚪, `GJK` ⚪, `EPA` ⚪
    * `Convexity` (볼록성) ⭐ → `Convex` ⭐ (`Convex Hull` ⭐), `Concave` ⭐ (`Convex Decomposition` ⭐)

---

## 2단계. 깊이 파고들기 (`Getting Deeper`)

렌더링 파이프라인과 셰이더, 그래픽스 API, 조명/그림자 처리, 게임 AI의 핵심 알고리즘을 학습합니다.

### 2.1 컴퓨터 그래픽스 #1 (`Computer Graphics #1`) ⭐
* **렌더링 방식 및 파이프라인**
  * `Rasterization` ⭐, `Ray Tracing` ⭐, `Graphics Pipeline` ⭐, `Sampling` ⭐
* **셰이더 (`Shader`)** ⭐
  * `Rendering Equation` ⭐
  * `Reflection` ⭐ → `Diffuse` ⭐, `Specular` ⭐
* **매핑 (`Mapping`)** ⭐
  * `Texture` ⭐, `Bump` ⭐, `Parallax` ⚪, `Horizon` 🔸
* **애니메이션 및 색채/시각**
  * `Computer Animation` ⭐, `Color` ⭐
  * `Visual Perception` ⚪, `Tone Reproduction` ⚪

### 2.2 그래픽스 API (`Graphics API`) ⭐
* `DirectX` ⭐ → `HLSL` ⭐
* `OpenGL` ⭐ → `GLSL` ⭐
* `Vulkan` ⭐ → `SPIR-V` ⭐
* `WebGL` ⚪, `OpenGL ES` ⚪, `Metal` ⚪

### 2.3 컴퓨터 그래픽스 #2 — 조명과 가시성 (`Computer Graphics #2`) ⭐
* **조명과 그림자 (`Lighting and Shadow`)** ⭐
  * `Shadow Map` ⭐ → `2D` ⚪, `Cube` ⚪, `Cascaded` ⚪
  * `Stencil Shadow` ⚪
  * `Light Source` ⭐ → `Directional Light` ⭐, `Point Light` ⭐, `Spot Light` ⭐, `Infinite Light` ⚪
* **가시성과 오클루전 (`Visibility and Occlusion`)** ⭐
  * `Clipping` ⭐ → `Polygon` ⭐, `Polyhedron` ⭐
  * `Occluder` ⭐ → `Fog` 🔸
  * `Culling` ⭐ → `Frustum` ⭐, `Light` ⚪, `Shadow` ⚪

### 2.4 게임 AI #1 (`Game AI #1`) ⭐
* **길찾기 (`Pathfinding`)** ⭐
  * `A*` ⭐, `Dijkstra` ⚪, `Jump Point Search` 🔸
* **의사결정 (`Decision Making`)** ⭐
  * `State Machine` ⭐, `Behavior Tree` ⭐
  * `Decision Tree` ⚪, `Fuzzy Logic` ⚪, `Markov System` ⚪, `Goal-Oriented Behavior` ⚪
* **이동 (`Movement`)** ⭐
* **보드 게임 탐색 (`Board Game`)** ⭐
  * `Minimax` ⭐, `AB Pruning` ⚪, `MCTS` 🔸

---

## 3단계. 역량 극대화 (`Maximize Your Skills!`)

고급 렌더링 기법, 물리 기반 렌더링(PBR), 실시간 레이 트레이싱, 머신러닝 기반 AI로 확장하는 단계입니다.

### 3.1 고급 렌더링 #1 (`Advanced Rendering #1`) ⭐
* `Decal` ⭐
* `Billboard` ⭐ → `Spherical` ⭐, `Cylindrical` ⭐, `Polyboard` 🔸
* `Structure Buffer` ⚪
* `Volumetric Effect` ⭐ → `Halo` ⚪, `Shaft` ⚪
* `Ambient Occlusion` ⭐
* `Atmospheric Shadowing` ⚪
* `Motion Blur` ⚪
* `Isosurface Extraction` ⭐ → `Marching Cube` ⭐

### 3.2 고급 렌더링 #2 (`Advanced Rendering #2`) ⭐
* **물리 기반 렌더링 (`Physically-Based Rendering`)** ⭐
  * `Translucency and Transparency` ⚪, `Conservation of Energy` ⚪, `Metallicity` ⚪, `Microsurface Scattering` ⚪
* **실시간 레이 트레이싱 (`Real-Time Ray Tracing`)** ⭐
  * `DirectX Raytracing` ⭐, `Vulkan Ray Tracing` ⚪, `OptiX` 🔸

### 3.3 게임 AI #2 — 학습 (`Game AI #2`) ⭐
* **학습 (`Learning`)** ⭐
  * `Reinforcement Learning` (강화학습) ⭐
  * `Artificial Neural Network` (인공신경망) ⭐
  * `Deep Learning` (딥러닝) ⭐
  * `Decision Learning` ⚪, `Naive Bayes Classifier` ⚪, `Decision Tree Learning` ⚪

---

## 💡 핵심 요약 (Key Takeaways)

1. **1단계**에서는 `C/C++`·`C#` 언어와 `Unity`·`Unreal` 엔진, **선형대수/쿼터니언**, **물리 동역학 및 충돌 판정(AABB/OBB, BVH)**을 탄탄히 다집니다.
2. **2단계**에서는 **그래픽스 파이프라인·셰이더·그래픽스 API(DirectX/OpenGL/Vulkan)**와 **조명/컬링**, **A*·FSM·Behavior Tree** 같은 게임 AI 기초를 익힙니다.
3. **3단계**에서는 **PBR, 볼류메트릭 효과, 실시간 레이 트레이싱, 강화학습/딥러닝** 등 고난도 렌더링 및 AI 기술로 전문성을 높입니다.
