# SuperActivityToasts

## Introduction
SuperActivityToasts are made to replace stock Android Toasts that are used in an Activity Context. 

## Usage
SuperActivityToasts should be used wherever an Activity context is available. <br>
SuperActivityToasts can **NOT** be used in a non-Activity context.

## Purpose
SuperActivityToasts attach themselves to the activity's content and will not linger from activity to activity. <br>
SuperActivityToasts can have buttons, progressbars, and icons. 

## Features
1. Customization options such as background color, font, text size, animation etc.
2. Duration can be any millisecond value.
3. An icon can be displayed along with the SuperActivityToast.
4. SuperActivityToasts can recieve onClick() events.
5. Touch to dismiss function.
6. Four variations.
7. Orientation change support

### Examples
##### A simple SuperActivityToast displaying the text "Hello world!"
```java
SuperActivityToast.createSuperActivityToast(Activity.this, "Hello world!", SuperToast.Duration.LONG).show();
```
<br>

##### A **light** theme SuperActivityToast displaying the text "Hello world!" with a different animation
```java
SuperActivityToast.createLightSuperActivityToast(Activity.this, "Hello world!", SuperToast.Duration.LONG, SuperToast.Animations.FLYIN).show();
```
<br>

##### A SuperActivityToast displaying the text "Hello world!" with a different background, text color, and will dismiss if the user touches it.
```java
SuperActivityToast superActivityToast = new SuperActivityToast(Activity.this);
superActivityToast.setText("Hello world!");
superActivityToast.setDuration(SuperToast.Duration.LONG);
superActivityToast.setBackgroundResource(SuperToast.Background.TRANSLUCENT_PURPLE);
superActivityToast.setTextColor(Color.WHITE);
superActivityToast.setTouchToDismiss(true);
superActivityToast.show();
```
<br>

##### A SuperActivityToast displaying the text "Hello world!" with a button (resembles undobar in Gmail app)
```java
SuperActivityToast superActivityToast = new SuperActivityToast(Activity.this, SuperToast.Type.BUTTON);
superActivityToast.setText("Hello world!");
superActivityToast.setDuration(SuperToast.Duration.LONG);
superActivityToast.setOnToastButtonClickListener(onToastButtonClickListenerHolder);
superActivityToast.setButtonText("CLICK");
superActivityToast.setButtonResource(SuperToast.Icon.Dark.EXIT);
superActivityToast.show();
```
The onToastButtonClickListenerHolder should be defined in your activity as follows. <br>
Use different tags for different listeners, the tags are used for orientation changes
```java
OnToastButtonClickListenerHolder onToastButtonClickListenerHolder =
        new OnToastButtonClickListenerHolder("superactivitytoast_1", new View.OnClickListener() {
            @Override
            public void onClick(View view) {

                Log.i(TAG, "On Click!");

            }
        });
```
<br>

##### An indeterminate SuperActivityToast displaying the text "Hello world!" with an indeterminate progressbar.
```java
SuperActivityToast superActivityToast = new SuperActivityToast(Activity.this, SuperToast.Type.PROGRESS);
superActivityToast.setText("Hello world!");
superActivityToast.setIndeterminate(true);
superActivityToast.setProgressIndeterminate(true);
superActivityToast.show();
```

## Orientation change support
To have SuperActivityToasts retain themselves on orientation change add this code to your Activity
```java
  @Override
  public void onSaveInstanceState(Bundle outState) {
      super.onSaveInstanceState(outState);

      SuperActivityToast.onSaveState(outState);

  }
```
And add the restore method to the onCreate of your Activity. <br>
**Note**: This only has to be done like this when you are using OnClickListeners and OnToastDismissListeners. If you are **not** using any listeners than using SuperActivityToast.onRestoreState(Activity.this, savedInstanceState); is fine for any android version. 
```java
@Override
protected void onCreate(Bundle savedInstanceState) {
    super.onCreate(savedInstanceState);
    setContentView(R.layout.activity);

        if(Build.VERSION.SDK_INT >= Build.VERSION_CODES.HONEYCOMB) {

            SuperActivityToast.onRestoreState(Activity.this, savedInstanceState);

        } else {

            List<OnToastButtonClickListenerHolder> onToastButtonClickListenerHolders = new ArrayList<OnToastButtonClickListenerHolder>();
            onToastButtonClickListenerHolders.add(onToastButtonClickListenerHolderOne);
            onToastButtonClickListenerHolders.add(onToastButtonClickListenerHolderTwo);

            List<OnToastDismissListenerHolder> onToastDismissListenerHolders = new ArrayList<OnToastDismissListenerHolder>();
            onToastDismissListenerHolders.add(OnToastDismissListenerHolderOne);


            SuperActivityToast.onRestoreState(Activity.this, savedInstanceState, onToastButtonClickListenerHolders, onToastDismissListenerHolders);   
            
        }
}
```