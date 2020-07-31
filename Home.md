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

