Gradle configuration
--------------------

- Add these configurations.
- `minSdkVersion` must be `18` or above.

```gradle
android {
    defaultConfig {
        minSdkVersion 18
    }
}

repositories {
    maven { url 'https://github.com/kshoji/javax.sound.midi-for-Android/raw/master/javax.sound.midi/repository' }
    maven { url 'https://github.com/kshoji/BLE-MIDI-for-Android/raw/master/library/repository' }
}

dependencies {
    // check the latest release version with https://github.com/kshoji/javax.sound.midi-for-Android/releases/latest
    compile 'jp.kshoji:javax-sound-midi:0.0.3:@aar'
    // check the latest release version with https://github.com/kshoji/BLE-MIDI-for-Android/releases/latest
    compile 'jp.kshoji:ble-midi:0.0.9:@aar'
}
```

Manifest Configuration
----------------------

Add these configurations to `AndroidManifest.xml` file.

```xml
    <uses-permission android:name="android.permission.BLUETOOTH" />
    <uses-permission android:name="android.permission.BLUETOOTH_ADMIN" />

    <uses-feature android:name="android.hardware.bluetooth_le" android:required="true" />
```

Initialization / Termination
----------------------------

- At the main Activity or Fragment, add a field of `BleMidiSystem`.
- Create an instance of `BleMidiSystem` with the `Context`.
- Call `BleMidiSystem.initialize()` at `onCreate` method.
    - To find the BLE MIDI devices, call `BleMidiSystem.startScanDevices()`.
    - To act the app as the BLE MIDI devices, call `BleMidiSystem.startAdvertising()`.
        - The `startAdvertising()` method needs Android Lollipop(API Level 21).
- Call `BleMidiSystem.terminate()` at `onDestroy` method.

```java
    BleMidiSystem bleMidiSystem;

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.activity_main);

        bleMidiSystem = new BleMidiSystem(this);
        bleMidiSystem.initialize();
        bleMidiSystem.startScanDevices(); // Act as BLE MIDI Central(Server)
        bleMidiSystem.startAdvertising(); // Act as BLE MIDI Peripheral(Client)
    }

    @Override
    protected void onDestroy() {
        super.onDestroy();

        if (bleMidiSystem != null) {
            bleMidiSystem.terminate();
        }
    }
```
