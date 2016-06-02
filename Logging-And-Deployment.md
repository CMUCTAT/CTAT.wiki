#Working With Logging

If you are building tutors, you most likely want to be able to find out how well your students are doing. CTAT tutors are equipped with a logging module that can transcribe all user interaction to a logging service such as [DataShop](https://pslcdatashop.web.cmu.edu/). There are various way this can be accomplished. By default, the tutor starts a copy of the Logging Library which will try to contact a log service url (if provided). Most (if not all) user interaction can be logged automatically using this mechanism; the author doesn't need to intervene other than to configure the tutor with some basic information as to the context of a specific problem, class, school, etc.

Authors can also manually call the logging library embedded in the tutor and add custom events to be logged. For more information on how to manually drive the logging library please consult the [Logging Documentation](http://pact-cvs.pact.cs.cmu.edu:8052/trac-ctat/wiki/Logging%20and%20Standalone%20JavaScript%20Logging%20Library) page.

#Deploying Your Tutor

When providing your tutor to one of the many existing Learner Management Systems (LMSs), you will be providing the exact same page as you've created before. Please notice how we do not make a configuration call to set the name of the BRD or any other configuration like logging options. The ctatloader in collaboration with the specific deployment environment will take care of all these steps.

See below for a typical example:

When building your html tutor file, please take the following criteria into account if you want to deploy to one of the listed LMSs:

-   Always use a https source for external files, e.g. css and js files not bundled with your tutor. For example <https://code.jquery.com/jquery-2.1.4.min.js> is a valid url to use
    but <http://code.jquery.com/jquery-2.1.4.min.js> will not work. This     is due to the fact that code.jquery.com does not provide proper headers when serving the file resulting in a cross origin error.

-   Make sure you know which parameters will be picked up from the ones coded in your html file and which ones will be overwritten by the LMS. For example in the example above the question\_file parameter is only used in what we call standalone mode, where you run your tutor through your own webserver. In every other case the BRD file
    name will be provided by the LMS you're running on.

![Image of Yaktocat](https://drive.google.com/uc?export=view&id=0BwGsdDsj8yYcaDFJY2JKRU92SkE)

We highly encourage you to use the Export feature available in the Behavior Recorder. This will bring up a wizard that will guide you through the process of packaging your tutor for a specific LMS. Please consult the platform specific notes below for any information that will help you once you've produced an LMS package with the wizard.

###Local Deployment (e.g. Apache or other webserver)

Most of the time you will want to use an LMS to run your tutor since it provides grading and better student tracking. But sometimes it might be useful to run a tutor by itself in a browser. In those cases you can execute your tutor from a browser served by a webserver. 

**WARNING!** It is very important to run your tutor from a an address in your browser that starts with http:// or https:// **You can not run a tutor by with something like: file://tutor.html** This will cause security violations when the tutor tries to load a BRD file.

![Image of Yaktocat](https://drive.google.com/uc?export=view&id=0BwGsdDsj8yYcdUMyZWYydEh4cnc)

###SCORM (Moodle, Blackboard)

Currently we support SCORM 1.2, which is compatible with most platforms that support SCORM packages. We have tested our code against Moodle and Blackboard but we expect any other system to behave similarly that supports SCORM.

-   For blackboard please see [this page](https://en-us.help.blackboard.com/Learn/9.1_2014_04/Instructor/090_Course_Content/010_Create_Content/025_Add_Content_Packages) for detailed information

-   For Moodle, please consult the following [documentation](https://docs.moodle.org/30/en/SCORM_FAQ)

###LTI

-   In TutorShop, upload your behavior graph (.brd) and user interface files using the Packages screens. For simplicity, use a package name that has no spaces or special characters.
-   In TutorShop, define the problem sets your package provides; again it's helpful to use problem set names that have no spaces or special characters.
-   In TutorShop, create or edit a school instance for your integration.  You need to fill in 2 items on the school Settings page; remember these values for use with the LMS:

` 1. Consumer Key`\
` 2. Consumer Secret `

-   In Open edX (the LTI Consumer LMS), go to advanced options, then LTI Passports. Enter the Consumer Key and Secret in the following format: CTAT:client\_key:client\_secret.
-   In the LTI Unit being added to the course, enter "CTAT" as the LTI ID and add the Provider URL in the following format:
    <https://tutorshop.web.cmu.edu/run_lti_problem_set/Package-Name/Problem-Set>.

Note that you don't have to put "CTAT" as the first item in the passport. The idea is you have to choose an LTI ID, "CTAT" is a good default to make the passport unique and tracable to a tutor, it can be anything, you just need to make sure you use the same one in the LTI units afterwards. So an LTI passport is just a way edX created so you don't have to put the consumer key and secret on each LTI unit, you store them in the course settings associated with an ID and then just use the ID. Thanks for updating the instructions. 

###OLI

Integration with OLI can be quite elaborate if you start from a fresh new curriculum. The documentation for this process is therefore quite substantial and we provide a full version in its own location. For information on how to import the generated tutor package please navigate to the official [OLI deployment documentation](https://docs.google.com/document/d/12TFKL_atZnD___E0mRrGmK1RASxYm9LN6hQR0iOI7Uo/edit). For information on how the CTAT team directly imports tutors please click [Here](http://pact-cvs.pact.cs.cmu.edu:8052/trac-ctat/wiki/OLI) to navigate to the OLI deployment documentation.

### OpenEdX (XBlock)