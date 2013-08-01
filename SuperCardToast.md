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

### Examples
To create a simple SuperCardToast developers have to create a new object and add a LinearLayout to the calling Activity's XML layout.


Add this to the top of your Activity's layout.

<pre  style="font-family:arial;font-size:12px;border:1px dashed #CCCCCC;width:99%;height:auto;overflow:auto;background:#f0f0f0;;background-image:URL(http://2.bp.blogspot.com/_z5ltvMQPaa8/SjJXr_U2YBI/AAAAAAAAAAM/46OqEP32CJ8/s320/codebg.gif);padding:0px;color:#000000;text-align:left;line-height:20px;"><code style="color:#000000;word-wrap:normal;"> &lt;LinearLayout  
    android:id="@+id/card_container"  
    android:layout_width="match_parent"  
    android:layout_height="wrap_content"  
    android:background="#15000000"  
    android:orientation="vertical" /&gt;  
</code></pre>

Use this code.

<pre  style="font-family:arial;font-size:12px;border:1px dashed #CCCCCC;width:99%;height:auto;overflow:auto;background:#f0f0f0;;background-image:URL(http://2.bp.blogspot.com/_z5ltvMQPaa8/SjJXr_U2YBI/AAAAAAAAAAM/46OqEP32CJ8/s320/codebg.gif);padding:0px;color:#000000;text-align:left;line-height:20px;"><code style="color:#000000;word-wrap:normal;"> SuperCardToast superCardToast = new SuperCardToast(this);    
 superCardToast.setText("Hello world!");  
 superCardToast.setDuration(SuperToast.DURATION_MEDIUM);  
 superCardToast.show();  
</code></pre>


To style a SuperCardToast developers will have to create a new object.

<pre  style="font-family:arial;font-size:12px;border:1px dashed #CCCCCC;width:99%;height:auto;overflow:auto;background:#f0f0f0;;background-image:URL(http://2.bp.blogspot.com/_z5ltvMQPaa8/SjJXr_U2YBI/AAAAAAAAAAM/46OqEP32CJ8/s320/codebg.gif);padding:0px;color:#000000;text-align:left;line-height:20px;"><code style="color:#000000;word-wrap:normal;"> SuperCardToast superCardToast = new SuperCardToast(this, Type.PROGRESS);   
 superCardToast.setProgressIndeterminate(true);  
 superCardToast.setBackgroundResource(SuperToast.BACKGROUND_GREYTRANSLUCENT);  
 superCardToast.setTextColor(Color.WHITE);  
 superCardToast.setTouchToDismiss(true);  
 superCardToast.setText("Hello world!");  
 superCardToast.show();  
</code></pre>
