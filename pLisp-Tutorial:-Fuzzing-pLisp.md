Introduction
~~~~~~~~~~~~
This tutorial is a primer on fuzzing, a technique of testing a system by feeding random inputs to it. It focuses on core language features rather than the GUI elements and related pLisp features.

It is assumed that you have successfully installed pLisp. Please refer to the https://github.com/shikantaza/pLisp/wiki/FAQ[installation] section in the pLisp Wiki or to the https://github.com/shikantaza/pLisp/raw/master/doc/pLisp_User_Manual.pdf[pLisp user manual] (also available in the distribution set) if you have not done so.

A Quick Primer on Using pLisp
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~
pLisp can be invoked from the command line or by double clicking on the executable in the file manager of your platform after navigating to the installation directory. This will bring up the Transcript window, which is used to display the results of evaluating expressions:
image:https://github.com/shikantaza/pLisp/blob/master/tutorials/plisp_unit_testing/transcript.png[Transcript]
Expressions are evaluated by typing them in the Workspace, which can be opened either by pressing F7 or clicking on the corresponding icon in the Transcript toolbar. Pressing Control+Enter when the cursor is at the end of the expression evaluates it; you can also select the whole expression and press the lambda button in the toolbar for evaluation.
image:https://github.com/shikantaza/pLisp/blob/master/tutorials/plisp_unit_testing/workspace.png[Workspace]
Use the broom icon in either of the windows to clear their contents. You can save your work to an image and reopen the image file to continue from your last session by using the Save Image functionality in the Transcript. Note that you will have to explicitly mention the image file (`plisp -i <image file>`) if it's not named 'plisp.image'.

If you would like to access the online help for any pLisp operator, move the cursor to that symbol and press F1.
