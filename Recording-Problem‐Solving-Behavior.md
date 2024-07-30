# Behavior Graph

This page continues the tutorial for building a very simple math tutor by introducing the Behavior Graph. The Behavior Graph is used to define the inner loop (step loop). That is, it provides step-level guidance within each problem, including step-level correctness feedback, on-demand hints, error-specific feedback messages, and assessment of knowledge based on Bayesian Knowledge tracing.

![Screenshot of Math Challenge Problem behavior graph
](https://d2xvti2irp4c7t.cloudfront.net/media/ed/eda97b8d5c847d6c23855225c35d4f94/C%3A%5CUsers%5Cgregb%5CDocuments%5COLI%5Cdev%5Cmigration_digest%5Cpackages%5Cpol_2-4%5Ccontent%5Cwebcontent%5CBehavior_Graph.png)

Here's a list of the possible features in a behavior graph (we will only be covering a few, but feel free to read the documentation to get in-depth knowledge):

- Minimal feedback on steps - classified as correct, incorrect, or suboptimal
  - Immediate feedback
  - On-demand feedback
  - No feedback (quiz mode)
- Error-specific feedback
- Success messages on correct steps
- Student-requested hints on the next step (different policies for selecting hints are supported)
- Assessment of knowledge (i.e., maintaining a student model that captures probabilities of mastery of the knowledge components (KCs) targeted in the instruction, updated by Bayesian Knowledge Tracing)
- Skill meter (i.e., an open learner model showing mastery of KCs)
- Multiple solution paths within a problem (major and minor strategy/notational variations)
- Dynamic interfaces (i.e., interfaces that can change, under control of the tutor, as a function of the problem state)
- Collaborative tutors for synchronous, networked collaborative problem solving, with roles and embedded collaboration scripts tied to the problem state- Backward fading of worked examples- Input substitution (tutor can replace correct student input with canonical/evaluated form, corrections, etc.)
