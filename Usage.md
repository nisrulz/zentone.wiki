+ To play a tone of certain frequency and duration
```java
ZenTone.getInstance().generate(freq, duration, volume, new ToneStoppedListener() {
      @Override
      public void onToneStopped() {
          // Do something when the tone has stopped playing
      }
  });
```
*where*

|argument|type|value in
|---|---|---|
|freq|`int`|Hz
|duration|`int`|seconds
|volume|`float`|ranging from `0.0f` to `1.0f`


+ To stop the tone
```java
ZenTone.getInstance().stop();
```