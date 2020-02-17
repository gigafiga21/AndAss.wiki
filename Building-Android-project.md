# Building Android project
This file describes Android project building process from terminal without Gradle and Android Studio.


### Resources
Firstly compile resources with `aapt2` tool from `build-tools` sdkmanager package:
```sh
aapt2 compile --dir ./res -o build/resources.zip
```
Secondly link them and generate R class with `aapt2` again:
```sh
aapt2 link --proto-format -o ./build/output.apk -I C:/Android/platforms/android-23/android.jar --manifest ./AndroidManifest.xml -R ./build/resources.zip --auto-add-overlay --java ./build
```
Where `-java` option specifies output path to compiled R class.


### Get java bytecode
With `javac` console utility compile all `*.java` files with inking to `R.java` and `/*/android.jar`:
```sh
javac ./java/ru/gigafiga21/aapt2/MainActivity.java -bootclasspath C:/Android/platforms/android-23/android.jar ./build/R.java -o ./build
```


### Dex java bytecode
With utility `d8` or `d8.bat` compile `*.class` java bytecode into one `classes.dex` dex bytecode:
```sh
d8.bat ./java/ru/gigafiga21/aapt2/MainActivity.class ./build/R.class --classpath C:/Android/platforms/android-23/android.jar
```

### Creating bundle
With `bundletool` build android `*.aab` bundle file:
```sh
java -jar C:/Android/build-tools/29.0.3/bundletool.jar build-bundle --modules=./build/base.zip --output=./build/app.aab
```

To create apk from `*.aab` bundle run following command:
```sh
java -jar C:/Android/build-tools/29.0.3/bundletool.jar build-apks --bundle=./build/app.aab --output=./build/app.apks
```
This will generate `*.apks` archieve containing `*.apk` files for different screens.
