##Implementing raw C# source codes  by Q.H  
After having all files converted to C# at the end of Week 5 Lab, I have tried several ways to make those files working as the legacy project and I realized that those raw C# codes are not ready to be compiled and cannot be compiled at this stage because there are a bunch of syntax errors that need to be fixed. I have tried to fix the code, but there are still many things to do. These are steps that have been made:  
###Choosing C# Template 
I used SwinGame Project template for C# (Xamarian Studio) which can be found at http://www.swingame.com/index.php/downloads.html. There is the command line template, which has **build.sh** file used to compile the code and used by legacy project; however, I already tried that template and it returned same errors as Xamarian Studio template. Therefore, I chose Xamarian Studio template which actually helps a lot to highlight syntax error.  
###Adding raw files to template
Files added to the templates project includes: all raw C# codes, images, sound files and fonts (can be found in Resource folder).  C# codes can be added to the project by:  
      1.  Open the file MyGame.sln in ProjectTemplate folder  
      2.  In the Solution bar, Right click to MyGame -> add -> add files. If you cannot find the Solution bar, chose Visual Design at View-> Visual Design  
      3.  Add all the raw C# files.   
      4.  Delete GameMain.cs file. ( GameMain is a file that’s already there when we downloaded the template. It doesn’t belong to our project)  
###Fixing syntax errors
At the first time the files are opened, there are some errors highlighted like these  

[[images/syntax_errors.png]]

To fix those errors, I firstly wrap every class with “namespace  MyGame{ //Class goes here }”. It is because all the classes belong to MyGame project, so, in order to implement other classes of the project, the current class need to have “namespace MyGame{“  

[[images/namespace.png]]  

Moreover, there are methods that are highlighted with red color such as: “HumanPlayer.ReadyToDeploy“, “DrawMessage()“

[[images/methoderror.png]]  

Those methods can be fixed by adding the class which the methods belong to. For example,  HumanPlayer belongs to GameController class so I put GameController before HumanPlayer as GameController.HumanPlayer  

[[images/searching.png]]  

The fixed code will look like this  

[[images/fixed.png]]  


