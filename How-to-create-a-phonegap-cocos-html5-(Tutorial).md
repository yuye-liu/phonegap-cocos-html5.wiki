Creating a "phonegap" cocosHtml5 project you need below environment:

>1. Download:

[cocos2d-html5 ](projecthttps://github.com/cocos2d/cocos2d-html5)


>2. Download:

[nodejs version:v0.10.24](http://nodejs.org/download/)

>3. Phonegap:

You should install nodejs and use command line to install it.

```shell
sudo npm install -g phonegap
```

# ANDROID

### Step1:
You shuould setup you android develop environment at first.

[Tutorial for setting up android environment](http://developer.android.com/sdk/installing/index.html)

### Step2: 
You need Download "ANT" for android compiling  and setup "ANT" as a system environmental variables

[Downloding ANT](http://ant.apache.org/bindownload.cgi)

i.e MacOS

>1. open config file 
```shell
cd && vim .bash_profile
```
>2. press "i" to insert code like below:
```html
export ANT_ROOT="/Users/UserName/apache-ant-1.9.3/bin"
export PATH=$PATH:$ANT_ROOT
```
>3. press ":wq" to save your file

Here is a tutorial for windows

[How to set the path and environment variables in Windows](http://www.computerhope.com/issues/ch000549.htm)


### Step3: 
**Creating android project**

```shell
phonegap create youAppName
$ cd my-app
$ phonegap run android
```

### Step4: 

**Seting orientation **

You can go to you open "AndroidManifest.xml" under this path(it depends on the position of your project)

```shell
cd /Users/UserName/phonegap-cocos-html5/platforms/android
```

Inserting code

```shell
android:screenOrientation="landscape"
```

in <activity </activity> like below code:

```shell
<activity android:configChanges="orientation|keyboardHidden|keyboard|screenSize|locale" android:label="@string/app_name" android:name="HelloWorld" android:screenOrientation="landscape" android:theme="@android:style/Theme.Black.NoTitleBar">
            <intent-filter>
                <action android:name="android.intent.action.MAIN" />
                <category android:name="android.intent.category.LAUNCHER" />
            </intent-filter>
        </activity>
```

### Step5: 

Adding cocos2d-html5 project below you project this path:

```shell
/Users/UserName/phonegap-cocos-html5/www
```

### Step6: 

Modifying 7 files under "phonegap-cocos-html5Test/www/" in oder to connect phonegap project and "cocos2d-html5"
>1. index.html
>2. cocos2d-html5/cocos2d/jsloader.js
>3. cocos2d-html5/HelloHTML5World/cocos2d.js
>4. cocos2d-html5/HelloHTML5World/index.html
>5. cocos2d-html5/HelloHTML5World/main.js
>6. cocos2d-html5/HelloHTML5World/resource.js
>7. cocos2d-html5/HelloHTML5World/src/myApp.js

** index.html **

```javascript
<!DOCTYPE html>
<!--
    Licensed to the Apache Software Foundation (ASF) under one
    or more contributor license agreements.  See the NOTICE file
    distributed with this work for additional information
    regarding copyright ownership.  The ASF licenses this file
    to you under the Apache License, Version 2.0 (the
    "License"); you may not use this file except in compliance
    with the License.  You may obtain a copy of the License at

    http://www.apache.org/licenses/LICENSE-2.0

    Unless required by applicable law or agreed to in writing,
    software distributed under the License is distributed on an
    "AS IS" BASIS, WITHOUT WARRANTIES OR CONDITIONS OF ANY
     KIND, either express or implied.  See the License for the
    specific language governing permissions and limitations
    under the License.
-->
<html>
    <head>
        <meta charset="utf-8" />
        <meta name="format-detection" content="telephone=no" />
        <!-- WARNING: for iOS 7, remove the width=device-width and height=device-height attributes. See https://issues.apache.org/jira/browse/CB-4323 -->
        <meta name="viewport" content="user-scalable=no, initial-scale=1, maximum-scale=1, minimum-scale=1, width=device-width, height=device-height, target-densitydpi=device-dpi" />
        <link rel="stylesheet" type="text/css" href="css/index.css" />
        <title>Hello World</title>
    </head>
    <body>
        <div class="app">
            <h1>PhoneGap</h1>
            <div id="deviceready" class="blink">
                <p class="event listening">Connecting to Device</p>
                <p class="event received">Device is Ready</p>
            </div>
        </div>
        <script type="text/javascript" src="phonegap.js"></script>
        <script type="text/javascript" src="js/index.js"></script>
        <script type="text/javascript">
            app.initialize();
        </script>
    </body>
</html>

```

```javascript
<!DOCTYPE html>
<html>
<head>
    <meta charset="utf-8">
    <title>Cocos2d-html5 Hello World test</title>
    <link rel="icon" type="image/GIF" href="res/favicon.ico"/>
    <meta name="viewport" content="target-densitydpi=device-dpi,user-scalable=no" />
    <meta name="apple-mobile-web-app-capable" content="yes"/>
    <meta name="full-screen" content="yes"/>
    <meta name="screen-orientation" content="portrait"/>
    <meta name="x5-fullscreen" content="true"/>
    <meta name="360-fullscreen" content="true"/>
    <style>
        body, canvas, div {
            -moz-user-select: none;
            -webkit-user-select: none;
            -ms-user-select: none;
            -khtml-user-select: none;
            -webkit-tap-highlight-color: rgba(0, 0, 0, 0);
        }
    </style>
</head>
<body id="tbody" style="padding:0; margin: 0; background: #000;">
<canvas id="gameCanvas" width="800" height="450"></canvas>
<div id="testabc" style="position: absolute;top: 100px;left: 200px;">
</div>
<script type="text/javascript" src="phonegap.js"></script>
<script type="text/javascript" src="cocos2d-html5/HelloHTML5World/cocos2d.js"></script>
</body>
</html>
```

** cocos2d/jsloader.js **

Modifying

```javascript
que.push('main.js');
```

To

```javascript
que.push('cocos2d-html5/HelloHTML5World/main.js');
```

** HelloHTML5World/cocos2d.js **

Changing 38-43 lines code 

```javascript
engineDir:'../cocos2d/',
        //SingleEngineFile:'',
        appFiles:[
            'src/resource.js',
            'src/myApp.js'//add your own files in order here
        ]
```

To


```javascript
 engineDir:'cocos2d-html5/cocos2d/',
 //SingleEngineFile:'',
 appFiles:[
           'cocos2d-html5/HelloHTML5World/src/resource.js',
           'cocos2d-html5/HelloHTML5World/src/myApp.js'//add your own files in order here
           ]
 };
```



** HelloHTML5World/index.html **

Deleting this file. 

** HelloHTML5World/main.js **

Commented out below code in order to stoping screen to change scale


```javascript
cc.EGLView.getInstance()._resizeWithBrowserSize(true);
```

** HelloHTML5World/resource.js **

Changing


```javascript
var s_HelloWorld = "res/HelloWorld.png";
var s_CloseNormal = "res/CloseNormal.png";
var s_CloseSelected = "res/CloseSelected.png";
```

```javascript
var rootPath = "cocos2d-html5/HelloHTML5World/";
var s_HelloWorld = rootPath+"res/HelloWorld.png";
var s_CloseNormal = rootPath+"res/CloseNormal.png";
var s_CloseSelected = rootPath+"res/CloseSelected.png";
```


** HelloHTML5World/src/myApp.js **

Changing line 48-49

** Part1 **

```javascript
"res/CloseNormal.png",
"res/CloseSelected.png",
```

To

```javascript
s_CloseNormal,
s_CloseSelected,
```javascript

** Part2 **

Changing  line 74

```javascript
this.sprite = cc.Sprite.create("res/HelloWorld.png");
```javascript

To:

```javascript
this.sprite = cc.Sprite.create(s_HelloWorld);
```javascript


```javascript

```
