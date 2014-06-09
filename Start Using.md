After your finished the configuration, you can start to using this.

####Step1

Add layout to your Layout.

```java
<com.daimajia.slider.library.SliderLayout
        android:id="@+id/slider"
        android:layout_width="match_parent"
        android:layout_height="200dp"
/>
```

####Step2

Get the SliderLayout instance by involk `findViewById`. For example:

```java
SliderLayout sliderShow = (SliderLayout)findViewById(R.id.slider);
```

####Step3

Let's make a slider, and add it into the sliderShow.

```java
TextSliderView textSliderView = new TextSliderView(this);
testSliderView
	.description("Game of Thrones")
	.image("http://images.boomsbeat.com/data/images/full/19640/game-of-thrones-season-4-jpg.jpg");
	
sliderShow.addSlider(textSliderView);
```

There are two preset slider show you can choose. 

| Show Type     		|  Descrition 		|
|----------------------	|-----------------	|
| DefaultSliderView 	| a default slider view, which only show an image. |
| TextSliderView    	| a slider view which can not only show image but also have an ability to show some description text.|


Of course, you can custom your own slider view, and welcome to contribute your amazing custom slider view.

------

There also are some functions to change the properties of the SliderLayout.

for example:

| Method				|	Description 	|
|----------------------	|------------------	|
|setPresetTransformer	|There provided 15 types of view transiaction effect you can use|
|setPresetIndicator		|There provided 6 types of indicators style|
|setIndicatorVisibility	| Set the visibility of indicators.|
|setSliderTransformDuration | Set the slider show duration|
|startAutoCycle			|Start auto cycle	|
|stopAutoCycle			|Stop auto cycle	|	

If you want to custom your own indicators. Please visit [Custom Indicator](Wiki/(I\)-Custom-Indicatos)

If you want to custom your own slider transform effect. Please visit [Custom Transform](Wiki/(II\)-Custom-Transform)


