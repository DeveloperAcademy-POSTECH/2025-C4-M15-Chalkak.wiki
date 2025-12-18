
## 개요
같은 자세인데 다르게 인식하는 문제가 발견되었다.
무조건 다르게 인식하는 것은 아니었고, 상황에 따라 잘 될때도 잘 되지 않을 때도 있었다.
따라서 인식과 비교의 정확도를 개선해야 할 필요성을 느껴 진행하게되었다.

## 상황 분석
상황 : 첫 촬영 영상의 기준 자세를 저장해두고, 이후 촬영에서 사용자가 그 자세에 얼마나 맞추고 있는지 가이드 해주는 상황

첫 촬영시 클립(영상물)의 첫 프레임에서 사람을 인식해 referenceBoundingBox를 저장하고 두 번째 촬영부터는 실시간 카메라에서 사람을 인식해 liveBoundingBox를 얻고,
둘의 위치와 크기가 비슷하면 safearea를 무시하는 뷰 테두리 색상 변경을 통해서 피드백 해주는 구조이다.

<img width="200" alt="Screenshot 2025-12-18 at 10 43 43 AM" src="https://github.com/user-attachments/assets/b88d08e5-428f-418d-8c97-8793f10737ab" />

하지만 구현 후 테스트를 해보니,
기준이 되는 첫 촬영에서는 사람이 하반신만 잡히거나 위치가 애매하게 어긋나 있고 실시간 촬영에서는 전신이 안정적으로 잡히는 이상한 상태가 나왔다.

둘 다 동일하게 Vision으로 사람 객체를 인식하고 있었기 때문에, 다른 곳에서 원인을 찾아보고자 했다.


### 📌 파이프라인 차이 발견

앞서 설명한 것처럼 첫 촬영시 프레임에서 사람 인식, 이후 촬영부터는 실시간 카메라에서 사람 인식 하는 것에서 발생하는 인식도의 차이가 있었다.


(1) 기준(첫 촬영) 프레임

AVAssetImageGenerator → CGImage → CIImage
VNImageRequestHandler(ciImage:)로 Vision 요청

즉, 렌더링된 이미지(CIImage)를 Vision에 넘기고 있었음

(2) 실시간 카메라

AVCaptureVideoDataOutput → CMSampleBuffer → CVPixelBuffer
VNImageRequestHandler(cvPixelBuffer:orientation:)로 Vision 요청

즉, 카메라 원본 버퍼(pixelBuffer)를 바로 Vision에 넘김


### 💡 기준 프레임도 pixelBuffer 기반으로 통일함으로써 해결

기준 프레임도 실시간과 똑같이 CVPixelBuffer → Vision 흐름을 타게 만들기로 결정했다.
AVAssetImageGenerator로 여전히 CGImage / UIImage는 뽑되, 별도의 PixelBufferExtractor 유틸리티를 만들어서 활용했다.


> ❓ PixelBufferExtractor 역할

AVAsset에서 특정 시점의 CVPixelBuffer를 추출
-> 그 버퍼를 VNImageRequestHandler(cvPixelBuffer:orientation:)로 Vision에 넘긴다.

(1) 화면에 보여줄 프리뷰
AVAssetImageGenerator → CGImage → UIImage (UI용)

(2) Vision 분석용
AVAssetReader / CMSampleBuffer → CVPixelBuffer → Vision (인식용)

그 결과, Vision이 바라보는 픽셀 좌표계가 동일해지면서 기준 클립에서도 전신이 안정적으로 잡히기 시작했다.


### 📌 좌우 반전 문제

다음으로 튀어나온 문제가 좌우 반전 문제였다.

전면 카메라를 쓸 때
-> 사용자가 보기 좋게 화면은 좌우 반전되어 보임.
-> 윤곽선(outlineImage)도 이 기준에 맞춰 잘 반전되어 있었다.

Vision에서 받은 boundingBox를 그대로 쓸 때
-> 윤곽선과 바운딩 박스가 서로 반대로 어긋나 보이는 문제가 발생.

그래서 머리 위에 그려져야 할 박스가 몸 반대편에 표시되는 등 이상한 추출 결과들이 나왔다.

### 💡 해결

Vision의 boundingBox는 정규화된 좌표로 제공된다 (0~1, 왼쪽 아래 기준)
화면은 좌측 상단 기준이고, 전면 카메라일 때는 좌우가 반전되어 렌더링된다.

따라서 UserDefaults에 isFrontCamera 값을 저장해 두었다가 필요할때 읽어서
전면 카메라일 때만 boundingBox의 x를 좌우 반전시키도록 개선하였다.

``` swift
let box = observation.boundingBox

if savedIsFront {
    return CGRect(
        x: 1 - box.origin.x - box.size.width, // 좌우 플립
        y: box.origin.y,
        width: box.size.width,
        height: box.size.height
    )
} else {
    return box
}
```

그 결과, 전면 카메라에서도 윤곽선·원본 이미지·Bounding Box가 모두 같은 쪽을 바라보도록 정렬되었다.


### 📌 단일 평균 박스 비교의 한계

기존에는 비교 로직이 아주 단순했다.

``` swift
guard let ref = referenceBoundingBoxes.average(),
      let live = liveBoundingBoxes.average() else { ... }

isAligned = isLiveBoxAligned(with: ref, live: live)
```

위와 같은 형태로, Vision이 여러 박스를 반환하면,
여러 사람, 상·하반신 등 다양한 경우가 있을 수 있으니 전체 평균값을 이용해 한번만 비교하는 형태였다.

하지만 실제 테스트를 해보니,
어떤 프레임은 상반신 + 다리 등 여러 박스가 동시에 검출되었다.
평균을 내버리면 실제로는 아무런 객체가 존재하지 않는 어중간한 위치에 박스가 생기는 문제가 있었다.

### 💡 해결

사람 객체 인식 과정에서 프레임마다 변동이 존재한다.
또한, Vision이 상반신과 전신을 번갈아 잡기도 하기 때문에 단순히 평균값으로 비교하는것은 적합한 방식이 아니었던 것이다.

따라서 해당 문제를 해결하기 위해서 여러 가지 방식을 시도했다.

(1) 가장 큰 박스만 쓰기

여러 박스가 있어도 가장 넓은 박스만 사용해 비교하는 형태. (전신 감지일 확률이 높다고 보기 때문에)

-> 이 방식은 전신이 똑바로 서 있는 상황에서는 꽤 잘 맞았다.
-> 하지만 배경에 다른 사람이나 객체가 끼어들거나, Vision이 상체만 크게 잡는 상황이 생기면 여전히 이상한 결과가 발생하기도 했다.

(2) 패턴 기반으로 상·하반신 분리 시도

비율, 위치, 개수 패턴을 이용해서 상반신처럼 보이는 박스는 제외하고 전신으로 추정되는 박스만 기준으로 삼는 방식을 시도했다.

-> Vision의 결과 패턴이 환경(배경, 옷, 조명, 거리)에 따라 달라져서 전신과 상반신이 명확하게 구분되지 않았다.
-> 규칙이 복잡해지고, 신뢰성은 생각보다 높지 않았다.

(3) 다중 박스 정합 알고리즘

박스를 평균 내지 않고 각 박스끼리 서로 직접 비교해서 가장 비슷한 쌍을 찾는 방법을 시도했다.

``` swift
referenceBoxes: [CGRect]
liveBoxes: [CGRect]
```

위 내용처럼 기준 프레임과 실시간 프레임의 boundingBoxes를 모두 배열로 만들어 저장했다.
이후에 각 쌍에 대해 유사도 점수를 계산해서 점수가 가장 높은 쌍을 기준으로 정렬 여부를 판단하고자 했다.

중심점 거리 (center distance), 박스 면적 비율 (area ratio), 비율(aspect ratio) 유사도, IoU(Intersection over Union)
지표들을 활용해 아래와 같은 식으로 정합성을 판단했다.

- 면적 비율이 일정 범위 안인지
- 중심점 거리가 허용 오차 이내인지
- IoU가 어느 threshold 이상인지

> ❓ IoU란?
두 박스가 겹치는 영역 / 두 박스의 전체 합집합 영역을 계산한 값을 말한다.
0이면 전혀 안 겹침, 1이면 완전히 동일한 위치.
값이 1에 가까울수록 두 박스가 같은 위치라고 볼 수 있다.

이 조건들을 만족하는 가장 좋은 쌍을 “실제 사람 위치”로 간주하고 정렬 여부를 판단하게 개선했다.
그 결과, 평균값을 활용하는 것보다 훨씬 안정적이었다.

기준 프레임에서 상하반신과 노이즈 박스가 섞여 있어도 실시간 프레임에서 비슷한 전신 박스를 찾아내는데 성공했으며,
사용자가 같은 위치에 서 있으면, 화면 상에서도 알고리즘 상에서도 일관되게 결과가 나오게 되었다.
