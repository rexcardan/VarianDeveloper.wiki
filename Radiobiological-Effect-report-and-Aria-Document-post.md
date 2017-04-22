Author: Seppo Tuomaala

_Disclaimer:  I’m an employee of Varian Medical Systems. The views in this post are my own, and do not necessarily represent the views of Varian._

## Introduction

With Eclipse scripting, you can create plan reports which include information that is not available within the standard Eclipse print templates. This article describes how to create a custom Radiobiological Effect report script, and how to export the report to PDF format, and post it into the Aria Documents.

![](http://download-codeplex.sec.s-msft.com/Download?ProjectName=variandeveloper&DownloadId=904979)

See the whole source code for this project in the branch RBEReport.

The project uses open source library PDFSharp/MigraDoc ([www.pdfsharp.net](http://www.pdfsharp.net/)) to create the PDF document.

The report is created based on a Plan Setup or a Plan Sum. There is a table Plan Summary that lists the contained plans and the a/b values and the calculated EQD2 dose. Under the table there are a summed total of EQD2 doses and more details of each plan.

The UI has a minimal amount of user interaction (a/b value can be modified in the Plan Summary table). The UI is a XAML user control. If there was no interaction, it might have been enough to skip the XAML development and just create a PDF document and show it with a PDF viewer.

## The structure of the code

The project was developed with plugin-tester in mind (see project PlugIn-tester), so the file RBEReport.cs contains both Execute() and Start() –functions. When the plug-in script is run from Eclipse, it starts Execute(). When run from the plugin-tester, Start() is the starting point.

### MVVM

The code is structured to loosely follow the MVVM (Model-View-ViewModel) paradigm. In the code-behind file UserControl1.xaml.cs there is minimal amount of business logic. It’s mainly in the RBEViewModel.cs.

![Figure 2](http://download-codeplex.sec.s-msft.com/Download?ProjectName=variandeveloper&DownloadId=904980)

This is the beginning of Start()-function in RBEReport.cs. The UserControl1 constructor creates also the view model ‘VM’, where you then can fill in the patient details.

Then VM.AddPlanningItem() is called for the plan setup (or each plan of the plan sum).

## The ViewModel

The RBEViewModel class is inherited from INotifyPropertyChanged to enable binding to the UI fields, defined in XAML.

The VM has the patient detail properties as string property members.

The Grid property, of type DataGrid, is the class that handles the binding of the Plan Summary table in the UI. Each row of the table is bound to an instance of class Columns.

The plan details of each plan are maintained in a member Details (which is of type System.Windows.Controls.ListBox). Each item in the list box is bound to an instance of class PlanDetails.

And there’s a third property, Plans, which maps each plan to the user-definable a/b ratio value.

In Grid_CellEditEnding() user inputs are handled. The Plans map is updated with the modified a/b value. Also the TotalEQD2Dose is updated, and the Details is updated.

Note: There are a lot of duplicates between Grid members and Details members. Probably these two classes could have been combined. Now they are separate, and one’s members map directly to the table, and the other’s to the plan details.

## PDF creation

The PDF document is created in RBEViewModel.ExportToPDF().

The SharpPDF library has primitives for PDF creation, like lines, text rendering etc. In this project we use MigraDoc, which contains a Document Description Language. It has support for text layout, tables etc.

The function ExportToPDF in RBEViewModel.cs first creates a MigraDoc.DocumentObjectModel.Document. Then the needed paragraphs and tables are added to it. In the end the document is rendered into a PDF and written to disk.

The document is laid out to look similar to the XAML-based UI.

## Aria Post

PostToAria.cs has the code that uses the Aria Web Services to post a document to the database. The document service needs to be installed for this to work (please contact your Varian service).

The code fills in minimal amount of information in the document parameters. All the parameters that are viewed in the Documents workspace can be filled. (Right click on the class name "InsertDocumentParameters" and select Go To Definition to see all the parameters.)

Note: fill in your correct service URL, user and password for the SQL database at the top of the file.

You will find detailed documentation of the Aria Document web service at MyVarian.com:

*   <span style="font-size: 7pt;">        </span> 100061926 Varian Aria Document Service Installation Instructions and Configuration Guide
*   <span style="font-size: 7pt;">        </span> 100061927 Document Service User Guide