Gradle configuration
--------------------

- Add these configurations.
- `minSdkVersion` must be `12` or above.

```gradle
android {
    defaultConfig {
        minSdkVersion 12
    }
}

repositories {
    maven { url 'https://github.com/kshoji/javax.sound.midi-for-Android/raw/master/javax.sound.midi/repository' }
    maven { url 'https://github.com/kshoji/USB-MIDI-Driver/raw/master/MIDIDriver/snapshots' }
}

dependencies {
    // check the latest release version with https://github.com/kshoji/javax.sound.midi-for-Android/releases/latest
    compile 'jp.kshoji:javax-sound-midi:0.0.3:@aar'
    // check the latest release version with https://github.com/kshoji/USB-MIDI-Driver/releases/latest
    compile 'jp.kshoji:midi-driver:0.1.4:@aar'
}
```

Manifest Configuration
----------------------

Add these configurations to `AndroidManifest.xml` file.

```xml
    <uses-feature android:name="android.hardware.usb.host" />
```

Initialization / Termination
----------------------------

- At the main Activity or Fragment, add a field of `UsbMidiSystem`.
- Create an instance of `UsbMidiSystem` with the `Context`.
- Call `UsbMidiSystem.initialize()` at `onCreate` method.
- Call `UsbMidiSystem.terminate()` at `onDestroy` method.

```java
    UsbMidiSystem usbMidiSystem;

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);

        usbMidiSystem = new UsbMidiSystem(this);
        usbMidiSystem.initialize();
    }

    @Override
    protected void onDestroy() {
        super.onDestroy();

        if (usbMidiSystem != null) {
            usbMidiSystem.terminate();
        }
    }
```
