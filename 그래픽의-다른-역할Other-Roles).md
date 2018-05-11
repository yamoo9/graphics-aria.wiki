ARIA 1.1 [[WAI-ARIA-1.1](https://www.w3.org/TR/graphics-aria-1.0/#bib-WAI-ARIA-1.1)]에 정의된 다음 핵심 ARIA 역할은 그래픽에 주석을 다는 것과 관련이 있습니다.

- [`img`](https://www.w3.org/TR/wai-aria-1.1/#img)는 분할 할 수 없는 전체로 인식되는 하나의 그래픽을 정의합니다. [`graphics-document`](https://www.w3.org/TR/graphics-aria-1.0/#graphics-document)와 달리 이미지는 탐색(내비게이션) 할 수 있거나 인터랙티브 한 하위 콘텐츠를 포함 할 수 없습니다. 그리고 [`graphics-symbol`](https://www.w3.org/TR/graphics-aria-1.0/#graphics-symbol)과 달리 이미지는 시각에 장애가 있는 사용자에게 그 의미를 온전히 전달하기 위해 상세한 텍스트 설명이 필요할 수 있습니다.

- [`figure`](https://www.w3.org/TR/wai-aria-1.1/#figure)는 콘텐츠(그래픽 포함)를 포함하는 컨테이너 요소를 정의할 때 사용합니다. `figure`는 종종 `img` 또는 `graphics-document` 역할을 가진 하나 이상의 요소를 포함하지만 텍스트 캡션, 크레딧(credits) 또는 기타 관련 내용을 포함 할 수도 있습니다.

다음 예제는 `img`, `figure`, `graphics-document`의 적절한 사용 방법을 보여줍니다.

<br>

### 예제 6

HTML5 문서에서 인라인 SVG는 때때로 매우 작은(atomic) 이미지를 나타낼 수 있습니다. 그래픽이 텍스트 흐름의 일부인 경우 첫 번째 예와 같이 이 역할로 충분합니다.

[<img src="https://preview.ibb.co/nnb5RJ/2018_05_11_4_40_16.png" alt="반복되는 SVG 그래디언트는 spreadMethod 속성을 사용하여 정의됩니다. repeat 값은 색상 정지(color stop)가 처음부터 끝까지 같은 순서로 반복되도록 합니다.">](https://www.w3.org/TR/graphics-aria-1.0/img/img-role-for-svg.html)

```html
<p>반복되는 SVG 그래디언트는 <code>spreadMethod</code> 속성을 사용하여 정의됩니다. <code>repeat</code> 값은 색상 정지(color stop)가 처음부터 끝까지 같은 순서로 반복되도록 합니다.</p>

<svg class="inline-example" role="img">
    <title>반복되는 선형 그레디언트</title>
    <desc>그레디언트가 어두워지면서 서서히 빛으로 변한 다음 다시 빠르게 어두워집니다. 이 패턴은 왼쪽에서 오른쪽으로 4번 반복됩니다. 매번 큰 영역에 걸쳐 밝게 빛난 다음 짧은 공간에서 어두워집니다.</desc>
    <linearGradient id="repeat" x2="25%" spreadMethod="repeat">
        <stop offset="0"   stop-color="black" />
        <stop offset="0.8" stop-color="white" />
        <stop offset="1"   stop-color="black" />
    </linearGradient>
    <rect width="100%" height="100%" fill="url(#repeat)" />
</svg>
```


<br>