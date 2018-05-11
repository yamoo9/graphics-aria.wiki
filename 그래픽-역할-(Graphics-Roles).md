이 섹션은 WAI-ARIA 역할([role](https://www.w3.org/TR/graphics-aria-1.0/#dfn-role)) 분류([taxonomy](https://www.w3.org/TR/graphics-aria-1.0/#dfn-taxonomy))에 대한 추가 사항을 정의 하고 모든 역할의 특징과 속성을 설명합니다. 이 모듈에서 제공하는 필드에 대한 설명은 [ARIA 역할](https://www.w3.org/TR/wai-aria-1.1/#roles)을 참고하세요.

그래픽을 사용해 모든 요소를 ​​표시하고 탐색하면, 이해하고 사용하기가 더 어려워지는 경우가 많습니다. 이런 경우 [`none`](https://www.w3.org/TR/wai-aria-1.1/#none), [`presentation`](https://www.w3.org/TR/wai-aria-1.1/#presentation) 역할 속성을 사용해 문서의 접근성 트리(Accessibility Tree) 구조에서 제외 할 수 있습니다. 이 역할을 가진 요소는 마치 자식 또는 텍스트 콘텐츠가 부모 요소에 직접 포함된 것처럼 보조 기술에서 읽지 않게 처리합니다. 뿐만 아니라 [`img`](https://www.w3.org/TR/wai-aria-1.1/#img), [`graphics-symbol`](https://www.w3.org/TR/graphics-aria-1.0/#graphics-symbol) 역할 속성을 부모 요소에 설정하면, 모든 자식 요소를 DOM의 접근성 트리 구조에서 제외시킬 수 있습니다.

**WAI-ARIA 역할 속성 사용 예**<br>

```html
<!-- 접근성 트리에서 제외 처리 -->

<div role="none"> ... </div>

<div role="presentation"> ... </div>

<div role="img"> ... </div>

<div role="graphics-symbol"> ... </div>
```

즉, 역할 속성 테이블의 "Children Presentational" 값으로 처리된 것입니다. 마지막으로 SVG 같은 그래픽 언어를 사용할 때 의미있는 데이터가 포함되어 있지 않아 접근성이 반영되지 않은 경우가 있습니다. SVG 접근성 API의 매핑 사양인 [[SVG-AAM-1.0](https://www.w3.org/TR/graphics-aria-1.0/#bib-SVG-AAM-1.0)]에 정의되어 있습니다.

참고로 프레젠테이션으로 사용된 요소에 인터랙션, 접근 가능한 속성 또는 대체 텍스트를 할당하면 안됩니다. `none` 또는 `presentation` 역할이 부여된 요소는 인터랙티브 요소 또는 WAI-ARIA 상태 및 특성을 가진 요소에 대한 역할을 무시하여 처리하기 때문입니다.