## 단축키
* sout+tab = 프린트문 자동 완성

## 스캐너
```
import java.util.Scanner;
Scanner scanner = new Scanner(System.in)
int i=scanner.nextInt();
String st=scanner.next();

```
* nextLine()메소드는 Enter를 치기 전까지 쓴 문자열을 모두 리턴하고 next() 메소드는 스페이스 즉 공백 전까지 입력받은 문자열을 리턴한다
* 만약 정수를  입력하고 그다음 문자를 입력하려고 할 때 next() 메소드를 사용하여야 한다.  아니면 위에 nextLine()메소드를 한번더 써줘서 enter값을 없애줘야한다.

## 입력받은 문자열을 분리해서 정수화하기
```
String[] splitedValue=inputValue.split(",");
//분리한 문자열을 숫자로 변환
int first=Integer.parseInt(splitedValue[0]);
int second=Integer.parseInt(splitedValue[1]);
```

## 배열
```
int[] array1 = new int[4]; //배열 생성
array1[0] = 1; //배열에 값 저장
array1[1] = 2;

int[] array2 = new int[]{1,2,3,4,5}; //선언과 동시에 초기화하는 방법
```

## 최소/최대값 찾는 알고리즘
```
int[] nums={23,-43,-32,23,43};
        **int max=Integer.MIN_VALUE, min=Integer.MAX_VALUE;**
        System.out.println(max);
        for(int el:nums){
            if(el>max){
                max=el;
            }
        }
```


## static
* static 메소드는 객체를 생성할 필요 없음
* non static 메소드를 사용할 땐 객체를 생성해야함
* static final: 해당 클래스를 쓸 때 변하지 않고 계속 일관된 값으로 쓸 것을 멤버 상수로 지정. 선언과 동시에 초기화를 해주어야하는 클래스 상수
* static 멤버 변수
> 클래스 변수라고도 부릅니다.  
모든 해당 클래스는 같은 메모리를 공유합니다.  
특정한 인스턴스에 종속되지 않습니다.  
인스턴스를 만들지 않고 사용 가능합니다.

## HashMap
```
import java.util.HashMap;
HashMap<Integer, String> mapp=new HashMap<Integer,String>();
mapp.put(1, "정빈");
System.out.println(map2.size());
System.out.println(map2.values());
System.out.println(map2.get(1));
map2.clear(); //전부 지우기
```
