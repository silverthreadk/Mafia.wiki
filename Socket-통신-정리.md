h2. 소켓 설명
socket() 함수는 소켓을 만들어서 반환
* 헤더
    * #include <sys/types>
    * #include <sys/socket.h>
* 형태
    * int socket(int domain, int type, int protocol)
* 매개변수
    * domain
        * 인터넷을 통해 통신할지, 같은 시스템 내에서 프로세스 통신할 지 여부 결정
    * type
        * 데이터의 전송 형태
            * SOCK_STREAM : TCP/IP
            * SOCK_DGRAM : UDP/IP
    * protocol
        * 통신 프로토콜 선택, 보통은 0값을 사용
* 반환
    * 소켓 식별자를 반환하며, 실패 시 -1을 반환한다.

h2. TCP/IP 통신 함수 사용 순서
* Server
    * socket() : 소켓 생성
    * bind() : 생성한 socker을 server socket으로 등록
    * listen() : server socket을 통해 클라이언트의 접속 요청을 확인
    * accept() : 클라이언트의 접속 요청 대기 및 허락, 클라이언트와 통신하기 위한 socket생성 (client socket)
    * read()/write() : client socket()으로 데이터 송신/수신
    * close() : client socket()을 소멸

mafia 프로그램의 경우, 여러 사용자가 동시에 서버에 접근 할 수 있어야하기때문에 멀티 쓰레드를 사용하여 사용자별 client socket을 관리해야한다.

* Client
    * socket() : 소켓 생성
    * connect() : 서버로 접속 시도
    * read()/write() : 서버와 데이터 송신/수신
    * close() : socket 소멸
