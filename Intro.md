# What Is A Tutor and How Does One Work?

To get started with tutoring and tutor authoring you need a little bit of information on how we actually run a tutor and what a tutor is.

From Wikipedia: *An intelligent tutoring system (ITS) is a computer system that aims to provide immediate and customized instruction or feedback to learners, usually without intervention from a human teacher.*

Following the definition above you can split a tutor's functionality into the user interface the student interacts with and the software that generates the customized instruction and feedback. We call that last part the **tutoring engine**.

## The Macro-view of Tutor Development and Deployment

A tutor is built by creating an HTML page that contains the tutor interface, then using our CTAT Behavior Recorder to demonstrate and record the best possible way to solve a problem using your interface. The output of this process is an HTML file (with additional css, js, etc. if required) and a BRD file (Behavior Recorder Diagram). To run the tutor for a student you would either import the BRD and HTML file to a Learning Management System (See the <a href="https://github.com/CMUCTAT/CTAT/wiki/Logging-And-Deployment">section on Logging and Deployment</a>) or simply <a href="#configuration">configure</a> the html with the name of your BRD file and run it directly from a web server.

Once you have a finished and configured HTML file you need to decide how you will run the tutoring engine. There are two options. You could run your html file in a browser and have it connect to a Tutoring Service. A Tutoring Service is a Java application that contains the Java version of our tutoring engine. It runs on a remote server and can be configured by giving the proper parameter values in your HTML file. For more information on how to do that, see the section: Using a Tutoring Service. There is also Option 2, which is the default. In that configuration the tutoring engine is built into our Javascript library and will run in the browser. For most users this is the most ideal option, but beware that for very large BRD files it might put a lot of strain on the browser. If you wish to setup a system that uses a tutoring service then please follow the instructions in the related section below.

![CTAT Tutor Overview](https://drive.google.com/uc?export=view&id=0BwGsdDsj8yYcVUxFNjNvQWxGVDQ)

<a href="https://github.com/CMUCTAT/CTAT/wiki/Building-A-Tutor">Next Topic \>\> </a>