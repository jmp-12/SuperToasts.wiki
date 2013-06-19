# Standard SuperToasts

### Introduction
Standard SuperToasts are made to replace stock Android Toasts. SuperToasts can be created from a non-Activity Context. 

### Usage
Standard SuperToasts should be used where an Activity Context is not available. 

### Features
1. Customization options such as background color, font, text size, etc.
2. Duration can be any millisecond value.
3. Developers can choose between four Android system Animations. 
4. An Image can be displayed along with the SuperToast.
5. SuperToasts can be reused instead of created again.

### Examples
To create a simple SuperToast developers can create a new object.

<pre  style="font-family:arial;font-size:12px;border:1px dashed #CCCCCC;width:99%;height:auto;overflow:auto;background:#f0f0f0;;background-image:URL(http://2.bp.blogspot.com/_z5ltvMQPaa8/SjJXr_U2YBI/AAAAAAAAAAM/46OqEP32CJ8/s320/codebg.gif);padding:0px;color:#000000;text-align:left;line-height:20px;"><code style="color:#000000;word-wrap:normal;"> SuperToast mSuperToast = new SuperToast(this);  
 mSuperToast.setDuration(SuperToastConstants.DURATION_LONG);  
 mSuperToast.setText("Hello world!");  
 mSuperToast.show();  
</code></pre>

Developers can also use a static method.

<pre  style="font-family:arial;font-size:12px;border:1px dashed #CCCCCC;width:99%;height:auto;overflow:auto;background:#f0f0f0;;background-image:URL(http://2.bp.blogspot.com/_z5ltvMQPaa8/SjJXr_U2YBI/AAAAAAAAAAM/46OqEP32CJ8/s320/codebg.gif);padding:0px;color:#000000;text-align:left;line-height:20px;"><code style="color:#000000;word-wrap:normal;"> SuperToast.createDarkSuperToast(this, "Hello world!", SuperToastConstants.DURATION_LONG).show();  
</code></pre>

To style a SuperToasts developers will have to create a new object.

<pre  style="font-family:arial;font-size:12px;border:1px dashed #CCCCCC;width:99%;height:auto;overflow:auto;background:#f0f0f0;;background-image:URL(http://2.bp.blogspot.com/_z5ltvMQPaa8/SjJXr_U2YBI/AAAAAAAAAAM/46OqEP32CJ8/s320/codebg.gif);padding:0px;color:#000000;text-align:left;line-height:20px;"><code style="color:#000000;word-wrap:normal;"> SuperToast mSuperToast = new SuperToast(this);  
 mSuperToast.setDuration(SuperToastConstants.DURATION_LONG);  
 mSuperToast.setAnimation(SuperToast.ANIMATION_FLYIN);  
 mSuperToast.setBackgroundResource(SuperToastConstants.BACKGROUND_BLUETRANSLUCENT);  
 mSuperToast.setTextColor(Color.WHITE);  
 mSuperToast.setTextSize(SuperToastConstants.TEXTSIZE_MEDIUM);  
 mSuperToast.setIconResource(R.drawable.icon);  
 mSuperToast.setIconPosition(IconPosition.RIGHT);  
 mSuperToast.setTypeface(mSuperToast.loadRobotoTypeface(SuperToastConstants.FONT_ROBOTO_LIGHT));  
 mSuperToast.setText("Hello world!");  
 mSuperToast.show();  
</code></pre>