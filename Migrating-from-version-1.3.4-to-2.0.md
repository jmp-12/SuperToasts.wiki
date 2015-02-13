Version 2.0 is a major update for the SuperToasts library. It is so major, only a very few scraps of version 1.3.4 code will remain in the project. Unfortunately, this means that developers currently using the library will have to adapt to some significant changes to the API.

## Major changes
The biggest, baddest, and almost certain to break your code changes are listed below.

#### Where are the SuperCardToasts?
If you happened to be using them, you will notice that SuperCardToasts have been completely removed from the library. Wait, before you send me a less-than-friendly email let me explain myself here. 

SuperCardToasts were fundamentally SuperActivityToasts that lived within a `ViewGroup` container right? That's a rhetorical question, I assure you they were. Coincidentally, one of the most frequent requests I received was to add the ability to specify a `ViewGroup` for a `SuperActivityToast`. Do you see where I'm going with this? Instead of having a separate class professing itself to be a `SuperActivityToast` in a container, I decided to "absorb" the functionality of SuperCardToasts by the `SuperActivityToast` class by allowing a `ViewGroup` parameter to be specified. 

To create a "SuperCardToast" in version 2.0, add a `LinearLayout` to your layout file and use the following code:

```java
new SuperActivityToast(YourActivity.this, Style.grey(), Style.TYPE_STANDARD, R.id.card_container)
    .setText("I look like a SuperCardToast!")
    .setDuration(Style.DURATION_LONG)
    .setFrame(Style.FRAME_STANDARD)
    .show();
```

That's it! I should note that you are not restricted to use the @+id/card_container for your layout container anymore, I used it here for simplicity. 

Please note however, the ability to stack messages with SuperCardToasts **has been removed** from the library. Not only does showing multiple messages make your UI more complex for the user, its not good practice. Don't over-toast!

