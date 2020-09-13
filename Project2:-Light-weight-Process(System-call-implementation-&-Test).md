## Light-weight Process  milestone 2-2
## How to use (milestone 2-1 과 동일)
1. int thread_create(thread_t * thread, void * (*start_routine)(void *), void *arg);
thread_create 시스템콜을 호출하면 새로운 thread 를 만든다. 그 thread 는 start_routine 이 가리키는 eip 부터 시작하고, start routine 의 argument 는 arg 로 전달 한다. thread 는 thread의 pid 에 저장되어 있는 tid 를 반환한다.

2. void thread_exit(void *retval);
thread_exit 시스템콜은 각 thread 가 호출한다. main 함수에서의 exit 처럼 state 를 zombie 로 만들고 종료된다. 그리고, thread 가 반환하는 결과값은 retval 로 전달하여 proc struct 의 retval 에 저장하여 parent thread 가 읽을 수 있게 한다.

3. int thread_join(thread_t thread, void * * retval);
thread_join 시스템콜은 parent thread 가 호출한다. parent process 가 child process wait 하는것처럼  thread에 해당하는 tid 를 가진 child thread 가 종료될때까지 기다린 후 child thread 의 return value 를 retval 에 저장한다.

## Design and Implementation
##### Implemented part
* 명세에서 요구한  Basic Operations, Exit, Fork, Exec, Sbrk, Kill, Pipe, Sleep, interaction with scheduler 모두 구현하였다.

### Interaction with system calls in xv6
* 용어의 정의 
	* Main thread : fork 로 호출되는 thread. 일반적으로 프로세스라 불리는 그것. 
	* Family threads : 자기 자신과 main thread, main thread 로 부터 만들어진 thread 들.

* tid
	* Step 1 에서는 pid 를 tid로 사용하였는데, 다른 system call 과 연계하며 같은 family thread 인지 확인할 필요가 생겼다. 그것을 위해서 PCB 에 tid field 를 추가하였다. Main thread 의 tid 는 항상 0 이다.

```
  nt->pid = curproc->pid;
  nt->tid = nexttid++;
  *(thread) = nt->tid;
```

#### Basic Operations
Milestone 2-1 에서 구현한대로 thread 를 만들고 (thread_create), 종료시키고 (thread_exit), 종료될 때 까지 기다리는 (thread_join) operation 을 구현하였다. 이 부분은 milestone 2-1 과 동일 하므로 생략하겠다.

#### Exit
Main thread 를 포함하여 하나의 thread 에서 exit system call을 호출하면 자신을 포함하여 모든 family threads 를 종료 시킨다. Exit 의 behavior 는 일반 프로세스의 exit behavior 처럼 family thread 들을 ZOMBIE  state 로 만들고, wait 하고 있는 main thread 의 parent 가 자원들을 정리해 주기를 기다린다.

```
 acquire(&ptable.lock);
  for(t = ptable.proc; t < &ptable.proc[NPROC]; t++){
    if(t->pid == pid && t->state != ZOMBIE){
      curproc = t
      release(&ptable.lock);
```

Exit 을 call 한 프로세스 외에도 family threads 를 모두 종료시켜야 하기 때문에 ptable 을 돌며 같은 pid인 프로세스를 찾는다. 물론 이미 종료된 프로세스는 다루지 않는다.<br> 
Ptable lock 을 바로 release 하는 이유는 exit 중 inode reference 를 update 하는 부분에서 ptable lock 을 다시 acquire 하기 때문에다. Inode reference 를 update 하는 부분을 수정하기에는 관련 지식이 부족하여 차선책으로 미리 release 하여 주었다.
 
```
(...)
 if(curproc->ofile[fd]){
   fileclose(curproc->ofile[fd]);
   curproc->ofile[fd] = 0;
 }
(...)
acquire(&SchedInfo.lock);
(...)
release(&SchedInfo.lock);

begin_op();
iput(curproc->cwd);
end_op();
curproc->cwd = 0;
```

프로세스의 exit 과 마찬가지로 file descriptor reference 와 scheduler 정보, inode refernece 를 update 한다.<br>
Scheduler 정보를 update 하는 부분은 차후 scheduler 와의 연계 부분에서 설명한다.<br>
그 후 wait 에서 기다릴 수도 있는 부모 프로세스를 깨우고, 남은 자식 프로세스들을 init process 의 자식으로 만들어주는 부분은 변경하지 않았기에 생략한다.

```
    curproc->state = ZOMBIE;
    }
  }
  sched();
```

매번 프로세스(thread)의 exit 작업이 끝날때마다 state 를 zombie 로 만든다. 이 작업은 모든 family thread 의 종료가 완료될 때 까지 반복된다.<br>
모든 family threads 가 종료된다면 sched 를 호출하여 부모 프로세스가 wait 에서 자원을 정리 할 수 있도록 한다..<br><br>

Wait 함수에서 자원들을 정리 해주어야 하기 때문에 wait 도 수정하였다.

```
if(p->parent != curproc || p->tid != 0)
  continue;
```

Wait 함수 자체에서는 main thread 만 정리한다. 그것을 위해 자식 중 main thread 만 wait 한다.

```
pid = p->pid;
if(p->stack_num != 0){
  release(&ptable.lock);
  thread_clear(p->pid, p->tid);
  acquire(&ptable.lock);
}
```

Main thread 외의 family thread 를 정리하기 위해 thread_clear 함수를 호출한다.<br>
thread_clear 함수는 첫번째 인자로 주어진 pid 의 family thread 의 자원들을 정리하는데, 두번째 인자로 주어진 tid의 thread 를 제외하고 정리한다. <br>
그렇기 이 경우에는 때문에 tid 가 0, 즉 main thread 를 제외하고 정리한다.<br>
thread_clear 함수는 뒤쪽에 설명하였다.

#### Fork
Thread 가 존재 할 때 fork 를 호출하면 기존 fork 의 behavior 와 동일하게 caller 의 page 영역을 그대로 복사한다. <br>

```
if((stack_num = *(curproc->p_stack_num)) == 0){
  if((np->pgdir = copyuvm(curproc->pgdir, curproc->sz)) == 0){
    kfree(np->kstack);
    np->kstack = 0;
    np->state = UNUSED;
    return -1;
  }
}
else{
 if((np->pgdir = copyuvm2(curproc->pgdir, *(curproc->p_sz), 
 USERTOP -2*stack_num*PGSIZE + 1, USERTOP + PGSIZE +1)) == 0){
   kfree(np->kstack);
   np->kstack = 0;
   np->state = UNUSED;
   return -1;
 }
}
```

위 코드처럼 메모리 영역을 복사하는 경우를 thread 가 존재할 때, 존재하지 않을 때로 나누어 다룬다. Thread 가 존재 하지 않을 경우에는 기존처럼 맨 밑부터 시작되는 영역을 복사한다. (if 조건을 만족하는 부분)<br>>
Thread 가 존재하는 경우에는 user 영역의 위에 있는 threads stacks 도 복사해주어야 한다. Threads stack 부분은 main thread 의 영역과 나누어져있기 때문에 copyuvm 함수로 한번에 복사하기 어렵다. 그렇기 때문에 copyuvm2 함수를 만들었다. 이것을 이용하여 p_sz 로 나타낼 수 있는 main thread 의 영역과 thread stick 의 영역을 모두 복사한다.

```
  for(i = 0; i < sz; i += PGSIZE){
    (...)
  }

  for(i = bottom; i < top; i += PGSIZE){
    if((pte = walkpgdir(pgdir, (void *) i, 0)) == 0)
    (...)
    if((mem = kalloc()) == 0)
      goto bad;
    memmove(mem, (char*)P2V(pa), PGSIZE);
    if(mappages(d, (void*)i, PGSIZE, V2P(mem), flags) < 0) {
	  (...)  
  }
```

copyuvm2 의 일부이다. 기존의 copyuvm 에서 맨 아래 영역 (0) 에서 sz 까지 복사하는 부분과 인자로 받은 thread stack 영역의 bottom 부터 top 까지를 복사하는 부분 두곳으로 나누어서 복사한다.<br><br>

Thread 가 있을 때 fork 를 호출하게 되면 자기 자신을 제외한 family thread 의 stack 영역은 사용하지 않지만 할당되어 있는 채로 남아 있게 된다. 이것은 memory leak 을 야기하고, thread 간 lock 을 잡고 있었던 경우 deadlock 의 문제가 발생하기 쉽다.<br>
이 점은 pthread 의 경우에서도 마찬가지이기 때문에 그대로 구현 하였지만, 이런 점들을 고려하지 않으면 thread가 존재할 때 fork 를 호출하는 것은 안전하지 않다.

#### Exec
Exec 을 한 thread 가 호출하게 되면 그 thread를 포함한 모든 family thread 의 자원들이 정리되고 호출한 thread 는 프로세스 처럼 바뀌어 새로운 프로그램의 이미지가 올라와 실행 될수 있게 된다.

```
  if(*(curproc->p_stack_num)!=0){
    parent = thread_clear(curproc->pid, curproc->tid);
    curproc->parent  = parent;
    if(parent->pid <=0){
      cprintf("Thread clear error\n");
      goto bad;
    }
  }
```

Exec 함수의 일부이다. p_stack_num 을 사용하여 thread 가 존재하는지 확인하고, 존재한다면 thread_clear 를 사용해 자신을 제외한 모든 family thread 의 자원을 정리한다. 자원을 정리 할 때 page table 는 해제하지 않는다.<br>
또한 thread_clear 의 반환값은 main thread 의 parent process PCB의 주소이다.
이것을 이용하여 exec 을 호출하는 프로세스의 부모를 main thread 의 부모로 만들어 주어 main thread 의 부모가 wait 을 통해 exec 을 호출하는 프로세스를 기다릴 수 있도록 한다.

```
  oldpgdir = curproc->pgdir;
  curproc->pgdir = pgdir;
  curproc->sz = sz;
  curproc->tf->eip = elf.entry;  // main
  curproc->tf->esp = sp;
  switchuvm(curproc);
  freevm(oldpgdir);
```

Exec 의 마지막 부분에서 page table 을 해제 해주기 때문에 thread_clear 에서 해제하지 않았다.

#### Sbrk
각 thread 에서 sbrk 를 호출하면 heap 영역을 늘리게 된다. heap 영역의 가장 윗 부분을 main thread 의 sz 나 모든 thread 의 p_sz 가 가리키고 있기 때문에 p_sz 를 이용하여 각 thread 가 서로 겹치지 않고 heap 영역을 늘릴 수 있다.<br>
Sbrk 가 호출되면 sys_sbrk 함수는 growproc 함수를 호출하여 heap 의 영역을 할당받는다.

```
sz = *(curproc->p_sz);
if(n > 0){
    if((sz = allocuvm(curproc->pgdir, sz, sz + n)) == 0)
      return -1;
  } else if(n < 0){
    if((sz = deallocuvm(curproc->pgdir, sz, sz + n)) == 0)
      return -1;
  }
*(curproc->p_sz) = sz;
```

grow proc 에서 원래 사용하던 sz field 대신 p_sz field 를 이용하여 thread 가 공유하는 heap 영역의 범위를 알아 낼 수 있다.

```
 addr = *(myproc()->p_sz);
  if(growproc(n) < 0)
    return -1;
  return addr;
```

그 후 sys_sbrk에서 p_sz 를 이용하여 heap 의 영역을 반환한다.

#### Kill
시스템 콜로 kill 이 호출되면 kill() 함수는 프로세스를 killed 로 marking 하고, 그 프로세스가 실행 될 때 exit 이 호출되어 종료된다. 그렇기 때문에 thread 가 존재하는 환경에는 하나의 프로세스가 kill 될 때 모든 family thread 들도 killed 로 표시하여 family thread 중 어느 thread 가 실행 되더라도 exit 이 호출 될 수 있도록 한다.

```
 acquire(&ptable.lock);
 for(p = ptable.proc; p < &ptable.proc[NPROC]; p++){
    if(p->pid == pid){
      p->killed = 1;
      check = 1;
         if(p->state == SLEEPING)
        p->state = RUNNABLE;
          }
  }
  release(&ptable.lock);
  if(check == 1){
    return 0;
  }
```

기존의 kill 이 하나의 프로세스만 찾아서 killed 로 marking 하는것과 다르게 ptable 을 끝까지 돌며 family thread 를 모두 killed 로 marking 한다. killed 되는 프로세스를 하나라도 찾으면 check 를 1 로 만들어 정상적으로 종료되었다는 것을 표현 할 수 있다.

#### Pipe
pipe 는 프로세스 간 data 를 공유하고, 동기화 하기 위해 사용한다. 이 pipe 는 file descriptor 로 공유 되기 때문에 thread 간 file descriptor 의 reference 를 동일하게 한다면 pipe 를 공유 할 수 있다.

```
for(i = 0; i < NOFILE; i++)
    if(curproc->ofile[i]){
      nt->ofile[i] = filedup(curproc->ofile[i]);
}
```

thread_create 에서 호출하는 process / thread 의 file descriptor 의 reference 를 올려주고, 그 file descriptor 를 만들어지는 thread 가 사용 할 수 있도록 하여 pipe 를 공유 할 수 있게 한다.

#### Sleep
Sleep 은 일반적인 프로세스 처럼 thread 환경에서도 호출 한 thread 만 sleeping state 로 만들어준다. Sleep 함수 자체는 기존과 동일하고, scheduler 에서 thread 가 sleep 한다면 schedule 되지 않도록 만든다. 이 부분은 scheduler 부분에서 설명 한다.

#### Corner cases
이례적인 상황 중 thread 가 thread 를 생성 하는 상황을 simulation 해보았다. Thread 가 thread 를 생성 했을 때 새로 만들어지는 thread 의 parent 는 main thread 가 아니라 호출하는 thread 가 되게 하였다. <br>
만약 parent thread 가 thread_join 을 하지 않고 종료된다면, process 의 zombie 가 발생하는 거와 마찬가지로 thread 에서 생성된 thread 는 zombie 가 된다.<br>
그외의 작동은 일반 thread 와 마찬가지로 행동한다. 뒤에 test case 부분에 test 결과를 확인 할 수 있다.

####  interaction with the schedulers
Stride scheduler 와 MLFQ scheduler 와 thread 를 연계 하였다. 만들어지는 thread는 항상 main thread 의 scheduler pattern 을 따르게 되는데,<br>
Stride scheduler 에서는 family threads 가 모두 time slice 를 공유한다. 즉, main thread 가 요구한 CPU portion 이 10% 라면 family threads 전체가 10% 의 CPU portion 을 공유한다.<br>
MLFQ 에서는 일반 process 와 동일하게 하나의 scheduling 객체로 행동하며 scheduling 된다.

##### Stride scheduler
Stride scheduler 로 scheduling 되던 프로세스가 thread 를 생성하게 되면 그 thread 가 cpu 를 사용하는 시간 까지 할당 받는 cpu portion 에 포함 된다. 따라서 main thread 를 포함하여 총 10개의 thread 가 존재한다면, 각 thread 는 thread 가 1개만 존재 할 때의 1/10 의 cpu 점유율을 받을 수 있다는 것이다. <br>
이것은 각 thread 의 stride 를 10배로 늘려주면 구현 할 수 있다.

Default 로 scheduling 되는 process

```
//(In scheduler)
 min_pass_p->pass += SchedInfo.cosolvent 
  * (SchedInfo.non_syscall_num - sleeping_count) * thread_num;
```

cpu_share() 를 호출한 process

```
//(In scheduler)
min_pass_p->pass 
		+= (SchedInfo.cosolvent / min_pass_p->cpu_portion)
          * (100 - SchedInfo.total_cpu_share) * thread_num;
```

위 두 경우처럼 pass 를 update 하는 stride 에 thread 의 개수만큼 곱해주게 된다.<br>

```
//(In thread_create)
 nt->pass = curproc->pass;
 nt->cpu_portion = curproc->cpu_portion;
```

위에서 본 것처럼 각 thread 는 main thread 의 cpu_portion을 같은 값을 사용한다. 그렇기 때문에 thread_create 에서 cpu_portion 을 복사해준다.<br>

주의할 점은 각 thread 가 sleep 할 때 인데, 만약 모든 family threads 가 sleep 한다면 그 family threads 가 사용하는 cpu portion 을 다른 프로세스 들 (default 로 동작하던 프로세스) 이 사용 할 수 있도록 만들어주어야 한다.<br>
```
if(p->state == SLEEPING && p->mlfq <0 
			&& p->cpu_portion <=0 && p->tid == 0){
  thread_sleep = 1;
  if(*(p->p_stack_num) != 0){
    for(temp = ptable.proc; 
					temp < &ptable.proc[NPROC]; temp++){
      if(temp->pid != p->pid){
       continue;
      }
      if(temp->state != SLEEPING){
        thread_sleep = 0;
        break;
      }
    }
  }
  if(thread_sleep == 1){
    sleeping_count += 1;
  }
}
```

그것을 위해 ptable 을 scan 하며 sleeping count 를 update 한다. 위의 코드는 ptable 에서 첫번째로 stride 로 scheduling 되는 프로세스 를 찾는 부분과, 나머지 ptable 을 돌며 가장 pass 가 작은 프로세스인 min_pass_p 를 찾는 부분에 모두 존재한다. <br>
Main thread 를 만날 때 마다 thread 가 있다면 모든 family thread 의 state 를 확인하여 모든 family thread 가 sleeping 중 이라면 sleeping count 를 하나 늘려 다른 프로세스 들이 자고 있는 family threads의 cpu portion 을 사용 할 수 있도록 한다.<br>

또다른 생각해야 하는 점은 family thread 의 일부만 sleep 하고 있을 때 이다. sleep 하고 있는 thread 는 존재하지 않는다고 간주하여 그 thread 에게 할당되어야 할 cpu portion 을 같은 family thread 의 다른 thread 가 사용 할 수 있도록 한다. <br>
예를 들면 main thread 를 포함하여 총 10개의 thread 가 존재 할 때 3개의 thread 가 sleep 하고 있다면 cpu portion 을 깨어 있는 7개의 thread 가 공유 하는 것이다.

```
if(min_pass_p !=0 && min_pass_p->mlfq < 0 
	&&  *(min_pass_p->p_stack_num) != 0){ 
  thread_num = 0;
  for(p = ptable.proc; p< &ptable.proc[NPROC]; p++){
     if(p->pid == min_pass_p->pid && p->state == RUNNABLE){
        thread_num +=1;
     }
  }
}
```

이것을 위해 thrad 가 존재 할 때 ptable 을 돌며 깨어있는 thread 를 count 한다.<br>
이 작업을 통해 구한 thread 의 개수를 stride update 하는데 곱하는 것이다.<br>

Stride scheduler 로 scheduling 되는 thread 가 종료 될 때는 scheduler 정보를 update 할 필요가 없다. 위에서 본 것 처럼 scheduler 에서 활동하고 있는 thread 의 개수를 구하기 때문이다. 그러나 main thread 가 종료 될 때에는 정보를 update 해 줄 필요가 있다.

```
(In exit and thread_clear)
  else if(curproc->cpu_portion > 0){
     if(curproc->tid == 0){
       SchedInfo.cosolvent /= curproc->cpu_portion;
       SchedInfo.total_cpu_share -= curproc->cpu_portion;
     }
  }
  else{                             
     if(curproc->tid == 0){
       SchedInfo.non_syscall_num--;
     }
 }
```

위 코드는 main thread 가 종료 될 수 있는 exit 와 thread_clear 에서 모두 확인 할 수있다. Main thread 가 종료 될 때 만 stride scheduler 정보를 update 해준다.

##### MLFQ scheduler
MLFQ scheduler 로 scheduling 되는 main thread 가 thread 를 생성 했을 때 전체 family thread 는 모두 MLFQ scheduler 로 scheduling 된다. 이 경우에는 각 thread 들이 프로세스와 동일하게 MLFQ 에서 scheduling 되게 된다. <br>
그렇기 때문에 thread_create 에서 main thread 가 MLFQ 안에 있다면 만들어지는 thread 도 MLFQ 로 넣어 주어야 한다. <br>

```
(In thread_create)
 if(curproc->mlfq >= 0){
    put_MLFQ(nt->tid);
  }
```

그것을 위해 put_MLFQ 함수를 만들어주었다.

```
 if(SchedInfo.mlfq_head[0] != 0){
    p->mlfq_next = SchedInfo.mlfq_head[0]->mlfq_next;
    SchedInfo.mlfq_head[0]->mlfq_next = p;
    if(SchedInfo.mlfq_tail[0] == SchedInfo.mlfq_head[0]){
      SchedInfo.mlfq_tail[0] = p;
    }
  }
```

put_MLFQ 의 일부분이다. run_MLFQ 에서는 항상 현재 프로세스가 MLFQ 로 들어가야 하는 상황이지만, put_MLFQ 에서는 현재 프로세스가 다른 프로세스를 MLFQ 로 넣어주는 상황이다. <br>
이때, 현재 프로세스가 first priority 의 head 에 있다면, first priority 의 head 에 생성되는 thread 를 넣어주면 안되기 때문에 (MLFQ 에서는 현재 프로세스가 switch 되기 전까지 항상 각 queue의 head 에 있어야 한다.)  그 경우에는 현재 프로세스의 next 로 넣어 준다.

```
 else{
    p->mlfq_next = 0;
    SchedInfo.mlfq_head[0] = p;
    SchedInfo.mlfq_tail[0] = p;
  }
```

그렇지 않다면 일반 프로세스와 마찬가지로 first priority 의 head 에 생성되는 thread 를 넣어준다.

```
  p->mlfq = 0;
  p->cpu_portion = 0;
  p-> time_quantum = 0;
  p-> time_allotment = 0;
```

마지막으로 PCB의 mlfq 정보 field 를 update 해준다.<br>
Scheduler 에서 MLFQ 안의 프로세스 / 스레드 를 선택하는 것은 일반 프로세스만 있는 MLFQ 와 동일한 방법으로 한다. 이전 과제 wiki 를 참조 바란다.<br>
MLFQ 로 schedule 되고 있던 thread 가 종료될 때는 두가지 경우로 나뉜다. <br><br>
* 우선 thread_exit 을 호출 하여 정상적으로 종료 되면 일반 프로세스의 종료와 동일하게 처리해 준다. 이 부분도 이전 과제 wiki 를 참조 바란다.<br><br>
* 나머지 한 경우는 thread가 정상 종료되지 않을 때, 즉 exit, kill, exec 등으로 인하여 다른 thread 가 종료시키는 경우가 있다. 이 경우에는 MLFQ 를 다르게 다뤄주어야 한다.

```
(In exit)
if(SchedInfo.mlfq_head[curproc->mlfq] == curproc){ 
   SchedInfo.mlfq_head[curproc->mlfq] = curproc->mlfq_next;
   if(SchedInfo.mlfq_tail[curproc->mlfq] == curproc){
      SchedInfo.mlfq_tail[curproc->mlfq] = 0;
   }
}
```

위 코드는 MLFQ 내부의 일반 프로세스가 exit system call 을 받았을 때 MLFQ 에서 그 프로세스를 빼는 부분이다. MLFQ 에서 현재 프로세스는 항상 각 queue 의 head 에 위치 하기 때문에 위와같이 MLFQ 에서 뺄 수 있었다. 강제로 종료될 thread 도 head 에 있다면, 위의 방법대로 MLFQ 에서 뺄 수 있다.

```
else{   
  acquire(&ptable.lock);
  for(before = ptable.proc; 
			before < &ptable.proc[NPROC]; before++){
     if(before->mlfq_next == curproc){
       break;
     }
  }
  release(&ptable.lock);
  before->mlfq_next = curproc->mlfq_next;
  if(SchedInfo.mlfq_tail[curproc->mlfq] == curproc){
      SchedInfo.mlfq_tail[curproc->mlfq] = before;
  }
  curproc->mlfq_next = 0;
}
```

반면 강제로 종료될 thread 가 각 queue의 head 에 있지 않을 수도 있다. 이때는 ptable 을 돌며 MLFQ 에서 종료될 thread 의 이전 프로세스 / 스레드 를 찾아 종료될 thread 의 next 와 연결해주고 MLFQ 에서 뺀다.<br>
위 두 코드는 exit 과 thread_clear 에서 확인 할 수 있다.

##### thread_clear
Wait 과 exec 에서 thread family 의 자원들을 모두 정리 해야 할 때 사용한다. 각 thread 를 exit 하고 join 하는 부분을 적절히 조합 하여 만들었다.

```
for(thread = ptable.proc; 
		thread < &ptable.proc[NPROC]; thread++){
   if(thread->pid != pid || thread->tid == tid){
      continue;
   }
```

우선 ptable 을 돌며 정리 할 thread 가 있는지 확인한다.

```
if(thread->state != ZOMBIE){
  for(fd = 0; fd < NOFILE; fd++){
     if(thread->ofile[fd]){
	   (... update fd reference)
  }
  begin_op();
  iput(thread->cwd);
  (... update inode reference)

  acquire(&SchedInfo.lock);
  (... update scheduler info)
  release(&SchedInfo.lock);
}
```

thread_exit 에서 처럼 file reference 와 scheduler 정보를 update 한다. 이부분은 exit 에서도 수행되기 때문에 exec에서 호출 했을때만 수행된다.

```
    kfree(thread->kstack);
    thread->kstack = 0;
    thread->pid = 0;
    thread->parent = 0;
    thread->name[0] = 0;
    thread->killed = 0;
    thread->state = UNUSED;
    thread->p_sz = 0;
    thread->tid = 0;
    thread->sz = 0;
    thread->pgdir = 0;
    thread->stack_num = 0;
    thread->p_stack_num = 0;
    acquire(&ptable.lock);
  }
  release(&ptable.lock);
```

thread_join 처럼 각종 PCB field data 를 초기화 시켜준다. thread_join 과 다른 점은 메모리 영역을 해제시키지 않는다는 점인데, 그 이유는 이 함수를 호출하는 wait 이나 exec 에서 해제시켜주기 때문이다.

```
for(i = 0; i<64; i++){
  curproc->free_stack[i] = 0;
  curproc->p_free_stack[i] = &(curproc->free_stack[i]);
}
curproc->stack_num = 0;
curproc->p_stack_num = &(curproc->stack_num);
curproc->p_sz = &(curproc->sz);
curproc->tid = 0;
return parent;
```

마지막으로 호출 한 스레드의 스레드 관련 정보를 없애준다. 즉, 일반 프로세스 처럼 만들어주는 부분이다.<br>
thread clear 의 return 값은 main thread 의 parent 프로세스를 가리키는 포인터인데, exec 에서 exec 이 실행되는 프로세스의 부모 프로세스를 원래 main thread 였던 프로세스의 부모 프로세스로 설정해야 일반적인 exec 호출 처럼 종료 이후 wait 에서 정리 될 수 있기 때문에 전달한다.

## Test case
여러번의 test 를 통해 구현이 제대로 되었는지 확인해 보았다. 몇가지의 결과의 스크린 샷을 올려본다.
<img width="904" alt="test1" src="https://user-images.githubusercontent.com/52916418/93012844-65f01880-f5de-11ea-8fe1-f1c645e7ab45.png">
<img width="929" alt="test2" src="https://user-images.githubusercontent.com/52916418/93012846-68527280-f5de-11ea-902d-2e0bd703bbee.png">
* 우선 기본적으로 주어진 test case 를 사용해보았다.  0번 racing test 부터 13번 stride test 까지 문제없이 실행 되는 것을 확인하였다.
* 1번 basic test 에서 숫자가 순서대로 출력되지 않는것으로 확인 되었는데, 이것의 이유를 알아내기 위해 scheduler 에서 선택되는 프로세스/스레드를 확인해 보았다. (cprintf 를 사용하여 매번 선택되는 프로세스의 pid, tid 를 확인하였다.) 그러나 스케줄링의 결과는 10개의 thread 가 한번씩 번갈아가며 잘 실행되는것으로 확인 되었는데 숫자가 순서대로 출력되지 않는 이유는 정확하지는 않지만 각 tick 에서 cache memory 나 TLB 등의 레지스터 상태에 따라 처리하는 instruction 의 개수가 다르기 때문이라고 생각한다.
* 2개의 exit test 에서는 main thread 에서 exit 이 호출 되던지 자식 thread 에서 호출 되던지 상관없이 모든 family threads 가 종료되는것을 확인하였다.
* thread 에서의 fork와 exec 호출도 문제없이 실행 되었다.
* sbrk test 에서는 요청하는 메모리의 크기를 1000, 6000, 10000 등으로 다양하게 해 보았는데 모두 아무 문제 없이 실행 되었다.
* kill, pipe, sleep test 도 문제없이 성공 하였다.
* stride test 에서는 10% share 를 요구한 thread family가 2% share 를 요구한 thread family 보다 4.5 배정도 많이 수행 되었다. 정확히 5배는 아니지만, 근접하게 수행되었다.

<img width="285" alt="Corner test" src="https://user-images.githubusercontent.com/52916418/93012849-77392500-f5de-11ea-8184-bf12a548b946.png">  

* Thread 에서 thread 가 만들어지는 경우 잘 수행되는지 확인하기 위해 main thread에서 10개의 thread 를 만들고, 만들어진 10개의 thread 들이 각각 5개의 thread 를 만들어 보았다. 출력된 데이터는 각 thread 별로 다르게 주었다. <br>
(처음 만들어진 10개의 thread: 0, 10, 20, 30 .... 90,   10개의 thread 가 만드는 5개의 thread : 1의자리가 0, 1, 2, 3, 4)<br>
마지막의 num 은 main thread 를 제외한 각 thread 가 0부터 1 씩 더하여 main thread 에서 출력한 값이다. 총 60개의 thread 가 만들어지므로 60이 잘 출력되었다.

<img width="320" alt="MLFQ test" src="https://user-images.githubusercontent.com/52916418/93012863-92a43000-f5de-11ea-9e81-a554d96a51f5.png">  

* test_thread2 의 stride test 를 조금 수정하여 MLFQ test 를 하여 보았다.
* 두 프로세스가 각각 10개의 thread 를 만들기 때문에 MLFQ 에는 총 22개의 thread 가 들어가게 되는데 결과를 보면 두 family threads가 비슷한 정도로 수행 한 것으로 보아  잘 실행 된것으로 보인다.

<img width="240" alt="scheduler test" src="https://user-images.githubusercontent.com/52916418/93012874-9df75b80-f5de-11ea-81fe-de0c9bddd457.png">  

*  test_thread2 의 stride test 를 조금 수정하여 MLFQ 와 stride 를 함께 동작시켜 보았다. MLFQ scheduler 는 총 20%의 점유율을 갖기 때문에 10% 점유율을 갖는 thread family 보다 2배정도 더 실행 된 것을 확인 하였다.


#### Note
* Exit 의 연동이 가장 어려웠다. 그 전까지는 종료되는 프로세스가 직접 exit 을 호출하고, 자기 자신만 종료하면 되었기 때문에 단순했는데, family thread 가 있는 프로세스가 exit 을 호출 하면 다른 프로세스 들을 종료 시켜야 하기 때문에 여러 프로세스의 종료를 반복 해서 한다는 부분이 생각하기 어려웠다.<br>
또한 다른 프로세스를 종료 시켰을 때 그 자원들을 어떻게 없애주어야 할지에 대해 많이 고민 하였고, thread clear 함수를 만드는 것으로 해결 하였다. <br>

* Fork 와 Exec 을 구현하며 메모리 영역을 복사하거나 해제 하는 부분에서 오류가 여러번 발생 하였었는데, 메모리를 다룰 때는 정확한 영역을 지정하는것이 중요하다고 배우는 계기가 되었다.

* Milestone 2 step 1 에서 thread stack 의 위치를 메모리 영역의 가장 높은 부분으로 바꾸었는데, 이 design 이 sbrk를 구현하며 heap 과 thread stack이 섞이지 않아 sbrk 를 쉽게 구현 할 수 있었다.

* Pipe 구현과 inode 의 reference 를 update 하는 부분에서 file system 관련 지식이 부족하였기 때문에 오류가 발생 했을 때 고치기 어려웠고, 여전히 오류 이유를 정확하게 파악하지 못하였는데, 수업과 차후 공부를 통해 보완하겠다.

* Scheduler 와의 연동에서 stride scheduler 와의 연동은 비교적 쉬웠지만, MLFQ scheduler 와의 연동은 상당히 복잡했는데, MLFQ 에서 자신이 아닌 다른 thread 를 넣거나 빼야 하기 때문이었다. 특히 exit 과 thread_clear 의 MLFQ 에서 스레드를 제거할 때 이전 스레드와 다음 스레드를 연결 하는 부분에서 실수가 많아 디버깅에 시간이 오래 걸렸다.

* 이번 과제를 하며 발견하게 된 부분인데, MLFQ 에 매우 많은 수의 프로세스(50개 정도)를 넣게 되면 아주 적은 확률로 (100번에 1번쯤) MLFQ 에서 프로세스가 잘 빠지지 않아 page fault 가 발생한다. 스케줄러 자체에 문제가 있는것으로 보이므로 스케줄러 자체를 차후에 수정해야 할 필요가 있어보인다.

* MLFQ 를 구현 할 때 변경사항과의 호환성을 고려하지 않고 구현한 결과 ptable 을 여러번 순회 하게 되었다. 그것 때문에 scheduler 의 성능이 많이 떨어질 것으로 예상된다. 이 것을 통해 호환성을 고려하며 프로그램을 만들어야 한다는 것을 배우게 되었다.

* 또한 구현에 급급했기 때문에 lock 을 없애는 방법이라던지 더 좋은 알고리즘 등은 생각하지 못하였다. Lock 을 넓게 잡기도 하고, 여러번 잡기도 하여 비효율적으로 보이기 때문에 차후 보완이 필요할것 같다.
