#SuperProgressToasts

### Introduction
SuperProgressToasts are meant to replace ProgressDialogs that are used to display the progress of some background service.

### Usage
SuperProgressToasts can be used anywhere a ProgressDIalog would be used. You should attempt to use a ProgressBar in the ActionBar of your application before considering using a SuperProgressToast. Sometimes it may be necessary to display a message along with a ProgressBar to let the user know which operation is doing work in the background, this is where SuperProgressToasts may be used.

### Features
1. Customization options such as background color, font, text size, etc.
2. Choice of horizontal or circle ProgressBar.
3. Does not block UI.
4. Touch to dismiss option.
5. OnClickListener may be attached.
6. Gets attached to Activity's Content.

### Examples
To create a simple SuperProgressToast developers have to create a new object.

<pre  style="font-family:arial;font-size:12px;border:1px dashed #CCCCCC;width:99%;height:auto;overflow:auto;background:#f0f0f0;;background-image:URL(http://2.bp.blogspot.com/_z5ltvMQPaa8/SjJXr_U2YBI/AAAAAAAAAAM/46OqEP32CJ8/s320/codebg.gif);padding:0px;color:#000000;text-align:left;line-height:20px;"><code style="color:#000000;word-wrap:normal;"> SuperProgressToast mSuperProgressToast = new SuperProgressToast(this);  
 mSuperProgressToast.setText("Hello world!");  
 mSuperProgressToast.show();      
</code></pre>

To style a SuperProgressToast developers will have to create a new object.

<pre  style="font-family:arial;font-size:12px;border:1px dashed #CCCCCC;width:99%;height:auto;overflow:auto;background:#f0f0f0;;background-image:URL(http://2.bp.blogspot.com/_z5ltvMQPaa8/SjJXr_U2YBI/AAAAAAAAAAM/46OqEP32CJ8/s320/codebg.gif);padding:0px;color:#000000;text-align:left;line-height:20px;"><code style="color:#000000;word-wrap:normal;"> SuperProgressToast mSuperProgressToast = new SuperProgressToast(this, SuperProgressToast.ProgressStyle.HORIZONTAL);  
 mSuperProgressToast.setText("Hello world!");  
 mSuperProgressToast.setBackgroundResource(SuperToastConstants.BACKGROUND_GREENTRANSLUCENT);  
 mSuperProgressToast.setTextColor(Color.WHITE);  
 mSuperProgressToast.setTextSize(SuperToastConstants.TEXTSIZE_MEDIUM);  
 mSuperProgressToast.setIndeterminate(true);  
 mSuperProgressToast.setOnClickListener(mOnClickListener);  
 mSuperProgressToast.show();     
</code></pre>

