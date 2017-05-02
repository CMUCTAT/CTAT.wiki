# Getting Started with CTAT

The Cognitive Tutor Authoring Tools, or CTAT, is a tool suite that enables you to add learning by doing (i.e., active learning) to online courses. CTAT supports the creation of flexible tutors for both simple and complex problem solving, capable of supporting multiple strategies that students may draw on when solving tutor problems. CTAT tutors track students as they work through problems and provide context-sensitive, just-in-time help.

CTAT-based tutors can be created in HTML; Java and Flash tutor interfaces are still supported but no longer under active development. It is also possible to use CTAT to add tutoring to an existing simulator or problem-solving environment (see [CycleTalk](http://ctat.pact.cs.cmu.edu/index.php?id=cycletalk) for an example of this approach).

CTAT tutors are seamlessly integrated with PSLC Data Shop. Tutors developed with CTAT write detailed logs of the student-tutor interactions, suited for teachers or researchers. This logging capability does not require any extra effort by tutor authors. The Data Shop provides support for detailed analysis of students' learning trajectories, based on the log data. For those who prefer to do logging only, CTAT provides a separate library with logging functions.

CTAT tutors can be delivered via a Learning Management System (LMS), such as [TutorShop](https://tutorshop.web.cmu.edu/) and OLI ([Open Learning Initiative](http://www.cmu.edu/oli/)) courses, but a number of other delivery options are available, including standard web delivery.

## Tutor Types
CTAT supports the creation of two types of tutors: _example-tracing tutors_, which can be created quickly without programming but require problem-specific authoring, and _cognitive tutors_, which require AI programming to build a cognitive model of student problem solving that can be more flexible in recognizing students' solution variations. The two types of tutors are roughly behaviorally equivalent.

> **Note:**
>
> If you are new to the process of creating a tutor, we recommend that you start with an example-tracing tutor.

### Example-Tracing Tutors
Example-tracing tutors, formerly called 'pseudo tutors' as a shorthand for pseudo-intelligent tutors, resemble cognitive tutors. Whereas model-tracing tutors use a generalized rule-based _cognitive model_ to interpret student behavior, example-tracing tutors use generalized _examples_ of problem-solving behavior. You 'teach' the tutor various behavior by recording problem solving-steps in the tutor interface; the recorded steps can then be generalized to accept a range of student behavior. Example-tracing tutors can be built quickly, and can serve as a tool for "rapid prototyping", or creating iterative prototypes over a short amount of time.

If, in the future, you decide to construct a full cognitive tutor, your example-tracing tutor can serve as a building block for that cognitive tutor.

### Cognitive Tutors
Cognitive tutors are based on cognitive psychology theory, particularly the ACT-R theory. Developing a cognitive tutor involves creating a cognitive model of student problem solving by writing production rules that characterize the variety of strategies and misconceptions students may acquire. Cognitive Tutors are sometimes are also called "Production Rule Tutors", a reference to the production rules you will create. Cognitive tutors are more flexible but they are also more difficult to build and debug, and require the author to learn the [Jess](http://www.jessrules.com/) rule language for specifying the logic of the model. 

## What Is A Tutor and How Does One Work?

To get started with tutoring and tutor authoring you need a little bit of information on how we actually run a tutor and what a tutor is.

From Wikipedia: *An intelligent tutoring system (ITS) is a computer system that aims to provide immediate and customized instruction or feedback to learners, usually without intervention from a human teacher.*

Following the definition above you can split a tutor's functionality into the user interface the student interacts with and the software that generates the customized instruction and feedback. We call that last part the **tutoring engine**.

### The Macro-view of Tutor Development and Deployment

A tutor is built by creating an HTML page that contains the tutor interface, then using our CTAT Behavior Recorder to demonstrate and record the best possible way to solve a problem using your interface. The output of this process is an HTML file (with additional css, js, etc. if required) and a BRD file (Behavior Recorder Diagram). To run the tutor for a student you would either import the BRD and HTML file to a Learning Management System (See the <a href="https://github.com/CMUCTAT/CTAT/wiki/Logging-And-Deployment">section on Logging and Deployment</a>) or simply <a href="#configuration">configure</a> the html with the name of your BRD file and run it directly from a web server.

Once you have a finished and configured HTML file you need to decide how you will run the tutoring engine. There are two options. You could run your html file in a browser and have it connect to a Tutoring Service. A Tutoring Service is a Java application that contains the Java version of our tutoring engine. It runs on a remote server and can be configured by giving the proper parameter values in your HTML file. For more information on how to do that, see the section: Using a Tutoring Service. There is also Option 2, which is the default. In that configuration the tutoring engine is built into our Javascript library and will run in the browser. For most users this is the most ideal option, but beware that for very large BRD files it might put a lot of strain on the browser. If you wish to setup a system that uses a tutoring service then please follow the instructions in the related section below.

![CTAT Tutor Overview](http://ctat.pact.cs.cmu.edu/images/wiki/ctat-wiki.png)

<a href="https://github.com/CMUCTAT/CTAT/wiki/Building-A-Tutor">Next Topic \>\> </a>