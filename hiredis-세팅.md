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

