## CTAT 4.3
CTAT 4.3 is primarily a bug-fix release.
### General Bug Fixes / Changes
- **Collaborative Tutors**
  - Support for collaboration with HTML tutors. Two or more students can work on a tutor problem at the same time and see each other’s work in real time. Communication between the student's sessions requires a minimal version of the CTAT tutoring service to be running at a location accessible to all of the collaborators.
- **Authoring Tools**
  - Fixed a bug in the Export wizard that caused packages to not work in Moodle.
  - Pressing Ctrl-P (Windows) or Cmd-P (Mac) in the Jess Working Memory Editor now works as a keyboard shortcut for 'Go to Problem Fact'.
  - Clicking on a state in a graph in Jess mode now updates the HTML student interface to that state and makes the node the current state.
  - The **File > Save Jess Templates** and **File > Save Jess Facts** menu options were disabled after the initial template and fact definitions were saved, preventing the user from saving Jess facts or templates more than once. The menu options are no longer disabled.
  - When clicking on a state near the bottom of the graph, the Graph window scrolls to the top instead of staying where you were working, so you have to repeatedly scroll down. This has been fixed.
  - The **isNumber()** formula function now works the same in the Authoring Tools and in deployed HTML tutors. If the value is a string, such as `isNumber("12.27")`, the function will return true by default.
  - Users can now use the CTATCommShell API **showFeedback()** function in tutor-performed steps. 
  - More HTML example tutors have been added. 
  - The out-of-date Java Help has been removed from the Authoring Tools. Up-to-date documentation is available on this site.
- **HTML Components**
  - [[CTATCheckBox]] now evaluates input correctly when there are ampersands ("&") in the label text.
  - Two new component actions have been added for use in tutor-performed steps. These are useful for changing the appearance of components dynamically via CSS, as well as showing and hiding components.

    | Action     | Input          | Notes                                            |
    |------------|----------------|--------------------------------------------------|
    | addClass   | CSS class name | Adds the class to the element's list of classes. |
    | removeClass| CSS class name | Removes the given class from the element's list of classes, if present. |
  - [[CTATComboBox]] now allows the student to re-select the correct item if the correct item was already selected out of order in an ordered graph. Previously, the student would have to select an incorrect item, then re-select the correct item.
- **JavaScript Example Tracer**
  - The **assignDoneProcessor()** API function now works.
  - Fix a bug in CTATLanguagePack; new values added to default language pack.
  - The JavaScript tracer now properly handles older graphs.
- **JavaScript Logging**
  - Fixed a bug that caused log messages to not be sent to DataShop in certain cases. 
  - CTAT HTML tutors that use the Jess model tracer now log the rules that fired for each step in a custom field called "rule_names".
  - Fixed a bug where setting the URL for logging in configuration parameters (as shown below) did not work with a non-CTAT HTML tutor.
    ```javascript
    CTATConfiguration.set("log_service_url", "http://pslc-qa.andrew.cmu.edu/log/server");
    ```
  - When using the JavaScript logging library API to log, setting the "SessionLog" parameter to false caused an error, and a context message was not logged. This problem has been fixed.
    ```javascript
    CTATConfiguration.set("SessionLog", "false");
    CTATConfiguration.set("Logging", "ClientToLogServer");
     ...
    ```

### Known Issues
- In HTML interfaces that have a tab order specified, the tab order is not followed in Firefox. Newer versions of Firefox ignore the tab order set by the author and use the default order based on the relative position of elements in the document.
- If a CTATVideo HTML component has tutoring enabled, demonstrating a correct step in the graph records three selection values concatenated together: the component id, the url, and the length of the clip. For example, given id=video1, url=Assets\myVideo.mp4, and clip length=00:00:20.000, in the **Edit Student Input Matching** dialog, the selection in the "Demonstrated Value" column is video1, but the selection in the "Matcher Settings" column is video1http%3A%2F%2Flocalhost%3A11001%2FAssets%2FmyVideo.mp400:00:20.000. When testing the step in Test Tutor mode, the link does not match. The matcher's selection should be only the component id. A workaround for this issue is to change the matcher type on the Selection to an **Any Match**, though this will only work if there is no more that one tutored video in the interface.
- The Jess Editor plugin is not recognized in newer versions of the Eclipse IDE (Luna or later). See [[Configuring Eclipse for production rule editing]] for instructions on configuring Eclipse.
- Double-clicking a BRD file does not load the graph on Mac OS X.

