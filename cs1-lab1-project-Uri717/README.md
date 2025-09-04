# CS1 Lab 1 Project

**Important:** Make sure you've followed all the steps to configure your workspace before starting this lab; there is a link to the workspace setup repository on Brightspace that you should follow before starting this lab.

For this lab, we'll be getting to know Eclipse. You'll repeat the initial setup every week for **each assignment**.

## Import the Starter Code

1. Clone this repository using Github Desktop

1. In Eclipse, go to File \> Import \> General \> Existing Projects Into Workspace. Navigate to the folder you used in step 1, and select the folder called 'LabProject' to import. For weekly assignments, the folder will typically be called 'AssignmentProject'. 

    **Caution:** If you accidentally import the outer folder (the one containing a bunch of files labeled 'gradle'), Eclipse will do its best and you'll end up with a project, but it won't be configured correctly. If that happens, delete the imported project (don't worry, by default that doesn't delete any of your files), and try again, making sure to select LabProject/AssignmentProject as the existing project.

2. Now you'll be in the 'Workbench' view, with a newly created project containing a 'src' folder, a starter 'package' for the code, and some starter code (.java files) - these are the files you'll use for each lab/assignment. Feel free to customize this view \- all the windows are resizable, draggable, and there are more options under Window \> Show View. It's a good idea to get familiar with the default setup before changing things too much, though.

    **Ultimate Undo Option:** If you accidentally change something in a way that you can't figure out how to undo, you can use Github Desktop to restore the workspace back to its original configuration - select the 'workspace' repository, highlight all the files, right-click, and select 'Discard Changes'. You'll have to re-import your projects, but you won't lost any code changes by doing this. Don't do this lightly, but there's also no need to struggle through a broken configuration if it's making your life difficult.

## Lab 1 Pre-flight Checklist

1. First, we'll double-check that the **AssignmentChecklist** is properly configured- this will help you track your progress through each assignment, as well as give you an overall grade. We'll talk more about the phases of programming in class (problem solving, syntax, and debugging) \- the Checklist mainly comes into play for the last step, but can also be helpful if you get stuck partway through an assignment to help pick what to work on next.

    a) As part of working through the assignment, you may want to run a specific checklist item (often with breakpoints). To run the checks directly, expand out the jar file under 'Referenced Libraries', right-click on AssignmentChecklist.class, and select 'Run As' \> 'JUnit Test'
	
	  <img src="images/runAs.png" alt="Run As Dialog" width="50%"/>

    Note: you can run the other individual class files as well if you'd like, but the checklist will run all the items at once.

    b) You'll get a JUnit run report from the tests (checklist items). It should look something like this, with some tests passing with a green checkmark, and some failing (at the top, you'll get a summary of how many tests failed). For this lab, all the tests should be passing.
	
    <img src="images/checklistResults.png" alt="Example JUnit Results" width="30%"/>

    c) If you click on a failure, you'll get a detailed error message; for the screenshot above, you can see that the test failed because 'No class named HelloWorld found'. Once you've completed an assignment, all the checks should have green checkmarks next to them (or put another way \- if all the checklist items aren't checked off, you haven't completed the assignment yet).  
**If any of the checklist items for this lab aren't checked off**, your initial setup didn't quite work. Ask the TA for help (that's why we're setting this up in lab).

## Lab 1 Tasks

*Topics Covered In This Lab*: Setting up an IDE, Using Github Classroom, Running a Java program

**Reference the lab handouts for help with this lab.**

### Hello World\!

Now that you have Eclipse open with some starter code, you can start playing around\!

1. Run the HelloWorld.java program: Right-click somewhere in the .java file, and select **'Run As \> Java Application'**. The program should print `Hello World!` to the console \- make sure you can find that output\!  

### Get to know your tools

Read through the '**Get to Know Eclipse**' handout on Brightspace, and then use that information to work through the following questions. Create a text document on your computer, and **fill in answers** to these questions by experimenting in Eclipse. It's very, very hard to break Eclipse in a way that your TA or Professor can't fix \- please don't take that as a challenge, but feel free to play around\!

1. Finding Closed Windows: close HelloWorld.java and the Package Explorer window. Next, investigate how to get them back. **Hint:** you're looking for a sub-menu of the 'Window' menu

    *How did you get the Package Explorer window back?*

2. Compile Errors: Now that you've got HelloWorld.java back, delete the semi-colon (;) from the end of the line that starts 'System.out.println', and save the file. You'll notice there's a red squiggle in the file now, indicating that the code doesn't **compile**.

   a. *Where can you get information about what the specific compile error is?* **Hint:** You can refer back to the 'Getting to Know Eclipse' handout for help.

   b. Now add the following line to HelloWorld.java on line 7 (just below the System.out line, but before the } ): 

   ```int x = 4;```

    You'll notice you get a yellow squiggle this time.

    *What is the detailed message about why this is a problem?*

    c. *How is the problem type in b labeled differently in the Problems view from the red squiggle compile errors from a?*

You'll notice that you can still **successfully run** the program with the yellow squiggle; if you try to run the program with a compile error, it will crash.

3. Debugging: Let's put the ; back so that HelloWorld compiles again. Practice putting a **breakpoint** on line 6 by double-clicking to the left of the line number. Now, run the program in 'debug mode' by selecting 'Debug As \> Java Application' instead of 'Run As \> Java Application'. This will automatically switch to the **Debug Perspective** \- you can switch perspectives by clicking the small icons in the upper right.

   *What shows up in the **Variables** view when Eclipse stops at your breakpoint?* Note: we'll cover what all of that means in lecture, for now just copy down what it says.

### Submitting your work

To submit an assignment or lab, you'll **commit** your work to the Github Classroom assignment repository that you created when you started the assignment. Labs and assignments are graded on *successful completion*, which is tracked with a set of tests that run on your submissions. For most assignments, those will just be the checklist items, so you can run them yourself in Eclipse before submitting. If any items are not checked off, you'll need to go back and fix whatever the problem is, then resubmit. You can submit an assignment as many times as you like before the deadline, and it's expected that you'll need to go through this revise-and-resubmit process several times for each assignment.

1. For this lab, since there isn't any code to write, you'll be submitting your answers to the previous questions. The first step here is to find the **folder** on your computer where the clone of your repository (also called a 'checkout' or 'local copy') is located.  
     
2. Save your text document with the answers to previous questions to this folder.  
     
3. In Github Desktop, you'll now see a bunch of changes showing up (possibly just the text document, but small whitespace changes to other .java files may also show up). At the bottom left, there will be a text box labeled 'Summary (Required)' \- fill that in with a short description of the changes (Ex: `First lab completed`). If you want to add more details in the 'Description' box, you can, but you don't need to (this is just for your reference \- you'll be able to see all the text you entered on github.com).  
     
4. Now click the 'Commit to main' button just below the text boxes, and then in the upper right corner, click a new button that says 'Push origin'  
     
5. Go to your assignment on github.com, and verify that all your files are there and all the tests are passing. Now you're done\!



