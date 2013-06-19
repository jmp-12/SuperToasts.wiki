#SuperButtonToasts

### Introduction
SuperButtonToasts are made to augment the stock Android Toast class. The implememtation of a Toast with a button can be seen in Google's official Gmail application. Other libraries such as Roman Nurik's [UndoBar library](http://code.google.com/p/romannurik-code/source/browse/misc/undobar) offer similar interaction.

### Usage
SuperButtonToasts should be used wherever potentially dangerous action has been done by the user such as deleting an email. 

### Features
1. Customization options such as background color, font, text size, etc.
2. Duration can be any millisecond value.
3. Developers can choose between any animation. 
4. SuperButtonToasts can be indeterminate.
5. Optional callback can be used to receive onClick events.
6. Many button icons included in the library.
7. Preset styles to reduce boilerplate code. 

### Examples
To create a simple SuperButtonToast developers have to create a new object.

<pre  style="font-family:arial;font-size:12px;border:1px dashed #CCCCCC;width:99%;height:auto;overflow:auto;background:#f0f0f0;;background-image:URL(http://2.bp.blogspot.com/_z5ltvMQPaa8/SjJXr_U2YBI/AAAAAAAAAAM/46OqEP32CJ8/s320/codebg.gif);padding:0px;color:#000000;text-align:left;line-height:20px;"><code style="color:#000000;word-wrap:normal;"> SuperButtonToast mSuperButtonToast = new SuperButtonToast(this);  
 mSuperButtonToast.setMessageText("Hello world!");  
 mSuperButtonToast.setStyle(SuperButtonToast.STYLE_EDITDARK);  
 mSuperButtonToast.setDuration(SuperToastConstants.DURATION_XLONG);  
 mSuperButtonToast.setOnClickListener(mOnClickListener);  
 mSuperButtonToast.show();  
</code></pre>

To style a SuperButtonToast developers will have to create a new object.

<pre  style="font-family:arial;font-size:12px;border:1px dashed #CCCCCC;width:99%;height:auto;overflow:auto;background:#f0f0f0;;background-image:URL(http://2.bp.blogspot.com/_z5ltvMQPaa8/SjJXr_U2YBI/AAAAAAAAAAM/46OqEP32CJ8/s320/codebg.gif);padding:0px;color:#000000;text-align:left;line-height:20px;"><code style="color:#000000;word-wrap:normal;"> SuperButtonToast mSuperButtonToast = new SuperButtonToast(this);  
 mSuperButtonToast.setMessageText("Hello world!");  
 mSuperButtonToast.setBackgroundResource(SuperToastConstants.BACKGROUND_GREYTRANSLUCENT);  
 mSuperButtonToast.setButtonResource(SuperToastConstants.BUTTON_DARK_SAVE);  
 mSuperButtonToast.setButtonText("SAVE");  
 mSuperButtonToast.setShowAnimation(mShowAnimation);  
 mSuperButtonToast.setDismissAnimation(mDismissAnimation);  
 mSuperButtonToast.setOnClickListener(mOnClickListener);  
 mSuperButtonToast.setIndeterminate(true);  
 mSuperButtonToast.setDividerResource(R.color.white);  
 mSuperButtonToast.setMessageTextColor(Color.WHITE);  
 mSuperButtonToast.setMessageTextSize(SuperToastConstants.TEXTSIZE_MEDIUM);  
 mSuperButtonToast.show();  
</code></pre>