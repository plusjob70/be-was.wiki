# 스레드
- 하나의 프로세스 내에서 동시에 실행되는 독립적인 작업 단위
- 스레드는 프로세스 내에서 Code, Data, Heap 영역을 공유하므로 프로세스 간 통신(IPC)보다 효율적이다. 그러나 이러한 영역들이 스레드 간 공유되면서 개발자는 동기화에 신경 써야한다.
- 스레드는 각각의 스택을 가지고 있으므로 독립적인 호출 스택을 가진다.

# 자바 스레드
- 자바의 스레드는 커널에서의 스레드와 다르다. 자바의 스레드는 관리 주체가 JVM이고, 커널 스레드는 운영체제이다.
- JVM은 커널 스레드를 사용하여 자바 스레드를 관리하고 실행한다. 자바에서 스레드를 생성하면 각각의 자바 스레드는 커널 스레드와 매핑이 된다. 

# 자바 스레드 생성 방법
1. Thread를 상속 받는 방법
```java
public class T extends Thread {
		public void run() {
				System.out.println("thread running.");
		}

		public static void main(String[] args) {
				T thread1 = new T();
				thread1.start();
		}
}
```
2. Runnable을 구현하는 방법
```java
public class R implements Runnable {
		public void run() {
				System.out.println("thread running");
		}

		public static void main(String[] args) {
				Thread thread2 = new Thread(new R());
				thread2.start();
		}
}
```
- 다중 상속이 안 되는 자바의 특성이 있기 때문에 Runnable 인터페이스를 구현하여 스레드를 생성하는 것이 좋다.

# 자바 스레드 버전별 변경점
1. Java 1.0
	- 스레드 모델 제공
	- Thread 클래스와 Runnable 인터페이스를 사용하여 스레드를 생성하고 실행
	- 스레드 스케줄링은 운영체제에 의존
2. Java 1.2
	- 스레드에 우선순위, 그룹, 동기화 개념이 도입
	- 각 스레드에 대해 독립적인 데이터 저장소인 ThreadLocal 클래스 제공
3. Java 1.5
	- Concurrent 패키지의 도입으로 스레드와 동시성을 다루는데 많은 기능을 제공
	- Executor, 스레드 풀, 동시성 컬렉션을 제공
4. Java 8
	- 람다식과 스트림의 도입으로 스레드와 동시성을 더욱 효과적으로 처리
5. Java 9
	- 스레드 우선순위에 대한 의존성 제거
6. Java 11
	- 스레드 안정성 문제를 일으키는 여러 메서드를 Deprecated 처리
		- Thread.destroy()
		- Thread.stop()
		- Thread.suspend()
	- 스레드가 스핀 대기 상태(루프를 돌면서 계속해서 CPU를 점유)에서 다른 스레드에게 CPU 양보를 알리기 위한 onSpinWait() 메서드 추가

# 향후 지향점
1. 동시성 개선
2. 확장성 향상
3. 성능 향상

## Project Loom
- 가볍고 효율적인 스레드 모델을 위한 새로운 기능과 도구를 제공하는 것을 목표
- 경량 스레드(Fibers)와 연속성(Continuations)을 중점적으로 개발
### 경량 스레드, Fibers
- 기존의 JVM 스레드와 비교해 훨씬 적은 메모리, 훨씬 빠른 스레드 생성과 컨텍스트 스위치 속도
- 많은 스레드를 생성하더라도 메모리 비용이 적게 들며, Blocking I/O 작업이나, 비동기 작업에 효율적으로 동작
### 연속성, Continuations
- 비동기 작업의 일시적 중단과 재개를 쉽게 제어할 수 있도록 함