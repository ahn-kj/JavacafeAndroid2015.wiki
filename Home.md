# Javacafe 2015<br> 실전 안드로이드 스터디 1주차  
![ccl](https://rv.wkcdn.net/http://rigvedawiki.net/r1/pds/_ed_81_ac_eb_a6_ac_ec_97_90_ec_9d_b4_ed_8b_b0_eb_b8_8c_20_ec_bb_a4_eb_a8_bc_ec_a6_88_20_eb_9d_bc_ec_9d_b4_ec_84_a0_ec_8a_a4/CC-BY-NC-ND.png)  
creator : rnlwjd0613@gmail.com, akj61300@naver.com
<br>

**스터디 일자 : 2015년 03월 28일 10시 30분**  
**팀장 : 안귀정**  
**참여인원 : 안귀정, 유미령, 우원택, 신윤희, 최영헌, 하태석, 홍성남, 엄주영 (8명)**  
![photo](http://postfiles5.naver.net/20150328_4/akj61300_14275235785254MM7n_PNG/%BD%BA%C5%A9%B8%B0%BC%A6_2015-03-28_%BF%C0%C8%C4_3.18.41.png?type=w2)


## Study 진행방식
* 스터디 내용은 많은 사람들의 기반 실력이 차이가 날 것이기 때문에 개발 지식이 없어도 어플 제작이 가능한 것을 목표로 합니다.
* 따라서 내용이 너무 쉬운 경우 양해 부탁 드립니다.(그 시간에 다른 응용을 하셔도 됩니다)
* 스터디 시간 내에 기획부터 디자인 개발 배포까지 전부 진행할 수 있도록 합니다.
* 코드와 제품의 품질보다는 스터디 시간 내에 배포가 가능한 것을 우선적으로 합니다.
* 배포된 어플 링크를 스터디 결과 정리에 사용할 예정입니다.

## Android 어플 개발 개요
![dev_plan](http://egodeveloper.iptime.org/screenshot/javacafe_study_2015_week1/javacafe_study_android_week1_plan.png)

안드로이드 어플 개발은 일반적으로 무엇을 만들지 아이디어를 기획하고 설계하는 과정을 거쳐 구현을 하게 됩니다. 구현이 완료되면 구글 플레이 스토어 를 통하여 베타 테스트를 진행하고 가격을 결정하여 배포를 하게 됩니다. 

스터디 에서는 시간 관계 상 기획 부분과 베타 테스트 부분을 생략하고 정해진 기획 아이템에서 각자의 개성에 따라 수정 후 마켓 에 배포하는 것까지 진행합니다.

## 문자열 해시 매핑 어플 소개

### 문자열 해시 매핑 어플 이란?
문자열 해시 매핑 어플 은 사용자로부터 입력 받은 값을 바탕으로 문자열을 생성하고 문자열의 해시 코드를 이용하여 결과와 매핑 하는 어플 입니다.

![string_hash_general](http://egodeveloper.iptime.org/screenshot/javacafe_study_2015_week1/javacafe_study_android_week1_stringhashgeneral.png)

### 이런 종류의 어플은 뭐가 있나?

![string_hash_ex](http://egodeveloper.iptime.org/screenshot/javacafe_study_2015_week1/javacafe_study_android_week1_stringhashex.png)

이 외에도 수많은 어플이 마켓에 등록되어 있습니다.

### 문자열 해시 매핑 어플 개발을 위해 공부 해야 하는 것

#### 안드로이드 개발 환경 설정
* JDK  
Android 는 JAVA 언어를 사용하여 개발하므로 JDK 가 설치되어 있어야 합니다.

* Android Studio  
Android 개발을 위한 통합 개발 환경(IDE) 입니다.

* Git  
소스의 버전(리비전)을 관리하는 도구 입니다.

#### 안드로이드 어플 기본지식
* App Component  
안드로이드에서 동작하는 어플의 기본적인 구성요소를 말합니다.
크게 Activities, Services, Content providers, Broadcast receivers 가 있습니다. 각 구성요소는 독립적인 라이프 싸이클과 Entry Point 를 가집니다.

* Activity  
Activity 는 어플 구성요소 중 사용자와 상호 작용할 수 있는 화면을 제공하는 컴포넌트 입니다. 대개의 경우 장치(폰 등) 의 화면을 전부 차지하지만 그보다 작게 만드는것도 가능합니다.

* Intent  
인텐트 는 어플의 구성요소에게 작업을 요청하는 메세지 객체 입니다. 일반적으로 액티비티 실행, 서비스 실행, 브로드캐스트 메세지 전송의 3가지 사용법이 있습니다.

* AndroidManifest.xml  
모든 어플리케이션은 반드시 ROOT 경로에 AndroidManifest.xml 파일을 가지고 있어야 합니다. 매니페스트 파일은 어플의 필수적인 정보를 시스템에 알려주는 역할을 합니다.

* Resource  
안드로이드는 어플에서 사용하는 이미지, 문자열, 레이아웃 등의 자원을 Resource 로 관리합니다.

* View  
UI 를 구성하는 가장 기본적인 요소입니다. 화면에서 사각형 영역을 차지하며 드로잉 과 이벤트 처리를 담당합니다.

* ViewGroup  
ViewGroup 은 다른 View 를 포함할 수 있는 특별한 뷰 입니다. 여기서 ViewGroup 을 Parent View, ViewGroup 에 포함된 Viwe 들을 Children View 라고 부릅니다. ViewGroup 은 레이아웃과 ViewContainer 의 기본 클래스 입니다. 

* Layout  
레이아웃은 ViewGroup 에 포함 된 뷰들의 배치를 담당하여 UI 의 시각적 구조를 정의하는 클래스입니다. 자주 쓰는 레이아웃으로는 RelativeLayout, LinearLayout 등이 있습니다.

* View.OnClickListenr  
뷰가 클릭되는 경우 View 에 등록된 OnClickListener 를 통해 이벤트를 전달합니다. 뷰의 클릭이벤트 발생 시 호출되는 인터페이스에서 실제로 작업해야 하는 내용을 작성합니다.

#### 문자열 해시 매핑 방법
* String.hashCode()  
String 클래스의 hashCode() 메소드는 문자열을 기반으로 각각 다른 해시코드를 얻을 수 있습니다.

* Modulus Operator  
문자열의 해시 코드를 결과로 매핑하기 위해 결과 집합의 공역으로 매핑 할 필요가 있습니다. 나머지 연산자 는 몫 보다 작은 값을 보장하므로 나머지 연산자를 사용합니다.

* Math.abs()  
해시코드를 나눈 값은 음수가 나올 가능성이 있습니다. 결과값을 집합의 인덱스(양수) 로 바꾸기 위해 절대값을 사용합니다. Math.abs() 로 절대값을 만들 수 있습니다.


#### 안드로이드 어플 배포 방법
* 구글 개발자 등록  
어플을 플레이 스토어에 배포하기 위해서 구글 개발자 계정 등록이 필요합니다.

* 어플 Signing  
플레이스토어에 배포하기 위해서는 어플에 고유의 키를 통해 사이닝을 해야합니다.

* Play Store 업로드  
플레이 스토어에 업로드하기 위해서는 고화질 아이콘 이미지, 스크린 샷, 어플 설명등 필수적으로 작성해야 하는 사항들이 있습니다.

## Google 개발자 계정 등록
### Google Play Developer Console 방문
[https://play.google.com/apps/publish/](https://play.google.com/apps/publish/
)

### 개발자 계약 수락

![javacafe_study_android_week1_regdev](http://egodeveloper.iptime.org/screenshot/javacafe_study_2015_week1/javacafe_study_android_week1_regdev.png)

Google Play 개발자 배포 계약 동의 체크

### 구매 검토에서 결제 수단 추가
![javacafe_study_android_week1_pay](http://egodeveloper.iptime.org/screenshot/javacafe_study_2015_week1/javacafe_study_android_week1_pay.png)

결제 수단 에서 [새 결제 방법 추가] 선택

### 새 결제 방법 추가
![javacafe_study_android_week1_card](http://egodeveloper.iptime.org/screenshot/javacafe_study_2015_week1/javacafe_study_android_week1_card.png)

VISA, Master 등 해외 결제 가능한 카드 정보 입력
카드 정보 입력 후 해당 결제 수단으로 구매 버튼 클릭!

## 안드로이드 개발 환경 준비
### JDK
#### JDK 다운로드 및 설치
[http://www.oracle.com/technetwork/java/javase/downloads/index.html](http://www.oracle.com/technetwork/java/javase/downloads/index.html)  
각 OS 플랫폼에 맞게 설치

#### JDK 패스 설정
참조 링크  
[http://akj61300.blog.me/80132939115?Redirect=Log&from=postView](http://akj61300.blog.me/80132939115?Redirect=Log&from=postView)

### Android Studio

#### Android Studio 다운로드
[http://developer.android.com/sdk/index.html](http://developer.android.com/sdk/index.html)

Android Studio 설치   
더블 클릭 후 next 버튼만 클릭하면 자동 진행  

#### Android Tool 패스 설정
참조 링크  
[http://androidhuman.tistory.com/161](http://androidhuman.tistory.com/161)

## 문자열 해시 매핑 어플 제작
### 아이템 선정
> 1. 오늘 디저트 뭐먹지?(홍성남)
> 2. 오늘 술 뭐먹지?(하태석)
> 3. 하드캐리할 나의 롤챔프는?(유미령)
> 4. 오늘 당신의 점심(엄주영)
> 5. 별자리 커플궁합(신윤희)
> 6. 오늘의 커피(우원택)
> 7. 오늘 점심 뭐먹지?(최영헌)
> 8. 오늘의 치킨(안귀정)


### 프로젝트 생성과 Hello World 실행해보기

![create_project](http://postfiles15.naver.net/20150326_270/akj61300_1427358301878j8ohD_PNG/image04.png?type=w2)  
Android Studio 실행 후 Start a new Android Studio Project 클릭.

![configure project](http://postfiles12.naver.net/20150328_267/akj61300_1427526632824964pn_PNG/%BD%BA%C5%A9%B8%B0%BC%A6_2015-03-28_%BF%C0%C8%C4_3.39.39.png?type=w2)  

Application name Company Domain 을 적으면 자동으로 package name 이 생성됩니다. 예제 스크린 샷에서는 보통 회사 도메인을 개발자계정 아이디를 사용하면 유니크한 패키지 네임을 얻을 수 있습니다. 예제 어플은 오늘의 점심메뉴 어플로 할것이라서 콩글리시로 TodayLunch 라고 지었습니다.
> 패키지 이름은 어플의 고유한 식별자가 되므로 **반드시 유니크** 할 수 있도록 Appliction 이름과 도메인 이름을 설정합니다.

![run_on_app](http://postfiles14.naver.net/20150326_269/akj61300_1427359813966XExMs_PNG/image11.png?type=w2)  
어플이 실행 될 타겟 장치를 선택합니다. 스터디에서는 시간 관계상 폰과 태블릿만 다룰 것이므로 해당부분만 체크합니다.  
Minimum SDK는 어플이 지원하는 가장 최하위 버전의 안드로이드 입니다. 여기서는 기본 선택인 API 14 를 선택 합니다.
> Minimum SDK 버전보다 낮은 안드로이드 장치에서는 어플이 실행되지 않으며 마켓에서도 검색 되지 않습니다. API 14 를 선택하면 현재 90.4% 의 장치를 호환합니다. 각 API 레벨마다 현재 호환 가능한 장치의 퍼센테이지를 하단에서 확인 가능합니다.  

![activity_template](http://postfiles13.naver.net/20150326_108/akj61300_1427360909653tyXE8_PNG/image03.png?type=w2)  
기본으로 실행될 Activity 의 템플릿을 선택합니다. 여기서는 최대한 간단하게 만들 것이므로 Blank Activity 를 선택합니다.

![activity_name_create](http://postfiles14.naver.net/20150326_29/akj61300_1427361385560Sdtod_PNG/image10.png?type=w2)  
기본으로 실행 될 Activity 의 이름을 설정합니다. 액티비티 이름에 따라 자동으로 레이아웃과 메뉴의 XML 코드가 생성됩니다. 
Finish 를 눌러 프로젝트를 생성합니다.

![app_run_hello](http://postfiles11.naver.net/20150328_10/akj61300_1427528566584D5JYQ_PNG/run_app.png?type=w2)  
프로젝트 생성 후 상단 run 'app' 버튼을 클릭하면 빌드 후 어플이 실행됩니다.

![hello_world](http://postfiles1.naver.net/20150328_240/akj61300_1427527746075HcJGu_PNG/hello.png?type=w2)  

### 프로젝트 구조 설명
![project_structure](http://postfiles12.naver.net/20150328_43/akj61300_14275287508784XmLi_PNG/struct_project.png?type=w2)

* manifests
AndroidManifest.xml 과 같은 manifest 파일이 들어가게 됩니다.

* java
어플에서 사용하는 자바 소스들이 들어가게 됩니다. 사용자와 상호 작용하여 처리할 작업은 자바 소스에서 하게 됩니다.

* res
어플에서 사용하는 레이아웃, 이미지, 문자열 등의 리소스들이 들어가는 디렉토리입니다.

* Gradle Scripts
안드로이드 스튜디오는 Android 어플을 빌드하고 라이브러리를 관리하기 위한 툴로 Gradle 을 사용합니다. 모듈 의존성 관리와 빌드 방법을 서술하는 스크립트들이 들어가게 됩니다.

### AndroidManifest.xml 살펴보기
```xml
<?xml version="1.0" encoding="utf-8"?>
<manifest xmlns:android="http://schemas.android.com/apk/res/android"
    package="com.rnlwjd0613.todaylunch" >

    <application
        android:allowBackup="true"
        android:icon="@mipmap/ic_launcher"
        android:label="@string/app_name"
        android:theme="@style/AppTheme" >
        <activity
            android:name=".MainActivity"
            android:label="@string/app_name" >
            <intent-filter>
                <action android:name="android.intent.action.MAIN" />

                <category android:name="android.intent.category.LAUNCHER" />
            </intent-filter>
        </activity>
    </application>

</manifest>
```

AndroidManifest.xml 은 시스템에 App Component 들을 알려주는 역할을 합니다. 최상단 태그는 manifest 태그 입니다. 각 태그별로 현재 자동완성된 요소를 설명하면 다음과 같습니다.

#### manifest
|속성|설명|
|-----|-----|
|xmlns|xml 에서 사용하는 namespace, xml 자동완성과 관련있음|
|package|어플의 고유 아이디. 반드시 유니크한 이름이어야 함|

#### appplcation
|속성|설명|
|-----|-----|
|android:allowBackup|어플이 백업을 허용할것인지 여부|
|android:icon|런쳐(바탕화면?) 에서 보일 아이콘 이미지|
|android:label|어플 이름 문자열. 런쳐에서 이 값으로 이름이 보이게 됨|
|android:theme|어플 전체의 테마|

#### activity
|속성|설명|
|-----|-----|
|android:name|Activity 의 패키지 이름. "." 은 어플리케이션 패키지에서의 상대적 경로|
|android:label|Activity 의 이름 문자열, Activity 타이틀에 해당 문자열이 나오게 됨|

#### intent-filter
Activity 가 받을 수 있는 Intent 를 정의.

#### action
Intent 의 action. android.intent.action.MAIN 은 Activity 의 Entry Point 를 시작한다는 의미.

#### category
Intent 의 타입. android.intent.category.LAUNCHER 은 런쳐에서 진입된다는 의미.





### UI 변경해보기
#### UI Designer / Text 모드
res --> layout --> activity_main.xml 열기

![ui_designer](http://postfiles10.naver.net/20150327_153/akj61300_14274211393823sE7q_PNG/ui_designer.png?type=w2)

* Design 모드
드래그 드랍 형태로 UI 구성요소를 배치하고 속성 설정을 통해 디테일한 조정이 가능합니다. 가장 상위 Parent 가 되는 레이아웃에 따라 드래그 앤 드랍에는 제한이 있습니다.

* Text 모드
직접 XML 을 편집해 UI 를 구성합니다. UI 구성요소에 대한 내용을 충분히 숙지한 경우 디자인 모드보다도 더 선호하는 경우가 많습니다. 

#### Screen Size Fragmentation 과 Layout 의 중요성
안드로이드 장치는 매우 다양한 스크린을 지원합니다. 때문에 pixel 단위에 절대 좌표를 지정하여 UI 를 구성하는 경우 장치마다 화면이 다르게 나오며 심한 경우 View 들이 겹치거나 보이지 않게 되는 수도 있습니다. 다음 그림은 안드로이드의 스크린 사이즈 종류를 도식화 한 것입니다. 
![scrren_size_fragmentation](http://d2cpknllkuywe0.cloudfront.net/images/frag_android_screen_res_weighted.png)
[이미지 원문 링크](http://opensignal.com/reports/fragmentation.php)

안드로이드 장치의 화면 사이즈가 다양한 만큼 어플 개발에 있어서도 다양한 스크린 사이즈에 대응하는 레이아웃을 만드는 방법이 매우 중요합니다. 

#### RelativeLayout
RelativeLayout 은 포함하고 있는 Children View 들과 Parent View 의 서로 상대적인 위치를 지정하여 배치하는 레이아웃 입니다. 서로 뷰들을 상대적으로 참조하므로 다양한 스크린 사이즈에 대응하기 적합합니다.

다음 그림은 RelativeLayout 을 사용하여 뷰를 배치한 샘플입니다.

![relative_layout_describe](http://postfiles14.naver.net/20150328_189/akj61300_14275289365027EbAg_PNG/relativelayout_ex02.png?type=w2)

그림에서는 Parent View 와 이미 있는 Children View 를 기준으로 배치가 되어있습니다. Relative Layout 에서 뷰를 배치하는 방법은 크게 Parent View 를 기준으로 삼는 것과 ViewGroup 내부의 다른 Children View 를 기준으로 배치하는 방법이 있습니다.

##### Parent View 를 기준으로 하는 배치방법

상대적으로 배치를 하기위해 언제나 사용가능한 방법은 parent view 를 기준으로 하는것 입니다. parent view 를 기준으로 배치하는 주요 속성은 다음과 같습니다.

| 속성 | 설명 |
|--------|--------|
|layout_alignParentTop|Parent View 영역 상단에 배치합니다. |
|layout_alignParentBottom|Parent View 영역 하단에 배치합니다.|
|layout_alignParentLeft|Parent View 영역 좌측에 배치합니다.|
|layout_alignParentRight|Parent View 영역 우측에 배치합니다.|
|layout_centerInParent|Parent View 영역 정중앙에 배치합니다.|
|layout_centerHorizontal|Prent View Horizontal 가운데에 배치합니다.|
|layout_centerVertical | Prent View Vertical 가운데에 배치합니다. |

##### 같은 Parent View 에 속한 Children View 를 기준으로 배치방법
|속성 | 설명 |
|------|------|
|layout_above|주어진 id를 가진 뷰 기준선 위에 배치|
|layout_alignBottom|주어진 id를 가진 뷰 기준선 아래에 배치|
|layout_toLeftOf|주어진 id를 가진 뷰 기준선 왼쪽에 배치|
|layout_toRightOf|주어진 id를 가진 뷰 기준선 오른쪽에 배치|

> 여기서 다루는 속성은 RelativeLayout 에서 사용할 수 있는 속성 중 일부입니다. 더 자세한 사항은 다음 링크에서 참조 가능합니다. [http://developer.android.com/reference/android/widget/RelativeLayout.LayoutParams.html](http://developer.android.com/reference/android/widget/RelativeLayout.LayoutParams.html)

#### margin 과 padding 으로 뷰 간격 조정
레이아웃에서 뷰들의 간격은 margin 값과 padding 값으로 조정 가능합니다.

![margin_padding](http://postfiles6.naver.net/20150327_101/akj61300_1427445111945uCrB2_PNG/%BD%BA%C5%A9%B8%B0%BC%A6_2015-03-27_%BF%C0%C8%C4_5.31.27.png?type=w2)

View 는 자신의 영역과 실제로 Content 를 Drawing 하는 영역이 있습니다. 여기서 뷰의 영역(Boarder) 외부에서의 간격을 margin 이라 부르고 뷰의 영역에서 Content 영역과의 간격을 padding 이라고 합니다.

안드로이드에서 margin 과 padding 을 조정하는 속성들은 다음과 같습니다.

|속성|설명|
|-----|-----|
|layout_marginBottom|현재 뷰의 하단으로 margin 을 설정|
|layout_marginTop|현재 뷰의 상단으로 margin 을 설정|
|layout_marginLeft|현재 뷰의 좌측으로 margin 을 설정|
|layout_marginRight|현재 뷰의 우측으로 margin 을 설정|
|layout_paddingBottom|현재 뷰의 하단으로 padding 을 설정|
|layout_paddingTop|현재 뷰의 상단으로 padding 을 설정|
|layout_paddingLeft|현재 뷰의 좌측으로 padding 을 설정|
|layout_pddingRight|현재 뷰의 우측으로 padding 을 설정|
[margin, padding 속성 더 알아보기](http://developer.android.com/reference/android/view/ViewGroup.MarginLayoutParams.html)

#### 드래그앤 드랍으로 UI 구성

* 기존 Hello World 텍스트 뷰 삭제
* 제목으로 사용할 Large Text 를 드래그 앤 드랍

![title_make](http://postfiles14.naver.net/20150327_125/akj61300_1427445514012HuW4g_PNG/make_title.png?type=w2)

* View 영역을 더블클릭하여 텍스트 변경

![title_make2](http://postfiles7.naver.net/20150328_150/akj61300_1427529106803vTyOs_PNG/text.png?type=w2)  
뷰를 더블 클릭하게 되면 id 와 텍스트를 편집 가능합니다. id 는 상대적인 배치를 하거나 소스에서 해당 뷰를 찾기 위해 레이아웃 내에서 고유해야 합니다. 여기서는 text 만 변경합니다. 


* TextFields --> Plain Text 를 가운데 위치에 드래그 앤 드랍

![make_textfield](http://postfiles8.naver.net/20150328_295/akj61300_1427529331628DMXe7_PNG/la02.png?type=w2)  

* 가장 자리를 양옆으로 끌어당겨 사이즈 확대

![field_resize](http://postfiles10.naver.net/20150328_105/akj61300_1427529433506iznzj_PNG/la03.png?type=w2)  

* EditText 영역을 선택 후 Properties 창에서 hint 입력 

![typename](http://postfiles12.naver.net/20150327_11/akj61300_1427447429151riDve_PNG/typename.png?type=w2)  

* Button 을 EditText 하단에 위치 후 사이즈를 EditText 와 같게 조정

![makeButton](http://postfiles9.naver.net/20150328_40/akj61300_1427529833981nOkVA_PNG/la04.png?type=w2)  

* Button 을 더블클릭후 텍스트 변경
![buttonText](http://postfiles2.naver.net/20150327_177/akj61300_1427447701186JOSa9_PNG/%BD%BA%C5%A9%B8%B0%BC%A6_2015-03-27_%BF%C0%C8%C4_6.14.22.png?type=w2)  

### 레이아웃 XML 과 소스의 연결
자동 생성된 MainActivity.java 는 3 개의 메소드가 이미 구현되어 있습니다.
각 메소드를 간단히 설명하면 다음과 같습니다. 
* protected void onCreate(Bundle savedInstanceState)
Activity 가 생성될 때 호출
주로 Activity 에서 사용하는 요소들을 초기화 하는데 사용함.

* public boolean onCreateOptionsMenu(Menu menu)
액티비티에서 menu 키를 눌러 메뉴가 생성될때 호출됨.
**이번 프로젝트에서는 사용하지 않을 예정**

* public boolean onOptionsItemSelected(MenuItem item)
메뉴에서 특정 메뉴 아이템을 고를때 호출됨
**이번 프로젝트에서는 사용하지 않을 예정**

이번 프로젝트에서 사용하는 코드는 onCreate 메소드 뿐이므로 해당 소스를 살펴보겠습니다.

``` java
// Activity 가 생성될 때 호출
// 주로 Activity 에서 사용하는 요소들을 초기화 하는데 사용함.
@Override
protected void onCreate(Bundle savedInstanceState) {
	super.onCreate(savedInstanceState);
    // Activity 가 사용하는 메인 뷰를 res/layout/activity_main.xml 로 구성함.
	setContentView(R.layout.activity_main);
}
```

XML 에서의 Button 의 id 를 이용해 Button 객체를 가져옵니다. 그리고 Button 이 클릭되었을 때의 이벤트 리스너를 설정합니다. 해당 부분이 추가된 코드는 다음과 같습니다.

``` java
@Override
protected void onCreate(Bundle savedInstanceState) {
	super.onCreate(savedInstanceState);
        // Activity 가 사용하는 메인 뷰를 res/layout/activity_main.xml 로 구성함.
	setContentView(R.layout.activity_main);

        // XML 에서 설정한 ID 를 이용해 View 객체를 가져옴.
	View button = findViewById(R.id.button);

        // 버튼에 클릭 이벤트 리스너를 설정
	button.setOnClickListener(new View.OnClickListener() {
		@Override
		public void onClick(View v) {
            // 클릭되었을 때의 이벤트 처리
		}
	});
}
```

클릭 되었을때의 이벤트를 처리하기 위해 해당 메소드에서 Toast 메세지를 띄워 보겠습니다.
Toast 메세지는 화면에 잠시 나타났다가 사라지는 팝업 메세지입니다.

onClick 메소드에 다음을 추가합니다.

``` java
// 버튼에 클릭 이벤트 리스너를 설정
button.setOnClickListener(new View.OnClickListener() {
	@Override
	public void onClick(View v) {
        // 클릭되었을 때의 이벤트 처리
		Toast.makeText(getApplicationContext(), "클릭됨", Toast.LENGTH_SHORT).show();
	}
});
```

안쓰이는 코드는 과감하게 지워줍니다.
이제 어플을 실행 후 버튼을 클릭하면 토스트 메세지를 확인 가능합니다.
![toastRun](http://postfiles14.naver.net/20150328_269/akj61300_1427530182038BWDjb_PNG/la07.png?type=w2)

현재는 토스트 메세지를 보여주지만 버튼이 클릭되었을때 해야하는 작업은 다음과 같습니다.
* EditText 의 문자열을 가져온다.
* 문자열의 hashCode 를 구한다.
* hashCode 를 데이터 배열의 사이즈로 나머지 연산을 한다.
* 결과 값을 인덱스로 하는 데이터를 화면에 보여준다.

해당 부분을 진행하기 위해서는 결과로 보여줄 데이터가 필요합니다.
결과 데이터를 간단하게 생성하겠습니다.
``` java
public class MainActivity extends ActionBarActivity {

    String[] foods = {"김치찌개","제육볶음","짜장면"};
    ...
```

다시 onClick 메소드를 다음과 같이 변경합니다.
``` java
// 버튼에 클릭 이벤트 리스너를 설정
button.setOnClickListener(new View.OnClickListener() {
	@Override
	public void onClick(View v) {
        // 클릭되었을 때의 이벤트 처리

        // EditText 의 문자열을 가져온다.
		EditText editText = (EditText) findViewById(R.id.editText);
		String editTextString = editText.getText().toString();

        // 문자열의 hashCode 를 구한다.
		int hashCode = editTextString.hashCode();

        // hashCode 를 데이터 배열의 사이즈로 나머지 연산을 한다.
		int index = hashCode % foods.length;

        // 음수일 수 있으므로 절대값을 구한다.
		index = Math.abs(index);

		// 결과 값을 인덱스로 하는 데이터를 화면에 보여준다.
        Toast.makeText(getApplicationContext(), foods[index], Toast.LENGTH_SHORT).show();
	}
});
```

현재까지 완성된 Activity 의 소스는 다음과 같습니다.

``` java
package com.rnlwjd0613.todaynamelunch;

import android.os.Bundle;
import android.support.v7.app.ActionBarActivity;
import android.view.View;
import android.widget.EditText;
import android.widget.Toast;


public class MainActivity extends ActionBarActivity {

    String[] foods = {"김치찌개", "제육볶음", "짜장면"};

    // Activity 가 생성될 때 호출
    // 주로 Activity 에서 사용하는 요소들을 초기화 하는데 사용함.
    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        // Activity 가 사용하는 메인 뷰를 res/layout/activity_main.xml 로 구성함.
        setContentView(R.layout.activity_main);

        // XML 에서 설정한 ID 를 이용해 View 객체를 가져옴.
        View button = findViewById(R.id.button);

        // 버튼에 클릭 이벤트 리스너를 설정
        button.setOnClickListener(new View.OnClickListener() {
            @Override
            public void onClick(View v) {
                // 클릭되었을 때의 이벤트 처리

                // EditText 의 문자열을 가져온다.
                EditText editText = (EditText) findViewById(R.id.editText);
                String editTextString = editText.getText().toString();

                // 문자열의 hashCode 를 구한다.
                int hashCode = editTextString.hashCode();

                // hashCode 를 데이터 배열의 사이즈로 나머지 연산을 한다.
                int index = hashCode % foods.length;

                // 음수일 수 있으므로 절대값을 구한다.
                index = Math.abs(index);

                // 결과 값을 인덱스로 하는 데이터를 화면에 보여준다.
                Toast.makeText(getApplicationContext(), foods[index], Toast.LENGTH_SHORT).show();
            }
        });
    }
}
```

실행화면
![run_week1](http://postfiles4.naver.net/20150328_35/akj61300_1427530447466UqMSi_PNG/week1_run.png?type=w2)




