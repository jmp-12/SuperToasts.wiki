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

### Examples
To create a simple SuperToast developers can create a new object.

```java
SuperToast superToast = new SuperToast(this);  
superToast.setDuration(SuperToast.Duration.LONG);  
superToast.setText("Hello world!");  
superToast.show();  
```
Developers can also use a static method.

```java
SuperToast.createDarkSuperToast(this, "Hello world!", SuperToast.Duration.LONG).show();  
```
To style a SuperToast developers will have to create a new object.

```java
SuperToast superToast = new SuperToast(this);  
superToast.setDuration(SuperToast.Duration.LONG);  
superToast.setAnimation(SuperToast.Animation.SCALE);   superToast.setBackgroundResource(SuperToast.Background.BLUE);  
superToast.setTextColor(Color.WHITE);  
superToast.setTextSize(SuperToast.TextSize.SMALL);  
superToast.setIconResource(SuperToast.Icon.Dark.INFO, SuperToast.IconPosition.LEFT);
superToast.setText("Hello world!");  
superToast.show();  
```