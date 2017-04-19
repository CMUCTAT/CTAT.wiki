# Working With Logging

If you are building tutors, you most likely want to be able to find out how well your students are doing. CTAT tutors are capable of logging all user interaction to a service such as [DataShop](https://pslcdatashop.web.cmu.edu/). There are various ways this can be accomplished depending on how you deploy your tutors. 

By default, HTML tutors transmit data to a logging service if logging is enabled and a valid URL for the service is provided. Most (if not all) user interaction can be logged automatically using this mechanism; the author doesn't need to intervene other than to configure the tutor (or the LMS) with basic logging parameters. See those parameters marked **Required for logging** in [[Tutor Configuration|Advanced-Topics#tutor-configuration]]. Other parameters can be set to configure the context of a specific problem, class, school, etc. 

> **Note**
>
> Authors can also use the logging library API embedded in the tutor and add custom events to be logged or add logging for non-CTAT components. For more information on how to use the logging library, please consult the [[Logging Documentation|Logging-Documentation]] page.

# Deploying Your Tutor

When providing your tutor to one of the many existing Learner Management Systems (LMSs), you will be providing the exact same page as you've created before. Please notice how we do not make a configuration call to set the name of the BRD or any other configuration like logging options. The ctatloader in collaboration with the specific deployment environment will take care of all these steps.

See below for a typical example:

When building your html tutor file, please take the following criteria into account if you want to deploy to one of the listed LMSs:

-   Always use a https source for external files, e.g. css and js files not bundled with your tutor. For example <https://cdn.ctat.cs.cmu.edu/releases/latest/ctat.min.js> is a valid url to use
    but <http://cdn.ctat.cs.cmu.edu/releases/latest/ctat.min.js> might not work in all environments. 

-   Make sure you know which parameters will be picked up from the ones coded in your html file and which ones will be overwritten by the LMS. For example in the example above the question\_file parameter is only used in what we call standalone mode, where you run your tutor through your own webserver. In every other case the BRD file
    name will be provided by the LMS you're running on.

![Image](http://ctat.pact.cs.cmu.edu/images/wiki/lms-package-wizard.png)

We highly encourage you to use the Export feature available in the Behavior Recorder. This will bring up a wizard that will guide you through the process of packaging your tutor for a specific LMS. Please consult the platform specific notes below for any information that will help you once you've produced an LMS package with the wizard.

### Local Deployment (e.g. Apache or other webserver)

Most of the time you will want to use an LMS to run your tutor since it provides grading and better student tracking. For those who want to run experiments on their local machine, it is wise to install a version of the [Apache webserver](https://httpd.apache.org/). Most users, however, upload their tutors to an LMS such as Tutorshop, EdX, Coursera, etc. 

> **WARNING!** It is very important to run your tutor from a an address in your browser that starts with **http://** or **https://**. You can not run a tutor by double-clicking on the .html file, which will open the file in a browser with a URL like file://tutor.html. This will cause security violations when the tutor tries to load a BRD file.

![Image](http://ctat.pact.cs.cmu.edu/images/wiki/select-html-file.png)


### SCORM (Moodle, Blackboard)

Currently we support SCORM 1.2, which is compatible with most platforms that support SCORM packages. We have tested our code against Moodle and Blackboard but we expect any other system to behave similarly that supports SCORM.

-   For blackboard please see [this page](https://en-us.help.blackboard.com/Learn/9.1_2014_04/Instructor/090_Course_Content/010_Create_Content/025_Add_Content_Packages) for detailed information

-   For Moodle, please consult the following [documentation](https://docs.moodle.org/30/en/SCORM_FAQ)

### LTI

-   In TutorShop, upload your behavior graph (.brd) and user interface files using the Packages screens. For simplicity, use a package name that has no spaces or special characters.
-   In TutorShop, define the problem sets your package provides; again it's helpful to use problem set names that have no spaces or special characters.
-   In TutorShop, create or edit a school instance for your integration.  You need to fill in 2 items on the school Settings page; remember these values for use with the LMS:

` 1. Consumer Key`\
` 2. Consumer Secret `

-   In Open edX (the LTI Consumer LMS), go to advanced options, then LTI Passports. Enter the Consumer Key and Secret in the following format: CTAT:client\_key:client\_secret.
-   In the LTI Unit being added to the course, enter "CTAT" as the LTI ID and add the Provider URL in the following format:
    <https://tutorshop.web.cmu.edu/run_lti_problem_set/Package-Name/Problem-Set>.

Note that you don't have to put "CTAT" as the first item in the passport. The idea is you have to choose an LTI ID, "CTAT" is a good default to make the passport unique and tracable to a tutor, it can be anything, you just need to make sure you use the same one in the LTI units afterwards. So an LTI passport is just a way edX created so you don't have to put the consumer key and secret on each LTI unit, you store them in the course settings associated with an ID and then just use the ID. Thanks for updating the instructions. 

### OLI

Integration with OLI can be quite elaborate if you start from a fresh new curriculum. The documentation for this process is therefore quite substantial. For information on how to import the generated tutor package please navigate to the official [OLI deployment documentation](https://docs.google.com/document/d/12TFKL_atZnD___E0mRrGmK1RASxYm9LN6hQR0iOI7Uo/edit). 

Importing CTAT tutors into OLI starts exactly the same as every other Learner Management System and you can therefore use the steps in the wizard shown above to produce an OLI ready zip file. Once you have this zip you will have to go through a number of OLI specific steps to upload and integrate your generated tutor package. The steps below are a rough guide, some additional steps might be needed for which you might need to contact the OLI team.

1. First check out the content package generated for you by the OLI team. Upon request they will provide you will a template package that consists of a number of folders and files required to build a content package.
    
      Let's say that your package is called 'ctat_demo', then you would want to use SVN to check out a localcopy by issuing the following command on a command line shell:   
     `svn checkout`
           `https://svn.oli.cmu.edu/svn/content/oli/experimental/branches/ctat_demo`
You can also do this through a GUI based SVN tool such as TortoiseSVN or SmartSVN.

2.  Once you have your 'empty' content package checked out locally you should have a folder that has the following folders and files in it:
   ```
   content [directory]
   organizations [directory]
   others [directory]
   tools [directory]
   build.xml
   log4j.properties
   log4j.properties.sample
   ```

3. Remove all the contents you see listed above, you want to end up with a clean directory and only one subfolder called .svn.

4. Take the zip file generated by the Export Wizard and unzip its contents over the versions you see above. Our zip file essentially contains the same structure and content but modified to run your tutor.

5. Using SVN add all the new contents to the repository. Most SVN applications allow you to find all unversioned files and add them all at once.

6. Commit all changes to the repository to make sure your new tutor package is now on OLI's server.

7. Log into the OLI server with the ssh account you were provided by the OLI team. 

8. Download the tutor you just commited by running the exact same SVN command to check out your latest work from the server, for example if we were using the ctat_demo content package we would again run:  
      ```svn checkout       https://svn.oli.cmu.edu/svn/content/oli/experimental/branches/ctat_demo```

9. Navigate to the ctat_demo folder and issue the following commands, they will check, compile and deploy the tutor to the OLI webserver:   
      `ant clean`
      
      `ant`
      
      `./tools/oli/deploy.sh`
      
10. You can now log into the OLI webserver and add your tutor do any course by finding it in the curriculum browser.

### OpenEdX (XBlock)

### TutorShop, a Custom LMS for CTAT tutors

If you have content developer access to a TutorShop site, here is how you can upload individual files to create a package:

 1. login and choose Packages at the left
 2. a "package" is a directory having HTML/ and FinalBRDs/ subdirectories and holding all files
    needed by a group of related problems; click New Package at the bottom right
 3. fill in the New Package form:
     1. for Package Name, some term that describes all the tutors in your
        package; PythonTutors, for example
     2. the Label and Description fields are optional; they will be filled in
        from the Package Name if not entered explicitly
     3. set Folder Name to be the same as the Package Name, so long as it
        includes only letters, digits and underscores
     4. for Tutor Engine, we recommend JavaScript for example-tracing tutors,
        Java Server for Jess tutors
     5. check Save State if you're using the JavaScript engine and you want
        students to be able to resume work on partially-finished problems
     6. click Create at the bottom right
 4. click the Problems tab above the form
 5. a "problem" is an HTML (.html) student interface paired with a CTAT Behavior
    Recorder (.brd) file; for each problem you have, click New Problem at the
    bottom right:
     1. enter a name for the problem, e.g. DefiningFunctions1
     2. the Label and Description fields are optional; they will be filled in
        from the Problem Name if not entered explicitly
     3. Selection Features is for specialized use; it can be left blank
     4. beside Upload Problem File, click Choose File and upload your .brd file
     5. beside Upload Student Interface, click Choose File and upload your .html
        file
     6. click Create at the bottom right
 6. if your problems have other files, such as an image file "Photo1.jpg",
     1. you typically should put these files in an Assets/ subdirectory of the
        directory holding your .html files
     2. you should be reference these files from your .html with a relative URL,
        in this example "Assets/Photo1.jpg"
     3. you upload these files to Tutorshop by clicking the Assets tab above the
        Problems list; then for each asset file, click New Asset at the bottom
        right:
         1. for Asset Name, enter the file name
         2. the Label and Description fields are optional; they will be filled
            in from the Asset Name if not entered explicitly
         3. for Asset Locator, enter a file path relative to the package's
            top-level directory; in this example "HTML/Assets/Photo1.jpg"
         4. beside Upload Asset File, click Choose File and upload your file
         5. click Create at the bottom right
 7. a problem set is a group of related problems that should be done in some
    sequence; create problem sets by clicking the Problem Sets tab above the
    Assets list
 8. for each problem set, click New Problem Set at the bottom right:
     1. enter a Problem Set Name describing the group, such as DefiningFunctions
     2. you can leave other fields on this form unchanged for now
     3. click Create at the bottom right
     4. to add problems to the problem set, click the Problem Set:
        DefiningFunctions form's Problems tab
     5. click Add Problems at the bottom right
     6. select any or all problems in the package
     7. click Add at the bottom right
 9.   to test the problem set,
     1. return to the package's problem sets list using the navigation links
        "Home >> Packages >> ..." at the top left, just beneath the site name
     2. click on the green triangular arrow under Actions on your problem set's row
     3. the first problem's student interface should appear in an internal frame

<a href="https://github.com/CMUCTAT/CTAT/wiki/Advanced-Topics">Next Topic \>\> </a>