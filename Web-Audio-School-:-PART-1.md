#####150731
nodeschool.io 에서 제공하는 Web Audio School을 순서대로 따라하고, 번역하였습니다. 

```
npm install -g web-audio-school
```
을 실행하여 web audio school을 설치하고, 커맨드라인에서 
```
> web-audio-school
```
을 입력하면, 서버가 실행되면서 튜토리얼을 시작할 수 있습니다. 

##Part I: Subtractive Synthesis
###00.Browser make sound!

[web audio API](https://developer.mozilla.org/en-US/docs/Web/API/Web_Audio_API)는 웹 상에서 오디오를 제어하는 강력하고 다양한 도구를 제공합니다. 
개발자는 이 API를 사용해서 
- 오디오 소스를 연결하고
- 오디오에 효과를 넣고
- audio visualization을 만들고
- panning같은 공간감을 위한 효과도 줄 수 있으며
이 외에도 다양한 일을 할 수 있습니다. 

이 튜토리얼에서는 '음악'을 위한 web audio api의 사용에 집중하려고 합니다.
하지만 여기에서 사용하는 개념들은 게임 사운드나 다른 용도로도 그대로 사용할 수 있습니다. 

####Introduction

모든 걸 하기 이전에, 우리는 AudioContext를 만들어야 합니다. 

AudioContext는 모든 브라우저(web audio를 지원하는 버전)에서 사용 가능한 global object입니다. 

```javascript
var audioContext = new AudioContext();
```

web audio api를 사용해서 사운드를 제어하기 위해, signal path를 구성하는 노드 그룹을 만드는 과정입니다. 

Inputs -> Effects -> Destination

####Generate a simple audio path

OscillatorNode는 
can generate an audio pitch at any frequency and all the basic wave shapes (sine, sawtooth, square, or triangle).

```javascript
var oscillator = audioContext.createOscillator();
oscillator.start(audioContext.currentTime);
oscillator.stop(audioContext.currentTime + 2); //2초 뒤에 멈춘다.
```

이렇게 만든 뒤에 스피커와 연결합니다.
```javascript
oscillator.connect(audioContext.destination);
```

####Waveform Shape
만들어진 oscillator의 파형은 [<code>oscillator.type</code>](https://developer.mozilla.org/en-US/docs/Web/API/OscillatorNode/type) 을 지정해서 바꿀 수 있습니다. 기본값으로는 'sine'이 들어가 있습니다. 

```javascript
oscillator.type = 'sine' | 'square' | 'triangle' | 'sawtooth' ;
```

###01. Play a pitched sawtooth wave

####Setting Oscillator Frequency (or not)

oscillator 노드는 [<code>frequency</code>](https://developer.mozilla.org/en-US/docs/Web/API/OscillatorNode/frequency) 속성을 가지고 있습니다. 
하지만 이걸 직접 설정하는 건 아무 소용이 없습니다. 그러니까
```javascript
oscillator.frequency = 200;
```
과 같은 코드는 아무 일도 하지 않아요. 
이는 <code>oscillator.frequency</code>가 [AudioParam](https://developer.mozilla.org/en-US/docs/Web/API/AudioParam)의 인스턴스이기 때문입니다. 

####Audio Params
Audio 노드가 가지고 있는 대부분의 프로퍼티-속성-은 AudioParam의 인스턴스들입니다. 이에 대해서는 나중에 좀 더 자세하게 보도록 하고, 지금은 일단 <code>param.value = 123</code>과 같은 형식만 알아두도록 합니다.

그러니까 oscillator의 frequency를 지정하고 싶다면 아까 위에서처럼 
```javascript
oscillator.frequency = 200; //이라고 하면 동작하지 않아요
```
대신에
```javascript
oscillator.frequency.value = 200; 
```
이라고 써야 합니다. 
이렇게 하면 oscillator의 frequency를 200Hz로 하겠다 라고 지정할 수 있어요.

###02. Chromatic Scale
####Mapping Frequencies to Musical Notes
Chromatic note frequencies are slightly tricky to calculate because the frequency doubles every octave (12 semitones) you go up.

<code>frequency</code>를 440에서 880으로 올리는 건 1옥타브를 올리는 것과 같습니다. 이걸 공식으로 만들면,

```javascript
baseFrequency * Math.pow(2, noteOffset / 12)
```
가 됩니다. 

이 공식에 따라 만약 middle A를 7semitone 올려서 E로 만들고 싶으면 다음과 같이 값을 바꿔줘야 합니다.
```javascript
oscillator.frequency.value = 440 * Math.pow(2, 7/12) //=659.225...
```
7semitone 내리는 건 다음과 같습니다.
```javascript
oscillator.frequency.value = 440 * Math.pow(2, -14/12) //=195.998...
```

####A slightly easier way
Oscillator 노드의 인스턴스는 [<code>detune</code>](https://developer.mozilla.org/en-US/docs/Web/API/OscillatorNode/detune)<code>AudioParam</code>도 가지고 있습니다. 

detune을 쓰면, 아까처럼 middleA에서 7semitone을 올려 E로 만들고 싶다고 하면, 다음과 같이 쓰면 됩니다. 

```javascript
oscillator.detune.value = 700 //noteOffset * 100
```

이 튜토리얼의 남은 섹션들에서는 detune을 사용하겠습니다.


###03. Play a short sequence of notes

####Scheduling Events
가장 처음에 보았던 것처럼, 우리는 각 오디오 노드의 <code>start</code>, <code>stop</code>시간을 각각 지정해주어야 합니다. 이 시간을 지정하면 <code>audioContext.currentTime</code>을 기준으로 재생의 시작점과 끝점이 정해집니다. <code>audioContext.currentTime</code>은 <code>AudioContext</code>가 처음 만들어진 시점부터의 초 입니다.

그러니까 원래 <code>AudioContext</code>가 만들어진 시점부터 3초 뒤에 사운드를 재생해서 1초 뒤에 멈추게 하는 코드는 다음과 같습니다.
```javascript
play(3,1);

function play(at, duration){
	var oscillator = audioContext.createOscillator();
	oscillator.connect(audioContext.destination);
	oscillator.start(at)
	oscillator.stop(at + duration)	
}
```

하지만 우리는 이 audio context가 언제부터 있는 건지 알 수가 없기 때문에, 항상 current time을 기준으로 재생하고 멈추는 것이 좋습니다.
```javascript
play(3,1);

function play(delay, duration){
	var oscillator = audioContext.createOscillator();
	oscillator.connect(audioContext.destination);

	oscillator.start(audioContext.currentTime + delay);
	oscillator.stop(audioContext.currentTime + delay + duration);
}
```

###04.Add a high-pass filter
####Biquad Filter Node
[<code>BiquadFilterNode</code>](https://developer.mozilla.org/en-US/docs/Web/API/BiquadFilterNode)를 사용해서 오디오 출력-frequency-의 모양을 만들 수 있습니다. 
```javascript
var filter = audioContext.createBiquadFilter()
filter.connect(audioContext.destination)
oscillator.connect(filter)
```
가장 일반적으로 쓰이는 필터로는 <code>'lowpass'</code>, <code>'highpass'</code>, <code>'bandpass'</code>가 있습니다. 

####Lowpass

lowpass 필터는 기본값입니다. 이 필터는 지정된 <code>frequency</code>값보다 높은 frequency를 가지는 시그널은 더 가늘게 표시합니다. 즉, 지정된 값보다 낮은(low) frequency는 pass시킵니다.
```javascript
// 500Hz보다 높은 frequency는 필터링을 시키도록 합니다.
filter.type = 'lowpass';
fileter.frequency.value = 500;
```

####Highpass

lowpass와 같은 방식으로, 대신 반대로 동작합니다. 
지정된 frequency보다 높은 frequency를 pass시키고, 그보다 낮은 frequency는 얇게 표시(필터를 적용)합니다.
```javascript
// 3000Hz보다 높은 frequency는 필터링을 시키도록 합니다.
filter.type = 'highpass';
fileter.frequency.value = 3000;
```

####Bandpass
[<code>Q</code>](https://developer.mozilla.org/en-US/docs/Web/API/BiquadFilterNode/Q)에 의해 정의된 <code>frequency</code> 값 범위 안에 있는 frequency만 허용합니다. 

The greater the Q value, the smaller the frequency band.
```javascript
//1000Hz에 근접하지 않은 frequency들을 필터링합니다.
filter.type = 'bandpass';
filter.frequency.value = 1000;
fileter.Q.value = 1;
```

####Other filter types
(이 외에도 여러 [필터 타입](https://developer.mozilla.org/en-US/docs/Web/API/BiquadFilterNode/type)들이 있습니다.)
- lowshelf
- highshelf
- peaking
- notch
- allpass

###05. Modulate filter cutoff
####Modulating Audio Parameters

###06. Add an envelope
####Gain Node
사운드 출력의 볼륨을 조정하기 위해 <code>GainNode</code>를 사용할 수 있습니다.
이 노드는 <code>gain</gain>이라는 하나의 속성만을 가집니다. 

```javascript
//Gain Node 만들고 연결하기
var amp = audioContext.createGain();
amp.connect(audioContext.destination);
oscillator.connect(amp);

//Gain Node 사용하기 : 볼륨을 절반으로
amp.gain.value = 0.5;
```

####Scheduling attack and release

<code>BiquadFilterNode.frequency</code>에서처럼, <code>amp.gain</code>의 값도 시간에 따라 sweep(퍼트리다..?)할 수 있습니다. 

[<code>audioParam.setTargetAtTime(targetValue, startTime, timeConstant)</code>](https://developer.mozilla.org/en-US/docs/Web/API/AudioParam/setTargetAtTime)를 사용합니다.
<code>startTime</code>에 지정된 시간부터 변하기 시작해서 <code>targetValue</code>까지 지수적으로(exponentially) 값이 변합니다. 지수적으로 줄어드는 비율은 <code>timeConstant</code>값으로 정의됩니다. 

####Attack
만약 사운드의 "attack"(시작하는 부분)을 부드럽게하고싶다면, 값을 0에서 1까지 퍼뜨리면 됩니다.
```javascript
amp.gain.value = 0;
amp.gain.setTargetAtTime(1, audioContext.currentTime, 0.1); 

####Release
사운드의 "release"(끝나는 부분)을 부드럽게 하고싶다면, 값을 다시 0으로 퍼뜨립니다. 
```javascript
var endTime = audioContext.currentTime + 2;
amp.gain.setTargetAtTime(0, endTime, 0.2);
```

대신, 이렇게 release envelope를 추가할 경우, 이 효과가 끝날 때까지 사운드가 재생되고 있어야합니다! 그렇지 않을 경우 효과가 들리지 않고 바로 끝나버릴거에요. 그러니까 변화하는 소리만큼 충분한 시간을 주어야 합니다.

```javascript
oscillator.stop(endTime + 2);
```

이렇게 해서 현재까지의 샘플코드는
```javascript
var audioContext = new AudioContext()

play(0, 3, 0.5)
play(1, 10, 0.5)
play(2, 15, 0.5)

function play(delay, pitch, duration) {
  var startTime = audioContext.currentTime + delay
  var endTime = startTime + duration
  
  var envelope = audioContext.createGain()
  envelope.connect(audioContext.destination)
  envelope.gain.value = 0
  envelope.gain.setTargetAtTime(1, startTime, 0.1)
  envelope.gain.setTargetAtTime(0, endTime, 0.2)

  var oscillator = audioContext.createOscillator()
  oscillator.connect(envelope)

  oscillator.type = 'sawtooth'
  oscillator.detune.value = pitch * 100 

  oscillator.start(startTime)
  oscillator.stop(endTime + 2)
}
```

###07.Vibrato
####Moculating Audio Parameters with Nodes

귀찮다!!