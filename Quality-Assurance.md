# How to properly confirm testing & report bugs
## Quality Assurance testing is essential to catch bugs before they are deployed to Production. Bug reporting is essential for fixing unexpected and unwanted behavior within the Goin' web app. Outlined below is the _best practice_ for quality assurance & bug reporting.

![](https://www.linode.com/docs/assets/1206-image_workflow_1.jpg)

-

### Confirm Testing During QA
* Record all testing with the browser Console open.
* If unable to record, use screen captures with the browser Console open.
* Within the GitHub Issue Comments box type the following using markup:

 * ` * **Actual Behavior:**`

 * ` * [Add recording link or screen captures here]`

 * ` * **Steps to Reproduce:**`

 * ` * [List each step you took while testing, separate with bullets.]`

 * ` * **Expected Behavior:**'' * Satisfactory`
* **Preview**
 * **Actual Behavior:**
 * [Add recording link or screen captures here]
 * **Steps to Reproduce:**
 * [List each step you took while testing, separate with bullets.]
 * **Expected Behavior:**
 * Satisfactory

### Bug Reporting
* Record all testing with the browser Console open.
* If unable to record, use screen captures with the browser Console open.
* Within the GitHub Issue Comments box type the following using markup:

 * ` * **Actual Behavior:**`

 * ` * [Add recording link or screen captures here]`

 * ` * **Steps to Reproduce:**`

 * ` * [List each step you took while testing, separate with bullets.]`

 * ` * **Expected Behavior:**`
 * `- [ ] [List each expectation with checkboxes.]`
* **Preview**
 * **Actual Behavior:**
 * [Add recording link or screen captures here]
 * **Steps to Reproduce:**
 * [List each step you took while testing, separate with bullets.]
 * **Expected Behavior:**

 * - [ ] [List each expectation with checkboxes.]

**If a task is sent back for review, the expectations checkbox(es) must be completed before sending back to QA. This communicates that the developer tested and passed the test locally and/or on Dev.**