## Single File Build & Publish
.NET Core의 경우 멀티 플랫폼을 지원하기 때문에 기본값으로 단일 실행 파일이 아닌 개별 Framework & Library 파일들이 같이 배포되도록 설정되어 있습니다.   
별도의 옵션을 사용하면 많은 파일들을 배포하는 대신 단일 실행 파일로 배포할 수 있습니다.

### Caution
단일 파일 배포 옵션을 사용하는 경우 옵션으로 지정한 플랫폼에서만 실행할 수 있습니다. 따라서 옵션을 지정할 때 목표 플랫폼을 고려하신 후 배포 작업을 진행하시기 바랍니다.

### 1. Publish Single File
기존 배포 명령어에서 옵션을 추가하면 단일 실행 파일로 배포가 가능합니다. 기존 명령어 대신 아래 명령어를 참고하여 실행하면 됩니다.
```
dotnet clean
dotnet publish -c Release -r linux-x86 -p:PublishSingleFile=true
```
해당 빌드 옵션으로 생성된 실행 파일은 -r 인수에 지정된 플랫폼에서만 실행됩니다. -r 인수에 지정할 수 있는 플랫폼 예시는 다음과 같습니다.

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