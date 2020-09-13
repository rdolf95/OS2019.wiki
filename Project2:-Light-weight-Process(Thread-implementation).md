## Light-weight Process milestone 2-1
## How to use
1. int thread_create(thread_t * thread, void * (*start_routine)(void *), void *arg);
thread_create 시스템콜을 호출하면 새로운 thread 를 만든다. 그 thread 는 start_routine 이 가리키는 eip 부터 시작하고, start routine 의 argument 는 arg 로 전달 한다. thread 는 thread의 pid 에 저장되어 있는 tid 를 반환한다.

2. void thread_exit(void *retval);
thread_exit 시스템콜은 각 thread 가 호출한다. main 함수에서의 exit 처럼 state 를 zombie 로 만들고 종료된다. 그리고, thread 가 반환하는 결과값은 retval 로 전달하여 proc struct 의 retval 에 저장하여 parent thread 가 읽을 수 있게 한다.

3. int thread_join(thread_t thread, void * * retval);
thread_join 시스템콜은 parent thread 가 호출한다. parent process 가 child process wait 하는것처럼  thread에 해당하는 tid 를 가진 child thread 가 종료될때까지 기다린 후 child thread 의 return value 를 retval 에 저장한다.

## Design and Implementation
#### Thread user stack 의 위치
**(수정되었습니다 마지막으로 한 implementation 은 아래 부분에 있습니다)**
스레드를 만들며 처음 고민한 것은 새로 만든 스레드의 user stack 을 어느 부분에 둘것 인가이다. 기본적인 xv6 의 memory layout 은 다음과 같다.<br>
<img width="278" alt="스크린샷 2019-05-20 오후 4 39 41" src="https://user-images.githubusercontent.com/52916418/93012501-f6792980-f5db-11ea-9581-2c54aca76b8b.png"><br>
* Empty 부분 어딘가에 stack 을 만들어야 하기 때문에 어느 부분에 만들까 고민을 하였다. 첫번째 생각한것은 Kernel 바로 아래 부분에 stack 들을 만드는것이다.<br>
<img width="274" alt="스크린샷 2019-05-20 오후 4 50 23" src="https://user-images.githubusercontent.com/52916418/93012506-0a249000-f5dc-11ea-9934-4dc68e6bbd12.png"><br>
이 방법은 heap 영역과 stack 영역이 섞이지 않는다는 점에서 장점이 있기 때문에 이 방법을 선택하려 하였다. 
그러나 이 방법을 사용하면 proc struct 안의 sz field 가 실제 thread 가 사용하는 stack 보다 낮은 virtual address 를 가리킨다는 문제점이 있다. 
그리고 그 결과는  thread 에서 printf 나 thread_exit 같은 다른 함수를 호출하여 stack frame 을 만들때 정확한 이유는 아직 알 수 없지만 그 stack frame이 정상적으로 만들어지지 않아 argument 를  제대로 전달하지 못한다는 것이다. 
* 위와같은 이유 때문에 sz 밑쪽에 stack 을 만들기 위해서 다음 처럼 memory layout 을 구성하였다. 
<img width="278" alt="스크린샷 2019-05-20 오후 10 14 34" src="https://user-images.githubusercontent.com/52916418/93012518-1e688d00-f5dc-11ea-94bb-a3ec930a4ee6.png" style="margin-left: auto; margin-right: auto; display: block;"><br>
Stack 0 와 Guard 0 는 기본적으로 작동하는 프로세스를 위한 것이고, Stack1,2,3 Guard 1,2,3 이 thread 가 생성될 때 만들어지는 영역이다. <br>
이 layout 에서 이상해보이는 점은 stack 영역과 heap 영역이 섞여있는것이다. <br>
xv6 에서는 stack 영역 메모리를 할당하는 mallloc 함수가 현재 heap 영역이 부족하다면 sbrk 를 호출하여 현재 메모리의 최상부, 즉 sz 바로 윗 영역을 할당해주기 때문에 heap 영역이 늘어나는데는 문제가 없어 보인다. <br>
그러나 heap 영역이 산재되어 있어 메모리 접근시에 주변 주소를 한꺼번에 받아오는 등 최적화를 하기 어렵기 때문에 매우 효과적인 방법으로 보이지는 않는다. <br>
우선 가장 큰 목표인 thread 의 동작을 위해 이 방식으로 설정해보고, 첫번째 방법의 문제를 해결 할 수 있다면 step 2 에서 수정하려 한다.<br><br>

* Stack 할당에서 사용한 또 다른 개념은 Segregated List 에서 아이디어를 얻었다. Thread 를 위한 stack 을 만들어놓은 후에 그 영역을 dealloc 하여 반환하지 않고 갖고 있다가 새로운 thread 를 만드는 요청이 들어오게되면 그 영역을 그대로 다시 제공하는 방식으로 만들어 주었다. <br>
이 방법을 사용하면 thread 가 사용하는 stack 이 64개 (ptable 의 최대 개수) 이상으로 만들어지지 않아 stack 이 계속 위로 쌓이는 메모리의 낭비가 줄어들게 된다.<br>
사용되는 64개의 stack은 프로세스가 종료될 때까지 없어지지 않아 메모리 낭비라고 생각 할 수도 있지만, 그 크기가 너무 크지 않고, stack 을 많이 만들었다는것 자체가 여러개의 thread 를 사용했다는 것이기 때문에 다시 많은 수의 thread 를 사용할 것이라 예상되어 메모리 공간을 조금 희생하더라도 thread 를 만들고 없애는 시간을 줄이는 것이 더 이득이라 판단하였다.<br>
또한 heap 을 사용하게 되어 thread 용 stack 중간중간에 heap 이 위치하게 되었을 때 stack 을 해제시킨다 해도 그 공간을 heap 이 사용하기 위해서는 sbrk 로 만들어지는 free list 에 추가되어야 하는데 현재 sbrk의 구현 방식으로는 차지하고 있는 메모리 영역의 최상단이 아닌곳에서 메모리를 추가하는것이 어렵기 때문에 heap 이 사용할 수 없는 공간이라 생각하고 메모리를 해제하지 않고 진행하도록 하였다.<br>

<br>

***
***
***

<br>
**(제출 마감 당일 급하게 수정하였습니다 5/22 22:00~)**
* Thread stack 을 처음의 의도대로 user memory 영역의 최상단으로 옮겼다. 
이 방법을 사용하면 heap 과 thread stack 의 영역이 섞이지 않아 메모리를 읽어오는데 훨씬 효율적으로 실행될수 있다. 또한, heap 은 stack 의 방해없이 연속적으로 위쪽으로 자랄 수 있다.<br>
또 다른 장점은 thread stack 의 deallocation 이 가능해졌다는 것이다.  중간에 heap의 free list 와 stack 의 영역이 상관없어졌기 때문에 thread 가 종료되고 난 후 deallocation 될수 있다.<br>
그러나 thread 가 여러개 만들어질 때 stack 할당과 해제를 반복적으로 하는것은 비효율적이기 때문에 이전 방법에서 한것 처럼 stack 할당을 바로 해제하지는 않는다. Thread stack 의 가장 낮은 영역의 stack 이 해제되었을 때 그 당시 사용하고 있는 thread stack 의 가장 낮은 주소값 전까지만 해제 한다. 만약 thread 가 종료 되었지만 아직 해제되지 않은 stack 이 있다면, 새로운 stack 을 만들 때 우선적으로 사용 할 수 있도록 한다.<br>
쉬운 이해를 위해 그림을 첨부하였다.<br>
<img width="335" alt="스크린샷 2019-05-22 오후 10 24 42" src="https://user-images.githubusercontent.com/52916418/93012534-4657f080-f5dc-11ea-8290-d83d86972c8a.png">  <br>
<img width="871" alt="스크린샷 2019-05-22 오후 10 27 10" src="https://user-images.githubusercontent.com/52916418/93012541-51128580-f5dc-11ea-8f04-2090c7e9fe6f.png">  
<img width="860" alt="스크린샷 2019-05-22 오후 10 28 51" src="https://user-images.githubusercontent.com/52916418/93012545-540d7600-f5dc-11ea-83bc-669ac28f2ad8.png">  


#### New data field in PCB
thread 의 create, exit, join 을 위해 몇가지 data field 를 PCB 에 추가하였다. 차후 설명의 이해를 위해 먼저 소개한다. 쉬운 이해를 위해 이 항목 밑부분에 그림을 첨부하였다.<br>
설명을 쉽게 하기 위해 thread 가 아닌 프로세스 (fork 로 생성되는 프로세스, main thread 로도 불리는 프로세스) 를 부모 프로세스 라 지칭 하겠다.
 * uint sz
sz field 는 원래 memory 영역의 가장 높은 주소를 저장하기 위해 만들어진 field 이다. 하지만, 이 프로젝트에서는 각 thread 의 stack의 가장 높은 주소를 저장하게 바꾼다. <br>
sz 의 값이 바뀌며 malloc 등 함수에서 문제가 생길것이지만 그 문제들은 step2 에서 수정하도록 하겠다.
 * uint *p_sz
원래 sz 가 하던 역할을 할 field 이다. Thread 간 메모리영역이 공유되기 때문에 메모리 영역의 가장 높은 주소 또한 공유되어야 한다. 그것을 위해 포인터를 사용하여 바로바로 update 가 되게 하였다. 
부모 프로세스는 p_sz 가 sz field 를 가리켜 동일한 값을 저장한다.
 * uint *p_free_stack[64]
비어있는 thread 용 stack 을 알 수 있게 해주는 field 이다. Stack 이 사용되지 않거나 할당이 안되어 있다면 0 이 저장되고, 사용중 이라면 1 이 저장된다.
 * uint free_stack[64]
p_free_stack 이 reference 하는 data 이다.부모 프로세스에만 값이 저장되고, thread 에는 0 값이 저장된다.
 * uint stack_num
Thread 와 부모 프로세스에 따라 다른 용도로 사용된다. Thread 라면 사용하고 있는 stack 이 몇번째 thread 용 stack 인지 저장하게 되고, 부모 프로세스라면 전체 thread 용 stack 이 몇개인지 저장한다.
 * uint *p_stack_num
부모 프로세스 의 stack_num field 를 가리킨다. 다른 thread 들도 공유하고 있어 thread 에서 thread 를 만들때도 바로바로 update 해줄 수 있다.
 * void *ret_val
Thread 의 return value 를 저장하기 위해 사용된다.

**(수정전)**
<img width="1165" alt="스크린샷 2019-05-21 오전 1 24 39" src="https://user-images.githubusercontent.com/52916418/93012736-997e7300-f5dd-11ea-9322-150100e58b6d.png">  

**(수정 후)**
<img width="1170" alt="스크린샷 2019-05-23 오후 2 19 17" src="https://user-images.githubusercontent.com/52916418/93012744-adc27000-f5dd-11ea-974a-45f6862b7039.png">  

#### thread_create
thread 의 stack 의 위치를 결정하고 memory layout 을 만든 후 실제로 thread 를 만들기 위해 thread_create 함수를 구현하였다. fork 와 exec 함수를 많이 참조하였다.

```
 if((nt = allocproc()) == 0){
    return -1;
  }
```

우선 allocproc 함수를 사용하여 새로운 thread 의 kernel 영역을 만들어준다. Light weight process (thread) 도 일반 process 와 마찬가지로 ptable 을 사용한다.

```
  *(thread) = nt->pid;
  nt->pgdir = curproc->pgdir; 
  nt->sz = curproc->sz;     
  nt->p_sz = curproc->p_sz;
  nt->parent = curproc;  
  *(nt->tf) = *(curproc->tf);
  nt->p_stack_num = curproc->p_stack_num
```

그 후 새로 만든 thread의 PCB 에 공유될 field 의 data 들을 복사 및 공유한다. 
여기서 p_sz 프로세스와 thread 가 공유하는 메모리 공간의 제일 위 주소값을 가리키고 있는 field 이다. 이 field 는 모든 thread 간 공유된다.

```
  nt->pass = curproc->pass;
  nt->time_quantum = 0;
  nt->time_allotment = 0;
```

test 를 위한 scheduler 와의 연계를 위해 이전 project 에서 사용하였던 기본적인 scheduler data 도 설정해주었다.


```
stack_num = *(curproc->p_stack_num);
  // make guard for kernel
  if(stack_num == 0){
    if((sz = allocuvm(pgdir, USERTOP, USERTOP +PGSIZE)) == 0)
      return -1;
    clearpteu(pgdir, (char*)(sz - PGSIZE));
  }
```

Kernel 을 위한 guard page 를 1 page 만들어준다.  첫번째  thread 가 생성 될 때 만들어진다. Kernel 을 위한 Guard page 는 thread stack 이 kernel 과 너무 가까워 kernel 의 영역을 침범 할 경우가 생길 것 같아서 만들어주었다. 여기서 USERTOP 은 KERNBASE 에서 1 PGSIZE 만큼 아래로 내려온 (낮은) 주소 이다.

```
for(i=0; i<stack_num; i++){
      if(*(curproc->p_free_stack[i]) !=1){
          break;
      }
  }
  *(curproc->p_free_stack[i]) = 1;
```

p_free_stack 이 0 인 i를 찾는다. 즉 i 번째 stack (0번 부터 시작) 이 할당되지 않았거나, thread 가 종료되어 사용되지 않는 stack 을 찾는다.

```
if(i != stack_num){
    sz = USERTOP - i * 2*PGSIZE;
    sp = sz;
    nt->stack_num = i;
  }
```

비어있는 stack을 찾았다면,  그 부분의 가장 높은 주소를 sz 로 설정한다. 그리고, 이 thread 가 사용하게 되는 stack 이 몇번째 stack 인지 저장하기 위해 stack_num field를 사용한다.

```
else{
    stack_num++;
    sz = USERTOP -2 *stack_num *PGSIZE;
    if((sz = allocuvm(pgdir, sz, sz + 2*PGSIZE)) == 0){
        *(curproc->p_free_stack[i]) = 0;
        return -1;
    }
    clearpteu(pgdir, (char*)(sz - 2*PGSIZE));
    sp = sz;
    *(curproc->p_stack_num) = stack_num;
    nt->stack_num = stack_num-1;
  }
```

만약 비어있는 stack 이 없었다면, 새로 stack 을 할당해주어야 한다. p_stack_num 을 이용하여 현재 사용하고 있는 stack 이 몇개인지 알고있기 때문에 할당할 stack 의 가장 낮은 주소값을 바로 구할 수 있다. (sz = USERTOP -2 *stack_num *PGSIZE;) 
한 page 는 Guard page 생성을 위해 clearpteu 를 사용하여 stack 을 초과하여 Guardpage 에 접근하지 못하도록 한다.<br>
p_stack_num field 를 이용해 만들어진 thread stack 의 총 수를 기억한다. 
만들어지는 thread 도 몇번째 thread 용 stack 을 할당 받는지 stack_num field 에 저장한다.

```
  ustack[0] = 0xffffffff;  
  ustack[1] = (uint)arg;
  sp -= 2 * sizeof(uint);
  if(copyout(pgdir, sp, ustack, 8) < 0){
    return -1;
  }
```

Stack 할당이 끝난 후 stack frame 을 만들기 위해 return address 와 argument 를 stack 에 넣어준다. <br>
Thread 는 thread_exit 이 먼저 호출되어 종료되기 때문에 return address 는 실제로 사용되지 않는다.

```
  nt->pgdir = pgdir;
  nt->tf->esp = sp;
  nt->tf->ebp = sz;
  nt->tf->eip = (uint)start_routine;
  nt->sz = sz;
  for(i = 0; i < NOFILE; i++)
    if(curproc->ofile[i]){
      nt->ofile[i] = filedup(curproc->ofile[i]);
    }
  nt->cwd = idup(curproc->cwd);
  safestrcpy(nt->name, curproc->name, sizeof(curproc->name));
  switchuvm(curproc);
  
  ....(upadate scheduler data)
 
  nt->state = RUNNABLE;
  return 0;
```

마지막으로 만들어진 page directory 를 다시 mapping 하고, trap frame 의 esp, ebp, eip 가 바뀔것이기 때문에 새로 설정해준다.  <br>
sz 는 stack 의 가장 위를 가리키도록 사용을 변경 하였다. sz 를 updata 한다.<br>
사용하고 있는 file pointer, current directory, process name 을 복사하여 공유한다.<br>
switchuvm 을 사용하여 현재 프로세스의 directory 를 다시 mapping 해준다.<br>
scheduler data 를 update 해준 후 마지막으로 state 를 RUNNABLE 로 바꾼다.

#### thread_exit
thread_exit 함수는 exit 함수를 대부분 참조하였다.

```
curproc->ret_val = retval;
```

thread 가 종료될 때 thread_exit 의 argument retval 을 통해 return value 를 전달한다. 이 값을 임시저장하기 위해 PCB 의 한 필드로 저장한다.<br>
나머지 부분은 exit 함수 동일하기 때문에 생략 한다.

#### thread_join
thread_join 은 wait 함수를 많이 참조하였다.

```
 for(p = ptable.proc; p < &ptable.proc[NPROC]; p++){
      if(p->pid != thread)
        continue;
```

thread_join 이 wait 함수와 다른점 중 하나는 위에 보이는 resource 를 정리 해 줄 thread 를 찾는 부분이다. wait 은 child 를 찾는것과는 달리 thread_join 은 tid (pid field 에 저장되있음) 를 찾는다.

```
   kfree(p->kstack);
   p->kstack = 0;
   p->pid = 0;
   p->parent = 0;
   p->name[0] = 0;
   p->killed = 0;
   p->state = UNUSED;
   p->p_sz = 0;
   p->sz = 0;
```

PCB 의 값들을 0 으로 초기화 해준다.

```
 *(curproc->p_free_stack[p->stack_num]) = 0;
```

thread stack 의 사용이 끝났다는것을 알려주기 위해 p_free_stack의 사용하던 stack 의 해당번호에 0 을 저장해준다.

```
if(p->stack_num == *(p->p_stack_num)){
    for(i = p->stack_num; i >= 0; i--){
       if(*(curproc->p_free_stack[i]) !=0){
         break;    //found stack now used
       }
     }
 
```

이 부분 부터는 사용이 끝난 stack 을 해제 해주는 부분이다. <br>
우선 가장 낮은 주소의 stack 이 사용이 종료되었다면  해제를 시작 한다. 가장 낮은 주소의 stack 부터 위로 올라가며  현재사용하고 있는 stack 을 찾는다.

```
if(i==0 && *(curproc->p_free_stack[0]) ==0){
  i = -1;
  if(deallocuvm(p->pgdir, USERTOP + PGSIZE, USERTOP) ==0){
     cprintf("dealloc error!\n");
     return -1;
  }
}
```

Kernel guard 를 해제해주는 부분이다. 모든 thread 가 종료되어 모든 thread 용 stack 이 사용하지 않게되었을 때 Kernel guard 도 해제하게 된다.

```
  if(deallocuvm(p->pgdir, USERTOP - 2 * (i+1) * PGSIZE, 
		  			USERTOP -2*(p->stack_num + 1)*PGSIZE) == 0){
    cprintf("dealloc error!\n");
    return -1;
  }
  *(p->p_stack_num) = i+1;
}
```

가장 낮은 stack 부터 연속적인 종료된 stack 을 해제해준다. stack 을 해제하여  할당 된 stack 의 개수가 바뀌었기 때문에 p_stack_num 을 update 해준다.

```
 p->pgdir = 0;
 p->stack_num = 0;
 p->p_stack_num = 0;
```

Stack 해제 가능 여부를 확인하고, 해제 한 후에 pgdir 포인터와 stack_num, p_stack_num 포인터를 초기화 시켜준다.

```
*retval =(void*) p->ret_val;
p->ret_val = 0;
```

마지막은 return value 를 저장하는 부분이다. thread join 의 두번째 argument 를 이용하여 return value 를 전달한다.

## Test results
주어진 testcase 를 돌려 출력된 결과이다
<img width="1194" alt="스샷 1" src="https://user-images.githubusercontent.com/52916418/93012791-f4b06580-f5dd-11ea-9444-09b59eb6ffb5.png">
<img width="1199" alt="스샷2" src="https://user-images.githubusercontent.com/52916418/93012794-f712bf80-f5dd-11ea-9011-d51eb66d3dd3.png">
<img width="1210" alt="스샷3" src="https://user-images.githubusercontent.com/52916418/93012797-f843ec80-f5dd-11ea-8050-08bc7ada8dd2.png">
<img width="1210" alt="스샷4" src="https://user-images.githubusercontent.com/52916418/93012798-f9751980-f5dd-11ea-9cd0-649589a7834b.png">

testcase 의 결과를 살펴보면 thread 의 생성과 종료, join 은 잘 작동 하는것으로 보인다. <br>
또한 stress test 에서 35000 * 10 개의 thread 가 무사히 생성되고 종료되는것을 보아 stack 을 정상적으로 재사용 하거나 해제하는것을 확인 할 수 있다.<br>
그러나 basic test 에서 숫자의 순서가 뒤죽박죽이 되는것을 관찰 할 수 있는데, 이것은 scheduler 와 연계의 문제가 있는것으로 보인다. Milestone 2 step 2 에서 해결해보도록 하겠다.

(급하게 code 를 수정하느라 실제 code가 주석 등으로 난잡합니다. Step 2 에서 정리하겠습니다. 양해부탁 드립니다)