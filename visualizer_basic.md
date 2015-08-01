###150721. 
basic visualizer 만들기.
[MDN에 튜토리얼](https://developer.mozilla.org/en-US/docs/Web/API/Web_Audio_API/Visualizations_with_Web_Audio_API)이 잘 되어있길래, "오! 그대로 하면 되겠군!!"이라고 하여 그대로 해보았지만 돌아가지 않았다.

audio소스에서 데이터를 뽑아내기 위해서, AnalyserNode가 필요합니다. 
이 노드를 만들기 위해 AudioContext.createAnalyser() 를 사용합니다.

```
var audioCtx = new (window.AudioContext || window.webkitAudioContext)();
var analyser = audioCtx.createAnalyser();
```

만들어진 analyser를 오디오 소스와 연결합니다.

```
source = audioCtx.createMediaStreamSource(stream);
source.connect(analyser);
analyser.connect(distortion);
```

analyzer는 fft를 사용하여 특정 주파수 대역의 오디오 데이터를 가지고 옵니다. 
AnalyzerNode.fft 프로퍼티 값에 별도로 지정해주거나, 지정된 값이 없으면 2048이 기본값으로 들어가게 됩니다.
+AnalyserNode.minDecibels, AnalyserNode.maxDecibels 와 같은 값을 사용해서 fft 데이터의 스케일 범위를 정할 수도 있습니다.
+또는 데이터를 평균화하기 위해 사용하는 상수값을 지정하기 위해 AnalyserNode.smoothingTimeConstant 속성을 사용할 수도 있습니다.

데이터를 가져오기 위해 
frequency : AnalyserNode.getFloatFrequencyData()와 AnalyserNode.getByteFrequencyData()를 사용합니다.
waveform : AnalyserNode.getByteTimeDomainData(), AnalyserNode.getFloatTimeDomainData()
이 메소드들은 데이터를 특정한 배열에 복사해넣기 때문에, 이것들을 실행한 결과값을 받기 위해서는 새로운 배열을 만들어야 합니다. 
하지만 자바스크립트의 표준 배열을 만들면 안됩니다.
32-bit 부동소수점 숫자들, 혹은 8-bit unsigned integer들을 반환하기 때문에 각각의 경우에 따라 Float32Array나 Uint8Array를 만들어서 받아야합니다.

예시에서는 fft size를 2048이라고 하고, 
AnalyserNode.frequencyBinCount 값으로 bufferLength를 구합니다. fft size의 반에 해당하는 값이죠.
그리고 Uint8Array를 그 크기만큼 생성합니다. 이건 우리가 그 fft size에 대해서 얼만큼 많은 data point에서 데이터를 가지고 올지를 결정합니다.

```
analyser.fftSize = 2048;
var bufferLength = analyser.frequencyBinCount;
var dataArray = new Uint8Array(bufferLength);
```

실제로 데이터를 가지고 와서 배열에 넣기 위해서 아까 말한 메소드들 중에서 원하는 데이터타입으로 반환해주는 메소드를 사용합니다.
analyser.getByteTimeDomainData(dataArray);

여기까지 하면 우리는 오디오의 데이터를 배열 형태로 가지고 있게 됩니다. 
이 데이터들을 가지고 어떤 형태로든 visualize할 수 있는 것이죠.

막대그래프로 visualize한 예시를 볼까요.

첫번째로, analyser와 data array를 다시 설정합니다. 

```
analyser.fftSize = 256;
var bufferLength = analyser.frequencyBinCount;
console.log(bufferLength);
var dataArray = new Uint8Array(bufferLength);
```

draw()함수를 만든 다음, requestAnimationFrame()을 사용해서 데이터가 계속해서 업데이트될 수 있도록 합니다. 

```
function draw(){
	drawVisual = requestAnimationFrame(draw);

	analyser.getByteFrequencyData(dataArray);
	canvasCtx.fillStyle = rgb(255,255,255);
	canvasCtx.fillRect(0,0,WIDTH,HEIGHT);

	barWidth를 캔버스의 너비를 bar의 갯수(buffer length)로 나눈 값으로 설정합니다.
	var barWidth = (WIDTH / bufferLength) * 2.5;
	var barHeight;
	var x = 0;

	//for루프를 돌면서 data array의 값과 barHeight가 같도록 만듭니다. 
	//x 픽셀 위치에 barWidth만큼의 너비에 barHeight만큼의 높이를 가지는 바를 그립니다.  
	for (var i = 0; i < bufferLength; i++) {	
		barHeight = dataArray[i] / 2;
		canvasCtx.fillStyle = 'rgb(' + (barHeight + 100) + ',50,50)';
		canvasCtx.fillRect(x, HEIGHT - barHeight/2, barWidth, barHeight);

		x += barWidth + 1;
	}
}
```

문제는 오디오 컨텍스트에서 가지고 오는 createMediaStreamSource()함수에 매개변수로 들어가는 stream이 어디서 나오는 건지 알 수가 없다는 거다. 뜬금없이 등장했는데 찾아보니 media element를 넣으면 된다고 하길래 

```
var audio = new Audio();
audio.src = "./sample.mp3";
source = audioCtx.createMediaStreamSource(audio);
```
이렇게 넣어봤지만 

```
Uncaught InvalidStateError: Failed to execute 'createMediaStreamSource' on 'AudioContext': invalid MediaStream source(anonymous function)
```
이런 에러만 계속해서 뜨고.......
예제를 찾아보면 다들 여전히 아무데서도 등장한 적 없는 stream을 잘만 쓰고.....

내일 찾아봐야지


###150723.

이틀동안 저 이상한 문제들을 해결을 못하고,
껍데기뿐인 데모를 했다. 
JS스터디에서 찬진오빠와 함께 invalid MediaStream 문제를 해결했다.

첫번째는 createMediaStreamSource() 를 실행하는 때에 오디오가 로드가 되질 않아서,
두번째는 CORS 문제 때문에
제대로 돌아가질 않았었는데,

load이벤트를 걸고 그 콜백 안에서 메소드를 불러서 해결.
```
    "DOMContentLoaded"와 "load"이벤트의 차이도 까먹어서 새삼 확인 
    "DOMContentLoaded" : 문서의 뼈대만 완성되었을 때.
    "load" : src에 있는 경로들에서 컨텐츠까지 다 로드되었을 때.
```
CORS는 python SimpleHTTPServer를 돌려서 해결했다. 

이 파일은 ~~demo/problem_solving.html.~~ demo/visualizer.html & demo/visualizer.js.

~~근데 왜 또 다른 파일 만들어서 거의 그대로 쓰는데 안되는거지...............~~

일단 WEEK01 끝.

![현재상황](https://github.com/fairesy/hear-color/blob/master/introduction/150723_basic_visualizer.png)
