150906.
### Web Worker 사용 이유

오디오 파일의 frequency를 분석하고, 그걸 color pallette와 매치시키는 작업을 화면에 보여주지 않고 진행하기 위해 Worker를 사용해보기로 했다. 

Worker를 사용함으로써, 사용자가 음악을 실제로 끝까지 들어야만 분석작업을 진행할 수 있다는 문제를 해결할 수 있다. 

사실 그냥 화면에 안보여주고, 볼륨을 0으로 하면 되기는 하지만 그러면 지금 무슨 일이 일어나고 있는건지 알 수 없으니까. 분석작업은 백그라운드에서 돌리고, UI에서는 로딩화면을 띄우도록 한다. 

### 사용 상태
HTML5 핵심 API 책을 참조하였다. 

워커를 사용하려면 먼저 워커가 하는 일을 지정해놓은 스크립트 파일로 새로운 워커를 만듭니다. 

즉, 웹 워커를 사용할 때는 워커가 처리하는 일을 별도의 스크립트 파일로 준비해야 합니다. 

```javascript
    //hear-color.js
    var audioAnyaliserWorker = new Worker("audioAnalyser.js");
```

웹 워커에서는 부모 스크립트와 워커 스크립트 사이에서 메시지를 주고받는 것만 가능합니다. 
워커에서 메시지가 전송되면 부모 Worker객체에서 **message이벤트**가 발생합니다. 

따라서 여기에 message 이벤트 핸들러를 지정해야 합니다.
메시지 이벤트 핸들러에서는 이벤트 객체의 data 속성에서 워커에서 전송되어 온 메시지 데이터를 얻을 수 있습니다. 
        
```javascript
    //hear-color.js
    audioAnyaliserWorker.on("message", function(){
        if(종료조건){
            audioAnyaliserWorker.terminate();//워커의 작업을 취소하고, 워커와의 연결을 완전히 차단합니다. 
        }
    });
```
Worker객체의 <code>postMessage()</code>함수를 사용해서 워커에 처리 시작을 알리는 메시지(<code>"start"</code>)를 전송합니다. 

워커는 "start"문자열을 받으면 프로세스를 시작합니다.
```javascript
//hear-color.js
audioAnyaliserWorker.postMessage("start");//워커는 자기가 할 일을 시작합니다. 
```

부모에게서 메시지가 전송되어 오면 <code>self</code> 객체에 message 이벤트가 발생합니다. 이 self 객체는 워커 쪽 스크립트에서 사용할 전역 변수이므로 변수를 선언할 필요는 없습니다. 이 self 객체는 부모쪽 스크립트에서 말하자면 window객체와 같은 역할을 합니다. 대신 브라우저의 창이나 문서를 제어할 수는 없습니다. 
```javascript
//audioAnalyser.js
self.onmessage = function(event){

    var command = event.data; //부모로부터 전송된 명령
    
    //처리 시작
    if(command === "start"){
        //do something
        if(처리가 끝나면){
            self.postMessage(부모에게 보낼 메시지);
        }
    }
}
```