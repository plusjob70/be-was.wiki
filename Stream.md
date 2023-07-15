# Stream
> 데이터가 연속적으로 흘러가는 단방향 데이터 통로
- 스트림은 단방향 통신을 하기 때문에 하나의 스트림으로 입력과 출력을 동시에 할 수 없다.

# InputStream
- 바이트 기반 입력 스트림으로 추상 클래스이다.
## InputStream 주요 메서드
| method              | 설명                                                      | 
| ------------------- | --------------------------------------------------------- |
| int available()     | 현재 읽을 수 있는 바이트 수를 반환                        |
| void close()        | 열려있는 InputStream을 닫는다.                            |
| abstract int read() | InputStream에서 한 바이트를 읽어서 integer로 반환         |
| int read(byte[] b)  | b 만큼 데이터를 읽어서 b에 저장하고 읽은 바이트 수를 반환 |

# OutputStream
- 바이트 기반 출력 스트림으로 추상 클래스이다.
## OutputStream 주요 메서드
| method                                 | 설명                                        |
| -------------------------------------- | ------------------------------------------- |
| void close()                           | 열려있는 OutputStream을 닫는다.             |
| void flush()                           | 버퍼에 있는 출력 스트림을 내보낸다.         |
| void write(byte b[])                   | 버퍼에 b를 담아낸다.                        |
| void write(byte b[], int off, int len) | b의 off부터 시작해서 len만큼 버퍼에 담는다. |

출처 : https://develop-im.tistory.com/54
