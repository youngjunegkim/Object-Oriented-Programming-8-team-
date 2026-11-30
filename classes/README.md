# 클래스 설계와 SOLID 적용

지하철 데이터를 그래프로 구성하고, 최단시간·최소환승·대안 경로를 찾는다. 설계의 핵심은 **데이터 읽기, 객체 관리, 경로 탐색, 결과 계산의 책임을 구분하고 필요한 동작을 객체에 맡기는 것**이다.

## 1. 구조와 클래스별 책임

```text
classes/
├─ loaders/data_loader.py
├─ models/
│  ├─ station.py
│  ├─ vertex.py
│  ├─ edge.py
│  └─ route.py
├─ routing/
│  ├─ subway_graph.py
│  └─ route_finder.py
└─ service_time.py
```

대시보드 API용 가공(GraphQuery, 화면별 View, Dashboard)은 classes 밖의 최상위 [views/](../views/)에 있다. classes는 지하철 그래프와 경로 탐색만 다룬다.

| 구현 | 책임 | 주요 메서드·함수 |
|---|---|---|
| [CongestionDataLoader](loaders/data_loader.py) | CSV 읽기, 필수 값·형식·중복 검사, 자료형 변환 | `load_stations`, `load_distance`, `load_transfers`, `load_congestion` |
| [Station](models/station.py) | 물리적 역과 그 역에 속한 호선별 정점 관리 | `add_vertex` |
| [Vertex](models/vertex.py) | 한 역의 한 호선 정점과 출발 간선 관리 | `add_edge` |
| [Edge · RideEdge · TransferEdge](models/edge.py) | 이동 비용, 탑승·환승 방향 규칙, 탑승 혼잡도와 출처 제공 | `cost`, `next_state`, `day_congestion`, `source` |
| [Route](models/route.py) | 찾은 경로의 시간·환승·거리·혼잡도 계산 | `total_time`, `transfer_count`, `stops`, `ride_congestions`, `avg_congestion` |
| [SubwayGraph](routing/subway_graph.py) | 역·간선 구성, 역 찾기, 탐색기로 요청 전달 | `build`, `shortest`, `route_options` |
| [RouteFinder](routing/route_finder.py) | 경로 탐색, 복원, 역 재방문 없는 대안 비교 | `_dijkstra`, `best_route`, `route_options` |
| [service_time](service_time.py) | 요일 검사, 운행일 기준 시간 변환과 30분 시간대 선택 | `check_day`, `departure_seconds`, `congestion_slot` |

예를 들어 석계 `Station` 하나에 1호선·6호선 `Vertex`가 속한다. 정점 사이는 탑승 또는 환승 간선으로 연결되고, 탐색 결과는 간선 목록을 가진 `Route`로 반환된다. CSV 출처·컬럼·생성 방법은 [Data README](../Data/README.md)를 참고한다.

## 2. SOLID 적용 근거

### 한눈에 보기

| 번호 | 원칙 | 우리 코드에서의 핵심 |
|---|---|---|
| **1. S** | 단일 책임 | 읽기는 로더, 탐색은 탐색기, 결과 계산은 Route |
| **2. O** | 개방·폐쇄 | 다익스트라를 수정하지 않고 비용 함수 교체 |
| **3. L** | 리스코프 치환 | 탑승·환승 간선을 같은 이동 계약으로 처리 |
| **4. I** | 인터페이스 분리 | 혼잡도 조회는 필요한 탑승 간선에만 제공 |
| **5. D** | 의존성 역전 | 로더·탐색기를 외부에서 받아 교체 가능하게 구성 |

---

### 1. S — 단일 책임 원칙 (SRP)

**우리 코드:** 바뀌는 이유가 다른 규칙은 서로 다른 곳에 둔다. 한 가지 이유로는 한 곳만 고친다.

| 변경 이유 | 고치는 곳 |
|---|---|
| CSV 열 구성·값 검사 규칙 | `CongestionDataLoader` |
| 방향별 환승·탑승 규칙 | `TransferEdge`·`RideEdge`의 `next_state()` |
| 탐색 알고리즘·대안 경로 기준 | `RouteFinder` |
| 경로 결과 계산(시간·거리·평균 혼잡도) | `Route` |
| 운행일·30분 시간대 규칙 | `service_time.py` |
| 화면 응답 형식 | `views/` (표시는 프론트) |

**예시:** CSV 열 구성이 달라져도 탐색 코드는 그대로이고, 시간대 계산 규칙이 달라져도 로더는 그대로다.

**핵심:** 값 검사(빈칸·형식·중복)는 로더 한 곳에서만 한다. `Station`·`Vertex`·`Edge`는 검사를 통과한 값과 자기 동작(방향 규칙, 혼잡도 조회)만 가진다.

---

### 2. O — 개방·폐쇄 원칙 (OCP)

**우리 코드:** `priority` 함수로 경로 비교 기준을 바꾼다.

```python
# 동일한 탐색 코드에 비용 기준만 다르게 전달
route = graph.shortest("서울역", "강남", priority=time_first)
route = graph.shortest("서울역", "강남", priority=transfers_first)
```

- `time_first`: 시간 우선, 동률이면 최소환승
- `transfers_first`: 환승 횟수 우선, 동률이면 최단시간

**핵심:** 다익스트라 본문은 그대로 두고 비용 함수를 바꾼다. 새 함수는 간선별로 합산 가능한 **음수가 아닌 비용 두 개**를 반환해야 한다.

**한계:** `Route`의 탑승 구간 계산과 대안 탐색 일부는 `isinstance(edge, RideEdge)`를 사용한다. 새 종류의 간선을 추가하면 이 부분은 수정해야 한다.

---

### 3. L — 리스코프 치환 원칙 (LSP)

**우리 코드:** `RideEdge`와 `TransferEdge`는 `Edge`를 상속하고 공통 이동 계약을 따른다.

```python
# edge가 탑승 간선이든 환승 간선이든 같은 방식으로 호출
seconds = edge.cost()
next_state = edge.next_state(previous_code, required_next)
```

| 기능 | 두 간선이 지키는 약속 |
|---|---|
| `cost()` | 0 이상의 소요시간을 초 단위로 반환 |
| `next_state()` | 이동 가능하면 상태 튜플, 불가능하면 `None` 반환 |
| `is_transfer` | 환승 여부를 불리언으로 제공 |

**핵심:** 탑승·환승의 방향 판단은 각 간선이 담당하고, 탐색기는 동일한 호출·반환 규칙으로 처리한다.

---

### 4. I — 인터페이스 분리 원칙 (ISP)

**우리 코드:** 공통 이동 기능과 탑승 전용 혼잡도 기능을 나눴다.

```text
Edge                 → cost(), next_state(), is_transfer
├─ RideEdge          → 공통 기능 + day_congestion(), source()
└─ TransferEdge      → 공통 기능 + 환승 방향 처리
```

**예시:** 열차 탑승 구간에는 혼잡도가 필요하지만, 환승 보행 구간에는 같은 혼잡도 조회 기능을 구현하도록 요구하지 않는다.

**핵심:** `day_congestion()`은 `RideEdge`에만 있다. 별도의 인터페이스 클래스를 선언한 것은 아니며, 메서드의 범위를 역할별로 구분했다.

---

### 5. D — 의존성 역전 원칙 (DIP)

**우리 코드:** `SubwayGraph`가 사용할 로더와 탐색기를 외부에서 전달받을 수 있다.

```python
# routing/subway_graph.py의 생성자
def __init__(self, loader=None, finder_factory=RouteFinder):
    self.loader = CongestionDataLoader() if loader is None else loader
    self.finder_factory = finder_factory
```

| 교체 대상 | 유지해야 할 계약 |
|---|---|
| `loader` | 네 가지 `load_*` 메서드와 기존 데이터 반환 구조 |
| `finder_factory` | 정점 정보를 받아 `best_route`, `route_options`를 제공하는 탐색기 생성 |

**핵심:** 같은 계약을 제공하면 다른 로더·탐색기로 교체할 수 있다. 탐색기는 CSV 경로나 화면 구현을 알 필요가 없다.

**현재 범위:** 덕 타이핑과 의존성 주입을 사용한다. 기본 구현을 import하는 의존은 남아 있으므로 완전한 추상화라고 설명하지 않는다.

## 3. 경로 탐색 흐름

```text
CSV → CongestionDataLoader → SubwayGraph.build()
                            └─ Station · Vertex · Edge 구성
사용자 입력 → SubwayGraph.shortest() / route_options()
            → RouteFinder → Route → 프론트에서 결과 표시
```

1. `_dijkstra()`: 역이 아니라 **상태** 단위로 비용이 작은 것부터 넓혀 간다. → [탐색 상태](#탐색-상태-방향별-환승)
2. `_restore_route()`: 이전 이동 기록을 거꾸로 따라 간선 목록을 복원한다.
3. `best_route()`: 같은 물리적 역을 다시 지나는 경로를 걸러 낸다. → [재방문 제거와 대안 경로](#재방문-제거와-대안-경로)
4. `route_options()`: 최단시간·최소환승·대안 세 경로를 만든다. → [결과 예시](#결과-예시-서울역--강남)

### 탐색 상태: 방향별 환승

다익스트라의 상태는 `(현재 역코드, 직전 탑승역 코드, 환승 후 가야 할 역코드)`이다. 같은 정점이라도 진입·진출 방향에 따라 환승 조건이 다르기 때문에 역코드만으로 방문 기록을 합치지 않는다. 예를 들어 수서에서 가락시장에 들어와 8호선 송파 방향으로 갈아타면 122초, 문정 방향이면 112초다. 정점만으로 방문 기록을 합치면 이 차이가 사라진다.

### 재방문 제거와 대안 경로

싼 환승을 노려 직전 역을 왕복하는 후보처럼 같은 물리적 역을 다시 지나는 경로는, 순환 구간의 탑승 간선을 하나씩 제외해 다시 비교한다. 두 번째 경로는 첫 경로의 탑승 간선을 하나씩 제외하고 다시 탐색한 결과 중 가장 빠른 것을 고른다. 물리적 역을 재방문하지 않는 다른 경로라면 첫 경로의 탑승 간선이 적어도 하나 빠진다. 시간이 최단 경로와 같을 수도 있다. 따라서 비교 조회는 단일 최단시간 조회보다 비용이 크다.

### 결과 예시: 서울역 → 강남

| 반환 키 | 선택 기준 | 서울역 → 강남 |
|---|---|---|
| `fastest` | 총시간이 가장 짧은 경로. 동률이면 최소 환승 | 충무로·신사 환승, 22분 21초 |
| `fewest_transfers` | 환승 횟수가 가장 적은 경로. 동률이면 최단시간 | 사당 환승, 23분 22초 |
| `second_fastest` | 최단 경로와 탑승 구간이 다른 경로 중 가장 빠른 경로 | 충무로·교대 환승, 22분 49초 |
