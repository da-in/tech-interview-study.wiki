# Season 2 : Refactoring

2023.09.04 ~ 2023.11.02 완료 목표

## 📌 History

|Date      |Dain|Kyuhyun|Jiwon|HyukSoon|Jamin|
|----------|-----|-----|-----|-----|-----|
|2023-09-04|HTTP Requset Method<br/>HTTP Status Code|TCP & UDP|Block, Non-Block, Sync, Async|-|정규화|
|2023-09-07|REST|세션 & 쿠키|프로세스, 스레드|-|-|
|2023-09-10|CORS|TCP/IP 흐름제어 & 혼잡제어|대칭키 & 공개키|인덱스(INDEX)|트랜잭션|
|2023-09-14|💊|💊|OSI 7계층|CPU 스케줄링|페이지 교체 알고리즘|
|2023-09-18|웹서버와 WAS|HTTP & HTTPS|pcb와 context switching|JOIN|-|
|2023-09-21|CSR/SSR|❌1000|시스템 콜|마이크로서비스 아키텍처(MSA)|시간복잡도와 공간복잡도, 이분 탐색|
|2023-09-25|로그레벨|TCP Handshake|인터럽트|❌1000|데드락|
|2023-10-05|CSRF & XSS|로드밸런싱|IPC|트랜잭션 격리 수준|세마포어(Semaphore) & 뮤텍스(Mutex)|
|2023-10-12|❌1000|TLS/SSL handshake|운영체제란, 프로세스 주소 공간|레디스(Redis) | ❌1000 |
|2023-10-26|컴퓨터의 구성|📄익일 시험|이상|-|-|
|2023-11-05|패리티 비트 & 해밍 코드|Array & List|스택(Stack) & 큐(Queue) & 덱(Deque)|-|삽입 정렬(Insertion Sort)|
|2023-11-05|실수 표현(고정소수점&부동 소수점)|키(Key) 정리|힙(Heap)|-|선택 정렬(Selection Sort)|
|2023-11-12|트라이(Trie)|Linked List|페이징 & 세그먼테이션 (PDF)|-|네이티브 앱 & 웹 앱 & 하이브리드 앱
|2023-11-12|트리(Tree)|JOIN|메모리 관리|-|거품 정렬(Bubble Sort)|
|2023-11-19|중앙처리장치(CPU) 작동 원리|SQL vs NoSQL|Race Condition|-||
|2023-11-19|ARM 프로세서|해시(Hash)|파일 시스템 지원|-||

<br/>

## 📌 TODO

### :desktop_computer: Computer Architecture

- [x] 컴퓨터의 구성
- [x] 중앙처리장치(CPU) 작동 원리
- [ ] 캐시 메모리
- [x] 실수 표현(고정소수점&부동 소수점)
- [x] 패리티 비트 & 해밍 코드
- [x] ARM 프로세서

### :open_file_folder: Data Structure

- [ ] Array
- [x] Array & List
- [x] Linked List
- [x] 스택(Stack) & 큐(Queue) & 덱(Deque)
- [x] 힙(Heap)
- [x] 트리(Tree)
- [ ] 이진탐색트리(Binary Search Tree)
- [ ] 레드-블랙트리(Red-Black Tree)
- [x] 해시(Hash)
- [x] 트라이(Trie)
- [ ] B-Tree & B+Tree

### :package: Database

- [x] 키(Key) 정리
- [x] JOIN
- [ ] SQL Injection
- [x] SQL vs NoSQL
- [x] 정규화(Nomalization)
- [x] 이상(Anomaly)
- [x] 인덱스(INDEX)
- [x] 트랜잭션(Transaction)
- [x] 트랜잭션 격리 수준(Transaction Isolation Level)
- [ ] 저장 프로시저(Stroed Procedure)
- [x] 레디스(Redis)

### :satellite: Network

- [x] OSI 7 계층
- [x] TCP & UDP
- [x] TCP 3 way handshake & 4 way handshake
- [x] TCP/IP 흐름제어 & 혼잡제어
- [x] 대칭키 & 공개키
- [x] HTTP & HTTPS
- [x] TLS/SSL handshake
- [x] 로드 밸런싱(Load Balancing)

### :rotating_light: Operating System

- [x] 운영체제란
- [x] 프로세스 & 스레드
- [x] 프로세스 주소 공간
- [x] 인터럽트(Interrupt)
- [x] 시스템 콜(System Call)
- [x] PCB와 Context Switching
- [x] IPC(Inter Process Communication)
- [x] CPU 스케줄링
- [x] 데드락(DeadLock)
- [x] Race Condition
- [x] 세마포어(Semaphore) & 뮤텍스(Mutex)
- [x] 페이징 & 세그먼테이션 (PDF)
- [x] Blocking, Non-blocking, Synchronous, Asynchronous
- [x] 페이지 교체 알고리즘
- [x] 메모리 관리(Memory Management)
- [x] 파일 시스템 지원

### :hatching_chick: Algorithm

- [x] 시간복잡도와 공간복잡도
- [ ] 거품 정렬(Bubble Sort)
- [x] 선택 정렬(Selection Sort)
- [x] 삽입 정렬(Insertion Sort)
- [ ] 퀵 정렬(Quick Sort)
- [ ] 병합 정렬(Merge Sort)
- [ ] 힙 정렬(Heap Sort)
- [ ] 기수 정렬(Radix Sort)
- [ ] 계수 정렬(Count Sort)
- [x] 이분 탐색(Binary Search)
- [ ] 해시 테이블 구현
- [ ] DFS & BFS
- [ ] 최장 증가 수열(LIS)
- [ ] 최소 공통 조상(LCA)
- [ ] 동적 계획법(Dynamic Programming)
- [ ] 다익스트라(Dijkstra)
- [ ] 비트마스크(BitMask)

### :globe_with_meridians: Web

- [ ] 브라우저와 렌더링
- [ ] DOM
- [ ] Reflow&Repaint
- [x] 쿠키(Cookie) & 세션(Session)
- [x] HTTP Request Methods
- [x] HTTP Status Code
- [x] CORS
- [x] REST
- [x] 웹서버와 WAS
- [ ] OAuth
- [ ] JWT(JSON Web Token)
- [ ] Authentication and Authorization
- [x] 로그레벨
- [ ] UI/UX
- [x] CSR & SSR
- [ ] Cross Browsing
- [ ] Vue.js vs React
- [ ] 네이티브 앱 & 웹 앱 & 하이브리드 앱
- [ ] PWA(Progressive Web App)
- [x] CSRF & XSS
- [ ] 웹 성능 최적화
- [ ] CSS Methodology
- [ ] CSS
- [ ] 클라우드
- [ ] 모노레포
- [ ] Storybook
- [ ] RSC
- [ ] Suspense

### :gear: Software Engineering

- [ ] 클린코드(리팩토링 & 시큐어코딩)
- [ ] TDD(Test Driven Development)
- [ ] 애자일(Agile)
- [ ] 객체 지향 프로그래밍(Object-Oriented Programming)
- [ ] 함수형 프로그래밍(Fuctional Programming)
- [ ] 데브옵스(DevOps)
- [ ] 서드 파티(3rd party)
- [ ] 마이크로서비스 아키텍처(MSA)