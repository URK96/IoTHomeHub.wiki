## Hub Device Configuration
본 Project의 Hub Device 프로그램은 .NET Core 3.1 기반의 Avalonia UI Framework를 사용하여 제작된 GUI 프로그램입니다.
x86 아키텍쳐 이외에도 .NET Core 3.1에서 지원하는 ARM 아키텍쳐에서 빌드 및 실행이 가능하며, 이 경우 ARM 기반의 OS에서 직접 빌드하는 것을 권장합니다.

### Caution
ARM 아키텍쳐의 경우 .NET Core 3.1기준 ARMv7 이상의 명령어 셋에서만 정상 작동을 보증합니다. ARMv6 이하의 명령어 셋에서는 .NET JIT가 완전히 호환되지 않기 때문에 해당 명령어 셋을 사용하는 Device에서는 빌드 및 실행을 권장하지 않습니다.   
예시로 Raspberry Pi의 경우 ARM Cortex-A 시리즈를 탑재한 RPi 2 이상에서만 정상 작동을 보증합니다.

### 1. Device Program Build
git repository가 로컬 컴퓨터에 없다면 Terminal에서 아래 명령어를 통해 Repository를 내려받습니다.
```
git clone https://github.com/URK96/IoTHomeHub
```
다운받은 Repository 폴더에서 ./HubDevice/IoTHubDevice 경로로 진입합니다.   
해당 경로에서 아래 명령어를 입력하여 배포 파일들을 생성합니다.
```
dotnet clean
dotnet publish -c Release
```
생성된 배포 파일들은 해당 경로 내의 ./bin/Release/netcoreapp3.1/publish 경로에 생성됩니다.

#### 1.1 Publish Single File
만약 단일 파일로 생성하고 싶다면 아래 명령어를 대신 입력하세요.
```
dotnet clean
dotnet publish -c Release -r linux-x86 -p:PublishSingleFile=true
```
해당 빌드 옵션으로 생성된 실행 파일은 -r 인수에 지정된 플랫폼에서만 실행됩니다. -r 인수에 지정할 수 있는 플랫폼은 다음과 같습니다.

* Linux
  * x86 : linux-x86
  * x64 : linux-x64
  * armhf (=arm32) : linux-arm
  * arm64 : linux-arm64

* Windows
  * x86 : win-x86
  * x64 : win-x64
  * arm32 : win-arm
  * arm64 : win-arm64

해당 명령어로 생성된 배포 파일은 ./bin/Release/netcoreapp3.1/publish/{플랫폼 인수} 경로에 생성됩니다.   
위 옵션 항목은 일부에 해당하므로 더 많은 정보를 확인하려면 [여기](https://docs.microsoft.com/ko-kr/dotnet/core/rid-catalog)를 참조하세요.

### 2. Working with Server
본 Project의 Hub Server와 연동되어 동작하는 것을 기본으로 하기 때문에 Server Program과 같이 실행되는 것을 권장합니다.   
Server Configuration에 관해서는 [여기](https://github.com/URK96/IoTHomeHub/wiki/Server-Configuration)를 참조하세요.

### 2.1 Publish with Server
본 Project의 초기 계획에는 Server와 Device Program이 서로 IPC 통신을 통해 정보를 교환하는 것을 목표로 하였으나 Demo에서 해당 부분에 문제가 생겨 Command File 방법으로 대체되었습니다. 따라서 현재 Project Code에는 Command File로 정보를 주고 받는 것으로 적용되어 있습니다.   
이 때문에 Server와 Device Program이 동일 경로에 같이 존재해야 합니다. 1번 과정을 통해 생성된 배포 파일들을 Server Program이 위치한 경로로 복사하여 실행하시면 됩니다.