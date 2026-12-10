# Adaptive Optics Lab

브라우저에서 실행되는 교육용 적응 광학 시뮬레이터입니다.

## 현재 구현 (v0.1)

- 64×64 공간 상관 파면 난류 모델
- 6×6 / 8×8 / 10×10 가상 Shack–Hartmann 렌즈 배열
- 가상 센서의 가로·세로 기울기 측정 및 잡음 설정
- 기울기 데이터 기반 Poisson/Jacobi 파면 복원
- 8×8 계열 액추에이터 변형 거울 근사
- 2차 반사 광로 변화 모델
- 2D FFT 기반 점확산함수(PSF) 계산
- 파면 RMS, RMS 감소율, Strehl ratio 표시
- GitHub Pages에 바로 배포할 수 있는 정적 사이트

## 실행

저장소의 `index.html`을 브라우저에서 열거나 GitHub Pages로 배포하면 됩니다. Plotly.js는 CDN에서 불러옵니다.

## GitHub Pages 배포

1. GitHub 저장소에서 **Settings → Pages**로 이동합니다.
2. **Build and deployment → Deploy from a branch**를 선택합니다.
3. Branch를 `main`, 폴더를 `/ (root)`로 지정하고 저장합니다.
4. 잠시 후 `https://YJH31415.github.io/AdaptiveOptics2/`에서 확인합니다.

## 모델의 한계

현재 버전은 교육용 근사 모델입니다. 대기 난류는 소수의 공간 주파수 성분을 합성한 시간 변화 패턴이며, 파면 센서는 렌즈별 평균 기울기를 직접 계산합니다. 복원은 측정 기울기로부터 이산 Poisson 방정식을 반복 계산하는 방식입니다. 거울은 가우시안 영향 함수를 사용하는 액추에이터 배열로 근사합니다.

실제 장비의 Shack–Hartmann 센서는 렌즈렛 초점 영상의 중심을 검출하고, 파면 복원 및 거울 제어는 광학계의 보정 행렬과 동특성을 포함합니다. 따라서 이 프로젝트의 결과는 실제 망원경 성능을 예측하는 값이 아니라 작동 원리를 설명하기 위한 시뮬레이션입니다.

## 기술

- HTML / CSS / JavaScript
- Plotly.js
- Canvas-free numerical rendering through Plotly
- In-browser 2D FFT
