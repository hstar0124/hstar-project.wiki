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
