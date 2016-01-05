## Implementation Notes

### Instrumentation

`Instrumentation` is managed by `ActivityThread`:

* https://github.com/android/platform_frameworks_base/blob/master/core/java/android/app/ActivityThread.java

In robolectric as of 3.0, `ActivityThread` is almost empty:

* https://github.com/robolectric/robolectric/blob/master/robolectric-shadows/shadows-core/src/main/java/org/robolectric/shadows/ShadowActivityThread.java
