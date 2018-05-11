### graphics-object (role)

[graphics-document](https://github.com/yamoo9/graphics-aria/wiki/%EA%B7%B8%EB%9E%98%ED%94%BD-%EB%AC%B8%EC%84%9C-(graphics-document)-%EC%97%AD%ED%95%A0) 섹션의 개별 객체 또는 하위 컴포넌트(구성요소)에 의미를 부여합니다. 그래픽 객체는 중첩된 하위 컴포넌트를 가질 수 있습니다.

연결되지 않은 객체의 집합(collection)을 나타내는 컨테이너 요소에는 그룹([`group`](https://www.w3.org/TR/wai-aria-1.1/#group)) 또는 목록([`list`](https://www.w3.org/TR/wai-aria-1.1/#list)) 역할을 제공해야 합니다. 의미를 갖지 않고, 부모 요소에 의해 제공된 의미 컨텍스트를 변경하지 않는 그룹화 요소들에 [`none`](https://www.w3.org/TR/wai-aria-1.1/#none) 또는 [`presentation`](https://www.w3.org/TR/wai-aria-1.1/#presentation) 역할을 설정하면 안됩니다.

`graphics-document`와 달리 `graphics-object`는 자체 포함할 필요가 없으며 탐색을 위한 새로운 컨텍스트를 설정하지 않습니다. 그러나 유저 에이전트(UA)와 보조 기술(AT)은 사용자(특히 보는데 장애가 있는 사용자)가 중첩된 구조((계층 구조)를 탐색하는 방법을 제공해야 합니다.

<br>

> **NOTE**<br><br>
> ARIA 1.0 사양을 기반으로 유저 에이전트(UA)와 보조 기술(AT)을 지원하기 위해 제작자는 `group` 역할을 대체하는(fallback) 값으로 `role = "graphics-object group"`과 같이 속성 값을 적용할 수 있습니다. 

<br>

#### 예제 1

전기 회로를 그린 SVG 다이어그램은 간단한 그래픽 문서입니다.

<img src="https://www.w3.org/TR/graphics-aria-1.0/img/circuit-diagram.svg" alt width="540">

```svg
<svg xmlns="https://www.w3.org/2000/svg" 
     width="400" height="200" viewBox="0 0 200 100"
     role="graphics-document document">

     <title>간단한 회로(simple circuit)</title>
     <desc>1개 소스, 1개 스위치 및 1개 부하를 갖는 회로</desc>

     <style type="text/css">
        /* 생략 */
     </style>

     <g id="battery-1" role="graphics-symbol img"
        aria-roledescription="source" aria-label="배터리(battery)"
        transform="translate(20,50)">
        <path d="M-15,-5 h30 M-5,5 h10"/>
     </g>

     <path id="wire-1" role="graphics-symbol img"
          aria-label="와이어 연결(wire connecting)"
          aria-labelledby="wire-1 battery-1 switch-1"
          class="wire" d="M20,45 V20 H90"/>

     <!-- 스위치, 더 많은 전선 및 전구를 나타내는 그래픽 코드 -->

</svg>
```

<br>

##### 특징(Characteristics)

특성 | 값
--- | ---
상위 클래스 역할 | [`document`](https://www.w3.org/TR/wai-aria-1.1/#document)
관련 개념 | [`graphics-object`](https://www.w3.org/TR/graphics-aria-1.0/#graphics-object)<br>[`img`](https://www.w3.org/TR/wai-aria-1.1/#img)<br>[`article`](https://www.w3.org/TR/wai-aria-1.1/#article)
상속된 상태, 속성 | [`aria-atomic`](https://www.w3.org/TR/wai-aria-1.1/#aria-atomic)<br>[`aria-busy (state)`](https://www.w3.org/TR/wai-aria-1.1/#aria-busy)<br>[`aria-controls`](https://www.w3.org/TR/wai-aria-1.1/#aria-controls)<br>[`aria-current (state)`](https://www.w3.org/TR/wai-aria-1.1/#aria-current)<br>[`aria-describedby`](https://www.w3.org/TR/wai-aria-1.1/#aria-describedby)<br>[`aria-details`](https://www.w3.org/TR/wai-aria-1.1/#aria-details)<br>[`aria-disabled (state)`](https://www.w3.org/TR/wai-aria-1.1/#aria-disabled)<br>[`aria-dropeffect`](https://www.w3.org/TR/wai-aria-1.1/#aria-dropeffect)<br>[`aria-errormessage`](https://www.w3.org/TR/wai-aria-1.1/#aria-errormessage)<br>[`aria-expanded (state)`](https://www.w3.org/TR/wai-aria-1.1/#aria-expanded)<br>[`aria-flowto`](https://www.w3.org/TR/wai-aria-1.1/#aria-flowto)<br>[`aria-grabbed (state)`](https://www.w3.org/TR/wai-aria-1.1/#aria-grabbed)<br>[`aria-haspopup`](https://www.w3.org/TR/wai-aria-1.1/#aria-haspopup)<br>[`aria-hidden (state)`](https://www.w3.org/TR/wai-aria-1.1/#aria-hidden)<br>[`aria-invalid (state)`](https://www.w3.org/TR/wai-aria-1.1/#aria-invalid)<br>[`aria-keyshortcuts`](https://www.w3.org/TR/wai-aria-1.1/#aria-keyshortcuts)<br>[`aria-label`](https://www.w3.org/TR/wai-aria-1.1/#aria-label)<br>[`aria-labelledby`](https://www.w3.org/TR/wai-aria-1.1/#aria-labelledby)<br>[`aria-live`](https://www.w3.org/TR/wai-aria-1.1/#aria-live)<br>[`aria-owns`](https://www.w3.org/TR/wai-aria-1.1/#aria-owns)<br>[`aria-relevant`](https://www.w3.org/TR/wai-aria-1.1/#aria-relevant)<br>[`aria-roledescription`](https://www.w3.org/TR/wai-aria-1.1/#aria-roledescription)
이름 | author
접근 가능한 이름 필요 | true
자식 요소 표현화(Children Presentational) | false