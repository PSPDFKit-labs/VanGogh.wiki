One of the main powers of VanGogh library is that it provides pre-defined animations that are commonly used so you can just grab them instead of defining you own. Keep in mind that new ones are constantly being added.

Pre-defined animations can be found in various classes inside the `com.pspdfkit.vangogh.api` package. For example: `FadeAnimations`, `ScaleAnimations`, `RotateAnimations`, etc. Each of these classes contains static methods for animating views.

For example, if you use `FadeAnimations` class you can control fade animations on your views straight away:

```java
import static com.pspdfkit.vangogh.FadeAnimations.*;

// Fades in view1.
fadeIn(view1).subscribe();

// Fades out view2 in 300ms with LinearInterpolator.
fadeOut(view2, 300L, new LinearInterpolator()).subscribe();
```

### Default values

By default (if not defined otherwise) pre-defined animations will be executed with duration of 1 second and by using the `AccelerateDecelerate` interpolator. All of the methods also allow you to specify those two values by yourself as well.

### Quickly and slowly

If you look into the classes with pre-defined methods, you'll notice there are variations of methods having `Quickly` or `Slowly` in their names, such as `fadeInQuickly()`, `fadeOutSlowly()`, etc.

* Default duration for methods with `Slowly` in the name is 1500ms (1.5 seconds).

* Default duration for methods with `Quickly` in the name is 300ms (0.3 seconds).
