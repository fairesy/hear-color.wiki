####150730

숙제로 설계해봤던 api는 이런 모양새였다.

```javascript
/*
오디오를 입력받아 원하는 '모양'으로 시각화한다 

[input]
    audio file
    option
        + type : wave | bar |
        + size : (width, height)
        + color : (bg, visualizer)

[output]
    canvas
*/

var audio = new Audio();

//1 option을 오브젝트로 전달??? (visualizer === canvas)
var visualizer = new Visualizer(audio, {options});            

//2 중간단계를 거쳐서??
var visualizer = new Visualizer(audio);
visualizer.size = [ width, height ];
visualizer.type = "bar";
var visualizer_canvas = visualizer.execute();
```

그런데 이게, 라이브러리라기보다는 자꾸 서비스의 화면을 생각하다보니 꼬였다.

내가 하고 싶은건 정리하자면 이 두 가지다. 
* 오디오를 제어한다 : [input] audio - [output] 분석한 데이터. 제어할 수 있는 데이터
* 오디오 데이터를 그린다 : [input] audio data - [output] canvas  

근데 이 두 개가 섞여서 문제였다. 쓰는걸 편하게 하고싶으니 뭔가 오디오만 딱 넣으면 짜란-하고 쓰는 사람이 원하는 비주얼라이저를 내뱉어주는 라이브러리를 만들고 싶은데 저 두 작업을 한꺼번에 하는 api라 하니.....

 option을 정하는 것도 꼬이고, 인풋 아웃풋도 미묘하게 꼬이고, 메소드들 만드는 것도 싹 다 머릿속에서 꼬여서 스터디 시간에 이러저러해서 꼬였다고 발표했다.   

그래서 일단은 단계를 나누어서, 
#####"오디오를 제어한다"
에 해당하는 라이브러리를 만드는 것을 일차 목표로 정했다. 

visualizer.js 코드에서
```javascript
analyser.getByteFrequencyData(dataArray);
```
의 결과값을 내주는 부분 정도를 추상화하는 걸 기본 컨셉으로, html5 audio wrapping library를 일단 만드는 것으로. 

그러니까,
####api (for audio api wrapper)
```
[input] audio (file/tag)
[output] audio controller
        플레이어 제어 : play / pause / loop / etc
        데이터 제어 : getFrequencyData / getLowPart / getHighPart / etc
        (데이터 제어는 비주얼라이저에서 가져다 쓰기에 편리한 형식을 궁리하여 만들어본다)
```