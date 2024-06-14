Boost Redis를 사용하기 위해서는 Boost 와 OpenSSL 의존성을 추가해야한다.

순서대로 진행하는 것과 테스트 까지 진행한다.

# 세팅 순서

## 1. Boost 세팅

### 1-1. 홈페이지에서 boost 다운 및 압축해제

https://www.boost.org/users/download/

### 1-2.  Boost 설치

- `Boostrap.bat` 실행
- `b2.exe` 실행

### 1-3. Visual Studio 연동

- boost 폴더 내에 있는 include 파일 프로젝트 내에 복사-붙여넣기
    
    ```cpp
    폴더 구조는 자유
    
    나는
    
    **[project]>[Libraries]>[include]>[boost_xxx]>[boost]**로 지정
    ```


![image](https://github.com/hstar0124/cpp-boost-chat/assets/57317290/2425c660-c74a-49c9-ad15-c82b77d97272)
[boost 폴더]

![image](https://github.com/hstar0124/cpp-boost-chat/assets/57317290/f3ae46b4-decf-4949-b02a-fbb50fcf0779)
[프로젝트 폴더]
    

- 프로젝트 오른쪽 클릭 후 Property 에서 boost 폴더 위치 추가
    - [C/C++] > [General] > [Additinal Include Directories] 에 boost include
    
![image](https://github.com/hstar0124/cpp-boost-chat/assets/57317290/ead0511b-a22c-416f-a707-48a43fef03e0)
    

## 2. OpenSSL 세팅

### 2-1. OpenSSL 다운 및 설치

- 윈도우 기준 64비트용 MSI 파일을 다운 받아서 설치 진행한다.
    
    https://slproweb.com/products/Win32OpenSSL.html
    
![image](https://github.com/hstar0124/cpp-boost-chat/assets/57317290/36313cc6-c80d-4392-8cc4-7e67bbf39d58)

    

- 경로 설정을 할 때 기존 위치 외에 다른 위치도 가능하다 경로를 잘 기억하자
    
    (나중에 환경 변수 지정 필요)
    
![image](https://github.com/hstar0124/cpp-boost-chat/assets/57317290/6c877513-acec-456a-b110-c3ba590a977c)

    

### 2-2. 환경 변수 세팅

- 시스템 변수 > 새로만들기
    
    ```cpp
    변수 이름 : OPENSSL_CONF
    변수 값 : C:\OpenSSL\bin\openssl.cfg (설치된 위치에 따라 다름)
    ```
    
![image](https://github.com/hstar0124/cpp-boost-chat/assets/57317290/82441bcf-79bc-4353-ac2d-32ac77136d81)

    

- 시스템 변수 > Path > 편집
    
    ```cpp
    C:\OpenSSL\bin (설치된 위치에 따라 다름)
    ```
    
![image](https://github.com/hstar0124/cpp-boost-chat/assets/57317290/6ea10d82-dd51-47ef-a023-2972d50c652c)


### 2-3. Visual Studio 연동

- openssl 폴더 내에 있는 include 파일 프로젝트 내에 복사-붙여넣기
    
    ```cpp
    폴더 구조는 자유이나,
    나는 **[project] > [Libraries] > [include] > [boost_xxx] > [boost]** 로 지정함
    ```

![image](https://github.com/hstar0124/cpp-boost-chat/assets/57317290/aba2fb65-3ac2-420e-aa54-9ba26def3b7f)

    
- lib 파일도 복사-붙여넣기
    

![image](https://github.com/hstar0124/cpp-boost-chat/assets/57317290/cf771fb8-f670-4385-a4bf-ce2cae25fe3b)

    

- openssl 세팅 추가
    
![image](https://github.com/hstar0124/cpp-boost-chat/assets/57317290/d7d76b33-d662-4697-b570-24a3f264b661)

![image](https://github.com/hstar0124/cpp-boost-chat/assets/57317290/4c4ca938-1831-48d9-b0c5-8ec273879d4c)

![image](https://github.com/hstar0124/cpp-boost-chat/assets/57317290/917eb388-87e0-44bd-bf79-bb4b87f5cacd)

    

## 3. 테스트

redis 소스 테스트 시 이 라인 꼭 추가해야함. 추가 안할시 의존성 에러 발생

```cpp
**#include <boost/redis/src.hpp>**
```

```cpp
**#include <boost/redis/src.hpp>**
#include <boost/redis/connection.hpp>
#include <boost/asio/detached.hpp>
#include <iostream>

namespace asio = boost::asio;
using boost::redis::connection;
using boost::redis::request;
using boost::redis::response;
using boost::redis::config;

auto main(int argc, char* argv[]) -> int
{
    try {
        config cfg;

        if (argc == 3) {
            cfg.addr.host = argv[1];
            cfg.addr.port = argv[2];
        }

        request req;
        req.push("PING", "Hello world");

        response<std::string> resp;

        asio::io_context ioc;
        connection conn{ ioc };

        conn.async_run(cfg, {}, asio::detached);

        conn.async_exec(req, resp, [&](auto ec, auto) {
            if (!ec)
                std::cout << "PING: " << std::get<0>(resp).value() << std::endl;
            conn.cancel();
            });

        ioc.run();

    }
    catch (std::exception const& e) {
        std::cerr << "Error: " << e.what() << std::endl;
        return 1;
    }
}
```