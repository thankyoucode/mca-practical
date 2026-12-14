# MAD (Mobile Application Development) — Assignment 1

## Q1. What is the Android SDK?

> **Android SDK (Software Development Kit)** — *"The Android SDK is a software development kit that enables developers to create applications for the Android platform. It includes a comprehensive set of development tools such as a debugger, libraries, an emulator and documentation."* (Wikipedia)

The Android SDK provides the **APIs, libraries, build tools (`adb`, `aapt`, `dx`), emulator and platform files** needed to compile, debug and run Android apps. It is usually used through **Android Studio** and the **Gradle** build system. Each Android version has its own **SDK Platform** (API level).

**Conclusion:** The SDK is the complete toolkit for building, testing and debugging Android applications.

---

## Q2. State any one feature of Android.

> **Android** — *"Android is a mobile operating system based on a modified version of the Linux kernel and other open-source software, designed primarily for touchscreen mobile devices."* (Wikipedia)

**One feature:** **Open-source and customisable** — Android is based on the Linux kernel and allows manufacturers and developers to modify and extend the platform freely.

*(Other features: multitasking, rich UI widgets, app sandboxing, connectivity (Wi-Fi/Bluetooth/NFC), Google Play ecosystem.)*

---

## Q3. What is the purpose of the AndroidManifest.xml file?

> **AndroidManifest.xml** — *"The AndroidManifest.xml file is the manifest file in Android applications which presents essential information about the app to the Android system."* (Wikipedia)

Its purposes:

1. Declares the **package name** and app identity.
2. Declares **app components** — activities, services, broadcast receivers, content providers.
3. Declares **permissions** the app needs and permissions it grants.
4. Specifies **hardware/software features** required.
5. Declares the **minimum, target and compile SDK versions**.
6. Registers **intent filters** (e.g., the launcher activity).

**Conclusion:** The manifest is the app's "identity card" that tells Android what the app contains and what it is allowed to do.

---

## Q4. What is an Activity in Android?

> **Activity (Android)** — *"An activity is a single, focused thing that the user can do. Almost all activities interact with the user, so the activity class takes care of creating a window for you in which you can place your UI."* (Android Developers / Wikipedia)

An **Activity** is a screen with a user interface — e.g., a login screen, a list screen or a settings screen. It is a subclass of `android.app.Activity` (or `AppCompatActivity`) and is declared in `AndroidManifest.xml`. Activities are managed by the **Activity Manager** and follow a lifecycle (`onCreate → onStart → onResume → …`). One app can have many activities; one is the **launcher** activity.

**Conclusion:** An Activity represents one screenful of UI and is the primary building block for user interaction.

---

## Q5. Explain the basic structure of an Android application with a neat diagram or suitable example.

### Definition (Wikipedia reference)

> An **Android application** is packaged as an **APK (Android Package)** containing compiled code (DEX), resources, the manifest and assets, built from a standard directory structure defined by the Android build system.

### Basic Structure / Project Layout

<div style="font-family:Consolas,monospace;font-size:13px;border:1px solid #ccc;border-radius:8px;padding:14px;margin:14px 0;line-height:1.6;">
<b>MyApp/</b><br>
├── <b>app/</b><br>
│&nbsp;&nbsp;&nbsp;├── <b>src/main/java/…</b>&nbsp;&nbsp;&nbsp;→ Java/Kotlin source (Activities, classes)<br>
│&nbsp;&nbsp;&nbsp;├── <b>src/main/res/</b>&nbsp;&nbsp;&nbsp;→ resources<br>
│&nbsp;&nbsp;&nbsp;│&nbsp;&nbsp;&nbsp;├── layout/&nbsp;&nbsp;&nbsp;→ XML UI layouts<br>
│&nbsp;&nbsp;&nbsp;│&nbsp;&nbsp;&nbsp;├── drawable/&nbsp;&nbsp;&nbsp;→ images/icons<br>
│&nbsp;&nbsp;&nbsp;│&nbsp;&nbsp;&nbsp;├── values/&nbsp;&nbsp;&nbsp;→ strings.xml, colors.xml, themes.xml<br>
│&nbsp;&nbsp;&nbsp;│&nbsp;&nbsp;&nbsp;└── mipmap/&nbsp;&nbsp;&nbsp;→ launcher icons<br>
│&nbsp;&nbsp;&nbsp;├── <b>AndroidManifest.xml</b>&nbsp;&nbsp;&nbsp;→ app declaration<br>
│&nbsp;&nbsp;&nbsp;└── <b>build.gradle</b>&nbsp;&nbsp;&nbsp;→ dependencies &amp; config<br>
├── <b>gradle/</b>&nbsp;&nbsp;&nbsp;→ Gradle wrapper<br>
└── <b>settings.gradle</b>&nbsp;&nbsp;&nbsp;→ project settings
</div>

### Component Diagram

<div style="font-family:Arial,sans-serif;text-align:center;margin:16px 0;font-size:13px;">
  <div style="display:flex;gap:14px;justify-content:center;flex-wrap:wrap;">
    <div style="border:2px solid #2980b9;border-radius:8px;padding:10px;width:130px;"><b>Activity</b><br><span style="font-size:11px;">UI screen</span></div>
    <div style="border:2px solid #27ae60;border-radius:8px;padding:10px;width:130px;"><b>Service</b><br><span style="font-size:11px;">background work</span></div>
    <div style="border:2px solid #e67e22;border-radius:8px;padding:10px;width:130px;"><b>Broadcast Receiver</b><br><span style="font-size:11px;">system events</span></div>
    <div style="border:2px solid #8e44ad;border-radius:8px;padding:10px;width:130px;"><b>Content Provider</b><br><span style="font-size:11px;">shared data</span></div>
  </div>
  <div style="margin-top:12px;padding:8px;color:#fff;border-radius:7px;max-width:560px;margin-left:auto;margin-right:auto;">AndroidManifest.xml declares all components &amp; permissions</div>
</div>

### Example — minimal structure

**Layout `res/layout/activity_main.xml`:**

```xml
<LinearLayout xmlns:android="http://schemas.android.com/apk/res/android"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:orientation="vertical"
    android:padding="16dp">

    <TextView
        android:id="@+id/tvHello"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="Hello Android!" />
</LinearLayout>
```

**Activity `MainActivity.java`:**

```java
public class MainActivity extends AppCompatActivity {
    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);   // link layout to activity
    }
}
```

**Manifest:**

```xml
<manifest xmlns:android="http://schemas.android.com/apk/res/android"
    package="com.example.myapp">
    <application ...>
        <activity android:name=".MainActivity"
            android:exported="true">
            <intent-filter>
                <action android:name="android.intent.action.MAIN" />
                <category android:name="android.intent.category.LAUNCHER" />
            </intent-filter>
        </activity>
    </application>
</manifest>
```

### Build & Run Flow

<div style="font-family:Arial,sans-serif;text-align:center;margin:14px 0;font-size:12px;">
  <span style="padding:6px 10px;background:#d6eaf8;border-radius:6px;">Source + Resources</span> &#8594;
  <span style="padding:6px 10px;background:#d5f5e3;border-radius:6px;">Gradle build</span> &#8594;
  <span style="padding:6px 10px;background:#fdebd0;border-radius:6px;">DEX + APK</span> &#8594;
  <span style="padding:6px 10px;background:#fadbd8;border-radius:6px;">Install on device/emulator</span>
</div>

**Conclusion:** An Android app consists of source code, resources, a manifest and Gradle configuration, packaged into an APK that runs on the device using the four core components.

---

## Q6. Explain the Android Activity lifecycle with a diagram and describe the role of onCreate(), onStart(), onResume(), onPause(), onStop(), and onDestroy().

### Definition (Wikipedia reference)

> **Activity lifecycle** — *"The Android activity lifecycle is the set of states an activity goes through from its creation to its destruction, managed by a series of callback methods invoked by the Android system."* (Android Developers / Wikipedia)

### Lifecycle Diagram

<div style="font-family:Arial,sans-serif;text-align:center;margin:16px 0;font-size:13px;">
  <div style="display:flex;flex-direction:column;align-items:center;gap:5px;">
    <div style="display:inline-block;padding:7px 16px;background:#2c3e50;color:#fff;border-radius:7px;font-weight:bold;">Activity launched</div>
    <div style="color:#555;">&#8595;</div>
    <div style="display:inline-block;padding:7px 16px;background:#2980b9;color:#fff;border-radius:7px;font-weight:bold;">onCreate()</div>
    <div style="color:#555;">&#8595;</div>
    <div style="display:inline-block;padding:7px 16px;background:#3498db;color:#fff;border-radius:7px;font-weight:bold;">onStart()</div>
    <div style="color:#555;">&#8595;</div>
    <div style="display:inline-block;padding:7px 16px;background:#27ae60;color:#fff;border-radius:7px;font-weight:bold;">onResume()</div>
    <div style="color:#c0392b;font-weight:bold;">&#8595; &nbsp;Activity Running&nbsp; &#8595;</div>
    <div style="display:inline-block;padding:7px 16px;background:#e67e22;color:#fff;border-radius:7px;font-weight:bold;">onPause()</div>
    <div style="color:#555;">&#8595;</div>
    <div style="display:inline-block;padding:7px 16px;background:#8e44ad;color:#fff;border-radius:7px;font-weight:bold;">onStop()</div>
    <div style="color:#555;">&#8595;</div>
    <div style="display:inline-block;padding:7px 16px;background:#c0392b;color:#fff;border-radius:7px;font-weight:bold;">onDestroy()</div>
    <div style="color:#555;">&#8595;</div>
    <div style="display:inline-block;padding:7px 16px;background:#7f8c8d;color:#fff;border-radius:7px;font-weight:bold;">Activity shut down</div>
  </div>
  <div style="font-size:11px;color:#555;margin-top:8px;">onRestart() is called between onStop() and onStart() when returning to a stopped activity.</div>
</div>

### Role of Each Callback

1. **`onCreate()`** — called **once** when the activity is first created. Used to initialise the activity: `setContentView()`, bind views, restore saved state, set up variables. After this the activity is "created" but not yet visible.
2. **`onStart()`** — called when the activity becomes **visible** to the user (but not interactive). Used to prepare resources.
3. **`onResume()`** — called when the activity comes to the **foreground** and starts interacting with the user. Start animations, sensors, camera, etc. The activity is now **running**.
4. **`onPause()`** — called when the system is about to start **another activity** or the user leaves; the activity is partially obscured. Save unsaved data, pause animations, release short-lived resources. Should be quick.
5. **`onStop()`** — called when the activity is **no longer visible**. Release heavy resources (DB connections, broadcast receivers, GPS). The activity may be destroyed or later restarted.
6. **`onDestroy()`** — called **once** before the activity is destroyed (user closes it or system reclaims memory). Final cleanup: unregister listeners, close resources.
7. **`onRestart()`** — called when a stopped activity is about to be restarted (before `onStart()`).

### Code Skeleton

```java
public class MainActivity extends AppCompatActivity {
    @Override protected void onCreate(Bundle b) { super.onCreate(b); setContentView(R.layout.activity_main); }
    @Override protected void onStart()   { super.onStart(); }
    @Override protected void onResume()  { super.onResume(); }
    @Override protected void onPause()   { super.onPause(); }
    @Override protected void onStop()    { super.onStop(); }
    @Override protected void onDestroy() { super.onDestroy(); }
}
```

**Conclusion:** The Activity lifecycle consists of `onCreate → onStart → onResume → onPause → onStop → onDestroy` (with `onRestart` when returning), and each callback lets the developer manage resources and state at the right moment.

---

## Q7. Write the steps to create a simple Android application and explain how it is launched and executed.

### Definition (Wikipedia reference)

> An **Android application** is built with the Android SDK, packaged as an APK, installed on a device and launched by the Android launcher through its manifest-declared launcher activity.

### Steps to Create a Simple App (Android Studio)

1. **Install Android Studio** and the required SDK.
2. **Create a new project:** File → New → New Project → *Empty Activity*.
3. **Configure:** app name, package name, language (Java/Kotlin), minimum SDK.
4. **Design the UI** in `activity_main.xml` (drag-and-drop or XML).
5. **Write logic** in `MainActivity.java` (`onCreate`, button click handlers).
6. **Register components** in `AndroidManifest.xml` (usually auto-generated).
7. **Build the project:** Gradle compiles Java/Kotlin → DEX, processes resources → APK.
8. **Run:** select an emulator or a USB-connected device and click **Run** (or `./gradlew installDebug`).
9. **Test and debug** using Logcat and the debugger.
10. **Sign and release** the APK/AAB for distribution.

### Example

**activity_main.xml**

```xml
<LinearLayout xmlns:android="http://schemas.android.com/apk/res/android"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:orientation="vertical"
    android:gravity="center"
    android:padding="20dp">

    <TextView android:id="@+id/tvMsg"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="Welcome!" />

    <Button android:id="@+id/btnClick"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="Click Me" />
</LinearLayout>
```

**MainActivity.java**

```java
public class MainActivity extends AppCompatActivity {
    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);

        Button btn = findViewById(R.id.btnClick);
        TextView tv = findViewById(R.id.tvMsg);

        btn.setOnClickListener(v -> tv.setText("Button clicked!"));
    }
}
```

### How It Is Launched and Executed

1. On install, the **Package Manager** reads the manifest.
2. The **launcher** finds the activity with `MAIN` + `LAUNCHER` intent-filter.
3. When the icon is tapped, the launcher sends an **implicit intent**.
4. The **Activity Manager** creates a process (if needed) and calls `onCreate → onStart → onResume`.
5. The activity is rendered and the user interacts with it.

<div style="font-family:Arial,sans-serif;text-align:center;margin:14px 0;font-size:12px;">
  <span style="padding:6px 9px;background:#d6eaf8;border-radius:6px;">Tap icon</span> &#8594;
  <span style="padding:6px 9px;background:#d5f5e3;border-radius:6px;">Launcher intent</span> &#8594;
  <span style="padding:6px 9px;background:#fdebd0;border-radius:6px;">Activity Manager</span> &#8594;
  <span style="padding:6px 9px;background:#fadbd8;border-radius:6px;">onCreate/onStart/onResume</span>
</div>

**Conclusion:** Creating an app involves project setup, UI design, coding, manifest registration, Gradle build and deployment; the system launches it via the manifest's launcher intent through the Activity Manager.

---

## Q8. What is a layout in Android?

> **Layout (Android)** — *"A layout defines the visual structure for a user interface, such as the UI for an activity or app widget, and is declared in XML."* (Android Developers / Wikipedia)

A **layout** is an XML file (in `res/layout/`) that describes how UI views and view groups are arranged on the screen. It defines the **hierarchy** of `View` (widgets) and `ViewGroup` (containers). Layouts are inflated into the activity with `setContentView(R.layout.xyz)` or `LayoutInflater`.

**Conclusion:** A layout is the XML blueprint that arranges UI components on the screen.

---

## Q9. What is an Intent?

> **Intent (Android)** — *"An Intent is a messaging object used to request an action from another app component, such as starting an activity, service or delivering a broadcast."* (Android Developers / Wikipedia)

An **Intent** is used for:

- starting an **Activity** (`startActivity`),
- starting/binding a **Service** (`startService`/`bindService`),
- delivering a **broadcast** (`sendBroadcast`),
- passing **data** between components (via extras).

Two types: **explicit** (target component named) and **implicit** (action + data, resolved by the system).

**Conclusion:** An Intent is the messaging object that enables communication and navigation between Android components.

---

## Q10. What is a BroadcastReceiver?

> **BroadcastReceiver** — *"A broadcast receiver is an Android component which allows you to register for and respond to system-wide broadcast messages or events, such as battery low, boot completed or network changes."* (Android Developers / Wikipedia)

A `BroadcastReceiver` listens for **broadcast intents** (system or app-sent) and runs a short `onReceive()` method. Examples: `ACTION_BOOT_COMPLETED`, `ACTION_BATTERY_LOW`, connectivity changes, custom app broadcasts. It must finish quickly (long work goes to a service/WorkManager).

**Conclusion:** A BroadcastReceiver responds to system-wide or app-wide broadcast events.

---

## Q11. Explain Android layouts and compare LinearLayout, RelativeLayout, FrameLayout, and ConstraintLayout.

### Definition (Wikipedia reference)

> **Android layouts** are `ViewGroup` subclasses that control the position and size of child views, declared in XML or created in code.

### Common Layouts

1. **LinearLayout** — arranges children in a **single row or column**, one after another, using `orientation` (`horizontal`/`vertical`), `weight` and `gravity`.
2. **RelativeLayout** — positions children **relative to each other** or to the parent (e.g., `layout_below`, `layout_alignParentRight`).
3. **FrameLayout** — a **stack**, placing children on top of each other; used for overlays, fragments and single-child containers.
4. **ConstraintLayout** — positions children using **constraints** (to parent, siblings, guidelines) forming a flexible flat hierarchy; powerful and efficient.

### Comparison Table

| Feature | LinearLayout | RelativeLayout | FrameLayout | ConstraintLayout |
|---|---|---|---|---|
| **Arrangement** | Row or column | Relative to siblings/parent | Stack (z-order) | Arbitrary constraints |
| **Nesting** | Often deep | Moderate | Minimal | Minimal (flat) |
| **Performance** | Slower with deep nesting | Moderate | Fast | Fast |
| **Flexibility** | Limited | Good | Low | Highest |
| **Complex UI** | Hard | Complex rules | Overlays only | Best choice |
| **Key attributes** | `orientation`, `weight` | `layout_below`, `layout_alignParent*` | `layout_gravity` | `app:layout_constraint*` |
| **Best for** | Simple lists/forms | Older complex screens | Overlays/fragments | Modern responsive UI |

### Diagrams

<div style="display:flex;gap:16px;justify-content:center;flex-wrap:wrap;font-family:Arial,sans-serif;font-size:12px;margin:16px 0;">
  <div style="text-align:center;">
    <div style="display:flex;gap:4px;border:2px solid #2980b9;padding:6px;border-radius:6px;background:#eaf2f8;">
      <div style="padding:7px;background:#fff;border-radius:4px;">V1</div>
      <div style="padding:7px;background:#fff;border-radius:4px;">V2</div>
      <div style="padding:7px;background:#fff;border-radius:4px;">V3</div>
    </div>
    <div style="margin-top:4px;font-weight:bold;color:#2980b9;">Linear (horizontal)</div>
  </div>
  <div style="text-align:center;">
    <div style="position:relative;width:120px;height:90px;border:2px solid #27ae60;border-radius:6px;background:#e9f7ef;">
      <div style="position:absolute;left:6px;top:6px;padding:4px 7px;background:#fff;border-radius:4px;">A</div>
      <div style="position:absolute;right:6px;top:6px;padding:4px 7px;background:#fff;border-radius:4px;">B</div>
      <div style="position:absolute;left:6px;bottom:6px;padding:4px 7px;background:#fff;border-radius:4px;">C</div>
    </div>
    <div style="margin-top:4px;font-weight:bold;color:#27ae60;">Relative</div>
  </div>
  <div style="text-align:center;">
    <div style="position:relative;width:100px;height:90px;border:2px solid #e67e22;border-radius:6px;background:#fdebd0;">
      <div style="position:absolute;left:18px;top:18px;width:50px;height:50px;background:#fff;border-radius:4px;"></div>
      <div style="position:absolute;left:34px;top:32px;width:50px;height:50px;background:#f5cba7;border-radius:4px;"></div>
    </div>
    <div style="margin-top:4px;font-weight:bold;color:#e67e22;">Frame (stack)</div>
  </div>
  <div style="text-align:center;">
    <div style="position:relative;width:120px;height:90px;border:2px solid #8e44ad;border-radius:6px;background:#f4ecf7;">
      <div style="position:absolute;left:10px;top:10px;padding:4px 7px;background:#fff;border-radius:4px;">A</div>
      <div style="position:absolute;right:10px;top:10px;padding:4px 7px;background:#fff;border-radius:4px;">B</div>
      <div style="position:absolute;left:10px;bottom:10px;padding:4px 7px;background:#fff;border-radius:4px;">C</div>
      <div style="position:absolute;right:10px;bottom:10px;padding:4px 7px;background:#fff;border-radius:4px;">D</div>
    </div>
    <div style="margin-top:4px;font-weight:bold;color:#8e44ad;">Constraint</div>
  </div>
</div>

**Conclusion:** LinearLayout is simple but nests deeply; RelativeLayout positions by relations; FrameLayout stacks views; ConstraintLayout offers the most flexible, flat and performant layout for modern UIs.

---

## Q12. Explain Android Intents and compare explicit and implicit intents with suitable examples.

### Definition (Wikipedia reference)

> **Intent (Android)** — *"An Intent is an abstract description of an operation to be performed. It can be used with startActivity to launch an Activity, broadcastIntent to send it to any interested BroadcastReceiver components, and startService or bindService to communicate with a background Service."* (Wikipedia)

### Intent Components

- **Action** — what to do (e.g., `ACTION_VIEW`, `ACTION_SEND`).
- **Data** — URI of the data.
- **Category** — additional metadata.
- **Extras** — key-value data (`putExtra`).
- **Flags** — behaviour modifiers.
- **Component** — explicit target class.

### Explicit vs Implicit Intents

| Point | Explicit Intent | Implicit Intent |
|---|---|---|
| **Target** | Names the exact component (class) | Specifies an action; system finds a matching app |
| **Usage** | Navigate within the same app | Start external apps / system actions |
| **Example** | `Intent(this, SecondActivity.class)` | `ACTION_VIEW` with a URL, `ACTION_DIAL` |
| **Resolution** | Direct | Intent filter matching |
| **Risk** | None (known component) | May find no app (`ActivityNotFoundException`) |

### Explicit Intent Example

```java
Intent intent = new Intent(MainActivity.this, SecondActivity.class);
intent.putExtra("username", "Kishan");
startActivity(intent);
```

### Implicit Intent Example

```java
// Open a web page
Intent intent = new Intent(Intent.ACTION_VIEW,
        Uri.parse("https://www.gtu.ac.in"));
startActivity(intent);

// Dial a number (no permission needed to open dialer)
Intent dial = new Intent(Intent.ACTION_DIAL,
        Uri.parse("tel:+911234567890"));
startActivity(dial);
```

### Intent Filter (in manifest)

```xml
<activity android:name=".SecondActivity">
    <intent-filter>
        <action android:name="android.intent.action.VIEW" />
        <category android:name="android.intent.category.DEFAULT" />
        <data android:scheme="https" />
    </intent-filter>
</activity>
```

**Conclusion:** Explicit intents name the target component and are used for in-app navigation; implicit intents declare an action and rely on the system to find a capable app.

---

## Q13. Write a program or outline the steps to move from one Activity to another using an explicit Intent and pass data between them.

### Definition (Wikipedia reference)

An **explicit intent** names the exact target component and is the standard way to navigate between activities within the same app, optionally carrying **extras**.

### Steps

1. Create a second activity (`SecondActivity`) and declare it in the manifest.
2. In `MainActivity`, create an `Intent` with `MainActivity.this` and `SecondActivity.class`.
3. Attach data using `putExtra(key, value)`.
4. Call `startActivity(intent)`.
5. In `SecondActivity`, retrieve the data with `getIntent().getStringExtra(key)`.

### Program

**MainActivity.java**

```java
public class MainActivity extends AppCompatActivity {

    EditText etName;
    Button btnGo;

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);

        etName = findViewById(R.id.etName);
        btnGo  = findViewById(R.id.btnGo);

        btnGo.setOnClickListener(v -> {
            String name = etName.getText().toString();

            Intent intent = new Intent(MainActivity.this, SecondActivity.class);
            intent.putExtra("USER_NAME", name);   // pass data
            intent.putExtra("AGE", 21);           // pass another type
            startActivity(intent);
        });
    }
}
```

**SecondActivity.java**

```java
public class SecondActivity extends AppCompatActivity {

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_second);

        TextView tvResult = findViewById(R.id.tvResult);

        Intent intent = getIntent();
        String name = intent.getStringExtra("USER_NAME");
        int age     = intent.getIntExtra("AGE", 0);

        tvResult.setText("Hello " + name + ", Age: " + age);
    }
}
```

**AndroidManifest.xml**

```xml
<application ...>
    <activity android:name=".MainActivity" android:exported="true">
        <intent-filter>
            <action android:name="android.intent.action.MAIN" />
            <category android:name="android.intent.category.LAUNCHER" />
        </intent-filter>
    </activity>
    <activity android:name=".SecondActivity" />
</application>
```

### Sending Data Back (optional)

```java
// In SecondActivity, to return a result:
Intent result = new Intent();
result.putExtra("REPLY", "Data from Second");
setResult(RESULT_OK, result);
finish();

// In MainActivity, use ActivityResultLauncher or startActivityForResult()
```

> In modern Android, use the **Activity Result API** (`registerForActivityResult`) instead of the deprecated `startActivityForResult()`.

**Conclusion:** An explicit intent with `putExtra()` navigates to a named activity and carries data; the target activity reads it via `getIntent()` and `getStringExtra()`/`getIntExtra()`.

---

## Q14. What are SharedPreferences?

> **SharedPreferences** — *"SharedPreferences is an Android API that lets you save and retrieve small amounts of primitive data as key-value pairs in a private file on the device."* (Android Developers / Wikipedia)

`SharedPreferences` is used to store **simple settings** — booleans, ints, floats, longs, strings — persistently across app sessions. Data is stored in an XML file under the app's private storage.

**Conclusion:** SharedPreferences is a lightweight key-value store for small, persistent app settings.

---

## Q15. What is SQLite?

> **SQLite** — *"SQLite is a relational database management system contained in a C library. It is a serverless, zero-configuration, transactional SQL database engine embedded directly into the app."* (Wikipedia)

In Android, **SQLite** is the built-in embedded relational database used to store structured data locally. Apps interact with it through `SQLiteDatabase` and `SQLiteOpenHelper`. It supports full SQL, transactions and indexes.

**Conclusion:** SQLite is Android's embedded, serverless relational database for persistent structured data.

---

## Q16. What is a Cursor?

> **Cursor (Android)** — *"A Cursor is an interface that provides random read-write access to the result set of a database query."* (Android Developers / Wikipedia)

A `Cursor` points to the **result rows** of a query and provides methods to move through them (`moveToFirst`, `moveToNext`, …) and read columns (`getString`, `getInt`, …). It must be **closed** after use to free resources.

**Conclusion:** A Cursor is a pointer over query results that lets you navigate and read rows.

---

## Q17. What is the purpose of SQLiteOpenHelper?

> **SQLiteOpenHelper** — *"SQLiteOpenHelper is a helper class that manages database creation and version management, providing onCreate() and onUpgrade() callbacks."* (Android Developers / Wikipedia)

Its purposes:

1. **Create** the database and tables on first use (`onCreate`).
2. **Upgrade** the schema when the version number increases (`onUpgrade`).
3. **Manage versions** automatically.
4. Provide `getWritableDatabase()` / `getReadableDatabase()`.

**Conclusion:** `SQLiteOpenHelper` simplifies creating and upgrading an app's SQLite database.

---

## Q18. What is a ContentProvider?

> **ContentProvider** — *"A content provider manages access to a structured set of data and is the standard interface that connects data in one process with code running in another process."* (Android Developers / Wikipedia)

A `ContentProvider` **shares data between applications** through a uniform URI-based interface (e.g., `content://contacts/people`). It implements `query`, `insert`, `update`, `delete`, `getType` and is accessed via `ContentResolver`.

**Conclusion:** A ContentProvider exposes an app's data securely to other apps using a standard URI interface.

---

## Q19. Name any two native Android content providers.

Two built-in content providers:

1. **Contacts Provider** — `content://contacts/` (contacts and phone numbers).
2. **Media Store Provider** — `content://media/` (images, audio, video).

*(Others: Calendar Provider, Call Log Provider, Settings Provider, Browser Bookmarks.)*

---

## Q20. What is a Service in Android?

> **Service (Android)** — *"A Service is an application component that can perform long-running operations in the background without providing a user interface."* (Android Developers / Wikipedia)

A `Service` runs in the background even when the user is in another app, e.g., playing music, downloading files, syncing data. It runs on the **main thread** of its process unless a worker thread is used. Types: **started**, **bound** and **foreground** services.

**Conclusion:** A Service performs long-running background work without a UI.

---

## Q21. Differentiate between a Service and an Activity.

| Point | Activity | Service |
|---|---|---|
| **UI** | Has a user interface | No UI |
| **Purpose** | User interaction / screen | Background long-running work |
| **Lifecycle** | `onCreate → onStart → onResume → onPause → onStop → onDestroy` | `onCreate → onStartCommand → onDestroy` (started) |
| **User sees it** | Yes | No |
| **Started by** | `startActivity()` / intent | `startService()` / `bindService()` |
| **Runs when app backgrounded** | Paused/stopped | Continues |
| **Example** | Login screen, list screen | Music playback, file download |

**Conclusion:** An Activity provides a UI for user interaction, while a Service performs background work without any UI.

---

## Q22. Explain SharedPreferences and demonstrate saving, retrieving, updating, and removing preference values with an example.

### Definition (Wikipedia reference)

> **SharedPreferences** — *"SharedPreferences is an Android interface for accessing and modifying preference data returned by Context.getSharedPreferences(String, int), storing key-value pairs in an XML file."* (Android Developers / Wikipedia)

### Key APIs

- `getSharedPreferences(name, MODE_PRIVATE)` — open/create a prefs file.
- `edit()` — start an editor.
- `putString/putInt/putBoolean(...)` — set values.
- `apply()` / `commit()` — save changes (`apply` async, `commit` sync).
- `getString/getInt/getBoolean(key, default)` — read values.
- `remove(key)` — delete one key.
- `clear()` — delete all keys.

### Complete Example

```java
public class PrefsActivity extends AppCompatActivity {

    private static final String PREF_NAME = "MyPrefs";
    private SharedPreferences prefs;

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_prefs);

        prefs = getSharedPreferences(PREF_NAME, MODE_PRIVATE);

        Button btnSave   = findViewById(R.id.btnSave);
        Button btnLoad   = findViewById(R.id.btnLoad);
        Button btnUpdate = findViewById(R.id.btnUpdate);
        Button btnRemove = findViewById(R.id.btnRemove);
        EditText etName  = findViewById(R.id.etName);
        TextView tvShow  = findViewById(R.id.tvShow);

        // 1. SAVE
        btnSave.setOnClickListener(v -> {
            prefs.edit()
                 .putString("username", etName.getText().toString())
                 .putBoolean("isLoggedIn", true)
                 .putInt("age", 21)
                 .apply();
        });

        // 2. RETRIEVE
        btnLoad.setOnClickListener(v -> {
            String name = prefs.getString("username", "Guest");
            boolean logged = prefs.getBoolean("isLoggedIn", false);
            int age = prefs.getInt("age", 0);
            tvShow.setText(name + " | " + logged + " | " + age);
        });

        // 3. UPDATE (overwrite one value)
        btnUpdate.setOnClickListener(v -> {
            prefs.edit().putInt("age", 22).apply();
        });

        // 4. REMOVE one key
        btnRemove.setOnClickListener(v -> {
            prefs.edit().remove("username").apply();
            // Use prefs.edit().clear().apply();  to remove ALL
        });
    }
}
```

### Explanation

- `MODE_PRIVATE` makes the file accessible only to this app.
- `apply()` writes asynchronously (preferred); `commit()` returns a boolean and blocks.
- Removing a key makes `getString` return the **default** value on next read.
- Data persists even after the app is closed.

**Conclusion:** SharedPreferences stores small key-value data; `edit()` + `put*` + `apply()` saves/updates, `get*` retrieves, and `remove()`/`clear()` deletes.

---

## Q23. Explain Cursor with the various record navigation methods.

### Definition (Wikipedia reference)

> **Cursor (Android)** — *"A Cursor is an interface providing random read-write access to the result set of a database query, used to iterate through rows returned by SQLiteDatabase.query()."* (Android Developers / Wikipedia)

A `Cursor` holds the **result of a query** and maintains a position pointer. You move through rows and read columns by index.

### Navigation Methods

| Method | Description |
|---|---|
| `moveToFirst()` | Move to the first row; returns `false` if empty |
| `moveToLast()` | Move to the last row |
| `moveToNext()` | Move to the next row (returns `false` at end) |
| `moveToPrevious()` | Move to the previous row |
| `moveToPosition(int)` | Move to a specific row index (0-based) |
| `move(int offset)` | Move relative to current position |
| `getPosition()` | Current row index |
| `getCount()` | Total number of rows |
| `isFirst()` / `isLast()` | Check boundary |
| `isAfterLast()` / `isBeforeFirst()` | Check out-of-range |
| `getColumnIndex(String)` | Column index by name |
| `getString(int)` / `getInt(int)` / `getLong(int)` / `getDouble(int)` | Read column value |
| `isNull(int)` | Check null |
| `close()` | Release resources |

### Example

```java
SQLiteDatabase db = helper.getReadableDatabase();
Cursor cursor = db.rawQuery("SELECT id, name, age FROM students", null);

if (cursor.moveToFirst()) {
    do {
        int id    = cursor.getInt(cursor.getColumnIndexOrThrow("id"));
        String nm = cursor.getString(cursor.getColumnIndexOrThrow("name"));
        int age   = cursor.getInt(cursor.getColumnIndexOrThrow("age"));
        Log.d("DB", id + " " + nm + " " + age);
    } while (cursor.moveToNext());
}

cursor.close();   // always close the cursor
```

### Diagram

<div style="font-family:Arial,sans-serif;text-align:center;margin:14px 0;font-size:12px;">
  <div style="display:inline-block;border:2px solid #2980b9;border-radius:6px;overflow:hidden;">
    <div style="background:#2980b9;color:#fff;padding:5px;">Cursor position &#8594;</div>
    <div style="display:flex;">
      <div style="padding:6px 10px;border-right:1px solid #ccc;background:#eaf2f8;">Row 0</div>
      <div style="padding:6px 10px;border-right:1px solid #ccc;">Row 1</div>
      <div style="padding:6px 10px;border-right:1px solid #ccc;">Row 2</div>
      <div style="padding:6px 10px;background:#fdebd0;">Row 3</div>
    </div>
    <div style="padding:5px;color:#555;">moveToFirst &rarr; moveToNext &rarr; ... &rarr; isAfterLast</div>
  </div>
</div>

**Conclusion:** A Cursor is a navigable result set; use `moveToFirst`/`moveToNext` to iterate, `getColumnIndex` + `get*` to read values, and always `close()` it.

---

## Q24. Write the steps or a program outline for CRUD operations (insert, query, update, and delete) using an SQLite database.

### Definition (Wikipedia reference)

> **CRUD** stands for **Create, Read, Update, Delete** — the four basic operations on persistent data. In Android they are performed through `SQLiteDatabase` using `insert()`, `query()`/`rawQuery()`, `update()` and `delete()`.

### Steps

1. Create a helper class extending `SQLiteOpenHelper` (creates the table).
2. Get a writable/readable database.
3. Use `ContentValues` for insert/update.
4. Query with `query()` or `rawQuery()` and read via `Cursor`.
5. Close the cursor/database when done.

### Helper Class

```java
public class DBHelper extends SQLiteOpenHelper {
    private static final String DB_NAME = "college.db";
    private static final int DB_VERSION = 1;
    public static final String TABLE = "students";

    public DBHelper(Context ctx) { super(ctx, DB_NAME, null, DB_VERSION); }

    @Override public void onCreate(SQLiteDatabase db) {
        db.execSQL("CREATE TABLE " + TABLE +
            "(id INTEGER PRIMARY KEY AUTOINCREMENT, name TEXT, age INTEGER)");
    }

    @Override public void onUpgrade(SQLiteDatabase db, int oldV, int newV) {
        db.execSQL("DROP TABLE IF EXISTS " + TABLE);
        onCreate(db);
    }
}
```

### CRUD Operations

```java
DBHelper helper = new DBHelper(this);
SQLiteDatabase db = helper.getWritableDatabase();

// ---------- CREATE (INSERT) ----------
ContentValues cv = new ContentValues();
cv.put("name", "Kishan");
cv.put("age", 21);
long newRowId = db.insert(TABLE, null, cv);   // returns new row id

// ---------- READ (SELECT) ----------
Cursor cursor = db.query(TABLE,
        new String[]{"id", "name", "age"},
        null, null, null, null, "name ASC");

while (cursor.moveToNext()) {
    int id    = cursor.getInt(0);
    String nm = cursor.getString(1);
    int age   = cursor.getInt(2);
    Log.d("CRUD", id + " " + nm + " " + age);
}
cursor.close();

// ---------- UPDATE ----------
ContentValues upd = new ContentValues();
upd.put("age", 22);
int rows = db.update(TABLE, upd, "name = ?", new String[]{"Kishan"});

// ---------- DELETE ----------
int deleted = db.delete(TABLE, "age < ?", new String[]{"18"});

db.close();
```

### Explanation of Methods

| Operation | Method | Returns |
|---|---|---|
| Insert | `insert(table, nullColumnHack, ContentValues)` | new row ID or -1 |
| Query | `query(...)` / `rawQuery(sql, args)` | `Cursor` |
| Update | `update(table, values, where, args)` | number of rows affected |
| Delete | `delete(table, where, args)` | number of rows deleted |

**Conclusion:** CRUD is implemented with `insert()`, `query()`, `update()` and `delete()`, using `ContentValues` for data and `Cursor` for reading results.

---

## Q25. Explain how SQLiteOpenHelper can be used to create and upgrade an Android database.

### Definition (Wikipedia reference)

> **SQLiteOpenHelper** — *"A helper class to manage database creation and version management. It provides onCreate() and onUpgrade() callbacks invoked automatically when the database is first created or when the version number increases."* (Android Developers / Wikipedia)

### Key Methods

| Method | When called | Purpose |
|---|---|---|
| `onCreate(SQLiteDatabase db)` | Database created for the first time | Create tables |
| `onUpgrade(db, oldVersion, newVersion)` | `DB_VERSION` increased | Migrate schema |
| `onDowngrade(...)` | Version decreased | Handle downgrade |
| `getWritableDatabase()` | — | Open DB for read/write |
| `getReadableDatabase()` | — | Open DB for read (falls back to writable) |

### How It Works

1. You define a **constant version** (e.g., `DB_VERSION = 1`).
2. On first `getWritableDatabase()`, Android creates the DB and calls `onCreate()`.
3. If you later change the schema, **increment** `DB_VERSION` to `2`.
4. The next `getWritableDatabase()` detects the higher version and calls `onUpgrade(old=1, new=2)`.

### Complete Example — Create and Upgrade

```java
public class DBHelper extends SQLiteOpenHelper {

    private static final String DB_NAME = "school.db";
    private static final int DB_VERSION = 2;   // bumped from 1 → 2

    public DBHelper(Context ctx) { super(ctx, DB_NAME, null, DB_VERSION); }

    // ----- CREATE -----
    @Override
    public void onCreate(SQLiteDatabase db) {
        db.execSQL("CREATE TABLE students (" +
                "id INTEGER PRIMARY KEY AUTOINCREMENT, " +
                "name TEXT NOT NULL, " +
                "age INTEGER)");
    }

    // ----- UPGRADE -----
    @Override
    public void onUpgrade(SQLiteDatabase db, int oldVersion, int newVersion) {
        if (oldVersion < 2) {
            // Add a new column without losing data
            db.execSQL("ALTER TABLE students ADD COLUMN email TEXT");
        }
        // For destructive changes (dev only):
        // db.execSQL("DROP TABLE IF EXISTS students");
        // onCreate(db);
    }
}
```

### Usage

```java
DBHelper helper = new DBHelper(this);
SQLiteDatabase db = helper.getWritableDatabase();  // triggers onCreate/onUpgrade
```

### Upgrade Strategies

- **Additive migration:** `ALTER TABLE ... ADD COLUMN` (preserves data) — preferred.
- **Destructive migration:** drop and recreate (loses data) — only for development.
- Always handle each `oldVersion` range for safe multi-step upgrades.

**Conclusion:** `SQLiteOpenHelper` manages creation via `onCreate()` and schema migration via `onUpgrade()`, automatically invoked based on the database version.

---

## Q26. Explain Android Services and describe the difference between started and bound services.

### Definition (Wikipedia reference)

> **Service (Android)** — *"A Service is an application component representing either an application's desire to perform a long-running operation while not interacting with the user, or to supply functionality for other applications to use."* (Wikipedia)

### Types of Services

1. **Started (unbound) service** — started with `startService()`; runs until `stopSelf()`/`stopService()`. It does not return results to the caller.
2. **Bound service** — created with `bindService()`; provides a **client–server interface** (`IBinder`) that lets components call methods and get results. It lives as long as clients are bound.
3. **Foreground service** — a started service that shows a **persistent notification**; has high priority and is not killed easily (e.g., music player).
4. **Background service** — runs in background; subject to restrictions in Android 8+ (use WorkManager for deferrable work).

### Lifecycle

<div style="font-family:Arial,sans-serif;text-align:center;margin:16px 0;font-size:12px;">
  <div style="display:flex;gap:24px;justify-content:center;flex-wrap:wrap;">
    <div style="border:2px solid #27ae60;border-radius:8px;padding:10px;background:#e9f7ef;">
      <div style="font-weight:bold;color:#27ae60;">Started Service</div>
      <div>startService() &#8594; onCreate()</div>
      <div>&#8594; onStartCommand()</div>
      <div>&#8594; running &#8594; onDestroy()</div>
    </div>
    <div style="border:2px solid #2980b9;border-radius:8px;padding:10px;background:#eaf2f8;">
      <div style="font-weight:bold;color:#2980b9;">Bound Service</div>
      <div>bindService() &#8594; onCreate()</div>
      <div>&#8594; onBind() &#8594; clients use IBinder</div>
      <div>&#8594; onUnbind() &#8594; onDestroy()</div>
    </div>
  </div>
</div>

### Started vs Bound Service

| Point | Started Service | Bound Service |
|---|---|---|
| **Start method** | `startService(intent)` | `bindService(intent, conn, flags)` |
| **Lifecycle control** | Runs until `stopSelf()`/`stopService()` | Lives while clients are bound |
| **Return result** | No direct result to caller | Yes, via `IBinder` interface |
| **Communication** | One-way (start) | Two-way (method calls) |
| **Multiple clients** | Not directly connected | Multiple clients can bind |
| **Typical use** | File download, music playback | Local data fetch, in-app API |
| **Callbacks** | `onStartCommand()`, `onDestroy()` | `onBind()`, `onUnbind()`, `onDestroy()` |

### Started Service Example

```java
public class MyService extends Service {
    @Override public int onStartCommand(Intent i, int flags, int startId) {
        // do background work
        return START_STICKY;
    }
    @Override public IBinder onBind(Intent i) { return null; }
}
// Start: startService(new Intent(this, MyService.class));
// Stop:  stopService(new Intent(this, MyService.class));
```

### Bound Service Example

```java
public class MyService extends Service {
    private final IBinder binder = new LocalBinder();
    public class LocalBinder extends Binder {
        MyService getService() { return MyService.this; }
    }
    @Override public IBinder onBind(Intent i) { return binder; }
    public int add(int a, int b) { return a + b; }
}
```

**Conclusion:** Started services run independently until stopped, while bound services provide a client–server interface and live only while clients are bound; foreground services add a notification for high-priority background work.

---

## Q27. Explain background threads and demonstrate a safe approach to perform time-consuming work without blocking the UI thread.

### Definition (Wikipedia reference)

> **Thread (computing)** — *"A thread is the smallest unit of processing that can be scheduled by an operating system. In Android, the main (UI) thread handles UI events, so long operations must run on background threads."* (Wikipedia)

### Problem — ANR (Application Not Responding)

Android's **main/UI thread** handles all UI drawing and input. If it is blocked for more than ~5 seconds, Android shows an **ANR** dialog and may kill the app. Therefore, network calls, database I/O and heavy computation must run **off the main thread**.

### Rule

> Only the **main thread** may update UI. Background threads cannot touch Views directly; they must post results back to the main thread.

### Safe Approaches

1. **`Thread` + `Handler`/`runOnUiThread()`** (classic).
2. **`AsyncTask`** (deprecated since API 30 — avoid).
3. **`ExecutorService` / `Executors`** (recommended for one-off work).
4. **Kotlin Coroutines** (`viewModelScope`, `Dispatchers.IO`) — modern.
5. **`WorkManager`** — for guaranteed, deferrable background work.

### Example — Thread + Handler / runOnUiThread

```java
public class MainActivity extends AppCompatActivity {

    TextView tvResult;

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);
        tvResult = findViewById(R.id.tvResult);

        Button btn = findViewById(R.id.btnStart);
        btn.setOnClickListener(v -> startBackgroundWork());
    }

    private void startBackgroundWork() {
        tvResult.setText("Loading...");

        new Thread(() -> {
            // ---- background work (does NOT block UI) ----
            String result = downloadData();     // e.g., network call

            // ---- return to UI thread to update views ----
            runOnUiThread(() -> tvResult.setText(result));
        }).start();
    }

    private String downloadData() {
        try { Thread.sleep(3000); } catch (InterruptedException e) { }
        return "Data loaded successfully!";
    }
}
```

### Example — ExecutorService (modern)

```java
ExecutorService executor = Executors.newSingleThreadExecutor();
Handler mainHandler = new Handler(Looper.getMainLooper());

executor.execute(() -> {
    String data = downloadData();               // background
    mainHandler.post(() -> tvResult.setText(data)); // UI thread
});
```

### Example — Kotlin Coroutines

```kotlin
lifecycleScope.launch {
    val data = withContext(Dispatchers.IO) { downloadData() }  // background
    tvResult.text = data                                       // main thread
}
```

### Best Practices

- Never perform network/disk access on the main thread.
- Cancel work when the activity is destroyed to avoid leaks.
- Use `WorkManager` for work that must complete even if the app exits.
- Use lifecycle-aware scopes (`lifecycleScope`, `viewModelScope`).

**Conclusion:** Background threads keep the UI responsive and prevent ANRs; the safe pattern is to do heavy work on a background thread and post the result to the main thread via `runOnUiThread`, `Handler`, or coroutines.
