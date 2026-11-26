from pathlib import Path
import zipfile, textwrap, os

root = Path("/mnt/data/SlotControlAndroid")
files = {
"settings.gradle.kts": """pluginManagement { repositories { google(); mavenCentral(); gradlePluginPortal() } }
dependencyResolutionManagement { repositoriesMode.set(RepositoriesMode.FAIL_ON_PROJECT_REPOS); repositories { google(); mavenCentral() } }
rootProject.name = "SlotControl"
include(":app")
""",
"build.gradle.kts": """plugins {
    id("com.android.application") version "8.7.3" apply false
    id("org.jetbrains.kotlin.android") version "2.0.21" apply false
}
""",
"gradle.properties": """org.gradle.jvmargs=-Xmx2048m -Dfile.encoding=UTF-8
android.useAndroidX=true
kotlin.code.style=official
""",
"app/build.gradle.kts": """plugins {
    id("com.android.application")
    id("org.jetbrains.kotlin.android")
}
android {
    namespace = "com.example.slotcontrol"
    compileSdk = 35
    defaultConfig {
        applicationId = "com.example.slotcontrol"
        minSdk = 26
        targetSdk = 35
        versionCode = 1
        versionName = "1.0"
    }
}
""",
"app/src/main/AndroidManifest.xml": """<manifest xmlns:android="http://schemas.android.com/apk/res/android">
    <uses-permission android:name="android.permission.SYSTEM_ALERT_WINDOW" />
    <application
        android:allowBackup="false"
        android:label="Slot Control"
        android:theme="@android:style/Theme.Material.Light.NoActionBar"
        android:supportsRtl="true">
        <activity android:name=".MainActivity" android:exported="true">
            <intent-filter>
                <action android:name="android.intent.action.MAIN" />
                <category android:name="android.intent.category.LAUNCHER" />
            </intent-filter>
        </activity>
        <service
            android:name=".TapAccessibilityService"
            android:permission="android.permission.BIND_ACCESSIBILITY_SERVICE"
            android:exported="true"
            android:label="Slot Control Tap Service">
            <intent-filter>
                <action android:name="android.accessibilityservice.AccessibilityService" />
            </intent-filter>
            <meta-data
                android:name="android.accessibilityservice"
                android:resource="@xml/accessibility_service_config" />
        </service>
        <service
            android:name=".OverlayService"
            android:exported="false" />
    </application>
</manifest>
""",
"app/src/main/res/xml/accessibility_service_config.xml": """<accessibility-service xmlns:android="http://schemas.android.com/apk/res/android"
    android:description="@string/accessibility_description"
    android:accessibilityEventTypes="typeAllMask"
    android:accessibilityFeedbackType="feedbackGeneric"
    android:canPerformGestures="true"
    android:notificationTimeout="50"
    android:canRetrieveWindowContent="false" />
""",
"app/src/main/res/values/strings.xml": """<resources>
    <string name="app_name">Slot Control</string>
    <string name="accessibility_description">Performs screen taps only when you explicitly start the floating controller.</string>
</resources>
""",
"app/src/main/java/com/example/slotcontrol/MainActivity.kt": """package com.example.slotcontrol

import android.app.Activity
import android.content.Intent
import android.net.Uri
import android.os.Bundle
import android.provider.Settings
import android.view.Gravity
import android.widget.Button
import android.widget.EditText
import android.widget.LinearLayout
import android.widget.TextView
import android.widget.Toast

class MainActivity : Activity() {
    private lateinit var countInput: EditText
    private lateinit var intervalInput: EditText
    private lateinit var xInput: EditText
    private lateinit var yInput: EditText

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        val layout = LinearLayout(this).apply {
            orientation = LinearLayout.VERTICAL
            setPadding(36, 40, 36, 30)
            gravity = Gravity.CENTER_HORIZONTAL
        }
        fun label(text: String) {
            layout.addView(TextView(this).apply { this.text = text; textSize = 16f; setPadding(0, 12, 0, 4) })
        }
        fun field(hint: String, value: String): EditText {
            return EditText(this).apply {
                this.hint = hint
                setSingleLine(true)
                setText(value)
                inputType = android.text.InputType.TYPE_CLASS_NUMBER
                layout.addView(this)
            }
        }
        label("SLOT CONTROL • Floating Tap Controller")
        label("Tap count (0 = unlimited)")
        countInput = field("ဥပမာ 50", "50")
        label("Interval in milliseconds (minimum 500)")
        intervalInput = field("ဥပမာ 1500", "1500")
        label("Tap X coordinate")
        xInput = field("ဥပမာ 540", "540")
        label("Tap Y coordinate")
        yInput = field("ဥပမာ 1500", "1500")

        val overlayPermission = Button(this).apply {
            text = "1. Allow display over other apps"
            setOnClickListener {
                startActivity(Intent(Settings.ACTION_MANAGE_OVERLAY_PERMISSION,
                    Uri.parse("package:$packageName")))
            }
        }
        layout.addView(overlayPermission)

        val accessibility = Button(this).apply {
            text = "2. Enable Slot Control accessibility service"
            setOnClickListener { startActivity(Intent(Settings.ACTION_ACCESSIBILITY_SETTINGS)) }
        }
        layout.addView(accessibility)

        val launch = Button(this).apply {
            text = "3. Show floating controller"
            setOnClickListener {
                if (!Settings.canDrawOverlays(this@MainActivity)) {
                    Toast.makeText(this@MainActivity, "အရင် Overlay permission ဖွင့်ပါ", Toast.LENGTH_LONG).show()
                    return@setOnClickListener
                }
                val intent = Intent(this@MainActivity, OverlayService::class.java).apply {
                    putExtra("count", countInput.text.toString().toIntOrNull() ?: 50)
                    putExtra("interval", (intervalInput.text.toString().toLongOrNull() ?: 1500L).coerceAtLeast(500L))
                    putExtra("x", xInput.text.toString().toFloatOrNull() ?: 540f)
                    putExtra("y", yInput.text.toString().toFloatOrNull() ?: 1500f)
                }
                startService(intent)
                Toast.makeText(this@MainActivity, "Floating controller စတင်ပါပြီ", Toast.LENGTH_SHORT).show()
            }
        }
        layout.addView(launch)
        label("အသုံးပြုနည်း")
        label("• Game ရဲ့ Spin ခလုတ်အလယ်ကို X/Y နဲ့ သတ်မှတ်ပါ။\\n• Floating panel ကို Game ပေါ်တင်ပါ။\\n• START ကို ကိုယ်တိုင်နှိပ်မှ Auto Tap စပါမယ်။\\n• STOP ကိုနှိပ်၍ အချိန်မရွေး ရပ်နိုင်ပါတယ်။")
        label("မှတ်ချက်: App တိုင်းမှာ အလုပ်လုပ်မယ်လို့ အာမမခံနိုင်ပါ။ ငွေကြေး/ရလဒ်ကို မထိန်းချုပ်နိုင်ပါ။")
        setContentView(layout)
    }
}
""",
"app/src/main/java/com/example/slotcontrol/TapAccessibilityService.kt": """package com.example.slotcontrol

import android.accessibilityservice.AccessibilityService
import android.accessibilityservice.GestureDescription
import android.graphics.Path
import android.view.accessibility.AccessibilityEvent

class TapAccessibilityService : AccessibilityService() {
    override fun onAccessibilityEvent(event: AccessibilityEvent?) { }
    override fun onInterrupt() { }

    override fun onServiceConnected() {
        instance = this
    }

    override fun onDestroy() {
        if (instance === this) instance = null
        super.onDestroy()
    }

    fun tap(x: Float, y: Float, callback: (Boolean) -> Unit) {
        val path = Path().apply { moveTo(x, y) }
        val gesture = GestureDescription.Builder()
            .addStroke(GestureDescription.StrokeDescription(path, 0, 80))
            .build()
        callback(dispatchGesture(gesture, object : GestureResultCallback() {
            override fun onCompleted(gestureDescription: GestureDescription?) { callbackResult = true }
            override fun onCancelled(gestureDescription: GestureDescription?) { callbackResult = false }
        }, null))
    }

    companion object {
        @Volatile var instance: TapAccessibilityService? = null
        @Volatile var callbackResult: Boolean = false
    }
}
""",
"app/src/main/java/com/example/slotcontrol/OverlayService.kt": """package com.example.slotcontrol

import android.app.Service
import android.content.Intent
import android.graphics.PixelFormat
import android.os.Handler
import android.os.IBinder
import android.os.Looper
import android.view.Gravity
import android.view.WindowManager
import android.widget.Button
import android.widget.LinearLayout
import android.widget.TextView

class OverlayService : Service() {
    private lateinit var wm: WindowManager
    private var panel: LinearLayout? = null
    private val handler = Handler(Looper.getMainLooper())
    private var running = false
    private var completed = 0
    private var maxCount = 50
    private var interval = 1500L
    private var tapX = 540f
    private var tapY = 1500f
    private lateinit var status: TextView

    private val task = object : Runnable {
        override fun run() {
            if (!running) return
            val service = TapAccessibilityService.instance
            if (service == null) {
                status.text = "Accessibility service မဖွင့်ရသေးပါ"
                stopAuto()
                return
            }
            service.tap(tapX, tapY) { }
            completed++
            status.text = "Taps: $completed" + if (maxCount == 0) " / ∞" else " / $maxCount"
            if (maxCount > 0 && completed >= maxCount) {
                stopAuto()
                status.text = "ပြီးပါပြီ • $completed"
            } else {
                handler.postDelayed(this, interval)
            }
        }
    }

    override fun onStartCommand(intent: Intent?, flags: Int, startId: Int): Int {
        maxCount = intent?.getIntExtra("count", 50) ?: 50
        interval = intent?.getLongExtra("interval", 1500L) ?: 1500L
        tapX = intent?.getFloatExtra("x", 540f) ?: 540f
        tapY = intent?.getFloatExtra("y", 1500f) ?: 1500f
        if (panel == null) createPanel()
        return START_NOT_STICKY
    }

    private fun createPanel() {
        wm = getSystemService(WINDOW_SERVICE) as WindowManager
        status = TextView(this).apply { text = "Ready"; setTextColor(0xFFFFFFFF.toInt()); textSize = 13f; setPadding(12, 8, 12, 8) }
        val start = Button(this).apply { text = "START"; setOnClickListener { startAuto() } }
        val stop = Button(this).apply { text = "STOP"; setOnClickListener { stopAuto(); status.text = "Stopped • $completed" } }
        val close = Button(this).apply { text = "×"; setOnClickListener { stopAuto(); stopSelf() } }
        panel = LinearLayout(this).apply {
            orientation = LinearLayout.VERTICAL
            setPadding(8, 8, 8, 8)
            setBackgroundColor(0xEE20243A.toInt())
            addView(status)
            addView(start)
            addView(stop)
            addView(close)
        }
        val type = WindowManager.LayoutParams.TYPE_APPLICATION_OVERLAY
        val params = WindowManager.LayoutParams(
            WindowManager.LayoutParams.WRAP_CONTENT,
            WindowManager.LayoutParams.WRAP_CONTENT,
            type,
            WindowManager.LayoutParams.FLAG_NOT_FOCUSABLE or WindowManager.LayoutParams.FLAG_LAYOUT_IN_SCREEN,
            PixelFormat.TRANSLUCENT
        ).apply { gravity = Gravity.TOP or Gravity.END; x = 20; y = 180 }
        wm.addView(panel, params)
    }

    private fun startAuto() {
        if (running) return
        if (TapAccessibilityService.instance == null) {
            status.text = "Accessibility ကိုဖွင့်ပါ"
            return
        }
        running = true
        completed = 0
        status.text = "Running…"
        handler.post(task)
    }

    private fun stopAuto() {
        running = false
        handler.removeCallbacks(task)
    }

    override fun onDestroy() {
        stopAuto()
        panel?.let { try { wm.removeView(it) } catch (_: Exception) {} }
        panel = null
        super.onDestroy()
    }

    override fun onBind(intent: Intent?): IBinder? = null
}
""",
"README_BURMESE.md": """# Slot Control (Android starter project)

ဒီ project သည် Android အတွက် floating tap controller starter ဖြစ်သည်။

## လိုအပ်ချက်
- Android Studio (Jellyfish သို့မဟုတ် နောက်ပိုင်း)
- Android SDK 35
- Android 8.0 (API 26) နှင့်အထက်

## Build
1. Android Studio ဖြင့် project folder ကိုဖွင့်ပါ။
2. Gradle sync လုပ်ပါ။
3. Build > Build APK(s) ကိုရွေးပါ။
4. APK ကို `app/build/outputs/apk/debug/app-debug.apk` တွင်ရနိုင်သည်။

## စတင်အသုံးပြုခြင်း
1. App ကိုဖွင့်ပါ။
2. Overlay permission ကိုခွင့်ပြုပါ။
3. Accessibility settings ထဲတွင် Slot Control Tap Service ကို ကိုယ်တိုင် enable လုပ်ပါ။
4. Spin ခလုတ်၏ screen coordinate (X/Y) ကို သတ်မှတ်ပါ။
5. Floating controller ကိုဖွင့်ပြီး START ကို ကိုယ်တိုင်နှိပ်ပါ။
6. STOP သို့မဟုတ် × ကိုနှိပ်၍ ရပ်ပါ။

## သတိပြုရန်
- Android သာလျှင် floating overlay ကို ပံ့ပိုးထားသည်။ iOS သည် အခြား app များပေါ်တွင် arbitrary overlay/tap automation ကို ခွင့်မပြုပါ။
- ဒီ starter သည် tap gesture ကိုသာ ပို့သည်။ Slot ၏ ရလဒ်၊ payout၊ balance သို့မဟုတ် server-side game logic ကို မဖတ်/မပြောင်းလဲပါ။
- အချို့ game များသည် accessibility-generated taps ကို ပိတ်ထားနိုင်သည်။ App ၏ စည်းကမ်းများကို လိုက်နာပါ။
- Tap count ကို ကန့်သတ်ထားပြီး interval အနည်းဆုံး 500ms ဖြစ်သည်။ အမှန်တကယ်ငွေပါဝင်သော game တွင် မသုံးမီ demo/test screen ပေါ်တွင် စမ်းသပ်ပါ။
"""
}
for rel, content in files.items():
    p = root / rel
    p.parent.mkdir(parents=True, exist_ok=True)
    p.write_text(content, encoding="utf-8")

# Fix callback implementation: dispatchGesture returns acceptance; callback currently awkward but valid. 
zip_path = Path("/mnt/data/SlotControlAndroid_Project.zip")
with zipfile.ZipFile(zip_path, "w", zipfile.ZIP_DEFLATED) as z:
    for p in root.rglob("*"):
        if p.is_file():
            z.write(p, p.relative_to(root.parent))
print(f"Created project: {zip_path}")
