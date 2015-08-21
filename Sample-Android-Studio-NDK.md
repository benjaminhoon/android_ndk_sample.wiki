# Android Studio NDK 
### 1. setting gradle      

#### gradle-wrapper.properties

> // distributionUrl=https\://services.gradle.org/distributions/gradle-2.4-all.zip

> distributionUrl=https\://services.gradle.org/distributions/gradle-2.5-all.zip

#### build.gradle Project :
 
> dependencies {

>      //  classpath 'com.android.tools.build:gradle:1.3.0'

>          classpath 'com.android.tools.build:gradle-experimental:0.2.0'

>   }     
        
#### build.gradle Module :
> apply plugin: 'com.android.model.application'

> model {

>    android {

>        compileSdkVersion = 22
>        buildToolsVersion = "22.0.1"
>

>       defaultConfig.with {
>            applicationId = "com.android.sample.ndk"
>            minSdkVersion.apiLevel = 15
>            targetSdkVersion.apiLevel = 22
>            versionCode = 1
>            versionName = "1.0"
>        }

>    }

>    android.ndk {

>        moduleName = "ndkSample"

>        // moduleName = "ndkSampleTwo"  <-- If you want to add a module

>

>    }

>

>    compileOptions.with {

>        sourceCompatibility = JavaVersion.VERSION_1_7

>        targetCompatibility = JavaVersion.VERSION_1_7

>    }

>

>    android.buildTypes {

>        release {

>            minifyEnabled = false

>            proguardFiles += file('proguard-rules.txt')

>        }

>    }

> }



> dependencies {

>    compile fileTree(dir: 'libs', include: ['*.jar'])

>    compile 'com.android.support:appcompat-v7:22.2.1'

> }

### 2. Use NDK  

> jni 폴더 생성하고 , Native 파일 넣기

{ 예제 C 파일  ndkSample.c }
> \#include <jni.h>
>
>JNIEXPORT jstring JNICALL

>Java_com_android_sample_ndk_MainActivity_getNDKMsg(JNIEnv *env, jobject instance) {
>
>    return (*env)->NewStringUTF(env, "NDK Sample!!");
>}

### Native 함수 호출하기 
> public class MainActivity extends Activity {

>    public native String getNDKMsg();

>    static {

>        System.loadLibrary("ndkSample");

>    }

>    @Override

>    protected void onCreate(Bundle savedInstanceState) {

>        super.onCreate(savedInstanceState);
>        setContentView(R.layout.activity_main);
>
>        TextView ndkText = (TextView)findViewById(R.id.ndk_text);
>        ndkText.setText(getNDKMsg());
>
>    }
>
>}

## 실행결과
> NDK Sample!!  

> Native 함수 값(String)이 TextView에 잘 나온다면  "끝"

# Tip

" gradle 2.5 변경 후 Sync를 해도 제대로 다운로드가 되지 않을 경우 스크립트를 실행하여 다운받도록 한다. "

" 터미널창을 열고 /.gradlew 실행, 다운로드는 성공하지만 빌드는 실패 할 수 있다. 아직 build.gradle(Module)을 2.5버전에 맞게 변경하지 않았다면.."