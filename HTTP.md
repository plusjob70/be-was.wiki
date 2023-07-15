# HTTP
- Hyper Text Transfer Protocol의 약어로 웹 상에서 데이터(Contents)를 교환하기 위해 사용되는 프로토콜
## HTTP의 특징
1. Stateless(무상태)
	- 클라이언트와 서버 간의 상태를 유지하지 않는다. 즉, 각각의 요청과 응답은 독립적으로 처리되어 서버는 클라이언트의 이전 상태를 알지 못 한다. 
2. Connectionless(비연결성)
	- 각 요청에 대해서 새로운 Connection이 생성되고, 요청이 완료되면 닫히는 특성이다.
3. 평문 전송
	- 기본적으로 평문의 형태로 데이터를 전송한다.
	- 데이터 보안이 필요하다면 보안 계층인 HTTPS를 사용해야한다.

# HTTP Request Message
![Example of headers in an HTTP request](https://developer.mozilla.org/en-US/docs/Web/HTTP/Messages/http_request_headers3.png)
- HTTP 요청 메세지는 크게 Header와 Body로 나누어진다.
- Header와 Body 사이는 빈칸으로 분리된다.
- Header의 맨 윗줄은 Request Line라고 하며 여기에는 `<메서드> <URL> <프로토콜 버전>`이 포함되어 있다.

# HTTP Response Message
![Example of headers in an HTTP response](https://developer.mozilla.org/en-US/docs/Web/HTTP/Messages/http_response_headers3.png)
- HTTP 응답 메세지도 Header와 Body로 나누어진다.
- Header와 Body 사이는 빈칸으로 분리된다.
- Header의 맨 윗줄은 Status Line이라고 하며 여기에는 `<프로토콜 버전> <상태 코드> <상태 메세지>`가 포함되어 있다.

# HTTP Headers
> HTTP 헤더는 요청의 목적 또는 상태 등과 같은 다양한 정보를 전달하기 위해 사용된다.
> HTTP 헤더는 키-값의 형태로 구성되며 요청과 응답 각각에 대해 다양한 헤더 필드가 사용된다.
> 특정한 요청이나 응답에 따라 다양한 헤더가 사용될 수 있다.
## 공통
### Content-Language
- 컨텐츠의 주 언어
### Content-Length
- 컨텐츠의 길이
## 클라이언트 &rightarrow; 서버
### Host
- 서버의 도메인명과 TCP 포트
### Accept
- 클라이언트가 읽을 수 있는 컨텐츠 타입
### Accept-Language
- 클라이언트가 선호하는 자연언어
### Accept-Encoding
- 클라이언트가 이해할 수 있는 컨텐츠 인코딩
```http
<Example>
Accept-Encoding: gzip              // 32bit CRC +  Lempel-Ziv coding 압축
Accept-Encoding: compress      // LZW 알고리즘
Accept-Encoding: deflate          // deflate 압축 알고리즘 + zlib 구조
Accept-Encoding: br                  // Brotli 알고리즘
```
### User-Agent
- 클라이언트의 브라우저, 운영 체제, 버전 등의 정보
```http
<Example>
User-Agent: Mozilla/5.0 (platform; rv:geckoversion) Gecko/geckotrail Firefox/firefoxversion
```

## 서버 &rightarrow; 클라이언트
### Server
- 서버의 소프트웨어 정보
### Content-Type
- 클라이언트에게 보내는 컨텐츠의 타입
```http
<Example>
Content-Type: text/css                         // CSS
Content-Type: text/html                      // HTML
Content-Type: text/javascript              // JS
Content-Type: application/pdf            // PDF
Content-Type: application/json           // json
Content-Type: multipart/form-data    // 파일
```
### Set-Cookie
- 클라이언트 브라우저에게 전송하고자하는 쿠키
- 쿠키 이름-값의 페어로 구성
```http
<Example>
Set-Cookie: sessionId=a1aed1jf93; Expires=Tue, 22 Sep 2020 08:00:00 GMT;
```
### Content-Encoding
- 컨텐츠를 압축하기 위해 사용되는 알고리즘
### Allow
- 서버가 지원하는 메소드 집합의 나열
```http
<Example>
Allow: GET, POST, HEAD
```

출처 : [MDN web docs](https://developer.mozilla.org/ko/docs/Web/HTTP)