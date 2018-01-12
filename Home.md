
1、	專題發想
物聯網很適合發展智慧家居、結合生活中的一些應用
於是我們想試著透過手機建立一個操作機制並設計成小幫手
能把相關的需求情境與開關操作整合起來


2、	設計概念
如果要在手機上達成遙控操作，那勢必需要具備雲端的連線功能
Sensor感應到的資訊要呈現則需要一個視窗
所以我們決定設計一個具有簡單人機互動聊天室助手
可以透過聊天室使用關鍵字就能進行電器的開關


3、	開發工具、技術

硬體方面：
我們使用的開發板是webduino，
webduino的優點是可以因為web的開發模式簡單達成跨平台的需求，
亦可以因為網路連線而能遙控操作，
缺點則是也受限於網路連線，若無網路則無法運作。
 






軟體方面：
編寫html配合採用firebase來達成聊天室讀取輸入的需求
 
再把聊天室設計成能接收sensor數據並觸發提醒、
並透過問答的互動讓使用者來開關電器的智慧家居小幫手。

軟體技術:
bot.html :
-----------------------------------------------------------------
<html>
<head>
 <meta charset="utf-8">
 <meta name="viewport" content="width=device-width, initial-scale=1, maximum-scale=1, user-scalable=no">
 <title>即時聊天室</title>
 <script src="https://www.gstatic.com/firebasejs/3.6.2/firebase.js"></script>
 <script src="https://ajax.googleapis.com/ajax/libs/jquery/1.9.1/jquery.min.js"></script>
 <script src="bot.js"></script>

   </head>
<body>
 姓名：<input id="name">
 <br/>聊天內容：<input id="content"><br/>
 <button id="btn">送出資料</button>
 <div class="position"> <iframe src="https://ldsfish.000webhostapp.com/light.html"
   style="width:1px;height:1px;"></iframe></div><br/>
 <div id="show"></div>
</body>
</html>
------------------------------------------------------------
bot.js
------------------------------------------------------------
var firebase;
$(function(){
 var $name = $('#name'),
     $content = $('#content'),
     $btn = $('#btn'),
     $show = $('#show'),
     ms = new Date().getTime();
 var config = {
   databaseURL:"https://chatbot-firebase-c52b9.firebaseio.com/"};
 firebase.initializeApp(config);
 var database = firebase.database().ref();
  $btn.on('click',write);
 $content.on('keydown', function(e){
   if(e.keyCode == 13){
     write();}});
  function write(){
   var date = new Date();
   var h = date.getHours();
   var m = date.getMinutes();
   var s = date.getSeconds();
   if(h<10){  h = '0'+h;}
   if(m<10){m = '0' + m;   }
   if(s<10){ s = '0' + s;}
   var now = h+':'+m+':'+s;
   var postData = {name:$('#name').val(),content:$('#content').val(),
     time:now,id:'id'+ms};
   database.push(postData);
   $content.val(''); }
  database.once('value', function(snapshot) { $show.html('');
 // noprotect
//    for(var i in snapshot.val()){
//       console.log('<div><div>'+snapshot.val()[i].time+'</div>'+snapshot.val()[i].name+' 說：'+snapshot.val()[i].content+'</div>')
//        $show.prepend('<div><div>'+snapshot.val()[i].time+'</div>'+snapshot.val()[i].name+' 說：'+snapshot.val()[i].content+'</div>');
//     }
 });
 database.limitToLast(1).on('value', function(snapshot) {
   for(var i in snapshot.val()){ $show.prepend('<div class="'+snapshot.val()[i].id+'"><div>'+snapshot.val()[i].time+'</div>'+snapshot.val()[i].name+' 說：'+snapshot.val()[i].content+'</div>');   }
   $show.find('.id'+ms).css({color:'#f00' });
   $show.find('.id'+ms+' div').css({color:'#f00'});});});
------------------------------------------------------------
light.html
------------------------------------------------------------
<html>
<head>
 <meta charset="utf-8">
 <meta name="viewport" content="width=device-width, initial-scale=1, maximum-scale=1, user-scalable=no">
 <title>即時聊天室</title>
<scriptsrc="https://www.gstatic.com/firebasejs/3.6.2/firebase.js"></script> <script src="https://webduino.io/components/webduino-js/dist/webduino-all.min.js"></script> <script src="https://blockly.webduino.io/webduino-blockly.js"></script>
 <script src="light.js"></script> </head>
<body></body></html>
------------------------------------------------------------
light.js
------------------------------------------------------------
var firebase;var blue;var red;var config = {
 databaseURL: "https://chatbot-firebase-c52b9.firebaseio.com/"};

firebase.initializeApp(config);var database = firebase.database().ref();console.log('裝置連線中...);boardReady({device: 'Rml1'}, function(board) {board.systemReset(); board.samplingInterval = 250;blue = getLed(board, 10);red = getLed(board, 7); database.push({
name: '智慧燈泡',content: '我上線囉！', time: getTime() });
 var event = [{ text:'開燈', msg:'燈泡已經打開！',  fn:function(){blue.on();},}, { text:'開燈',
 fn:function(){red.off();}, }, { text:'關燈', msg:'燈泡已經關起來了！', fn:function(){blue.off();} }, { text:'關燈',  fn:function(){red.on();} }, {  text:'全關',  msg:'close it all！',
    fn:function(){blue.off();} }, { text:'全關',   fn:function(){red.off();} }, { text:'閃爍',  msg:'一閃一閃亮晶晶~',
    fn:function(){blue.blink(500);} }, { text:'閃爍',
    fn:function(){red.blink(1000);} }]; database.limitToLast(1).on('value', function(snapshot) {
   var s = {}; for(var i in snapshot.val()){
     s = snapshot.val()[i]; console.log('('+s.time+') '+s.name+' 說：'+s.content); for(var j in event){     if(s.content.indexOf(event[j].text)!=-1){ event[j].fn();
 database.push({name: '智慧燈泡', content:event[j].msg,
 time: getTime()});}}
   }});});function getTime() {var date = new Date();
 var h = date.getHours(); var m = date.getMinutes();
 var s = date.getSeconds(); if (h < 10) { h = '0' + h;}
 if (m < 10) {  m = '0' + m; }if (s < 10) { s = '0' + s;
 } var now = h + ':' + m + ':' + s;return now;}
------------------------------------------------------------
硬體技術 :
1.組合Arduino UNO 與 Webduino fly
 ->成為「Webduino UNO 開發板」。
2.將 Webduino Fly 切換為設定模式
 ->將開關扳動至 STA 模式，就可以開始進行初始化設定。
3.使用 Wi-Fi 搜尋 Webduino Fly
 ->打開 Wi-Fi 搜尋對應的 Webduino 開發板 SSID 名稱，點選之後輸入密碼，                                  
       即可讓電腦或行動裝置與 Webduino 開發板連線，開發板的 SSID 與密碼     
       會貼在「裝置說明書」或開發板上，通常為「wa」開頭。

4.連線 Webduino Fly 進行設定
 ->網址列輸入「http://192.168.4.1」，即可打開 Webduino 開發板的設定頁 
       面，在設定頁面輸入家裡、公司場所或行動裝置分享的網路基地台 SSID 
       與 PASSWORD。
5.重啟 Webduino Fly
 ->輸入完 SSID 與 PASSWORD 之後，點選送出，若出現「OK」的字樣，表
       示 Webduino 開發板已經初始化成功，並且可以和家裡、公司場所或行動
       裝置分享的網路基地台連線 
6.確認連線是否成功
 ->Webduino 開發板重啟後，便可將電腦或行動裝置切回正常的網路連線，並
       連結 https://webduino.io/device.html，輸入對應的 device 名稱確認是否連
       線成功，如果連線成功則會出現 OK 的顯示，連線成功後即可開始玩轉 
       Webduino。如果是使用 Webduino Fly 還有一個更簡單的判斷方式，在板  
       子上有一個紅色的小 LED 燈，正在連線的時候紅色 LED 會發亮，連線成
       功後就會熄滅，若 LED 燈持續閃爍，表示沒有連線成功，這時請重啟 
       Webduino 開發板，或返回步驟 2 重新初始化設定。
7.Webduino Fly 已經可以連線網路基地台




















4、	系統功能介紹
開啟架好的網頁：https://ldsfish.000webhostapp.com/bot.html
讓電路通電之後即可連線(可不依賴webduino的介面)
亦可從手機端開啟~
聊天室的對應情況如下：
開燈>>>亮blue LED、導通繼電器並回應燈泡已經開啟
關燈>>>亮red LED、關閉繼電器並回應已經關閉
閃爍>>>LED交替閃爍、並回應一閃一閃亮晶晶
全關>>>關閉所有LED燈、並回應close it all
  
 
 




5、	未來展望
之後若能順利完成sensor數據觸發，
我們可以把建立好的人機互動機制擴展到更多的應用上
比方說結合溫度感測器，當天氣超過28度時詢問是否開電扇或冷氣
又或者是可以自訂定時節目提醒，遙控開電視等等更多的應用
同時也能試著賦予它一些較生動有趣的情境問答
這樣看似簡單的聊天室結合物聯網，似乎就能很有智慧家居小幫手的感覺了!
