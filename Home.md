# WAI-ARIA 그래픽 모듈
W3C 표준 입후보안 - 2018.03.29

보조 기술(Assistive Technologies)은 장애인에게 적절한 정보를 전달하기 위해 문서 구조와 예상되는 동작에 대한 의미있는 정보가 필요합니다. 이 기술 규격은 웹 그래픽과 관련된 핵심 역할을 하는 [WAI-ARIA 1.1](https://www.w3.org/TR/wai-aria-1.1/) [[WAI-ARIA-1.1](https://www.w3.org/TR/graphics-aria-1.0/#bib-WAI-ARIA-1.1)] 모듈을 정의 합니다. 이를 통해 그래픽의 논리적인 구조를 기술할 수 있고, 보조 기술 사용자가 그래픽에 대한 정보를 얻을 수 있도록 도와줍니다. 

보조 기술은 시맨틱 네비게이션을 가능하게 하고 사용자에게 최적의 경험을 제공하기 위해 스타일링과 인터랙션 기능을 적용 할 수 있습니다. 이러한 기능은 HTML [[HTML5.2](https://www.w3.org/TR/graphics-aria-1.0/#bib-HTML52)]과 SVG [[SVG2](https://www.w3.org/TR/graphics-aria-1.0/#bib-SVG2)]에 정의된 그래픽, 문서 구조 요소를 보완합니다.

이 문서는 [WAI-ARIA 개요(Overview)](https://www.w3.org/WAI/intro/aria.php)에 설명된 WAI-ARIA 제품군의 일부입니다.

## 소개

WAI-ARIA는 웹 애플리케이션 접근성 및 서비스의 상호 운용성을 개선하기 위한 프레임워크(Framework)를 제공하는 기술 사양입니다. 웹 브라우저는 웹 컨텐츠의 접근성을 플랫폼 접근성 API에 맵핑(Mapping) 할 수 있습니다. 이를 통해 모든 플랫폼에서 웹 콘텐츠 접근성을 향상시킬 수 있습니다.

이 사양은 그래픽을 지원하도록 설계된 WAI-ARIA [[WAI-ARIA-1.1](https://www.w3.org/TR/graphics-aria-1.0/#bib-WAI-ARIA-1.1)]의 모듈 확장입니다. 이 사양의 목표는 다음과 같습니다.

**확장**. WAI-ARIA는 차트, 그래프, 지도, 기술 도면 및 다이어그램과 같은 구조화 된 그래픽을 의미적으로 확장 가능하도록 만들어 줍니다. SVG(Scalable Vector Graphics), Canvas 및 HTML과 같은 기타 마크업 언어의 CSS 스타일로 제작된 모든 그래픽에 적용 할 수 있습니다.

이 명세는 모든 구조화 된 그래픽이나 다이어그램에서 사용 되는 핵심 역할을 정의합니다. 도형(Shapes), 캔버스(canvases)와 같은 그래픽 마크업 요소를 설명하는데 사용할 수 있는 기본 역할을 설정합니다. 대체 텍스트를 제공하고 요소 간 관계를 나타내기 위해 WAI-ARIA 속성을 사용해 이미지와 다이어그램에 주석을 달기 위한 프레임워크를 제공합니다. 향후 작업은 이 프레임워크를 확장하여 차트나 지도와 같은 풍부한 데이터 그래픽(data-rich graphics)에 대한 보다 자세한 주석을 만들 수 있습니다.

