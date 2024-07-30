This page continues a tutorial for building a very simple math tutor. 

Table of Contents
-----------------

1. [Hints](#hints)
2. [Skills](#skills)

# Hints

You can take a look at how to add hints here: [How to add hints.mp4](https://drive.google.com/file/d/1kyP42UxS2sv8RrrQvWxXDwuOVMlt-7uY/view?usp=sharing)

When a student requests a hint, the first (top-level) hint from the relevant link is displayed. A link can have multiple levels of hints, where each successive hint request by the student displays the next level of hint.

The hints in the first level are general and as you move down each successive hint becomes more specific. The last hint is commonly a bottom-out hint, a hint that informs the student of the correct answer so that they can continue. This approach, however, can facilitate students’ "gaming" of the tutoring system by clicking through to the final hint for each step of the problem.

Only correct action links can have hints associated with them. If you switch the action type of a correct action link to one of the other types, you will be prompted to choose what to do with the existing hints; you can convert them to buggy (error) messages or remove them from the link.

For example, if you want to add hints after a student selects the + operator. Click "Hints/Skills" in the Link Editor and select Add Hint Level to write 3 hints:

- Hint Level 1: How much is 7 + 2?
- Hint Level 2: Start at 7 and then count up 2.
- Hint Level 3: Please enter ‘9’ in the highlighted field.

Notice how each successive hint is more direct than the previous on what the student needs to do. Defining 3 levels of hints is only a guideline. It does not have to be 3 depending on the context, but that is generally practical.

You can also highlight the next step so that clicking on the hint button also tells you which input to work on next, to learn more about it watch the video here: [How to highlight next step.mp4](https://drive.google.com/file/d/1NFyEexYaacX6BcNjrdf9ar4ckyD_mnEW/view?usp=sharing)

You can also change the preferred step that you want next-step hints to focus on if there are multiple paths: [How to set up a preferred step.mp4](https://drive.google.com/file/d/165juq_toxIb5G4IAaxofUAVhO4WaM2TF/view?usp=sharing)

![ 
](https://d2xvti2irp4c7t.cloudfront.net/media/a9/a936898db5dac28eb4d060fdf4d5f69f/C%3A%5CUsers%5Cgregb%5CDocuments%5COLI%5Cdev%5Cmigration_digest%5Cpackages%5Cpol_2-4%5Ccontent%5Cwebcontent%5CHints.png)