
출처: codeit

`package com.javalec.calex;

import java.util.ArrayList;

public class ArrayListName {
    public static int getSurvivingIndex(int n, int k) {
        // 군사 배열리스트 생성
        ArrayList<Integer> soldiers = new ArrayList<>();
        // 시체 배열리스트 생성
        ArrayList<Integer> corpse = new ArrayList<>();
        for(int people = 1; people<=n; people++){
            soldiers.add(people);
        }
        
        //5번째 사람 죽이기 반복
        
        while(soldiers.size()>1){
            //자결시키기
            for(int soldiersIndex=1;soldiersIndex<=k-1;soldiersIndex++){
                soldiers.add(soldiers.get(0));
                soldiers.remove(0);
                
            }
            
            //시체 추가하기
            corpse.add(soldiers.get(0));
            soldiers.remove(0);
            n--;
        }
        
        //시체 나열
        for(Integer corpseIndex : corpse){
            System.out.println(corpseIndex + "번 군사가 죽습니다. ");
        }
        
        //김신장군의 살 수 있는 자리 리턴
        return soldiers.get(0);
    }

    public static void main(String[] args) {
        System.out.println("김신은 " + getSurvivingIndex(20, 5) + "번 자리에 서있으면 됩니다.");
    }
}`


`5번 군사가 죽습니다. 
10번 군사가 죽습니다. 
15번 군사가 죽습니다. 
20번 군사가 죽습니다. 
6번 군사가 죽습니다. 
12번 군사가 죽습니다. 
18번 군사가 죽습니다. 
4번 군사가 죽습니다. 
13번 군사가 죽습니다. 
1번 군사가 죽습니다. 
9번 군사가 죽습니다. 
19번 군사가 죽습니다. 
11번 군사가 죽습니다. 
3번 군사가 죽습니다. 
17번 군사가 죽습니다. 
16번 군사가 죽습니다. 
2번 군사가 죽습니다. 
8번 군사가 죽습니다. 
14번 군사가 죽습니다. 
김신은 7번 자리에 서있으면 됩니다.`


정리하자면,
군사 배열리스트 선언 >
while
배열리스트+ people번째값 > 맨앞 배열 삭제 * k
이후 '현재' 배열리스트의 첫번째 값 을 시체 배열리스트에 저장 > n-- >
for(Integer corpseIndex : corpse)로 출력 >
cf) for(A:B)는 b의 값을 a값으로 넣는 것
나머지 하나의 값만 남았으므로 get(0)으로 리턴!