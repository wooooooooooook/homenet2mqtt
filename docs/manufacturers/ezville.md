# Ezville (이지빌 / 자이)

## 자이

## references

- [Ezville 관련 자료 및 사용자 분석](https://github.com/wooooooooooook/homenet2mqtt/issues)
- [이지빌(자이) 단지 실측 리포트 — Discussion #745](https://github.com/wooooooooooook/homenet2mqtt/discussions/745) (Bluerti-Park, [homey-rs485-wallpad](https://github.com/Bluerti-Park/homey-rs485-wallpad)): 실제 단지 버스에서 수신·제어로 확인한 콘센트 전력·시각 방송·도어벨·전송 타이밍

---

GS건설 자이(Xi) 등 이지빌(Ezville) 홈네트워크 시스템의 RS485 패킷 구조 및 Homenet2MQTT 연동 가이드입니다.

## 1. 통신 기본 규격

- **통신 방식**: RS485 반이중(Half-Duplex)
- **Baud Rate**: 9600 bps
- **Data Bits**: 8
- **Parity**: None
- **Stop Bits**: 1
- **패킷 접두어(Prefix)**: 다수 현장에서 `0xF7`을 시작 바이트로 사용합니다. (Homenet2MQTT의 `packet_defaults.rx_header: [0xF7]` 설정 활용)
- **프레임 구성**: `F7 | 기기 종류 | 방/장치 ID | 명령 | 길이 | 데이터(길이만큼) | XOR | ADD` — 체크섬은 `xor_add` 2바이트입니다.

### 1.1 명령 전송 타이밍 (순차 폴링 버스)

월패드는 버스에 물린 장치를 **순차 폴링**합니다. 그래서 브릿지가 보낸 명령은 언제나 수신되는 것이 아니라, **대상 장치를 폴링한 직후의 짧은 구간에서만** 실제로 먹습니다. 이지빌 단지 실측(Discussion #745)에서는 이 구간이 **폴링 직후 약 300~700ms**였고, 그 사이 100ms 간격으로 반복 전송하고 ACK가 오면 멈추는 방식이 안정적이었습니다(명령이 화면에 반영되기까지 1~3초).

```yaml
packet_defaults:
  rx_timeout: 10ms
  tx_timeout: 100ms # 한 번의 시도에서 ACK를 기다리는 시간
  tx_delay: 50ms # 실패가 확정된 뒤 다음 시도까지 대기
  tx_retry_cnt: 8 # 최초 1회 + 재시도 8회 ≈ 1.2초 동안 명령 구간을 훑음
```

> 💡 **포인트**: 재시도는 ACK(예: `0x36 … 0xC3`)가 오거나 해당 엔티티의 `state:change` 이벤트가 발생하면 즉시 멈춥니다. 그러니 성공한 명령이 계속 나갈 걱정 없이 `tx_retry_cnt`를 구간을 덮을 만큼 잡아 두면 됩니다. 반대로 재시도를 너무 촘촘하게(간격 10ms 등) 보내면 폴링 중인 버스와 부딪혀 오히려 실패할 수 있습니다.

> ⚠️ 폴링 주기·구간은 **단지와 월패드 펌웨어에 따라 다릅니다**. 위 값은 출발점으로 두고, 명령 실패가 잦으면 `tx_retry_cnt`를 조금 늘려 보세요.

---

## 2. 기본 패킷 구조

이지빌 프로토콜은 헤더, 기기 구분 코드, 대상 ID, 명령/상태 구분 코드, 데이터 길이, 페이로드, 체크섬 순으로 구성됩니다. 아래 `Index`는 **수신 패킷 전체를 0부터 센 값**(헤더 `0xF7` = `Index 0`)이며, CEL `data[]`와 YAML `index`도 같은 기준입니다(설정에서 `index`를 생략하면 헤더 다음부터 셀니다).

| Index | 0 | 1 | 2 | 3 | 4 | 5 ~ (5+Length-1) | 그 다음 2바이트 |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **필드** | Header | Device Type | Unit/Room ID | Command Type | Data Length | Payload Data | Checksum (XOR, ADD) |
| **설명** | `0xF7` 고정 | 장치 종류 코드 | 방 번호 / 전체 브로드캐스트 | 제어 / 상태 / ACK 구분 | 페이로드 바이트 수 | 기기 상태 및 제어 파라미터 | `xor_add` 2바이트 |

### 2.1 주요 식별 코드

- **Device Type (기기 구분)**:
  - `0x0E`: 조명 (Lighting)
  - `0x12`: 가스밸브 상태
  - `0x32`: 전열교환기 (환기팬)
  - `0x33`: 일괄 제어 스위치 / 엘리베이터 호출 / 가스 차단
  - `0x36`: 난방 온도조절기 (Thermostat)
  - `0x39`: 스마트 콘센트 / 대기전력 차단 콘센트 (F7 39 계열, 콘센트당 3바이트 블록). 시각 방송(`0x39 0xFF 0x51`)도 같은 기기 코드를 사용
  - `0x40`: 현관 도어폰 / 도어벨
  - `0x50`: 스마트 콘센트 (F7 50 계열, 콘센트당 6바이트 블록)

- **Unit / Room ID**:
  - `0x11`: 1번 방 / 1번 장치
  - `0x12`: 2번 방 / 2번 장치 (`0x10 + Room ID`)
  - `0x1F`: 세대 전체 (Broadcast)
  - `0x01`: 단일 제어 대상

- **Command Type (명령 및 패킷 종류)**:
  - `0x81`: 상태 응답 및 브로드캐스트 (State Report)
  - `0x41`, `0x42`, `0x43`, `0x44`, `0x45`: 제어 명령 요청 (Control Request)
  - `0xC1`, `0xC2`, `0xC3`, `0xC4`, `0xC5`: 제어 명령 확인 응답 (ACK Response). 요청 코드 + `0x80`
  - `0x51`: 시각 방송 (Broadcast, `0x39 0xFF 0x51`)
  - `0x93`: 현관 도어폰 벨 울림 이벤트, `0x11`/`0x12`/`0x22`: 도어폰 통화 종료 / 통화 시작 / 문 열기

---

## 3. 기기별 상세 패킷 분석

### 3.1 조명 (Light)

방 단위로 패킷이 수신되며, 방 내부의 개별 조명 제어와 일괄 제어를 모두 지원합니다.

- **상태 패킷 (`0x0E [0x10+RoomID] 0x81 ...`)**:
  - `Index 5`: 1번 조명 상태 (`0x01`: ON, `0x00`: OFF)
  - `Index 6`: 2번 조명 상태 (또는 방 전체 조명 상태)
  - `Index (4 + N)`: N번 조명 상태
- **제어 명령 패킷**:
  - **개별 조명 제어**: `[0x0E, 0x10 + RoomID, 0x41, 0x03, LightNum, 0x01/0x00, 0x00]`
  - **방 일괄 조명 제어**: `[0x0E, 0x10 + RoomID, 0x41, 0x03, 0x0F, 0x01/0x00, 0x00]`
  - `ACK`: `[0x0E, 0x10 + RoomID, 0xC1]`

```yaml
# 1번 방의 2번 조명 켜기 예시
command_on:
  data: [0x0E, 0x11, 0x41, 0x03, 0x02, 0x01, 0x00]
  ack: [0x0E, 0x11, 0xC1]
```

---

### 3.2 난방 (Climate)

이지빌 난방은 **0.5°C 단위** 제어와 **외출(Away) 모드**를 지원하며, 전체 방의 상태가 `0x36 0x1F 0x81` 패킷 하나에 집약되어 주기적으로 수신됩니다. 다만 0.5°C 설정은 **단지·월패드에 따라 동작이 달라** 아래의 "단지별 차이"를 먼저 확인하세요.

- **전체 상태 패킷 (`0x36 0x1F 0x81`) 바이트 레이아웃**:
  - `Index 6`: 각 방 난방 ON/OFF 상태 비트마스크 (`bitShiftLeft(1, room_idx - 1)`)
  - `Index 7`: 각 방 외출 모드 상태 비트마스크 (`bitShiftLeft(1, room_idx - 1)`)
  - `Index (8 + room_idx * 2)`: 목표 온도
    - 하위 7비트(`data & 0x7F`): 정수 온도 (°C)
    - 최상위 비트(`data & 0x80`): `0.5°C` 유무 플래그
  - `Index (9 + room_idx * 2)`: 현재 온도
    - 하위 7비트: 정수 온도
    - 최상위 비트: `0.5°C` 유무 플래그

```cel
// CEL 표현식 예: 0.5도 단위 계산
double(bitAnd(data[8 + i * 2], 0x7F)) + (bitAnd(data[8 + i * 2], 0x80) != 0 ? 0.5 : 0.0)
```

- **제어 명령 패킷 (방별 개별 전송)**:
  - 난방 OFF: `[0x36, 0x10 + room_idx, 0x43, 0x01, 0x00]` → ACK `[0x36, 0x10 + room_idx, 0xC3]`
  - 난방 ON: `[0x36, 0x10 + room_idx, 0x43, 0x01, 0x01]` → ACK `[0x36, 0x10 + room_idx, 0xC3]`
  - 온도 설정: `[0x36, 0x10 + room_idx, 0x44, 0x01, int(temp) | (is_half ? 0x80 : 0)]` → ACK `[0x36, 0x10 + room_idx, 0xC4]`
  - 외출 모드 설정/해제: `[0x36, 0x10 + room_idx, 0x45, 0x01, 0x01/0x00]` → ACK `[0x36, 0x10 + room_idx, 0xC5]`

> ⚠️ **단지별 차이 — 0.5°C 설정이 반영되지 않는 단지가 있습니다**
> 같은 `0x44` 온도 설정 명령이라도, 어떤 단지는 `0x80` 비트(0.5°C)를 그대로 반영하지만(이슈 #739), 어떤 단지는 `0x80`을 실어 보내도 **ACK(`0xC4`)만 오고 설정값은 정수로 유지**됩니다(디스커션 #745). ACK가 왔다고 0.5°C가 적용됐다고 판단하지 말고, `0x36 0x1F 0x81` 상태 패킷의 목표 온도 바이트 최상위 비트가 실제로 켜졌는지로 확인하세요. 0.5°C가 반영되지 않는 단지라면 `temperature_step: 1`로 두는 편이 오해가 없습니다.
> 참고로 이지빌 프리셋(`heaters_new.yaml`)의 `command_temperature`는 `bitOr(int(x), (double(x) - double(int(x)) >= 0.5 ? 0x80 : 0))`처럼 소수부를 직접 판정해 `0x80`을 붙입니다.

> 💡 **온도 설정 명령은 난방을 켭니다**: `0x44` 온도 설정은 꺼져 있던 난방을 함께 켜는(ON) 동작을 수반하는 경우가 있습니다(디스커션 #745). "온도만 바꾸려던" 자동화가 난방을 켜 버릴 수 있으니, 난방 OFF 상태에서 온도를 바꾸는 시나리오는 피하거나 명령 뒤 상태로 확인하세요.

---

### 3.3 전열교환기 / 환기팬 (Fan)

- **상태 패킷 (`0x32 0x01 0x81`)**:
  - `Index 7`: 전원 및 풍량 단계 (`0x00`: 정지, `0x01`: 약, `0x02`: 중, `0x03`: 강)
- **제어 명령 패킷**:
  - 전원 켜기(약풍 기본): `[0x32, 0x01, 0x42, 0x01, 0x01]`
  - 전원 끄기: `[0x32, 0x01, 0x41, 0x01, 0x00]`
  - 풍량 제어: `[0x32, 0x01, 0x42, 0x01, speed_val]` (`0x01`: 약, `0x02`: 중, `0x03`: 강)
  - 상태 수동 조회(Update Request): `[0x32, 0x01, 0x01, 0x00]`

---

### 3.4 스마트 콘센트 (Smart Outlets)

이지빌 콘센트는 두 계열이 있습니다. 대기전력 차단 콘센트는 **`0x39` 계열**(`F7 39 …`), 일반 스마트 콘센트는 **`0x50` 계열**(`F7 50 …`)이며, 한 단지에 둘이 섞여 있을 수도 있습니다. 어느 쪽인지는 버스 수신 패킷의 기기 코드(`0x39`/`0x50`)로 판별합니다.

#### 3.4.1 `0x39` 계열 — 대기전력 차단 콘센트

- **상태 패킷 (`F7 39 [방]F 81 …`)**: 방 바이트는 `(RoomID << 4) | 0x0F` (1번 방 `0x1F`, 2번 방 `0x2F`, …, 8번 방 `0x8F`).
- 콘센트 1개당 **3바이트 블록**입니다. 블록은 방의 모든 콘센트 순서대로 이어집니다.
  - **전원 상태**: 블록 첫 바이트의 `0x10` 비트(`1`: ON, `0`: OFF) — `outlets_new.yaml`의 `state_on`/`state_off`가 이 비트를 읽습니다.
  - **소비전력**: 같은 3바이트를 BCD로 읽은 값에 소수점 한 자리(precision 1)를 적용합니다.
- **제어 명령 패킷**:
  - 전원 ON: `[0x39, (RoomID << 4) | OutletNum, 0x41, 0x01, 0x11]`
  - 전원 OFF: `[0x39, (RoomID << 4) | OutletNum, 0x41, 0x01, 0x10]`
  - `ACK`: `[0x39, (RoomID << 4) | OutletNum, 0xC1]`
  - 1번 방 1번 콘센트 = `0x11`, 1번 방 2번 콘센트 = `0x12`, 2번 방 1번 = `0x21` …

> ⚠️ **소비전력 맨 앞 자리는 값이 아니라 상태 플래그입니다** (Discussion #745 실측)
> 3바이트를 BCD로 그대로 읽으면 맨 앞 자리에 상태 플래그(`1`, `9` 등)가 붙어 나옵니다. 예를 들어 원시 값 `90 00 16`(= `90001.6`)에서 실제 소비전력은 **1.6W**입니다. 즉 6자리 중 첫 자리는 플래그이고, 나머지 5자리에 소수점 한 자리를 붙인 값이 실제 W입니다. 릴레이 ON/OFF는 같은 바이트의 `0x10` 비트(상위 니블의 최하위 비트)로 함께 전달됩니다.

> 💡 **갤러리 프리셋의 처리**: `outlets_new.yaml`은 블록 3바이트를 `decode: bcd` + `precision: 1`로 그대로 읽습니다. 그래서 원시 `90 00 16`은 `90001.6`으로 들어오고, 플래그 자리까지 숫자에 포함됩니다. 실제 W가 필요하면 `state_number`를 아래처럼 바꿔 플래그 니블을 빼세요(아래 `5`는 `outlets_new.yaml`의 `2 + 3 * outlet_num`, 즉 1번 콘센트 블록의 시작 인덱스입니다 — 블록 시작이 다르면 숫자만 맞춰 주세요).
>
> ```yaml
> state_number: >-
>   (double(bitAnd(data[5], 0x0F)) * 10000
>   + double(bcd_to_int(data[6])) * 100
>   + double(bcd_to_int(data[7]))) / 10.0
> ```
>
> `90 00 16` → `(0 * 10000 + 0 * 100 + 16) / 10` = `1.6`이 됩니다.

> 💡 **블록 경계 확인**: 일부 단지의 수신 프레임은 데이터 앞에 콘센트 개수 등 별도 바이트가 붙어 첫 블록이 1바이트 뒤에서 시작합니다(예전 `outlets.yaml`은 `data[6]`부터 읽습니다). 원시 패킷을 한 번 캡처해, 전원을 켜고 끈 방의 바뀌는 바이트 위치로 블록 경계를 확인하는 것이 가장 확실합니다.

#### 3.4.2 `0x50` 계열 — 스마트 콘센트

- **상태 패킷 (`0x50 [0x10+RoomID] 0x81`)**:
  - 데이터 앞에 길이·개수 바이트가 있고, 각 콘센트당 **6바이트 블록**으로 구성됩니다 (`스마트콘센트설정(10개)(F7 50으로 시작)` 프리셋 주석 참고).
  - 전원 상태: 블록 두 번째 바이트의 최하위 비트(`0x01`) — `state_on`/`state_off`
  - 실시간 소비전력(W): 2바이트 정수 또는 소수점 결합
- **제어 명령 패킷**:
  - 전원 ON: `[0x50, 0x10 + RoomID, 0x41, 0x03, OutletNum, 0x01, 0x00]`
  - 전원 OFF: `[0x50, 0x10 + RoomID, 0x41, 0x03, OutletNum, 0x00, 0x00]`
  - `ACK`: `[0x50, 0x10 + RoomID, 0xC1]`
  - 실사용 프리셋은 `[0x50, 0x10 + RoomID, 0x43, 0x02, 0x0[OutletNum], 0x01/0x00, 0x00, 0x00]` 형태를 쓰기도 합니다(`smart_outlets_f750.yaml` 주석).

---

### 3.5 가스밸브 및 엘리베이터 (Valve & Elevator)

이지빌 시스템은 일괄 제어 프로토콜(`0x33`)을 통해 현관 일괄소등 스위치, 엘리베이터 호출, 가스 밸브 차단을 처리합니다.

- **가스밸브 상태 (`0x12 0x01 0x81`)**:
  - `Index 6`: `0x01` (열림), `0x02` (닫힘)
- **가스밸브 닫기 명령**:
  - `[0x33, 0x01, 0x81, 0x03, 0x00, 0x05, 0x00]`
- **엘리베이터 호출 명령**:
  - `[0x33, 0x01, 0x81, 0x03, 0x00, 0x24, 0x00]`

---

### 3.6 현관 도어폰 / 도어벨 (`0x40`)

현관 도어폰은 기기 코드 `0x40`을 사용합니다. 벨이 울리면 `F7 40 02 93` 프레임이 브로드캐스트되어, 이를 트리거로 알림이나 자동 응답을 만들 수 있습니다(`gallery/ezville/door_auto.yaml`).

- **벨 울림 이벤트**: `F7 40 02 93` (`0x40`: 현관 도어폰, `0x02`: 대상, `0x93`: 벨 울림)
- **도어폰 제어 프레임** (`door_auto` 프리셋):

| 동작 | 프레임 |
| :--- | :--- |
| 통화 시작 | `F7 40 02 12 00 A7 F2` |
| 문 열기 | `F7 40 02 22 00 97 F2` |
| 통화 종료 | `F7 40 02 11 00 A4 EE` |

> 💡 이 세 프레임은 체크섬 바이트를 계산해 넣지 않고 **고정값 그대로** 보냅니다. `automation`의 `send_packet`에서는 `checksum: false`로 지정하고, 각 단계 사이에 `delay`(예: 1000ms)를 두어 순차 전송하세요.

> ⚠️ **자동 문 열림 주의**: `door_auto` 프리셋은 벨이 울리면 곧바로 문을 엽니다. 초인종을 누구든 열 수 있게 되므로, 감시·알림이 목적이면 `automation`의 `then`에서 문 열기(`0x22`) 단계를 빼고 벨 감지 알림으로만 쓰는 편이 안전합니다. (Discussion #745 제보자도 벨 감지까지만 구현했습니다.)

---

### 3.7 시각 방송 — 월패드 시계 (`0x39 0xFF 0x51`)

월패드는 자기 시계를 주기적으로 브로드캐스트합니다. 기기 코드 자리에 `0xFF`(전체), 명령 자리에 `0x51`이 오는 특수 프레임입니다.

- **프레임**: `F7 39 FF 51 08` + 데이터 8바이트(BCD) + 체크섬
- **데이터 8바이트**: `년(2) 월 일 요일 시 분 초`, 모두 BCD. 요일은 **일요일 = 0** (월 1 … 토 6)
- **예시**: `20 26 12 08 02 09 09 34` → `2026-12-08(화) 09:09:34`

> 💡 **활용**: 이 값을 실제 시각과 비교해 "월패드 시계 오차" 센서를 만들면, 정전 뒤 월패드 시계가 밀린 것을 알아챌 수 있습니다. 요일 값이 실제 요일과 다르면 시계가 어긋난 것이므로, 월패드에서 시각을 다시 맞추거나 기준 시각을 확인하세요.

---

## 4. 갤러리 프리셋 파일 안내

Homenet2MQTT의 `gallery/ezville/` 디렉터리 프리셋 목록:

- 조명: [`gallery/ezville/lights_new.yaml`](https://github.com/wooooooooooook/homenet2mqtt/blob/main/gallery/ezville/lights_new.yaml), [`gallery/ezville/lights dimming.yaml`](https://github.com/wooooooooooook/homenet2mqtt/blob/main/gallery/ezville/lights%20dimming.yaml)
- 난방: [`gallery/ezville/heaters_new.yaml`](https://github.com/wooooooooooook/homenet2mqtt/blob/main/gallery/ezville/heaters_new.yaml) (0.5도 조절 및 외출 모드)
- 전열교환기: [`gallery/ezville/fan.yaml`](https://github.com/wooooooooooook/homenet2mqtt/blob/main/gallery/ezville/fan.yaml)
- 스마트 콘센트: [`gallery/ezville/outlets_new.yaml`](https://github.com/wooooooooooook/homenet2mqtt/blob/main/gallery/ezville/outlets_new.yaml) (`0x39` 대기전력 차단, 전력 측정 포함), [`gallery/ezville/smart_outlets_f750_new.yaml`](https://github.com/wooooooooooook/homenet2mqtt/blob/main/gallery/ezville/smart_outlets_f750_new.yaml) (`0x50` 계열)
- 현관 도어벨/자동 문열림: [`gallery/ezville/door_auto.yaml`](https://github.com/wooooooooooook/homenet2mqtt/blob/main/gallery/ezville/door_auto.yaml)
- 가스밸브: [`gallery/ezville/gas_valve.yaml`](https://github.com/wooooooooooook/homenet2mqtt/blob/main/gallery/ezville/gas_valve.yaml)
- 엘리베이터: [`gallery/ezville/elevator.yaml`](https://github.com/wooooooooooook/homenet2mqtt/blob/main/gallery/ezville/elevator.yaml)
- 공기질/에너지 센서: [`gallery/ezville/air_quality_sensors.yaml`](https://github.com/wooooooooooook/homenet2mqtt/blob/main/gallery/ezville/air_quality_sensors.yaml), [`gallery/ezville/energy_sensors.yaml`](https://github.com/wooooooooooook/homenet2mqtt/blob/main/gallery/ezville/energy_sensors.yaml)
