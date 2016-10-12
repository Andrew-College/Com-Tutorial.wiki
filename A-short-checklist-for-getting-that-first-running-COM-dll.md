Writing a from scratch COM dll is as easy as one-two-#!¬*...

Here are a few things to check off to get your first iteration of your COM project off the ground.

- [ ] **What edition of Excel are you targeting?**
This is the most important thing to note. Different versions of Excel will have different quirks and quibbles. If you know/ can enforce a specific edition of Excel, then your day will be that much easier.
If you need to handle multiple/ all versions of Excel, then I would suggest looking into a project that abstracts the Excel silliness (for my companies projects, we use the third-party solution Addin-Express).

- [ ] **What version of Excel are you targeting**
For the purposes of this tutorial, the CPU architecture that Excel targets is important as it defines what version of regasm we use to add our dll to the Registry.
You can find the version of Excel by going to **File => Account => About (Excel)** at the top of the about window there should either be '32-bit' or '64-bit' on the top right-hand side of the title.

- [ ] **What functionality do you intend to exploit in Excel?**
This is more of a 'Project fit' decision, or what bit of the project should be doing what.
In my initial spec, I had in mind a VB => C# function that took in three cells; two input cells and one output cells.

The input cells would populate a list that would bet sent to the output cell.
This was not a good Excel project as Excel functions should never modify state outside of the cell they are defined in. I'll admit this is more of a 'common sense' problem, but then, I'm not a smart man :}