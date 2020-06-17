출처 : https://www.electronics-tutorials.ws/blog/7-segment-display-tutorial.html

![](https://github.com/chanystar/arduino/blob/master/7_segmentDisplay/1.PNG)

### LED 또는 발광 다이오드는 광자 형태로 빛 에너지를 방출하는 고체광학 PN 접합 다이오드이다.

***

광자의 방출은 다이오드 접합이 순방향 바이어스일 때 발생한다. 순방향 바이어스는 외부 전압에 의해 다이오드 접합을 가로질러 전류를 흐르게 하는 것을 의미한다. 전자 공학에서는 이러한 과정을 전기발광(electroluminescence, EL)이라고 한다.

청색부터 적색까지 LED에 의해 방출된 실제 색상은 방출된 광자의 스펙트럼 파장에 의해 결정된다. 방출된 광자는 그 자체로 다양한 불순물의 혼합에 따라 결정되는데, 이러한 혼합은 광자를 생산하는 데 사용된 반도체 물질들에 의해 구성된다.

발광 다이오드는 기존의 전구 및 램프에 비해 작은 크기, 긴 수명, 다양한 색상, 저렴한 가격, 쉬운 사용 등 많은 장점을 가지고 있다. 뿐만 아니라 다양한 전자 부품 및 디지털 회로와 쉽게 상호작용한다.

발광다이오드의 주요 장점은 작은 집적회로 사이즈다. 이러한 작은 사이즈로 인하여 여러개의 집적회로들이 하나의 작고 아담한 패키지 안에서 서로 연결될 수 있고, 일반적으로 "7-segment Display" 로 불린다.

![](https://www.electronics-tutorials.ws/wp-content/uploads/2018/05/articles-7-segment-display.jpg)

"7-segment Display" 는 그림과 같이 하나의 사각형안에서 7개의 LED로 구성된다. 각각의 LED는 segment로 불러진다. 왜냐하면 불이 켜진 segment 는 숫자의 일부를 형성하여 표시되기 때문이다. 추가로 8번째 LED는 종종 같은 패키지내에서 소수점을 표시하기 위해 사용된다. 두개 또는 더 많은 "7-segment display" 들이 10보다 더 큰 수를 표시하기 위해 함께 연결된다.

디스플레이에서 7개의 LED 중 각각은 사각형 플라스틱 패키지에서 외부로 나온 핀들과 서로 연결되어 있다. 이 각각의 LED 핀에는 각각의 LED를 나타내는 a 부터 g 까지 라벨링 된다. 각가의 led는 서로 연결되어 하나의 공통 핀을 형성한다.

따라서 특정한 명령으로 순방향 바이어스인 LED segment 중 몇 개는 불이 켜질 것이고, 나머지는 불이 꺼질 것이다. 이 때, 특정 명령으로 디스플레이에서 원하는 숫자 또는 문자 패턴을 생성할 수 있고, "7-segment Display" 의 십진수인 0~9 를 표시할 수 있다.

디스플레이 공통 핀은 일반적으로 어떤 유형의 "7-segment display" 인지 식별하기 위해 사용된다. 각각의 LED 는 두개의 연결 핀을 가지고 있는데, 하나는 "Anode", 다른 하나는 "Cathode"라고 불린다. "따라서 LED 7-segment display" 의 두 가지 타입은 : Common Cathode(CC), Common Anode(CA) 이다.

두 디스플레이의 차이점은 이름에서 알 수 있듯이, CC는 7-segment 의 cathode(음극) 들이 모두 연결되어 있고, CA는 7-segemnt의  anode(양극)가 모두 연결되어 있고, 다음과 같이 불이 켜진다.

1. CC(Common Cathode) : 공통 음극 디스플레이에서 LED segment 의 cathode 들은 논리적으로 "0" 또는  ground 에 연결되어 있다. 각각의 segment 들은 "HIGH" 또는 논리적으로 "1" 이 적용되면 불이 켜진다. 이 때, 각각의 Anode 터미널들은 전류를 제한하는 저항을 통해 순방향 바이어스 된다.

![](https://github.com/chanystar/arduino/blob/master/7_segmentDisplay/2.PNG)

2. CA(Common Anode) : 공통 양극 디스플리에서 LED segment 의 연결된 anode들은 논리적으로 "1"로 연결되어 있다. 각각의 segment 들은 하나의 ground, 논리적으로 "0" 또는 "LOW" 에 의해 불이 켜진다. 이때, 특정한 segment(a~g)의 Cathode로 적절히 전류를 제한하는 저항을 통해 이뤄진다.
 
![](https://github.com/chanystar/arduino/blob/master/7_segmentDisplay/3.PNG)

일반적으로 CA 가 인기가 많다. 그 이유는 많은 논리적인 회로들이 전류를 "source(방출)" 할 수 있는 것보다 "sink(수용)" 할 수 있기 때문이다. 또한 LED를 반대로 연결하는 것과 같이 CC display 는 하나의 회로에서 CA display 직접 교체되지 않기 때문에 직접 교체하는  경우, 발광이 발생하지 않는다. 

표시되는 십진수에 따라 LED의 의 특정 세트는 순방향 바이어스이다. 예를들어, 숫자 0 을 표시하기 위해 우리는 여섯개의 LED segment(a,b,c,d,e, and f) 의 불을 켜야 할 필요가 있다. 따라서 다양한 숫자를 그림과 같이 7-segment display를 사용하여 표시할 수 있다.

![](https://github.com/chanystar/arduino/blob/master/7_segmentDisplay/4.PNG)

그러면 하나의 "7-segment display" 에 대해 우리는 진리표를 만들 수 있다. 이 진리표는 아래와 같이 0부터 9까지 십진수를 명령에 의해 "7-segment display"에 표시할 수 할 수 있다.

![](https://github.com/chanystar/arduino/blob/master/7_segmentDisplay/5.PNG)

## Driving a 7-segment Display

"7-segment display"가 하나의 display 로 간주 될 수 있지만, 여전히 하나의 패키지 안에 7개의 개별적인 LED 이다. 이러한 LED는  과전류로부터 보호가 필요하다. LED 들은 순방향 전류에 비례하여 방출된 광자의 양과 함께 순방향 바이어스 인 경우에만, 빛을 생성한다.

대략 선형으로 전류가 증가함에 따라 LED의 광자의 세기가 증가한다는 것을 의미한다. 그래서 이 순방향 전류는 LED segment  의 손상을 방지하는 외부 저항에 의해 안전한 값으로 조절하고 제한하여야 한다.

순방향 전압은 빨간색 LED를 가로질러 매우 낮으며, 약 2~2.2v이다(파란색과 하얀색 LED 들은 3.6  volt 로 높을 수 있다). 적절하게 빛을 내기 위해서, LED segment 들은 하나의 voltage source 에 연결되어야 한고, 이 순방향 전압값을 초과하고, 원하는 값에 따른 순방향 전류를 제한하기 위해 사용된 하나의 직렬저항에 연결되어야 한다.

일반적으로 빨간색의 7-segment display 표준은 각 LED segment 가 적절히 빛을 내기 위해 약 15mA에 맞춰야 한다. 그래서 5V 디지털 논리 회뢰에서 전류를 제한하는 저항의 값은 가장 높은 선호 값으로 약 200옴(5v-2v)/15mA, or 220옴이 될 것이다. 

따라서  display 의 segment 들이 어떻게 연결되는지 이해하려면 아래 회로를 이해하세요.

![](https://github.com/chanystar/arduino/blob/master/7_segmentDisplay/6.PNG)


***

이번 예제에서는 CA display의 segment 들이 어떻게 스위치를 사용하여 빛을 낸다. 스위치를 누르면, 전류는  LED의 "a" segment 를 통해 전류가 흐르는 회로를 구성할  것이다. 이 때, segment 는 'a'핀과 0 volt 에 연결된 저항에 전류가 흐른다. 그 후 오직 'a' segment 만 켜질 것이다. 그래서 CA display 에서 LED segement 를 활성화 시키기 위해서 'a'의 LOW 설정이 필요하다. 

그러나 display에서 숫자 "4"가 표시되길 원한다고 가정해봅시다. 그러면 스위치를 누르면 b,c,f,g 와 해당 LED segment 들과 상호연결되어 빛을 낼 것이다. 마찬가지로 "7"은 a,b,c 가 빛을 낼 것이다. 그러나 7-segment display를 각가의 스위치를 이용하여 빛을 내는 것은 매우 실용적이지 않다.

7-segment display들은 보통 CMOS 4511과 같은 7-segment decoder/driver로 알려진 특별한 집적회로에 의해 구동된다. 이러한 7-segment display driver 는 이진수로 코드된 십진수 또는 BCD로 알려져 있다. BCD는 CA와 CC display들에 빛을 내게 할 수 있다. 그러나 널리 사용되는 TTL7447 처럼 많은 싱글 또는 듀얼 display driver들을 이용할 수 있다.

이 BCD-to-7 segment decoder/driver 는 각각 1, 2, 4, 8의 이진수 가중치의 자릿 수로  입력 값으로 라벨되어진 A,B,C,D 를 취하고, 7개의 출력값은 숫자 LED display 의 10진수를 표시하기위해 적절한 segment 들에 전류를 흐르게 할 것이다. 

CD4511 의 디지털 출력들은 보통 CMOS 출력들과 다르다. CD4511은 색깍이 다른 LED diplay들을 사용하고 구동시키기 위해 직접 LED segment 에 25mA까지 제공할 수 있기 때문이다.

![](https://github.com/chanystar/arduino/blob/master/7_segmentDisplay/7.PNG)

----- 2020.06.17.










  






















 





