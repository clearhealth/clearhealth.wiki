Clinical notes in ClearHealth are vital tools for recording clinical information such as progress notes and myriad other notes. The notes are generated from xml template files, which can be created using a few different tags. Custom clinical note templates can be created by using the tags discussed below.

<b>Top-Level Tag</b>

Everything appearing in the xml file must be within a top-level tag. For example, &lt;PhysicalExamNote&gt; could be used as the top level tag for a physical exam clinical note.  At the end of the note, the top-level tag must be closed. In this example, the tag &lt;/PhysicalExamNote&gt; would be the last line of the xml.

<b>Questions</b>

In clinical note templates, "questions" are the sections of the note that contain data points.  A clinical note can contain any number of questions. An example of how "questions" are used can be demonstrated with the standard SOAP note. The subjective, objective, assessment, and plan components of the note can each be there own questions, with their own data points underneath the respective questions.

Questions have two attributes that can be adjusted when creating the xml template: the label and the container style. The label is the text that will appear at the top of the question when the user views the clinical note. In the example below, the question itself is named "Diagnosis" and the data points, such as checkboxes, text boxes, etc. will appear under that question name on the clinical note. 

&lt;question label="Diagnosis"&gt;

To close a question, use the tag &lt;/question&gt; beneath the tags for the data points. 

The container style attribute affects the number of columns in which data points will be arranged. If the data points within the question need to be arranged in more than one column, that can be done in the question tag with this attribute:

containerStyle="-moz-column-count:X;"

Where "X" is the number of columns desired. For example, for two columns of data points, use this:

containerStyle="-moz-column-count:2;"

(Omitting this attribute entirely will result in a one column layout, which is the default layout.)

A question tag with this attribute may look like this:

&lt;question containerStyle="-moz-column-count:2;" label="Diagnosis"&gt;

<b>Data Points</b>

In clinical notes, data points can include checkboxes, radio buttons, draw-on diagrams, text boxes, and code searches. These data points always occur within a question, so the tags for these data points must be located between the opening and the closing of the "question" tag in the xml. A data point tag always begins with "dataPoint" in the same way a question tag always begins with the word "question".

<i>Checkboxes</i>

Checkboxes allow the clinical note user to click on empty boxes to check them off. In the data point tag, use this attribute to create a checkbox:

type="checkbox"

Data points must have a namespace associated with them, which is also defined within the data point tag. The namespace represents where that particular data point is saved in the database. For instance, a namespace for a checkbox that indicates smoking status might be defined as this:

namespace="com.clearhealth.physicalExam.smoker"

The checkbox also needs to have a "dbValue" defined for it, which determines how the information from the user is saved in the system. For checkboxes, the attribute that should be used for this is:

dbValue="tinyint"

That means that if a particular box is checked off by the user, the information will be saved as a 1 or 0 (tiny integers).

The dataPoint tag must contain a label as well, which is the text that appears beside the checkbox in the clinical note. In this example, the label looks like this:

label="Smoker"

A complete tag for a checkbox that includes the above mentioned attributes may look like this:

&lt;dataPoint type="checkbox" namespace="com.clearhealth.physicalExam.smoker" dbValue="tinyint" label="Smoker"/&gt;

Sometimes it is desirable to allow only one checkbox in a group to be check-off at a time. For instance, if the checkbox options are "yes" and "no" there should be no reason to allow both to be checked. In this case, mutually exclusive checkboxes can be enabled. The attribute to enable this is:

radioGroup="groupname"

Each group of checkboxes that should be mutually exclusive must share a common groupname. The tags for a group of mutually exclusive checkboxes might look like this:

&lt;dataPoint type="checkbox" radioGroup="smokingStatus" namespace="com.clearhealth.physicalExam.smoker" dbValue="tinyint" label="Smoker"/&gt;
&lt;dataPoint type="checkbox" radioGroup="smokingStatus" namespace="com.clearhealth.physicalExam.nonSmoker" dbValue="tinyint" label="Non-smoker"/&gt;


<i>Text Fields</i>

There are two types of fields that can be created in clinical notes for entry of text. Small text fields are limited to 255 characters in length and are intended for brief notes or comments. Large text boxes can accommodate an unlimited number of characters and are ideal for extended notes or narratives. 

To create a small text field, use this attribute:

type="text"

Unlike checkboxes, the data saved for text boxes will not be in integer form; rather, it will include variable characters. This is noted using the following attribute for the small text box:

dbValue="varchar:255"

Finally, the tag for the small text box must include a user-defined namespace and label. The tag in its entrirety may look like this:

&lt;dataPoint type="text" namespace="com.clearhealth.physicalExam.comments" dbValue="varchar:255" label="Comments:"/&gt;

Large text boxes have different "type" and "dbValue" attributes than the small text boxes:

type="textarea"

dbValue="text"

An example of a large text box xml tag might look like this:

&lt;dataPoint type="textarea" namespace="com.clearhealth.physicalExam.mentalState" dbValue="text" label="Describe the patient's mental state:"/&gt;

<i>Code Searches</i>

Clinical notes can contain search capabilities for ICD and CPT codes. This is particularly helpful for superbill clinical notes where a provider may wish to search for and record codes.

When dealing with codes, the namespace should reflect the organization responsible for that codeset. For instance, CPT codes are licensed by the AMA, so the namespace for the CPT code search should be:

namespace="org.ama.cpt"

ICD codes are maintained by the World Health Organization, so the namespace for ICD searches should be:

namespace="int.who.icd9"

The "type" attribute for code searches, whether CPT or ICD is:

type="codeLookup"

An additional attribute that must be included is "src", which defines whether the search is for CPT or ICD codes.

src="cpt"
or
src="icd9"

The tag that includes all these elements should look like this:

&lt;dataPoint type="codeLookup" namespace="org.ama.cpt" src="cpt"/&gt;


Users can search using words (e.g. "diabetes") or numerical codes. A list of matching results will populate. The desired code can be double-clicked, at which point a checkbox with the code and description will appear beneath the search area. This checkbox can be un-checked if the code was entered in error and is not desired.

<i>Draw-On Images</i>

Clinical notes support the ability to draw on top of diagrams/images, as well as making text annotations. This can be used for indicating the location of a patient's symptoms on a pre-defined anatomical diagram, for instance. 

You will need an image file that you wish to use as the background for any drawings/annotations. That file can be uploaded as an attachment to the clinical note. 

The "type" attribute for this data point should be:

type="img"

The tag also includes attributes for namespace, src, draw, and label. To enable drawing functionality, the "draw" attribute should be this:

draw=true

Another attribute called "md5" is used to identify the source image:

md5="file md5sum"

The "md5" refers to a hash of the contents of the image file. In Linux, this can be generated by running "md5sum image.png". You will get a string, which you will then input within the quotes in the above example.

The whole tag for adding draw-on image capability looks like this:

&lt;dataPoint type="img" namespace="com.clearhealth.head.diagram" md5="ecbbd0ee-06c8-4c63-965c-00eb62b08449" draw="true" label="Head Diagram"/&lgt;

Users can draw straight lines on the image after clicking the "draw" button. Additionally, locations on the image can be assigned text using the "annotate" button.

<b>Headings</b>

Headings can be used to give titles to subsections of a question. For instance, if the question in the clinical note is for a section on physical examination, you may wish to have subsections under that question for components such as "head" or "abdomen." Each of these sections can have a heading with data points beneath them, while still being contained in the physical examination question.

Headings are created using the &lt;heading&gt; tag. An example is this:

&lt;heading&gt;Abdomen&lt;/heading&gt;

In the context of a question, this might look like:

&lt;question label="Examination"&gt;
&lt;heading&gt;Abdomen&lt;/heading&gt;
&lt;dataPoint type="checkbox" namespace="com.clearhealth.physicalExam.abdomen.lesion" dbValue="tinyint" label="Lesion"/&gt;
&lt;dataPoint type="checkbox" namespace="com.clearhealth.physicalExam.abdomen.tenderness" dbValue="tinyint" label="Tenderness"/&gt;
&lt;heading&gt;Neck&lt;/heading&gt;
&lt;dataPoint type="checkbox" namespace="com.clearhealth.physicalExam.neck.lesion" dbValue="tinyint" label="Lesion"/&gt;
&lt;dataPoint type="checkbox" namespace="com.clearhealth.physicalExam.neck.tenderness" dbValue="tinyint" label="Tenderness"/&gt;
&lt;/question&gt;


<h1 style="font-size:150%">Loading Clinical Note Templates</h1>

The clinical note template xml file needs to be loaded into ClearHealth. This is a two step process: loading the note template, and setting the note definition. The "definition" refers to the name that the note will have from the user's perspective. A single template can have multiple definitions, which results in identical notes with different names. 
<br><br>
On the "Admin" tab of ClearHealth, go to the "Note Templates" under "System Objects." Then in the "Note Templates" panel to the right, click the paper symbol with a yellow star to add a template. An "Edit Template" window will pop up where you can add a template name, GUID, and the template text itself. Click "OK" to save. <br><br>
While a note template is selected and highlighted, add a note definition by clicking the "Add New" button in the "Definitions" panel. In the definition pop-up, name the note as you would like it to appear on the Notes screen, and check the "Active" box, then click "OK" to save.

<h1 style="font-size:150%">NSDR</h1>

Namespace Data Resolver (NSDR)

Namespaces are universally unique names for identifying pieces of information. For instance in a clinical note, a person's name may have the namespace attached to it: 

com.clearhealth.person.firstname
