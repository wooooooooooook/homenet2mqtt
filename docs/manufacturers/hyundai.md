# Hyundai (현대통신 이마주 / 힐스테이트)

## 현대통신 - 힐스테이트

## references

- [요겨님 정리](https://yogyui.tistory.com/category/%ED%99%88%EB%84%A4%ED%8A%B8%EC%9B%8C%ED%81%AC%28IoT%29/%ED%9E%90%EC%8A%A4%ED%85%8C%EC%9D%B4%ED%8A%B8%20%EA%B4%91%EA%B5%90%EC%82%B0)
- [요겨님 현대통신 월패드 RS485 엘리베이터 호출 정리](https://yogyui.tistory.com/entry/%ED%98%84%EB%8C%80%ED%86%B5%EC%8B%A0-%EC%9B%94%ED%8C%A8%EB%93%9C-RS-485-%ED%86%B5%EC%8B%A0-%ED%94%84%EB%A1%9C%ED%86%A0%EC%BD%9C-%EC%97%98%EB%A6%AC%EB%B2%A0%EC%9D%B4%ED%84%B0-%ED%98%B8%EC%B6%9C)

---

현대통신(현대이지웰 / HT / IMazu) 홈네트워크 시스템의 RS485 패킷 구조 및 Homenet2MQTT 연동 가이드입니다.  
현대건설 힐스테이트, 현대엔지니어링 힐스테이트, 현대통신 월패드가 적용된 다수의 아파트 단지에서 사용됩니다.

## 1. 통신 기본 규격

- **통신 방식**: RS485 반이중(Half-Duplex)
- **Baud Rate**: 9600 bps
- **Data Bits**: 8
- **Parity**: None
- **Stop Bits**: 1
- **프레임 구분자**:
  - **시작 바이트 (Header)**: `0xF7`
  - **종료 바이트 (Footer)**: `0xEE`
  - Homenet2MQTT 설정 시 `packet_defaults`에서 `rx_header: [0xF7]` 및 `rx_footer: [0xEE]`를 지정합니다.

### 1.1 모델명보다 먼저 확인할 것: 같은 월패드라도 단지·연식에 따라 규격이 다릅니다

현대통신 월패드는 **모델명이 같아도**(예: `HNF-I6103`) 단지와 연식에 따라 위 기본 규격이 아니라 **이지빌(Ezville) 호환 규격으로 동작하는 경우**가 있습니다. 현대통신 일부 모델·단지가 이지빌 홈넷 시스템을 OEM으로 채택했기 때문입니다. 이때 모델명만 보고 `hyundai_imazu` 프리셋을 적용하면 패킷이 파싱되지 않고 **모든 엔티티가 비활성화(Disabled) 상태로 남습니다.**

| 구분 | 현대통신 기본 (`hyundai_imazu`) | 이지빌 호환 (`ezville`) |
| :--- | :--- | :--- |
| 푸터(Footer) | `rx_footer: [0xEE]` | 푸터 없음 (`rx_footer: []`) |
| 체크섬 | `rx_checksum: xor` (1바이트) | `rx_checksum2: xor_add` (2바이트) |
| 조명 | `0x19` | `0x0E` |
| 난방 | `0x18` | `0x36` |
| 콘센트 / 대기전력 | `0x1F` / `0x39` | `0x39` (`F7 50` 계열 프리셋도 있음) |

판단 기준은 **모델명이 아니라 raw 패킷의 시작·끝 바이트와 체크섬**입니다.

- raw 패킷이 `F7 ... EE` 형태(푸터 `0xEE` 존재)이고 마지막 체크섬이 1바이트라면 `hyundai_imazu` 프리셋이 맞습니다.
- raw 패킷이 `F7 36 ...`, `F7 0E ...`, `F7 39 ...` 처럼 **`0xEE` 푸터 없이 끝나고 마지막 2바이트가 체크섬**이라면 이지빌 호환 규격입니다. 이 경우 `packet_defaults`를 아래처럼 두고 이지빌 프리셋을 적용합니다.

```yaml
homenet_bridge:
  packet_defaults:
    rx_header: [0xF7]
    rx_footer: []
    tx_header: [0xF7]
    tx_footer: []
    rx_checksum2: xor_add
    tx_checksum2: xor_add
```

프리셋 갤러리에서 제조사를 `hyundai_imazu` 대신 **`Ezville`** 로 바꿔 불러오는 것이 가장 빠릅니다. `gallery/ezville/`에는 조명(`lights_new.yaml`), 난방(`heaters_new.yaml`), 콘센트(`outlets_new.yaml`, `smart_outlets_f750_new.yaml`) 프리셋이 준비되어 있으므로 방 개수만 지정하면 바로 엔티티가 활성화됩니다. 규격 자체는 [Ezville (이지빌)](../manufacturers/ezville.md) 문서를 참고하세요.

> 💡 웹 UI의 **분석 → raw패킷로그**에서 `유효패킷만보기`를 끄면 파서가 버린 패킷까지 볼 수 있습니다. 푸터·체크섬·디바이스 코드 중 어느 것이 어긋났는지는 이 화면의 raw 로그로 판단합니다. 점검 순서는 [자주 묻는 질문](../guide/troubleshooting.md)에도 정리되어 있습니다.

---

## 2. 기본 패킷 구조

현대통신 프로토콜은 고정된 프레임 규격을 따르며, 헤더와 푸터 사이에 길이, 디바이스 타입, 명령 종류, 타겟 주소 등이 위치합니다.

| Index | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 ~ N | N+1 | N+2 |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **필드** | Header | Length | Fixed | Device ID | Cmd Type | Sub Cmd | Target ID | Data Payload | Checksum | Footer |
| **값** | `0xF7` | `0x0B`/`0x0D` | `0x01` | 기기 식별 | `0x01`/`0x02`/`0x04` | 서브 코드 | `(Room<<4)\|ID` | 상태/파라미터 | XOR/Sum CS | `0xEE` |

### 2.1 주요 식별 코드

- **Device ID (기기 종류)**:
  - `0x18`: 난방 (온도조절기)
  - `0x19`: 조명 (Lighting)
  - `0x1F`: 가스밸브 / 일괄 소등
  - `0x2B`: 환기시스템 (Ventilation Fan)
  - `0x34`: 엘리베이터 (Elevator)
  - `0x39`: 스마트 플러그 / 대기전력 차단

- **Command Type (명령 구분)**:
  - `0x01`: 상태 조회 질의 (Query / Request)
  - `0x02`: 제어 명령 송신 (Command)
  - `0x04`: 상태 응답 및 정기 보고 (State Response)

- **Target ID (대상 장치 주소)**:
  - 1바이트 크기이며, 상위 4비트는 **방 번호(Room ID)**, 하위 4비트는 **기기 번호(Device Index)**입니다.
  - 예: 1번 방 1번 조명 = `(1 << 4) | 1 = 0x11`
  - 예: 2번 방 3번 조명 = `(2 << 4) | 3 = 0x23`
  - 예: 1번 방 전체 = `(1 << 4) | 0 = 0x10`

---

## 3. 기기별 상세 패킷 분석

### 3.1 조명 (Light)

현대통신 조명은 ON(`0x01`), OFF(`0x02`) 값을 사용합니다. (OFF가 `0x00`이 아닌 `0x02`임에 주의)

- **제어 명령 패킷 (`0x0B 0x01 0x19 0x02 0x40 ...`)**:
  - `Index 5`: Target ID (`(room_id << 4) | light_num`)
  - `Index 6`: 제어 값 (`0x01`: ON, `0x02`: OFF)
  - `Index 7`: 부가 값 (`0x00`)
  - `ACK`: `[0x0B, 0x01, 0x19, 0x04, 0x40, TargetID, 0x01/0x02, 0x01/0x02]`

```yaml
# 1번 방 1번 조명 켜기 예시
command_on:
  data: [0x0B, 0x01, 0x19, 0x02, 0x40, 0x11, 0x01, 0x00]
  ack: [0x0B, 0x01, 0x19, 0x04, 0x40, 0x11, 0x01, 0x01]
```

- **상태 수신 및 상태 프록시 (State Proxy)**:
  - 조명 개별 응답: `[0x00, 0x01, 0x19, 0x04, 0x40, TargetID]`, `Index 8`이 상태 (`0x01`: ON, `0x02`: OFF)
  - **주기 폴링 시 방 전체 응답**: 월패드가 주기적으로 `[0x0B, 0x01, 0x19, 0x01, 0x40, (room_id << 4), ...]` 조회를 전송하면, 방 전체 조명 상태 패킷이 회신됩니다.
  - Homenet2MQTT 갤러리에서는 `state_proxy` 기능을 지원하여 방 전체 조회 패킷에서도 각 조명의 상태를 완벽하게 동기화합니다.

---

### 3.2 난방 (Climate)

- **상태 패킷 (`0x0D 0x01 0x18 0x04 0x45 [TargetID]`)**:
  - TargetID: `0x10 + room_idx - 1` (0번 인덱스부터 시작하거나 1번부터 시작)
  - `Index 8`: 운전 모드 (`0x01`: 난방 가동, `0x04`: 정지/꺼짐, `0x07`: 외출 모드)
  - `Index 9`: 현재 온도 (1도 단위 정수)
  - `Index 10`: 설정 목표 온도 (1도 단위 정수)

- **제어 명령 패킷**:
  - **전원/모드 제어 (`0x46`)**:
    - 난방 켜기: `[0x0B, 0x01, 0x18, 0x02, 0x46, TargetID, 0x01, 0x00]`
    - 난방 끄기: `[0x0B, 0x01, 0x18, 0x02, 0x46, TargetID, 0x04, 0x00]`
    - 외출 모드: `[0x0B, 0x01, 0x18, 0x02, 0x46, TargetID, 0x07, 0x00]`
  - **온도 제어 (`0x45`)**:
    - 온도 변경: `[0x0B, 0x01, 0x18, 0x02, 0x45, TargetID, Temp, 0x00]`
    - ACK 패킷: `[0x0D, 0x01, 0x18, 0x04, 0x45, TargetID, Temp, 0x01]`

#### 상태가 반영되는 두 경로: 명령 응답과 상태 조회(proxy)

현대통신 난방은 상태를 실어 오는 패킷이 **두 종류**이고, 갤러리 프리셋은 이를 서로 다른 엔티티가 나눠 처리합니다.

| 경로 | 패킷 형태 | 담당 엔티티 | 설명 |
| :--- | :--- | :--- | :--- |
| 명령 응답 | `0x0D 0x01 0x18 0x04 0x45` / `0x46 ...` | `heater_x` | 제어 명령 직후 돌아오는 응답입니다. 길이 바이트가 `0x0D`인 짧은 패킷입니다. |
| 상태 조회 응답 | `F7 22 01 18 04 46 10 ...` (긴 패킷) | `heater_x_proxy` (`state_proxy: true`) | 주기 조회(`0x0B 0x01 0x18 0x01 0x46 10 00 00`)에 대한 응답으로, 방 전체 난방 상태가 한 패킷에 들어옵니다. |

- `heater_x`는 `state.data`에 길이 `0x0D`를 넣어 명령 응답만 매칭하고, `heater_x_proxy`는 `guard: "data[1] > 0x0D"`로 긴 상태 조회 응답만 매칭합니다. 두 패킷이 한 엔티티에 모두 매칭되면 상태 조회 응답을 명령 응답으로 읽어 여러 엔티티의 온도가 엉뚱한 값으로 덮어써지므로, 매칭 조건을 분리해 두는 것이 정상입니다.
- **두 엔티티가 가진 상태 속성이 서로 다를 수 있습니다.** 예를 들어 외출(`state_preset_away`)·해제 상태가 `heater_x`에만 정의되어 있으면, 상태 조회 응답으로는 프리셋이 갱신되지 않아 화면에 계속 `away`로만 표시됩니다. 프리셋이나 모드가 반영되지 않으면 `heater_x_proxy`에 같은 `state_*` 정의가 있는지 확인하세요. (갤러리의 `heaters_new.yaml` 2.1.5 이후 버전에는 proxy 쪽에도 프리셋 정의가 들어 있습니다.)
- `state.data`의 category 자리를 `mask: 0xFC`로 넓게 비교하는 것은 의도된 설정입니다. 같은 난방 패킷이 `0x45`(온도·상태)와 `0x46`(전원·모드) 두 category로 오므로 `0x44`~`0x47`을 함께 받아야 합니다. `0xFF`로 좁히면 한쪽 응답만 처리하게 됩니다.

#### 상태 조회 패킷의 방별 간격 변종 (3바이트 / 8바이트)

상태 조회 응답은 방마다 `[상태, 현재온도, 설정온도]` 3바이트가 이어지는 것이 기본이지만, 단지에 따라 **방마다 8바이트씩** 끊어서 보내는 변종이 있습니다. 이 간격이 프리셋과 다르면 `heater_1`만 정상이고 `heater_2` 이후는 0이나 엉뚱한 값으로 고정됩니다.

```yaml
# gallery/hyundai_imazu/heaters_new.yaml — 방별 간격 3바이트
state_temperature_current:
  index: '{{9 + (i-1)*3}}'
state_temperature_target:
  index: '{{10 + (i-1)*3}}'
```

```yaml
# gallery/hyundai_imazu/heaters_new_f74a.yaml — 방별 간격 8바이트
state_temperature_current:
  index: '{{9 + (i-1)*8}}'
state_temperature_target:
  index: '{{10 + (i-1)*8}}'
```

- 두 변종은 상태 조회 응답의 **길이 바이트**로도 구분됩니다. 흔한 변종은 `F7 22 ...`(길이 `0x22`)이고, 8바이트 간격을 쓰는 변종은 `F7 4A ...`(길이 `0x4A`)로 옵니다. 갤러리 프리셋 이름의 `F74A`는 이 길이 바이트를 뜻합니다.
- 갤러리의 `난방 설정 (상태조회 F74A)` 프리셋은 이 변종에 맞춰 방별 오프셋과 15분 주기 상태 조회 자동화를 함께 넣은 것입니다. raw 패킷을 직접 보고 고칠 때는 상태·현재온도·설정온도 모두 `8 + (i-1)*간격` 형태(프리셋 템플릿에서는 이 식 전체를 중괄호 두 겹으로 감쌈)로 같은 간격을 유지해야 합니다.
- `F74A` 프리셋은 상태 조회 응답의 category를 `0x46`으로 정확히 비교(`mask: 0xFF`)합니다. 같은 단지에서 `0x45` category의 응답도 함께 오면 아무 패킷도 매칭되지 않으므로, 그때는 `mask`를 `0xFC`로 넓혀 두 category를 모두 받게 합니다.

> 💡 상태 조회 응답이 아예 오지 않아 `heater_x_proxy`가 계속 비어 있다면 주기 조회 자동화를 먼저 확인하세요. 갤러리 프리셋에는 `request_heaters_state` 자동화가 들어 있어 15분마다 `0x0B 0x01 0x18 0x01 0x46 10 00 00`을 보냅니다. 예전에 만든 설정 파일에는 이 자동화가 없을 수 있으니 최신 갤러리 프리셋을 다시 적용하는 편이 빠릅니다.

---

### 3.3 환기시스템 (Ventilation Fan)

- **상태 패킷 (`0x00 0x01 0x2B 0x04 0x40 0x11`)**:
  - `Index 8`: 전원 상태 (`0x01`: ON, `0x02`: OFF)
  - `Index 9`: 풍량 단계 (`0x01`: 1단/약, `0x03`: 2단/중, `0x07`: 3단/강)  
    *(풍량이 단순 정수 1, 2, 3이 아닌 누적 비트 플래그 형태를 띱니다)*

- **제어 명령 패킷**:
  - 전원 ON: `[0x0B, 0x01, 0x2B, 0x02, 0x40, 0x11, 0x01, 0x00]`
  - 전원 OFF: `[0x0B, 0x01, 0x2B, 0x02, 0x40, 0x11, 0x02, 0x00]`
  - 풍량 제어: `[0x0B, 0x01, 0x2B, 0x02, 0x42, 0x11, 0x01/0x03/0x07, 0x00]`

---

### 3.4 엘리베이터 (Elevator)

- **상태 패킷 (`0x0D 0x01 0x34 0x01 0x41 0x10 ...`)**:
  - `Index 8`: 엘리베이터 동작 상태
    - 상위 4비트: `0xA` (상승 중 / Up), `0xB` (하강 중 / Down), 대기 (Idle)
  - `Index 9`: 현재 층수
    - 지상층: BCD 형식 숫자 (예: `0x15` -> 15층)
    - 지하층: `0xB0` 이상 (예: `0xB1` -> B1층, `0xB2` -> B2층)

- **호출 명령 패킷**:
  - 하행 호출: `[0x0B, 0x01, 0x34, 0x04, 0x41, 0x10, 0x00, 0x06]` (또는 `0x02 0x41 0x10 0x06 0x00`)
  - 상행 호출: `[0x0B, 0x01, 0x34, 0x02, 0x41, 0x10, 0x05, 0x00]`

---

### 3.5 스마트 콘센트 (Plugs)

- **상태 패킷 (`0x01 0x39 0x04`)**:
  - `Index 8`: 콘센트 ON/OFF (`0x01`: ON, `0x02`: OFF)
  - 대기전력 차단 모드 설정 플래그 지원
- **제어 명령 패킷**:
  - ON: `[0x0B, 0x01, 0x39, 0x02, 0x40, TargetID, 0x01, 0x00]`
  - OFF: `[0x0B, 0x01, 0x39, 0x02, 0x40, TargetID, 0x02, 0x00]`

---

## 4. 갤러리 프리셋 파일 안내

Homenet2MQTT의 `gallery/hyundai_imazu/` 및 `gallery/hyundai_imazu_doorbell/` 프리셋:

- 조명: [`gallery/hyundai_imazu/lights_new.yaml`](https://github.com/wooooooooooook/homenet2mqtt/blob/main/gallery/hyundai_imazu/lights_new.yaml), [`gallery/hyundai_imazu/lights_all_off.yaml`](https://github.com/wooooooooooook/homenet2mqtt/blob/main/gallery/hyundai_imazu/lights_all_off.yaml)
- 난방: [`gallery/hyundai_imazu/heaters_new.yaml`](https://github.com/wooooooooooook/homenet2mqtt/blob/main/gallery/hyundai_imazu/heaters_new.yaml), [`gallery/hyundai_imazu/heaters_new_f74a.yaml`](https://github.com/wooooooooooook/homenet2mqtt/blob/main/gallery/hyundai_imazu/heaters_new_f74a.yaml)
- 환기팬: [`gallery/hyundai_imazu/fan.yaml`](https://github.com/wooooooooooook/homenet2mqtt/blob/main/gallery/hyundai_imazu/fan.yaml), [`gallery/hyundai_imazu/fan_modes.yaml`](https://github.com/wooooooooooook/homenet2mqtt/blob/main/gallery/hyundai_imazu/fan_modes.yaml)
- 스마트 콘센트: [`gallery/hyundai_imazu/plugs_new.yaml`](https://github.com/wooooooooooook/homenet2mqtt/blob/main/gallery/hyundai_imazu/plugs_new.yaml), [`gallery/hyundai_imazu/plugs_standby_mode.yaml`](https://github.com/wooooooooooook/homenet2mqtt/blob/main/gallery/hyundai_imazu/plugs_standby_mode.yaml)
- 엘리베이터: [`gallery/hyundai_imazu/elevator.yaml`](https://github.com/wooooooooooook/homenet2mqtt/blob/main/gallery/hyundai_imazu/elevator.yaml), [`gallery/hyundai_imazu/elevator2.yaml`](https://github.com/wooooooooooook/homenet2mqtt/blob/main/gallery/hyundai_imazu/elevator2.yaml)
- 현관벨: [`gallery/hyundai_imazu_doorbell/doorbell.yaml`](https://github.com/wooooooooooook/homenet2mqtt/blob/main/gallery/hyundai_imazu_doorbell/doorbell.yaml)
- 정기 상태 갱신: [`gallery/hyundai_imazu/periodic_update.yaml`](https://github.com/wooooooooooook/homenet2mqtt/blob/main/gallery/hyundai_imazu/periodic_update.yaml)

> 💡 모델명이 현대통신이어도 raw 패킷이 이지빌(Ezville) 호환 규격이면 `gallery/hyundai_imazu/` 프리셋이 아닌 `gallery/ezville/` 프리셋을 써야 합니다. 위 1.1절과 [Ezville (이지빌)](../manufacturers/ezville.md) 문서를 참고하세요.
