You need read Tutorial 1 at the first step

[How to create a phonegap cocos html5 (Tutorial 1 Google Chrom Browser)](https://github.com/yuye-liu/phonegap-cocos-html5/wiki/How-to-create-a-phonegap-cocos-html5-(Tutorial-1-Google-Chrom-Browser)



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

**Seting orientation**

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

### Step4: 
**Creating android project**

```shell
$ cd ProjectName
$ phonegap run android
```
