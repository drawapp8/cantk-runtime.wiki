
### 获取插件对象

```
var rt = cordova.require("com.tangide.cantk.CantkRuntime");
```

### 插件对象的API

* *getViewPort()* 获取窗口的大小。返回一个对象{width:WIDTH, height:HEIGHT}。

* *createCanvas()* 创建一个与窗口一样大的canvas，返回的canvas可以调用getContext()获取[HTML5 Canvas 2d Context](http://www.w3.org/TR/2dcontext/)，Context的接口兼容标准接口(阴影等接口没有实现)。绘制完成时需要调用canvas.flush()提交绘制操作。

* *createImage(src, onload, onerror)* 创建一个图片对象，图片对象的接口兼容HTML中的Image对象，只是增加了OpenGL需要的纹理ID。

* *createSoundEffect(url, onload, onerror)* 创建一个音效对象，用于播放游戏音效。音效对象实现了HTML5 Audio中的部分接口: play/pause/stop。

* *createSoundMusic(url, onload, onerror)* 创建一个音乐对象，用于播放游戏音乐。音乐对象实现了HTML5 Audio中的部分接口: play/pause/stop。

* *createSingleLineTextEditor()* 创建一个单行编辑器。创建一个就行了，根据需要显示/隐藏，移动位置/改变大小。

* *createMultiLineTextEditor()* 创建一个多行编辑器。创建一个就行了，根据需要显示/隐藏，移动位置/改变大小。

### TextEditor的API

* *move(x,y)* 设置TextEditor的位置。
* *resize(w,h)* 设置TextEditor的大小。
* *setInputType(inputType)* 设置TextEditor的输入类型。
* *setFontSize(fontSize)* 设置TextEditor的字体大小。
* *setText(text)* 设置TextEditor的内容。
* *getText()* 获取TextEditor的内容。
* *setOnChangedHandler(onChanged)* 监听TextEditor的内容变化事件。
* *show()* 显示TextEditor。显示前请先设置好相关参数。
* *hide()* 隐藏TextEditor。

