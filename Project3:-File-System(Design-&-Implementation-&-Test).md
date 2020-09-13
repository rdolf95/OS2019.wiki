## File System 
## Summary of implementation
1. xv6 기존 file은 1 level indirect block 까지 사용하고 의 최대 크기는 param.h 에 나와 있는 FSSIZE 로 1000 block 이다. 
2. 이것을 3 level indirect block 까지 사용하여 file 의 최대 크기를 40000 block 까지 늘렸다.
3. xv6 는 기존에 write 를 할 때 바로 disk 에 write 하기위해 시도한다.
4. sync() system call 을 구현하여 buffer 가 가득차거나 sync system call 을 호출하지 않는다면 disk 에 write 하지 않도록 하였다.

## Design and Implementation
### Milestone 1 : Expand the maximum size of a file
* 파일의 최대 크기를 늘리기 위해 기존의 1 - level indirect block 까지 사용하던 inode 를 3 - level indirect block 까지 사용 할 수 있도록 하였다.
* 가장 먼저 xv6 에 정의되어 있는 파일의 최대 크기를 바꾸어주었다. param.h 에 정의되어 있는 FSSIZE 를 변경한다.

```
#define FSSIZE       40000  // size of file system in blocks
```

* 기존 inode 에는 12 개의 direct block 포인터가 있고, 1개의 1 level indirect block 포인터가 있다.<br> 3 - level indirect block 까지 사용 하기 위해 10개 의 indirect block, 1-level, 2-level, 3-level indirect block 각각 하나 씩 사용한다.<br>
fs.h 에 정의되어 있는 NDIRECT (direct block 개수) 를 변경하고, 2 level , 3 level indirect 로 사용 할 수 있는 block 의 개수를 정의 해준다. (fs.h)

```
#define NDIRECT 10									//Direct
#define NINDIRECT (BSIZE / sizeof(uint))				//1 level
#define NNINDIRECT NINDIRECT*NINDIRECT				//2 level
#define NNNINDIRECT  NINDIRECT*NINDIRECT*NINDIRECT	//3 level
```

* On disk inode 와 on memory inode 의 addrs 도 변경된 값에 맞게 바꿔준다.

```
uint addrs[NDIRECT+3];
```

* 새로운 data block 을 할당하는 것은 fs.c 의 bmap 함수에서 실행된다. <br>기존 1 level indirect block 까지 사용 할 수 있도록 구현되어 있다.

* Multi level indirect block 을 사용하기 위해서는 각 level 의 block 이 각 level 에서 몇번째 block 인지 정확히 계산 해야 한다. 
	* (2 - level indirection block 번호) = (first level block number) * (한 block 당 포인터 수 = NINDIRECT) + (second level block number)
		* (first level block number) =  (2 - level indirection block 번호) / (한 block 당 포인터 수 = NINDIRECT) 
		*  (second level block number) =  (2 - level indirection block 번호) % (한 block 당 포인터 수 = NINDIRECT) 
	* (3 - level indirection block 번호 = bn) = (1-lev-bn) * (NINDIRECT * NINDIRECT)+ (2-lev-bn) * (NINDIRECT) + (3-lev-bn)
		* (1-lev-bn) =  (bn) / (NINDIRECT * NINDIRECT) 
		* (2-lev-bn) = ((bn) % (NINDIRECT * NINDIRECT) ) / (NINDIRECT)
		* (3-lev-bn) = (bn) % (NINDIRECT)

* bmap 으로 요구하는 block 의 번호가 direct block 들 과 1 level indirect block 들 의 합보다 크고, 2 level indirect block 으로 할당 할 수 있는 번호면 2 level indirect block 을 사용한다.

```
else if((bn -= NINDIRECT) < NNINDIRECT){     //Two level
```

* 만약 2 level indirect block 을 사용하는 포인터에 block 이 할당되어 있지 않다면 block 을 할당한다.

```
if((addr = ip->addrs[NDIRECT+1]) == 0)
    ip->addrs[NDIRECT+1] = addr = balloc(ip->dev); 
```

* 2 level indirect block 에서 첫번째 level 의 block data 를 읽은 후 원하는 번호의 block 이 존재 할 두번째 level 의 block 을 찾고, 만약 그 block 이 할당되어 있지 않다면 할당해준다.

```
bp = bread(ip->dev, addr);
a = (uint*)bp->data;
if((addr = a[bn / NINDIRECT]) == 0){
  a[bn / NINDIRECT] = addr = balloc(ip->dev);
  log_write(bp);
}
```

* 두번째 block 도 마찬가지로 block data 를 읽은 후 원하는 data block 이 존재 할 block number 를 찾고, 그 block 이 할당되어 있지 않다면 할당해준다.

```
bp2 = bread(ip->dev, addr);
b = (uint*)bp2->data;
  if((addr = b[bn % NINDIRECT]) == 0){
    b[bn % NINDIRECT] = addr = balloc(ip->dev);
    log_write(bp2);
  }
```

* data block 을 찾았으니 각 buffer 를 해제해주고 data block 의 주소를 반환한다.

```
 brelse(bp2);
 brelse(bp);
 return addr;
```

* 3 - level 에서도 2 level 과 유사한 방법으로 원하는 block 을 반환한다.

```
else if((bn -= NNINDIRECT) < NNNINDIRECT){    //Three level
    //cprintf("three level indirect bn: %d\n",bn);
    if((addr = ip->addrs[NDIRECT+2]) == 0)
      ip->addrs[NDIRECT+2] = addr = balloc(ip->dev);
    
    bp = bread(ip->dev, addr);
    a = (uint*)bp->data;
    if((addr = a[bn/(NINDIRECT*NINDIRECT)]) == 0){
      a[bn/(NINDIRECT*NINDIRECT)] = addr = balloc(ip->dev);
      log_write(bp);
    }

    bp2 = bread(ip->dev, addr);
    b = (uint*)bp2->data;
    if((addr = b[(bn%(NINDIRECT*NINDIRECT))/NINDIRECT]) == 0){
      b[(bn%(NINDIRECT*NINDIRECT))/NINDIRECT] 
			= addr = balloc(ip->dev);
      log_write(bp2);
    }

    bp3 = bread(ip->dev, addr);
    c = (uint*)bp3->data;
    if((addr = c[bn%NINDIRECT]) == 0){
      c[bn%NINDIRECT] = addr = balloc (ip->dev);
      log_write(bp3);
    }
    brelse(bp3);
    brelse(bp2);
    brelse(bp);
    return addr;
  }
```

* Multi level indirected block 은 inode 를 없앨 때도 관리 해주어야 한다. itrunc 함수에서 다룬다.

* Direct block 과 1 level indirected block 은 기존의 방법 대로 free 해준다. 코드는 생략 한다.
* 2 level direct block 은 첫번째 level 의 block 의 데이터를 읽고 for 문을 이용하여 각 두번째 level 의 block 의 데이터를 읽는다. (a[j])

```
 if(ip->addrs[NDIRECT+1]){
    bp = bread(ip->dev, ip->addrs[NDIRECT+1]);
    a = (uint*)bp->data;
    for(j = 0; j < NINDIRECT; j++){
      if(a[j]){ 
        bp2 = bread(ip->dev, a[j]);
        b = (uint*)bp2->data;
```

* 두번째 level 의 block 도 for 문을 이용하여 데이터 block 들을 읽는다.([bk]) 읽은 데이터 block 을 free 해준다. 

```
for(k = 0; k < NINDIRECT; k++){
  if(b[k]){
  bfree(ip->dev, b[k]);
  }
}
brelse(bp2);
```

* 그후 두번째 level 의 block 과 첫번째 level 의 block 을 차례대로 free 해준다.
```
     bfree(ip->dev, a[j]);
   }
}
brelse(bp);    
bfree(ip->dev, ip->addrs[NDIRECT+1]);
ip->addrs[NDIRECT+1] = 0;
```

* 3 level indirected block 도 비슷한 방법으로 free 해준다.

```
if(ip->addrs[NDIRECT+2]){
  bp = bread(ip->dev, ip->addrs[NDIRECT+2]);
  a = (uint*)bp->data;
  for(j = 0; j < NINDIRECT; j++){
    if(a[j]){
      bp2 = bread(ip->dev, a[j]);
      b = (uint*)bp2->data;
      for(k = 0; k < NINDIRECT; k++){
        if(b[k]){
          bp3 = bread(ip->dev, b[k]);
          c = (uint*)bp3->data;
          for(l = 0; l<NINDIRECT; l++){
            if(c[l]){
              bfree(ip->dev,c[l]);
            }
          }
          brelse(bp3);
          bfree(ip->dev, b[k]);
        }
      }
      brelse(bp2);
      bfree(ip->dev, a[j]);
    }
  }
  brelse(bp);
  bfree(ip->dev, ip->addrs[NDIRECT+2]);
  ip->addrs[NDIRECT+2] = 0;
}
```

* 위와 같은 bmap 과 itrunc 의 수정을 통해 file 대용량의 파일을 올바르게 생성하고, 읽고, 제거 할 수 있었다. (파일을 읽는것은 bmap 을 이용하므로 다른 수정은 하지 않았다.)

### Milestone 2 : Implement the sync system call
* 기존 xv6 는 write 를 할 때 항상 디스크에 write 하려시도 한다. 매번 디스크에 write 하는것은 성능 면에서 비효율적이기 때문에 sync system call 을 구현하여 sync 를 호출하거나, buffer 가 꽉 차서 비워야 할 때만 디스크에 write 할 수 있도록 하였다.
* 기존에 disk 로 write 하는 것은 end_op 함수 에서 실행한다. <br> log.outstanding 이 0 일때, 즉 다른 file system 관련 system call 을 수행 하고 있는 프로세스가 없을 때 항상 commit 을 한다.

* sync 함수를 구현 하였다. log 를 다뤄야 하기 때문에 log.lock 을 획득하고, 다른 프로세스가 file system call 을 새로 시작 할 수 없도록 log.commiting 을 1 로 만들어준다.

```
acquire(&log.lock); 
log.committing = 1;
```

* sync 가 시작 되었더라도 아직 file system 관련 system call 을 하고 있는 프로세스가 있을 수 있다. commit 과 동시에 log 를 작성하는 등의 작동은 버그를 만들어 낼 수 있으므로 다른 file system 관련 system call 이 종료 될 때까지 sleep 하며 대기한다.

```
while(log.outstanding != 0){
  sleep(&log, &log.lock);
}
```

* sync 를 하는 프로세스만 file system 관련 system call 을 수행 하게 되었다면 log lock 을 해제하고 commit 을 수행한다.

```
release(&log.lock);
commit();
```

* commit 종료 후 log.committing 을 0 으로 바꾸고 begin_op 에서 대기 하고 있을 수 있는 프로세스를 wakeup 으로 깨워준 후 종료 한다.

```
acquire(&log.lock);
log.committing = 0;
wakeup(&log);
release(&log.lock);
```

* sync 를 구현 한 후에는 end_op 에서 commit 을 실행 하지 않게 된다. end_op 에서는 file system 관련 system call 을 하고 있는 프로세스의 개수를 줄여주고, 버퍼가 가득 찼는지 확인해주어야 한다.

* end_op 에서 commit 을 수행 하지 않기 때문에 sync 에서 log.commiting 을 1 로 설정 한 후 다른 프로세스에서 end_op 가 호출 될 수 있다. 이러한 behavior 가 문제 없기 때문에 기존에 log.commiting 이 1 일때 end_op 에서 오류를 발생 시키는 부분을 없애준다.

```
acquire(&log.lock);
log.outstanding -= 1;

// deleted
// if(log.committing)
//   panic("log.committing");
```

* end_op 에서 버퍼가 가득 차있을 때는 sync 를 호출하여 commit 을 실행 시키도록 해야 한다. 그러므로 버퍼가 가득 차 있는지 확인 하고, commit 의도를 표시한다.

```
if(log.lh.n + (log.outstanding+2)*MAXOPBLOCKS > LOGSIZE){
  do_commit = 1;
  log.committing = 1;
```

* commit 의도가 없다면 begin_op 에서 대기 하고 있을 수 있는 프로세스를 wakeup 해준다.

```
else {
  if(log.committing == 0){
    wakeup(&log);
  }
}
release(&log.lock);
```

* 버퍼가 가득 차 있다면 sync 를 호출해 commit 을 수행 할 수 있도록 한다.

```
if(do_commit){
  sync();
}
```

* 현재 log 의 개수를 파악 할 수 있는 get_log_num system call 을 위해 get_log_num 함수를 구현 하였다.

```
int get_log_num
{
  int log_num;
  acquire(&log.lock);
  log_num = log.lh.n;
  release(&log.lock);
  return log_num;
}
```

###### Solved problems
* Milestone 1 : 
	* Create a large file 
	* Read a large file correctly 
	* Stress test (Deletion correctness) 
* Milestone 2 :
	* Write on buffer cache 
	* Make data durable by sync call 
	* Stress test (Exceed log space) 

## Test case
* Milestone 1 는 주어진 test case로, Milestone 2는 test case 를 만들어 test 를 해보았다.

* Milestone 1 test 는 16 MB  의 파일을 생성하고, 읽고, 지웠다가 다시 만드는 (stress test) 를 진행한다.
<img width="600" alt="hugefile 0" src="https://user-images.githubusercontent.com/52916418/93012951-4b6a6f00-f5df-11ea-9603-4e7da7153531.png">
<img width="600" alt="hugefile 1" src="https://user-images.githubusercontent.com/52916418/93012955-4e655f80-f5df-11ea-96d4-c29975303a1f.png">

* Create, read, stress test 모두 문제 없이 실행 되었고, ls 로 확인해보면 16 MB 의 huge file 이 생성된것을 확인 할 수 있다.<br><br>

* Sync 가 잘 동작하는지 확인하기 위해 test case 를 만들어 보았다.
* 우선 write 후 sync 를 호출하여 파일이 잘 만들어지는지 확인해보았다.

```
#define BLOCK_NUM (2 * 1024 * 1)
...
char *path = (argc > 1) ? argv[1] : "syncfile";
...
printf(1, "synctest starting\n");
const int sz = sizeof(data);
for (i = 0; i < sz; i++) {
    data[i] = '1';
}
printf(1, "1. write and sync test\n");
fd = open(path, O_CREATE | O_RDWR);
if ((r = write(fd, data, sizeof(data))) != sizeof(data)){
  printf(1, "write returned %d : failed\n", r);
  exit();
}

sync();

printf(1, "write and sync done\n");
for(i = 10; i>=0; i--){
  printf(1, "FILE will be closed in %d\n",i);
  sleep(30);
}
close(fd);
exit();
```

<br><br>
<img width="797" alt="sync test" src="https://user-images.githubusercontent.com/52916418/93012990-8f5d7400-f5df-11ea-9395-3675dbed6151.png">
* write 후 sync 를 호출 하면 강제로 종료 시켜도 sync file 이 잘 생성되어 있는것을 확인 할 수 있다.
<br><br>
* 이번엔 sync 를 호출하지 않아 보았다.

```
...(이전 test 와 동일)
char *path = (argc > 1) ? argv[1] : "non_syncfile";
...
printf(1, "1. write and not sync test\n");
...
printf(1, "1. write and notsync test\n");
fd = open(path, O_CREATE | O_RDWR);
if ((r = write(fd, data, sizeof(data))) != sizeof(data)){
  printf(1, "write returned %d : failed\n", r);
  exit();
}
  
// sync();		// sync 를 하지 않음
 
printf(1, "write and not sync done\n");
...(이전 test 와 동일
```

<br><br>
<img width="766" alt="non sync test" src="https://user-images.githubusercontent.com/52916418/93013000-a603cb00-f5df-11ea-8ff9-3d670180f327.png"> 
* Sync 를 하지 않고 강제로 종료시키면 파일이 생성되지 않는것을 확인 하였다.
<br><br>
* 다음으로는 sync 를 하지 않더라도 버퍼가 가득 차면 자동적으로 sync 가 되는지 test 해 보았다.

* 버퍼가 가득 찰 수 있도록 1과 알파벳 소문자들을 차례대로 write 한 후 sync 를 호출 하지 않고 강제종료 하였다.

```
... (이전 sync test code 사용 (파일을 만드는것을 보장 하기 위해))
printf(1, "2. write and not sync test\n");
for(j = 0; j<26; j++){
  for (i = 0; i < sz; i++) {
    data[i] = 'a' + j;
  }
  if ((r = write(fd, data, sizeof(data))) != sizeof(data)){
    printf(1, "write returned %d : failed\n", r);
    exit();
  }
}
// sync();
printf(1, "write and not sync done\n");
i = get_log_num();
printf(1, "log_num : %d\n", i);


for(i = 10; i>=0; i--){
  printf(1, "FILE will be closed in %d\n",i);
  sleep(30);
}
close(fd);
exit();
```

<img width="708" alt="stress non sync" src="https://user-images.githubusercontent.com/52916418/93013010-b9169b00-f5df-11ea-8356-76172c5f5094.png">
<img width="1199" alt="stress test non sync cat" src="https://user-images.githubusercontent.com/52916418/93013014-bd42b880-f5df-11ea-8b68-ec619a77c8e9.png">


* get_log_num 을 통해 일이 종료되기 전 log 가 남아 있는것을 확인 하였고, 강제 종료 후 재부팅 하여 파일을 열어보면 1과 a ~ p 까지는 버퍼가 가득 차 자동으로 sync 가 된 반면 q ~ z 는 버퍼에 남아 있는 상태로 종료되어 파일에 저장되지 않은 것을 확인 하였다.<br><br>

* 비교를 위해 위 테스트에서 마지막에 sync 를 호출 하여 보았다.

```
sync();
printf(1, "write and sync done\n");
```

<img width="807" alt="stress test sync" src="https://user-images.githubusercontent.com/52916418/93013032-d9465a00-f5df-11ea-9e7c-72678cb3c47e.png">
<img width="1199" alt="stress test sync cat" src="https://user-images.githubusercontent.com/52916418/93013034-da778700-f5df-11ea-9fc3-5eede580d42a.png">
  
(write and **not** sync test 의 **not**은 실수로 수정을 안했습니다. sync test가 맞습니다.)

* get_log_num 으로 반환되는 수가 0 으로 log 가 모두 sync 된 것을 확인하였다. 강제 종료 후 재부팅 하여 파일을 열어보면 1과 a ~ z 가 모두 파일에 잘 저장 되어 있는것을 확인 할 수 있었다.<br><br>

* test 들을 통해 용량이 큰 파일을 만들고, 읽고, 지우는 것과 sync 를 했을 때 안 했을 때의 차이, buffer 가 가득 찼을 때 자동으로 sync 가 되는 것의 여부를 test 하여 문제 없이 실행 되는 것을 확인하였다.

### Note
* 스크린샷에는 없지만, sync 를 구현하지 않고, Milestone 1 만 구현을 했을 때 Milestone 1 의 test case 를 실행해 보았다.<br> 
sync 를 구현 하고 실행 했을 때와 비교해보면 write 가 return 하는 속도를 육안으로 판별 할 수 있을 정도로 성능 차이가 꽤 나는것을 확인 하였다. <br>
Buffer 에 모아 sync 하는 것이 성능에 얼마나 영향이 주는지 실제로 느낄 수 있었다.

* 처음 파일을 create 할 때 첫부분과 뒷 부분의 속도를 비교 해보면 첫 부분이 더 빠른것을 확인 할 수 있었다. 그 이유는 뒷 부분을 저장 할 수록 indirection level 이 많아지기 때문에 disk 에 write 할 정보가 많아지는 것이라고 판단된다.

* 프로젝트를 진행 하며 파일 시스템에 대해 이전보다 훨씬 더 정확하게 이해 하는 계기가 되었고, 파일 시스템이 프로그램 전체 성능에 얼마나 큰 영향을 미칠 수 있는지 생각해보는 기회가 되었다.
<br><br><br><br><br>


PS. 조교님들 한학기동안 정말 수고많으셨습니다. 많이 배웠습니다. 정말 감사합니다.
