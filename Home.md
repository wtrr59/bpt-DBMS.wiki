## 1. Possible Call Path of the Insert/Delete Operation
---------------------------------------------------------------------------------------

### Insert의 경우 Call Path 분기점은 다음과 같다.
  

  **1. 동일한 값이 존재하는가?**

>- ‘find’ 함수를 통해 입력 받은 값과 같은 Key 값을 포함하고 있는 리프 노드를 찾는다.
>- 리프 노드가 존재하면 트리를 그대로 반환하고, 트리가 존재하며 리프 노드에 레코드가 없을 경우 ‘make_record’ 함수를 통해 새로운 >레코드를 생성 후 적절한 위치를 찾아 레코드를 삽입한다.  


  **2. 트리가 비어있는 상태인가?**

>- 트리가 비었다면 ‘start_new_tree’ 함수를 통해 새로운 루트 노드를 만들고 레코드를 삽입한다. 
>- 트리에 값이 존재한다면 ‘find_leaf’ 함수를 통해 Key값을 기준으로 리프 노드를 탐색하여 레코드를 삽입한다. 


  **3. 리프 노드 / 부모 노드에 대해 Split을 수행해야 하는가?**

>- 전체Key 의 개수가 2d (=Order)와 일치한다면 리프 노드는 Split을 수행해야한다. 
>- 따라서, Insert를 호출할 때 리프 노드의 Key의 개수가 Order-1개 일 경우  Split을 수행하게 되며 부모 노드에 또 다른 Key 값을 추가하게 된다. 
>- 만약 새로운 Key를 추가할 시 Key의 개수가 Order와 같아진다면 부모 노드 또한 Split을 수행하게 되며 이것을 Root 노드 까지 반복적으로 확인하게 된다.
>- Split을 수행할 필요가 없다면, 새로운 인터널 노드를 생성하거나 기존의 인터널 노드에 Key값과 포인터를 추가한다.
  
  
### Delete의 경우 Call Path 의 분기점은 다음과 같다.

  **1. 입력 받은 값이 레코드에 존재하는가?**

>- ‘find’ 와 ‘find_leaf’ 함수를 통해 key 값과 일치하는 레코드와 리프 노드를 찾아 존재할 경우 ‘delete_entry’ 함수를 호출하여 삭제를 한다.
>- 존재하지 않을 경우 트리를 그대로 반환한다.

 **2. 삭제 후 노드를 유지할 최소한의 Key의 개수를 가지고 있는가?**

>- 레코드를 삭제하게 될 경우 리프 노드의 레코드 개수가 최소한의 개수 d를 만족하는지 확인 해야한다. 
>- 또한 Merge가 발생할 경우 부모 노드의 Key의 개수 또한 줄어 들기 때문에 부모 노드 또한 최소한의 개수를 가지고 있는지 확인을 해야한다. 
>- 최소한의 개수를 만족할 경우 트리를 그대로 반환하며 만족하지 못할 경우 인접 노드와 병합할지 재분배를 할지 결정해야한다.

 **3. 인접 노드와 합쳐야 하는가? 분배 받아야 하는가?**

>- 최소한의 개수를 유지하지 못하는 n 노드의 Key의 개수가 d ~ 2d 사이의 수를 유지하기 위해 병합을 해야할지, 인접 노드(주어진 코드는 왼쪽)로 부터 받아와야 할지 결정해야한다. 
>- 인접한 두 노드의 Key 의 총합이 2d를 넘어선다면 분배를 받고 2d보다 적다면 병합을 하게된다. 
>- 또한, 병합을 하게 될 경우 부모 노드의 Key의 수가 줄기 때문에 부모 노드 또한 최소한의 개수를 만족하는지 확인하게 된다.

## 2. Detail flow of the structure modification (split, merge)
---------------------------------------------------------------------------------------

트리의 구조는 Split 과 Merge가 발생할 때 마다 변한다.

`1. 리프노드 Split의 발생`

* ``Split``은 Key를 입력하는 당시에 리프 노드의 레코드 수가Order-1 개 일 경우 발생하게 된다. 
‘insert_into_leaf_after_splitting’ 함수를 호출하여 해당 노드의 레코드들을 반으로 나눈 후,
‘insert_into_parent’함수를 호출해 부모 노드로 올라가 새로운 포인터와 Key값을 설정한다.

`1-1. 부모 노드 생성`

* 이때 부모 노드가 존재하지 않을 경우 ‘insert_into_new_root’ 함수를 호출해 새로운 부모 노드를 생성한다.

`1-2. 부모 노드 수정 `

* 부모 노드가 존재하며 Key의 개수가 Order-1 보다 적다면 ‘insert_into_node’ 새로운 Key값과 포인터를 지정 해주고 트리를 반환한다.

`1-3. 부모 노드 Split의 발생`

* 반면에, 부모 노드가 존재하며 현재 노드의 Split 발생으로 인해 새로운 Key를 추가하려 할 때 부모 노드 또한 Key의 개수가 Order-1개 일 경우 새로운 Split이 발생하게된다. 따라서 ‘insert_into_node_after_splitting’ 함수를 통해 Split을 수행하고 또 다시 해당 노드의 부모 노드로 올라가 새로운 Key 값과 포인터를 지정해주게 된다.

>리프 노드의 Split 발생 이후 1-3으로 흘러갔다면 1-3에서 빠져나와 1-1 또는 1-2로 흐름이 흘러갈 때까지 즉, 더 이상 부모 노드에 Split이 발생하지 않을 때 까지 1-3을 반복한다.

`1. 리프 노드의 Merge 수행`

* `Merge`는 Key값을 입력 받아 레코드가 지워진 후 리프 노드의 레코드 수가 최소한의 수 d(Order-1) 보다 적으며, 인접 노드와 수를 합하였을 때 2d보다 작은 경우 Merge을 수행한다. ‘coalesce_nodes’ 함수 호출

`2. 재분배 수행`

* 만약 현재 노드의 Key 개수가 최소한의 수보다 적으며 인접 노드와 수를 합하였을 때 2d와 같거나 크다면 ‘redistribute_nodes’ 함수를 호출해 수가 많은 쪽으로부터 분배를 받아 d ~ 2d사이의 수를 유지한다.

`1-1. 부모 노드 Key값 제거 `

* Merge를 수행하면 부모 노드 또한 Key값이 감소하여 최소한의 수를 넘는지 확인해야한다. ‘delete_entry’ 함수를 통하여 부모 노드에서 Key값을 제거하게 된다.

`1-1-1. 부모 노드가 뿌리 노드일 경우`

* 만약 1-1에서Key값이 제거된 노드가 뿌리 노드이며 다른Key값이 여전히 존재한다면 그냥 트리를 반환 하지만, 더 이상 Key값이 존재하지 않는다면 제일 왼쪽 포인터의 노드를 뿌리 노드로 삼아 트리를 유지한다. 그러나 뿌리 노드이면서 리프 노드라면 더 이상 트리가 존재 하지 않으므로 NULL값을 반환한다. ‘adjust_root

`1-1-2. 부모 노드가 최소한의 수를 만족`

* 1-1 이후 부모 노드의 Key의 개수가 최소한의 수를 넘었을 경우 그대로 트리를 반환하여 루프는 종료된다.

`1-1-3. 부모 노드의 병합 또는 재분배`

* 만약 최소한의 수를 넘지 못했을 경우 또 다시 부모 노드와 그 인접 노드를 병합할지 재분배 할지 결정해야한다.

> Delete 도 Insert와 마찬가지로 리프 노드에서 Merge가 발생하면 부모 노드의 Key 개수가 줄어들어 부모 노드도 병합을 할지 재분배를 할지 나뉘게 된다. 1-1-3에서 병합으로 흐름이 흘러가게 되면 마찬가지로 최소한의 수를 만족하여 트리를 반환하거나 재분배가 발생 또는 뿌리 노드까지 병합이 발생하여 1-1-1의 세가지 결과 중 하나로 흘러가게 되어 끝이 날 것이다.

## 3. (Naïve) designs or required changes for building on-disk b+ tree
---------------------------------------------------------------------------------------
### (1) Design of File Manager Layer

 **Page Structure**

    Page_header - 루트 페이지 오프셋, 프리 페이지 오프셋, 페이지 수 등 페이지 관리 역할
    Page_free - 새로운 페이지 생성 시 파일 내 빈 페이지를 할당하며 없을 시 추가로 생성
    Page_node - 실제 key 값과 value를 관리하며 Union을 통해 Leaf와 Internal을 구분

 **Record Structure**

    * Fixed Length Variable
      Key(int64) + Value(char[120]) = 레코드당 총 128Byte 크기
    
    * Sorted
      Key값을 기준으로 항상 정렬된 상태를 유지
    
    * Packed
      Fragmentation이 발생하지 않도록 빈공간을 남기지 않으며 Delete시 한칸 씩 이동하여 Packed 상태를 유지

 **File I/O API**

    pread() 및 pwrite() 와 같은 저수준 파일 입출력 함수를 사용해서 I/O를 구현
    fdatasync() 함수를 사용하여 버퍼의 데이터가 완전히 저장될 때 까지 기다리도록 구현
    Page Structure 별로 API함수 구현

### (2) Design of Buffer Layer

 **Buffer Structure**

    Buffer에 table_id, page_num를 저장하여 인덱스 레이어에서 요청한 페이지 식별
    인덱스 레이어에서 요청한 페이지를 읽어와 버퍼에 할당하고 페이지의 포인터만 인덱스 레이어에 반환 - Buffer_read_page
    페이지 사용이 끝난 후 Pin Count 및 Dirty 수정 - Buffer_put_page

    * Whatp 변수 추가 - int
      항목을 추가하여 요청한 페이지에 맞게 FIle API를 호출 및 포인터 반환할 수 있도록 구현

    * Array 구조
     사용자가 입력한 버퍼사이즈에 맞게 배열을 동적할당
     LRU Policy에 따라 next, prev에 버퍼의 인덱스를 저장하여 LRU list를 논리적으로 유지하며 버퍼 내부의 순서 변경은 없음
     
 **Another Global Variable**

    *Table_list - int Array
    Open_table 함수로 파일을 불러오면 tid를 부여하고 Table_list[tid]에 파일 디스크립터를 저장

    *LRU_start - int
    LRU_list의 제일 앞 버퍼 인덱스를 저장하여 LRU_list 갱신 시에 바로 추가할 수 있도록 구현

    *LRU_end - int
    LRU_list의 제일 뒤 버퍼 인덱스를 저장하여 버퍼 교체가 필요해질 시에 바로 교체 할 수 있도록 구현

### (3) Design of Index Layer

 **Indexing**

    사용자로부터 받은 Key, Value 값을 한 쌍으로 인덱싱을 한 B+ Tree 구조로 데이터를 저장한다.
    실제 Value들은 말단 페이지인 Leaf 노드에서 관리하며 Internal 노드는 내부 Internal 및 Leaf 페이지의 오프셋을 관리
    Leaf 노드에서 바로 Record에 접근하는 Alternative 1 구조

  **B+ Tree Algorithm**

    Insert, Delete, Find 모두 사용자가 입력한 Key값을 기준으로 헤더페이지에 저장되어있는 루트페이지의 오프셋을
    가져와 트리를 서치하여 작업을 수행한다.
    * Insert
      페이지의 Key의 개수와 Order를 비교하여 같을 시 Split을 수행
      Split된 두 페이지 사이의 Key값과 두 페이지의 오프셋을 부모노드에 추가
      부모노드 또한 Key의 개수가 Order와 같을 시 Split을 수행
    * Delete - Delayed Merge & Partial Redistribution
      해당 Key값을 갖고있는 Record를 삭제
      해당 페이지 Key의 개수가 하나도 없을 경우 분기점이 발생 - (Merge 구조변화 O , Redistribution 구조변화 X)
      If (인접 페이지 Key의 개수 + 1 >= Order) -> Redistribution,  Else  ->  Merge
      일반적인 Redistribution은 트리의 구조변화는 없지만 빈번하게 발생해 I/O를 오히려 늘릴 수 있으므로
      Delayed Merge가 발생하는 순간 분기점이 갈리도록 디자인
    * Find
      Key값과 일치하는 Record를 불러와 Value를 반환

### (4) Single Thread Join Operation


 **query parsing**

    우선적으로 쿼리에서 필요한 정보를 빼올 필요가 있다. '&' 를 기준으로 쿼리 파트를 나누어서 table id와 column 값을 파싱한다.

 **query optimizing**

    쿼리의 순서에 따라(먼저 연산된 결과에 따라) 소요시간이 달라지므로 가장 최적의 순서를 찾아내야한다.
  연산의 결과가 가장 낮은 쿼리를 먼저 수행해야하므로 확률이 높은 테이블 사이즈 합이 가장 낮은 쿼리를 먼저 수행하도록 했다.

 **query order**

    옵티마이징을 적용한 후 파이프 라이닝을 적용하기 쉽도록 다음 쿼리의 테이블 아이디가 하나라도 이전 쿼리의 결과에 포함되도록 쿼리의 순서를 맞추고 조인을 시작한다.
 **join**

    조인 연산에는 여러가지 기법이 있지만 메모리가 풍부할 때 가장 유용한 Hash Join을 사용했다.
    먼저 비교하려는 column의 value를 해쉬 테이블의 Key 값으로 설정하고 해쉬테이블의 Value는 해당 value의 row number로 저장한다.
    그 후 비교하려는 다른 테이블의 column value를 해쉬 테이블에 입력해 O(m+n)의 시간복잡도로 조인 연산을 수행한다.

 

### (5) Transaction  

**Flow of Transaction**  

    1. begin_tx()를 호출하여 하나의 트랜잭션을 할당받는다.
    2. find() 및 update()를 호출할 경우 버퍼 매니저로부터 해당 페이지를 불러들여야 하는데 여기서 쓰레드 동기화 문제가 발생한다.

        같은 페이지를 동시에 불러들이려는 쓰레드 동기화 문제를 해결하기위해 버퍼 전체에 Latch를 잡고 해당 페이지를 불러들인다.
        그 후 같은 페이지에 대한 동시 접근을 피하기 위해 해당 페이지에 대한 Latch를 잡고 버퍼 전체 Latch를 풀어준다.  
    
    3. 페이지 Latch과정 이후에 Lock Hash Table을 들어가 Lock Object를 추가해주는 과정을 거치게된다.  

        그러나 Lock Object를 Table ID와 Page ID 두 가지로 구분하여 Hash Table에 링크드 리스트로 연결하기 위해서는
        이중배열이 필요하다. 따라서 Hash Table의 총 크기를 버퍼 풀 크기만큼 할당하여 현재 버퍼 풀에 올라와 있는 페이지의 
        버퍼 인덱스에 대해서 Hash를 거칠 수 있도록 함으로 써 Page ID를 구분할 수 있게 하였고 각각의 Hash Table의 인덱스에
        최대 Table ID의 개수(10) 만큼 리스트를 유지하여 Table ID에 대해서도 Hash를 거칠 수 있게 하였다.

        Lock Object를 추가하기 전, Dead_Lock_Check() 함수를 호출하여 데드락을 판단하게된다.
        데드락 같은 경우, 경우의 수가 나뉘게 될 경우 복잡한 알고리즘을 구현해야 하지만 현재 락테이블을 기준으로
        waiting_lock -> trx_back_pointer -> waiting_lock 을 따라가는 직선형 알고리즘만 구현했다.
        만약  데드락이 확인 될 경우 abort() 함수를 호출하게된다. Abort의 경우 end_tx() 함수와 동일하지만
        기존의 update를 모두 무효화 시켜야하기 때문에 해당 트랜잭션에서 update를 거친 모든 버퍼에 대해 is_dirty를 false로
        수정하도록 구현했으며 데드락이 확인되기 전에 버퍼에 있던 페이지가 DB에 적용되지 않도록 update에만 한해서
        No Steal 정책을 적용하였다.

        그 후 Lock Object를 추가하는데 S, X에 따라 Call Path가 갈라진다.
        단, Wait를 하기 전에 페이지 Latch를 풀어주는건 동일하다.

        S일 경우 Lock Hash Table에 있는 last_X_mode를 Table_id로 해싱하여 Lock Object 링크드 리스트에서
        가장 마지막 X mode를 가진 Lock Object에 접근하여 자신을 깨우는데 쓸 Condition Variable을 저장하고 Wait를 호출한다.
        가장 마지막 X mode가 Null이라면 X모드가 없으므로 Lock Object를 추가하고 다음 단계로 넘어간다.
        
        X모드일 경우 리스트의 마지막에 Lock Object를 추가하고 바로 앞 Object에 Condition Variable을 저장한 뒤 Wait를 호출한다.
        만약 바로 앞 Object가 S모드이고, 그 Object 앞에 다른 S모드가 동시에 돌고있으며 다른 S모드 보다 일찍
        Commit이 되어 signal을 보내야 하는 상황이라면 그대로 진행하게 될 경우 S와 X가 동시에 돌아갈 수  있으므로
        X모드 앞의 S가 모두 없어질 때 까지 S모드는 자신이 가진 Condition Variable을 다른 S모드가 있으면 전달하는 방식으로 구현했다.

        단, 현재 프로젝트에서 Header Page 와 Internal Page에 대한 접근은 무조건 S mode 이므로 lock table과정은 거치지 않는다.

    4. Lock Hash Table에 Object를 추가했다면 자신의 차례를 기다리고 find 및 update 과정을 수행한다.
    5. Commit
             Commit을 위해 end_tx()를 호출하게되면 먼저 자신이 갖고 있는 Lock Object를 모두 돌아가면서 
             Object 구조체에 추가했던 buffer_index를 통해 버퍼 풀에 no_steal들을 false로 수정해주고
             Lock Hash Table의 Last X mode에 자신의 Object가 있으면 Null 값으로 바꿔준다.
             그리고 Lock Object의 mode를 COMMIT 모드로 바꿔주면서 다른 Object들이 더 이상 접근하지 않도록 구현했다.
             만약 Lock Object를 삭제하려 할 경우 Lock Hash Table Latch를 매번 잡아줘야하며 Lock Hash Table에 대한 오버헤드가
             더 커질 수 있으므로 유지하는 방식을 선택했으며 garbage collector는 구현하지 못했다.  
 
 **begin_tx()**

    전역변수로 tid_count를 선언하여 최신 트랜잭션 ID를 유지하며 begin이 호출될 때마다 mutex를 통해 
    Atomicity를 보장하여 트랜잭션 오브잭트를 최기화한다.  
    트랜잭션 리스트 또한 전역변수로 선언하여 항상 접근이 가능하도록 했다.
  `성공시 tid 반환 `

 **end_tx(int tid)**

    해당 트랜잭션이 갖고있는 모든 Lock Object에 대하여 Lock을 해제하며 last X mode, no_steal 등에 대하여 추가적인 처리를 해준다.

 **abort_trx(int tid)**

    Abort과정 전에 수행했던 모든 update를 무효로 돌려야 하므로 update를 했던 모든 버퍼 페이지의 dirty를 false로 바꿈으로 써
    Replacement Policy에 의해 DB에 write 되지 않도록 하였다.
    ( 또한 Abort 전에 LRU policy에 의해 DB에 적용되지 않도록 update에 한해 no steal 정책을 적용하였다.)

    그외의 모든 과정은 end_tx()와 동일하다.

  **add_lock_table(int tid, char mode, lock_t* lock_obj)**

    Lock Hash Table에 lock_obj를 추가하는 함수이다.
    S와 X에 따라 분기가 갈리며 리스트가 비었을 경우 그대로 실행하고 아닐 경우 데드락 체크를 하며 
    Wait전에 페이지 Latch를 해제하는 것은 동일하다.

    S모드일 경우 위에서 설명한 것과 같이 Last X Mode를 가진 Object에 자신을 깨워줄 Cond 를 저장하고
   가장 마지막 X모드가 끝이나면 다른 S들과 같이 수행하도록 구현했다.
   만약 Cond가 이미 존재할 경우 다른 S가 있다는 의미이며 같은 Cond 변수에 대해 Wait를 한다.

    X모드일 경우 모든 Object가 자기 자신의 수행을 끝마쳐야 하므로 자기 자신 앞의 Object에 자신을 깨워줄 Cond 변수를 저장한다.
    그러나 S모드가 동시에 돌아갈 경우 자기 바로 앞의 S모드가 가장 마지막에 끝나 X모드를 깨워준다는 보장이 없으므로 S모드는
    Signal을 보내기 전에 자신 외의 S모드가 동작중인지 확인하고 만약 존재한다면 그 S모드에게 X를 깨워줄 Cond 변수를 전달하며
    가장 마지막에 남게되는 S가 X를 깨워주도록 구현하였다.

  **dead_lock_check(int tid, lock_t* wait_lock)**

    tid는 현재 트랜잭션 id이며 wait_lock은 현재 트랜잭션이 기다리고 있는 Lock Object이다.
    wait_lock 구조체에 저장되어 있는 자기 자신의 트랜잭션에 대한 back_pointer를 타고 들어가 그 트랜잭션이 기다리고 있는
    wait_lock 변수를 찾아간다.
   위의 과정을 반복하다가 트랜잭션의 ID가 tid와 같다면 dead_lock이 발생했다는 것을 의미한며 Abort를 수행한다.
   현재 알고리즘은 위에서 설명한 것 과 같이 여러개의 S모드가 수행 중일 때 가장 마지막에 끝나는 S모드가 무엇인지 알지 못하며
   X모드 바로 앞의 Object(S모드 또는 X모드)에 대해서만 데드락 체크를 한다는 한계가 있다.
   따라서 Graph 알고리즘을 통해 모든 경로에 대해 Check를 해야하지만 구현하지 못하였다.


  **update와 find**

   위의 함수들을 사용하여 최종적으로 해당 Key가 저장되있는 페이지를 얻고 Value를 수정 또는 반환한다.

### libbpt.a 가 제공하는 함수
```
Function.1 - int open_table(char* pathname)    
```
`데이터 파일 호출 성공시 table_id 반환, 실패 시 -1을 반환`

기존의 데이터 파일이 있다면 table_id를 할당해주고 table_list[table_id]에 파일 디스크립터를 저장하며 만약 파일이 존재하지 않는다면 새로운 파일을 생성하여 사용자가 바로 데이터베이스를 사용할 수 있도록 기본적인 헤더 페이지와 프리페이지를 할당하여 저장한다.


```
Function.2 - char* find(int table_id, int64_t key)
```
`성공시 Value값 반환 실패 시 NULL 반환 `

Key를 인자로 받아 레코드의 위치를 찾아서 레코드 내의 문자열 값을 반환한다.
최적인 알고리즘으론 바이너리 서치가 있다.


```
Function.3 - int insert(int table_id, int64_t key, char* value)    
```
`성공시 0 반환 실패시 -1 반환 `

트리의 레코드 형식은 Key+Value이며 Key 값을 통해서만 Value에 접근 할 수 있도록 되어있다.
기본적으로 레코드의 삽입을 위해서 find 함수 내에서 쓰인 함수들을 이용하여 접근 하였으며 위에서 설명한 여러 분기점에 대해 예외가 없도록 구현하였다. 전체적인 틀로 따지면 4가지 내부 함수가 주를 이룬다.
- Insert_into_leaf : 리프 노드에 레코드 추가
- Insert_into_leaf_after_splitting : 스플리팅 후 레코드 삽입 -> 이후 두 페이지를 구분하는 부모 노드의 키 값은 재귀적으로 처리
- Insert_into_node : 인터널 노드에 오프셋 추가
- Insert_into_node_after_splitting : 스플리팅 후 오프셋 삽입 -> 이후 두 페이지를 구분하는 부모 노드의 키 값은 재귀적으로 처리

Insert의 구현에서 핵심이 된 것은 바로 offset의 저장이다. 기존의 In-memory 방식의 경우 포인터를 사용하여 하나의 노드에서 부모노드, 자식노드, 인접노드 등 다양한 방향으로 쉽게 접근을 할 수 있었지만 On-disk 방식에서는 다른 페이지에 접근하기 위해서는 I/O가 요구되므로 어떻게 최소한의 I/O로 Insert를 구현해야 하는가가 주요 관건이었다.

추가적으로 Splitting 발생시 자식층에서 부모층으로 데이터를 넘겨주며 재귀적 호출이 발생하는 Insert_into_parent가 있다.



```
Function.4 - int delete(int table_id, int64_t key)
```
 `성공시 0 반환 실패시 -1 반환`

key를 인자로 받아 일치하는 리프노드와 레코드 값을 찾아서 삭제해주는 함수이다.
Delayed Merge 방식을 구현했기 때문에 페이지 내에 key값이 모두 지워져야만 해당 페이지는 프리페이지로 전환 된다.
Insert에 비해 Call Path가 적지만 구현에 있어서 가장 많은 변화가 일어났던 곳은 Delete 부분이다. 기존의 방식에서는 매번 인접 노드와 레코드 수를 합쳐 capacity를 측정 하였지만 On-disk 방식에서는 레코드가 없어질 때 까지 기다렸기 때문에 다양한 예외사항이 발생했다.


- 첫째, 리프 페이지에서의 merge는 불필요 해졌다. 하지만 인터널 페이지에서는 키의 개수보다 하나 많은 페이지 오프셋이 있기 때문에 리프 페이지가 모두 삭제 되어 인터널 페이지의 키 값이 모두 없어졌을 때도 오프셋이 하나 남게된다. 따라서 이 오프셋에 대한 Merge를 해줘야 했기 때문에 인터널 페이지에서만 Merge가 발생한다.


- 둘째, Merge를 할 경우 인접노드의 Key 개수가 늘어나게 되는데 이 순간에 (재분배가 없기 때문에) Key의 개수가 Order와 같아 질 수가 있다.  따라서 부분 적인 재분배 방식을 채택하여 Merge의 Call Path가 발생하는 순간 인접노드와의 Key 개수를 합하여 Order와 비교하였고 Order와 같아진다면 재분배를 하도록 했다.

```
Function.5 - int close_table(int table_id)
```
 `성공시 0 반환 실패시 -1 반환`

버퍼풀에서 table_id와 일치하는 버퍼들 중 Dirty 표시가 있는 버퍼들만 Write를 수행하고 해당 파일의 table_id를 버린다.

```
Function.6 - int init_db(int num_buf)
```
 `성공시 0 반환 실패시 -1 반환`

최초 실행시 사용자로 부터 버퍼 사이즈를 입력받아 버퍼풀을 동적할당 및 초기화한다.

```
Function.7 - int shutdown_db(void)
```
 `성공시 0 반환 실패시 -1 반환`

모든 Open되어있는 모든 테이블에 대해 close_table을 수행하고 버퍼 메모리를 해제시킨다.

```
Function.8 - int64_t join(const char *query)
```
 `성공시 해당 query의 key를 모두 더한 값을 반환`

query parsing -> query optimizing -> query order -> join 순으로 연산한다.