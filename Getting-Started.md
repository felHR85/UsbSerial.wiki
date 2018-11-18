Installation
--------------------------------------
Add the jitpack repo to your your project's build.gradle at the end of repositories

```groovy
allprojects {
	repositories {
		jcenter()
		maven { url "https://jitpack.io" }
	}
}
```
Then add the dependency to your module's build.gradle:

```groovy
implementation 'com.github.felHR85:UsbSerial:5.0.0'
```