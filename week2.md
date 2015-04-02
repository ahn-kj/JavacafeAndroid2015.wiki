# Javacafe 2015 실전 안드로이드 스터디 2주차
![ccl](https://rv.wkcdn.net/http://rigvedawiki.net/r1/pds/_ed_81_ac_eb_a6_ac_ec_97_90_ec_9d_b4_ed_8b_b0_eb_b8_8c_20_ec_bb_a4_eb_a8_bc_ec_a6_88_20_eb_9d_bc_ec_9d_b4_ec_84_a0_ec_8a_a4/CC-BY-NC-ND.png)

creator : rnlwjd0613@gmail.com, akj61300@naver.com
<br>

[TOC "float:left"]
<br>

## 지난 주 내용 간략히 다시 보기
지난 준 스터디했던 내용을 잊기 전에 다시 확인해 보겠습니다.

[1주차 내용 전체 보기](https://github.com/ahn-kj/JavacafeAndroid2015/wiki/javacafe-2015-%EC%83%81%EB%B0%98%EA%B8%B0-%EC%8B%A4%EC%A0%84-%EC%95%88%EB%93%9C%EB%A1%9C%EC%9D%B4%EB%93%9C-%EC%8A%A4%ED%84%B0%EB%94%94-1%EC%A3%BC%EC%B0%A8)


### AndroidManifest.xml
어플 구성요소 정보를 안드로이드 시스템에 알려주기 위한 파일.

### Activity
어플 구성요소 중 사용자와 상호 작용(보여주고 입력을 받고)할 수 있는 화면을 제공하는 컴포넌트.

### Intent
어플 구성요소에게 전달 가능한 메세지 오브젝트

### Intent-Filter
어플 구성요소가 처리 가능한 Intent 를 명시하여 그 외에 인텐트를 필터링 하는것.

### RelativeLayout
뷰 그룹이 포함하고 있는 Children View 들과 Parent View 의 서로 상대적인 위치를 지정하여 배치하는 레이아웃

### TextView, Button, EditText
* TextView : 화면에 Text 를 표시하는 뷰
* Button : 사용자의 클릭 이벤트를 받는 뷰
* EditText : 텍스트 입력을 할 수 있는 뷰

### Activity.onCreate()
Activity 가 생성될때 최초로 실행. 주로 Actvitiy 의 요소들을 초기화 하는데 사용

### Activity.setContentView()
Activity 가 보여줄 메인 뷰를 지정. 리소스 아이디로 지정 가능하며 대개 레이아웃 xml 파일의 아이디를 지정.

### Activity.findViewById()
Activity 의 ContentView 에서 ID 를 이용해 뷰를 찾음.

### View.setOnClickListener()
뷰가 클릭되었을 때의 이벤트를 받을 리스너를 설정.

### EditText.getText.toString()
EditText 에 입력되어 있는 문자열 얻는 방법.

### String.hashCode()
문자열의 해시코드(정수값) 을 구하는 함수.

### Math.abs()
정수 값의 절대값을 구하는 함수.

### Toast
화면에 잠시 나왔다가 사라지는 팝업 메세지.

## 이번 주에 할 것
### 어플 아이콘 바꾸기
### 이미지를 사용해서 어플 가다듬기
### 마켓에 등록
### 어플을 각자 개성에 따라 바꾸기

## 레이아웃을 텍스트로 편집하기 
안드로이드는 레이아웃에 따라 드래그 앤 드랍이 뜻대로 되지 않는 경우가 많기 때문에 주로 텍스트 모드로 레이아웃을 작업합니다.

### 안드로이드 스튜디오 Preview 보기
AndroidStudio 는 텍스트 편집 모드에서도 레이아웃이 현재 어떤 모습으로 보이게 되는지 프리뷰 화면을 지원합니다. 안드로이드 스튜디오에서 preview 는 보통 우측에 있습니다.

![preview](http://postfiles1.naver.net/20150402_176/akj61300_1427942557669ypfXc_PNG/preview.png?type=w2)

만일 보이지 않는 경우 Menu --> View --> Tool Windows --> Preview 를 선택합니다.

![menu_preview](http://postfiles9.naver.net/20150402_168/akj61300_1427942737537R5kkh_PNG/menu_preview.png?type=w2)

Preview 가 보이는 모습입니다. 

![show_preview](http://postfiles14.naver.net/20150402_77/akj61300_1427942839796dFRgs_PNG/%BD%BA%C5%A9%B8%B0%BC%A6_2015-04-02_%BF%C0%C0%FC_11.46.42.png?type=w2)

### layout_width, layout_height 
모든 뷰는 반드시 자신의 사이즈를 가지고 있어야 합니다. View 의 사이즈를 결정하는 요소는 layoout_width, layout_height 속성입니다. 현재 레이아웃 xml 에서 각 항목들은 모두 layout_width 와 layout_height 속성이 존재하는 것을 확인 가능합니다.

```xml
<TextView
    android:layout_width="wrap_content"
    android:layout_height="wrap_content"
...
/>
```

### match_parent, wrap_content



## 어플 이름 바꾸기
### 현재 어플 이름 확인
어플 이름을 바꾸기 전에 현재 어플이 어떤 이름을 가지고 있는지 화면에서 확인해 보겠습니다.
에뮬레이터 또는 장치에서 프로젝트 이름을 가진 아이콘을 찾아봅니다.

![어플 이름](http://postfiles2.naver.net/20150401_129/akj61300_1427853601040Gx7rK_PNG/app_name.png?type=w2)

현재 런쳐에서 보이는 이름이 프로젝트 이름과 동일한 것을 확인 가능합니다. 변경 후 다시 확인해보도록 하겠습니다.

### 어플 이름은 어디서 변경하나?
안드로이드에서 어플의 이름은 AndroidManifest.xml 파일에서 설정합니다. 

특히 런쳐에서 보이는 이름을 결정하는 것은 Intent-Filter 에 category.LAUNCHER 로 등록되어 있는 Activity 의 Label 입니다. xml 파일을 확인 해 보겠습니다.

AndroidManifest.xml 파일에서 다음 intent-filter 내용을 찾습니다.

``` xml
<intent-filter>
    <action android:name="android.intent.action.MAIN" />
    <category android:name="android.intent.category.LAUNCHER" />
</intent-filter>
```

AndroidManifest.xml 파일에서 MainActivity 에 해당 <intent-filter> 태그가 있습니다.

```xml
<activity
	android:name=".MainActivity"
	android:label="@string/app_name" >
	<intent-filter>
		<action android:name="android.intent.action.MAIN" />
		<category android:name="android.intent.category.LAUNCHER" />
	</intent-filter>
</activity>
```

따라서 MainActivity 에 label 이 런쳐에서 보이는 이름이 됩니다. MainActivity 의 label 속성을 수정해서 확인해 보겠습니다.

현재 MainActivity 의 레이블은 string 리소스에 app_name 항목을 참조 하고 있습니다.

AndroidManifest.xml 을 다음과 같이 수정합니다.

```xml
<activity
        android:name=".MainActivity"
        android:label="오늘의 치킨" >
```

변경된 모습입니다.

![변경후 앱이름](http://postfiles15.naver.net/20150401_238/akj61300_1427856737940inxzn_PNG/app_name_changed.png?type=w2)

## 문자열(String) 리소스와 다국어 지원

어플 이름을 변경하면서 android:label 항목에 편의상 바로 문자열을 입력하였지만, 기존 코드에서는 문자열 리소스로 참조하고 있습니다.

일반적으로 안드로이드는 직접 문자열을 입력하는 것 대신 리소스에 문자열을 참조하는 형태로 작성하는 것을 권장합니다. 

**문자열을 리소스에서 참조하는 형태에서 가장 큰 장점은 다국어 지원이 강능하다는 것입니다.**

### 문자열 리소스 다국어 지원방법
#### 현재 문자열 리소스 확인
안드로이드에서 리소스는 프로젝트에 res 디렉토리에 있습니다.
그리고 문자열등 값을 나타내는 xml 은 대개 values 디렉토리에서 작성합니다. values --> strings.xml 파일을 확인합니다.

![문자열 xml 파일 위치](http://postfiles7.naver.net/20150401_198/akj61300_1427861321715CXxdi_PNG/strings_xml_position.png?type=w2)

안드로이드가 다국어를 지원하는 방법은 values 디렉토리에 식별자로 판단합니다. 간단하게 정리하면 다음과 같습니다

|디렉토리 이름|설명|
|------|------|
|values|리소스들의 기본 설정 값.|
|values-en|언어 설정이 영어인 경우 사용하게 되는 리소스.|
|values-ko|언어 설정이 한국어인 경우 사용하게 되는 리소스.|

이외에 언어를 지원하기 위해서는 다음 링크를 참조합니다.

[다국어 지원 식별자 링크](http://www.wilsonmar.com/android_localization.htm)

기본 언어는 영어로 하는것이 다국어 지원에 더 유리하기 때문에 기본 문자열은 영어로 하고 values-ko 로 한국어를 지원해보도록 하겠습니다.

#### values-ko 디렉토리 strings.xml 생성
values-ko 디렉토리에 strings.xml 파일을 생성하기 위해서는 다음과 같은 방법을 사용합니다.

values 디렉토리 우클릭 --> New --> Values Resource File

![make-values](http://postfiles16.naver.net/20150401_127/akj61300_1427864102636MHHNk_PNG/new-values.png?type=w2)

입력 항목들은 다음 그림처럼 입력합니다.

![make-vlues-ko](http://postfiles7.naver.net/20150401_6/akj61300_1427864368922Jn24N_PNG/make-values-ko.png?type=w2)

values-ko 디렉토리에 strings.xml 이 생성된것이 확인 가능합니다.

![한국어 지원 strings.xml](http://postfiles3.naver.net/20150401_258/akj61300_1427864609789Tpk9y_PNG/ko-strings.png?type=w2)

#### 어플 이름을 다국어 지원
현재 기본 strings.xml 파일에 내용은 다음과 같습니다.

```xml
<resources>
    <string name="app_name">TodayChicken</string>
    <string name="hello_world">Hello world!</string>
    <string name="action_settings">Settings</string>
</resources>
```

여기서 app_name 을 어플 이름으로 사용할 예정입니다.
values-ko 의 strings.xml 에도 app_name 항목을 만들어 줍니다.

```xml
<resources>
    <string name="app_name">오늘의 치킨</string>
</resources>
```

이것으로 app_name 항목에 대한 다국어 지원이 가능해졌지만 AndroidManifest.xml 에 문자열을 직접 타이핑 하였기 때문에 다국어 지원이 불가합니다.

AndroidManifest.xml 에 MainActivity 레이블을 다음과 같이 다시 변경해 줍니다.

```xml
<activity
        android:name=".MainActivity"
        android:label="@string/app_name" >
```

> ** xml 에서 @ 의 의미.**<br>
> 안드로이드 xml 파일에서 @string 등 @ 는 리소스를 의미합니다.<br> @string/app_name 은 string 으로 선언된 리소스 중 neme 이 app_name 인 리소스를 의미합니다.

이제 어플 이름이 다국어를 지원한게 되었습니다.
장치에 업로드 후 확인해보겠습니다.

#### 어플 이름 한국어 확인
먼저 장치의 언어를 한국어로 세팅합니다.

세팅 --> 언어 및 키보드 --> 언어

![ko-setting](http://postfiles16.naver.net/20150401_159/akj61300_1427865332772Jdwsv_PNG/ko-setting.png?type=w2)

어플을 확인하면 다음과 같이 보이게 됩니다.

![변경후 앱이름](http://postfiles15.naver.net/20150401_238/akj61300_1427856737940inxzn_PNG/app_name_changed.png?type=w2)

#### 어플 이름 영어 확인
이번에는 영어로 된 어플 이름을 확인 해보겠습니다. 다시 언어 설정으로 가서 한국어 이외에 언어를 선택합니다. 아래 그림은 일본어로 설정한 모습입니다. 

![setting-japan](http://postfiles2.naver.net/20150401_193/akj61300_14278657270011BRdk_PNG/setting-japan.png?type=w2)

특별히 일본어를 작성하지 않았지만 기본 값인 영어가 나오게 됩니다.

![app-japan-name](http://postfiles2.naver.net/20150401_113/akj61300_1427865839548s8FYm_PNG/app-japan-name.png?type=w2)


## 안드로이드에서 이미지 사용
### 이미지 찾기
마켓에 배포를 하기 위해서는 저작권에서 안전한 이미지를 찾아야 합니다. 저작권 에서 안전한 이미지를 사용하는 방법 중 가장 확실한 것은 직접 이미지를 만드는 것입니다. 하지만 시간 관계상 그렇게 하기는 어렵기 때문에 이미지를 찾기 위해 다음 링크를 참조합니다.

[저작권 걱정 없는 이미지 찾는법](http://www.bloter.net/archives/178354)

이미지 중 아이콘 이미지들은 배경이 투명 효과가 있어야 하므로 icon 을 찾을 수 있는 전용 사이트를 참조합니다. 여러 사이트 중 제가 자주 쓰는 두 사이트를 첨부합니다.

[Icon Finder](https://www.iconfinder.com/)<br>
[Icon Archive](http://www.iconarchive.com/)

### 어플 아이콘 바꾸기

#### 현재 아이콘 이미지 확인
안드로이드에서 어플의 아이콘을 결정하는 요소는 어플 이름과 마찬가지로 Intent-Filter 에 category.LAUNCHER 로 등록된 Activity 의 아이콘 입니다.

하지만 MainActivty 항목에는 icon 속성이 없습니다.

```xml
<activity
        android:name=".MainActivity"
        android:label="@string/app_name" >
```

상단에 Application 태그를 확인하면 android:icon 속성이 있는것을 확인 가능합니다.

```xml
<application
        android:allowBackup="true"
        android:icon="@mipmap/ic_launcher"
        android:label="@string/app_name"
        android:theme="@style/AppTheme" >
```

Application 태그에서 설정된 속성은 포함된 모든 Activity 태그의 기본값으로 사용되게 됩니다. 

**따라서 MainActivity 에서는 icon 을 지정하지 않았지만 Application 태그의 icon 속성을 기본값으로 사용하게 됩니다. **

현재 어플리케이션 icon 은 @mipmap/ic_launcher 로 되어있습니다.  
@ 는 리소스의 위치이므로 res --> mipmap --> ic_launcher 를 확인합니다.

![ic_launcher](http://postfiles11.naver.net/20150401_186/akj61300_1427867760549tQrdq_PNG/ic_launcher.png?type=w2)

ic_launcher.png 는 hdpi,mdpi,xhdpi,xxhdpi 로 나뉘어져 있습니다. 디바이스의 dpi 에 따라 서로 다른 이미지를 쓰게 됩니다.

> ** dpi / ppi 란? ** <br>
> dpi(dot per inchi) 는 1인치에 몇개의 dot 가 들어가는지를 나타냅니다. 예를 들어 갤럭시 s4 와 같은 장비는 1080 * 1920 해상도 이고 5인치 이므로 441 ppi 를 가지게 됩니다.

#### 아이콘 이미지 mipmap 리소스 등록
위의 아이콘 사이트에서 상업 이용 무료 항목으로 적절한 것을 다운로드 받습니다.

> ** Icon Finder 에서 상업적 무료 아이콘 찾는법 ** <br>
> ![iconfinder-commercial-free](http://postfiles15.naver.net/20150401_14/akj61300_1427870048744ki5wJ_PNG/free-icon.png?type=w2)

저의 경우는 오늘의 치킨에서 사용할 이미지로 다음을 선택했습니다.

![아이콘](https://cdn2.iconfinder.com/data/icons/windows-8-metro-style/128/chiken.png)

다운로드한 png 파일의 이름을 구분을 위해 app_icon.png 로 바꾸고 res --> mipmap 디렉토리에 복사합니다.
> 안드로이드 리소스 파일 이름은 반드시 소문자로 이루어져야 합니다. 대문자는 에러가 발생하므로 주의합니다.

해당 이미지가 지원하는 dpi 가 어떤것인지 지정하는 팝업이 나오게 됩니다.

![choose-directory](http://postfiles10.naver.net/20150401_137/akj61300_14278700481713D197_PNG/Choose_Destination_Directory.png?type=w2)

다운 받은 아이콘은 128 * 128 사이즈이며 일반적으로 xhdpi 에서 사용하는 사이즈입니다.

[사이즈별 아이콘 dpi 지정 참조](http://developer.android.com/design/style/iconography.html)

xhdpi 를 선택하고 OK 를 누르면 mipmap 리소스로 app_icon 이 등록된 것이 확인 가능합니다.

![app_icon_reg](http://postfiles9.naver.net/20150401_120/akj61300_1427870466911bVf1k_PNG/mipmap-icon.png?type=w2)

#### 어플 아이콘 이미지 변경 
이제 등록한 app_icon.png 를 사용하기 위하여 AndroidManifest.xml 에 Application 태그를 다음과 같이 변경합니다. 

```xml
<application
    android:allowBackup="true"
    android:icon="@mipmap/app_icon"
    android:label="@string/app_name"
    android:theme="@style/AppTheme" >
```

#### 어플 아이콘 확인
에뮬레이터에 혹은 장치에서 새로 어플을 빌드후 설치하면 다음과 같이 아이콘 변경을 확인 가능합니다.

![icon_changed](http://postfiles6.naver.net/20150401_5/akj61300_1427870834919YaOv8_PNG/icon_changed.png?type=w2)

### 이미지 drawable 리소스 등록
이미지 역시 아이콘처럼 상업적 이용 가능 이미지를 찾습니다. 다운로드한 이미지는 현재 데이터의 개수인 3개를 준비합니다. 

이미지의 이름을 소문자 형태로 변경 후 res --> drawable 디렉토리에 복사합니다. 저는 chicken_nene.jpg, chicken_gubne.png, chicken_bbq.png 로 변경하였습니다.

res --> drawable 디렉토리에 파일을 복사합니다. 
![chicken_iamges](http://postfiles9.naver.net/20150401_184/akj61300_1427879034488E61GS_PNG/chicken_images2.png?type=w2)

이것으로 치킨 이미지 등록까지 완료되었습니다.

> ** drawable 가 mipmap 은 왜 구분되는가? **<br>
> 안드로이드 이미지를 사용하기 위해서는 mipmap 과 drawable 두 가지 리소스를 쓸 수 있고 두 리소스 모두 dpi 별 분리가 가능합니다. <br>
> 두 가지가 분리되는 이유는 어플 아이콘과 일반 이미지는 사용하는 어플이 다르기 때문입니다. 어플 내 일반 이미지는 디바이스의 dpi 에 따라 분리됩니다.
> <br>그러나 어플 아이콘은 런쳐라는 다른 어플에서 사용하기 때문에 성격이 다릅니다. 
> <br>예를 들면 hdpi 에 태블릿 런쳐는 xhdpi 아이콘을 요청할 수도 있습니다. 
> <br>따라서 어플 아이콘은 mipmap 으로 나머지 이미지들은 drawable 리소스로 등록하는 것을 권장합니다.

### ImageView 사용
안드로이드 는 이미지를 사용하기 위한 View 로 ImageView 를 제공합니다. ImageView 가 아니어도 일반 View background 속성으로도 적용은 가능합니다.

먼저 View.background 속성을 지정하는 방법입니다.

#### View.Background
View 는 background 속성으로 이미지를 보여주는것이 가능합니다. 

res --> layout --> activity_main.xml Text 편집모드에서 최상단 RelativeLayout 에 background 속성을 추가합니다.

```xml
<RelativeLayout 
...
    android:background="@drawable/chicken_nene">
```

Design 모드로 가면 배경이 변경된것을 확인 가능합니다.

![view.background](http://postfiles10.naver.net/20150401_265/akj61300_1427884266348rhSfG_PNG/view.background.png?type=w2)

이미지를 이렇게 사용할 것은 아니므로 백그라운드 속성은 다시 삭제해 줍니다.

#### ImageView
이미지 뷰는 일반적인 뷰의 background 보다 더 다양한 이미지 옵션을 제공합니다. src 속성과 scaleType 속성을 추가적으로 제공합니다.

* src : 이미지 뷰가 보여줄 이미지의 소스
* scaleType : 뷰의 영역에 따라 확대 타입 결정

scaleType 는 다음 값 을 지정 가능합니다.

|scaleType|설명|
|-----|-----|
|CENTER |이미지를 가운데에 배치하고 Scale 은 하지 않음.|
|CENTER_CROP|이미지 뷰 사이즈에 가로 세로 중 보다 큰 쪽으로 Scale 후 가운데 배치.|
|CENTER_INSIDE|이미지 뷰 사이즈에 가로 세로 중 보다 작은 쪽으로 Scale 후 가운데 배치|
|FIT_CENTER|가운데에 맞추고 이미지가 모두 보이게 비율 조정|
|FIT_END|뷰의 영역 끝단에 맞추고 이미지를 모두 보이도록 비율 조정|
|FIT_START|뷰의 영역 시작 부분에 맞추고 이미지 모두 보이도록 비율 조정|
|FIT_XY|이미지의 원본 비율과 상관없이 뷰의 영역에 맞추어 scale|
|MATRIX|Scale using the image matrix when drawing. |

일반적으로 쓰이게 되는 값은 FIT_CENTER 입니다.

activity_main.xml 파일 RelativeLayout 최하단에 이미지뷰를 넣은 모습입니다.

```xml
...
    <ImageView
            android:scaleType="fitCenter"
            android:src="@drawable/chicken_bbq"
            android:layout_width="match_parent"
            android:layout_height="match_parent"/>
</RelativeLayout>
```

![imageview](http://postfiles11.naver.net/20150401_170/akj61300_1427885655201wGWTi_PNG/imageview.png?type=w2)



## 날짜마다 다른 결과 만들기
지금까지 작업된 어플은 입력된 이름에 따라 날짜와 관계없이 같은 결과가 나오게 됩니다. 어플 이름이 오늘의 치킨인 만큼 날짜에 따라 다른 결과를 만들어 보겠습니다.

날짜마다 다른 결과를 만들기 위해서는 사용자가 입력한 문자열에 현재 날짜의 문자열을 더하면 됩니다. 예를 들면 **"홍길동"** 이란 문자열에 오늘의 날짜인 **"2015년04월04일홍길동"** 이란 문자열을 생성하면 해결 됩니다. 

### 현재 시간을 구하는 방법
안드로이드에서 현재시간을 얻기 위해서는 일반적으로 Date, Calendar 클래스를 사용합니다. Date 와 Calnendar 를 통해 현재 시간을 얻는 방법은 다음과 같습니다.
```java
// 현재시간의 Date 클래스 인스턴스를 생성
Date rightNow = new Date();
```

### 현재 시간을 문자열로 변경방법
Date, Calendar 는 현재 시간을 millisecond 단위로 long 값으로 결정합니다. 이 숫자 값을 문자열로 포매팅 할 방법이 필요합니다.

SimpleDateFormat 은 시간 값을 전달된 포맷 형태로 문자열을 반환하는 클래스 입니다. 2012년04월04일 같은 형태로 포맷팅 하는 방법은 다음과 같습니다.

```java
// yyyy년MM월dd일 형태의 SimpleDateFormat 생성
SimpleDateFormat format = new SimpleDateFormat("yyyy년MM월dd일", Locale.KOREA);
// 현재시간을 문자열로 포맷팅
format.format(new Date());
```

> **SimpleDateFormat 문자열 포맷 더 알아보기**<br>
> yyyy-MM-dd HH:mm:ss : 2015-04-04 14:20:35<br>
> 추가 참조링크 [http://developer.android.com/reference/java/text/SimpleDateFormat.html](http://developer.android.com/reference/java/text/SimpleDateFormat.html)

### 어플의 현재날짜에 따라 다른 값이 나오도록 변경
MainActivity.java 에서 button 의 View.OnClickListener 의 onClick 메소드를 다음과 같이 변경해 줍니다. 

```java
// 버튼에 클릭 이벤트 리스너를 설정
button.setOnClickListener(new View.OnClickListener() {
    @Override
    public void onClick(View view) {
        // 버튼이 눌렸을 때 실행된다

        // 텍스트필드(EditText) 에 문자열을 가져온다
        EditText editText = (EditText) findViewById(R.id.editText);
        String nameString = editText.getText().toString();

        // 오늘의 날짜 문자열을 이름에 합성한다.
        // ex) 이름: 홍길동, 날짜:2015년04월04일 --> 2015년04월04일홍길동
        // yyyy년MM월dd일 형태의 SimpleDateFormat 생성
        SimpleDateFormat format = new SimpleDateFormat("yyyy년MM월dd일", Locale.KOREA);
        // 날짜와 이름 문자열 합성
        nameString = format.format(new Date()) + nameString;
....
```



## 자주 사용 되는 입력 위젯
### Spinner
### Switch
### CheckBox

## 결과화면 만들기
### ViewGroup 계층구조
### 결과 레이아웃 만들기
### View.setVisivility() 를 이용한 UI 전환

## 마켓 어플 등록
## 각자 응용하기

## 비 전공자를 위한 해시함수, 해시코드










