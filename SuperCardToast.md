# SuperCardToasts

##Introduction
SuperCardToasts are made to augment the stock Android Toast class. The idea for this SuperToast came from Benjamin Weiss's [Crouton library](https://github.com/keyboardsurfer/Crouton). 

## Usage
SuperCardToasts should be used wherever an Activity context is available. <br>
SuperCardToasts can **NOT** be used in a non-Activity context.

## Purpose
SuperCardToasts offer a new way of showing toast messages. <br>
SuperCardToasts attach themselves to the activity's content and will not linger from activity to activity. <br>
SuperCardToasts can have buttons, progressbars, and icons. 

### Features
1. Customization options such as background color, font, text size, animations etc.
2. SuperCardToasts are stackable.
3. Swipe/touch to dismiss options.
4. Does not hide any of the activity's existing content.
5. Duration can be any millisecond value.
6. Orientation change support

### Examples
You **must** place this layout in the top of your activity's layout. This is where SuperCardToasts will be shown. If you are using fragments you should put this in the top of your host activity's layout. Try setting the background color of this layout to match your actionbar.
```xml
<LinearLayout  
    android:id="@+id/card_container"  
    android:layout_width="match_parent"  
    android:layout_height="wrap_content"  
    android:background="#15000000"  
    android:orientation="vertical" />
```
<br>

##### A simple SuperCardToast displaying the text "Hello world!".
```java
SuperCardToast superCardToast = new SuperCardToast(Activity.this);
superCardToast.setText("Hello world!");
superCardToast.setDuration(SuperToast.Duration.LONG);
superCardToast.show();
```
<br>

##### A SuperCardToast displaying the text "Hello world!" with a different background, text color, and will dismiss if the user swipes it.
```java
SuperCardToast superCardToast = new SuperCardToast(Activity.this);
superCardToast.setText("Hello world!");
superCardToast.setDuration(SuperToast.Duration.LONG);
superCardToast.setBackgroundResource(SuperToast.Background.TRANSLUCENT_PURPLE);
superCardToast.setTextColor(Color.WHITE);
superCardToast.setSwipeToDismiss(true);
superCardToast.show();
```
<br>

##### A SuperCardToast displaying the text "Hello world!" with a button
```java
SuperCardToast superCardToast = new SuperCardToast(Activity.this, SuperToast.Type.BUTTON);
superCardToast.setText("Hello world!");
superCardToast.setDuration(SuperToast.Duration.LONG);
superCardToast.setOnToastButtonClickListener(onToastButtonClickListenerHolder);
superCardToast.setButtonText("CLICK");
superCardToast.setButtonResource(SuperToast.Icon.Dark.EXIT);
superCardToast.show();
```
The onToastButtonClickListenerHolder should be defined in your activity as follows. <br>
Use different tags for different listeners, the tags are used for orientation changes
```java
OnToastButtonClickListenerHolder onToastButtonClickListenerHolder =
        new OnToastButtonClickListenerHolder("supercardtoast_1", new View.OnClickListener() {
            @Override
            public void onClick(View view) {

                Log.i(TAG, "On Click!");

            }
        });
```
<br>

##### An indeterminate SuperCardToast displaying the text "Hello world!" with an indeterminate progressbar.
```java
SuperCardToast superCardToast = new SuperCardToast(Activity.this, SuperToast.Type.PROGRESS);
superCardToast.setText("Hello world!");
superCardToast.setIndeterminate(true);
superCardToast.setProgressIndeterminate(true);
superCardToast.show();
```

## Orientation change support
To have SuperCardToasts retain themselves on orientation change add this code to your Activity
```java
  @Override
  public void onSaveInstanceState(Bundle outState) {
      super.onSaveInstanceState(outState);

      SuperCardToast.onSaveState(outState);

  }
```
And add the restore method to the onCreate of your Activity. <br>
**Note**: This only has to be done like this when you are using OnClickListeners and OnToastDismissListeners. If you are **not** using any listeners than using SuperCardToast.onRestoreState(Activity.this, savedInstanceState); is fine for any android version. 
```java
@Override
protected void onCreate(Bundle savedInstanceState) {
    super.onCreate(savedInstanceState);
    setContentView(R.layout.activity);

        if(Build.VERSION.SDK_INT >= Build.VERSION_CODES.HONEYCOMB) {

            SuperCardToast.onRestoreState(Activity.this, savedInstanceState);

        } else {

            List<OnToastButtonClickListenerHolder> onToastButtonClickListenerHolders = new ArrayList<OnToastButtonClickListenerHolder>();
            onToastButtonClickListenerHolders.add(onToastButtonClickListenerHolderOne);
            onToastButtonClickListenerHolders.add(onToastButtonClickListenerHolderTwo);

            List<OnToastDismissListenerHolder> onToastDismissListenerHolders = new ArrayList<OnToastDismissListenerHolder>();
            onToastDismissListenerHolders.add(OnToastDismissListenerHolderOne);


            SuperCardToast.onRestoreState(Activity.this, savedInstanceState, onToastButtonClickListenerHolders, onToastDismissListenerHolders);   
            
        }
}
```