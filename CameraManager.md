> ### 정의 
> Chalkak 앱의 카메라 기능을 담당하는 매니저 클래스 <br/>
> AVFoundation 프레임워크를 기반으로 카메라 세션 관리, 비디오 녹화, 줌 조절, 카메라 전환 등의 기능을 제공합니다.

## 주요 기능

### 카메라 초기화 및 설정
- 후면 카메라 중 최고 성능 카메라 자동 선택 (가상 카메라 우선)
- 비디오 데이터 출력 설정 및 바운딩 박스 매니저 연동
- [지원카메라타입](https://developer.apple.com/documentation/avfoundation/avcapturedevice/devicetype-swift.struct) <br/> 
>가상카메라
- TripleCamera
- DualWideCamera
- DualCamera

>물리 카메라(단일렌즈)
- WideAngleCamera



### 녹화 기능
- 동영상 녹화 시작/정지
- 녹화 완료 시 파일URL `NotificationCenter`로 전달
> `NotificationCenter.default.post(name: .init("VideoSaved"), object: nil, userInfo: ["url": outputFileURL])`

- 문서 디렉토리에 타임스탬프 기반 파일명으로 저장
> `let videoName = "video_\(Date().timeIntervalSince1970).mp4"`

### 카메라 제어
- 전면/후면 카메라 전환 `switchCamera`
- 줌 배율 조정 `setZoomScale`
- 터치 포커스 지원 `focusAtPoint`
- 토치 모드 제어 `setTorchMode`

### 권한 관리
- 카메라 접근 권한 요청 및 상태 확인 `requestAndCheckPermissions`
- 권한 승인 시 자동 카메라 설정 `setUpCamera`
```swift
// requestAndCheckPermissions
case .authorized:
    setUpCamera()
```


***


## 클래스 구조

### 프로퍼티

```swift
var session: AVCaptureSession
var videoDeviceInput: AVCaptureDeviceInput
let movieOutput: AVCaptureMovieFileOutput
let videoOutput: AVCaptureVideoDataOutput
@Published var isRecording: Bool
@Published var currentZoomScale: CGFloat
```

### 주요 메서드

카메라 설정 `setUpCamera()`

```swift
if let device = findBestBackCamera()
// 최적의 후면 카메라를 찾아 세션에 연결하고 출력 설정
videoDeviceInput = try AVCaptureDeviceInput(device: device)
session.addInput(videoDeviceInput)
session.addOutput(movieOutput)
```

> 여기서 최적이란??
```swift
let deviceTypes: [AVCaptureDevice.DeviceType] = [
    .builtInTripleCamera,
    .builtInDualWideCamera,
    .builtInDualCamera,
    .builtInWideAngleCamera
]
```
가용 가능한 카메라 리스트 중 `devices.first`를 통해서 배열 순서가 앞일수록 우선순위가 높음

`findBestBackCamera()` 최적의 후면 카메라 선택
```swift
private func findBestBackCamera() -> AVCaptureDevice? {
        let deviceTypes: [AVCaptureDevice.DeviceType] = [
            .builtInTripleCamera,
            .builtInDualWideCamera,
            .builtInDualCamera,
            .builtInWideAngleCamera
        ]
        let discoverySession = AVCaptureDevice.DiscoverySession(
            deviceTypes: deviceTypes,
            mediaType: .video,
            position: .back
        )
        return discoverySession.devices.first
    }
```

`requestAndCheckPermissions()`: 권한 요청 및 확인
```swift
// 카메라 권한 상태에 따라 분기 처리
switch AVCaptureDevice.authorizationStatus(for: .video) {
case .authorized: setUpCamera()
case .notDetermined: AVCaptureDevice.requestAccess(for: .video) { ... }
}
```

#### 녹화 제어

`startRecording()` 녹화 시작
```swift
// 문서 디렉토리에 타임스탬프 기반 파일명녹화 시작
let videoName = "video_\(Date().timeIntervalSince1970).mp4"
let videoURL = documentsPath.appendingPathComponent(videoName)
movieOutput.startRecording(to: videoURL, recordingDelegate: self)
```

`stopRecording()` 녹화 정지
```swift
// 현재 녹화 중인 경우에만 정지
guard isRecording else { return }
movieOutput.stopRecording()
```

#### 카메라 조작

`switchCamera(to:)` 카메라 전환
```swift
// 기존 입력 제거 후 새로운 카메라로 교체
session.removeInput(existingInput)
let newDevice = position == .back ? findBestBackCamera() : frontCamera
videoDeviceInput = try AVCaptureDeviceInput(device: newDevice)
```

`setZoomScale(_:)` 줌 배율 설정
```swift
// 디바이스 지원 범위 내에서 줌 조정
let clampedZoomFactor = max(minZoom, min(zoomFactorToSet, maxZoom))
device.videoZoomFactor = clampedZoomFactor
```

`setTorchMode(_:)` 토치 모드 설정 (플래쉬가 지속적으로 켜져있는것을 토치모드라고 정의함)
```swift
// 토치 지원 여부 확인 후 토치 모드 
if device.hasTorch && device.isTorchAvailable {
    device.torchMode = isFlash ? .on : .off
}
```

`focusAtPoint(_:)` 터치 포커스 조정
```swift
// NotificationCenter를 통해 받은 터치 포인트로 포커스 및 노출 조정
device.focusMode = .autoFocus
device.focusPointOfInterest = point
device.exposurePointOfInterest = point
```


***


## 컴포넌트 연동

### NotificationCenter 이벤트
- `FocusAtPoint`: 터치 포커스 요청

#### CameraPreviewView.swift 
```swift
override func touchesBegan(_ touches: Set<UITouch>, with event: UIEvent?) {
            guard let touch = touches.first else { return }
            let location = touch.location(in: self)
            
            // 터치포인트 카메라 좌표 변환
            let devicePoint = videoPreviewLayer.captureDevicePointConverted(fromLayerPoint: location)
            
            showFocusBox(at: location)
            
            // 초점 조정알림
            NotificationCenter.default.post(
                name: .init("FocusAtPoint"),
                object: nil,
                userInfo: ["point": devicePoint]
            )
        }
```

- `VideoSaved`: 녹화 완료 및 파일 저장 알림
#### CameraView.swift
```swift
.onReceive(NotificationCenter.default.publisher(for: .init("VideoSaved"))) { output in
                /// 촬영 완료 후 저장된 파일 URL을 NotificationCenter에서 받고 navigateToEdit 트리거
                if let userInfo = output.userInfo, let url = userInfo["url"] as? URL {
                    self.clipUrl = url
                    self.navigateToEdit = true
                }
            }
```