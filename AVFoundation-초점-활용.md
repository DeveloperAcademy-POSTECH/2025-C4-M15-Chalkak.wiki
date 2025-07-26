
### 개요 
기존에는 `tapToFocus`만 구현되어있는 형태로 개발을 진행해나갔는데, 
실제 내장 카메라와 비교해보니까 촬영중 새로운 오브젝트가 등장했을 때 직접 화면을 터치하지않으면 잘 가져오지 못하는 문제가 있었다. 
촬영중에는 사용자가 직접 터치하지않아도 focus가 맞춰질 수 있도록 해야했으므로, 자동초점 기능을 구현해야했다.

## 초점 모드 종류
AVCaptureDivice에서 제공하는 `FocusMode`의 타입들은 다음과 같다.
```swift
@available(iOS 4.0, *)
    public enum FocusMode : Int, @unchecked Sendable {
        case locked = 0  // 초점 고정
        case autoFocus = 1 // 한 번 초점 맞추고 고정
        case continuousAutoFocus = 2  // 계속 자동으로 초점 조정
    }
```

### 프로젝트 코드
```swift
/// 부드러운 초점 전환 촬영 세팅
    private func configureSmoothFocus(for device: AVCaptureDevice) {
        do {
            try device.lockForConfiguration()

            // 자동 초점 세부설정
            if device.isSmoothAutoFocusSupported {
                device.isSmoothAutoFocusEnabled = true
            }

            // 자동 초점
            if device.isFocusModeSupported(.continuousAutoFocus) {
                device.focusMode = .continuousAutoFocus
            }

            // 자동 노출
            if device.isExposureModeSupported(.continuousAutoExposure) {
                device.exposureMode = .continuousAutoExposure
            }

            자동초점 적용 범위 제한 설정
            if device.isAutoFocusRangeRestrictionSupported {
                device.autoFocusRangeRestriction = .none
            }

            device.unlockForConfiguration()
        } catch {
            print("부드러운 초점 설정 오류: \(error)")
        }
    }
```

### SmoothAutoFocus vs 그냥 AutoFocus

| 항목           | `autoFocus`                                      | `smoothAutoFocus`                                                  |
|----------------|--------------------------------------------------|--------------------------------------------------------------------|
| 동작 방식     | 빠르게 초점을 맞춤 (즉시 반응)                        | 부드럽고 느리게 초점을 조정                                              |
| 목적         | 빠른 반응이 중요한 경우                               | 영상 촬영 시 포커스 이동이 눈에 띄지 않게 부드럽게 하기 위함                    |
| 용도         | 사진 촬영, 순간 포커싱                                | 영상 촬영 시 자연스러운 전환을 위해                                       |
| 지원 여부     | 거의 모든 장치에서 지원                               | 일부 장치에서만 지원<br/>(`AVCaptureDevice.isSmoothAutoFocusSupported`) 확인 필요 |

#### 정리하자면 살짝 좀 더 섬세한 autoFocus라보시면된다. autoFocus는 반응은 빠르지만 간혹가다 <포커스 튐>현상이 일어날 확률이 높은것이라고 보시면 된다.



#### 1. smoothAutoFocus활성화
초점 전환 방식을 smoothAutoFocus로 활성화
```swift
if device.isSmoothAutoFocusSupported {
    device.isSmoothAutoFocusEnabled = true
}
```

### 2. continuousAutoFocus 활성화
자동으로 초점을 계속 맞추는 방식입니다. 기본 `.autoFocus`모드는 초점을 딱 한번 맞추고 고정이 되는 것인데, `continuousAutoFocus`는 지속적으로 , 그리고 자동으로 조정을 수행하는 것입니다. f
영상 촬영시 효율적
```swift
if device.isFocusModeSupported(.continuousAutoFocus) {
    device.focusMode = .continuousAutoFocus
}
```

### 3. continuousAutoExposure
노출은 초점설정과 상당히 유사한데, 마찬가지로 크게 3가지가 있고, 추가로 custom이 포함된 enum을 갖고 있다. 
```swift
 @available(iOS 4.0, *)
    public enum ExposureMode : Int, @unchecked Sendable {

    case locked = 0
    case autoExpose = 1
    case continuousAutoExposure = 2
    @available(iOS 8.0, *)
    case custom = 3
}
```

### 4. 자동초점 적용 범위 제한 설정
```swift
if device.isAutoFocusRangeRestrictionSupported {
    device.autoFocusRangeRestriction = .none
}
```

#### `autoFocusRangeRestriction` 타입은 다음과 같다. 
```swift
@available(iOS 7.0, *)
public enum AutoFocusRangeRestriction : Int, @unchecked Sendable {
    case none = 0 // 제한 없음 (가까운 곳~먼 곳 다 초점 가능)
    case near = 1 // 가까운 곳만 초점
    case far = 2 // 먼 곳만 초점
}
```

---

## 터치로 초점 맞추기 (focusAtPoint)

### 프로젝트 코드
```swift
/// 터치한 위치값에 대한 초점을 조정하는 메소드
       func focusAtPoint(_ point: CGPoint) {
        guard let device = videoDeviceInput?.device else { return }

        do {
            try device.lockForConfiguration()

            // 포인트 설정
            device.focusPointOfInterest = point
            device.exposurePointOfInterest = point

            // point에 접근할때 포커스모드 재설정
            if device.isFocusModeSupported(.continuousAutoFocus) {
                device.focusMode = .continuousAutoFocus
            }

            device.unlockForConfiguration()
        } catch {
            print("디바이스 설정 변경오류\(error)")
        }
    }
```

#### 중복 코드 ?
```swift
if device.isFocusModeSupported(.continuousAutoFocus) {
                device.focusMode = .continuousAutoFocus
}
```
이부분이  `configureSmoothFocus`메소드의 코드와 중복이지않나? 보실 수도 있을 것 같은데, 해당 부분을 제거하고 촬영을 진행해본결과 focus해야할 좌표가 바뀌면은 이에대한 포커스모드도 명시적으로 선언을 해줘야하는 것으로 추정된다. (이후 테스트 후 보완예정)

### 주의 / 카메라 설정을 변경하기전에는 지원 여부를 항상 확인 한 후에 적용하도록 해야한다.
```swift
// 모든 설정 전에 지원 여부 확인!
if device.isSmoothAutoFocusSupported {
    device.isSmoothAutoFocusEnabled = true
}

if device.isFocusModeSupported(.continuousAutoFocus) {
    device.focusMode = .continuousAutoFocus
}
```
