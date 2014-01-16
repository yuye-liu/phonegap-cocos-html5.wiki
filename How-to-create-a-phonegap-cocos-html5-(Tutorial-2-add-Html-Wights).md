Creating origin html5 Wights can rich the cocos's GUI. and using one sdk fit crossplatform.

ie: cocos's Editbox GUI can not do line wrapping. but if you add html's textArea, it can easy to fix these problems

### Step1

**Taking up the position for html5 Wights**

You'd better insert a div mark for take a palce. because to create a node will cost you more time.

We need modify the file

> /Users/UserName/phonegap-cocos-html5Test/www/index.html

insert code after line 24 

```javascript
<div id="testabc" style="position: absolute;top: 100px;left: 200px;">
</div>
```


### Step2

**Adding a textArea and button.**

We need modify the file 

> /Users/UserName/phonegap-cocos-html5Test/www/cocos2d-html5/HelloHTML5World/src/myApp.js

From line 50 -53



insert 

```javascript
var str = '<textarea rows="3" cols="20" id="test111"></textarea><input type="button" value="click" id="bt111" onclick="myConfirm()"/>';
                var obj = document.getElementById("testabc");
                obj.innerHTML = str;
```


To

```javascript
function () {
                history.go(-1);
            },this);
```

finally like below 

```javascript
function () {
                var str = '<textarea rows="3" cols="20" id="test111"></textarea><input type="button" value="click" id="bt111" onclick="myConfirm()"/>';
                var obj = document.getElementById("testabc");
                obj.innerHTML = str;
            },this);
```


Now, you can run you project and press the button in the screen you will see the "textArea" and "Button"

If you want to delete the html5's wight you can use the code like this way

```javascript
var obj = document.getElementById("testabc");
                obj.innerHTML = '';
```

### Step3

**Getting textArea' input in cocos and show in LabelTTF**


We need modify the file 

> /Users/UserName/phonegap-cocos-html5Test/www/cocos2d-html5/HelloHTML5World/src/myApp.js

We had been added a Method for html'button for click Callback 

```javascript
<input type="button" value="click" id="bt111" onclick="myConfirm()"/>
```

Last we need to receive this callback with "myConfirm()" function

you can add the code to the bottom 

```javascript
function myConfirm()
{
    var obj = document.getElementById("test111");
    //debugger;
    console.log(obj.value);
    layer.helloLabel.setString(obj.value);
}
```


and modify the

```javascript
var layer= new Helloworld();
```

to a static variable

you can change the code like

```javascript
var layer;
var HelloWorldScene = cc.Scene.extend({
    onEnter:function () {
        this._super();
        layer = new Helloworld();
        layer.init();
        this.addChild(layer);
    }
});
```


Now you can see you input result show in LabelTTF