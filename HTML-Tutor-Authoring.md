= HTML Tutor Authoring =

= Setting up a Local Authoring Environment =

Since you will be creating web pages that will at some point connect to, and live on, web servers, it is best to setup an environment that allows you to test the tutors as close to what it would be like when they are deployed. It is possible to run your tutors directly from your hard drive in a browser but we highly recommend that you use a webserver installed on your development machine. The easiest is to use the [https://httpd.apache.org/ Apache] web server. For some advanced settings and configurations, see the Advanced Topics below.

= Manually Creating an HTML Tutor =

We are assuming you would like to create an intelligent tutor using only HTML, meaning an HTML page with some associated CSS styles and some JavaScript. The documentation in this page will help you create such a tutor and show you how you can deploy the tutor on a variety of Learner Management Systems (LMSs). Before we begin let's take a look at the two main ways you might want to think about your tutor in HTML.