## Mobile Configuration
본 Project의 Mobile Application은 Cross-Platform을 지원하는 Xamarin.Forms 플랫폼이 사용되었습니다.   
Windows 10 (UWP), Android, iOS를 지원하며 원하는 플랫폼으로 빌드 및 배포가 가능합니다.

### Caution
Xamarin 플랫폼은 일반적으로 Visual Studio에서 빌드 및 배포 작업을 시행하지만 해당 IDE는 Linux를 지원하지 않습니다. 또한 Xamarin SDK는 Linux를 지원하지 않기 때문에 macOS 또는 Windows에서 작업해야 합니다.

### 1. IDE 설치
Visual Studio 2019 Community 또는 그 상위 버전을 다운 받아 설치합니다. 설치 구성 요소에 Xamarin 구성 요소를 반드시 선택하여 설치합니다.   
macOS의 경우 Visual Studio for macOS를 다운 받아 설치합니다.

### 2. Project 로드 및 배포
IDE 설치가 완료되면 해당 Project Repository에서 IoTMobile 경로에 있는 Mobile Project 항목을 IDE 내에서 불러옵니다.   
이후 원하는 플랫폼으로 빌드 및 배포를 진행하면 됩니다.