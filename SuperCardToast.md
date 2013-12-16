# SuperCardToast

### Introduction
SuperCardToasts are made to augment the stock Android Toast class. The idea for this SuperToast came from Benjamin Weiss's [Crouton library](https://github.com/keyboardsurfer/Crouton). 

### Usage
SuperCardToasts can be used virtually anywhere for any reason. There are four types of SuperCardToasts: STANDARD, BUTTON, PROGRESS, and PROGRESS_HORIZONTAL. 

### Features
1. Customization options such as background color, font, text size, etc.
2. Four variations.
3. SuperCardToasts are stackable.
4. Swipe to dismiss option.
5. Touch to dismiss option.
6. OnClickListener can be attached.
7. Is not attached on top of Activity's existing content.
8. Is attached above the Activity's content. 
9. Duration can be any millisecond value.
10. Orientation change support

### Examples
To create a simple SuperCardToast developers have to create a new object and add a LinearLayout to the calling Activity's XML layout.

Add this to the top of your Activity's layout.

```xml
<LinearLayout  
    android:id="@+id/card_container"  
    android:layout_width="match_parent"  
    android:layout_height="wrap_content"  
    android:background="#15000000"  
    android:orientation="vertical" />
```

Use this code.

```java
 SuperCardToast superCardToast = new SuperCardToast(Activity.this);    
 superCardToast.setText("Hello world!");  
 superCardToast.setDuration(SuperToast.Duration.LONG);  
 superCardToast.show();  
```

To style a SuperCardToast check out the following code.

```java
 SuperCardToast superCardToast = new SuperCardToast(Activity.this, Type.PROGRESS);   
 superCardToast.setProgressIndeterminate(true);  
 superCardToast.setBackgroundResource(SuperToast.Background.BLACK);  
 superCardToast.setTextColor(Color.WHITE);  
 superCardToast.setTouchToDismiss(true);  
 superCardToast.setText("Hello world!");  
 superCardToast.show();  
```

### Orientation change support
To have SuperCardToasts retain themselves on orientation change add this code to your Activity
```java
  @Override
  public void onSaveInstanceState(Bundle outState) {
      super.onSaveInstanceState(outState);

      SuperCardToast.onSaveState(outState);

  }
```
And add the restore method to the onCreate of your Activity.
```java
@Override
protected void onCreate(Bundle savedInstanceState) {
    super.onCreate(savedInstanceState);
    setContentView(R.layout.activity);

    SuperCardToast.onRestoreState(savedInstanceState, Activity.this);

}
```
