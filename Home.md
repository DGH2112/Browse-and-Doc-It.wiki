<h2>Overview</h2>

![](https://github.com/DGH2112/Browse-and-Doc-It/blob/Development/Images/BADIModuleExplorer.png)

This Embarcadero RAD Studio IDE plug-in allows you to document and browse your code from within the IDE.

The supported IDEs are as follows:

<ul>
  <li>Embarcadero RAD Studio XE4;</li>
  <li>Embarcadero RAD Studio XE5;</li>
   <li>Embarcadero RAD Studio XE6;</li>
   <li>Embarcadero RAD Studio XE7;</li>
   <li>Embarcadero RAD Studio XE8;</li>
   <li>Embarcadero RAD Studio 10 Seattle;</li>
   <li>Embarcadero RAD Studio 10.1 Berlin;</li>
   <li>Embarcadero RAD Studio 10.2 Tokyo;</li>
   <li>Embarcadero RAD Studio 10.3 Rio;</li>
   <li>Embarcadero RAD Studio 10.4 Sydney;</li>
   <li>Embarcadero RAD Studio 11.0 Alexandria.</li>
</ul>

Please refer to the article <a href="https://www.davidghoyle.co.uk/WordPress/?p=1232">Compiling and installing my experts and wizards...</a> for instructions on how to compile the code for the missing IDEs (you will need the <code>VirtualTreeView</code> components to compile this yourselves).

<h2>What's New</h2>

<h3>Version 1.4a</h3>

<ul>
  <li>Fixed issues with backwards compatibility from RS 11.0 backwards due to new <code>TFrame</code> property <code>PixlesPerInch</code>.</li>
</ul>

<h3>Version 1.4</h3>

<ul>
  <li>Updated for RAD Studio 11.0;</li>
  <li>Browse and Doc It will not auto-update the date and version number in the module's header comment when the file is saved;</li>
  <li>Added the ability to spell check resource string, constants and comments (including literals in the DFM files);</li>
  <li>Numerous bug fixes (see the GitHub commit history).</li>
</ul>

<h3>Version 1.3 Beta</h3>

<ul>
  <li>Module Metrics - The following metrics are available: Long Method, Long Parameter List, Long Variable List, Nested IF Depot, Method Cyclometric Complexity and Method Toxicity. These can appear in the Module Explorer but are also available in an Editor Sub View for each module or an Editor View for the whole project;</li>
  <li>Module Checks - The following checks are available: Hard-Coded Integers, Hard Coded Numbers, Hard-Coded Strings, Unsorted Method, Use of WITH Statement, Use of GOTO statement, Empty EXCEPT Block, Empty FINALLY Block, Exception Eating, Empty THEN Block, Empty ELSE Block, Empty CASE Block, Empty FOR Block, Empty WHILE Block, Empty REPEAT Block, Empty BEGIN END Block, Empty Initialization Block, Empty Finalization Block, Empty Method and Missing CONST in Method Parameter. These can appear in the Module Explorer but are also available in an Editor Sub View for each module or an Editor View for the whole project;</li>
  <li>Colour support for Special Tags - These can now be coloured to make them stand out in the Module Explorer;</li>
  <li>Unicode Support - Fixed an issue with converting the editor code to Unicode;</li>
  <li>Some 10.2/10.3 theming support has been added however the IDE.</li>
</ul>

<h3>Version 1.2</h3>

<ul>
  <li>Updated the Special Tags to allow each to be configured as a fixed font and and have optional Syntax highlighting - these are reflected in the Module Explorer and hint windows;</li>
  <li>Update the Errors, warnings, Hints and Documentation Conflicts to be optionally Syntax highlighted.</li>
</ul>

<h3>Version 1.1</h3>

<ul>
  <li>Update the Object Pascal parser to handle Generics, Anonymous Methods and Attributes;</li>
  <li>Added the ability to filter the Module Explorer (just focus it and type a regular expression);</li>
  <li>Added the ability to customise the plug-ins short-cuts;</li>
  <li>Added the ability to customise the file extensions which are associated with the various parsers (BNF, DFM, OP, XML and INI).</li>
</ul>

<h2>Installation</h2>

Browse And Doc It is design to be loaded as a DLL expert. You can use GExperts' (<a href="https://www.gexperts.org/">https://www.gexperts.org/</a>) Experts Manager to do this, my <a href="https://www.davidghoyle.co.uk/WordPress/?page_id=1361">Multi-IDE Expert Manager</a> or follow the instructions below:

<ul>
  <li>From the Start menu select Run;</li>
  <li>Enter <code>regedit</code> and press &lt;Enter&gt;;</li>
  <li>Browse to the key <code>HKCU\Software\Embarcadero\BDS\22.0\</code> (change the path number for your IDE);</li>
  <li>If there is no key called <code>Experts</code> then you will need to create one;</li>
  <li>Under <code>Experts</code> create a new string as follows:
  <ul>
    <li><code>Key</code> = <code>BrowseAndDocItRS110</code>;</li>
    <li><code>Value</code> = <code>Drive:\Path\BrowseAndDocItRS110.DLL</code>.</li>
  </ul>
  </li>
</ul>

On reloading the IDE the IDE Experts should appear in the IDE.

For more information on installing this expert please refer to my post <a href="https://www.davidghoyle.co.uk/WordPress/?p=1232">Compiling and Installing my experts and wizards...</a>.

<h2>Browse And Doc It Help</h2>

This help file contains information about what's on the screen in Browse And Doc It, what is displayed in the HTML documentation and how to use this tool. See the section on Browse And Doc It Comment Format below for information on the layout of the comment blocks and the tags that can be used.

<h3>Module Explorer</h3>

The module explorer allows you to browser your currently open-source code via a tree representation of the declarations. This browser also shows you any errors, warnings, hints and documentation conflicts that should be resolved. These conflicts can be switched on and off in the options. Also various tags can be summarised and displayed in the tree view - these can also be configured in the options.

The tree view can be customised to display syntax highlighted information. This can be switched on in the options - it is off by default.

Selecting a declaration in the browser will take you to the location in the source code. Pressing the <strong>&lt;Enter&gt;</strong> in the browser will focus the source code editor and <strong>Ctrl+Shift+Enter+&lt;Enter&gt;</strong> from the code editor will focus the browser.

Additionally, pressing <strong>&lt;Enter&gt;</strong> with any of the key modifiers <em>Shift</em>, <em>Ctrl</em> or <em>Alt</em> will bring the selected declaration in the browser into focus in the editor but the browser will still remain the focused control.

If there are any special tags in a declaration comment or within the implementation of a method then these tags will be displayed at the top of the tree view. Selecting a tag will take you to its location.

Any comments associated with a declaration or tag in the code can be shown in a popup hint window which can be configurable to be shown from the options dialogue.

At the top of the module explorer is a small toolbar which allows you to switch on and off the scope of items to be displayed in the treeview. The icons are as follows:

<table class="Commands" border="1">
  <tbody>
  <tr>
    <th>Icon</th>
    <th>Description</th>
  </tr>
  <tr>
    <td>![](https://github.com/DGH2112/Browse-and-Doc-It/blob/Development/Images/Local.gif)</td>
    <td>Show or hide local elements.</td>
  </tr>
  <tr>
    <td>![](https://github.com/DGH2112/Browse-and-Doc-It/blob/Development/Images/Private.gif)</td>
    <td>Show or hide private elements.</td>
  </tr>
  <tr>
    <td>![](https://github.com/DGH2112/Browse-and-Doc-It/blob/Development/Images/Protected.gif)</td>
    <td>Show or hide protected elements.</td>
  </tr>
  <tr>
    <td>![](https://github.com/DGH2112/Browse-and-Doc-It/blob/Development/Images/Public.gif)</td>
    <td>Show or hide public elements.</td>
  </tr>
  <tr>
    <td>![](https://github.com/DGH2112/Browse-and-Doc-It/blob/Development/Images/Published.gif)</td>
    <td>Show or hide published elements.</td>
  </tr>
  <tr>
    <td>![](https://github.com/DGH2112/Browse-and-Doc-It/blob/Development/Images/Syntax.gif)</td>
    <td>Enabled or disable the syntax highlighting.</td>
  </tr>
  <tr>
    <td>![](https://github.com/DGH2112/Browse-and-Doc-It/blob/Development/Images/CommentHints.gif)</td>
    <td>Enabled or diable showing the display of hint windows.</td>
  </tr>
  <tr>
    <td>![](https://github.com/DGH2112/Browse-and-Doc-It/blob/Development/Images/Conflicts.gif)</td>
    <td>Show or hide documentation conflicts.</td>
  </tr>
  <tr>
    <td>![](https://github.com/DGH2112/Browse-and-Doc-It/blob/Development/Images/Errors.gif)</td>
    <td>Show or hide errors.</td>
  </tr>
  <tr>
    <td>![](https://github.com/DGH2112/Browse-and-Doc-It/blob/Development/Images/Warnings.gif)</td>
    <td>Show or hide warnings.</td>
  </tr>
  <tr>
    <td>![](https://github.com/DGH2112/Browse-and-Doc-It/blob/Development/Images/Hints.gif)</td>
    <td>Show or hide hints.</td>
  </tr>
  <tr>
    <td>![](https://github.com/DGH2112/Browse-and-Doc-It/blob/Development/Images/Methods.gif)</td>
    <td>Show or hide methods.</td>
  </tr>
  <tr>
    <td>![](https://github.com/DGH2112/Browse-and-Doc-It/blob/Development/Images/Properties.gif)</td>
    <td>Show or hide properties.</td>
  </tr>
  <tr>
    <td>![](https://github.com/DGH2112/Browse-and-Doc-It/blob/Development/Images/Constants.gif)</td>
    <td>Show or hide constants.</td>
  </tr>
  <tr>
    <td>![](https://github.com/DGH2112/Browse-and-Doc-It/blob/Development/Images/Variables.gif)</td>
    <td>Show or hide variables.</td>
  </tr>
  <tr>
    <td>![](https://github.com/DGH2112/Browse-and-Doc-It/blob/Development/Images/Types.gif)</td>
    <td>Show or hide types.</td>
  </tr>
  </tbody>
</table>

Finally the browse allows the contents to be filtered. To filter the contents, make the browser have focus and type a regular expression as a search criteria.

<h3>Insert Method Comment</h3>

This option inserts a comment based on the preceding method declaration relative to the current cursor position. It will automatically list all parameters and returns values. If the method name matches a method description in the options dialogue, that description will be entered in the comment automatically.

If in the options you have pre and post condition checking enabled for methods then you will have to add a pre-condition and a post-condition.

If you try and add a method comment to an existing method with a comment, Browse And Doc It will prompt you if you would like to update the existing comment. All descriptions and tags are retained from the existing comment.

This can be invokes using the keyboard stroke <strong>Ctrl+Shift+Alt+M</strong>.

![](https://github.com/DGH2112/Browse-and-Doc-It/blob/Development/Images/methodcomment.gif)

Please note that in this example we are using pascal. Browse and Doc It will create comments appropriate to the language you are using if there is a supporting parser. See below for the parsers that are currently available.


<h3>Insert Property Comment</h3>

This option inserts a comment based on the preceding property declaration relative to the current cursor position. It will automatically list all parameters and returns values.

If in the option you have pre and post condition checking enabled for properties then you will have to add a pre-condition and a post-condition.

If you try and add a property comment to an existing property with a comment, Browse And Doc It will prompt you if you would like to update the existing comment. All descriptions and tags are retained from the existing comment.

This can be invokes using the keyboard stroke <strong>Ctrl+Shift+Alt+P</strong>

![](https://github.com/DGH2112/Browse-and-Doc-It/blob/Development/Images/propertycomment.gif)

Like with methods, please note that in this example we are using pascal. Browse and Doc It will create comments appropriate to the language you are using if there is a supporting parser. See below for the parsers that are currently available.

<h3>Insert Comment Block</h3>

This options inserts a block pascal comment. This is useful for module comments where you wish to describe a large amount of information.

This can be invokes using the keyboard stroke <strong>Ctrl+Shift+Alt+B</strong>.

![](https://github.com/DGH2112/Browse-and-Doc-It/blob/Development/Images/blockcomment.gif)

Like with methods, please note that in this example we are using pascal. Browse and Doc It will create comments appropriate to the language you are using if there is a supporting parser. See below for the parsers that are currently available.

<h3>Insert Line Comment</h3>

This options inserts a line pascal doc comment. This is useful for short comments for the likes of variables, types and classes.

This can be invokes using the keyboard stroke <strong>Ctrl+Shift+Alt+L</strong>.

![](https://github.com/DGH2112/Browse-and-Doc-It/blob/Development/Images/linecomment.gif)

Like with methods, please note that in this example we are using pascal. Browse and Doc It will create comments appropriate to the language you are using if there is a supporting parser. See below for the parsers that are currently available.

<h3>Insert InSitu Comment</h3>

This is most useful for very small comments, say within a uses clause to note why you are using a unit.

This can be invokes using the keyboard stroke <strong>Ctrl+Shift+Alt+I</strong>.

![](https://github.com/DGH2112/Browse-and-Doc-It/blob/Development/Images/insitucomment.jpg)

Like with methods, please note that in this example we are using pascal. Browse and Doc It will create comments appropriate to the language you are using if there is a supporting parser. See below for the parsers that are currently available.

<h3>DUnit</h3>

This allows you to create DUnit projects and module or add to tests to an existing DUnit project and module for public and published class methods and properties. There are a few options in the dialogue as follows:
<ul>
  <li><strong>DUnit Project</strong>: Here you can select the name for a new DUnit project or select from the drop-down list of existing DUnit projects in the project group.</li>
  <li><strong>DUnit Unit</strong>: Here you can select the name for a new DUnit unit or select from the drop-down list of existing DUnit units in the previously selected existing project.</li>
  <li><strong>Base Class</strong>: Here you can specify the base class for the test classes.</li>
  <li><strong>TestSuite Name</strong>: Here you can specify a name for the test suite so as to group your tests into logical units.</li>
</ul>

Finally just select the methods and / or properties of the classes you wish to create tests for and the units and projects files where necessary will be created or added to. Note: you can added new classes to both exist units and also extend existing class test with new methods. If you wish to create a second or third test for the same method, clashing names will be appended with a number in order to keep the new methods or properties unique.

![](https://github.com/DGH2112/Browse-and-Doc-It/blob/Development/Images/BADIDUnit.png)

NOTE: At the moment only Object Pascal code can be used to generate DUnit tests.

<h3>Profiling</h3>

This dialogue allows you to insert into the methods of your code instrumentation profiling code at the start and end of each selected procedure. It also allow you to remove the instrumentation once you are finished.

It was design around the Profiler.pas module that can be found in the <a href="https://www.davidghoyle.co.uk/WordPress/?page_id=1087">Profile Viewer</a>.

The code to be inserted should be typed into the area at the bottom of the dialogue and needs to contain the following 2 macros that get expanded for each method:

<ul>
  <li><strong>$METHODNAME$</strong>: This macro is replaced by the class and method name of the specific method;</li>
  <li><strong>$METHODCODE$</strong>: This is the position in the profiling code where the body of the method should appear.</li>
</ul>

A prerequisite is that the BEGIN and END of the method should be on their own lines without any other statements.

![](https://github.com/DGH2112/Browse-and-Doc-It/blob/Development/Images/BADIProfiling.png)

The following listing of code shows the results of the above application of the profiling code.

![](https://github.com/DGH2112/Browse-and-Doc-It/blob/Development/Images/browseanddocitprofilingcode.gif)

The Profiler.pas module is fairly basic in its functionality. Once your project includes the module and the <code>PROFILECODE</code> compiler definition is created, then where the profiling code is inserted in a method, these calls will be logged. On closing the application, the <code>applicationname.profile</code> file will be written which can be viewed with the above mentioned <a href="https://www.davidghoyle.co.uk/WordPress/?page_id=1087">Profile Viewer</a>.

It should also be noted that the type of instrumentation profiling DOES have a performance impact on your application. You do not need to remove the profiling code from the application for release, just remove the <code>PROFILECODE</code> compiler definition from the project and re-build ALL units in your project.

<h3>Documentation</h3>

This option allows you to generate documentation from you code project. At the moment only HTML documentation can be generated but hopefully in the not to distant future I will implement RFT, Win32 Help and HTML Help documentation engines.

There are some options at the bottom of the documentation dialogue which allow you to determines the scope of the elements which are output into the documentation.

The documentation for a project is output to a directory called <strong>Documentation</strong> off the folder containing the project file. In that directory is another sub-directory called <strong>HTML</strong> in which the HTML documentation is output.

At the end of the documentation generation process the HTML summary is opened in your default browser.

The layout and style of the HTML documentation can be altered by changing the 2 style sheets in the <strong>Styles</strong> directory off the location of the Browse and Doc It DLL/BPL. These are always copied to the destination documentation directories. They do not exists until after the first time you attempt to generate documentation.

![](https://github.com/DGH2112/Browse-and-Doc-It/blob/Development/Images/browseanddocitdocumentation.gif)

<h3>Options</h3>

The options for Browse and Doc It has grown since Pascal Doc and are now broken down into the following sections:

![](https://github.com/DGH2112/Browse-and-Doc-It/blob/Development/Images/BADIOptions.png)

<h4>General Options</h4>

There are eight pages of options for Browse and Doc It as follows:

The general option for Browse and Doc It are as follows (and are now categories):

<h5>General</h5>

<table class="Commands" border="1">
  <tbody>
    <tr>
      <th>Options</th>
      <th>Description</th>
    </tr>
    <tr>
      <td>Draw Syntax Highlighted Module Explorer</td>
      <td>Enabled or disables the syntax highlighting of the module explorer tree view.</td>
    </tr>
    <tr>
      <td>Show comments in the hints</td>
      <td>Enabled or disables the display of hint windows showing the comments associated with the element in the tree view the mouse is over.</td>
    </tr>
  </tbody>
</table>

<h5>Errors, Warnings, Hints and Conflicts</h5>

<table class="Commands" border="1">
  <tbody>
    <tr>
      <th>Options</th>
      <th>Description</th>
    </tr>
    <tr>
      <td>Show Module Errors</td>
      <td>Hides or shows the errors found in the code currently being browsed.</td>
     </tr>
     <tr>
       <td>Show Module Warnings</td>
       <td>Hides or shows the warnings found in the code currently being browsed.</td>
     </tr>
     <tr>
       <td>Show Module Hints</td>
       <td>Hides or shows the hints found in the code currently being browsed.</td>
     </tr>
     <tr>
       <td>Show Documentation Conflicts</td>
       <td>Hides or shows the documentation conflicts found in the code currently being browsed.</td>
     </tr>
     <tr>
       <td>Syntax Highlight Module Errors</td>
       <td>Enables or disables syntax highlighting of the module errors.</td>
     </tr>
     <tr>
       <td>Syntax Highlight Module Warnings</td>
       <td>Enables or disables syntax highlighting of the module warnings.</td>
     </tr>
     <tr>
       <td>Syntax Highlight Module Hints</td>
       <td>Enables or disables syntax highlighting of the module hints.</td>
     </tr>
     <tr>
       <td>Syntax Highlight Documentation Conflicts</td>
       <td>Enables or disables syntax highlighting of the module document conflicts.</td>
     </tr>
  </tbody>
</table>

<h5>Types</h5>

<table class="Commands" border="1">
  <tbody>
    <tr>
      <th>Options</th>
      <th>Description</th>
    </tr>
    <tr>
      <td>Show Undocumented Types</td>
      <td>Hide or shows a list of undocumented types found in the code being browsed.</td>
    </tr>
    <tr>
      <td>Show Undocumented Records</td>
      <td>Hide or shows a list of undocumented records found in the code being browsed.</td>
    </tr>
    <tr>
      <td>Show Undocumented Objects</td>
      <td>Hide or shows a list of undocumented objects found in the code being browsed.</td>
    </tr>
    <tr>
      <td>Show Undocumented Classes</td>
      <td>Hide or shows a list of undocumented classes found in the code being browsed.</td>
    </tr>
    <tr>
      <td>Show Undocumented Interfaces</td>
      <td>Hide or shows a list of undocumented interfaces found in the code being browsed.</td>
    </tr>
    <tr>
      <td>Show Undocumented Variables</td>
      <td>Hide or shows a list of undocumented variables found in the code being browsed.</td>
    </tr>
    <tr>
      <td>Show Undocumented Constants</td>
      <td>Hide or shows a list of undocumented constants found in the code being browsed.</td>
    </tr>
    <tr>
      <td>Show Undocumented Fields</td>
      <td>Hide or shows a list of undocumented fields found in the code being browsed.</td>
    </tr>
    <tr>
      <td>Show Undocumented Class Types, Vars and Consts</td>
      <td>Hide or shows a list of undocumented class types, variables and constants found in the code being browsed.</td>
    </tr>
  </tbody>
</table>

<h5>Module</h5>

<table class="Commands" border="1">
  <tbody>
    <tr>
      <th>Options</th>
      <th>Description</th>
    </tr>
    <tr>
      <td>Show Undocumented Module</td>
      <td>Hide or show whether there is a missing module documentation comment.</td>
    </tr>
    <tr>
      <td>Show Missing Module Date</td>
      <td>Hide or show whether there is a missing module documentation date tag.</td>
    </tr>
    <tr>
      <td>Show Check Module Date</td>
      <td>Hide or show whether there is a invalid or incorrect module documentation date tag.</td>
    </tr>
    <tr>
      <td>Show Missing Module Version</td>
      <td>Hide or show whether there is a missing module documentation version tag.</td>
    </tr>
    <tr>
      <td>Show Missing Module Author</td>
      <td>Hide or show whether there is a missing module documentation author tag.</td>
    </tr>
  </tbody>
</table>

<h5>Methods</h5>

<table class="Commands" border="1">
  <tbody>
    <tr>
      <th>Options</th>
      <th>Description</th>
    </tr>
    <tr>
      <td>Show Missing Method Documentation</td>
      <td>Hide or show all documentation conflicts associated with methods.</td>
    </tr>
    <tr>
      <td>Show Missing Method Documentation Description</td>
      <td>Hide or show missing method documentation conflicts.</td>
    </tr>
    <tr>
      <td>Show Different Method Parameter Count</td>
      <td>Hide or show documentation conflicts where the number of comment parameters is different from the associated method.</td>
    </tr>
    <tr>
      <td>Show Undocumented Method Parameters</td>
      <td>Hide or show documentation conflicts where there are missing parameters in the comment.</td>
    </tr>
    <tr>
      <td>Show Incorrect Method Parameter Type</td>
      <td>Hide or show documentation conflicts where the type of comment parameters is different from the associated method.</td>
    </tr>
    <tr>
      <td>Show Undocumented Method Return</td>
      <td>Hide or show documentation conflicts where the comment return is missing.</td>
    </tr>
    <tr>
      <td>Show Incorrect Method Return Type</td>
      <td>Hide or show documentation conflicts where the type of comment return is different from the associated method.</td>
    </tr>
    <tr>
      <td>Show Missing Method Pre-Conditions</td>
      <td>Hide or show documentation conflicts related to missing precondition documentation tags.</td>
    </tr>
    <tr>
      <td>Show Missing Method Post-Conditions</td>
      <td>Hide or show documentation conflicts related to missing postcondition documentation tags.</td>
    </tr>
  </tbody>
</table>

<h5>Properties</h5>

<table class="Commands" border="1">
  <tbody>
    <tr>
      <th>Options</th>
      <th>Description</th>
    </tr>
    <tr>
      <td>Show Missing Property Documentation</td>
      <td>Hide or show all documentation conflicts associated with properties.</td>
    </tr>
    <tr>
      <td>Show Missing Property Documentation Description</td>
      <td>Hide or show missing property documentation conflicts.</td>
    </tr>
    <tr>
      <td>Show Different Property Parameter Count</td>
      <td>Hide or show documentation conflicts where the number of comment parameters is different from the associated property.</td>
    </tr>
    <tr>
      <td>Show Undocumented Property Parameter</td>
      <td>Hide or show documentation conflicts where there are missing parameters in the comment.</td>
    </tr>
    <tr>
      <td>Show Incorrect Property Parameter Type</td>
      <td>Hide or show documentation conflicts where the type of comment parameters is different from the associated property.</td>
    </tr>
    <tr>
      <td>Show Undocumented Property Return Type</td>
      <td>Hide or show documentation conflicts where the comment return is missing.</td>
    </tr>
    <tr>
      <td>Show Incorrect Property Return Type</td>
      <td>Hide or show documentation conflicts where the type of comment return is different from the associated property.</td>
    </tr>
    <tr>
      <td>Show Missing Property Pre-Conditions</td>
      <td>Hide or show documentation conflicts related to missing precondition documentation tags.</td>
    </tr>
    <tr>
      <td>Show Missing Property Post-Conditions</td>
      <td>Hide or show documentation conflicts related to missing postcondition documentation tags.</td>
    </tr>
  </tbody>
</table>

<h5>Initialization / |Finalization</h5>

<table class="Commands" border="1">
  <tbody>
    <tr>
      <th>Options</th>
      <th>Description</th>
    </tr>
    <tr>
      <td>Show Missing Initialization Comments</td>
      <td>Hide or show documentation conflicts related to missing initialization comments.</td>
    </tr>
    <tr>
      <td>Show Missing Finalization Comments</td>
      <td>Hide or show documentation conflicts related to missing finalization comments.</td>
    </tr>
  </tbody>
</table>

<h5>Miscellaneous</h5>

<table class="Commands" border="1">
  <tbody>
    <tr>
      <th>Options</th>
      <th>Description</th>
    </tr>
    <tr>
      <td>Show the origin method of the Parser error</td>
      <td>Hide or show the source parser method of the errors, warnings and hints in the module explorer. These are shown in square brackets at the end of the message.</td>
    </tr>
    <tr>
      <td>Show all unreferenced symbols</td>
      <td>If the parser provide this information, all unreferenced symbols local and private symbols in the code are show as hints.</td>
    </tr>
    <tr>
      <td>Show performance counters in the status bar of the module explorer</td>
      <td>Hide or show the performance counters for the various stages of the parsing process in the module explorer status bar. This is a debugging option.</td>
    </tr>
    <tr>
      <td>Show performance counters in the documentation summary</td>
      <td>Hide or show the performance counters for the various stages of the parsing process in the documentation summary table. This is a debugging option.</td>
    </tr>
    <tr>
      <td>Strict evaluation of constant expressions</td>
      <td>This options when enabled will try to evaluate constant expressions strictly according to the types provided. This may show errors when different types are combined in the expression, so you may need to switch this option off for you coding style.</td>
    </tr>
    <tr>
      <td>Show missing VB/VBA exception warnings</td>
      <td>Hide of show warnings related to exception handling in Visual basic files. This is only of use if you use my Exception framework for VB/VBA. See the VB Parsing information below for more information on this framework.</td>
    </tr>
    <tr>
      <td>Add Pre and Post Conditions to Comments</td>
      <td>Enables ot disable the creation of pre and post tags in method and property comments when the are created by the IDE.</td>
    </tr>
  </tbody>
</table>

The refresh interval is the interval in milliseconds from the last edit or cursor movement after which the module explorer is refreshed.

![](https://github.com/DGH2112/Browse-and-Doc-It/blob/Development/Images/BADIGeneralOptions.png)

<h4>Special Tags</h4>

The special tag are tags which can be displayed in the documentation and module explorer. If you wish to create your own then add them to the list.

Note: there is another specialised tag <code>@stopdocumentation</code> which if found in the module header comment will stop the documentation of all further conflict information. Additionally, If it is found in the method or property comment no documentation conflict checking will be undertaken for that method or property.

<!-- GOT HERE EDITING... -->

There are 3 options for each tag the determine their behaviour in the system as follows:

<table class="Commands" border="1">
<tbody>
<tr>
<th>Option</th>
<th>Description</th>
</tr>
<tr>
<td>Tree</td>
<td>This means that any of these tags found will be displayed in the module browser under a new heading based on Tag Name.</td>
</tr>
<tr>
<td>Expand</td>
<td>This means that this branch of the module explorer is always expand to display the item underneath.</td>
</tr>
<tr>
<td>Docs</td>
<td>This means that this tag will be output to the documentation.</td>
</tr>
<tr>
<td>Fixed</td>
<td>This means that this tag will use a fixed font (see Module Explorer options) to render the tag information in the tree.</td>
</tr>
<tr>
<td>Syntax</td>
<td>This means that this tag will use syntax highlighting (see Module Explorer options) to render the tag information in the tree.</td>
</tr>
</tbody>
</table>
<a href="https://www.davidghoyle.co.uk/WordPress/wp-content/uploads/2016/02/BADISpecialTags-1.png"><img class="alignnone size-full wp-image-1666" src="https://www.davidghoyle.co.uk/WordPress/wp-content/uploads/2016/02/BADISpecialTags-1.png" alt="" width="771" height="705" /></a>

</div>
<h4>Module Explorer</h4>
<div class="Indent">

These options allow you to configure the module browse to your liking. You can change the font name and size and determine the colours and styles of the syntax highlighted treeview. <em>Note: Not all the elements in the list are used by the parser for the treeview.</em>

Additionally, the syntax highlighter settings here are used in the documentation, including the tree background colour.

<a href="https://www.davidghoyle.co.uk/WordPress/wp-content/uploads/2016/02/BADIModuleExplorer-2.png"><img class="alignnone size-full wp-image-1667" src="https://www.davidghoyle.co.uk/WordPress/wp-content/uploads/2016/02/BADIModuleExplorer-2.png" alt="" width="771" height="705" /></a>

</div>
<h4>Code Browsing</h4>
<div class="Indent">

This option allows you to change the behaviour of the browser and editor interaction by specifying the position of the code and cursor when a node in the treeview is selected.

<a href="https://www.davidghoyle.co.uk/WordPress/wp-content/uploads/2016/02/BADICodeBrowsing.png"><img class="alignnone size-full wp-image-1629" src="https://www.davidghoyle.co.uk/WordPress/wp-content/uploads/2016/02/BADICodeBrowsing.png" alt="" width="861" height="705" /></a>

</div>
<h4>Exclude Doc Files</h4>
<div class="Indent">

This is a simple list of path/filename patterns which should they exist in the files path and /or name (in both browsing and documenting) will cause Browse and Doc It not to display documentation conflicts should there be any found. This is useful for libraries of other peoples code you don't wish to document. The pattern match use only a single character asterisk (*) to match one or more characters similar to DOS filename wildcards.

<a href="https://www.davidghoyle.co.uk/WordPress/wp-content/uploads/2016/02/BADIExcludedDocuments.png"><img class="alignnone size-full wp-image-1631" src="https://www.davidghoyle.co.uk/WordPress/wp-content/uploads/2016/02/BADIExcludedDocuments.png" alt="" width="861" height="705" /></a>

</div>
<h4>Method Descriptions</h4>
<div class="Indent">

This is a list of pattens which are checked against method names and if the pattern matches, the description is automatically inserted for the method comment with the cursor being placed at the cursor marker position (a pipe sign).

<a href="https://www.davidghoyle.co.uk/WordPress/wp-content/uploads/2016/02/BADIMethodDescriptions.png"><img class="alignnone size-full wp-image-1633" src="https://www.davidghoyle.co.uk/WordPress/wp-content/uploads/2016/02/BADIMethodDescriptions.png" alt="" width="861" height="705" /></a>

</div>
<h4>Menu Shortcuts</h4>
<div class="Indent">

Here you can modify the keyboard shortcuts for the Browse and Doc It menu items.

<a href="https://www.davidghoyle.co.uk/WordPress/wp-content/uploads/2016/02/BADIActionShortcuts.png"><img class="alignnone size-full wp-image-1628" src="https://www.davidghoyle.co.uk/WordPress/wp-content/uploads/2016/02/BADIActionShortcuts.png" alt="" width="861" height="705" /></a>

</div>
<h4>Module Extensions</h4>
<div class="Indent">

This page of the options allows you to configure which modules file extensions are associated with the parsers and displayed in the module explorer.

<a href="https://www.davidghoyle.co.uk/WordPress/wp-content/uploads/2016/02/BADIModuleExtensions.png"><img class="alignnone size-full wp-image-1635" src="https://www.davidghoyle.co.uk/WordPress/wp-content/uploads/2016/02/BADIModuleExtensions.png" alt="" width="861" height="705" /></a>

</div>
</div>
<h3>Pascal Doc Comment Format</h3>
<div class="Indent">

Browse and Doc It comments must start and end with the following character sequences respectively for the following code types:
<table class="Commands" border="1">
<tbody>
<tr>
<th>Code Type</th>
<th>Comment</th>
</tr>
<tr>
<td>Object Pascal</td>
<td>
<pre>(** Comment text... **)</pre>
or
<pre>{: Comment text... }</pre>
or
<pre>//: Comment text...</pre>
</td>
</tr>
<tr>
<td>Backus-Naur</td>
<td>
<pre>/** Comment text... **/</pre>
</td>
</tr>
<tr>
<td>Visual Basic</td>
<td>All comment lines must start with
<pre>': Comment text...</pre>
</td>
</tr>
</tbody>
</table>
As you can see these are extensions of the standard block comment in a similar manner to that used by JavaDoc. I'll admit that the idea for this came from using Java and JavaDoc so a lot of the ideas here are very similar.

Tags in Browse and Doc It are like those in JavaDoc but are in 3 categories. The first category are special tags that are summaries in groups - these have previously been described in the Options section above.

The second type of tag contains only the one tag in the following form: <strong>{@link HRef Label}</strong> where the label is optional. The tag can occur anywhere within the document comment and provides a hyperlink cross-reference mechanism.

The third type of tags are any single word starting with the @ character. These are just listed in the order they are found.

The documentation can support HTML tags which are passed through to the HTML documentation.

</div>
<h3>Parsers</h3>
<div class="Indent">

Browse and Doc Now supports parsers for the following code:
<ul>
 	<li>Object Pascal;</li>
 	<li>Borland/CodeGear DFM files (text only);</li>
 	<li>Backus-Naur Grammar;</li>
 	<li>XML;</li>
 	<li>Eidolon MAP Files;</li>
 	<li>Eidolon Schematic Diagram Files;</li>
 	<li>INI Files.</li>
</ul>
A number of the new parser (Backus-Naur and Eidolon MAP Files) have had IDE highlighter written for them as they do not exist in the IDE. Unfortunately, due to a bug (I believe) in the RAD Studio 2009 IDE, I haven't been able to code the automatic creation of an Editor Options for these highlighters so that they are simply just there for you if you open these types of files. In order for you to use these highlighters, you will need to manually create a new editor option set for code types with the appropriate extensions and assign the new highlighter to this set of options.

<em>You will find Backus-Naur grammar files (*.bnf) under the <code>\Documenation</code> of the source files which describe the grammar capabilities of these parsers.</em>
<h4>Object Pascal</h4>
<div class="Indent">

This highlighter is hooked to the file extensions <em>PAS</em>, <em>DPR</em> and <em>DPK</em>.

This parser has been updated to include most of the new language features from Delphi 2009 including however methods in records, generics and anonymous methods and attributes.

</div>
<h4>Borland/CodeGear DFM Files (text only)</h4>
<div class="Indent">

This highlighter is hooked to the file extension <em>DFM</em>. Note: this parser will only work with the text versions of the DFM files, you will need to convert older binary files to text if you wish to browse the DFM files.

</div>
<h4>Backus-Naur</h4>
<div class="Indent">

This highlighter is hooked to the file extension <em>BNF</em>.

I've constructed this grammar from information on Wikipedia. I deliberately chose to put the rule names in the HTML tag style element as this made the parsing easier. To understand the grammar required to write more Backus-Naur grammars please refer to the Backus-Naour Grammer.bnf file included in the source files.

This parser supports 2 additional tags in the module header as follows:
<table class="Commands" border="1">
<tbody>
<tr>
<th>Tag</th>
<th>Description</th>
</tr>
<tr>
<td>@usesemicolon</td>
<td>By default, the rules in this parser need to end with a line break. However, there are times when rules could do with being broken over separate lines (especially if they are complicated rules). In this case, this tag (with no extra information) will terminate the rules with a semi-colon</td>
</tr>
<tr>
<td>@goal</td>
<td>If your rules don't start with the rule &lt;Goal&gt;, then you can tell the parser to start at another named tag by using this tag followed by the name of the starting rule.</td>
</tr>
</tbody>
</table>
</div>
<h4>XML</h4>
<div class="Indent">

This highlighter is hooked to the file extensions <em>XML</em>, XSD, <em>HTML</em>, HTM and DTD.

<h4>Eidolon MAP Files</h4>

This highlighter is hooked to the file extension <em>map</em>.

This is a parser for the D'Sparil, Korax and Eidolon planning tool kits. This will not be useful until Eidolon is code.
