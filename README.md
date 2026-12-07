# Crosses46 Dual ZMK Firmware

개조된 무선 Crosses46 키보드용 ZMK 펌웨어입니다. 원본 PCB와 핀 구성이 다르므로, 원본 Crosses46에는 그대로 사용할 수 없습니다.

이 키보드는 오른쪽이 메인(central), 왼쪽이 보조(peripheral)입니다. 컴퓨터와 USB로 연결하거나 ZMK Studio를 사용할 때는 오른쪽 하프를 연결하세요.

## 처음 설치하기

### 1. 펌웨어 다운로드

1. 펌웨어 저장소의 `Actions` 탭을 엽니다.
2. 가장 최근의 초록색 `Build ZMK firmware` 실행을 선택합니다.
3. 페이지 아래쪽 `Artifacts`에서 `firmware`를 다운로드하고 ZIP 파일을 풉니다.

ZIP 안에는 다음 파일이 있습니다.

| 파일 | 용도 |
| --- | --- |
| `crosses_46_left.uf2` | 왼쪽 하프용 펌웨어 |
| `crosses_46_right.uf2` | 오른쪽 메인 하프용 펌웨어 |
| `settings_reset-nice_nano-zmk.uf2` | 저장된 설정과 블루투스 연결을 초기화할 때만 사용 |

### 2. 왼쪽과 오른쪽에 플래시

각 하프를 한쪽씩 USB 케이블로 연결하고 아래 과정을 반복합니다.

1. nice!nano의 리셋 버튼을 빠르게 두 번 누릅니다.
2. 컴퓨터에 USB 드라이브가 나타나면 해당 하프의 UF2 파일을 복사합니다.
3. 파일 복사가 끝나면 컨트롤러가 자동으로 재시작됩니다.

왼쪽에는 `crosses_46_left.uf2`, 오른쪽에는 `crosses_46_right.uf2`를 넣어야 합니다. 서로 바꾸어 넣지 마세요.

### 3. 블루투스 연결

오른쪽 하프를 켠 뒤 컴퓨터의 블루투스 설정에서 `Crosses BT`를 찾아 연결합니다. 기존 연결 정보 때문에 연결되지 않으면 아래의 [초기화가 필요한 경우](#초기화가-필요한-경우)를 참고하세요.

## 순정 키맵

[HeeTuic의 Crosses46 Dual 기본 펌웨어](https://github.com/HeeTuic/zmk-for-crosses46-dual) 키 배치를 사용합니다.

![Crosses46 Dual 순정 키맵](keymap-drawer/crosses.svg)

- `Base`는 기본 입력 레이어입니다.
- 왼쪽 가운데 엄지키를 누르면 `Lower`가 활성화됩니다. 숫자, 방향키, 블루투스 프로필 선택 키를 사용할 수 있습니다.
- 오른쪽 가운데 엄지키를 누르면 `Raise`가 활성화됩니다. 기호를 입력할 수 있습니다.
- 왼쪽 바깥 엄지키를 길게 누르면 `Mouse`가 활성화됩니다. 마우스 버튼을 입력하거나 ZMK Studio를 잠금 해제할 수 있습니다.

## 트랙볼

- 평상시에는 왼쪽과 오른쪽 트랙볼 모두 마우스 포인터를 움직입니다.
- 왼쪽 가운데 엄지키를 누른 채 트랙볼을 굴리면 양쪽 모두 가로·세로 스크롤로 동작합니다. 키를 떼면 포인팅으로 돌아옵니다.
- 스크롤에는 순정 실드와 같은 `1/2` 배율을 적용합니다.

## ZMK Studio 사용

**오른쪽 하프를 USB로 연결**한 뒤 [ZMK Studio](https://zmk.studio/)를 여세요. `Unlock To Continue`가 표시되면 왼쪽 바깥 엄지키를 길게 눌러 `Mouse` 레이어를 켠 상태에서 `N` 위치의 키를 누르세요.

Studio에서 저장한 키맵은 새 펌웨어를 플래시한 뒤에도 적용될 수 있습니다. 예전 키 배치가 보이면 Studio에서 `Restore Stock Settings`를 실행하세요.


## 초기화가 필요한 경우

다음 상황에서만 `settings_reset-nice_nano-zmk.uf2`를 사용하세요.

- 예전 ZMK Studio 키맵이 새 펌웨어보다 우선 적용될 때
- 왼쪽과 오른쪽 하프가 서로 연결되지 않을 때
- 블루투스 페어링 문제를 일반적인 방법으로 해결할 수 없을 때

초기화하면 저장된 키맵 설정과 블루투스 페어링이 모두 지워집니다. 중고로 양도하기 전에도 아래 절차로 기존 연결과 설정을 지울 수 있습니다.

1. 왼쪽과 오른쪽에 각각 `settings_reset-nice_nano-zmk.uf2`를 한 번씩 플래시합니다.
2. 다시 왼쪽에 `crosses_46_left.uf2`, 오른쪽에 `crosses_46_right.uf2`를 플래시합니다.
3. 컴퓨터에서 기존 `Crosses BT`를 삭제한 뒤 다시 연결합니다.

## 주요 설정 파일

- `config/crosses.keymap`: 실제 키 배치와 트랙볼 레이어 설정
- `build.yaml`: 생성할 왼쪽·오른쪽·초기화 펌웨어 목록
- `config/west.yml`: ZMK와 Crosses 하드웨어 모듈 버전
- `keymap-drawer/`: README에 표시되는 키맵 그림
