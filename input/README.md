# input/ — 입력 사진

실험에 쓴 사진은 저작권(스톡 이미지)과 초상권 문제로 이 저장소에 넣지 않았습니다.
직접 찍었거나 사용 허락을 받은 사진을 아래 위치에 넣고 실행합니다.

```
input/
├── SMPL-X/   전신이 모두 보이는 사람 한 명의 사진 (예: body1.jpg)
└── DECA/     정면 얼굴 사진 (예: face3.jpg)
```

- 파일 이름은 `main.ipynb`의 `BODY_IMAGE_PATH`(Step 3), `SOURCE_FACE_IMAGE_PATH`·`DRIVING_FACE_IMAGE_PATH`(Step 4), 성능지표 셀의 `BODY_IMAGE_PATH`와 맞춥니다.
- `SOURCE`는 얼굴 형상(정체성), `DRIVING`은 표정·턱 움직임을 가져올 사진입니다. 같은 사진을 넣으면 `_original`과 `_modified` 결과가 같아집니다.
- 실험에서는 자세 5가지(기본 직립, 배 감싸기, 머리 감싸기, 의자 앉기, 양팔 올리기)의 전신 사진을 사용했습니다.
