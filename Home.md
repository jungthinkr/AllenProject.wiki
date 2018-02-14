Welcome to the AllenProject wiki!

Let's try to build something!
For this assignment, we are going to make a BMI indicator.
According to this BMI calculator: http://www.calculator.net/bmi-calculator.html
we will implement a calculation and display the BMI to the user based on two inputs: Height and Weight.

Instructions:

1. Install Android Studio: https://developer.android.com/studio/index.html
2. Install this repository: https://github.com/jungthinkr/AllenProject. The download button is the on the right in green. Unzip the zip file and use android studio to open the directory. You want to open android studio first and open the containing directory.
3. There maybe some prompts to download api levels or sync gradle. These are local configurations to sync with the project. Api levels correspond with the android version on the phone and gradle is a wrapper for dependencies. Gradle can be used to bring in third party frameworks like networking libraries or animation libraries.
4. when everything is set try to run the build!
5. Hit the play button on the top to see what happens
6. You will have to create your own emulator. Hopefully you will not have trouble downloading the Haxm drivers for your emulator. You will open a window callled the AVD manager. You will need to create your own device. Click on create virtual device. You can use an API level for your device and just use default congiruations. If you are having trouble setting up your emulator feel free to message me. 
7. When you run the emulator you should see the contents of /app/src/main/res/layout/activity_main.xml
XML is the main markup language for android. Fortunately, android studio has a pretty good GUI to build your components. You should see a "Hello world" this XML is inflated into the MainActivity.
8. We will need to create some of our own UI components. We will need two EditTexts and one TextView. Find those components and use the interface build to drag those components onto the screen. You will need to add ids to these components. You can do it in the interface builder in the right window.
9. In the activity in the onCreate method we want to get a hold of these components. We will use the findViewById method. I.E. EditText editText = (EditText) findViewById(R.id.myEditText);
10. In the XML file you can switch between design and text. One rule is that the UI component always needs a layoutwidth and layoutheight. Here you can just use match parent. Look for the inputtype property in either text or design and select "numberDecimal" for the edittexts and textview.
11. Oops forgot that we need to add a button to calculate go ahead and add that.
12. See if you can figure out the rest and let me know!