![CPU 스케줄러와 락, 직접 구현](docs/images/banner.png)

운영체제의 핵심 두 가지를 C++로 직접 구현한 학부 수업 과제입니다.

- **CPU 스케줄러 6종**: 할 일이 여러 개일 때 CPU가 무엇을 먼저 실행할지 정합니다.
- **해시테이블 3종**: 여러 스레드가 같은 데이터를 동시에 쓸 때 값이 망가지지 않게 락으로 지킵니다.

> **직접 구현한 부분**
> 제공된 시뮬레이터 프레임워크 위에 아래 파일의 로직을 구현했습니다. 시험 코드와 정답 데이터는 제공된 기반 코드입니다.
> - `CPU-Scheduler/Priority-Based/sched.cpp`
> - `CPU-Scheduler/Proportional-Share/sched.cpp`
> - `Synchronization/hashtable_impl.cpp`

## 1. CPU 스케줄러

![같은 작업 5개를 스케줄러마다 다른 순서로 실행하는 모습](docs/images/schedulers.gif)

| 방식 | 다음 작업을 고르는 법 | 코드 |
|---|---|---|
| FCFS | 먼저 온 작업을 끝까지 실행 | `Priority-Based` |
| SPN | 도착한 작업 중 가장 짧은 것을 끝까지 실행 | `Priority-Based` |
| RR | 정해진 시간만큼씩 돌아가며 실행 | `Priority-Based` |
| MLFQ | 오래 쓴 작업일수록 낮은 줄로 내림 (`FeedBack` 클래스) | `Priority-Based` |
| Lottery | 티켓을 뽑아 당첨된 작업을 실행 | `Proportional-Share` |
| Stride | 지금까지 가장 덜 달린 작업을 실행 | `Proportional-Share` |

### 무엇이 더 좋은가

![첫 실행까지 걸린 시간과 끝날 때까지 걸린 시간 비교](docs/images/compare.png)

모든 면에서 좋은 방식은 없습니다. 이 작업 목록에서는 MLFQ가 가장 빨리 반응했고, SPN이 평균적으로 가장 빨리 끝냈습니다.

### MLFQ

![작업이 아래 줄로 내려가는 MLFQ 실행 기록](docs/images/mlfq.png)

작업이 얼마나 걸릴지 미리 몰라도 짧은 작업이 먼저 끝나기 쉽습니다. 줄은 4개이고, 한 번에 쓰는 시간은 모든 줄이 1초인 방식과 1, 2, 4, 8초로 늘어나는 방식 두 가지를 구현했습니다. 내려간 작업을 다시 올려 주는 기능은 없습니다.

### Lottery와 Stride

![Lottery의 추첨과 Stride의 보폭](docs/images/share.png)

Lottery는 간단하지만 운에 따라 비율이 흔들립니다. Stride는 난수를 쓰지 않아 항상 같은 순서로 나눕니다.

## 2. 락과 동기화

### 락이 왜 필요한가

![락이 없을 때 더한 값이 사라지는 과정과 실제 결과](docs/images/lost.png)

### 어떻게 잠글까

![전체를 잠그는 방식과 칸마다 잠그는 방식 비교](docs/images/locks.gif)

| 클래스 | 잠그는 범위 | 여러 스레드 |
|---|---|---|
| `HashTable` | 락 없음 (비교 기준) | 값이 틀릴 수 있음 |
| `CoarseHashTable` | 테이블 전체에 락 하나 | 안전하지만 한 번에 한 스레드만 |
| `FineHashTable` | 칸(버킷)마다 락 하나 | 안전하고, 다른 칸은 동시에 |

전체를 훑는 `traversal`은 도중에 값이 바뀌면 안 되므로, `FineHashTable`도 이때는 모든 칸을 0번부터 차례로 잠급니다.

### 실제로 얼마나 다른가

![스레드 수에 따른 전체 락과 칸별 락의 실행 시간](docs/images/bench.png)

스레드가 하나일 때는 비슷했습니다. 스레드를 늘리자 전체 락은 서로 기다리느라 오히려 느려졌고, 칸별 락은 4개까지 빨라졌습니다.

## 3. 시험 결과

| 대상 | 시험 | 확인하는 것 |
|---|---|---|
| FCFS, SPN, RR, MLFQ | 24개 통과 | 실행 순서와 작업별 시간이 제공된 정답과 같은지 |
| Lottery, Stride | 8개 통과 | 실행 순서와 작업별 시간이 제공된 정답과 같은지 |
| 해시테이블 3종 | 27개 통과 | 요청 100만 개를 처리한 결과가 `std::map`과 같은지 |

해시테이블 시험 중 여러 스레드가 삭제까지 섞어 하는 6개는 실행 순서에 따라 답이 달라져서, 제공된 시험 코드가 결과 비교 없이 실행만 합니다.

## 4. 실행 방법

Ubuntu 같은 `apt` 기반 Linux 기준입니다. 처음 한 번만 Google Test 등 필요한 라이브러리를 설치합니다.

```bash
git clone https://github.com/honghonghonggit/Operating-System-Implementation.git
cd Operating-System-Implementation
chmod +x install_package.sh
./install_package.sh
```

**FCFS, SPN, RR, MLFQ**

```bash
cd CPU-Scheduler/Priority-Based
make clean
make
./test
```

**Lottery, Stride** (레포 맨 위 폴더에서)

```bash
cd CPU-Scheduler/Proportional-Share
make clean
make
./test
```

**해시테이블** (레포 맨 위 폴더에서)

```bash
cd Synchronization
make clean
make CXXFLAGS="-std=c++14 -g"
./test
```

해시테이블의 Makefile은 C++11로 되어 있는데 최신 Google Test는 C++14 이상이 필요해서, 위처럼 옵션을 붙입니다.

## 5. 폴더 구조

```text
CPU-Scheduler/
├── Priority-Based/        FCFS, SPN, RR, MLFQ
│   ├── sched.cpp          직접 구현
│   └── data/              작업 목록과 정답
└── Proportional-Share/    Lottery, Stride
    ├── sched.cpp          직접 구현
    └── data/              작업 목록과 정답
Synchronization/
└── hashtable_impl.cpp     직접 구현 (락 없음, 전체 락, 칸별 락)
docs/images/               README 그림
```

## 6. 한계

- 실제 커널이 아니라 1초 단위로 움직이는 시뮬레이터입니다.
- 스케줄러는 할 일이 끊기지 않는 작업 목록을 전제로 합니다. 다음 작업이 올 때까지 CPU가 비는 경우는 SPN만 처리합니다.
- Lottery와 Stride는 모든 작업이 처음부터 도착해 있다고 봅니다.
- 그림의 실행 순서와 시간은 구현 코드를 실제로 돌려 얻은 값입니다. 락 실험 두 가지는 구현한 해시테이블을 따로 만든 측정 프로그램으로 호출해 쟀습니다.
