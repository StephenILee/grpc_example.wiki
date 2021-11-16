# 아키텍쳐
서버 : gRPC 서버

클라이언트 : Django + gunicorn(gevent) + gRPC 클라이언트

# 기대하는 기능
클라이언트측에서 서버측으로 파일 전송 시, 서버는 파일 수신 후 3초 후에 임의의 메세지 응답

# 현상
gunicorn 구동 시, worker_class가 sync이면 정상 동작

gevent 이면 요청이 중지될 때까지 무한 대기 현상이 발생함

# 해결
client.py 상단에 아래 구문 추가
```
import grpc.experimental.gevent as grpc_gevent
grpc_gevent.init_gevent()
```