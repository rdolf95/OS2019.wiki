## Light-weight Process 
###  First Milestone

a) Process and Thread
1. Process는 *Running program* 의 abstraction 이다.  각 process 들은 서로 다른 물리 메모리 영역에 mapping 되어있다.

2. Thread 는 running program 의  *running part*의 abstraction 이다.
Process 와 다른점은 process는 서로 다른 process 끼리 전혀 공유하는 부분이 없는 독립적인 개체들이지만, thread 는 서로 공유하는 자원들이 많은 연관된 개체들이다.
공유하는 자원은 메모리를 포함한다. 그러나 stack 만은 프로그램을 실행 하면서 실행 부분에 따라 바뀌어야하기 때문에  각자의 stack 을 갖는다.

b) POSIXthread
1. int pthread_create(pthread_t *thread, const pthread_attr_t *attr, 
          void * ( *start_routine)(void *), void *arg);
 * 새로운 스레드를 만든다.
 * Arguments
	 * pthread_t *thread : 스레드의 식별번호를 반환 받을 수 있는 인자
	 * const pthread_attr_t *attr  : 스레드의 특성을 지정하는 용도. stack 의 크기와 scheduling 우선순위등을 지정해준다.
	 * void * ( *start_routine)(void *) thread 가 시작하는 함수를 지정하는 포인터.
	 * void * arg : start routine 함수에 전달하는 인자.
 * Return value : 성공 했을 경우 thread 에 식별번호를 저장하고 0을 반환, 실패했을 경우 에러코드 값을 반환

2. *int pthread_join(pthread_t thread, void  * * ret_val); 
 * 지정한 스레드가 종료되기를 기다린다. 만약 thread 가 detached 상태라면 join 으로 기다릴 수 없다.
 * Argument
	 * pthread_t thread : wait 를 실행할 thread 를 지정한다.
	 * void  * * ret_val : 지정한 thread 의 return 값이 저장된 영역이 전달된다.
 * Return value : 성공했을 경우 0, 실패했을 경우 에러코드 값을 반환한다.

3. *void pthread_exit(void *ret_val); 
 * Thread 를 종료시키고 pthread_join() 이 호출된곳으로 이동한다.
 * Argument : ret_val 을 통해 pthread_join 에게 return value 를 전달 한다.

c)  Design Basic LWP Operations for xv6
* xv6 에 LWP (혹은 three) 를 구현하기 위해서는 pthread 와 마찬가지로 create, join, exit 시스템 콜을 만들어야 한다.
* thread_ create 를 구현하기 위해서는 먼저 thread 간 어떤것을 공유하고, 어떤것을 공유하지 않는지 먼저  파악해야 한다. 각 프로세스의 정보는 proc struct 안에 있다.
* proc struct
	* 공유하지 않는 data : 
		* sz(memory size)
		*  pgdir (page directory)
		* kstack (bottom of kernel stack)
		* tf (trapeframe)
		* context
		* chan (sleeping chan)
		* pid
		* state
	* 공유하는 data :
		* parent
		* killed (하나의 thread 가 kill 되면 모두 kill)
		* ofile
		* cwd
		* name
		* 기타 scheduling 에 필요한 정보

* 제일 처음 thread create 를 위해서 프로세스를 생성하는 fork 와 비교해보았다.
	* fork에서는 우선 allocproc 함수를 호출하여 커널 스택을 할당해준다.
		* thread 도 kernel stack 은 독립적으로 가져야 하므로 동일하게 allocproc 을 호출한다.
	* 그 후 copyuvm 함수를 호출하여 parent 의 user memory 영역을 그대로 *복사*한다. 
		* thread 는 user memory 를 *복사* 하면 안된다. 기존 thread 와 stack을 제외한 메모리 공간을 공유해야하기 때문이다. 그러므로 copyuvm 을 사용하지 않고, setupkvm 을 이용해 새 page directory 를 할당해준 후 allocuvm 을 이용하여 stack 영역만 새로 생성해서 새 page directory 에 할당한다.  
		* 그후 thread 생성의 마무리는 thread 가 시작 될 함수의 stack frame 을 만들어 stack 에 넣는 것인데 exec 함수를 참조하여 구현한다.
		* argument 를 push 하고, stack pointer 를 stack 의 끝으로 변경한다.
		* 마지막으로 eip 를 실행시킬 함수의 주소를 가리키게 하여 thread 생성을 마무리한다.

* thread join 을 위해서 자식 프로세스를 기다리는 wait 와 비교해보았다.
	* wait 에서는 ptable 을 돌며 기다릴 자식 프로세스가 있는지 확인하고, 기다릴 자식 프로세스가 있다면 sleep 을 한다. 자식 프로세스가 종료된다면 부모 프로세스가 깨어나 다시 ptable 을 돌며 종료된 프로세스가 있다면 그 프로세스의 pid 를 반환한다.
	* thread join 도 비슷하게 구현한다. wait 와 똑같이 ptable 을 돌며 지정한 thread 가 있는지 확인하고, 그 thread 가 동작하고 있다면, sleep 을 한다. thread exit 에서 sub thread 가 종료된다면 main thread 가 깨어나 할당 된 sub thread 의 stack 을 해제 하고 반환된다.

* thread exit 은 프로세스 종료인 exit 과 비교한다.
	* exit 에서는 부모 프로세스를 깨우고 자식 프로세스의 state 를 zombie 로 바꾼 후 scheduler 를 호출한다.
	* thread exit 에서도 마찬가지로 main thread 를 wakeup 한 후 state 를 zombie 를 바꾼후 scheduler 를 호출한다.







