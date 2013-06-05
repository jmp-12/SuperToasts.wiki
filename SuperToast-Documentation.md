### Introduction ###

The SuperToasts library comes with many variations, one of which is the standard SuperToast. The standard SuperToast mimics the stock Android Toast and can be used with almost any Context. You should use the standard SuperToast where you would normally use a Toast. If you need to use a SuperToast within an Activity than you should check out the SuperActivityToast as it comes with unique capabilities over the standard SuperToast. 

### Basic usage ###

You can create a SuperToast via this code:
<pre  style="font-family:arial;font-size:12px;border:1px dashed #CCCCCC;width:99%;height:auto;overflow:auto;background:#f0f0f0;;background-image:URL(http://2.bp.blogspot.com/_z5ltvMQPaa8/SjJXr_U2YBI/AAAAAAAAAAM/46OqEP32CJ8/s320/codebg.gif);padding:0px;color:#000000;text-align:left;line-height:20px;"><code style="color:#000000;word-wrap:normal;">SuperToast mSuperToast = new SuperToast(this);  
mSuperToast.setText("Hello there!");  
mSuperToast.setDuration(SuperToastConstants.DURATION_SHORT);
mSuperToast.show();  
</code></pre>
You can also create a SuperToast via static methods. 
<pre  style="font-family:arial;font-size:12px;border:1px dashed #CCCCCC;width:99%;height:auto;overflow:auto;background:#f0f0f0;;background-image:URL(http://2.bp.blogspot.com/_z5ltvMQPaa8/SjJXr_U2YBI/AAAAAAAAAAM/46OqEP32CJ8/s320/codebg.gif);padding:0px;color:#000000;text-align:left;line-height:20px;"><code style="color:#000000;word-wrap:normal;">SuperToast.createDarkSuperToast(this, "Hello there!", SuperToastConstants.DURATION_SHORT).show();  
</code></pre>