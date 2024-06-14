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
    
    ![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/9cfa7b8e-eb3d-4b9c-843d-458a5c534cf2/40fba315-7fbe-4954-bd4b-17cd2cda6c67/Untitled.png)
    
    ![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/9cfa7b8e-eb3d-4b9c-843d-458a5c534cf2/3bb79cf4-a75d-4cb1-9e93-75a93d6e080b/Untitled.png)
    

- 프로젝트 오른쪽 클릭 후 Property 에서 boost 폴더 위치 추가
    - [C/C++] > [General] > [Additinal Include Directories] 에 boost include
    
    ![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/9cfa7b8e-eb3d-4b9c-843d-458a5c534cf2/5b502913-9d5a-41c6-b3f1-88f8c61bf6bc/Untitled.png)
    

## 2. OpenSSL 세팅

### 2-1. OpenSSL 다운 및 설치

- 윈도우 기준 64비트용 MSI 파일을 다운 받아서 설치 진행한다.
    
    https://slproweb.com/products/Win32OpenSSL.html
    
    ![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/9cfa7b8e-eb3d-4b9c-843d-458a5c534cf2/a1e4a82f-96d8-46b0-a670-5cfbde7e8b07/Untitled.png)
    

- 경로 설정을 할 때 기존 위치 외에 다른 위치도 가능하다 경로를 잘 기억하자
    
    (나중에 환경 변수 지정 필요)
    
    ![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/9cfa7b8e-eb3d-4b9c-843d-458a5c534cf2/a9e41a52-56c8-4d35-ad17-b4b814bea619/Untitled.png)
    

### 2-2. 환경 변수 세팅

- 시스템 변수 > 새로만들기
    
    ```cpp
    변수 이름 : OPENSSL_CONF
    변수 값 : C:\OpenSSL\bin\openssl.cfg (설치된 위치에 따라 다름)
    ```
    
    ![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/9cfa7b8e-eb3d-4b9c-843d-458a5c534cf2/bd6f9c0c-0fcf-4801-9e60-d457f9c8301a/Untitled.png)
    

- 시스템 변수 > Path > 편집
    
    ```cpp
    C:\OpenSSL\bin (설치된 위치에 따라 다름)
    ```
    

![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/9cfa7b8e-eb3d-4b9c-843d-458a5c534cf2/854db755-302d-460c-a5e8-bb5f0f5ca7f2/Untitled.png)

### 2-3. Visual Studio 연동

- openssl 폴더 내에 있는 include 파일 프로젝트 내에 복사-붙여넣기
    
    ```cpp
    폴더 구조는 자유이나,
    나는 **[project] > [Libraries] > [include] > [boost_xxx] > [boost]** 로 지정함
    ```
    
    ![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/9cfa7b8e-eb3d-4b9c-843d-458a5c534cf2/51afd871-1276-47ba-a396-68d0619161ea/Untitled.png)
    
- lib 파일도 복사-붙여넣기
    
    ![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/9cfa7b8e-eb3d-4b9c-843d-458a5c534cf2/2bebd771-533f-4aa7-9d72-825bc2d9d9d1/Untitled.png)
    

- openssl 세팅 추가
    
    ![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/9cfa7b8e-eb3d-4b9c-843d-458a5c534cf2/ba980953-bd7f-4552-b0fe-077769fb2ff3/Untitled.png)
    
    ![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/9cfa7b8e-eb3d-4b9c-843d-458a5c534cf2/fe79d85e-d3a3-44f2-80e7-e0898a97a3be/Untitled.png)
    
    ![Untitled](https://prod-files-secure.s3.us-west-2.amazonaws.com/9cfa7b8e-eb3d-4b9c-843d-458a5c534cf2/c2e64a8e-cff3-4da0-8045-4d220e852120/Untitled.png)
    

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