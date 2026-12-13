# 팜팝 · 풍선 펀치

[풍선 펀치 시작](https://sukhavati44.github.io/palmpop/) · [척척 미러 시작](https://sukhavati44.github.io/mirror-club/)

휴대폰을 가로로 거치하고 카메라를 허용하세요. 카카오톡에서 카메라가 열리지 않으면 Chrome이나 Safari에서 여세요. 서로 팔이 닿지 않게 간격을 두고 어깨와 팔이 모두 화면에 들어오게 서세요. 손에 표시되는 ＋로 풍선을 겨냥하고 팔을 접었다가 카메라 쪽으로 가볍게 뻗으세요. 옆으로 휘둘러도 됩니다. 게임 중 소리를 끌 수 있습니다. 결과 화면에서 1분 안에 한 판 더 시작하면 카메라 연결을 유지합니다.

1~4명이 30초 동안 팀으로 플레이합니다. 천천히 떠다니는 풍선 10개 중 하나를 맞힐 때마다 1점입니다. 숫자는 남은 타격 횟수이고 한 번 맞히면 한 단계 내려갑니다. 빨강 1회(45%), 파랑 2회(30%), 초록 3회(14%), 주황 4회(7%), 보라 5회(4%)로 생성됩니다.

영상은 기기 안에서만 처리하며 저장하거나 업로드하지 않습니다. 마이크를 사용하지 않습니다. 다운로드는 약 21MB입니다. 단일 카메라로 팔의 깊이를 추정하므로 가림, 역광, 거리, 기기 성능에 따라 인식이 달라집니다. 휴대폰 실기기에서의 펀치 정확도는 아직 검증하지 않았습니다.

[MediaPipe](https://github.com/google-ai-edge/mediapipe) Tasks Vision 0.10.22-rc.20250304 및 [Pose Landmarker Lite](https://storage.googleapis.com/mediapipe-models/pose_landmarker/pose_landmarker_lite/float16/1/pose_landmarker_lite.task)를 사용합니다. WASM 로더에 내장 바이너리를 전달하도록 구성했습니다. [MediaPipe 라이선스](LICENSE-mediapipe.txt)

