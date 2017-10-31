Here's a quick showcase of how you can control animation flow in a very simple manner:

```java
scale(fab, 1f)
   .andThen(together(fadeIn(tv1), fadeIn(tv2)))
   .andThen(fadeIn(progressBar))
   .subscribe();
```

![](https://github.com/PSPDFKit-labs/VanGogh/blob/master/art/wiki/img/anim1.gif)

```java
scale(fab, 1f)
    .andThen(together(rotate(fab, 360f), fadeIn(tv1), fadeIn(tv2)))
    .andThen(fadeIn(progressBar))
    .subscribe();
```

![](https://github.com/PSPDFKit-labs/VanGogh/blob/master/art/wiki/img/anim2.gif)

```java
together(
    scale(fab, 1f),
    fadeIn(tv1, 500L),
    fadeIn(tv2),
    scale(progressBar, 1f, 1f))
  .subscribe();
```

![](https://github.com/PSPDFKit-labs/VanGogh/blob/master/art/wiki/img/anim3.gif)

