# MLFQ and Stride scheduling
#### Programming Project with xv6
<br>

xv6의 scheduler를 만들기 위해서 stride scheduling과 MLFQ scheduling을 이용한다.
기본적인 scheduler 는 stride scheduler이고, 프로세스가 run_MLFQ() system call을 하면 그 프로세스는 MLFQ scheduling 방식으로 schedule 해준다.

### Stride scheduling
stride scheduler 는 전체 티켓 개수를 프로세스 마다 갖고 있는 티켓 개수로 나누어 프로세스의 stride를 정하고, 그 stride를 이용하여 걸어간 거리를 구해 pass 로 기억한다. 전체 프로세스 중 pass 가 가장 작은 프로세스를 선택하면 프로세스가 원하는 만큼의 cpu 점유를 할 수 있게 된다. 
* 프로세스가 cpu 점유율을 주장하기 위해 *cpu_share()* system call을 사용한다. *cpu_share()* system call 을 사용하면, 프로세스가 주장한 점유율을 기록해주기 위해 proc struct 에 cpu_portion이라는 field 를 하나 새로 만들어 저장한다. *cpu_share()* system call을 사용하지 않은 프로세스들의 cpu_portion은 0을 넣어 따로 cpu 점유율을 주장하지 않았다는것을 표현해준다. 
* Exception handling for *cpu_share()* : 프로세스가 cpu의 점유율을 주장할 때 프로세스들이 총 주장한 점유율이 20%가 넘으면 exception handling을 해주어야 한다. 그 상황에서 예외 처리를 해주는 방법은 몇가지가 있다. 
 - 1) 새로 cpu 점유율을 주장하려는 프로세스에게 cpu 점유율을 받을 수 없다고 알려주고 계속 진행한다. 이후 처리를 유저에게 맡기는 방법이다.
 - 2) cpu 점유율을 할당 받지 못한 프로세스를 모아두었다가 *cpu_share()*를 할 수 있는 상황이 되면 그때 적절한 프로세스를 뽑아 cpu 점유율을 할당한다. 적절한 프로세스를 뽑는 방법에도 몇가지가 있다.
     +2-1)  먼저 cpu 점유율을 주장한 프로세스에게 주장한 만큼 cpu 점유율을 할당할 수 있을때가 되면 (*cpu_share()* system call을 하여 cpu 점유율을 받은 프로세스들이 종료가 되었을 때) 그때 cpu 점유율을 할당해준다. 이 방법은 queue를 사용하여 점유율 할당을 받지못한 프로세스 들을 저장하면 구현할 수 있을것이다.
     +2-2) 또 다른 방법은 *cpu_share()* 를 호출한 프로세스가 종료될때마다 할당해 줄 수 있는 cpu 점유율 이하의 cpu 점유율을 주장하는 프로세스에게 cpu 점유율을 할당해준다. 이 방법은 점유율 할당을 받지 못한 프로세스들을 배열에 저장한 후 *cpu_share()*를 호출 했던 프로세스가 종료될 때 마다 탐색하여 할당할 수 있는 점유율 이하인 점유율 중 최대 점유율을 할당할 수 있는 프로세스를 선택한다. (maximum of under possible share)
     +2-3)  이 방법들은 공정성과 효율성에 대한 trade off 가 있다. 추후 구현을 통해 어떤 방법이 최선인지 비교할것이다.
* stride scheduling의 핵심은 프로세스 별 stride와 각 프로세스의 현재 pass를 구하는것이다. 프로세스 들의 stride 는 (프로세스의 ticket 수)/(전체 ticket 수) 로 구하면 된다. 이를 위해서 전체 ticket 수와 프로세스 별 ticket 수를 정해야 하는데, ticket의 개수를 integer number 가 아니라 floating number 로 구하면 stride의 계산과 cpu의 점유율이 정확하게 할당되지 않을것으로 예상된다.<br>그러므로 ticket 의 수는 integer number로 한다. ticket의 수를 integer number 로 하려면 *cpu_share()* system call 을 하는 프로세스중 가장 작은 점유율을 주장하는 프로세스의 점유율이 전체의 **a * 10E(-i)** (a는 정수) 배 이고,  
*cpu_share()* system call 을 하지 않는 프로세스의 개수가 **n**개 일때,<br>
전체 ticket의 수를 **10E(i) * n** 개로 하면  *cpu_share()* system call 을 한 프로세스 에게는 a * n 개의 ticket,  *cpu_share()* system call 하지 않은 프로세스 들에게는 (10E(i) -a -b -c ...) *n 개의 ticket 을 주면 된다. (a,b,c.....는  *cpu_share()* system call 을 한 프로세스들의 점유율)<br>
이후 MLFQ 에게 20%를 할당하기 위해 MLFQ 가 존재할때는 전체 티켓을 **10E(i) * n * 5** 개로 하고, MLFQ에게 10E(i) * n 개의 티켓을 주고, 나머지 티켓은 비율에 따라 배분하면 된다.
* stride 는 프로세스의 cpu 점유 비율이 바뀔때 마다 update 해주어야 되는데, 새 프로세스가 생성되는 fork 후, 프로세스가 종료되는 exit 후, *cpu_share()* system call과 *run_MLFQ()* system call을 할때 update 해야 한다. 이때 update 를 하는 각 데이터의 위치는, 프로세스 별 pass 는 **proc struct**에 필드를 추가하여 저장하고, 전체 ticket수를 기억하기 위한 i 와 n 은 scheduler 의 stack을 이용하여 local 변수로 저장한다.

### MLFQ scheduling
*  MLFQ scheduling은 3단계의 priority queue를 만든 후 프로세스를 가장 priority가 높은 queue부터 각 queue별 time quantum 동안 실행시키고, time quantum 이 끝나면 다음 priority queue로 낮추어 총 turnaround time을 줄이는 scheduling 방법이다.
* 우선, 기본 scheduler인 stride scheduler와 연동이 되야 하는데, MLFQ 의 CPU 점유율은 고정적으로 20%로 한다. 이것을 위해서 MLFQ 알고리즘을 사용하는 프로세스들의 ticket 의 총 합이 전체의 20% 라 생각하고, MLFQ 의 pass 를 scheduler 의 local variable 로 따로 저장해준다. 그렇게되면 stride scheduling으로 관리되고 있는 프로세스 처럼 stride 와 pass 을 구할 수 있기 때문에 이것을 이용하여 MLFQ 를 실행시킨다. 즉, MLFQ 의 pass 가 가장 작을때마다 MLFQ 로 관리하는 프로세스를 처리하는 코드 를 실행하는것이다. 물론 MLFQ 로 관리되는 프로세스가 없으면 MLFQ 의 ticket 을 0으로 한다. 
* MLFQ 에는 3개의 priority queue가 필요하다. 이 priority queue들은 scheduler stack의 local variable 로 저장한다.
* 프로세스가 *run_MLFQ()* system call을 호출하면, 그 프로세스의 ticket 을 0 으로 만들고, MLFQ 의 first priority queue에 넣어준다. MLFQ 의 어떤 priority queue 에 있는지 확인하기 위해 proc struct 에 priority field 를 만들고 그 field에 priority level 을 저장한다. MLFQ 에 들어가지 않은 process에게는 0을 저장하여 MLFQ 에 들어가지 않았다는것을 표현한다.
* 각 queue에서는 round robin 방식 scheduling이 진행된다. round robin 방식의 time quantum 은 queue 마다 다른데, xv6의 timer interrupt 가 발생하는 간격인 10ms(tick)을 기준으로 정한다.<br>
time quantum을 정하는 방법은 크게 3가지가 있는데, priority 가 가장 높은 queue 부터 가장 낮은 queue까지 time quantum 이 점점 길어지고, 짧아지고, 아니면 모두 같은 3가지 경우가 있다. <br>
현재 예상으로는 이미 시간을 많이 써 앞으로 남은 시간이 많을것으로 예상되는 낮은 priority의 프로세스를 오랜시간 실행하고, 보다 일찍 끝날것 같은 프로세스를 짧은 시간 사용하면 어느정도 response time 과 starvation을 방지 할 수 있을것이라 예상된다.<br>
하지만 실제 구현시 세가지 방법을 다 구현하여 비교해 보도록 할것이다. <br>
  - 일단 첫번째로는 first priority :20ms, second priority: 40ms, third priority: 60ms 로 하려 한다.(이유는 뒤에 설명)
* MLFQ는 스스로 cpu 점유를 포기하는, 즉 yield()나 io를 호출하는 프로세스들은 계속 같은 수준의 priority를 유지시킨다. 그것을 악용해 cpu 점유 시간을 늘리는 프로세스들이 있을 수 있는데, 이것을 방지하기 위해 time allotment 를 제한하여 같은 queue에서 총 cpu 점유 시간을 제한한다. time allotment 를 다 사용한 프로세스는 하위 priority queue로 보낸다. time allotment는 낮은 priority의 starvation을 방지하기 위해 있는것이므로 priority boosting 과 연계하여 생각한다. <bs>
우선, first priority :20 * 5 = 100ms, second priority: 40 * 2 = 80ms, third priority: infinite로 한다. (이유 뒤에 설명)
  - time allotment 를 구하기 위해서는 실제 cpu의 점유 시간을 측정해야 하는데, 이것은 cpu 점유를 시작할때 uptime system call을 사용하여 현재 tick 을 구하고, cpu를 포기 할때 tick 을 구하여 그 차이를 proc struct 에 저장하여 실제 점유시간을 저장한다.
* priority 가 낮은 process 들은 priority 가 높은 process 가 너무 높으면 실행되지 않는 starvation 현상이 일어 날 수 있다. 이것을 방지하기 위해 일정시간마다 priority를 높히는 priority boosting 을 시행한다. priority boosting 은 전체 cpu 의 일정 시간마다 
실행되어야 하므로 boosting 간 시간 간격을 저장하는 공간이 필요하다. 이 정보는 scheduler 의 stack 을 이용하여 저장한다. 
  - 우선 boosting time 은 1000ms 로 한다.
* time quantum, time allotment, boosting time 을 위처럼 정한 이유는 response time 과 관계가 있다. 프로그램이 자유롭게 동작하고 있다고 느끼는 시간은 1 second 라 한다.[관련 자료](https://www.nngroup.com/articles/response-times-3-important-limits/). <br>MLFQ 의 점유율 은 20% 이므로 MLFQ 프로세스만을 기준으로 봤을 때 10ms 만큼 cpu를 쓰기 위해서는 40 ms 를 기다려야 한다. 즉 response time은 5배의 시간으로 구해야 하는것이다. <br>이것을 고려하여 time allotment와 boosting time, 그리고 그것에 적당한 time quantum 을 구한것이다. 어떤 프로세스가 time allotment 를 다 사용하며 third priority queue에 오더라도 third priority queue의 response time 은 5 * (100+80) = 900ms 로 1초가 되지 않는다. 또, 1초마다 boosting 을 하여 아무리 starvation이 일어나도 response time이 1초에서 크게 벗어나지 않도록 한다.
