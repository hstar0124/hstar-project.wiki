# 개요

hiredis 는 redis 공식 라이브러리이며 C언어 기반이다. 
Windows도 지원한다.

Github : https://github.com/redis/hiredis


hiredis 세팅을 알아보자.


# 세팅 순서

### 1. hiredis 공식 사이트에서 `.zip` 다운 후 압축 해제

![image](https://github.com/hstar0124/cpp-boost-chat/assets/57317290/35124999-3ad8-4454-b36d-b968dfe08d52)

### 2. Cmake GUI로 솔루션 파일 생성

여기서 잠깐 만약 프로토 버퍼를 사용해야한다면? 또는 Runtime Libarary가 MTd 여야 한다면?
CMakeLists.txt 파일 수정이 필요하다.
CMakeLists 파일을 열어 이 코드를 추가한다.

```
if(MSVC)
    # Visual Studio-specific settings
    set(CMAKE_C_FLAGS_DEBUG "${CMAKE_C_FLAGS_DEBUG} /MTd")
    set(CMAKE_CXX_FLAGS_DEBUG "${CMAKE_CXX_FLAGS_DEBUG} /MTd")

    add_definitions(-DUNICODE -D_UNICODE)
    set(CMAKE_C_FLAGS "${CMAKE_C_FLAGS} /D_UNICODE")
    set(CMAKE_CXX_FLAGS "${CMAKE_CXX_FLAGS} /D_UNICODE")
endif()
```

![image](https://github.com/hstar0124/cpp-boost-chat/assets/57317290/6b94c5af-8da7-4bc1-b0e2-02a7085c474a)

![image](https://github.com/hstar0124/cpp-boost-chat/assets/57317290/c4ac84ae-29e2-4287-9bca-d14f064a258e)


이후에 CMake GUI를 실행하여, 각각 입력해야하는 곳을 채워준다.

- Where is the source code : 압축해제한 후 `CMakeLists.txt` 가 있는 경로
- Where is build the binaries : Solution 파일을 생성할 경로
- 추가적으로 확인할 것
    - BUILD_SHARED_LIBS 체크는 해제한다.
    - CMAKE_INSTALL_PREFIX 는 나중에 프로젝트에 세팅할 `include`, `lib` 가 생성될 위치

![image](https://github.com/hstar0124/cpp-boost-chat/assets/57317290/b6828537-6db7-4d2e-bcb2-aa66499ace4f)

세팅한 이후 **Configure → Generate → Open Project** 순으로 실행한다.

![image](https://github.com/hstar0124/cpp-boost-chat/assets/57317290/e2c92a4b-a8ce-4505-94f4-fd82f3b9893a)

- Configure를 하게 되면 자신의 Visual Studio 컴파일러 버전을 선택한 후 **Finish**를 누른다.
- Open Project 대신 build 폴더 내에 **`hiredis.sln`** 파일을 실행해도 된다.


### 3. 빌드 환경 세팅

- ALL_BUILD 프로젝트 속성
Character Set은 유니코드로 변경한다.(최근 대부분은 세팅이 Unicode로 되어있음)

![image](https://github.com/hstar0124/cpp-boost-chat/assets/57317290/86253f50-50de-43dd-9562-5d38feab56bc)


- hiredis 프로젝트 속성 및 다른 프로젝트 속성
hiredis 프로젝트 및 다른 프로젝트는 유니코드인지와 MTd 인지 확인한다.

![image](https://github.com/hstar0124/cpp-boost-chat/assets/57317290/00d1f146-a212-49f9-870e-15226a1c7a17)

![image](https://github.com/hstar0124/cpp-boost-chat/assets/57317290/3d0a11d8-a7cb-474c-ad8d-e5b6209cbd47)


모두 세팅이 끝났다면?

- ALL_BUILD 를 Debug 버전과 Release 버전 각각 빌드한다.
- INSTALL 를 Debug 버전과 Release 버전 각각 빌드한다.

### 4. 프로젝트에 적용

세팅이 끝났으면 프로젝트에 적용만 남았다.
CMake GUI에서 CMAKE_INSTALL_PREFIX에 세팅한 경로에 include, lib, share 폴더가 생겼을텐데,
이 폴더를 우리가 적용할 프로젝트에 복사-붙여넣기 한다. 폴더경로는 각자 취향에 맞춰서 세팅한다.

![image](https://github.com/hstar0124/cpp-boost-chat/assets/57317290/c1ad2303-659a-4c69-9b10-4cbf08446686)

복사-붙여넣기 한다음 프로젝트 프로젝트 속성에서 폴더를 알려준다.

![image](https://github.com/hstar0124/cpp-boost-chat/assets/57317290/102a9c6c-a971-4390-8297-791027f9b85e)

![image](https://github.com/hstar0124/cpp-boost-chat/assets/57317290/5bd68284-5746-402e-98ee-d0dd560bae03)

![image](https://github.com/hstar0124/cpp-boost-chat/assets/57317290/1b68ae86-48a1-4bc7-93fd-e45c24f2d0f0)

![image](https://github.com/hstar0124/cpp-boost-chat/assets/57317290/06bbfddf-022a-4815-81d7-b194c77afcf4)

WS2_32.lib 는 추가하지 않으면 에러가 나기 때문에 추가해준다.(실제 경로에 없어도 명시만 해주면 알아서 에러가 사라진다)


### 5. 연결 테스트

```
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include <hiredis/hiredis.h>

#ifdef _MSC_VER
#include <winsock2.h> /* For struct timeval */
#endif

int main(int argc, char** argv) {
	unsigned int j, isunix = 0;
	redisContext* c;
	redisReply* reply;
	const char* hostname = (argc > 1) ? argv[1] : "127.0.0.1";

	if (argc > 2) {
		if (*argv[2] == 'u' || *argv[2] == 'U') {
			isunix = 1;
			/* in this case, host is the path to the unix socket */
			printf("Will connect to unix socket @%s\n", hostname);
		}
	}

	int port = (argc > 2) ? atoi(argv[2]) : 6379;

	struct timeval timeout = { 1, 500000 }; // 1.5 seconds
	if (isunix) {
		c = redisConnectUnixWithTimeout(hostname, timeout);
	}
	else {
		c = redisConnectWithTimeout(hostname, port, timeout);
	}
	if (c == NULL || c->err) {
		if (c) {
			printf("Connection error: %s\n", c->errstr);
			redisFree(c);
		}
		else {
			printf("Connection error: can't allocate redis context\n");
		}
		exit(1);
	}

	/* PING server */
	reply = (redisReply*)redisCommand(c, "PING");
	printf("PING: %s\n", reply->str);
	freeReplyObject(reply);

	/* Set a key */
	reply = (redisReply*)redisCommand(c, "SET %s %s", "foo", "hello world");
	printf("SET: %s\n", reply->str);
	freeReplyObject(reply);

	/* Set a key using binary safe API */
	reply = (redisReply*)redisCommand(c, "SET %b %b", "bar", (size_t)3, "hello", (size_t)5);
	printf("SET (binary API): %s\n", reply->str);
	freeReplyObject(reply);

	/* Try a GET and two INCR */
	reply = (redisReply*)redisCommand(c, "GET foo");
	printf("GET foo: %s\n", reply->str);
	freeReplyObject(reply);

	reply = (redisReply*)redisCommand(c, "INCR counter");
	printf("INCR counter: %lld\n", reply->integer);
	freeReplyObject(reply);
	/* again ... */
	reply = (redisReply*)redisCommand(c, "INCR counter");
	printf("INCR counter: %lld\n", reply->integer);
	freeReplyObject(reply);

	/* Create a list of numbers, from 0 to 9 */
	reply = (redisReply*)redisCommand(c, "DEL mylist");
	freeReplyObject(reply);
	for (j = 0; j < 10; j++) {
		char buf[64];

		snprintf(buf, 64, "%u", j);
		reply = (redisReply*)redisCommand(c, "LPUSH mylist element-%s", buf);
		freeReplyObject(reply);
	}

	/* Let's check what we have inside the list */
	reply = (redisReply*)redisCommand(c, "LRANGE mylist 0 -1");
	if (reply->type == REDIS_REPLY_ARRAY) {
		for (j = 0; j < reply->elements; j++) {
			printf("%u) %s\n", j, reply->element[j]->str);
		}
	}
	freeReplyObject(reply);

	/* Disconnects and frees the context */
	redisFree(c);

	return 0;
}
```

![image](https://github.com/hstar0124/cpp-boost-chat/assets/57317290/497659fd-dcc6-4d88-b2a2-a1cdc03ff6a6)


# 추가 라이브러리

hiredis는 C언어 기반으로 사용해야 하기 때문에 사용하기 난감할 때가 있다.
그래서 C++로 포팅한 소스를 얹어서 사용하면 좋다. 크로스 플랫폼을 지원하는 것으로 크게 4가지가 있다. 
편한걸로 사용하면 되는데, 나는 RedisClient를 활용하려고 한다.

- RedisCpp-hiredis
  - RedisCpp-hiredis 디렉토리
  - Linux, Windows 지원
  - hiredis 필요

- redis_client
  - redis_client 디렉토리
  - 한 쌍의 .h/.cpp 로 구성.
  - Linux, Windows 지원
  - hiredis에 의존한다. 즉 꼭 필요하다.
  - pipeline 지원.
  - cluster까지 지원.
  - connection pool 지원.
  - Thread sage.
  - Reconnect automatically
  - 지원하지 않는 기능
    - Support pub/sub and transaction.
    - Support scan in an unsafe way.

- r3c
  - r3c 디렉토리에 Windows 지원으로 포팅했음.
  - 이후 원본에서 변경이 있는 경우 직접 업데이트 해야 한다.
  - 원본 https://github.com/eyjian/r3c
  - C++11 지원 필요
  - Redis 5.0 기능까지 지원
  - Linux, Windows 지원
  - hiredis 필요.
  - .h/.cpp 두 개의 파일로 구성.
  - 문서가 중국어로 되어 있음.

- cpp_redis
  - https://github.com/cpp-redis/cpp_redis
  - C++11 필요.
  - Linux, Windows 지원.
  - pipeline, pub/sub 지원.
  - (2016.10)현재 VS로는 DLL 만드는 솔루션만 제공(이것도 CMake 사용)
  - static lib으로 사용하고 싶다면 따로 솔루션 파일을 만들어야 한다.

# 세팅순서

### 1. github에서 소스 다운

github에서 hpp, cpp 파일을 다운 받는다.

https://github.com/shawn246/redis_client


### 2. 프로젝트에 복사-붙여넣기

프로젝트에 붙여넣는다.

![image](https://github.com/hstar0124/cpp-boost-chat/assets/57317290/87b76041-3e83-4640-9efa-4ac29d673fd7)


### 3. 연결 테스트

```
#include "RedisClient.hpp"

int main()
{
    CRedisClient redisCli;
    if (!redisCli.Initialize("127.0.0.1", 6379, 2, 10))
    {
        std::cout << "connect to redis failed" << std::endl;
        return -1;
    }



    redisCli.Set("key:test", "value test");


    std::string strKey = "key:test";
    std::string strVal;
    if (redisCli.Get(strKey, &strVal) == RC_SUCCESS)
    {
        std::cout << "key_1 has value " << strVal << std::endl;
        return 0;
    }
    else
    {
        std::cout << "request failed" << std::endl;
        return -1;
    }
    
}
```

![image](https://github.com/hstar0124/cpp-boost-chat/assets/57317290/b8302958-1465-4c5d-9eff-1136eb35621a)

