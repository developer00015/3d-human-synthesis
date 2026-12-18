# models/ — 외부 모델 준비

DECA, PIXIE, SMPL-X의 코드와 가중치는 각 저작권자(Max Planck Institute for Intelligent Systems)의 비상업 연구용 라이선스에 따라 **재배포할 수 없어** 이 저장소에 넣지 않았습니다.
각 공식 저장소·홈페이지에서 직접 받아(회원가입과 라이선스 동의 필요) 아래 구조로 둡니다.

```
models/
├── smplx/
│   ├── smplx/                       # https://github.com/vchoutas/smplx 소스
│   └── models/smplx/                # SMPL-X v1.1 모델 (SMPLX_NEUTRAL.pkl 등, https://smpl-x.is.tue.mpg.de)
├── DECA/                            # https://github.com/yfeng95/DECA
│   ├── decalib/
│   └── data/
│       ├── deca_model.tar
│       └── generic_model.pkl        # FLAME 2020 (https://flame.is.tue.mpg.de)
└── PIXIE-master/                    # https://github.com/yfeng95/PIXIE
    ├── pixielib/
    └── data/
        ├── pixie_model.tar
        ├── SMPLX_NEUTRAL_2020.npz
        ├── SMPL_X_template_flame_uv.obj
        └── flame2smplx_cached_code.npy (또는 flame2smplx_tex_1024.npy)
```

## CPU 환경에서 실행하기 위해 DECA에 적용한 수정

GPU와 pytorch3d 없이 형상(정점)만 얻으려고, 내려받은 DECA 코드 두 파일을 아래처럼 고쳐서 사용했습니다. 라이선스상 수정한 파일 자체는 올리지 않고 내용만 적습니다.

- `decalib/deca.py`
  - `DECA(config, device)`의 기본 장치를 `'cpu'`로 바꾸고, 가중치를 `torch.load(model_path, map_location='cpu')`로 불러옵니다.
  - pytorch3d 기반 렌더러(`SRenderY`, `set_rasterizer`)의 import와 초기화를 제거했습니다. 이 프로젝트는 렌더링 없이 메시만 사용합니다.
  - 텍스처·마스크·고정 변위 파일 로딩을 예외 처리로 감싸, 파일이 없어도 형상 복원은 동작하게 했습니다.
  - 렌더러가 필요한 `displacement2normal`, `visofp`는 `None`을 반환하고, `decode`는 렌더링을 생략하고 형상 정보만 반환합니다.
- `decalib/datasets/detectors.py`
  - 얼굴 랜드마크 검출기를 `face_alignment.FaceAlignment(2, flip_input=False, device='cpu')`로 생성합니다.

PIXIE와 SMPL-X 코드는 수정하지 않았습니다.
