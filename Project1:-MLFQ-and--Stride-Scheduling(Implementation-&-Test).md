## MLFQ and  Stride Scheduling
### How to use
1. 프로세스 들은 기본적으로  Stride scheduling  방식으로 수행된다
2. cpu_share() system call 을 호출하면 인자로 주어진 만큼의 CPU share 를 받을 수 있다.
	* 이 system call 로 할당 받을 수 있는 cpu 의 비율은 최대 20%이다.
4. run_MLFQ() system call 을 호출하면 호출한 프로세스는 MLFQ 방식으로 scheduling 된다.
5. MLFQ 로 진행중 cpu_share 를 호출하거나 cpu 의 일정 비율을 차지하고 있을 때 run_MLFQ 를 호출하면 이전의 scheduling 정보는 사라진다.


### Implementation
##### Stride scheduling
* SchedInfo 라는 구조체를 scheduler 의 stack에 만들어 scheduling 에 필요한 정보들을 저장하였다.

1. Stride scheduling 을 위한 변수 setting
	* **proc struct**
		* *cpu_portion* : cpu share 를 호출 한 프로세스들의 요청한 cpu 비율을 저장한다.
		* *pass* : 각 프로세스의 pass 를 저장한다.
	* **SchedInfo**
		* *non_syscall_num* : cpu share 를 호출 하지 않고, MLFQ 에도 들어가있지 않은 프로세스의 개수이다. 각 process 의 stride 를 구하는데 사용된다.
		* *total_cpu_share* : cpu share 를 호출 한 프로세스들의 점유율의 총 합이다. 최대 20% 이고, stride 를 계산하는데 사용된다.
		* *cosolvent* : cpu share 를 호출 한 프로세스들의 점유율의 곱이다. stride 를 계산하는데 사용된다.
		* *min_pass* : 매 scheduling 마다 minimum pass 를 저장한다. 새로 프로세스가 만들어질때 pass 를 비슷하게 맞춰주기 위해 사용한다.
	* **scheduler 의 local variable**
		* *sleeping_count* : default process 들중 sleeping 하고 있는 프로세스의 개수를 센다. stride 계산에 이용된다.
		* *min_pass_p* : pass 가 최소인 프로세스를 가리키게 된다.

2. Stride scheduling 방식으로 프로세스를 선택하는 과정
	* Stride 방식으로 scheduling 되고 있는 프로세스 들 중 pass 가 최소인 프로세스를 구하여야 한다. 
	* 비교를 하기 위해 첫번째로 runnable 인 프로세스를 하나 불러온다. 
	* 그와 동시에 stride 방식의 프로세스 들 중 sleeping state 인 프로세스들의 개수를 센다.

```
	for(p = ptable.proc; p< &ptable.proc[NPROC]; p++){
      if(p->state != RUNNABLE || p->mlfq >= 0){
        if(p->state == SLEEPING && p->mlfq <0 && p->cpu_portion <=0 ){
          sleeping_count++;
          }
            continue;
        }
        //first runnable process is selected
        min_pass_p = p;         
        break;
    }
```
* 그 후 pass 를 비교해 최소의 pass 를 갖는 프로세스를 구한다.
* 마찬가지로 동시에 sleeping state 인 프로세스들의 개수를 센다.

```
 	if(min_pass_p !=0){
      for(p = min_pass_p+1; p< &ptable.proc[NPROC]; p++){        
        if(p->state == SLEEPING && p->mlfq<0 && p->cpu_portion <=0){
          sleeping_count++;
        }
        if(min_pass_p->pass > p->pass && p->state == RUNNABLE && p->mlfq<0)
          min_pass_p = p;
        }
	}
```
	
* 구한 최소 pass 를 MLFQ 전체의 pass 와 비교한다. MLFQ 전체의 pass 는 MLFQ 내부의 프로세들이 실행될 때 마다 update 된다.
* 만약 min_pass_p 가 0 이라면 stride scheduling 되는 프로세스  중 실행 가능한 프로세스가 없다는 의미이므로 이 경우에도 MLFQ 를 확인한다.

```
 if(min_pass_p == 0 || 
        (min_pass_p->pass >= SchedInfo.mlfq_pass && SchedInfo.mlfq_num > 0)){  
	(update mlfq_pass)
	....
```
	
* MLFQ 전체의 pass가 최소가 아니라면 앞서 선택된 min_pass_p 를 실행해야 한다. Context switch 를 하기 전에 프로세스의 pass 를 update 해준다. 
* 프로세스의 stride 를 구하는 공식은 문서 [맨 뒤] (#stride_공식) 에 추가해 놓았다.

```
	// When cpu_share called process is selected
	else if(min_pass_p->cpu_portion !=0){
		SchedInfo.min_pass = min_pass_p -> pass
  		(update pass)
		...
	// When default(non system called) process is selected
	else {
	 	SchedInfo.min_pass = min_pass_p -> pass
		(update pass)
		...
```

* pass 까지 update 했으면 모든 준비가 완료되었다. Context switch를 해준다.

```
	c->proc = min_pass_p;
	switchuvm(min_pass_p);
	min_pass_p->state = RUNNING;
 	swtch(&(c->scheduler), min_pass_p->context);
```

* 주의할점은 모든 process 가 sleeping 상태 인 경우 선택된 프로세스가 없다. 그 경우에는 깨어난 프로세스를 찾을 때 까지 scheduling 을 처음부터 다시 반복한다.

```
	if(min_pass_p ==0){
		release(&ptable.lock);
		continue;
	}
```

##### MLFQ scheduling

1. MLFQ scheduling 을 위한 변수 setting
	* **proc struct**
		* *mlfq* : 프로세서의 mlfq  level 을 나타낸다. run_MLFQ() 를 호출 하지 않은 프로세스는 -1 을 저장한다.
		* *time_quantum* : 프로세서의 time quantum 중 얼마나 사용했는지를 저장한다.
		* *time_allotment* : 프로세서의 time allotment 중 얼마나 사용했는지를 저장한다.
		* *mlfq_next* : MLFQ queue 에서 다음 프로세서를 가르키는 주소를 저장한다.
	* **SchedInfo**
		* *mlfq_num* : MLFQ 내부의 프로세스 개수를 저장한다.
		* *mlfq_head* : MLFQ 각 queue의 첫번째 프로세스를 저장한다.		
		* *mlfq_tail* : MLFQ 각 queue의 마지막 프로세스를 저장한다.	
		* *boosting* : Boosting 을 위해 tick 수 를 저장한다.
	* **scheduler 의 local variable**
		* *sleeping_count* : default process 들중 sleeping 하고 있는 프로세스의 개수를 센다. stride 계산에 이용된다.


2. MLFQ scheduling 방식

 * MLFQ scheduling 방식으로 프로세스를 정렬 하기 위해 3개의 queue 를 사용한다.
 *  세 queue 의 time quantum 은 각각 1tick, 2 tick, 4 tick 이다.
 * time quantum 이 끝나지 않은 프로세스는 timer interrupt 를 만나도 다시 실행 시킨다.
 * level 0, level 1 queue 의 time allotment 는 각각 5 tick, 10 tick 이다.
 * Boosting 주기는 100 tick 이다.
 * MLFQ 에서 프로세스를 정렬 하는것은 time interrupt 를 만났을 때 혹은  cpu 를 스스로 포기하거나 sleep 상태가 될 때 정렬한다.
  * MLFQ 전체의 pass 는 여러 tick 동안 실행되는 경우 한번에 많은 걸음을 걷게 한다.

* 프로세스는 timer interrupt 를 만나면 결국 yield를 호출하게 된다. 
 * 그러므로 yield 에서 time quantum 과 time allotment 를 확인하여 정렬 해주면 된다.
 * MLFQ 는 linked list 로 관리한다. 
 * mlfq 가 timer interrupt 를 만나면 time quantum 과 time allotment 를 높힌다.

```
	if((mlfq_priority = p -> mlfq) >= 0 && SchedInfo.mlfq_num > 0){           
    mlfq_priority = p -> mlfq;
    time_quantum = ++(p -> time_quantum);
    time_allotment = ++(p -> time_allotment);
```

* Time allotment 가 끝나면 다음 queue의 head 로 보내고 mlfq level 과 time allotment 와 quantum 을 설정한다. ( ... 부분은 특정적인 경우를 위한 부분이어서 생략 하였습니다.)

```
	if(mlfq_priority != 2 && time_allotment >= (mlfq_priority+1)*5){
      SchedInfo.mlfq_head[mlfq_priority] = p->mlfq_next;
	(...)
	p->mlfq_next = SchedInfo.mlfq_head[mlfq_priority+1];  
          SchedInfo.mlfq_head[mlfq_priority+1] = p;
	(...)
	p-> mlfq++;
        p-> time_quantum =0;
        p-> time_allotment =0;
```

* Time quantum 이 끝나면 queue 의 tail 로 보낸다.

```
	else if (time_quantum >= mlfq_priority * 2){
      SchedInfo.mlfq_tail[mlfq_priority] -> mlfq_next = p;
      SchedInfo.mlfq_tail[mlfq_priority] = p;
      SchedInfo.mlfq_head[mlfq_priority] = p->mlfq_next;
      p-> time_quantum = 0;
      p-> mlfq_next = 0;
	} 
```

* Time quantum 과 Time allotment 가 남았을 때는 두가지로 나뉜다. Timer interrupt 를 만나 yield 가 호출 된 경우에는 계속 실행시킨다.

```
	else{
      if(p->test != 1){
        release(&SchedInfo.lock);
        release(&ptable.lock);
        return;
 	}
```

* System call 로 yield 가 호출되었을 때는 queue 의 tail 로 보내고 한번에 많이 갔던 pass 를 다시 줄여준다 (잠시 뒤 다시 설명)

```
	if(mlfq_priority != 0){
          SchedInfo.mlfq_pass -= SchedInfo.cosolvent * 
            (80 - SchedInfo.total_cpu_share) * 
              (2 * mlfq_priority - time_quantum);
        }
	SchedInfo.mlfq_tail[mlfq_priority] -> mlfq_next = p;
  SchedInfo.mlfq_tail[mlfq_priority] = p;
  SchedInfo.mlfq_head[mlfq_priority] = p->mlfq_next;
  p-> time_quantum = 0;
  p-> mlfq_next = 0;
```

* I/O 등으로 인해 프로세스가 sleep 을 호출 했을 때도 MLFQ 를 재 정렬 해야 한다. 
```
	if(mlfq_priority >= 0 && SchedInfo.mlfq_num > 0){ 
    p -> time_allotment ++;
    if(mlfq_priority != 2 && p->time_allotment >= (mlfq_priority+1)*5){
      SchedInfo.mlfq_head[mlfq_priority] = p->mlfq_next;
      (...)
        p->mlfq_next = SchedInfo.mlfq_head[mlfq_priority+1];                  
        SchedInfo.mlfq_head[mlfq_priority+1] = p;
      }
		(...)
      p-> mlfq++;
      p-> time_quantum =0;
      p-> time_allotment =0;
	}
```

*  그렇지 않을때는 queue 의 tail 로 보내고 한번에 많이 갔던 pass 를 다시 줄여준다 (잠시 뒤 다시 설명)

```
	else {
      if(mlfq_priority != 0){
        SchedInfo.mlfq_pass -= SchedInfo.cosolvent * 
          (80 - SchedInfo.total_cpu_share) * 
            (2 * mlfq_priority - p -> time_quantum +1);
        }
        SchedInfo.mlfq_tail[mlfq_priority] -> mlfq_next = p;
        SchedInfo.mlfq_tail[mlfq_priority] = p;
        SchedInfo.mlfq_head[mlfq_priority] = p->mlfq_next;
        p-> time_quantum = 0;
        p-> mlfq_next = 0;
 }
```

* 프로세스가 sleep 후 깨어날 때 pass 가 뒤쳐져 있을것이므로 비슷하게 pass 를 맞춰주기 위해 wakeup1 에서 현재 최소 pass 값으로 설정해준다.

```
	for(p = ptable.proc; p < &ptable.proc[NPROC]; p++)
    if(p->state == SLEEPING && p->chan == chan){
      p->state = RUNNABLE;
      p->pass = SchedInfo.min_pass;        
	}
```

* Boosting <br>
 * MLFQ 내부의 프로세스가 1tick 동안 실행되기 전 boosting count 를 하나씩 높혀준다. 그 후 yield 가 호출 되어 boosting count 를 확인하고 mlfq 가 100 tick 실행 되었을 때, boosting 을 해준다. Level 2 의 프로세스를 맨 앞으로, level 1 의 프로세스를 맨 뒤로 보낸다.

```
	if(SchedInfo.mlfq_head[2] != 0){    
      head = SchedInfo.mlfq_head[2];
      tail = SchedInfo.mlfq_tail[2];
    }
    for(i = 1; i >= 0; i--){
      if(SchedInfo.mlfq_head[i] != 0){    
        if(head !=0){
          tail->mlfq_next = SchedInfo.mlfq_head[i];
        }
        else{
          head = SchedInfo.mlfq_head[i];
        }
        tail = SchedInfo.mlfq_tail[i];
      }
	}
	(reset mlfq lev1, lev2, processes' mlfq data)
```

* Scheduler 에서 처리되는 부분
 * MLFQ level 0 의 head 부터 확인해나가며 queue 의 제일 앞 프로세스를 실행시킨다.
 * 동시에 확인한 프로세스가 RUNNABLE 상태가 아니라면 queue의 tail 로 보낸다.

```
	for(i = 0; i<3; i++){
            if((min_pass_p = SchedInfo.mlfq_head[i]) !=0){
              p = min_pass_p;
              do{
                if(p-> state != RUNNABLE){
                 (send process to tail)
                }
                else{
                  break;  
                }
              }while(p != min_pass_p);
```

* 실행 할 프로세스를 찾았다면 stride scheduler 와의 연계를 위해 mlfq 전체의 pass 를 변경 한다. [Pass를 구하는 공식](#stride_공식) 은 뒤쪽에 따로 추가해 놓았다.

#### 프로세스 생성
새로운 프로세스가 만들어지는 **fork()** 에서 scheduling 관련 정보를 update 해주었다. 

```
  acquire(&SchedInfo.lock);
  SchedInfo.non_syscall_num++;
  np->mlfq = -1;
  np->cpu_portion = 0;
  np->pass = SchedInfo.min_pass;
  release(&SchedInfo.lock);
```
프로세스 struct 의 mlfq 가 -1 이란것은 mlfq 안에 있지 않다는 것을 의미한다.
프로세스를 default 로 scheduling 될 수 있도록 설정해주는 부분이다.

#### 프로세스 종료
프로세스가 종료될 때 **exit()** 에서 종료되기 때문에 mlfq , cpu_share 를 호출 한 프로세스, default 로 동작하던 프로세스 따로 처리해 주었다.

* MLFQ 에 있던 프로세스 : 만약 MLFQ 의 프로세스가 아예 없어지게 되면 mlfq 전체의 pass 를 -1 로 하여 최소 pass 로 선택되지 않게 한다.

```
  if(curproc->mlfq >=0){
    if(--SchedInfo.mlfq_num == 0){
      SchedInfo.mlfq_pass = -1;
    }
    SchedInfo.mlfq_head[curproc->mlfq] = curproc->mlfq_next;
    if(SchedInfo.mlfq_tail[curproc->mlfq] == curproc){
      SchedInfo.mlfq_tail[curproc->mlfq] = 0;
    }
  }
```

* cpu_share 를 호출 한 프로세스

```
  else if(curproc->cpu_portion > 0){
    SchedInfo.cosolvent /= curproc->cpu_portion;
    SchedInfo.total_cpu_share -= curproc->cpu_portion;
  }
```

* default 프로세스 : default 프로세스의 개수만 update 해준다.

```
  else{                             
    SchedInfo.non_syscall_num--;
  }
```

##### cpu_share system call
* 요청한 cpu 소유지분을 제공한다. 소유지분이 양수고, 총 요구된 지분이 20% 이하라면 문제없이 제공한다.
```
	if(portion <=0){
      check = -1;
    }
    else if(SchedInfo.total_cpu_share + portion <=20){
      p->cpu_portion = portion;
      SchedInfo.total_cpu_share+=portion;
```

* mlfq 안에 있던 프로세스가 호출 했을 때는 mlfq 를 정렬 해주고 mlfq 에서 빠져나온다.
* mlfq 안에 프로세스가 하나도 없게되면 mlfq 전체의 pass 를 -1 로 설정한다.

```
	 else{         
        SchedInfo.head[p->mlfq] = p->next;
        if(SchedInfo.tail[p->mlfq] == p){
          SchedInfo.tail[p->mlfq] = 0;
        }
        p->mlfq = -1;
        p->time_quantum = 0;
        p->time_allotment = 0;
        if(--SchedInfo.mlfq_num ==0){
          SchedInfo.mlfq_pass = -1;
        }
      }
```

* 후에 stride를 구하기 위해 SchedInfo 의 cosolvent 를 update 한다.

```
 SchedInfo.cosolvent *= portion;
```

##### run_MLFQ()
프로세스를 MLFQ 방식으로 scheduling 하여 실행한다. 
* cpu 지분을 갖고 있던 프로세스는 cpu 지분을 해제한다.

```
 	if(p->cpu_portion !=0){     
      SchedInfo.cosolvent /= p->cpu_portion;
      SchedInfo.total_cpu_share -= p->cpu_portion;
    }
```

*  default 에 있던 프로세스는 default 였던 프로세스의 개수를 update 한다.

```
	SchedInfo.non_syscall_num--;
```

* 프로세스는 가장 처음에는 level 0 의 head 로 들어간다.
* 프로세스가 MLFQ 에 하나도 없을 때는 mlfq 의 틀을 만들어준다.

```
	if(SchedInfo.mlfq_head[0] == 0){       
      SchedInfo.mlfq_pass = SchedInfo.min_pass;
      SchedInfo.mlfq_head[0] = p;
      SchedInfo.mlfq_tail[0] = p;
    }
    else{
      p->mlfq_next = SchedInfo.mlfq_head[0];
      SchedInfo.mlfq_head[0] = p;
	}
```

* 프로세스의 mlfq data 를 초기화 해준다.

```
	p->mlfq = 0;
  p->cpu_portion = 0;
  p-> time_quantum = 0;
  p-> time_allotment = 0;
```

### Dev note
Stride scheduler 와 MLFQ scheduler 를 만들며 어려웠던 점들이 몇가지 있었다. 
* Stride scheduler 는 MLFQ scheduler 구현보다 비교적 수월했다.

1. 첫번째는 scheduler stack 에 대한 정보를 정확하게 알지 못해서 변수들을 어떻게 선언 해야 하는지가 고민 되었다. 기본적으로 local 변수로 설정하면 context switch 도중 stack 이 바뀌며 data를 저장 할 수 없다고 생각하였다. 그러나 scheduler 를 위한 stack 이 따로 있다는 것과 proc.c c 파일에서 ptable 이 전역변수처럼 선언이 되어 있는 것 에서 힌트를 얻어 SchedInfo 라는 struct 를 만들어 변수들을 저장 할 수 있었다.

2. 두번째는 stride scheduler 의  처음 설계 당시에는  각 프로세스에게 ticket 을 나누는 방법을  열심히 고민하였는데, 구현을 하다보니 전체 ticket 과 프로세스 ticket 을 각각 기억하고 있지 않아도 [stride 를 구하는 공식](#stride_공식) 을 사용 한다면 각 프로세스의 pass 를 update 할 수 있다는것을 알게되었다. <br><br>

* Stride scheduler 는 2번의 어려움 하나 정도 때문에 괜찮았지만, MLFQ scheduler 같은경우에는 설계가 덜 완성되었던 점도 있고, 중간중간 실수가 생기며 구현에 어려움이 많았다.

1. 우선 첫번째는 MLFQ 자체, 즉 queue 를 구현하는 것부터 어려움이 있었다. 처음 설계 당시에는 queue 를 배열로 만드는 방법을 생각하고 있었는데, 배열은 boosting 을 할 때 모든 프로세스를 관리하며 queue 를 다시 재정렬 해야하기 때문에 어려움이 있었다. 그래서 생각해낸 방법이 다음 프로세스의 proc struct 를 포인터로 연결한 linked list 를 구현하는 것이었다. <br><br>
2. Linked list 방법으로 boosting 에서의 어려움은 각 queue의 tail 에서 head 로 포인터를 바꾸기만 하면 되므로 해결되었다. 하지만, linked list 를 사용하면서 또 다른 어려움을 겪었는데, null pointer 와 관련된 것이다.  Linked list 를 사용하다 보니 queue의 tail 에서는 다음 list 로 향하는 포인터가 없고, queue가 비어있을 때는 head 가 null pointer 를 가리키고 있다. 이 부분을 다른 부분과 똑같이 다루면 null pointer 에서 접근을 하는 오류가 생기기 때문에 따로 다뤄주어야 했다. 그 이유 때문에 if else 문이 점점 늘어나게 되었고,  위의 구현에서 보듯, mlfq 의 코드가 복잡해지게 되었다.<br><br>
3. 세번째 어려웠던 점은 MLFQ 와 stride scheduler 를 연계 하는 부분에서 생겼다. Level 0 의 queue에서는 문제가 없지만, level 1 과 level 2 에서는 한번에 여러번 프로세스를 실행 시켜야 하기 때문에 stride에 몇번 실행하는지 횟수를 곱해서 pass 를 많이 늘려 주는 방식을 사용하였다. 그런데 프로세스가 I/O 등을 위해 CPU를 스스로 포기한다면 그 때는 늘어난 만큼의 pass 보다 적은 행동을 하기 때문에 MLFQ 전체가 조금 실행되는 문제가 있었다. 이것을 해결하기 위해 CPU 를 스스로 포기하는 프로세스 일 경우 pass 를 다시 줄여주는 방법을 사용하였다. 이 방법은 pass 를 늘리고 다시 줄이기 때문에 조금 비효율적으로 보이지만 전체적으로 보면 연산이 많은 scheduler 를 덜 사용하기 위한 방법이기 때문에 선택하였다. <br><br>
4. MLFQ 를 구현하면서 가장 오래 고민 하였던 문제가 생겼는데, sleep 에 관한 문제 였다. 프로세스가 I/O 대기나 sleep system call을 호출하였을 때 프로세스를 어떻게 처리할 것인가에 대한 문제이다. 처음 설계하면서 이 부분을 생각하지 못했기 때문에 그 전의 구현 방법들을 많이 수정해야 했다. <br>
처음에는 MLFQ 내부에서 sleeping state 인 프로세스 들은 queue 밖으로 빼서 관리 하려 했지만, xv6 wakeup1 함수의 특성상 한꺼번에 sleeping state 를 관리 하기 때문에 wake up 하며 queue 에 바로 넣기 어려워져 다른 방법을 찾게 되었다. <br>
두번째는 현재 사용하고 있는 방법인 queue 에 그대로 두는 방법이다. 이 방법은 MLFQ 에서 실행 할 프로세스를 찾을 때 runnable 인 프로세스를 찾을 때까지 queue 를 탐색해야 하므로 조금의 시간은 더 걸리지만, sleeping 상태에서 돌아 올 때 따로 handling 하지 않아도 된다는 장점이 있었다. <br><br>
5. Sched 를 호출하는 방법에는 yield 를 통한 방법과 sleep 을 통한 방법 두가지가 있었다. 그런데 yield 가 호출되는 방법에는 timer interrupt 로 인해 호출되는 것과, 유저가 직접 system call 로 호출 하는 방법 두가지가 있다. 이 두가지는 MLFQ 를 다룰 때 다르게 다뤄져야 하는데, system call 로 호출을 하면 실제로 CPU를 포기해야 하지만, timer interrupt 로 호출이 되면 time quantum 이 끝나지 않았을 때는 CPU를 포기 하면 안되었다. 이 두가지를 구분 해야 한다는 것에서 많은 고민을 하였다. 해결방법은 비교적 간단 했는데, proc sturct 에 필드 하나를 만들어 system call 인지 check 할 수 있도록 하였다.



###### stride_공식
* stride 를 구하기 위해서는 (전체 ticket) / (프로세스의 ticket) 으로 계산을 해야 하는데, 전체 ticket 을 고정하게 되면 나눗셈의 결과가 정수로 떨어지지 않기 때문에 floating point 의 특성상 계산 결과가 정확하지 않다. 프로세스의 ticket 과 전체 ticket 둘중 하나는 변화 해야 하는데, 전체 ticket 을 변화시키는 방법을 선택 하였다. <br>
* 그 계산을 위해 cpu share 의 비율을 각각 곱한 **cosolvent** 변수를 사용하였다.<br>
(ex. 한 프로세스는 cpu_share(a) 를 호출, 다른 프로세스는 cpu_share(b) 를 호출 하면 cosolvent = a * b)
* 또한 cpu_share 를 호출 한 프로세스들의 지분의 합을 저장하는 **total_cpu_share** 변수를 사용하였다. (total 로 줄여서 사용한다)
* 또, MLFQ도 호출하지 않고, CPU 지분도 요구하지 않은 default process 의 수를 **non_syscall_num** 변수에 저장하였다.<br> (num 으로 줄여서 사용한다)
* 전체 ticket 수 (large number)
	* MLFQ 내부에 프로세스가 없는 경우 : cosolvent * (100 - total)
	* MLFQ 애부에 프로세스가 있는 경우 : cosolvent * (80 - total) * 20
* 각 프로세스의 stride
	* MLFQ 내부에 프로세스가 없는 경우:
		* MLFQ 전체의 stride: -1
		* cpu_share(a) 호출 한 프로세스 : (cosolvent/a) *(100 - total)
		* default 프로세스 : cosolvent * [(100-total)/ {(100-total)/num}] = cosolvent * num
	* MLFQ 내부에 프로세스가 있는 경우:
		* MLFQ 전체의 stride: cosolvent * (80 - total) * 20 / 20 = cosolvent * (80 - total)
		* cpu_share(a) 호출 한 프로세스 : (cosolvent/a) *(80 - total) *20
		* default 프로세스 : cosolvent * [(80-total)/ {(80-total)/num}]  * 20= cosolvent * num * 20
	* cosolvent 는 a 의 배수이기 때문에 위의 stride 들은 모두 정수로 나누어 떨어진다.



### Analysis report
Test 1 : default, cpu_share 호출, run_mlfq 호출 인 프로세서 들을 2개씩 섞어 보았다.
![test1-3](https://user-images.githubusercontent.com/52916418/93012218-486c8000-f5d9-11ea-9007-218705219277.png)
![test1_c](https://user-images.githubusercontent.com/52916418/93012225-5a4e2300-f5d9-11ea-9e0c-ce234071fbc8.png)
<img width="350" alt="test1-2" src="https://user-images.githubusercontent.com/52916418/93012221-4c989d80-f5d9-11ea-968f-b2eb676ecb74.png">
<img width="350" alt="test1-1" src="https://user-images.githubusercontent.com/52916418/93012166-e744ac80-f5d8-11ea-9899-0667900f5421.png"><br>
예상대로 cpu_지분을 나눠 갖는다. run_mlfq 에서 각 level 을 구하는 프로세스는 system call을 많이 하여 비교적 조금 실행된 것으로 보인다.

Test 2 : default 에 있는 프로세서가 잘 작동하는지 보기위해 10개의 default 프로세서를 실행시켜보았다.
![test2](https://user-images.githubusercontent.com/52916418/93012295-2f180380-f5da-11ea-9eef-6dc8324299d9.png)
<img width="738" alt="스크린샷 2019-04-28 오전 3 08 24" src="https://user-images.githubusercontent.com/52916418/93012299-3a6b2f00-f5da-11ea-9c00-7d8e4f02a538.png">
예상대로 cpu 지분의 나머지 60% 를 10개로 나누어 실행된다.

Test 3 : mlfq를 yield 를 하는 프로세스와 yield 를 하지 않는 프로세스를 함께 실행 시켜 보았다.
![test3](https://user-images.githubusercontent.com/52916418/93012310-540c7680-f5da-11ea-88ea-c591e444fc78.png)
<img width="944" alt="스크린샷 2019-04-28 오전 3 11 55" src="https://user-images.githubusercontent.com/52916418/93012312-566ed080-f5da-11ea-8c79-bec7b844ffa9.png">
yield 를 호출 한 프로세스는 매우 적은 실행률을 보이는 것을 확인 할 수 있었다.

Test 4 : CPU share 를 호출하는 프로세스들을 실행 해 보았다. 총 cpu share 는 20% 가 넘게 설정 해보았다.
![test4](https://user-images.githubusercontent.com/52916418/93012320-6dadbe00-f5da-11ea-80cd-8e16e784cfce.png)
<img width="787" alt="스크린샷 2019-04-28 오전 3 13 41" src="https://user-images.githubusercontent.com/52916418/93012324-70a8ae80-f5da-11ea-858b-31f2da9f2ed9.png">
예상대로 cpu 지분을 요청한 만큼 나눠 갖고 20% 이상의 요청은 실패 하였다. default 프로세서가 없기 때문에 CPU 100 % 를 나눠 갖게 되었다. 그러나 요청한 지분의 비율은 유지 되었다.

Test 5 : MLFQ 에서 모든 프로세스 들이 yield 를 하도록 하여 실행 해 보았다.
![test5](https://user-images.githubusercontent.com/52916418/93012334-8322e800-f5da-11ea-90e8-86d5130c3503.png)
Test 6 : MLFQ 에서 모든 플로세스 들이 yield 를 하지 않도록 실행 해 보았다.
![test6](https://user-images.githubusercontent.com/52916418/93012335-84541500-f5da-11ea-9d6b-f97660282ea1.png)
<img width="810" alt="스크린샷 2019-04-28 오전 3 17 07" src="https://user-images.githubusercontent.com/52916418/93012337-8918c900-f5da-11ea-86e1-ca8d8b3e233e.png">
Yield 를 했을 때 성능이 많이 떨어지는 것을 확인 하였다. 너무 많은 context switch 가 일어나 그런것으로 보인다.

다음은 실제 측정에 사용된 결과값들의 스크린 샷 이다. <br>
test 1.  
<img width="587" alt="스크린샷 2019-04-28 오전 3 23 56" src="https://user-images.githubusercontent.com/52916418/93012347-a8175b00-f5da-11ea-854b-9470e9962da3.png">  <br>
test2.  
<img width="580" alt="test 2" src="https://user-images.githubusercontent.com/52916418/93012348-b5344a00-f5da-11ea-9b85-1a76ecf57092.png">  <br>
test3.  
<img width="580" alt="test-3" src="https://user-images.githubusercontent.com/52916418/93012355-c0877580-f5da-11ea-9115-3067d0a3090d.png">  <br>
test4.  
<img width="580" alt="test-4" src="https://user-images.githubusercontent.com/52916418/93012357-c2e9cf80-f5da-11ea-8b3f-82ed39cb48cb.png">  <br>
test5.  
<img width="580" alt="test_6" src="https://user-images.githubusercontent.com/52916418/93012386-eca2f680-f5da-11ea-9b9b-23762d56c9ab.png">  <br>
test6.  
<img width="580" alt="test 6" src="https://user-images.githubusercontent.com/52916418/93012387-ee6cba00-f5da-11ea-845a-02122db1819d.png">  <br>

 
Thank you for your effort! ^^





	
		
