### 개요
팀 회의를거쳐 내부적으로는 4K해상도는 용량면에서, 그리고 비전문가 여행릴스에 맞지않는다고 판단하여 1080p이하인 HD화질에 60fps을 지원하기로 합의를 했고, 그에 맞게 30fps로 설정되어있던 Snappie 카메라 설정을 60fps로 변경하는 과정을 설명하고자 한다. 

### Camera Foramt이란?
`AVCaptureDevice`에서 Format은 카메라 촬영에 관련된 여러가지 정보가 담겨있다. 프로젝트에서 따로 활용한 부분은 해상도와 프레임레이트지만, 최대줌, 업스케일링 범위,  픽셀포맷 등등.. 다양한 정보가 담긴다.

>실제 **Snappie** 앱에서의 포맷 로그

```swift
let formats: [AVCaptureDevice.Format] = device.formats
```

60fps를 지원할 수 있으면서 1080p이하를 지원하는 포맷을 반복 출력했더니 
[AVCaptureDevice.Format]이 다음과 같이 나오는 것을 확인할 수 있다.

그 중 상단 2개의 로그만 가져와봤다.
```bash
<AVCaptureDeviceFormat: 0x107217300 'vide'/'420v'  192x 144, { 1- 60 fps}, photo dims:{192x144,4032x3024}, fov:101.022, max zoom:189.00 (upscales @21.00), secondary:4.00, system zoom range:1.0-12.0, AF System:2, ISO:33.0-4125.0, SS:0.000015-1.000000, system exposure bias range:-2.0-2.0, supports HDR, supports Smart Style>
<AVCaptureDeviceFormat: 0x107217340 'vide'/'420v'  352x 288, { 1- 60 fps}, photo dims:{352x288,3696x3024}, fov:96.093, max zoom:189.00 (upscales @10.50), secondary:4.00, system zoom range:1.0-12.0, AF System:2, ISO:33.0-4125.0, SS:0.000015-1.000000, system exposure bias range:-2.0-2.0, supports HDR, supports Smart Style>
```

이런식으로 `device.formats`에는 다양한 값이 담겨있다.
- 미디어 타입 / 픽셀 포맷 (420v는 YUV 4:2:0 포맷)
- 비디오 해상도 (width X height)
- 지원하는 프레임레이트 범위 {1-60fpx}
- 사진 촬영가능한 해상도 범위
그 외에도 설정가능한 줌 범위, 지원하는 ISO감도 범위, 셔터속도, 노출 보정범위, HDR비디오 지원여부, 심도 정보 지원여부, 초점/노출 영역 자동분석 지원 여부, 영상안정화 지원모드, Smart HDR, 톤 매핑 스타일 지원까지 여러정보가 담겨있는 것을 확인할 수 있다. 

프로젝트에서는 `1080p(1920 X 1080) 이하중에서 가장높은 포맷 + 60fps`을 찾기 위한 로직에 활용되었다. 
코드는 다음과 같다.
```swift
// 카메라 기기가 지원하는 모든 포맷들을 하나씩 검사
        for format in device.formats {
            /// 현재 촬영하고자하는 해상도 정보 추출
            /// struct CMVideoDimensions { var width: Int32 / var height: Int32 }
            let dimensions = CMVideoFormatDescriptionGetDimensions(format.formatDescription)
            let currentResolution = dimensions.width * dimensions.height

            // 4K까지는 의미X 1080p(1920x1080의값2,073,600)이하로 제한
            if currentResolution <= 2073600 {
                // 이 포맷이 지원하는 프레임레이트 범위들을 확인
                for range in format.videoSupportedFrameRateRanges {
                    // 지금까지 찾은 것보다 더 높은 해상도인지 확인
                    if range.maxFrameRate >= 60, currentResolution > maxResolution {
                        print(format)
                        targetFormat = format
                        maxResolution = currentResolution
                        break // 60fps 찾으면 break
                    }
                }
            }
        }
```

실제로 60fps를 적용하던 코드는 다음과 같다. `configureFrameRate`메소드 하단
```swift
let frameDuration = CMTime(value: 1, timescale: 60)
device.activeVideoMinFrameDuration = frameDuration
device.activeVideoMaxFrameDuration = frameDuration
```
그런데 아까와 같이 여러 포맷들이 배열형태로 자리잡고 있는데, 별다른 포맷 고정없이 `frameRate`만 지정을 해주게되면 AVCaptureDevice가 임의로 60fps만 맞추면 되는구나!해서 원하지않는 포맷을 가지고 온 탓에, 처음에는 144p에 60fps의 형태로 촬영이 가능했다.

`configureFrameRate` 메소드는 먼저 1080p 이하이면서 60fps가 가능한 포맷을 찾은 뒤(`targetFormat`) 그 값을 갖고 다음과 같이 화질과 60fps를 순차적으로 적용한다.
```swift
// ✅ 올바른 접근: Format을 먼저 설정하고 프레임레이트 적용
do {
    try device.lockForConfiguration()
    
    // 1단계: 적절한 Format 선택 및 적용 (반드시 먼저!)
    device.activeFormat = targetFormat
    
    // 2단계: 선택된 Format에서 프레임레이트 설정
    let frameDuration = CMTime(value: 1, timescale: 60)
    device.activeVideoMinFrameDuration = frameDuration
    device.activeVideoMaxFrameDuration = frameDuration
    
    device.unlockForConfiguration()
} catch {
    print("프레임 설정 오류 \(error)")
}
```


### 상세 구현

#### 해상도 계산 및 제한
```swift
let dimensions = CMVideoFormatDescriptionGetDimensions(format.formatDescription)
let currentResolution = dimensions.width * dimensions.height

// 1080p 제한 1920 × 1080 = 2,073,600
if currentResolution <= 2073600 {
    //...위와 동일합니다.
}
```

dimensions는 `CMVideoDimensions` 구조체로, width, height값을 가져올 수 있다. 
포맷을 인자값으로 받고, 해당 포맷에서 화면 해상도를 구해주는 메소드인데,
아까 로그를 예시로 들면 `..., 192 x 144`로 중간에 해상도가 있는데 이부분을 width,height를 struct형태로 반환해주는 함수라고 보면된다. 

CMVideoDimensions 구조체 형태는 다음과 같다.
```swift
@available(iOS 4.0, *)
public struct CMVideoDimensions {
    public init()=
    public init(width: Int32, height: Int32)
    public var width: Int32
    public var height: Int32
}
```

그 후에는 1080p(width * height(1920 * 1080))보다 작은 상태로 필터를 한 번 해준다음, 
이번에는 `videoSupportedFrameRateRanges`를 통해서 `[AVFrameRateRange]` 배열을 가져올 수 있는데, 
```swift
open var minFrameRate: Float64 { get }
open var maxFrameRate: Float64 { get }
open var maxFrameDuration: CMTime { get }
open var minFrameDuration: CMTime { get }
```
여기에서 `maxFrameRate`를 참조해서 60fps을 지원하는지 확인할 수 있다.

#### 그렇다면 아래 maxFrameDuration,minFrameDuration은 무엇인가?

>FrameDuration :  프레임 간의 시간 간격값
<프레임 하나를 표시하는 데 걸리는 시간>을`CMTime` 단위로 표현한 것

**예시: 60.0fps -> minFrameDuration : 1/60초**

### 실제 60fps 적용
이제 60fps지원이 가능한 포맷만 추렸으니 카메라 설정 세팅에서 이를 적용하도록한다. 
```swift
let frameDuration = CMTime(value: 1, timescale: 60)
```