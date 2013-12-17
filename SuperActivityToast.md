# SuperActivityToasts

### Introduction
SuperActivityToasts are made to replace stock Android Toasts that are used in an Activity Context. SuperActivityToasts can NOT be used in a non-Activity Context.

### Usage
SuperActivityToasts should be used wherever an Activity Context is available. SuperActivityToasts attach themselves to the Activity's content meaning that the SuperActivityToast will not linger from screen to screen. When the Activity's content gets destroyed the SuperActivityToast gets destroyed along with it, eliminating out of context messages. There are four types of SuperActivityToasts: STANDARD, BUTTON, PROGRESS, and PROGRESS_HORIZONTAL. 

### Features
1. Customization options such as background color, font, text size, etc.
2. Duration can be any millisecond value.
3. Developers can choose between any animation. 
4. An Image can be displayed along with the SuperActivityToast.
5. SuperActivityToasts can have an OnClickListener attached to them.
6. Touch to dismiss function.
7. SuperActivityToasts are attached to the Activity's content, not the WindowManager.
8. Four variations.
9. Orientation change support

### Examples
To create a new SuperActivityToast use the code posted below.

```java
SuperActivityToast superActivityToast = new SuperActivityToast(Activity.this);  
superActivityToast.setDuration(SuperToast.Duration.LONG);  
superActivityToast.setText("Hello world!");  
superActivityToast.show();  
```
You can also use a static method to create and show a SuperActivityToast.

```java
SuperActivityToast.createDarkSuperActivityToast(Activity.this, "Hello world!", SuperToast.Duration.LONG).show();  
```
If you want to style a SuperActivityToast you will have to create a new SuperActivityToast and modify it through the various methods provided.

```java
SuperActivityToast superActivityToast = new SuperActivityToast(Activity.this, SuperToast.Type.STANDARD);  
superActivityToast.setDuration(SuperToast.Duration.LONG);  
superActivityToast.setShowAnimation(mShowAnimation);  
superActivityToast.setDismissAnimation(mDismissAnimation);  
superActivityToast.setBackgroundResource(SuperToast.Background.BLUE);  
superActivityToast.setTextColor(Color.WHITE);  
superActivityToast.setTextSize(SuperToast.TextSize.Medium);  
superActivityToast.setText("Hello world!");  
superActivityToast.setIconResource(SuperToast.Icon.Dark.INFO, SuperToast.IconPosition.LEFT);
superActivityToast.setTouchToDismiss(true);  
superActivityToast.show();  
```
### Orientation change support
To have SuperActivityToasts retain themselves on orientation change add this code to your Activity
```java
  @Override
  public void onSaveInstanceState(Bundle outState) {
      super.onSaveInstanceState(outState);

      SuperActivityToast.onSaveState(outState);

  }
```
And add the restore method to the onCreate of your Activity.
```java
@Override
protected void onCreate(Bundle savedInstanceState) {
    super.onCreate(savedInstanceState);
    setContentView(R.layout.activity);

    SuperActivityToast.onRestoreState(savedInstanceState, Activity.this);

}
```
