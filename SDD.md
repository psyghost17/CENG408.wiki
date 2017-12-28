<p>


<p align="center">
    <img
        width="150"
        height="150"
        src="http://i63.tinypic.com/123ry2b.jpg"
    />
</p>
<p align="center">
    <strong>ÇANKAYA UNIVERSITY</strong>
</p>
<p align="center">
    <strong>FACULTY OF ENGINEERING</strong>
</p>
<p align="center">
    <strong>COMPUTER ENGINEERING DEPARTMENT</strong>
</p>
<p align="center">
    <strong>Software Design Description</strong>
</p>
<p align="center">
    <strong>v1.5</strong>
</p>
<p align="center">
    <strong> </strong>
</p>
<p align="center">
    <strong> </strong>
</p>
<p align="center">
    <strong>CENG 408</strong>
</p>
<p align="center">
    <strong></strong>
</p>
<p align="center">
    Innovative System Design and Development II
</p>
<p align="center">
    <strong>Internship Management System</strong>
</p>
<p align="center">
    <strong></strong>
</p>
<p align="center">
    P201623<strong></strong>
</p>
<p align="center">
    <strong></strong>
</p>
<p align="center">
    <em>Akın Taşkın</em>
</p>
<p align="center">
    <em>201111047</em>
</p>
<p align="center">
    Advisor: <em>Assoc. Prof. Reza ZARE HASSANPOUR</em><em></em>
</p>

</p>

***

<p>
    <strong></strong>
</p>

<strong>
    <br clear="all"/>
</strong>
<p>
    <strong> </strong>
</p>
<p>
    <strong>Table of Contents</strong>
</p>
<p>
    <strong>
    1.
    Introduction....................................................................................................................................
    5
    </strong>
</p>
<p>
    &nbsp;&nbsp;1.1.
    Purpose.......................................................................................................................................
    5
</p>
<p>
    &nbsp;&nbsp;1.2. Scope of
    Project..........................................................................................................................
    5
</p>
<p>
    &nbsp;&nbsp;1.3.
    Definitions..................................................................................................................................
    5
</p>
<p>
    &nbsp;&nbsp;1.4. Overview of
    Document..............................................................................................................
    6
</p>
<p>
    <strong>
    2. Architectural Design........................................................................................................................
    6
    </strong>
</p>
<p>
    &nbsp;&nbsp;2.1. Web System Architectural....................................................................................................................
    6
</p>
<p>
    &nbsp;&nbsp;&nbsp;&nbsp;2.1.1. Login Page
    Case......................................................................................................................
    6
</p>
<p>
    &nbsp;&nbsp;&nbsp;&nbsp;2.1.2. Dashboard Page...................................................................................................
    8
</p>
<p>
    &nbsp;&nbsp;&nbsp;&nbsp;2.1.3. Register Page
    Case................................................................................................
    8
</p>
<p>
    &nbsp;&nbsp;&nbsp;&nbsp;2.1.4. Login Page..................................................................................................................
    8
</p>
<p>
    &nbsp;&nbsp;&nbsp;&nbsp;2.1.5. Main Page..................................................................................................
    9
</p>
<p>
    &nbsp;&nbsp;&nbsp;&nbsp;2.1.6. Company Page
    Specification......................................................................................................
    9
</p>
<p>
    &nbsp;&nbsp;&nbsp;&nbsp;2.1.7. Profile Page...................................................................................................
    9
</p>
<p>
    &nbsp;&nbsp;&nbsp;&nbsp;2.1.8. Interview Page........................................................................................
    10
</p>
<p>
    &nbsp;&nbsp;&nbsp;&nbsp;2.1.9. Check Interview Page........................................................................................
    11
</p>
<p>
    <strong>
    3. Database Design........................................................................................................................
    12
    </strong>
</p>
<p>
    &nbsp;&nbsp;3.1. Database Tables........................................................................................
    12
</p>
<p>
    &nbsp;&nbsp;&nbsp;&nbsp;3.1.1. Roles Tables........................................................................................
    12
</p>
<p>
    &nbsp;&nbsp;&nbsp;&nbsp;3.1.2. Role Users Tables........................................................................................
    12
</p>
<p>
    &nbsp;&nbsp;&nbsp;&nbsp;3.1.3. Users Type Tables........................................................................................
    12
</p>
<p>
    &nbsp;&nbsp;&nbsp;&nbsp;3.1.4. Users Tables........................................................................................
    12
</p>
<p>
    &nbsp;&nbsp;&nbsp;&nbsp;3.1.5. Categories Tables........................................................................................
    12
</p>
<p>
    &nbsp;&nbsp;&nbsp;&nbsp;3.1.6. Companies Tables........................................................................................
    13
</p>
<p>
    &nbsp;&nbsp;&nbsp;&nbsp;3.1.7. Interview Tables........................................................................................
    13
</p>
<p>
    &nbsp;&nbsp;3.2. Database Diagram........................................................................................
    14
</p>
<p><strong>
    4.
    Sequence Diagrams.....................................................................................................................................
    15
</strong>
<p>
    &nbsp;&nbsp;4.1. Login to Web Application........................................................................................
    15
</p>
<p>
    &nbsp;&nbsp;4.2. Add Company........................................................................................
    16
</p>
<p>
    &nbsp;&nbsp;4.3. Remove Company........................................................................................
    17
</p>
<p>
    &nbsp;&nbsp;4.4. Register to Web Application........................................................................................
    18
</p>
<p>
    &nbsp;&nbsp;4.5. Login to Web Application........................................................................................
    19
</p>
<p>
    &nbsp;&nbsp;4.6. Fill the Information........................................................................................
    20
</p>
<p>
    &nbsp;&nbsp;4.7. Search Company........................................................................................
    21
</p>
<p>
    &nbsp;&nbsp;4.8. Select Company........................................................................................
    22
</p>
<p>
    &nbsp;&nbsp;4.9. Interview........................................................................................
    23
</p>

<p align="center"><strong>2</strong></p>

***

<p>
    &nbsp;&nbsp;4.10. Check Interview........................................................................................
    24
</p>
<p>
    &nbsp;&nbsp;4.11. Send Feedback........................................................................................
    25
</p>
<p><strong>
    5.
    User Interface Design.....................................................................................................................................
    26
</strong>
</p>
<p>
    &nbsp;&nbsp;5.1. Overview of User Interface........................................................................................
    26
</p>
<p>
    &nbsp;&nbsp;5.2. Web Interface Object and Actions........................................................................................
    26
</p>
<p>
    &nbsp;&nbsp;&nbsp;&nbsp;5.2.1. Administrator Login Interface........................................................................................
    26
</p>
<p>
    &nbsp;&nbsp;&nbsp;&nbsp;5.2.2. Admin Dashboard Interface........................................................................................
    27
</p>
<p>
    &nbsp;&nbsp;&nbsp;&nbsp;5.2.3. Admin Add Company Interface........................................................................................
    28
</p>
<p>
    &nbsp;&nbsp;&nbsp;&nbsp;5.2.4. Admin Remove Company Interface........................................................................................
    29
</p>
<p>
    &nbsp;&nbsp;&nbsp;&nbsp;5.2.5. User Register Interface........................................................................................
    30
</p>
<p>
    &nbsp;&nbsp;&nbsp;&nbsp;5.2.6. User Login Interface........................................................................................
    31
</p>
<p>
    &nbsp;&nbsp;&nbsp;&nbsp;5.2.7. User Profile Interface........................................................................................
    32
</p>
<p>
    &nbsp;&nbsp;&nbsp;&nbsp;5.2.8. User Main Page Interface........................................................................................
    33
</p>
<p>
    &nbsp;&nbsp;&nbsp;&nbsp;5.2.9. User Search/Select Interface........................................................................................
    34
</p>
<p>
    &nbsp;&nbsp;&nbsp;&nbsp;5.2.10. Company Information Interface........................................................................................
    35
</p>
<p>
    &nbsp;&nbsp;&nbsp;&nbsp;5.2.11. User Interview Interface........................................................................................
    36
</p>
<p>
    &nbsp;&nbsp;&nbsp;&nbsp;5.2.12. Company Administrator Dashboard Interface........................................................................................
    37
</p>
<p>
    &nbsp;&nbsp;&nbsp;&nbsp;5.2.13. Company Administrator Check/Feedback Interface........................................................................................
    38
</p>
<p><strong>6. Test Plan, Test Design Specifications and Test Cases........................................................................................
    39</strong>
<p><strong>
    7.
    Conclusion.....................................................................................................................................
    65
</strong>
</p>
<p><strong>
    8.
    Acknowledgment.....................................................................................................................................
    65
</strong>
</p>

<p align="center"><strong>3</strong></p>

***

<p>    
    <strong>
    List of Figures
</strong>
</p>
<p>
    Figure 1: Databse Diagram...............................................................................................................
    14
</p>
<p>
    Figure 2: Login Web Application................................................................................................
    15
</p>
<p>
    Figure 3: Add Company....................................................................................................
    16
</p>
<p>
    Figure 4: Remove Company...............................................................................................................
    17
</p>
<p>
    Figure 5: Register to Web Application....................................................................................................................
    18
</p>
<p>
    Figure 6: Login to Web Application.................................................................................................................
    19
</p>
<p>
    Figure 7:
     Fill the Information.............................................................................................................................
    20
</p>
<p>
    Figure 8: Search Company.....................................................................................................................
    21
</p>
<p>
    Figure 9: Select
    Company..............................................................................................................
    22
</p>
<p>
    Figure 10: Interview................................................................................................................
    23
</p>
<p>
    Figure 11: Check Interview..................................................................................................................
    24
</p>
<p>
    Figure 12: Send Feedback..................................................................................................................
    25
</p>
<p>
    Figure 13: Admin Login Interface..................................................................................................................
    26
</p>
<p>
    Figure 14: Admin Dashboard Interface.................................................................................................................
    27
</p>
<p>
    Figure 15: Admin Add Company Interface..................................................................................................................
    28
</p>
<p>
    Figure 16: Admin Remove Company Interface..................................................................................................................
    29
</p>
<p>
    Figure 17: User Register Interface..................................................................................................................
    30
</p>
<p>
    Figure 18: User Login Interface..................................................................................................................
    31
</p>
<p>
    Figure 19: User Profile Interface..................................................................................................................
    32
</p>
<p>
    Figure 20: User Main Interface..................................................................................................................
    33
</p>
<p>
    Figure 21: User Search/Select Interface..................................................................................................................
    34
</p>
<p>
    Figure 22: Company Information Interface..................................................................................................................
    35
</p>
<p>
    Figure 23: User Interview Interface..................................................................................................................
    36
</p>
<p>
    Figure 24: Company Administrator Interface..................................................................................................................
    37
</p>
<p>
    Figure 25: Company Administrator Check/Feedback Interface..................................................................................................................
    38
</p>
<p align="center"><strong>4</strong></p>

***

<p>
    <strong>1. </strong>
    <strong>Introduction</strong>
</p>
<p>
    <strong> </strong>
</p>
<p>
    <strong>&nbsp;1.1. </strong>
    <strong> Purpose</strong>
</p>
<p>
    <strong> </strong>
</p>
<p>
    &nbsp;&nbsp;This statement is targeting to explain the design of the Internship
    Management System. This statement will also explain how users will use the
    web application while providing information about the design software.
    System architecture, database system information and user interface will be
    explained.
</p>
<p>
    <strong>&nbsp;1.2. </strong>
    <strong>Scope of Project</strong>
</p>
<p>
    <strong> </strong>
</p>
<p>
    <strong> </strong>
    &nbsp;&nbsp;The web application that called “Internship Management System” will work on
    web platform. This application targets to develop a user-friendly web-based
    system to match students with companies according to theoretical skills of
    students and request of organizations. The companies can arrange online
    interview to test students that the system matches. The system will collect
    feedbacks from both students and companies for maintenance.
</p>
<p>
    <strong>&nbsp;1.3. </strong>
    <strong>Definitions</strong>
</p>
<p>
    <strong> </strong>
</p>
<p align="center">
<table border="1" cellspacing="0" cellpadding="0">
    <tbody>
        <tr>
            <td width="282" valign="top">
                <p align="center">
                    <strong>TERM</strong>
                </p>
            </td>
            <td width="284" valign="top">
                <p align="center">
                    <strong>DEFINITION</strong>
                </p>
            </td>
        </tr>
        <tr>
            <td width="282" valign="top">
                <p align="center">
                    System User
                </p>
            </td>
            <td width="284" valign="top">
                <p>
                    The person who can make only certain checks in the system
                    like choosing student.
                </p>
            </td>
        </tr>
        <tr>
            <td width="282" valign="top">
                <p align="center">
                    System Administrator
                </p>
            </td>
            <td width="284" valign="top">
                <p>
                    The person who maintain order of system like add/drop
                    companies, students, changing user information and company
                    name.
                </p>
            </td>
        </tr>
        <tr>
            <td width="282" valign="top">
                <p align="center">
                    Company Administrator
                </p>
            </td>
            <td width="284" valign="top">
                <p>
                    The person who can make only certain checks the student’s
                    interview reports or test cases.
                </p>
            </td>
        </tr>
        <tr>
            <td width="282" valign="top">
                <p align="center">
                    Database
                </p>
            </td>
            <td width="284" valign="top">
                <p>
                    An organized collection of data.
                </p>
            </td>
        </tr>
        <tr>
            <td width="282" valign="top">
                <p align="center">
                    Student
                </p>
            </td>
            <td width="284" valign="top">
                <p>
                    User type.
                </p>
            </td>
        </tr>
        <tr>
            <td width="282" valign="top">
                <p align="center">
                    Dashboard
                </p>
            </td>
            <td width="284" valign="top">
                <p>
                    An admin interface that ensures managers with an overview
                    of the task, also used to refer to any control panel
                    application.
                </p>
            </td>
        </tr>
    </tbody>
</table>
</p>
<p>
    <strong> </strong>
</p>

<p align="center"><strong>5</strong></p>

***

<p>
    <strong>&nbsp;1.4. </strong>
    <strong>Overview of Document</strong>
</p>
<p>
    <strong> </strong>
</p>
<p>
    <strong> </strong>
    &nbsp;&nbsp;This document has five sections. The first section describes the aim of
    document. The second section implies the Architectural Design. The third
    section verifies information about database and it implies database
    diagram. The fourth section of this document includes sequence diagrams and
    brief explanation about diagrams. The last section of this document
    includes that user interface design for web application interface, includes
    also admin interface design.
</p>
<p>
    <strong> </strong>
</p>
<p>
    <strong>2. </strong>
    <strong>Architectural Design</strong>
</p>
<p>
    <strong>&nbsp;2.1. </strong>
    <strong>Web System Architecture</strong>
</p>
<p>
    <strong> </strong>
</p>
<p>
    <strong>&nbsp;&nbsp;&nbsp;2.1.1 Login Page</strong>
</p>
<p>
    <strong> </strong>
</p>
<p>
    <strong> </strong>
</p>
<p align="center">
<table border="0" cellspacing="0" cellpadding="0">
    <tbody>
        <tr>
            <td width="121" valign="top">
                <p align="center">
                    <strong><em>Login Page</em></strong>
                </p>
            </td>
            <td width="498" colspan="3" valign="top">
            </td>
        </tr>
        <tr>
            <td width="121" valign="top">
                <p align="center">
                    <strong>Name</strong>
                </p>
            </td>
            <td width="498" colspan="3" valign="top">
                <p>
                    <em>Login</em>
                </p>
            </td>
        </tr>
        <tr>
            <td width="121" valign="top">
                <p align="center">
                    <strong>Type</strong>
                </p>
            </td>
            <td width="498" colspan="3" valign="top">
                <p>
                    <em>Web Page</em>
                </p>
            </td>
        </tr>
        <tr>
            <td width="121" valign="top">
                <p align="center">
                    <strong>Description</strong>
                </p>
            </td>
            <td width="498" colspan="3" valign="top">
                <p>
                    <em>
                        This web page is for administrators to login and access
                        to the system.
                    </em>
                </p>
            </td>
        </tr>
        <tr>
            <td width="121" valign="top">
                <p align="center">
                    <strong>Attributes</strong>
                </p>
            </td>
            <td width="498" colspan="3" valign="top">
                <p>
                    <em>None</em>
                </p>
            </td>
        </tr>
        <tr>
            <td width="121" valign="top">
                <p align="center">
                    <strong>Resources</strong>
                </p>
            </td>
            <td width="498" colspan="3" valign="top">
                <p>
                    <em>None</em>
                </p>
            </td>
        </tr>
        <tr>
            <td width="121" valign="top">
                <p align="center">
                    <strong> </strong>
                </p>
            </td>
            <td width="498" colspan="3" valign="top">
                <p>
                    <em> </em>
                </p>
            </td>
        </tr>
        <tr>
            <td width="121" valign="top">
                <p align="center">
                    <strong>Operations:</strong>
                </p>
            </td>
            <td width="125" valign="top">
                <p>
                    <strong>Name:</strong>
                </p>
            </td>
            <td width="373" colspan="2" valign="top">
                <p>
                    <em>Login()</em>
                </p>
            </td>
        </tr>
        <tr>
            <td width="121" valign="top">
                <p align="center">
                    <strong> </strong>
                </p>
            </td>
            <td width="125" valign="top">
                <p>
                    <strong>Arguments:</strong>
                </p>
            </td>
            <td width="373" colspan="2" valign="top">
                <p>
                    <em>None</em>
                </p>
            </td>
        </tr>
        <tr>
            <td width="121" valign="top">
                <p align="center">
                    <strong> </strong>
                </p>
            </td>
            <td width="125" valign="top">
                <p>
                    <strong>Returns:</strong>
                </p>
            </td>
            <td width="373" colspan="2" valign="top">
                <p>
                    <em>None</em>
                </p>
            </td>
        </tr>
        <tr>
            <td width="121" valign="top">
                <p align="center">
                    <strong> </strong>
                </p>
            </td>
            <td width="125" valign="top">
                <p>
                    <strong>Pre-conditions:</strong>
                </p>
            </td>
            <td width="373" colspan="2" valign="top">
                <p>
                    <em>Registered in database system.</em>
                </p>
            </td>
        </tr>
        <tr>
            <td width="121" valign="top">
                <p align="center">
                    <strong> </strong>
                </p>
            </td>
            <td width="125" valign="top">
                <p>
                    <strong>Post-conditions:</strong>
                </p>
            </td>
            <td width="373" colspan="2" valign="top">
                <p>
                    <em>Access to the system.</em>
                </p>
            </td>
        </tr>
        <tr>
            <td width="121" valign="top">
                <p align="center">
                    <strong> </strong>
                </p>
            </td>
            <td width="125" valign="top">
                <p>
                    <strong> </strong>
                </p>
            </td>
            <td width="373" colspan="2" valign="top">
                <p>
                    <em> </em>
                </p>
            </td>
        </tr>
        <tr>
            <td width="121" valign="top">
                <p align="center">
                    <strong>Flow of Event</strong>
                </p>
            </td>
            <td width="493" colspan="2" valign="top">
                <p>
                    <strong>1. </strong>
                    The system administrator enters with username and password.
                </p>
                <p>
                    <strong>2. </strong>
                    The system administrator clicks the “Login” button.
                </p>
                <p>
                    <strong>3. </strong>
                    Confirmation of username and password done between system
                    and database.
                </p>
                <p>
                    <strong>4. </strong>
                    If verified, redirects to the system admin page.
                </p>
                <p>
                    <strong>5. </strong>
                    If not verified, gives an error message.
                </p>
            </td>
            <td width="5">
            </td>
        </tr>
        <tr height="0">
            <td width="121">
            </td>
            <td width="125">
            </td>
            <td width="368">
            </td>
            <td width="5">
            </td>
        </tr>
    </tbody>
</table>
</p>

<p align="center"><strong>6</strong></p>

***

<p>
    <strong>&nbsp;&nbsp;&nbsp;2.1.2 Dashboard Page</strong>
</p>
<p>
    <strong> </strong>
</p>
<p align="center">
<table border="0" cellspacing="0" cellpadding="0">
    <tbody>
        <tr>
            <td width="130" valign="top">
                <p align="center">
                    <strong><em>Dashboard Page</em></strong>
                </p>
            </td>
            <td width="489" colspan="3" valign="top">
            </td>
        </tr>
        <tr>
            <td width="130" valign="top">
                <p align="center">
                    <strong>Name</strong>
                </p>
            </td>
            <td width="489" colspan="3" valign="top">
                <p>
                    <em>Dashboard</em>
                </p>
            </td>
        </tr>
        <tr>
            <td width="130" valign="top">
                <p align="center">
                    <strong>Type</strong>
                </p>
            </td>
            <td width="489" colspan="3" valign="top">
                <p>
                    <em>Web Page</em>
                </p>
            </td>
        </tr>
        <tr>
            <td width="130" valign="top">
                <p align="center">
                    <strong>Description</strong>
                </p>
            </td>
            <td width="489" colspan="3" valign="top">
                <p>
                    <em>
                        This page is for administrators to module having all
                        benefits about this entire project. Administrators can
                        add, update, delete, and modify the details about
                        companies, report content, internship provider, email
                        content etc. Administrator provide the client and
                        internship seeker database system, where ever client is
                        releasing their criteria’s with particular primary
                        skills and experience, on that time administrator
                        search for internship seekers, who are having that
                        primary skills and experience.
                    </em>
                </p>
                <p>
                    <em> </em>
                </p>
            </td>
        </tr>
        <tr>
            <td width="130" valign="top">
                <p align="center">
                    <strong>Attributes</strong>
                </p>
            </td>
            <td width="489" colspan="3" valign="top">
                <p>
                    <em>None</em>
                </p>
            </td>
        </tr>
        <tr>
            <td width="130" valign="top">
                <p align="center">
                    <strong>Resources</strong>
                </p>
            </td>
            <td width="489" colspan="3" valign="top">
                <p>
                    <em>None</em>
                </p>
            </td>
        </tr>
        <tr>
            <td width="130" valign="top">
                <p align="center">
                    <strong> </strong>
                </p>
            </td>
            <td width="489" colspan="3" valign="top">
                <p>
                    <em> </em>
                </p>
            </td>
        </tr>
        <tr>
            <td width="130" valign="top">
                <p align="center">
                    <strong>Operations:</strong>
                </p>
            </td>
            <td width="132" valign="top">
                <p>
                    <strong>Name:</strong>
                </p>
            </td>
            <td width="357" colspan="2" valign="top">
                <p>
                    <em>Add()</em>
                </p>
            </td>
        </tr>
        <tr>
            <td width="130" valign="top">
                <p align="center">
                    <strong> </strong>
                </p>
            </td>
            <td width="132" valign="top">
                <p>
                    <strong>Arguments:</strong>
                </p>
            </td>
            <td width="357" colspan="2" valign="top">
                <p>
                    <em>None</em>
                </p>
            </td>
        </tr>
        <tr>
            <td width="130" valign="top">
                <p align="center">
                    <strong> </strong>
                </p>
            </td>
            <td width="132" valign="top">
                <p>
                    <strong>Returns:</strong>
                </p>
            </td>
            <td width="357" colspan="2" valign="top">
                <p>
                    <em>None</em>
                </p>
            </td>
        </tr>
        <tr>
            <td width="130" valign="top">
                <p align="center">
                    <strong> </strong>
                </p>
            </td>
            <td width="132" valign="top">
                <p>
                    <strong>Pre-conditions:</strong>
                </p>
            </td>
            <td width="357" colspan="2" valign="top">
                <p>
                    <em>Logged into the dashboard.</em>
                </p>
            </td>
        </tr>
        <tr>
            <td width="130" valign="top">
                <p align="center">
                    <strong> </strong>
                </p>
            </td>
            <td width="132" valign="top">
                <p>
                    <strong>Post-conditions:</strong>
                </p>
            </td>
            <td width="357" colspan="2" valign="top">
                <p>
                    <em>A new company will add to the system.</em>
                </p>
            </td>
        </tr>
        <tr>
            <td width="130" valign="top">
                <p align="center">
                    <strong> </strong>
                </p>
            </td>
            <td width="132" valign="top">
                <p>
                    <strong> </strong>
                </p>
            </td>
            <td width="357" colspan="2" valign="top">
                <p>
                    <em> </em>
                </p>
            </td>
        </tr>
        <tr>
            <td width="130" valign="top">
                <p align="center">
                    <strong>Flow of Event</strong>
                </p>
            </td>
            <td width="484" colspan="2" valign="top">
                <p>
                    <strong>1. </strong>
                    The administrator clicks to the “Add” button.
                </p>
                <p>
                    <strong>2. </strong>
                    The administrator enters company name and description.
                </p>
                <p>
                    <strong>3. </strong>
                    The administrator clicks to the “Save” button.
                </p>
                <p>
                    <strong>4. </strong>
                    The system adds company to list on database system.
                </p>
                <p>
                    <strong>5. </strong>
                    New company viewed on lists.
                </p>
            </td>
            <td width="5">
            </td>
        </tr>
        <tr>
            <td width="130" valign="top">
                <p align="center">
                    <strong>Operations:</strong>
                </p>
            </td>
            <td width="132" valign="top">
                <p>
                    <strong>Name:</strong>
                </p>
            </td>
            <td width="357" colspan="2" valign="top">
                <p>
                    <em>Remove()</em>
                </p>
            </td>
        </tr>
        <tr>
            <td width="130" valign="top">
                <p align="center">
                    <strong> </strong>
                </p>
            </td>
            <td width="132" valign="top">
                <p>
                    <strong>Arguments:</strong>
                </p>
            </td>
            <td width="357" colspan="2" valign="top">
                <p>
                    <em>None</em>
                </p>
            </td>
        </tr>
        <tr>
            <td width="130" valign="top">
                <p align="center">
                    <strong> </strong>
                </p>
            </td>
            <td width="132" valign="top">
                <p>
                    <strong>Returns:</strong>
                </p>
            </td>
            <td width="357" colspan="2" valign="top">
                <p>
                    <em>None</em>
                </p>
            </td>
        </tr>
        <tr>
            <td width="130" valign="top">
                <p align="center">
                    <strong> </strong>
                </p>
            </td>
            <td width="132" valign="top">
                <p>
                    <strong>Pre-conditions:</strong>
                </p>
            </td>
            <td width="357" colspan="2" valign="top">
                <p>
                    <em>Logged into the dashboard.</em>
                </p>
            </td>
        </tr>
        <tr>
            <td width="130" valign="top">
                <p align="center">
                    <strong> </strong>
                </p>
            </td>
            <td width="132" valign="top">
                <p>
                    <strong>Post-conditions:</strong>
                </p>
            </td>
            <td width="357" colspan="2" valign="top">
                <p>
                    <em>A company will remove from the system.</em>
                </p>
            </td>
        </tr>
        <tr>
            <td width="130" valign="top">
                <p align="center">
                    <strong> </strong>
                </p>
            </td>
            <td width="132" valign="top">
                <p>
                    <strong> </strong>
                </p>
            </td>
            <td width="357" colspan="2" valign="top">
                <p>
                    <em> </em>
                </p>
            </td>
        </tr>
        <tr>
            <td width="130" valign="top">
                <p align="center">
                    <strong>Flow of Event</strong>
                </p>
            </td>
            <td width="484" colspan="2" valign="top">
                <p>
                    <strong>1. </strong>
                    The administrator clicks a company from the list.
                </p>
                <p>
                    <strong>2. </strong>
                    The administrator clicks to the “Edit” button.
                </p>
                <p>
                    <strong>3. </strong>
                    The administrator clicks to the “Remove” button.
                </p>
                <p>
                    <strong>4. </strong>
                    The administrator confirms for remove action.
                </p>
                <p>
                    <strong>5. </strong>
                    The system removes company to list on database system.
                </p>
                <p>
                    <strong>6. </strong>
                    The company removed on lists.
                </p>
            </td>
            <td width="5">
            </td>
        </tr>
        <tr height="0">
            <td width="130">
            </td>
            <td width="132">
            </td>
            <td width="352">
            </td>
            <td width="5">
            </td>
        </tr>
    </tbody>
</table>
</p>

<p align="center"><strong>7</strong></p>

***

<p>
    <strong>&nbsp;&nbsp;&nbsp;2.1.3 Register Page</strong>
</p>
<p>
    <strong> </strong>
</p>
<p align="center">
<table border="0" cellspacing="0" cellpadding="0">
    <tbody>
        <tr>
            <td width="130" valign="top">
                <p align="center">
                    <strong><em>Main Page</em></strong>
                </p>
            </td>
            <td width="489" colspan="3" valign="top">
            </td>
        </tr>
        <tr>
            <td width="130" valign="top">
                <p align="center">
                    <strong>Name</strong>
                </p>
            </td>
            <td width="489" colspan="3" valign="top">
                <p>
                    <em>Register</em>
                </p>
            </td>
        </tr>
        <tr>
            <td width="130" valign="top">
                <p align="center">
                    <strong>Type</strong>
                </p>
            </td>
            <td width="489" colspan="3" valign="top">
                <p>
                    <em>Web Page</em>
                </p>
            </td>
        </tr>
        <tr>
            <td width="130" valign="top">
                <p align="center">
                    <strong>Description</strong>
                </p>
            </td>
            <td width="489" colspan="3" valign="top">
                <p>
                    <em>Register as a user or internship seeker.</em>
                </p>
            </td>
        </tr>
        <tr>
            <td width="130" valign="top">
                <p align="center">
                    <strong>Attributes</strong>
                </p>
            </td>
            <td width="489" colspan="3" valign="top">
                <p>
                    <em>None</em>
                </p>
            </td>
        </tr>
        <tr>
            <td width="130" valign="top">
                <p align="center">
                    <strong>Resources</strong>
                </p>
            </td>
            <td width="489" colspan="3" valign="top">
                <p>
                    <em>None</em>
                </p>
            </td>
        </tr>
        <tr>
            <td width="130" valign="top">
                <p align="center">
                    <strong> </strong>
                </p>
            </td>
            <td width="489" colspan="3" valign="top">
                <p>
                    <em> </em>
                </p>
            </td>
        </tr>
        <tr>
            <td width="130" valign="top">
                <p align="center">
                    <strong>Operations:</strong>
                </p>
            </td>
            <td width="132" valign="top">
                <p>
                    <strong>Name:</strong>
                </p>
            </td>
            <td width="357" colspan="2" valign="top">
                <p>
                    <em>Register()</em>
                </p>
            </td>
        </tr>
        <tr>
            <td width="130" valign="top">
                <p align="center">
                    <strong> </strong>
                </p>
            </td>
            <td width="132" valign="top">
                <p>
                    <strong>Arguments:</strong>
                </p>
            </td>
            <td width="357" colspan="2" valign="top">
                <p>
                    <em>None</em>
                </p>
            </td>
        </tr>
        <tr>
            <td width="130" valign="top">
                <p align="center">
                    <strong> </strong>
                </p>
            </td>
            <td width="132" valign="top">
                <p>
                    <strong>Returns:</strong>
                </p>
            </td>
            <td width="357" colspan="2" valign="top">
                <p>
                    <em>None</em>
                </p>
            </td>
        </tr>
        <tr>
            <td width="130" valign="top">
                <p align="center">
                    <strong> </strong>
                </p>
            </td>
            <td width="132" valign="top">
                <p>
                    <strong>Pre-conditions:</strong>
                </p>
            </td>
            <td width="357" colspan="2" valign="top">
                <p>
                    <em>Registered to the system.</em>
                </p>
            </td>
        </tr>
        <tr>
            <td width="130" valign="top">
                <p align="center">
                    <strong> </strong>
                </p>
            </td>
            <td width="132" valign="top">
                <p>
                    <strong>Post-conditions:</strong>
                </p>
            </td>
            <td width="357" colspan="2" valign="top">
                <p>
                    <em>A new user becomes membership.</em>
                </p>
            </td>
        </tr>
        <tr>
            <td width="130" valign="top">
                <p align="center">
                    <strong> </strong>
                </p>
            </td>
            <td width="132" valign="top">
                <p>
                    <strong> </strong>
                </p>
            </td>
            <td width="357" colspan="2" valign="top">
                <p>
                    <em> </em>
                </p>
            </td>
        </tr>
        <tr>
            <td width="130" valign="top">
                <p align="center">
                    <strong>Flow of Event</strong>
                </p>
            </td>
            <td width="484" colspan="2" valign="top">
                <p>
                    <strong>1. </strong>
                    The guest types the information like name, surname, e-mail
                    etc. into textboxes.
                </p>
                <p>
                    <strong>2. </strong>
                    The system checks information for verification.
                </p>
                <p>
                    <strong>3. </strong>
                    The system redirect to login page if validation is
                    completed.
                </p>
            </td>
            <td width="5">
            </td>
        </tr>
        <tr height="0">
            <td width="130">
            </td>
            <td width="132">
            </td>
            <td width="352">
            </td>
            <td width="5">
            </td>
        </tr>
    </tbody>
</table>
</p>
<p>
    <strong> </strong>
</p>
<p>
    <strong>&nbsp;&nbsp;2.1.4 Login Page</strong>
</p>
<p>
    <strong> </strong>
</p>
<p align="center">
<table border="0" cellspacing="0" cellpadding="0">
    <tbody>
        <tr>
            <td width="130" valign="top">
                <p align="center">
                    <strong><em>Login Page</em></strong>
                </p>
            </td>
            <td width="489" colspan="3" valign="top">
            </td>
        </tr>
        <tr>
            <td width="130" valign="top">
                <p align="center">
                    <strong>Name</strong>
                </p>
            </td>
            <td width="489" colspan="3" valign="top">
                <p>
                    <em>Login</em>
                </p>
            </td>
        </tr>
        <tr>
            <td width="130" valign="top">
                <p align="center">
                    <strong>Type</strong>
                </p>
            </td>
            <td width="489" colspan="3" valign="top">
                <p>
                    <em>Web Page</em>
                </p>
            </td>
        </tr>
        <tr>
            <td width="130" valign="top">
                <p align="center">
                    <strong>Description</strong>
                </p>
            </td>
            <td width="489" colspan="3" valign="top">
                <p>
                    <em>Login to main portal.</em>
                </p>
            </td>
        </tr>
        <tr>
            <td width="130" valign="top">
                <p align="center">
                    <strong>Attributes</strong>
                </p>
            </td>
            <td width="489" colspan="3" valign="top">
                <p>
                    <em>None</em>
                </p>
            </td>
        </tr>
        <tr>
            <td width="130" valign="top">
                <p align="center">
                    <strong>Resources</strong>
                </p>
            </td>
            <td width="489" colspan="3" valign="top">
                <p>
                    <em>None</em>
                </p>
            </td>
        </tr>
        <tr>
            <td width="130" valign="top">
                <p align="center">
                    <strong> </strong>
                </p>
            </td>
            <td width="489" colspan="3" valign="top">
                <p>
                    <em> </em>
                </p>
            </td>
        </tr>
        <tr>
            <td width="130" valign="top">
                <p align="center">
                    <strong>Operations:</strong>
                </p>
            </td>
            <td width="132" valign="top">
                <p>
                    <strong>Name:</strong>
                </p>
            </td>
            <td width="357" colspan="2" valign="top">
                <p>
                    <em>Login()</em>
                </p>
            </td>
        </tr>
        <tr>
            <td width="130" valign="top">
                <p align="center">
                    <strong> </strong>
                </p>
            </td>
            <td width="132" valign="top">
                <p>
                    <strong>Arguments:</strong>
                </p>
            </td>
            <td width="357" colspan="2" valign="top">
                <p>
                    <em>None</em>
                </p>
            </td>
        </tr>
        <tr>
            <td width="130" valign="top">
                <p align="center">
                    <strong> </strong>
                </p>
            </td>
            <td width="132" valign="top">
                <p>
                    <strong>Returns:</strong>
                </p>
            </td>
            <td width="357" colspan="2" valign="top">
                <p>
                    <em>None</em>
                </p>
            </td>
        </tr>
        <tr>
            <td width="130" valign="top">
                <p align="center">
                    <strong> </strong>
                </p>
            </td>
            <td width="132" valign="top">
                <p>
                    <strong>Pre-conditions:</strong>
                </p>
            </td>
            <td width="357" colspan="2" valign="top">
                <p>
                    <em>Registered to the system.</em>
                </p>
            </td>
        </tr>
        <tr>
            <td width="130" valign="top">
                <p align="center">
                    <strong> </strong>
                </p>
            </td>
            <td width="132" valign="top">
                <p>
                    <strong>Post-conditions:</strong>
                </p>
            </td>
            <td width="357" colspan="2" valign="top">
                <p>
                    <em>Access to the portal.</em>
                </p>
            </td>
        </tr>
        <tr>
            <td width="130" valign="top">
                <p align="center">
                    <strong> </strong>
                </p>
            </td>
            <td width="132" valign="top">
                <p>
                    <strong> </strong>
                </p>
            </td>
            <td width="357" colspan="2" valign="top">
                <p>
                    <em> </em>
                </p>
            </td>
        </tr>
        <tr>
            <td width="130" valign="top">
                <p align="center">
                    <strong>Flow of Event</strong>
                </p>
            </td>
            <td width="484" colspan="2" valign="top">
                <p>
                    <strong>1. </strong>
                    The new user types e-mail and password.
                </p>
                <p>
                    <strong>2. </strong>
                    The user clicks login button.
                </p>
                <p>
                    <strong>3. </strong>
                    The system checks database system for information.
                </p>
                <p>
                    <strong>4. </strong>
                    The system redirect to main page.
                </p>
            </td>
            <td width="5">
            </td>
        </tr>
        <tr height="0">
            <td width="130">
            </td>
            <td width="132">
            </td>
            <td width="352">
            </td>
            <td width="5">
            </td>
        </tr>
    </tbody>
</table>
</p>

<p align="center"><strong>8</strong></p>

***

<p>
    <strong>&nbsp;&nbsp;2.1.5 Main Page</strong>
</p>
<p>
    <strong> </strong>
</p>
<p align="center">
<table border="0" cellspacing="0" cellpadding="0">
    <tbody>
        <tr>
            <td width="130" valign="top">
                <p align="center">
                    <strong><em>Main Page</em></strong>
                </p>
            </td>
            <td width="489" colspan="3" valign="top">
            </td>
        </tr>
        <tr>
            <td width="130" valign="top">
                <p align="center">
                    <strong>Name</strong>
                </p>
            </td>
            <td width="489" colspan="3" valign="top">
                <p>
                    <em>Main Page</em>
                </p>
            </td>
        </tr>
        <tr>
            <td width="130" valign="top">
                <p align="center">
                    <strong>Type</strong>
                </p>
            </td>
            <td width="489" colspan="3" valign="top">
                <p>
                    <em>Web Page</em>
                </p>
            </td>
        </tr>
        <tr>
            <td width="130" valign="top">
                <p align="center">
                    <strong>Description</strong>
                </p>
            </td>
            <td width="489" colspan="3" valign="top">
                <p>
                    <em>
                        This portal is the main page which users having
                        information about companies and requirement details,
                        which client assuming the students, and what based them
                        assuming the students. The system releasing the primary
                        skills, experience.
                    </em>
                </p>
            </td>
        </tr>
        <tr>
            <td width="130" valign="top">
                <p align="center">
                    <strong>Attributes</strong>
                </p>
            </td>
            <td width="489" colspan="3" valign="top">
                <p>
                    <em>None</em>
                </p>
            </td>
        </tr>
        <tr>
            <td width="130" valign="top">
                <p align="center">
                    <strong>Resources</strong>
                </p>
            </td>
            <td width="489" colspan="3" valign="top">
                <p>
                    <em>None</em>
                </p>
            </td>
        </tr>
        <tr>
            <td width="130" valign="top">
                <p align="center">
                    <strong> </strong>
                </p>
            </td>
            <td width="489" colspan="3" valign="top">
                <p>
                    <em> </em>
                </p>
            </td>
        </tr>
        <tr>
            <td width="130" valign="top">
                <p align="center">
                    <strong>Operations:</strong>
                </p>
            </td>
            <td width="132" valign="top">
                <p>
                    <strong>Name:</strong>
                </p>
            </td>
            <td width="357" colspan="2" valign="top">
                <p>
                    <em>Search()</em>
                </p>
            </td>
        </tr>
        <tr>
            <td width="130" valign="top">
                <p align="center">
                    <strong> </strong>
                </p>
            </td>
            <td width="132" valign="top">
                <p>
                    <strong>Arguments:</strong>
                </p>
            </td>
            <td width="357" colspan="2" valign="top">
                <p>
                    <em>None</em>
                </p>
            </td>
        </tr>
        <tr>
            <td width="130" valign="top">
                <p align="center">
                    <strong> </strong>
                </p>
            </td>
            <td width="132" valign="top">
                <p>
                    <strong>Returns:</strong>
                </p>
            </td>
            <td width="357" colspan="2" valign="top">
                <p>
                    <em>Company list for searching word/s.</em>
                </p>
            </td>
        </tr>
        <tr>
            <td width="130" valign="top">
                <p align="center">
                    <strong> </strong>
                </p>
            </td>
            <td width="132" valign="top">
                <p>
                    <strong>Pre-conditions:</strong>
                </p>
            </td>
            <td width="357" colspan="2" valign="top">
                <p>
                    <em>None.</em>
                </p>
            </td>
        </tr>
        <tr>
            <td width="130" valign="top">
                <p align="center">
                    <strong> </strong>
                </p>
            </td>
            <td width="132" valign="top">
                <p>
                    <strong>Post-conditions:</strong>
                </p>
            </td>
            <td width="357" colspan="2" valign="top">
                <p>
                    <em>
                        Shows the companies for searching keywords or selecting
                        specialty area if there are matches.
                    </em>
                </p>
            </td>
        </tr>
        <tr>
            <td width="130" valign="top">
                <p align="center">
                    <strong> </strong>
                </p>
            </td>
            <td width="132" valign="top">
                <p>
                    <strong> </strong>
                </p>
            </td>
            <td width="357" colspan="2" valign="top">
                <p>
                    <em> </em>
                </p>
            </td>
        </tr>
        <tr>
            <td width="130" valign="top">
                <p align="center">
                    <strong>Flow of Event</strong>
                </p>
            </td>
            <td width="484" colspan="2" valign="top">
                <p>
                    <strong>1. </strong>
                    The user selects the criteria area or types keyword/s for
                    search.
                </p>
                <p>
                    <strong>2. </strong>
                    The user clicks search button or enters “Enter” key.
                </p>
                <p>
                    <strong>3. </strong>
                    The system checks on database for checklist or keyword/s
                    that entered.
                </p>
                <p>
                    <strong>4. </strong>
                    The system shows best match company list if there are
                    matches.
                </p>
            </td>
            <td width="5">
            </td>
        </tr>
        <tr height="0">
            <td width="130">
            </td>
            <td width="132">
            </td>
            <td width="352">
            </td>
            <td width="5">
            </td>
        </tr>
    </tbody>
</table>
</p>
<p>
    <strong> </strong>
</p>
<p>
    <strong>&nbsp;&nbsp;2.1.6 Company Page</strong>
</p>
<p>
    <strong> </strong>
</p>
<p align="center">
<table border="0" cellspacing="0" cellpadding="0">
    <tbody>
        <tr>
            <td width="130" valign="top">
                <p align="center">
                    <strong><em>Company Page</em></strong>
                </p>
            </td>
            <td width="489" colspan="3" valign="top">
            </td>
        </tr>
        <tr>
            <td width="130" valign="top">
                <p align="center">
                    <strong>Name</strong>
                </p>
            </td>
            <td width="489" colspan="3" valign="top">
                <p>
                    <em>Company Page</em>
                </p>
            </td>
        </tr>
        <tr>
            <td width="130" valign="top">
                <p align="center">
                    <strong>Type</strong>
                </p>
            </td>
            <td width="489" colspan="3" valign="top">
                <p>
                    <em>Web Page</em>
                </p>
            </td>
        </tr>
        <tr>
            <td width="130" valign="top">
                <p align="center">
                    <strong>Description</strong>
                </p>
            </td>
            <td width="489" colspan="3" valign="top">
                <p>
                    <em>
                        This portal shows information about company that are
                        description, location, internship details, total
                        positions, skills required and apply for interview.
                    </em>
                </p>
            </td>
        </tr>
        <tr>
            <td width="130" valign="top">
                <p align="center">
                    <strong>Attributes</strong>
                </p>
            </td>
            <td width="489" colspan="3" valign="top">
                <p>
                    <em>None</em>
                </p>
            </td>
        </tr>
        <tr>
            <td width="130" valign="top">
                <p align="center">
                    <strong>Resources</strong>
                </p>
            </td>
            <td width="489" colspan="3" valign="top">
                <p>
                    <em>None</em>
                </p>
            </td>
        </tr>
        <tr>
            <td width="130" valign="top">
                <p align="center">
                    <strong> </strong>
                </p>
            </td>
            <td width="489" colspan="3" valign="top">
                <p>
                    <em> </em>
                </p>
            </td>
        </tr>
        <tr>
            <td width="130" valign="top">
                <p align="center">
                    <strong>Operations:</strong>
                </p>
            </td>
            <td width="132" valign="top">
                <p>
                    <strong>Name:</strong>
                </p>
            </td>
            <td width="357" colspan="2" valign="top">
                <p>
                    <em>Select()</em>
                </p>
            </td>
        </tr>
        <tr>
            <td width="130" valign="top">
                <p align="center">
                    <strong> </strong>
                </p>
            </td>
            <td width="132" valign="top">
                <p>
                    <strong>Arguments:</strong>
                </p>
            </td>
            <td width="357" colspan="2" valign="top">
                <p>
                    <em>None</em>
                </p>
            </td>
        </tr>
        <tr>
            <td width="130" valign="top">
                <p align="center">
                    <strong> </strong>
                </p>
            </td>
            <td width="132" valign="top">
                <p>
                    <strong>Returns:</strong>
                </p>
            </td>
            <td width="357" colspan="2" valign="top">
                <p>
                    <em>None.</em>
                </p>
            </td>
        </tr>
        <tr>
            <td width="130" valign="top">
                <p align="center">
                    <strong> </strong>
                </p>
            </td>
            <td width="132" valign="top">
                <p>
                    <strong>Pre-conditions:</strong>
                </p>
            </td>
            <td width="357" colspan="2" valign="top">
                <p>
                    <em>None.</em>
                </p>
            </td>
        </tr>
        <tr>
            <td width="130" valign="top">
                <p align="center">
                    <strong> </strong>
                </p>
            </td>
            <td width="132" valign="top">
                <p>
                    <strong>Post-conditions:</strong>
                </p>
            </td>
            <td width="357" colspan="2" valign="top">
                <p>
                    <em>
                        Select for the company he/she wants to do internship
                        after company listed.
                    </em>
                </p>
            </td>
        </tr>
        <tr>
            <td width="130" valign="top">
                <p align="center">
                    <strong> </strong>
                </p>
            </td>
            <td width="132" valign="top">
                <p>
                    <strong> </strong>
                </p>
            </td>
            <td width="357" colspan="2" valign="top">
                <p>
                    <em> </em>
                </p>
            </td>
        </tr>
        <tr>
            <td width="130" valign="top">
                <p align="center">
                    <strong>Flow of Event</strong>
                </p>
            </td>
            <td width="484" colspan="2" valign="top">
                <p>
                    <strong>1. </strong>
                    The user selects the company after listed.
                </p>
                <p>
                    <strong>2. </strong>
                    The user will be able to choose according to his/her
                    preference and quota.
                </p>
                <p>
                    <strong>3. </strong>
                    The user clicks the Apply button.
                </p>
                <p>
                    <strong>4. </strong>
                    System sets an interview for the user.
                </p>
            </td>
            <td width="5">
            </td>
        </tr>
        <tr height="0">
            <td width="130">
            </td>
            <td width="132">
            </td>
            <td width="352">
            </td>
            <td width="5">
            </td>
        </tr>
    </tbody>
</table>
</p>
<p>
    <strong> </strong>
</p>
<p>
    <strong> </strong>
</p>

<p align="center"><strong>9</strong></p>

***

<p>
    <strong>&nbsp;&nbsp;2.1.7 Profile Page</strong>
</p>
<p>
    <strong> </strong>
</p>
<p align="center">
<table border="0" cellspacing="0" cellpadding="0">
    <tbody>
        <tr>
            <td width="130" valign="top">
                <p align="center">
                    <strong><em>Profile Page</em></strong>
                </p>
            </td>
            <td width="489" colspan="3" valign="top">
            </td>
        </tr>
        <tr>
            <td width="130" valign="top">
                <p align="center">
                    <strong>Name</strong>
                </p>
            </td>
            <td width="489" colspan="3" valign="top">
                <p>
                    <em>Profile Page</em>
                </p>
            </td>
        </tr>
        <tr>
            <td width="130" valign="top">
                <p align="center">
                    <strong>Type</strong>
                </p>
            </td>
            <td width="489" colspan="3" valign="top">
                <p>
                    <em>Web Page</em>
                </p>
            </td>
        </tr>
        <tr>
            <td width="130" valign="top">
                <p align="center">
                    <strong>Description</strong>
                </p>
            </td>
            <td width="489" colspan="3" valign="top">
                <p>
                    <em>
                        This portal contains details about user. Like user’s
                        name, surname, email, experience. Here users can do
                        update, modify and delete. Also can update experience
                        and skills details.
                    </em>
                </p>
            </td>
        </tr>
        <tr>
            <td width="130" valign="top">
                <p align="center">
                    <strong>Attributes</strong>
                </p>
            </td>
            <td width="489" colspan="3" valign="top">
                <p>
                    <em>None</em>
                </p>
            </td>
        </tr>
        <tr>
            <td width="130" valign="top">
                <p align="center">
                    <strong>Resources</strong>
                </p>
            </td>
            <td width="489" colspan="3" valign="top">
                <p>
                    <em>None</em>
                </p>
            </td>
        </tr>
        <tr>
            <td width="130" valign="top">
                <p align="center">
                    <strong> </strong>
                </p>
            </td>
            <td width="489" colspan="3" valign="top">
                <p>
                    <em> </em>
                </p>
            </td>
        </tr>
        <tr>
            <td width="130" valign="top">
                <p align="center">
                    <strong>Operations:</strong>
                </p>
            </td>
            <td width="132" valign="top">
                <p>
                    <strong>Name:</strong>
                </p>
            </td>
            <td width="357" colspan="2" valign="top">
                <p>
                    <em>Information()</em>
                </p>
            </td>
        </tr>
        <tr>
            <td width="130" valign="top">
                <p align="center">
                    <strong> </strong>
                </p>
            </td>
            <td width="132" valign="top">
                <p>
                    <strong>Arguments:</strong>
                </p>
            </td>
            <td width="357" colspan="2" valign="top">
                <p>
                    <em>None</em>
                </p>
            </td>
        </tr>
        <tr>
            <td width="130" valign="top">
                <p align="center">
                    <strong> </strong>
                </p>
            </td>
            <td width="132" valign="top">
                <p>
                    <strong>Returns:</strong>
                </p>
            </td>
            <td width="357" colspan="2" valign="top">
                <p>
                    <em>None.</em>
                </p>
            </td>
        </tr>
        <tr>
            <td width="130" valign="top">
                <p align="center">
                    <strong> </strong>
                </p>
            </td>
            <td width="132" valign="top">
                <p>
                    <strong>Pre-conditions:</strong>
                </p>
            </td>
            <td width="357" colspan="2" valign="top">
                <p>
                    <em>Logged into the portal.</em>
                </p>
            </td>
        </tr>
        <tr>
            <td width="130" valign="top">
                <p align="center">
                    <strong> </strong>
                </p>
            </td>
            <td width="132" valign="top">
                <p>
                    <strong>Post-conditions:</strong>
                </p>
            </td>
            <td width="357" colspan="2" valign="top">
                <p>
                    <em>Personal information will updated to the system.</em>
                </p>
            </td>
        </tr>
        <tr>
            <td width="130" valign="top">
                <p align="center">
                    <strong> </strong>
                </p>
            </td>
            <td width="132" valign="top">
                <p>
                    <strong> </strong>
                </p>
            </td>
            <td width="357" colspan="2" valign="top">
                <p>
                    <em> </em>
                </p>
            </td>
        </tr>
        <tr>
            <td width="130" valign="top">
                <p align="center">
                    <strong>Flow of Event</strong>
                </p>
            </td>
            <td width="484" colspan="2" valign="top">
                <p>
                    <strong>1. </strong>
                    The user fills the personal information like as name,
                    surname, and specialty area.
                </p>
                <p>
                    <strong>2. </strong>
                    The user clicks the update button.
                </p>
                <p>
                    <strong>3. </strong>
                    System adds or updates student information to database
                    system.
                </p>
            </td>
            <td width="5">
            </td>
        </tr>
        <tr height="0">
            <td width="130">
            </td>
            <td width="132">
            </td>
            <td width="352">
            </td>
            <td width="5">
            </td>
        </tr>
    </tbody>
</table>
</p>
<p>
    <strong> </strong>
</p>
<p>
    <strong>&nbsp;&nbsp;2.1.8 Interview</strong>
</p>
<p>
    <strong> </strong>
</p>
<p align="center">
<table border="0" cellspacing="0" cellpadding="0">
    <tbody>
        <tr>
            <td width="130" valign="top">
                <p align="center">
                    <strong><em>Interview Page</em></strong>
                </p>
            </td>
            <td width="489" colspan="3" valign="top">
            </td>
        </tr>
        <tr>
            <td width="130" valign="top">
                <p align="center">
                    <strong>Name</strong>
                </p>
            </td>
            <td width="489" colspan="3" valign="top">
                <p>
                    <em>Interview Page</em>
                </p>
            </td>
        </tr>
        <tr>
            <td width="130" valign="top">
                <p align="center">
                    <strong>Type</strong>
                </p>
            </td>
            <td width="489" colspan="3" valign="top">
                <p>
                    <em>Web Page</em>
                </p>
            </td>
        </tr>
        <tr>
            <td width="130" valign="top">
                <p align="center">
                    <strong>Description</strong>
                </p>
            </td>
            <td width="489" colspan="3" valign="top">
                <p>
                    <em>
                        This portal contains interviews like assignment/quiz,
                        software coding, video conference interview etc. with
                        user.
                    </em>
                </p>
            </td>
        </tr>
        <tr>
            <td width="130" valign="top">
                <p align="center">
                    <strong>Attributes</strong>
                </p>
            </td>
            <td width="489" colspan="3" valign="top">
                <p>
                    <em>None</em>
                </p>
            </td>
        </tr>
        <tr>
            <td width="130" valign="top">
                <p align="center">
                    <strong>Resources</strong>
                </p>
            </td>
            <td width="489" colspan="3" valign="top">
                <p>
                    <em>None</em>
                </p>
            </td>
        </tr>
        <tr>
            <td width="130" valign="top">
                <p align="center">
                    <strong> </strong>
                </p>
            </td>
            <td width="489" colspan="3" valign="top">
                <p>
                    <em> </em>
                </p>
            </td>
        </tr>
        <tr>
            <td width="130" valign="top">
                <p align="center">
                    <strong>Operations:</strong>
                </p>
            </td>
            <td width="132" valign="top">
                <p>
                    <strong>Name:</strong>
                </p>
            </td>
            <td width="357" colspan="2" valign="top">
                <p>
                    <em>Interview()</em>
                </p>
            </td>
        </tr>
        <tr>
            <td width="130" valign="top">
                <p align="center">
                    <strong> </strong>
                </p>
            </td>
            <td width="132" valign="top">
                <p>
                    <strong>Arguments:</strong>
                </p>
            </td>
            <td width="357" colspan="2" valign="top">
                <p>
                    <em>None</em>
                </p>
            </td>
        </tr>
        <tr>
            <td width="130" valign="top">
                <p align="center">
                    <strong> </strong>
                </p>
            </td>
            <td width="132" valign="top">
                <p>
                    <strong>Returns:</strong>
                </p>
            </td>
            <td width="357" colspan="2" valign="top">
                <p>
                    <em>None.</em>
                </p>
            </td>
        </tr>
        <tr>
            <td width="130" valign="top">
                <p align="center">
                    <strong> </strong>
                </p>
            </td>
            <td width="132" valign="top">
                <p>
                    <strong>Pre-conditions:</strong>
                </p>
            </td>
            <td width="357" colspan="2" valign="top">
                <p>
                    <em>Logged into the portal.</em>
                </p>
            </td>
        </tr>
        <tr>
            <td width="130" valign="top">
                <p align="center">
                    <strong> </strong>
                </p>
            </td>
            <td width="132" valign="top">
                <p>
                    <strong>Post-conditions:</strong>
                </p>
            </td>
            <td width="357" colspan="2" valign="top">
                <p>
                    <em>Interview reports will added to the system.</em>
                </p>
            </td>
        </tr>
        <tr>
            <td width="130" valign="top">
                <p align="center">
                    <strong> </strong>
                </p>
            </td>
            <td width="132" valign="top">
                <p>
                    <strong> </strong>
                </p>
            </td>
            <td width="357" colspan="2" valign="top">
                <p>
                    <em> </em>
                </p>
            </td>
        </tr>
        <tr>
            <td width="130" valign="top">
                <p align="center">
                    <strong>Flow of Event</strong>
                </p>
            </td>
            <td width="484" colspan="2" valign="top">
                <p>
                    <strong>1. </strong>
                    The user clicks interview form that are assignment, quiz,
                    coding etc. from selected company.
                </p>
                <p>
                    <strong>2. </strong>
                    The user answers the question about specialty area.
                </p>
                <p>
                    <strong>3. </strong>
                    The user after answered the form, clicks Submit button.
                </p>
                <p>
                    <strong>4. </strong>
                    System sends the form to dashboard.
                </p>
            </td>
            <td width="5">
            </td>
        </tr>
        <tr height="0">
            <td width="130">
            </td>
            <td width="132">
            </td>
            <td width="352">
            </td>
            <td width="5">
            </td>
        </tr>
    </tbody>
</table>
</p>

<p align="center"><strong>10</strong></p>

***

<p>
    <strong>&nbsp;&nbsp;2.1.9 Check Interview</strong>
</p>
<p>
    <strong> </strong>
</p>
<p align="center">
<table border="0" cellspacing="0" cellpadding="0">
    <tbody>
        <tr>
            <td width="168" valign="top">
                <p align="center">
                    <strong><em>Check Interview Page</em></strong>
                </p>
            </td>
            <td width="452" colspan="3" valign="top">
            </td>
        </tr>
        <tr>
            <td width="168" valign="top">
                <p align="center">
                    <strong>Name</strong>
                </p>
            </td>
            <td width="452" colspan="3" valign="top">
                <p>
                    <em>Check Interview Page</em>
                </p>
            </td>
        </tr>
        <tr>
            <td width="168" valign="top">
                <p align="center">
                    <strong>Type</strong>
                </p>
            </td>
            <td width="452" colspan="3" valign="top">
                <p>
                    <em>Web Page</em>
                </p>
            </td>
        </tr>
        <tr>
            <td width="168" valign="top">
                <p align="center">
                    <strong>Description</strong>
                </p>
            </td>
            <td width="452" colspan="3" valign="top">
                <p>
                    <em>
                        This portal contains reviewing and evaluating reports
                        by company administrators. After reviewed and evaluated
                        reports, company administrator sends feedback to user.
                    </em>
                </p>
            </td>
        </tr>
        <tr>
            <td width="168" valign="top">
                <p align="center">
                    <strong>Attributes</strong>
                </p>
            </td>
            <td width="452" colspan="3" valign="top">
                <p>
                    <em>None</em>
                </p>
            </td>
        </tr>
        <tr>
            <td width="168" valign="top">
                <p align="center">
                    <strong>Resources</strong>
                </p>
            </td>
            <td width="452" colspan="3" valign="top">
                <p>
                    <em>None</em>
                </p>
            </td>
        </tr>
        <tr>
            <td width="168" valign="top">
                <p align="center">
                    <strong> </strong>
                </p>
            </td>
            <td width="452" colspan="3" valign="top">
                <p>
                    <em> </em>
                </p>
            </td>
        </tr>
        <tr>
            <td width="168" valign="top">
                <p align="center">
                    <strong>Operations:</strong>
                </p>
            </td>
            <td width="133" valign="top">
                <p>
                    <strong>Name:</strong>
                </p>
            </td>
            <td width="319" colspan="2" valign="top">
                <p>
                    <em>Check()</em>
                </p>
            </td>
        </tr>
        <tr>
            <td width="168" valign="top">
                <p align="center">
                    <strong> </strong>
                </p>
            </td>
            <td width="133" valign="top">
                <p>
                    <strong>Arguments:</strong>
                </p>
            </td>
            <td width="319" colspan="2" valign="top">
                <p>
                    <em>None</em>
                </p>
            </td>
        </tr>
        <tr>
            <td width="168" valign="top">
                <p align="center">
                    <strong> </strong>
                </p>
            </td>
            <td width="133" valign="top">
                <p>
                    <strong>Returns:</strong>
                </p>
            </td>
            <td width="319" colspan="2" valign="top">
                <p>
                    <em>None.</em>
                </p>
            </td>
        </tr>
        <tr>
            <td width="168" valign="top">
                <p align="center">
                    <strong> </strong>
                </p>
            </td>
            <td width="133" valign="top">
                <p>
                    <strong>Pre-conditions:</strong>
                </p>
            </td>
            <td width="319" colspan="2" valign="top">
                <p>
                    <em>Logged into the portal.</em>
                </p>
            </td>
        </tr>
        <tr>
            <td width="168" valign="top">
                <p align="center">
                    <strong> </strong>
                </p>
            </td>
            <td width="133" valign="top">
                <p>
                    <strong>Post-conditions:</strong>
                </p>
            </td>
            <td width="319" colspan="2" valign="top">
                <p>
                    <em>Internship reports will reviewed and evaluated.</em>
                </p>
            </td>
        </tr>
        <tr>
            <td width="168" valign="top">
                <p align="center">
                    <strong> </strong>
                </p>
            </td>
            <td width="133" valign="top">
                <p>
                    <strong> </strong>
                </p>
            </td>
            <td width="319" colspan="2" valign="top">
                <p>
                    <em> </em>
                </p>
            </td>
        </tr>
        <tr>
            <td width="168" valign="top">
                <p align="center">
                    <strong>Flow of Event</strong>
                </p>
            </td>
            <td width="446" colspan="2" valign="top">
                <p>
                    <strong>1. </strong>
                    The company administrator views interview reports from
                    list.
                </p>
                <p>
                    <strong>2. </strong>
                    The company administrator checks one of the student’s
                    interview report.
                </p>
                <p>
                    <strong>3. </strong>
                    The company administrator reviews and evaluates the
                    interview reports.
                </p>
            </td>
            <td width="5">
            </td>
        </tr>
        <tr>
            <td width="168" valign="top">
                <p align="center">
                    <strong>Operations:</strong>
                </p>
            </td>
            <td width="133" valign="top">
                <p>
                    <strong>Name:</strong>
                </p>
            </td>
            <td width="314" valign="top">
                <p>
                    <em>Feedback()</em>
                </p>
            </td>
            <td width="5">
            </td>
        </tr>
        <tr>
            <td width="168" valign="top">
                <p align="center">
                    <strong> </strong>
                </p>
            </td>
            <td width="133" valign="top">
                <p>
                    <strong>Arguments:</strong>
                </p>
            </td>
            <td width="314" valign="top">
                <p>
                    <em>None.</em>
                </p>
            </td>
            <td width="5">
            </td>
        </tr>
        <tr>
            <td width="168" valign="top">
                <p align="center">
                    <strong> </strong>
                </p>
            </td>
            <td width="133" valign="top">
                <p>
                    <strong>Returns:</strong>
                </p>
            </td>
            <td width="314" valign="top">
                <p>
                    <em>None.</em>
                </p>
            </td>
            <td width="5">
            </td>
        </tr>
        <tr>
            <td width="168" valign="top">
                <p align="center">
                    <strong> </strong>
                </p>
            </td>
            <td width="133" valign="top">
                <p>
                    <strong>Pre-conditions:</strong>
                </p>
            </td>
            <td width="314" valign="top">
                <p>
                    <em>Logged into the portal.</em>
                </p>
            </td>
            <td width="5">
            </td>
        </tr>
        <tr>
            <td width="168" valign="top">
                <p align="center">
                    <strong> </strong>
                </p>
            </td>
            <td width="133" valign="top">
                <p>
                    <strong>Post-conditions:</strong>
                </p>
            </td>
            <td width="314" valign="top">
                <p>
                    <em>Internship reports will reviewed and evaluated.</em>
                </p>
            </td>
            <td width="5">
            </td>
        </tr>
        <tr>
            <td width="168" valign="top">
                <p align="center">
                    <strong> </strong>
                </p>
            </td>
            <td width="133" valign="top">
                <p>
                    <strong> </strong>
                </p>
            </td>
            <td width="314" valign="top">
                <p>
                    <strong> </strong>
                </p>
            </td>
            <td width="5">
            </td>
        </tr>
        <tr>
            <td width="168" valign="top">
                <p align="center">
                    <strong>Flow of Event</strong>
                </p>
            </td>
            <td width="446" colspan="2" valign="top">
                <p>
                    <strong>1. </strong>
The company administrator completes the interview evaluate.                    <strong></strong>
                </p>
                <p>
                    <strong>2. </strong>
The company administrator sends feedback to user.                    <strong></strong>
                </p>
            </td>
            <td width="5">
            </td>
        </tr>
    </tbody>
</table>
</p>

<p align="center"><strong>11</strong></p>

***

<p>
    <strong>3. </strong>
    <strong>Database Design</strong>
</p>
<p>
    <strong> </strong>
</p>
<p>
    <strong>&nbsp;&nbsp;3.1. </strong>
    <strong>Database Tables</strong>
</p>
<p>
    <strong> </strong>
</p>
<p>
    <strong>&nbsp;&nbsp;&nbsp;3.1.1. Roles Table</strong>
</p>
<p>
    <strong> </strong>
</p>
<p align="center">
<table border="1" cellspacing="0" cellpadding="0">
    <tbody>
        <tr>
            <td width="205" valign="top">
                <p align="center">
                    <strong>Attribute Name</strong>
                </p>
            </td>
            <td width="205" valign="top">
                <p align="center">
                    <strong>Attribute Type</strong>
                </p>
            </td>
            <td width="205" valign="top">
                <p align="center">
                    <strong>Attribute Size</strong>
                </p>
            </td>
        </tr>
        <tr>
            <td width="205" valign="top">
                <p>
                    id
                </p>
            </td>
            <td width="205" valign="top">
                <p>
                    int unsigned
                </p>
            </td>
            <td width="205" valign="top">
                <p>
                    10
                </p>
            </td>
        </tr>
        <tr>
            <td width="205" valign="top">
                <p>
                    name
                </p>
            </td>
            <td width="205" valign="top">
                <p>
                    varchar
                </p>
            </td>
            <td width="205" valign="top">
                <p>
                    255
                </p>
            </td>
        </tr>
        <tr>
            <td width="205" valign="top">
                <p>
                    display_name
                </p>
            </td>
            <td width="205" valign="top">
                <p>
                    varchar
                </p>
            </td>
            <td width="205" valign="top">
                <p>
                    255
                </p>
            </td>
        </tr>
    </tbody>
</table>
</p>
<p>
    <strong> </strong>
</p>
<p>
    <strong> </strong>
</p>
<p>
    <strong>&nbsp;&nbsp;&nbsp;3.1.2. Role Users Table</strong>
</p>
<p>
    <strong> </strong>
</p>
<p align="center">
<table border="1" cellspacing="0" cellpadding="0">
    <tbody>
        <tr>
            <td width="205" valign="top">
                <p align="center">
                    <strong>Attribute Name</strong>
                </p>
            </td>
            <td width="205" valign="top">
                <p align="center">
                    <strong>Attribute Type</strong>
                </p>
            </td>
            <td width="205" valign="top">
                <p align="center">
                    <strong>Attribute Size</strong>
                </p>
            </td>
        </tr>
        <tr>
            <td width="205" valign="top">
                <p>
                    role_id
                </p>
            </td>
            <td width="205" valign="top">
                <p>
                    int unsigned
                </p>
            </td>
            <td width="205" valign="top">
                <p>
                    10
                </p>
            </td>
        </tr>
        <tr>
            <td width="205" valign="top">
                <p>
                    user_id
                </p>
            </td>
            <td width="205" valign="top">
                <p>
                    int unsigned
                </p>
            </td>
            <td width="205" valign="top">
                <p>
                    10
                </p>
            </td>
        </tr>
    </tbody>
</table>
</p>
<p>
    <strong> </strong>
</p>
<p>
    <strong>&nbsp;&nbsp;&nbsp;3.1.3. User Type Table</strong>
</p>
<p align="center">
<table border="1" cellspacing="0" cellpadding="0">
    <tbody>
        <tr>
            <td width="205" valign="top">
                <p align="center">
                    <strong>Attribute Name</strong>
                </p>
            </td>
            <td width="205" valign="top">
                <p align="center">
                    <strong>Attribute Type</strong>
                </p>
            </td>
            <td width="205" valign="top">
                <p align="center">
                    <strong>Attribute Size</strong>
                </p>
            </td>
        </tr>
        <tr>
            <td width="205" valign="top">
                <p>
                    id
                </p>
            </td>
            <td width="205" valign="top">
                <p>
                    tinyint unsigned
                </p>
            </td>
            <td width="205" valign="top">
                <p>
                    3
                </p>
            </td>
        </tr>
        <tr>
            <td width="205" valign="top">
                <p>
                    name
                </p>
            </td>
            <td width="205" valign="top">
                <p>
                    varchar
                </p>
            </td>
            <td width="205" valign="top">
                <p>
                    100
                </p>
            </td>
        </tr>
        <tr>
            <td width="205" valign="top">
                <p>
                    active
                </p>
            </td>
            <td width="205" valign="top">
                <p>
                    tinyint unsigned
                </p>
            </td>
            <td width="205" valign="top">
                <p>
                    1
                </p>
            </td>
        </tr>
    </tbody>
</table>
</p>
<p>
    <strong>&nbsp;&nbsp;&nbsp;3.1.4. Users Table</strong>
</p>
<p>
    <strong> </strong>
</p>
<p align="center">
<table border="1" cellspacing="0" cellpadding="0">
    <tbody>
        <tr>
            <td width="205" valign="top">
                <p align="center">
                    <strong>Attribute Name</strong>
                </p>
            </td>
            <td width="205" valign="top">
                <p align="center">
                    <strong>Attribute Type</strong>
                </p>
            </td>
            <td width="205" valign="top">
                <p align="center">
                    <strong>Attribute Size</strong>
                </p>
            </td>
        </tr>
        <tr>
            <td width="205" valign="top">
                <p>
                    id
                </p>
            </td>
            <td width="205" valign="top">
                <p>
                    int unsigned
                </p>
            </td>
            <td width="205" valign="top">
                <p>
                    10
                </p>
            </td>
        </tr>
        <tr>
            <td width="205" valign="top">
                <p>
                    user_type_id
                </p>
            </td>
            <td width="205" valign="top">
                <p>
                    int unsigned
                </p>
            </td>
            <td width="205" valign="top">
                <p>
                    10
                </p>
            </td>
        </tr>
        <tr>
            <td width="205" valign="top">
                <p>
                    name
                </p>
            </td>
            <td width="205" valign="top">
                <p>
                    varchar
                </p>
            </td>
            <td width="205" valign="top">
                <p>
                    100
                </p>
            </td>
        </tr>
        <tr>
            <td width="205" valign="top">
                <p>
                    phone
                </p>
            </td>
            <td width="205" valign="top">
                <p>
                    varchar
                </p>
            </td>
            <td width="205" valign="top">
                <p>
                    60
                </p>
            </td>
        </tr>
        <tr>
            <td width="205" valign="top">
                <p>
                    email
                </p>
            </td>
            <td width="205" valign="top">
                <p>
                    varchar
                </p>
            </td>
            <td width="205" valign="top">
                <p>
                    100
                </p>
            </td>
        </tr>
        <tr>
            <td width="205" valign="top">
                <p>
                    password
                </p>
            </td>
            <td width="205" valign="top">
                <p>
                    varchar
                </p>
            </td>
            <td width="205" valign="top">
                <p>
                    60
                </p>
            </td>
        </tr>
        <tr>
            <td width="205" valign="top">
                <p>
                    active
                </p>
            </td>
            <td width="205" valign="top">
                <p>
                    tinyint unsigned
                </p>
            </td>
            <td width="205" valign="top">
                <p>
                    1
                </p>
            </td>
        </tr>
    </tbody>
</table>
</p>
<p>
    <strong> </strong>
</p>

***

<p>
    <strong>&nbsp;&nbsp;&nbsp;3.1.5. Categories Table</strong>
</p>
<p>
    <strong> </strong>
</p>
<p align="center">
<table border="1" cellspacing="0" cellpadding="0">
    <tbody>
        <tr>
            <td width="205" valign="top">
                <p align="center">
                    <strong>Attribute Name</strong>
                </p>
            </td>
            <td width="285" valign="top">
                <p align="center">
                    <strong>Attribute Type</strong>
                </p>
            </td>
            <td width="125" valign="top">
                <p align="center">
                    <strong>Attribute Size</strong>
                </p>
            </td>
        </tr>
        <tr>
            <td width="205" valign="top">
                <p>
                    id
                </p>
            </td>
            <td width="285" valign="top">
                <p>
                    int unsigned
                </p>
            </td>
            <td width="125" valign="top">
                <p>
                    10
                </p>
            </td>
        </tr>
        <tr>
            <td width="205" valign="top">
                <p>
                    name
                </p>
            </td>
            <td width="285" valign="top">
                <p>
                    varchar
                </p>
            </td>
            <td width="125" valign="top">
                <p>
                    150
                </p>
            </td>
        </tr>
        <tr>
            <td width="205" valign="top">
                <p>
                    description
                </p>
            </td>
            <td width="285" valign="top">
                <p>
                    varchar
                </p>
            </td>
            <td width="125" valign="top">
                <p>
                    255
                </p>
            </td>
        </tr>
        <tr>
            <td width="205" valign="top">
                <p>
                    picture
                </p>
            </td>
            <td width="285" valign="top">
                <p>
                    varchar
                </p>
            </td>
            <td width="125" valign="top">
                <p>
                    100
                </p>
            </td>
        </tr>
        <tr>
            <td width="205" valign="top">
                <p>
                    depth
                </p>
            </td>
            <td width="285" valign="top">
                <p>
                    Int unsigned
                </p>
            </td>
            <td width="125" valign="top">
                <p>
                    10
                </p>
            </td>
        </tr>
        <tr>
            <td width="205" valign="top">
                <p>
                    type
                </p>
            </td>
            <td width="285" valign="top">
                <p>
                    enum('classified','intern-search','service')
                </p>
            </td>
            <td width="125" valign="top">
                <p>
                    -
                </p>
            </td>
        </tr>
    </tbody>
</table>
</p>

<p align="center"><strong>12</strong></p>

***

<p>
    <strong>&nbsp;&nbsp;&nbsp;3.1.6. Companies Table</strong>
</p>
<p>
    <strong> </strong>
</p>
<p align="center">
<table border="1" cellspacing="0" cellpadding="0">
    <tbody>
        <tr>
            <td width="205" valign="top">
                <p align="center">
                    <strong>Attribute Name</strong>
                </p>
            </td>
            <td width="205" valign="top">
                <p align="center">
                    <strong>Attribute Type</strong>
                </p>
            </td>
            <td width="205" valign="top">
                <p align="center">
                    <strong>Attribute Size</strong>
                </p>
            </td>
        </tr>
        <tr>
            <td width="205" valign="top">
                <p>
                    id
                </p>
            </td>
            <td width="205" valign="top">
                <p>
                    int unsigned
                </p>
            </td>
            <td width="205" valign="top">
                <p>
                    10
                </p>
            </td>
        </tr>
        <tr>
            <td width="205" valign="top">
                <p>
                    user _id
                </p>
            </td>
            <td width="205" valign="top">
                <p>
                    int unsigned
                </p>
            </td>
            <td width="205" valign="top">
                <p>
                    10
                </p>
            </td>
        </tr>
        <tr>
            <td width="205" valign="top">
                <p>
                    category_id
                </p>
            </td>
            <td width="205" valign="top">
                <p>
                    int unsigned
                </p>
            </td>
            <td width="205" valign="top">
                <p>
                    10
                </p>
            </td>
        </tr>
        <tr>
            <td width="205" valign="top">
                <p>
                    category_name
                </p>
            </td>
            <td width="205" valign="top">
                <p>
                    varchar
                </p>
            </td>
            <td width="205" valign="top">
                <p>
                    200
                </p>
            </td>
        </tr>
        <tr>
            <td width="205" valign="top">
                <p>
                    category_description
                </p>
            </td>
            <td width="205" valign="top">
                <p>
                    varchar
                </p>
            </td>
            <td width="205" valign="top">
                <p>
                    200
                </p>
            </td>
        </tr>
        <tr>
            <td width="205" valign="top">
                <p>
                    category_website
                </p>
            </td>
            <td width="205" valign="top">
                <p>
                    varchar
                </p>
            </td>
            <td width="205" valign="top">
                <p>
                    200
                </p>
            </td>
        </tr>
        <tr>
            <td width="205" valign="top">
                <p>
                    logo
                </p>
            </td>
            <td width="205" valign="top">
                <p>
                    varchar
                </p>
            </td>
            <td width="205" valign="top">
                <p>
                    255
                </p>
            </td>
        </tr>
        <tr>
            <td width="205" valign="top">
                <p>
                    title
                </p>
            </td>
            <td width="205" valign="top">
                <p>
                    varchar
                </p>
            </td>
            <td width="205" valign="top">
                <p>
                    255
                </p>
            </td>
        </tr>
        <tr>
            <td width="205" valign="top">
                <p>
                    description
                </p>
            </td>
            <td width="205" valign="top">
                <p>
                    text
                </p>
            </td>
            <td width="205" valign="top">
                <p>
                    -
                </p>
            </td>
        </tr>
        <tr>
            <td width="205" valign="top">
                <p>
                    address
                </p>
            </td>
            <td width="205" valign="top">
                <p>
                    varchar
                </p>
            </td>
            <td width="205" valign="top">
                <p>
                    255
                </p>
            </td>
        </tr>
        <tr>
            <td width="205" valign="top">
                <p>
                    active
                </p>
            </td>
            <td width="205" valign="top">
                <p>
                    tinyint
                </p>
            </td>
            <td width="205" valign="top">
                <p>
                    1
                </p>
            </td>
        </tr>
    </tbody>
</table>
</p>
<p>
    <strong> </strong>
</p>
<p>
    <strong>&nbsp;&nbsp;&nbsp;3.1.7. Interview Table</strong>
</p>
<p>
    <strong> </strong>
</p>
<p align="center">
<table border="1" cellspacing="0" cellpadding="0">
    <tbody>
        <tr>
            <td width="205" valign="top">
                <p align="center">
                    <strong>Attribute Name</strong>
                </p>
            </td>
            <td width="205" valign="top">
                <p align="center">
                    <strong>Attribute Type</strong>
                </p>
            </td>
            <td width="205" valign="top">
                <p align="center">
                    <strong>Attribute Size</strong>
                </p>
            </td>
        </tr>
        <tr>
            <td width="205" valign="top">
                <p>
                    id
                </p>
            </td>
            <td width="205" valign="top">
                <p>
                    int unsigned
                </p>
            </td>
            <td width="205" valign="top">
                <p>
                    10
                </p>
            </td>
        </tr>
        <tr>
            <td width="205" valign="top">
                <p>
                    user _id
                </p>
            </td>
            <td width="205" valign="top">
                <p>
                    int unsigned
                </p>
            </td>
            <td width="205" valign="top">
                <p>
                    10
                </p>
            </td>
        </tr>
        <tr>
            <td width="205" valign="top">
                <p>
                    filename
                </p>
            </td>
            <td width="205" valign="top">
                <p>
                    varchar
                </p>
            </td>
            <td width="205" valign="top">
                <p>
                    255
                </p>
            </td>
        </tr>
        <tr>
            <td width="205" valign="top">
                <p>
                    active
                </p>
            </td>
            <td width="205" valign="top">
                <p>
                    tinyint
                </p>
            </td>
            <td width="205" valign="top">
                <p>
                    1
                </p>
            </td>
        </tr>
        <tr>
            <td width="205" valign="top">
                <p>
                    created_at
                </p>
            </td>
            <td width="205" valign="top">
                <p>
                    timestamp
                </p>
            </td>
            <td width="205" valign="top">
                <p>
                    -
                </p>
            </td>
        </tr>
        <tr>
            <td width="205" valign="top">
                <p>
                    uploaded_at
                </p>
            </td>
            <td width="205" valign="top">
                <p>
                    timestamp
                </p>
            </td>
            <td width="205" valign="top">
                <p>
                    -
                </p>
            </td>
        </tr>
    </tbody>
</table>
</p>

<p>
    <strong> </strong>
</p>

<p align="center"><strong>13</strong></p>

***
<p>
    <strong>3.2. </strong>
    <strong>Database Diagram</strong>
</p>
<p>
    <strong> </strong>
</p>
<p>
    <strong> </strong>
</p>
<p>
    <p align="center">
    <strong>
        <img
            width="436"
            height="509"
            src="http://i66.tinypic.com/e15iz7.jpg"
        />
    </strong>
</p>
</p>
<p>
    <strong> </strong>
</p>
<p>
    <p align="center">
    <i>Figure 1: Database Diagram</i>
    </p>
</p>

<p align="center"><strong>14</strong></p>

***

<p>
    <strong> </strong>
</p>

<p>
    <strong>4. </strong>
    <strong>Sequence Diagrams</strong>
</p>
<p>
    <strong> </strong>
</p>
<p>
    <strong>&nbsp;4.1. </strong>
    <strong>Login to Web Application</strong>
</p>
<p>
    <strong> </strong>
</p>
<p>
    </p>
<p align="center">
    <strong> </strong>
    <strong>
        <img
            width="605"
            height="500"
            src="http://i66.tinypic.com/2pzbeph.jpg"
        />
    </strong>
    <strong></strong>
</p>
<p>
    <strong> </strong>
</p>
<p align="center">
    <i>Figure 2: Login to Web Application Interface for Admin</i>
</p>
<p>
    &nbsp;&nbsp;As in figure 2, system admin enters ID information in the Web application
    interface, than Web Application Interface sends information to the database
    system. If information confirms in database system, returns to the Web
    application interface. Than system admin logins to the platform.
</p>

<p align="center"><strong>15</strong></p>

***

<p>
    <strong>&nbsp;4.2. </strong>
    <strong>Add Company</strong>
</p>
<p>
    <strong> </strong>
</p>
<p>
    <p align="center">
    <strong>
        <img
            width="605"
            height="500"
            src="http://i68.tinypic.com/2cz2ag9.jpg"
        />
    </strong>
    <strong></strong>
</p>
</p>
<p>
    <strong> </strong>
</p>
<p align="center">
    <i>Figure 3: Add Company</i>
</p>
<p>
    &nbsp;&nbsp;As in figure 3, system administrator clicks the “Add” button. Than types
    information about new company and clicks to the “Save” button. New company
    information request to send to database system and processes it.
    Information added by database system. New company created and added in
    company list.
</p>

<p align="center"><strong>16</strong></p>

***

<p>
    <strong>&nbsp;4.3. </strong>
    <strong>Remove Company</strong>
</p>
<p>
    <strong> </strong>
</p>
<p>
    <p align="center">
    <strong>
        <img
            width="605"
            height="500"
            src="http://i66.tinypic.com/34471ig.jpg"
        />
    </strong>
    <strong></strong>
</p>
</p>
<p>
    <strong> </strong>
</p>
<p align="center">
    <i>Figure 4: Remove Company</i>
</p>
<p>
    &nbsp;&nbsp;As in figure 4, system admin clicks the company list for see all company
    list. Company list request sent to database system and it returns to Web
    interface with company list. Admin selects the company Remove request sent
    to database system and removes the company. Than records modified by
    database system. Selected company marks as removed and removed from list.
</p>

<p align="center"><strong>17</strong></p>

***

<p>
    <strong>&nbsp;4.4. </strong>
    <strong> Register to Web Application</strong>
</p>

<p>
    <strong> </strong>
</p>
<p>
    <strong>
        <p align="center">
        <img
            width="605"
            height="498"
            src="http://i65.tinypic.com/2ujjnee.jpg"
        />
    </strong>
    <strong></strong>
</p>
<p>
    <strong> </strong>
</p>
<p align="center">
    <i>Figure 5: Register to Web Application Interface</i>
</p>
<p>
    &nbsp;&nbsp;As in figure 5, user indicates the personal information like as username,
    password and email address. After submits the system sends information to
    database system. Database verifies the information. If there is matched
    information, database system confirms the verification and returns to
    platform.
</p>

<p align="center"><strong>18</strong></p>

***

<p>
    <strong>&nbsp;4.5. </strong>
    <strong> Login to Web Application</strong>
</p>
<p>
    <strong> </strong>
</p>
<p>
    <strong>
        <p align="center">
        <img
            width="605"
            height="498"
            src="http://i66.tinypic.com/zx2o9c.jpg"
        />
    </strong>
</p>
    <strong></strong>
</p>

<p>
    <strong> </strong>
</p>
<p align="center">
    <i>Figure 6: Login to Web Application</i>
</p>
<p>
    &nbsp;&nbsp;As in figure 6, user enters information in web application interface, than
    system sends this information to database system. If there are matches with
    information in database system, returns to web application. Than the user
    login to web application.
</p>

<p align="center"><strong>19</strong></p>

***

<p>
    <strong>&nbsp;4.6. </strong>
    <strong> Fill the Information</strong>
</p>
<p>
    <strong> </strong>
</p>
<p>
    <p align="center">
    <strong>
        <img
            width="605"
            height="498"
            src="http://i66.tinypic.com/2iv03dj.jpg"
        />
    </strong>
    <strong></strong>
<p>
    <strong> </strong>
</p>
<p align="center">
    <i>Figure 7: Fill the Information</i>
</p>
</p>
<p>
    &nbsp;&nbsp;As in figure 7, user enters student information in web application
    interface and updates it, than system sends this information to database
    system. The system updates user’s information and returns to user interface
    with confirmed verification.
</p>
</p>

<p align="center"><strong>20</strong></p>

***

<p>
    <strong>&nbsp;4.7. </strong>
    <strong> Search Company</strong>
</p>
<p>
    <strong> </strong>
</p>
<p>
    <strong>
        <p align="center">
        <img
            width="605"
            height="498"
            src="http://i66.tinypic.com/fzaetu.jpg"
        />
    </strong>
</p>
    <strong></strong>
</p>
<p>
    <strong> </strong>
</p>
<p align="center">
    <i>Figure 8: Search Company</i>
</p>
<p>
    &nbsp;&nbsp;As in figure 8, user types keywords or selects criteria on search bar.
    Keywords arrived to database system and information queried. If there are
    matched information on database system, returns queried information to web
    application. Than system, shows matched company on page.
</p>

<p align="center"><strong>21</strong></p>

***

<p>
    <strong>&nbsp;4.8. </strong>
    <strong> Select Company</strong>
</p>
<p>
    <strong> </strong>
</p>
<p>
    <strong>
        <p align="center">
        <img
            width="605"
            height="498"
            src="http://i65.tinypic.com/23w0eu8.jpg"
        />
    </strong>
</p>
    <strong></strong>
</p>
<p>
    <strong> </strong>
</p>
<p align="center">
    <i>Figure 9: Select Company</i>
</p>
<p>
    &nbsp;&nbsp;As in figure 9, user select a company on shown list. Than the system,
    request company’s information from database and information queried. After
    then, database company information returns to user interface. Finally,
    shows company information on user interface.
</p>

<p align="center"><strong>22</strong></p>

***

<p>
    <strong>&nbsp;4.9. </strong>
    <strong> Interview</strong>
</p>
<p>
    <strong> </strong>
</p>
<p>
    <strong>
        <p align="center">
        <img
            width="605"
            height="498"
            src="http://i66.tinypic.com/wrc8ex.jpg"
        />
    </strong>
</p>
    <strong></strong>
</p>
<p>
    <strong> </strong>
</p>
<p align="center">
    <i>Figure 10: Interview</i>
</p>
<p>
    &nbsp;&nbsp;As in figure 10, user clicks interview from the selected company. System
    requests company’s interview from database system and returns to user
    interface with company’s interview. The user fills in form according to
    interview type and submits. Than the system adds user’s interview report to
    database system. After all this time, shows success message to user
    interface.
</p>

<p align="center"><strong>23</strong></p>

***

<p>
    <strong>&nbsp;4.10. </strong>
    <strong>Check Interview</strong>
</p>
<p>
    <strong> </strong>
</p>
<p>
    <strong>
        <p align="center">
        <img
            width="604"
            height="461"
            src="http://i64.tinypic.com/33x9404.jpg"
        />
    </strong>
</p>
    <strong></strong>
</p>
<p>
    <strong> </strong>
</p>
<p align="center">
    <i>Figure 11: Check Interview</i>
</p>
<p>
    &nbsp;&nbsp;As in figure 11, company administrator clicks the view interview reports
    list. System requests for view interview reports from database system and
    returns to company administrator interface with interview report list. Than
    company administrator selects one of user’s interview form. After, system
    requests user’s interview report from database system and returns to
    company administrator interface with user’s interview report. After then,
    company administrator checks the interview report and evaluates it. After
    all this time, system adds result information to database system. Finally,
    shows success message in company administrator interface.
</p>

<p align="center"><strong>24</strong></p>

***

<p>
    <strong>&nbsp;4.11. </strong>
    <strong>Send Feedback</strong>
</p>
<p>
    <strong> </strong>
</p>
<p>
    <strong>
        <p align="center">
        <img
            width="605"
            height="334"
            src="http://i68.tinypic.com/x0qz9f.jpg"
        />
    </strong>
    <strong></strong>
</p>
</p>
<p>
    <strong> </strong>
</p>
<p align="center">
    <i>Figure 12: Send Feedback</i>
</p>
<p>
    &nbsp;&nbsp;As in figure 12, company administrator completes the interview evaluate and
    approves interview evaluate. Than system, saves evaluate records and
    modified to database system. After then, system sends evaluate feedback to
    user interface. Finally, shows success message to company administrator
    interface.
</p>

<p align="center"><strong>25</strong></p>

***

<p>
    <strong>5. </strong>
    <strong>User Interface Design</strong>
</p>
<p>
    <strong> </strong>
</p>
<p>
    <strong>&nbsp;5.1. </strong>
    <strong>Overview of User Interface</strong>
</p>
<p>
    <strong> </strong>
</p>
<p>
    &nbsp;&nbsp;The system administrator will be able to use web application to configure
    the website and add company, remove company, view company list and view
    user list. Company administrator will able to use web application to view
    interview reports, check interview reports, evaluate interview reports and
    send feedback to user.
</p>

<p>
    <strong>&nbsp;5.2. </strong>
    <strong>Web Interface Objects and Actions</strong>
</p>
<p>
    <strong> </strong>
</p>
<p>
    <strong>&nbsp;&nbsp;5.2.1. </strong>
    <strong>Administrator Login Interface</strong>
</p>
<p>
    <strong> </strong>
</p>
<p>
    <strong>
        <p align="center">
        <img
            width="604"
            height="359"
            src="http://i63.tinypic.com/e7ypoh.jpg"
        />
    </strong>
    <strong></strong>
</p>
</p>
<p align="center">
    <i>Figure 13: Admin Login Interface</i>
</p>
<p>
    &nbsp;&nbsp;As in figure 13, Administrator Login interface for “Internship Management
    System” includes two type input for email and password, checkbox for
    remember, and Login button. Admin types email and password and clicks Login
    button than the system checks on database system and if there is match
    credential than redirects to Admin Dashboard Interface.
</p>

<p align="center"><strong>26</strong></p>

***

<p>
    <strong>&nbsp;&nbsp;5.2.2. </strong>
    <strong>Admin Dashboard Interface</strong>
</p>
<p>
    <strong> </strong>
</p>
<p>
    <strong>
        <p align="center">
        <img
            width="605"
            height="300"
            src="http://i65.tinypic.com/ekn5fb.jpg"
        />
    </strong>
</p>
    <strong></strong>
</p>
<p>
    <strong> </strong>
</p>
<p align="center">
    <i>Figure 14: Admin Dashboard Interface</i>
</p>
<p>
    &nbsp;&nbsp;As in figure 14, Administrator can manage whole web application that manage
    complete company section like add, remove, edit Company’s information.
    Administrator can view the user’s applications for each company.
</p>

<p align="center"><strong>27</strong></p>

***

<p>
    <strong>&nbsp;&nbsp;5.2.3. </strong>
    <strong>Admin Add Company Interface</strong>
</p>
<p>
    <strong> </strong>
</p>
<p>
    <strong>
        <p align="center">
        <img
            width="605"
            height="301"
            src="http://i66.tinypic.com/30sy6o4.jpg"
        />
    </strong>
</p>
    <strong></strong>
</p>
<p>
    <strong> </strong>
</p>
<p align="center">
    <i>Figure 15: Admin Add Company Interface</i>
</p>
<p>
    &nbsp;&nbsp;As in figure 15, administrator clicks the “Add” button. Than in new page,
    types about company name, company description, company website, location,
    city, phone number, uploads company’s logo, and clicks to the “Submit”
    button. After submits the system sends information to database system.
</p>

<p align="center"><strong>28</strong></p>

***

<p>
    <strong>&nbsp;&nbsp;5.2.4. </strong>
    <strong>Admin Remove Company Interface</strong>
</p>
<p>
    <strong> </strong>
</p>
<p>
    <strong>
        <p align="center">
        <img
            width="605"
            height="301"
            src="http://i66.tinypic.com/2mdlxxk.jpg"
        />
    </strong>
</p>
    <strong></strong>
</p>
<p>
    <strong> </strong>
</p>
<p align="center">
    <i>Figure 16: Admin Remove Company Interface</i>
</p>
<p>
    &nbsp;&nbsp;As in figure 16, system admin clicks the company list for see all company
    list. Than returns to dashboard interface with company list. Admin selects
    the company and actions Delete button, than system ask to approve. After
    approves the system removes the company. Selected company marks as removed
    and removed from list.
</p>

<p align="center"><strong>29</strong></p>

***

<p>
    <strong>&nbsp;&nbsp;5.2.5. </strong>
    <strong>User Register Interface</strong>
</p>
<p>
    <p align="center">
    <strong>
        <img
            width="605"
            height="301"
            src="http://i63.tinypic.com/2qir12g.jpg"
        />
    </strong>
</p>
    <strong></strong>
</p>
<p>
    <strong> </strong>
</p>
<p align="center">
    <i>Figure 17: User Register Interface</i>
</p>
<p>
    &nbsp;&nbsp;As in figure 17, there are necessary four input area that name, phone,
    email and password and there is one “Register” button. After guest fill in
    information and clicks “Register” button, becomes User and redirect to
    Login interface.
</p>

<p align="center"><strong>30</strong></p>

***

<p>
    <strong>&nbsp;&nbsp;5.2.6. </strong>
    <strong>User Login Interface</strong>
</p>
<p>
    <strong> </strong>
</p>
<p>
    <p align="center">
    <strong>
        <img
            width="605"
            height="358"
            src="http://i64.tinypic.com/a5chnk.jpg"
        />
    </strong>
</p>
    <strong></strong>
</p>
<p align="center">
    <i>Figure 18: User Login Interface</i>
</p>
<p>
    &nbsp;&nbsp;As in figure 18, user enters email address and password and clicks Login.
    After redirects to User Profile interface. If user do not have an account,
    can click “Sign Up” button and redirects Register interface.
</p>

<p align="center"><strong>31</strong></p>

***

<p>
    <strong>&nbsp;&nbsp;5.2.7. </strong>
    <strong>User Profile Interface</strong>
</p>
<p>
    <strong> </strong>
</p>
<p>
    <strong>
        <p align="center">
        <img
            width="604"
            height="447"
            src="http://i63.tinypic.com/f2ofb7.jpg"
        />
    </strong>
    <strong></strong>
</p>
</p>
<p>
    <strong> </strong>
</p>
<p align="center">
    <i>Figure 19: User Profile Interface</i>
</p>
<p>
    &nbsp;&nbsp;As in figure 19, there are details that gender type, name, email, interview
    for resume, phone number and about. In addition, there is a hide option to
    hide number. User fills the information and clicks Update button. In left
    section, user can see the companies he/she searched before and favorite
    companies. In addition, the user will receive approval that applied for the
    company before.
</p>

<p align="center"><strong>32</strong></p>

***

<p>
    <strong>&nbsp;&nbsp;5.2.8. </strong>
    <strong> User Main Page Interface</strong>
</p>
<p>
    <strong> </strong>
</p>
<p>
    <strong>
        <p align="center">
        <img
            width="604"
            height="414"
            src="http://i65.tinypic.com/xnywcy.jpg"
        />
    </strong>
</p>
    <strong></strong>
</p>
<p>
    <strong> </strong>
</p>
<p align="center">
    <i>Figure 20: User Main Page Interface</i>
</p>
<p>
    &nbsp;&nbsp;As in figure 20, after login user can perform following actions that,
    search with keywords for company or select category for company, view
    company information.
</p>

<p align="center"><strong>33</strong></p>

***

<p>
    <strong>&nbsp;&nbsp;5.2.9. </strong>
    <strong>User Search/Select Company Interface</strong>
</p>
<p>
    <strong> </strong>
</p>
<p>
    <strong>
        <p align="center">
        <img
            width="605"
            height="422"
            src="http://i63.tinypic.com/2qt8xts.jpg"
        />
    </p>
    </strong>
    <strong></strong>
</p>
<p>
    <strong> </strong>
</p>
<p align="center">
    <i>Figure 21: User Search/Select Company Interface</i>
</p>
<p>
    &nbsp;&nbsp;As in figure 21, the user fills the criteria area or types keyword/s for
    search. Than clicks search button or press “Enter” key. The system checks
    on database for checklist or keyword/s that entered than shows best match
    company list if there are matches. The user selects the company and he/she
    will be able to choose according to his/her preference. Finally, redirects
    to company information.
</p>

<p align="center"><strong>34</strong></p>

***

<p>
    <strong>&nbsp;&nbsp;5.2.10. </strong>
    <strong> Company Information Interface</strong>
</p>
<p>
    <strong> </strong>
</p>
<p>
    <strong>
        <p align="center">
        <img
            width="604"
            height="460"
            src="http://i66.tinypic.com/2002npg.jpg"
        />
    </strong>
</p>
    <strong></strong>
</p>
<p>
    <strong> </strong>
</p>
<p align="center">
    <i>Figure 22: Company Information Interface</i>
</p>
<p>
    &nbsp;&nbsp;As in figure 22, user selects a company on shown list. Than the system,
    request company’s information from database and then company information
    returns to interface than shows company information on user interface. User
    clicks the Apply button for interview than redirects to sets interview for
    the user.
</p>

<p align="center"><strong>35</strong></p>

***

<p>
    <strong>&nbsp;&nbsp;5.2.11. </strong>
    <strong> User Interview Interface</strong>
</p>
<p>
    <strong> </strong>
</p>
<p>
    <strong>
        <p align="center">
        <img
            width="605"
            height="464"
            src="http://i64.tinypic.com/2cqxsle.jpg"
        />
    </strong>
</p>
    <strong></strong>
</p>
<p>
    <strong> </strong>
</p>
<p align="center">
    <i>Figure 23: User Interview Interface</i>
</p>
<p>
    &nbsp;&nbsp;As in figure 23, the user clicks Apply for according to interview type that
    are assignment, quiz, coding etc. from selected company. The user fills the
    form about specialty area and upload resumes than user clicks Send message
    button. Finally, system sends the interview form to company administrator
    dashboard.
</p>

<p align="center"><strong>36</strong></p>

***

<p>
    <strong>&nbsp;&nbsp;5.2.12. </strong>
    <strong> Company Administrator Dashboard Interface</strong>
</p>
<p>
    <strong> </strong>
</p>
<p>
    <strong>
        <p align="center">
        <img
            width="605"
            height="300"
            src="http://i67.tinypic.com/2njaq7r.jpg"
        />
    </strong>
</p>
    <strong></strong>
</p>
<p>
    <strong> </strong>
</p>
<p align="center">
    <i>Figure 24: Company Administrator Dashboard Interface</i>
</p>
<p>
    &nbsp;&nbsp;As in figure 24, Company administrator can manage whole company application
    that view the user’s applications for each company, can see and download
    the user’s interview report, can review and evaluate the interview reports
    and can approve the user’s report and send message to any user.
</p>

<p align="center"><strong>37</strong></p>

***

<p>
    <strong>&nbsp;&nbsp;5.10.13.</strong>
    <strong> Company Administrator Check/Feedback Interface</strong>
</p>
<p>
    <strong> </strong>
</p>
<p>
    <strong>
        <p align="center">
        <img
            width="605"
            height="301"
            src="http://i67.tinypic.com/adyx5h.jpg"
        />
    </strong>
</p>
    <strong></strong>
</p>
<p>
    <strong> </strong>
</p>
<p align="center">
    <i>Figure 25: Company Administrator Check/Feedback Interface</i>
</p>
<p>
    &nbsp;&nbsp;As in figure 25, the company administrator views interview reports from
    user list and downloads one of the student’s report. After than when
    company administrator completed review and evaluate, can approval or reject
    the interview reports. After all this time, the company administrator sends
    feedback to user and the system sends a notification about pending approval
    to user profile interface.
</p>

<p align="center"><strong>38</strong></p>

***

<div>
    <h1>
        6. Test Design Specifications and Test Cases
    </h1>
    <h2>
        <a name="Intro">6.1 Introduction </a>
    </h2>
    <h2>
        <a name="VersionControl">6.1.1 Version Control</a>
    </h2>
    <table border="1" cellspacing="0" cellpadding="0">
        <tbody>
            <tr>
                <td width="114" valign="top">
                    <p align="center">
                        <strong>Version No</strong>
                    </p>
                </td>
                <td width="407" valign="top">
                    <p align="center">
                        <strong>Description of Changes</strong>
                    </p>
                </td>
                <td width="124" valign="top">
                    <p align="center">
                        <strong>Date</strong>
                    </p>
                </td>
            </tr>
            <tr>
                <td width="114" valign="top">
                    <p align="center">
                        1.0
                    </p>
                </td>
                <td width="407" valign="top">
                    <p>
                        First Version
                    </p>
                </td>
                <td width="124" valign="top">
                    <p>
                        Oct 23, 2017
                    </p>
                </td>
            </tr>
        </tbody>
    </table>
    <h2>
        <a name="_Toc442966173">6.1.2 Overview</a>
    </h2>
    <p>
        The use case of Internship Management System users namely participant,
        company administrator and system administrator which has been
        determined in SRS document will be tested.
    </p>
    <h2>
        <a name="_Toc442966174">6.1.3 Scope</a>
    </h2>
    <p>
        This document includes the test plan of use cases, test design
        specifications and test cases correspond to test plan.
    </p>
    <h2>
        <a name="_Toc442966175">6.1.4 Terminology</a>
    </h2>
    <table border="1" cellspacing="0" cellpadding="0">
        <thead>
            <tr>
                <td width="163">
                    <p>
                        <strong>Acronym</strong>
                    </p>
                </td>
                <td width="427">
                    <p>
                        <strong>Definition</strong>
                    </p>
                </td>
            </tr>
        </thead>
        <tbody>
            <tr>
                <td width="163" valign="top">
                    <p>
                        UI
                    </p>
                </td>
                <td width="427" valign="top">
                    <p>
                        User Interface
                    </p>
                </td>
            </tr>
            <tr>
                <td width="163" valign="top">
                    <p>
                        CAI
                    </p>
                </td>
                <td width="427" valign="top">
                    <p>
                        Company Administrator Interface
                    </p>
                </td>
            </tr>
            <tr>
                <td width="163" valign="top">
                    <p>
                        SAI
                    </p>
                </td>
                <td width="427" valign="top">
                    <p>
                        System Administrator Interface
                    </p>
                </td>
            </tr>
        </tbody>
    </table>
    <h1>
    </h1>
<p>
    <h2>
        <a name="_Ref68518464">6.2 FEATURES TO BE TESTED</a>
    </h2>
    <p>
        This section lists and gives a brief description of all the major
        features to be tested. For each major feature there will be a Test
        Design Specification added at the end of this document.
    </p>
    <h2>
        <a name="_Toc442966177">6.2.1 User Interface (UI)</a>
        <em> </em>
    </h2>
    <p>
        In this project, User Interface constituents are used. The UI part is
        divided into six parts which are Register, Login, Fill the Information,
        Search Company, Select Company and Interview. Every part of the UI also
        includes smaller parts and includes test of functions of UI components
        which are used in this project such as panel, button, search, etc. The
        participant shall sign in to account, if there is no account, they will
        be registered. Then the participant shall fill in the student
        information. After selecting specialty area, browsing through
        categories, exploring by field of study, the list will come up with
        appropriate companies and selects a company if it has a quota. An
        interview shall be displayed to the participant and it will be expected
        from the participant to upload assignments and if necessary take a quiz
        or coding. Testing of the stated requirements will occur in this
        document.
    </p>

<p align="center"><strong>39</strong></p>

***
<p>
    <h2>
        <a name="_Toc442966178">6.2.2 Company Administrator Interface (CAI)</a>
    </h2>
    <p>
        This part includes test cases and test plan of Company Administrator
        Interface. In this interface, participant shall review and evaluate
        user’s interview reports and shall send feedback and approve. The
        testing of these requirements will also occur in this document.
    </p>
    <h2>
        6.2.3 System Administrator Interface (SAI)
    </h2>
    <p>
        This part includes test cases and test plan of System Administrator
        Interface. It includes Add Company and Remove Company. The participant
        shall add a new company and create new account for company
        administrator, also remove companies in the list and accounts. Testing
        of the stated requirements will occur in this document.
    </p>
    <h1>
        <a name="_Toc442966180">6.3. ITEM PASS/FAIL CRITERIA</a>
    </h1>
    <h2>
        <a name="_Toc442966181"></a>
        <a name="_Toc262223609">6.3.1 Exit Criteria</a>
    </h2>
    <ul>
        <li>
            100% of the test cases are executed
        </li>
        <li>
            95% of the test cases passed
        </li>
        <li>
            All High and Medium Priority test cases passed
        </li>
    </ul>
    <h1>
        <a name="_Toc442966182">4. REFERENCES</a>
    </h1>
    <p>
        [1] P201623 _SRS_V1.1, May 7, 2017
    </p>
    <p>
        <a name="_Ref67983807">[2] P201623 _SDD_V1.1, May 7, 20</a>
        17
    </p>
</div>
</p>
<strong>
    <br clear="all"/>
</strong>

<p align="center"><strong>40</strong></p>

***

<h1>
    <a name="_Toc442966183">6.4. TEST DESIGN SPECIFICATIONS</a>
</h1>
<h2>
    <a name="_Toc442966184">6.4.1 User Interface (UI)</a>
</h2>
<p>
    <strong> </strong>
</p>
<h3>
    <a name="_Toc442966185">6.4.1.1 Sub features to be tested</a>
</h3>
<h4>
    6.4.1.1.1 Register (UI.RG)
</h4>
<p>
    The participant can indicate his/her personal information to login the
    system.
</p>
<h4>
    6.4.1.1.2 Login (UI.LG)
</h4>
<p>
    The participant has to login the web application system by entering email
    and password.
</p>
<h4>
    6.4.1.1.3 Fill the Information (UI.FI)
</h4>
<p>
    The participant can fill the necessary student information.
</p>
<h4>
    6.4.1.1.4 Search Company (UI.SEAC)
</h4>
<p>
    The participant can select specialty area, search the company he/she wants
    to do an internship.
</p>
<h4>
    6.4.1.1.5 Select Company (UI.SELC)
</h4>
<p>
    The participant can select the specialty area, browsing through categories,
    exploring by field of study, the list will come up with appropriate
    companies and select a company if the company has a quota.
</p>
<h4>
    6.4.1.1.6 Interview (UI.IV)
</h4>
<p>
    The participant can interview like assignment/quiz, software coding, etc.
    with the selected company for an internship at online.
</p>
<h4>
    6.4.1.1.7 Confirmation (UI.CNF)
</h4>
<p>
    The participant can confirm after company administrator’s internship
    confirmation for company.
</p>

<p align="center"><strong>41</strong></p>

***

<h3>
    <a name="_Toc442966186">6.4.1.2 Test Cases</a>
</h3>
<p>
    Here list all the related test cases for this feature
</p>
<p>
    <strong> </strong>
</p>
<table border="1" cellspacing="0" cellpadding="0">
    <tbody>
        <tr>
            <td width="92">
                <p align="center">
                    <strong>TC ID</strong>
                </p>
            </td>
            <td width="151">
                <p align="center">
                    <strong>Requirements</strong>
                </p>
            </td>
            <td width="69">
                <p align="center">
                    <strong>Priority</strong>
                </p>
            </td>
            <td width="603">
                <p align="center">
                    <strong>Scenario Description</strong>
                </p>
            </td>
        </tr>
        <tr>
            <td width="92">
                <p align="center">
                    UI.RG.01
                </p>
            </td>
            <td width="151">
                <p align="center">
                    3.1
                </p>
            </td>
            <td width="69">
                <p align="center">
                    H
                </p>
            </td>
            <td width="603">
                <p>
                    Enter a valid user email and password.
                </p>
            </td>
        </tr>
        <tr>
            <td width="92">
                <p align="center">
                    UI.RG.02
                </p>
            </td>
            <td width="151">
                <p align="center">
                    3.1
                </p>
            </td>
            <td width="69">
                <p align="center">
                    H
                </p>
            </td>
            <td width="603">
                <p>
                    Enter a invalid user email.
                </p>
            </td>
        </tr>
    </tbody>
</table>
<table border="1" cellspacing="0" cellpadding="0">
    <tbody>
        <tr>
            <td width="92">
                <p align="center">
                    <strong>TC ID</strong>
                </p>
            </td>
            <td width="151">
                <p align="center">
                    <strong>Requirements</strong>
                </p>
            </td>
            <td width="69">
                <p align="center">
                    <strong>Priority</strong>
                </p>
            </td>
            <td width="603">
                <p align="center">
                    <strong>Scenario Description</strong>
                </p>
            </td>
        </tr>
        <tr>
            <td width="92">
                <p align="center">
                    UI.LG.01
                </p>
            </td>
            <td width="151">
                <p align="center">
                    3.1
                </p>
            </td>
            <td width="69">
                <p align="center">
                    H
                </p>
            </td>
            <td width="603">
                <p>
                    Enter a valid email and password.
                </p>
            </td>
        </tr>
        <tr>
            <td width="92">
                <p align="center">
                    UI.LG.02
                </p>
            </td>
            <td width="151">
                <p align="center">
                    3.1
                </p>
            </td>
            <td width="69">
                <p align="center">
                    H
                </p>
            </td>
            <td width="603">
                <p>
                    Enter a valid email and invalid password.
                </p>
            </td>
        </tr>
    </tbody>
</table>
<table border="1" cellspacing="0" cellpadding="0">
    <tbody>
        <tr>
            <td width="92">
                <p align="center">
                    <strong>TC ID</strong>
                </p>
            </td>
            <td width="151">
                <p align="center">
                    <strong>Requirements</strong>
                </p>
            </td>
            <td width="69">
                <p align="center">
                    <strong>Priority</strong>
                </p>
            </td>
            <td width="603">
                <p align="center">
                    <strong>Scenario Description</strong>
                </p>
            </td>
        </tr>
        <tr>
            <td width="92">
                <p align="center">
                    UI.FI.01
                </p>
            </td>
            <td width="151">
                <p align="center">
                    3.1
                </p>
            </td>
            <td width="69">
                <p align="center">
                    H
                </p>
            </td>
            <td width="603">
                <p>
                    Enter a valid personal information.
                </p>
            </td>
        </tr>
        <tr>
            <td width="92">
                <p align="center">
                    UI.FI.02
                </p>
            </td>
            <td width="151">
                <p align="center">
                    3.1
                </p>
            </td>
            <td width="69">
                <p align="center">
                    H
                </p>
            </td>
            <td width="603">
                <p>
                    Enter a blank personal information.
                </p>
            </td>
        </tr>
    </tbody>
</table>

<p align="center"><strong>42</strong></p>

***

<table border="1" cellspacing="0" cellpadding="0">
    <tbody>
        <tr>
            <td width="92">
                <p align="center">
                    <strong>TC ID</strong>
                </p>
            </td>
            <td width="151">
                <p align="center">
                    <strong>Requirements</strong>
                </p>
            </td>
            <td width="69">
                <p align="center">
                    <strong>Priority</strong>
                </p>
            </td>
            <td width="603">
                <p align="center">
                    <strong>Scenario Description</strong>
                </p>
            </td>
        </tr>
        <tr>
            <td width="92">
                <p align="center">
                    UI.SEAC.01
                </p>
            </td>
            <td width="151">
                <p align="center">
                    3.1
                </p>
            </td>
            <td width="69">
                <p align="center">
                    H
                </p>
            </td>
            <td width="603">
                <p>
                    Select completely specialty area, location, time. After
                    selecting, company list will be displayed.
                </p>
            </td>
        </tr>
        <tr>
            <td width="92">
                <p align="center">
                    UI.SEAC.02
                </p>
            </td>
            <td width="151">
                <p align="center">
                    3.1
                </p>
            </td>
            <td width="69">
                <p align="center">
                    H
                </p>
            </td>
            <td width="603">
                <p>
                    Select incompletely specialty area, location, time. After
                    selecting, company list will be displayed.
                </p>
            </td>
        </tr>
        <tr>
            <td width="92">
                <p align="center">
                    UI.SEAC.03
                </p>
            </td>
            <td width="151">
                <p align="center">
                    3.1
                </p>
            </td>
            <td width="69">
                <p align="center">
                    H
                </p>
            </td>
            <td width="603">
                <p>
                    Select empty. After selecting, company list will not be
                    displayed.
                </p>
            </td>
        </tr>
    </tbody>
</table>
<table border="1" cellspacing="0" cellpadding="0">
    <tbody>
        <tr>
            <td width="92">
                <p align="center">
                    <strong>TC ID</strong>
                </p>
            </td>
            <td width="151">
                <p align="center">
                    <strong>Requirements</strong>
                </p>
            </td>
            <td width="69">
                <p align="center">
                    <strong>Priority</strong>
                </p>
            </td>
            <td width="603">
                <p align="center">
                    <strong>Scenario Description</strong>
                </p>
            </td>
        </tr>
        <tr>
            <td width="92">
                <p align="center">
                    UI.SELC.01
                </p>
            </td>
            <td width="151">
                <p align="center">
                    3.1
                </p>
            </td>
            <td width="69">
                <p align="center">
                    H
                </p>
            </td>
            <td width="603">
                <p>
                    Select a company in list. After selecting, company
                    information will be displayed.
                </p>
            </td>
        </tr>
    </tbody>
</table>
<table border="1" cellspacing="0" cellpadding="0">
    <tbody>
        <tr>
            <td width="92">
                <p align="center">
                    <strong>TC ID</strong>
                </p>
            </td>
            <td width="151">
                <p align="center">
                    <strong>Requirements</strong>
                </p>
            </td>
            <td width="69">
                <p align="center">
                    <strong>Priority</strong>
                </p>
            </td>
            <td width="603">
                <p align="center">
                    <strong>Scenario Description</strong>
                </p>
            </td>
        </tr>
        <tr>
            <td width="92">
                <p align="center">
                    UI.IV.01
                </p>
            </td>
            <td width="151">
                <p align="center">
                    3.1
                </p>
            </td>
            <td width="69">
                <p align="center">
                    H
                </p>
            </td>
            <td width="603">
                <p>
                    Apply the interview like assigment, quiz, coding, etc. with
                    the selected company, if it has a quota.
                </p>
            </td>
        </tr>
        <tr>
            <td width="92">
                <p align="center">
                    UI.IV.02
                </p>
            </td>
            <td width="151">
                <p align="center">
                    3.1
                </p>
            </td>
            <td width="69">
                <p align="center">
                    H
                </p>
            </td>
            <td width="603">
                <p>
                    Can’t apply the interview with selected company, if it has
                    no quota.
                </p>
            </td>
        </tr>
    </tbody>
</table>
<table border="1" cellspacing="0" cellpadding="0">
    <tbody>
        <tr>
            <td width="92">
                <p align="center">
                    <strong>TC ID</strong>
                </p>
            </td>
            <td width="151">
                <p align="center">
                    <strong>Requirements</strong>
                </p>
            </td>
            <td width="69">
                <p align="center">
                    <strong>Priority</strong>
                </p>
            </td>
            <td width="603">
                <p align="center">
                    <strong>Scenario Description</strong>
                </p>
            </td>
        </tr>
        <tr>
            <td width="92">
                <p align="center">
                    UI.CNF.01
                </p>
            </td>
            <td width="151">
                <p align="center">
                    3.1
                </p>
            </td>
            <td width="69">
                <p align="center">
                    H
                </p>
            </td>
            <td width="603">
                <p>
                    Confirm after company administrator’s internship
                    confirmation for company.
                </p>
            </td>
        </tr>
        <tr>
            <td width="92">
                <p align="center">
                    UI.CNF.02
                </p>
            </td>
            <td width="151">
                <p align="center">
                    3.1
                </p>
            </td>
            <td width="69">
                <p align="center">
                    H
                </p>
            </td>
            <td width="603">
                <p>
                    Reject after company administrator’s internship
                    confirmation for company.
                </p>
            </td>
        </tr>
    </tbody>
</table>

<p align="center"><strong>43</strong></p>

***

<h2>
    6.4.2 Company Administrator Interface (CAI)
</h2>
<h3>
    <a name="_Toc442966188">6.4.2.1 Sub features to be tested</a>
</h3>
<h4>
    6.4.2.1.1 Check Interview (CAI.CHCK)
</h4>
<p>
    The participant can check and evaluate the students’ interview in request
    list.
</p>
<h4>
    6.4.2.1.2 Feedback (CAI.FB)
</h4>
<p>
    The participant can feedback and approval after review and evaluate.
</p>
<h4>
    6.4.2.1.3 Confirmation (CAI.CNF)
</h4>
<p>
    The participant can confirm the student’s internship.
</p>
<h4>
    6.4.2.1.4 User List Notification (CAI.ULN)
</h4>
<p>
    The participant can see notifications when students apply the interview to
    own company.
</p>
<p>
    <strong> </strong>
</p>

<p align="center"><strong>44</strong></p>

***

<h3>
    <a name="_Toc442966189">6.4.2.2 Test Cases</a>
</h3>
<p>
    Here list all the related test cases for this feature
</p>
<p>
    <strong> </strong>
</p>
<table border="1" cellspacing="0" cellpadding="0">
    <tbody>
        <tr>
            <td width="92">
                <p align="center">
                    <strong>TC ID</strong>
                </p>
            </td>
            <td width="151">
                <p align="center">
                    <strong>Requirements</strong>
                </p>
            </td>
            <td width="69">
                <p align="center">
                    <strong>Priority</strong>
                </p>
            </td>
            <td width="603">
                <p align="center">
                    <strong>Scenario Description</strong>
                </p>
            </td>
        </tr>
        <tr>
            <td width="92">
                <p align="center">
                    CAI.CHCK.01
                </p>
            </td>
            <td width="151">
                <p align="center">
                    3.2
                </p>
            </td>
            <td width="69">
                <p align="center">
                    H
                </p>
            </td>
            <td width="603">
                <p>
                    Check and evaluate the students’ interview in the list.
                </p>
            </td>
        </tr>
    </tbody>
</table>
<p>
    <strong></strong>
</p>
<table border="1" cellspacing="0" cellpadding="0">
    <tbody>
        <tr>
            <td width="92">
                <p align="center">
                    <strong>TC ID</strong>
                </p>
            </td>
            <td width="151">
                <p align="center">
                    <strong>Requirements</strong>
                </p>
            </td>
            <td width="69">
                <p align="center">
                    <strong>Priority</strong>
                </p>
            </td>
            <td width="603">
                <p align="center">
                    <strong>Scenario Description</strong>
                </p>
            </td>
        </tr>
        <tr>
            <td width="92">
                <p align="center">
                    CAI.FB.01
                </p>
            </td>
            <td width="151">
                <p align="center">
                    3.2
                </p>
            </td>
            <td width="69">
                <p align="center">
                    H
                </p>
            </td>
            <td width="603">
                <p>
                    Send feedback to user when interview evaluate is done and
                    approve it.
                </p>
            </td>
        </tr>
        <tr>
            <td width="92">
                <p align="center">
                    CAI.FB.02
                </p>
            </td>
            <td width="151">
                <p align="center">
                    3.2
                </p>
            </td>
            <td width="69">
                <p align="center">
                    H
                </p>
            </td>
            <td width="603">
                <p>
                    Send feedback to user when interview evaluate is done and
                    reject it.
                </p>
            </td>
        </tr>
    </tbody>
</table>
<table border="1" cellspacing="0" cellpadding="0">
    <tbody>
        <tr>
            <td width="92">
                <p align="center">
                    <strong>TC ID</strong>
                </p>
            </td>
            <td width="151">
                <p align="center">
                    <strong>Requirements</strong>
                </p>
            </td>
            <td width="69">
                <p align="center">
                    <strong>Priority</strong>
                </p>
            </td>
            <td width="603">
                <p align="center">
                    <strong>Scenario Description</strong>
                </p>
            </td>
        </tr>
        <tr>
            <td width="92">
                <p align="center">
                    CAI.CNF.01
                </p>
            </td>
            <td width="151">
                <p align="center">
                    3.2
                </p>
            </td>
            <td width="69">
                <p align="center">
                    H
                </p>
            </td>
            <td width="603">
                <p>
                    Confirm the student’s internship
                </p>
            </td>
        </tr>
        <tr>
            <td width="92">
                <p align="center">
                    CAI.CNF.02
                </p>
            </td>
            <td width="151">
                <p align="center">
                    3.2
                </p>
            </td>
            <td width="69">
                <p align="center">
                    H
                </p>
            </td>
            <td width="603">
                <p>
                    Reject the student’s internship
                </p>
            </td>
        </tr>
    </tbody>
</table>
<table border="1" cellspacing="0" cellpadding="0">
    <tbody>
        <tr>
            <td width="92">
                <p align="center">
                    <strong>TC ID</strong>
                </p>
            </td>
            <td width="151">
                <p align="center">
                    <strong>Requirements</strong>
                </p>
            </td>
            <td width="69">
                <p align="center">
                    <strong>Priority</strong>
                </p>
            </td>
            <td width="603">
                <p align="center">
                    <strong>Scenario Description</strong>
                </p>
            </td>
        </tr>
        <tr>
            <td width="92">
                <p align="center">
                    CAI.ULN.01
                </p>
            </td>
            <td width="151">
                <p align="center">
                    3.2
                </p>
            </td>
            <td width="69">
                <p align="center">
                    H
                </p>
            </td>
            <td width="603">
                <p>
                    See notifications when students apply the interview to own
                    company.
                </p>
            </td>
        </tr>
    </tbody>
</table>

<p align="center"><strong>45</strong></p>

***

<h2>
    6.4.3 System Administrator Interface (SAI)
</h2>
<h3>
    6.4.3.1 Sub features to be tested
</h3>
<h4>
    6.4.3.1.1 Add Company (SAI.ADC)
</h4>
<p>
    The participant can add a new company and new account for company
    administrator interface.
</p>
<h4>
    6.4.3.1.2 Remove Company (CAI.RMC)
</h4>
<p>
    The participant can remove company and company’s account.
</p>
<h4>
    6.4.3.1.3 Review User’s List (CAI.RUL)
</h4>
<p>
    The participant can review user’s list, which mean that user’s information,
    appeals company, specialty area and when to work and approvals.
</p>

<h3>
    6.4.3.2 Test Cases
</h3>
<p>
    Here list all the related test cases for this feature
</p>
<table border="1" cellspacing="0" cellpadding="0">
    <tbody>
        <tr>
            <td width="92">
                <p align="center">
                    <strong>TC ID</strong>
                </p>
            </td>
            <td width="151">
                <p align="center">
                    <strong>Requirements</strong>
                </p>
            </td>
            <td width="69">
                <p align="center">
                    <strong>Priority</strong>
                </p>
            </td>
            <td width="603">
                <p align="center">
                    <strong>Scenario Description</strong>
                </p>
            </td>
        </tr>
        <tr>
            <td width="92">
                <p align="center">
                    SAI.ADC.01
                </p>
            </td>
            <td width="151">
                <p align="center">
                    3.3
                </p>
            </td>
            <td width="69">
                <p align="center">
                    H
                </p>
            </td>
            <td width="603">
                <p>
                    Add the company if the companies wills to register
                    themselves and validates administrators and create a
                    company account.
                </p>
            </td>
        </tr>
        <tr>
            <td width="92">
                <p align="center">
                    SAI.ADC.02
                </p>
            </td>
            <td width="151">
                <p align="center">
                    3.3
                </p>
            </td>
            <td width="69">
                <p align="center">
                    H
                </p>
            </td>
            <td width="603">
                <p>
                    Cannot add the company if company has exist in database.
                </p>
            </td>
        </tr>
    </tbody>
</table>
<table border="1" cellspacing="0" cellpadding="0">
    <tbody>
        <tr>
            <td width="92">
                <p align="center">
                    <strong>TC ID</strong>
                </p>
            </td>
            <td width="151">
                <p align="center">
                    <strong>Requirements</strong>
                </p>
            </td>
            <td width="69">
                <p align="center">
                    <strong>Priority</strong>
                </p>
            </td>
            <td width="603">
                <p align="center">
                    <strong>Scenario Description</strong>
                </p>
            </td>
        </tr>
        <tr>
            <td width="92">
                <p align="center">
                    SAI.RMC.01
                </p>
            </td>
            <td width="151">
                <p align="center">
                    3.3
                </p>
            </td>
            <td width="69">
                <p align="center">
                    H
                </p>
            </td>
            <td width="603">
                <p>
                    Remove the company if the company will no longer available
                    for internship and also remove the company account.
                </p>
            </td>
        </tr>
    </tbody>
</table>

<p align="center"><strong>46</strong></p>

***

<table border="1" cellspacing="0" cellpadding="0">
    <tbody>
        <tr>
            <td width="92">
                <p align="center">
                    <strong>TC ID</strong>
                </p>
            </td>
            <td width="151">
                <p align="center">
                    <strong>Requirements</strong>
                </p>
            </td>
            <td width="69">
                <p align="center">
                    <strong>Priority</strong>
                </p>
            </td>
            <td width="603">
                <p align="center">
                    <strong>Scenario Description</strong>
                </p>
            </td>
        </tr>
        <tr>
            <td width="92">
                <p align="center">
                    SAI.RMC.01
                </p>
            </td>
            <td width="151">
                <p align="center">
                    3.3
                </p>
            </td>
            <td width="69">
                <p align="center">
                    H
                </p>
            </td>
            <td width="603">
                <p>
                    Remove the company if the company will no longer available
                    for internship and also remove the company account.
                </p>
            </td>
        </tr>
    </tbody>
</table>
<table border="1" cellspacing="0" cellpadding="0">
    <tbody>
        <tr>
            <td width="92">
                <p align="center">
                    <strong>TC ID</strong>
                </p>
            </td>
            <td width="151">
                <p align="center">
                    <strong>Requirements</strong>
                </p>
            </td>
            <td width="69">
                <p align="center">
                    <strong>Priority</strong>
                </p>
            </td>
            <td width="603">
                <p align="center">
                    <strong>Scenario Description</strong>
                </p>
            </td>
        </tr>
        <tr>
            <td width="92">
                <p align="center">
                    SAI.RUL.01
                </p>
            </td>
            <td width="151">
                <p align="center">
                    3.3
                </p>
            </td>
            <td width="69">
                <p align="center">
                    H
                </p>
            </td>
            <td width="603">
                <p>
                    Review user’s list, which mean that user’s information,
                    appeals company, specialty area and when to work and
                    approvals
                </p>
            </td>
        </tr>
    </tbody>
</table>

<p align="center"><strong>47</strong></p>

***

<h1>
    <a name="_Toc442966190">6.5 Detailed Test Cases</a>
</h1>
<h2>
    <a name="_Toc442966191">6.5.1 UI.RG.01</a>
</h2>
<p>
    <strong>6.5.1.1. UI.RG.01</strong>
</p>
<p>
    <strong> </strong>
</p>
<table border="1" cellspacing="0" cellpadding="0">
    <tbody>
        <tr>
            <td width="178" valign="top">
                <p>
                    <strong>TC_ID</strong>
                </p>
            </td>
            <td width="656" valign="top">
                <p>
                    UI.RG.01
                </p>
            </td>
        </tr>
        <tr>
            <td width="178" valign="top">
                <p>
                    <strong>Purpose</strong>
                </p>
            </td>
            <td width="656">
                <p>
                    Enter a valid user email and password.
                </p>
            </td>
        </tr>
        <tr>
            <td width="178" valign="top">
                <p>
                    <strong>Requirements</strong>
                </p>
            </td>
            <td width="656" valign="top">
                <p>
                    3.1
                </p>
            </td>
        </tr>
        <tr>
            <td width="178" valign="top">
                <p>
                    <strong>Priority</strong>
                </p>
            </td>
            <td width="656" valign="top">
                <p>
                    High.
                </p>
            </td>
        </tr>
        <tr>
            <td width="178" valign="top">
                <p>
                    <strong>Estimated Time Needed</strong>
                </p>
            </td>
            <td width="656" valign="top">
                <p>
                    3 Minutes
                </p>
            </td>
        </tr>
        <tr>
            <td width="178" valign="top">
                <p>
                    <strong>Dependency</strong>
                </p>
            </td>
            <td width="656" valign="top">
                <p>
                    Register User test cases should pass
                </p>
            </td>
        </tr>
        <tr>
            <td width="178" valign="top">
                <p>
                    <strong>Setup</strong>
                </p>
            </td>
            <td width="656" valign="top">
                <p>
                    An user should be created.
                </p>
            </td>
        </tr>
        <tr>
            <td width="178" rowspan="5" valign="top">
                <p>
                    <strong>Procedure</strong>
                </p>
            </td>
            <td width="656" valign="top">
                <p>
                    [A01] Go to login page.
                </p>
            </td>
        </tr>
        <tr>
            <td width="656" valign="top">
                <p>
                    <strong> </strong>
                    [A02] Click the “Register to Login” button.
                </p>
            </td>
        </tr>
        <tr>
            <td width="656" valign="top">
                <p>
                    [A03] Enter name, surname and phone.
                </p>
            </td>
        </tr>
        <tr>
            <td width="656" valign="top">
                <p>
                    [A04] Enter a valid user email and password.
                </p>
            </td>
        </tr>
        <tr>
            <td width="656" valign="top">
                <p>
                    [V01] Observe that the registered is successful and the
                    login page appears
                </p>
            </td>
        </tr>
        <tr>
            <td width="178" valign="top">
                <p>
                    <strong>Cleanup</strong>
                </p>
            </td>
            <td width="656" valign="top">
                <p>
                    -
                </p>
            </td>
        </tr>
    </tbody>
</table>

<p align="center"><strong>48</strong></p>

***

<p>
    <strong>6.5.1.2. UI.RG.02</strong>
</p>
<p>
    <strong> </strong>
</p>
<table border="1" cellspacing="0" cellpadding="0">
    <tbody>
        <tr>
            <td width="178" valign="top">
                <p>
                    <strong>TC_ID</strong>
                </p>
            </td>
            <td width="656" valign="top">
                <p>
                    UI.RG.02
                </p>
            </td>
        </tr>
        <tr>
            <td width="178" valign="top">
                <p>
                    <strong>Purpose</strong>
                </p>
            </td>
            <td width="656">
                <p>
                    Enter a invalid user email.
                </p>
            </td>
        </tr>
        <tr>
            <td width="178" valign="top">
                <p>
                    <strong>Requirements</strong>
                </p>
            </td>
            <td width="656" valign="top">
                <p>
                    3.1
                </p>
            </td>
        </tr>
        <tr>
            <td width="178" valign="top">
                <p>
                    <strong>Priority</strong>
                </p>
            </td>
            <td width="656" valign="top">
                <p>
                    High.
                </p>
            </td>
        </tr>
        <tr>
            <td width="178" valign="top">
                <p>
                    <strong>Estimated Time Needed</strong>
                </p>
            </td>
            <td width="656" valign="top">
                <p>
                    3 Minutes
                </p>
            </td>
        </tr>
        <tr>
            <td width="178" valign="top">
                <p>
                    <strong>Dependency</strong>
                </p>
            </td>
            <td width="656" valign="top">
                <p>
                    Register User test cases should pass
                </p>
            </td>
        </tr>
        <tr>
            <td width="178" valign="top">
                <p>
                    <strong>Setup</strong>
                </p>
            </td>
            <td width="656" valign="top">
                <p>
                    An user should be created.
                </p>
            </td>
        </tr>
        <tr>
            <td width="178" rowspan="5" valign="top">
                <p>
                    <strong>Procedure</strong>
                </p>
            </td>
            <td width="656" valign="top">
                <p>
                    [A01] Go to login page.
                </p>
            </td>
        </tr>
        <tr>
            <td width="656" valign="top">
                <p>
                    <strong> </strong>
                    [A02] Click the “Register to Login” button.
                </p>
            </td>
        </tr>
        <tr>
            <td width="656" valign="top">
                <p>
                    [A03] Enter name, surname and phone.
                </p>
            </td>
        </tr>
        <tr>
            <td width="656" valign="top">
                <p>
                    [A04] Enter an invalid user email and password.
                </p>
            </td>
        </tr>
        <tr>
            <td width="656" valign="top">
                <p>
                    [V01] Observe that the register is unsuccessful and “The
                    email is currently being used” message, and register page
                    refreshes.
                </p>
            </td>
        </tr>
        <tr>
            <td width="178" valign="top">
                <p>
                    <strong>Cleanup</strong>
                </p>
            </td>
            <td width="656" valign="top">
                <p>
                    -
                </p>
            </td>
        </tr>
    </tbody>
</table>
<p>
    <strong> </strong>
</p>
<p>
    <strong> </strong>
</p>

<p align="center"><strong>49</strong></p>

***

<h2>
    <a name="_Toc442966192">6.5.2 UI.LG.0</a>
    1
</h2>
<p>
    <strong>6.5.2.1. UI.LG.01</strong>
</p>
<table border="1" cellspacing="0" cellpadding="0">
    <tbody>
        <tr>
            <td width="178" valign="top">
                <p>
                    <strong>TC_ID</strong>
                </p>
            </td>
            <td width="656" valign="top">
                <p>
                    UI.LG.01
                </p>
            </td>
        </tr>
        <tr>
            <td width="178" valign="top">
                <p>
                    <strong>Purpose</strong>
                </p>
            </td>
            <td width="656">
                <p>
                    Enter a valid email and password.
                </p>
            </td>
        </tr>
        <tr>
            <td width="178" valign="top">
                <p>
                    <strong>Requirements</strong>
                </p>
            </td>
            <td width="656" valign="top">
                <p>
                    3.1
                </p>
            </td>
        </tr>
        <tr>
            <td width="178" valign="top">
                <p>
                    <strong>Priority</strong>
                </p>
            </td>
            <td width="656" valign="top">
                <p>
                    High.
                </p>
            </td>
        </tr>
        <tr>
            <td width="178" valign="top">
                <p>
                    <strong>Estimated Time Needed</strong>
                </p>
            </td>
            <td width="656" valign="top">
                <p>
                    3 Minutes
                </p>
            </td>
        </tr>
        <tr>
            <td width="178" valign="top">
                <p>
                    <strong>Dependency</strong>
                </p>
            </td>
            <td width="656" valign="top">
                <p>
                    Login User test cases should pass
                </p>
            </td>
        </tr>
        <tr>
            <td width="178" valign="top">
                <p>
                    <strong>Setup</strong>
                </p>
            </td>
            <td width="656" valign="top">
                <p>
                    An user should be created.
                </p>
            </td>
        </tr>
        <tr>
            <td width="178" rowspan="5" valign="top">
                <p>
                    <strong>Procedure</strong>
                </p>
            </td>
            <td width="656" valign="top">
                <p>
                    [A01] Go to login page.
                </p>
            </td>
        </tr>
        <tr>
            <td width="656" valign="top">
                <p>
                    <strong> </strong>
                    [A02] Enter the valid user email.
                </p>
            </td>
        </tr>
        <tr>
            <td width="656" valign="top">
                <p>
                    [A03] Enter the valid password.
                </p>
            </td>
        </tr>
        <tr>
            <td width="656" valign="top">
                <p>
                    [A04] Click on the “Login” button.
                </p>
            </td>
        </tr>
        <tr>
            <td width="656" valign="top">
                <p>
                    [V01] Observe that the login is successful and the user
                    interface page appears.
                </p>
            </td>
        </tr>
        <tr>
            <td width="178" valign="top">
                <p>
                    <strong>Cleanup</strong>
                </p>
            </td>
            <td width="656" valign="top">
                <p>
                    Logout
                </p>
            </td>
        </tr>
    </tbody>
</table>

<p align="center"><strong>50</strong></p>

***

<p>
    <strong>6.5.2.2 UI.LG.02</strong>
</p>
<table border="1" cellspacing="0" cellpadding="0">
    <tbody>
        <tr>
            <td width="178" valign="top">
                <p>
                    <strong>TC_ID</strong>
                </p>
            </td>
            <td width="656" valign="top">
                <p>
                    UI.LG.02
                </p>
            </td>
        </tr>
        <tr>
            <td width="178" valign="top">
                <p>
                    <strong>Purpose</strong>
                </p>
            </td>
            <td width="656">
                <p>
                    Enter a valid email and invalid password.
                </p>
            </td>
        </tr>
        <tr>
            <td width="178" valign="top">
                <p>
                    <strong>Requirements</strong>
                </p>
            </td>
            <td width="656" valign="top">
                <p>
                    3.1
                </p>
            </td>
        </tr>
        <tr>
            <td width="178" valign="top">
                <p>
                    <strong>Priority</strong>
                </p>
            </td>
            <td width="656" valign="top">
                <p>
                    High.
                </p>
            </td>
        </tr>
        <tr>
            <td width="178" valign="top">
                <p>
                    <strong>Estimated Time Needed</strong>
                </p>
            </td>
            <td width="656" valign="top">
                <p>
                    3 Minutes
                </p>
            </td>
        </tr>
        <tr>
            <td width="178" valign="top">
                <p>
                    <strong>Dependency</strong>
                </p>
            </td>
            <td width="656" valign="top">
                <p>
                    Login User test cases should pass
                </p>
            </td>
        </tr>
        <tr>
            <td width="178" valign="top">
                <p>
                    <strong>Setup</strong>
                </p>
            </td>
            <td width="656" valign="top">
                <p>
                    An user should be created.
                </p>
            </td>
        </tr>
        <tr>
            <td width="178" rowspan="5" valign="top">
                <p>
                    <strong>Procedure</strong>
                </p>
            </td>
            <td width="656" valign="top">
                <p>
                    [A01] Go to user profile page.
                </p>
            </td>
        </tr>
        <tr>
            <td width="656" valign="top">
                <p>
                    <strong> </strong>
                    [A02] Enter a valid user email.
                </p>
            </td>
        </tr>
        <tr>
            <td width="656" valign="top">
                <p>
                    [A03] Enter the invalid password.
                </p>
            </td>
        </tr>
        <tr>
            <td width="656" valign="top">
                <p>
                    [A04] Click on the “Login” button.
                </p>
            </td>
        </tr>
        <tr>
            <td width="656" valign="top">
                <p>
                    [V01] Observe that the login is unsuccessful and “The
                    email/password is wrong, try again.” message, the login
                    page refreshes.
                </p>
            </td>
        </tr>
        <tr>
            <td width="178" valign="top">
                <p>
                    <strong>Cleanup</strong>
                </p>
            </td>
            <td width="656" valign="top">
                <p>
                    Logout
                </p>
            </td>
        </tr>
    </tbody>
</table>

<p align="center"><strong>51</strong></p>

***

<h2>
    6.5.3 UI.FI.01
</h2>
<p>
    <strong>6.5.3.1. UI.FI.01</strong>
</p>
<table border="1" cellspacing="0" cellpadding="0">
    <tbody>
        <tr>
            <td width="178" valign="top">
                <p>
                    <strong>TC_ID</strong>
                </p>
            </td>
            <td width="656" valign="top">
                <p>
                    UI.FI.01
                </p>
            </td>
        </tr>
        <tr>
            <td width="178" valign="top">
                <p>
                    <strong>Purpose</strong>
                </p>
            </td>
            <td width="656">
                <p>
                    Enter a valid personal information.
                </p>
            </td>
        </tr>
        <tr>
            <td width="178" valign="top">
                <p>
                    <strong>Requirements</strong>
                </p>
            </td>
            <td width="656" valign="top">
                <p>
                    3.1
                </p>
            </td>
        </tr>
        <tr>
            <td width="178" valign="top">
                <p>
                    <strong>Priority</strong>
                </p>
            </td>
            <td width="656" valign="top">
                <p>
                    High.
                </p>
            </td>
        </tr>
        <tr>
            <td width="178" valign="top">
                <p>
                    <strong>Estimated Time Needed</strong>
                </p>
            </td>
            <td width="656" valign="top">
                <p>
                    3 Minutes
                </p>
            </td>
        </tr>
        <tr>
            <td width="178" valign="top">
                <p>
                    <strong>Dependency</strong>
                </p>
            </td>
            <td width="656" valign="top">
                <p>
                    Fill the Information test cases should pass
                </p>
            </td>
        </tr>
        <tr>
            <td width="178" valign="top">
                <p>
                    <strong>Setup</strong>
                </p>
            </td>
            <td width="656" valign="top">
                <p>
                    An user should be created.
                </p>
            </td>
        </tr>
        <tr>
            <td width="178" rowspan="4" valign="top">
                <p>
                    <strong>Procedure</strong>
                </p>
            </td>
            <td width="656" valign="top">
                <p>
                    [A01] Go to user profile page.
                </p>
            </td>
        </tr>
        <tr>
            <td width="656" valign="top">
                <p>
                    <strong> </strong>
                    [A02] Fill the user information completely.
                </p>
            </td>
        </tr>
        <tr>
            <td width="656" valign="top">
                <p>
                    [A03] Click on the “Update” button.
                </p>
            </td>
        </tr>
        <tr>
            <td width="656" valign="top">
                <p>
                    [V01] Observe that the update is successful and the user
                    profile page refreshes.
                </p>
            </td>
        </tr>
        <tr>
            <td width="178" valign="top">
                <p>
                    <strong>Cleanup</strong>
                </p>
            </td>
            <td width="656" valign="top">
                <p>
                    -
                </p>
            </td>
        </tr>
    </tbody>
</table>

<p align="center"><strong>52</strong></p>

***

<p>
    <strong>6.5.3.2. UI.FI.02</strong>
</p>
<p>
    <strong> </strong>
</p>
<table border="1" cellspacing="0" cellpadding="0">
    <tbody>
        <tr>
            <td width="178" valign="top">
                <p>
                    <strong>TC_ID</strong>
                </p>
            </td>
            <td width="656" valign="top">
                <p>
                    UI.FI.02
                </p>
            </td>
        </tr>
        <tr>
            <td width="178" valign="top">
                <p>
                    <strong>Purpose</strong>
                </p>
            </td>
            <td width="656">
                <p>
                    Enter a blank personal information.
                </p>
            </td>
        </tr>
        <tr>
            <td width="178" valign="top">
                <p>
                    <strong>Requirements</strong>
                </p>
            </td>
            <td width="656" valign="top">
                <p>
                    3.1
                </p>
            </td>
        </tr>
        <tr>
            <td width="178" valign="top">
                <p>
                    <strong>Priority</strong>
                </p>
            </td>
            <td width="656" valign="top">
                <p>
                    High.
                </p>
            </td>
        </tr>
        <tr>
            <td width="178" valign="top">
                <p>
                    <strong>Estimated Time Needed</strong>
                </p>
            </td>
            <td width="656" valign="top">
                <p>
                    3 Minutes
                </p>
            </td>
        </tr>
        <tr>
            <td width="178" valign="top">
                <p>
                    <strong>Dependency</strong>
                </p>
            </td>
            <td width="656" valign="top">
                <p>
                    Fill the Information test cases should pass
                </p>
            </td>
        </tr>
        <tr>
            <td width="178" valign="top">
                <p>
                    <strong>Setup</strong>
                </p>
            </td>
            <td width="656" valign="top">
                <p>
                    An user should be created.
                </p>
            </td>
        </tr>
        <tr>
            <td width="178" rowspan="4" valign="top">
                <p>
                    <strong>Procedure</strong>
                </p>
            </td>
            <td width="656" valign="top">
                <p>
                    [A01] Go to user profile page.
                </p>
            </td>
        </tr>
        <tr>
            <td width="656" valign="top">
                <p>
                    <strong> </strong>
                    [A02] Fill the user information incompletely.
                </p>
            </td>
        </tr>
        <tr>
            <td width="656" valign="top">
                <p>
                    [A03] Click on the “Update” button.
                </p>
            </td>
        </tr>
        <tr>
            <td width="656" valign="top">
                <p>
                    [V01] Observe that the update is unsuccessful and “This
                    textbox shouldn’t be blank” message and the user profile
                    page refreshes.
                </p>
            </td>
        </tr>
        <tr>
            <td width="178" valign="top">
                <p>
                    <strong>Cleanup</strong>
                </p>
            </td>
            <td width="656" valign="top">
                <p>
                    -
                </p>
            </td>
        </tr>
    </tbody>
</table>
<p>
    <strong> </strong>
</p>
<p>
    <strong> </strong>
</p>

<p align="center"><strong>53</strong></p>

***

<h2>
    6.5.4 UI.SEAC.01
</h2>
<p>
    <strong>6.5.4.1. UI.SEAC.01</strong>
</p>
<p>
    <strong> </strong>
</p>
<table border="1" cellspacing="0" cellpadding="0">
    <tbody>
        <tr>
            <td width="178" valign="top">
                <p>
                    <strong>TC_ID</strong>
                </p>
            </td>
            <td width="656" valign="top">
                <p>
                    UI.SEAC.01
                </p>
            </td>
        </tr>
        <tr>
            <td width="178" valign="top">
                <p>
                    <strong>Purpose</strong>
                </p>
            </td>
            <td width="656">
                <p>
                    Select completely specialty area, location, time. After
                    selecting, company list will be displayed.
                </p>
            </td>
        </tr>
        <tr>
            <td width="178" valign="top">
                <p>
                    <strong>Requirements</strong>
                </p>
            </td>
            <td width="656" valign="top">
                <p>
                    3.1
                </p>
            </td>
        </tr>
        <tr>
            <td width="178" valign="top">
                <p>
                    <strong>Priority</strong>
                </p>
            </td>
            <td width="656" valign="top">
                <p>
                    High.
                </p>
            </td>
        </tr>
        <tr>
            <td width="178" valign="top">
                <p>
                    <strong>Estimated Time Needed</strong>
                </p>
            </td>
            <td width="656" valign="top">
                <p>
                    5 Minutes
                </p>
            </td>
        </tr>
        <tr>
            <td width="178" valign="top">
                <p>
                    <strong>Dependency</strong>
                </p>
            </td>
            <td width="656" valign="top">
                <p>
                    Search Company test cases should pass
                </p>
            </td>
        </tr>
        <tr>
            <td width="178" valign="top">
                <p>
                    <strong>Setup</strong>
                </p>
            </td>
            <td width="656" valign="top">
                <p>
                    An user should be created.
                </p>
            </td>
        </tr>
        <tr>
            <td width="178" rowspan="4" valign="top">
                <p>
                    <strong>Procedure</strong>
                </p>
            </td>
            <td width="656" valign="top">
                <p>
                    [A01] Go to user interface page.
                </p>
            </td>
        </tr>
        <tr>
            <td width="656" valign="top">
                <p>
                    <strong> </strong>
                    [A02] Select specialty area, location, time.
                </p>
            </td>
        </tr>
        <tr>
            <td width="656" valign="top">
                <p>
                    [A03] Click on the “Search” button.
                </p>
            </td>
        </tr>
        <tr>
            <td width="656" valign="top">
                <p>
                    [V01] Observe that the search is successful and internship
                    companies lists.
                </p>
            </td>
        </tr>
        <tr>
            <td width="178" valign="top">
                <p>
                    <strong>Cleanup</strong>
                </p>
            </td>
            <td width="656" valign="top">
                <p>
                    -
                </p>
            </td>
        </tr>
    </tbody>
</table>
<p>
    <strong> </strong>
</p>
<p>
    <strong>6.5.4.2. UI.SEAC.02</strong>
</p>
<p>
    <strong> </strong>
</p>
<table border="1" cellspacing="0" cellpadding="0">
    <tbody>
        <tr>
            <td width="178" valign="top">
                <p>
                    <strong>TC_ID</strong>
                </p>
            </td>
            <td width="656" valign="top">
                <p>
                    UI.SEAC.02
                </p>
            </td>
        </tr>
        <tr>
            <td width="178" valign="top">
                <p>
                    <strong>Purpose</strong>
                </p>
            </td>
            <td width="656">
                <p>
                    Select incompletely specialty area, location, time. After
                    selecting, company list will be displayed.
                </p>
            </td>
        </tr>
        <tr>
            <td width="178" valign="top">
                <p>
                    <strong>Requirements</strong>
                </p>
            </td>
            <td width="656" valign="top">
                <p>
                    3.1
                </p>
            </td>
        </tr>
        <tr>
            <td width="178" valign="top">
                <p>
                    <strong>Priority</strong>
                </p>
            </td>
            <td width="656" valign="top">
                <p>
                    High.
                </p>
            </td>
        </tr>
        <tr>
            <td width="178" valign="top">
                <p>
                    <strong>Estimated Time Needed</strong>
                </p>
            </td>
            <td width="656" valign="top">
                <p>
                    5 Minutes
                </p>
            </td>
        </tr>
        <tr>
            <td width="178" valign="top">
                <p>
                    <strong>Dependency</strong>
                </p>
            </td>
            <td width="656" valign="top">
                <p>
                    Search Company test cases should pass
                </p>
            </td>
        </tr>
        <tr>
            <td width="178" valign="top">
                <p>
                    <strong>Setup</strong>
                </p>
            </td>
            <td width="656" valign="top">
                <p>
                    An user should be created.
                </p>
            </td>
        </tr>
        <tr>
            <td width="178" rowspan="4" valign="top">
                <p>
                    <strong>Procedure</strong>
                </p>
            </td>
            <td width="656" valign="top">
                <p>
                    [A01] Go to user interface page.
                </p>
            </td>
        </tr>
        <tr>
            <td width="656" valign="top">
                <p>
                    <strong> </strong>
                    [A02] Select specialty area, location, time incompletely.
                </p>
            </td>
        </tr>
        <tr>
            <td width="656" valign="top">
                <p>
                    [A03] Click on the “Search” button.
                </p>
            </td>
        </tr>
        <tr>
            <td width="656" valign="top">
                <p>
                    [V01] Observe that the search is successful and internship
                    companies lists.
                </p>
            </td>
        </tr>
        <tr>
            <td width="178" valign="top">
                <p>
                    <strong>Cleanup</strong>
                </p>
            </td>
            <td width="656" valign="top">
                <p>
                    -
                </p>
            </td>
        </tr>
    </tbody>
</table>
<p>
    <strong> </strong>
</p>
<p>
    <strong> </strong>
</p>
<p>
    <strong> </strong>
</p>

<p align="center"><strong>54</strong></p>

***

<p>
    <strong>6.5.4.3. UI.SEAC.03</strong>
</p>
<p>
    <strong> </strong>
</p>
<table border="1" cellspacing="0" cellpadding="0">
    <tbody>
        <tr>
            <td width="178" valign="top">
                <p>
                    <strong>TC_ID</strong>
                </p>
            </td>
            <td width="656" valign="top">
                <p>
                    UI.SEAC.03
                </p>
            </td>
        </tr>
        <tr>
            <td width="178" valign="top">
                <p>
                    <strong>Purpose</strong>
                </p>
            </td>
            <td width="656">
                <p>
                    Select just empty. After selecting, company list will not
                    be displayed.
                </p>
            </td>
        </tr>
        <tr>
            <td width="178" valign="top">
                <p>
                    <strong>Requirements</strong>
                </p>
            </td>
            <td width="656" valign="top">
                <p>
                    3.1
                </p>
            </td>
        </tr>
        <tr>
            <td width="178" valign="top">
                <p>
                    <strong>Priority</strong>
                </p>
            </td>
            <td width="656" valign="top">
                <p>
                    High.
                </p>
            </td>
        </tr>
        <tr>
            <td width="178" valign="top">
                <p>
                    <strong>Estimated Time Needed</strong>
                </p>
            </td>
            <td width="656" valign="top">
                <p>
                    5 Minutes
                </p>
            </td>
        </tr>
        <tr>
            <td width="178" valign="top">
                <p>
                    <strong>Dependency</strong>
                </p>
            </td>
            <td width="656" valign="top">
                <p>
                    Add User test cases should pass
                </p>
            </td>
        </tr>
        <tr>
            <td width="178" valign="top">
                <p>
                    <strong>Setup</strong>
                </p>
            </td>
            <td width="656" valign="top">
                <p>
                    An user should be created.
                </p>
            </td>
        </tr>
        <tr>
            <td width="178" rowspan="4" valign="top">
                <p>
                    <strong>Procedure</strong>
                </p>
            </td>
            <td width="656" valign="top">
                <p>
                    [A01] Go to user interface page.
                </p>
            </td>
        </tr>
        <tr>
            <td width="656" valign="top">
                <p>
                    <strong> </strong>
                    [A02] Select empty
                </p>
            </td>
        </tr>
        <tr>
            <td width="656" valign="top">
                <p>
                    [A03] Click on the “Search” button.
                </p>
            </td>
        </tr>
        <tr>
            <td width="656" valign="top">
                <p>
                    [V01] Observe that the search is unsuccessful and
                    internship companies won’t lists.
                </p>
            </td>
        </tr>
        <tr>
            <td width="178" valign="top">
                <p>
                    <strong>Cleanup</strong>
                </p>
            </td>
            <td width="656" valign="top">
                <p>
                    -
                </p>
            </td>
        </tr>
    </tbody>
</table>
<p>
    <strong> </strong>
</p>
<p>
    <strong> </strong>
</p>
<h2>
    6.5.5 UI.SELC.01
</h2>
<p>
    <strong>6.5.5.1. UI.SELC.01</strong>
</p>
<p>
    <strong> </strong>
</p>
<table border="1" cellspacing="0" cellpadding="0">
    <tbody>
        <tr>
            <td width="178" valign="top">
                <p>
                    <strong>TC_ID</strong>
                </p>
            </td>
            <td width="656" valign="top">
                <p>
                    UI.SELC.01
                </p>
            </td>
        </tr>
        <tr>
            <td width="178" valign="top">
                <p>
                    <strong>Purpose</strong>
                </p>
            </td>
            <td width="656">
                <p>
                    Select a company in list. After selecting, company
                    information will be displayed.
                </p>
            </td>
        </tr>
        <tr>
            <td width="178" valign="top">
                <p>
                    <strong>Requirements</strong>
                </p>
            </td>
            <td width="656" valign="top">
                <p>
                    3.1
                </p>
            </td>
        </tr>
        <tr>
            <td width="178" valign="top">
                <p>
                    <strong>Priority</strong>
                </p>
            </td>
            <td width="656" valign="top">
                <p>
                    High.
                </p>
            </td>
        </tr>
        <tr>
            <td width="178" valign="top">
                <p>
                    <strong>Estimated Time Needed</strong>
                </p>
            </td>
            <td width="656" valign="top">
                <p>
                    1 Minutes
                </p>
            </td>
        </tr>
        <tr>
            <td width="178" valign="top">
                <p>
                    <strong>Dependency</strong>
                </p>
            </td>
            <td width="656" valign="top">
                <p>
                    Add User test cases should pass
                </p>
            </td>
        </tr>
        <tr>
            <td width="178" valign="top">
                <p>
                    <strong>Setup</strong>
                </p>
            </td>
            <td width="656" valign="top">
                <p>
                    An user should be created.
                </p>
            </td>
        </tr>
        <tr>
            <td width="178" rowspan="3" valign="top">
                <p>
                    <strong>Procedure</strong>
                </p>
            </td>
            <td width="656" valign="top">
                <p>
                    [A01] Go to company list interface page.
                </p>
            </td>
        </tr>
        <tr>
            <td width="656" valign="top">
                <p>
                    <strong> </strong>
                    [A02] Select a company from list.
                </p>
            </td>
        </tr>
        <tr>
            <td width="656" valign="top">
                <p>
                    [V01] Observe that the select is successful and company
                    information page appears.
                </p>
            </td>
        </tr>
        <tr>
            <td width="178" valign="top">
                <p>
                    <strong>Cleanup</strong>
                </p>
            </td>
            <td width="656" valign="top">
                <p>
                    -
                </p>
            </td>
        </tr>
    </tbody>
</table>
<p>
    <strong> </strong>
</p>
<p>
    <strong> </strong>
</p>

<p align="center"><strong>55</strong></p>

***

<h2>
    6.5.6 UI.IV.01
</h2>
<p>
    <strong>6.5.6.1. UI.IV.01</strong>
</p>
<p>
    <strong> </strong>
</p>
<table border="1" cellspacing="0" cellpadding="0">
    <tbody>
        <tr>
            <td width="178" valign="top">
                <p>
                    <strong>TC_ID</strong>
                </p>
            </td>
            <td width="656" valign="top">
                <p>
                    UI.IV.01
                </p>
            </td>
        </tr>
        <tr>
            <td width="178" valign="top">
                <p>
                    <strong>Purpose</strong>
                </p>
            </td>
            <td width="656">
                <p>
                    Apply the interview with the seleted company, if it has a
                    quota.
                </p>
            </td>
        </tr>
        <tr>
            <td width="178" valign="top">
                <p>
                    <strong>Requirements</strong>
                </p>
            </td>
            <td width="656" valign="top">
                <p>
                    3.1
                </p>
            </td>
        </tr>
        <tr>
            <td width="178" valign="top">
                <p>
                    <strong>Priority</strong>
                </p>
            </td>
            <td width="656" valign="top">
                <p>
                    High.
                </p>
            </td>
        </tr>
        <tr>
            <td width="178" valign="top">
                <p>
                    <strong>Estimated Time Needed</strong>
                </p>
            </td>
            <td width="656" valign="top">
                <p>
                    5 Minutes
                </p>
            </td>
        </tr>
        <tr>
            <td width="178" valign="top">
                <p>
                    <strong>Dependency</strong>
                </p>
            </td>
            <td width="656" valign="top">
                <p>
                    Add User test cases should pass
                </p>
            </td>
        </tr>
        <tr>
            <td width="178" valign="top">
                <p>
                    <strong>Setup</strong>
                </p>
            </td>
            <td width="656" valign="top">
                <p>
                    An user should be created.
                </p>
            </td>
        </tr>
        <tr>
            <td width="178" rowspan="5" valign="top">
                <p>
                    <strong>Procedure</strong>
                </p>
            </td>
            <td width="656" valign="top">
                <p>
                    [A01] Go to company information page.
                </p>
            </td>
        </tr>
        <tr>
            <td width="656" valign="top">
                <p>
                    <strong> </strong>
                    [A02] Select Apply button if it has a quota.
                </p>
            </td>
        </tr>
        <tr>
            <td width="656" valign="top">
                <p>
                    <strong> </strong>
                    [A03] Interview the company.
                </p>
            </td>
        </tr>
        <tr>
            <td width="656" valign="top">
                <p>
                    [A03] Click the “Send” button.
                </p>
            </td>
        </tr>
        <tr>
            <td width="656" valign="top">
                <p>
                    [V01] Observe that the send is successful and interview
                    reports will sent to company administrator.
                </p>
            </td>
        </tr>
        <tr>
            <td width="178" valign="top">
                <p>
                    <strong>Cleanup</strong>
                </p>
            </td>
            <td width="656" valign="top">
                <p>
                    -
                </p>
            </td>
        </tr>
    </tbody>
</table>
<p>
    <strong> </strong>
</p>
<p>
    <strong> </strong>
</p>

<p align="center"><strong>56</strong></p>

***

<p>
    <strong>6.5.6.2. UI.IV.02</strong>
</p>
<p>
    <strong> </strong>
</p>
<table border="1" cellspacing="0" cellpadding="0">
    <tbody>
        <tr>
            <td width="178" valign="top">
                <p>
                    <strong>TC_ID</strong>
                </p>
            </td>
            <td width="656" valign="top">
                <p>
                    UI.IV.02
                </p>
            </td>
        </tr>
        <tr>
            <td width="178" valign="top">
                <p>
                    <strong>Purpose</strong>
                </p>
            </td>
            <td width="656">
                <p>
                    Can’t apply the interview with the seleted company, if it
                    has no quota.
                </p>
            </td>
        </tr>
        <tr>
            <td width="178" valign="top">
                <p>
                    <strong>Requirements</strong>
                </p>
            </td>
            <td width="656" valign="top">
                <p>
                    3.1
                </p>
            </td>
        </tr>
        <tr>
            <td width="178" valign="top">
                <p>
                    <strong>Priority</strong>
                </p>
            </td>
            <td width="656" valign="top">
                <p>
                    High.
                </p>
            </td>
        </tr>
        <tr>
            <td width="178" valign="top">
                <p>
                    <strong>Estimated Time Needed</strong>
                </p>
            </td>
            <td width="656" valign="top">
                <p>
                    5 Minutes
                </p>
            </td>
        </tr>
        <tr>
            <td width="178" valign="top">
                <p>
                    <strong>Dependency</strong>
                </p>
            </td>
            <td width="656" valign="top">
                <p>
                    Add User test cases should pass
                </p>
            </td>
        </tr>
        <tr>
            <td width="178" valign="top">
                <p>
                    <strong>Setup</strong>
                </p>
            </td>
            <td width="656" valign="top">
                <p>
                    An user should be created.
                </p>
            </td>
        </tr>
        <tr>
            <td width="178" rowspan="3" valign="top">
                <p>
                    <strong>Procedure</strong>
                </p>
            </td>
            <td width="656" valign="top">
                <p>
                    [A01] Go to company information page.
                </p>
            </td>
        </tr>
        <tr>
            <td width="656" valign="top">
                <p>
                    <strong> </strong>
                    [A02] Can’t select Apply button if it has no quota.
                </p>
            </td>
        </tr>
        <tr>
            <td width="656" valign="top">
                <p>
                    [V01] Observe that the company interview is unsuccessful
                    and go back to internship companies list interface.
                </p>
            </td>
        </tr>
        <tr>
            <td width="178" valign="top">
                <p>
                    <strong>Cleanup</strong>
                </p>
            </td>
            <td width="656" valign="top">
                <p>
                    -
                </p>
            </td>
        </tr>
    </tbody>
</table>
<p>
    <strong> </strong>
</p>
<p>
    <strong> </strong>
</p>
<p>
    <strong> </strong>
</p>
<h2>
    6.5.7 UI.CNF.01
</h2>
<p>
    <strong>6.5.7.1. UI.CNF.01</strong>
</p>
<p>
    <strong> </strong>
</p>
<table border="1" cellspacing="0" cellpadding="0">
    <tbody>
        <tr>
            <td width="178" valign="top">
                <p>
                    <strong>TC_ID</strong>
                </p>
            </td>
            <td width="656" valign="top">
                <p>
                    UI.CNF.01
                </p>
            </td>
        </tr>
        <tr>
            <td width="178" valign="top">
                <p>
                    <strong>Purpose</strong>
                </p>
            </td>
            <td width="656">
                <p>
                    Confirm after company administrator’s internship
                    confirmation for company.
                </p>
            </td>
        </tr>
        <tr>
            <td width="178" valign="top">
                <p>
                    <strong>Requirements</strong>
                </p>
            </td>
            <td width="656" valign="top">
                <p>
                    3.2
                </p>
            </td>
        </tr>
        <tr>
            <td width="178" valign="top">
                <p>
                    <strong>Priority</strong>
                </p>
            </td>
            <td width="656" valign="top">
                <p>
                    High.
                </p>
            </td>
        </tr>
        <tr>
            <td width="178" valign="top">
                <p>
                    <strong>Estimated Time Needed</strong>
                </p>
            </td>
            <td width="656" valign="top">
                <p>
                    5 Minutes
                </p>
            </td>
        </tr>
        <tr>
            <td width="178" valign="top">
                <p>
                    <strong>Dependency</strong>
                </p>
            </td>
            <td width="656" valign="top">
                <p>
                    Check Interview test cases should pass
                </p>
            </td>
        </tr>
        <tr>
            <td width="178" valign="top">
                <p>
                    <strong>Setup</strong>
                </p>
            </td>
            <td width="656" valign="top">
                <p>
                    A company user should be created.
                </p>
            </td>
        </tr>
        <tr>
            <td width="178" rowspan="4" valign="top">
                <p>
                    <strong>Procedure</strong>
                </p>
            </td>
            <td width="656" valign="top">
                <p>
                    [A01] Go to profile interface.
                </p>
            </td>
        </tr>
        <tr>
            <td width="656" valign="top">
                <p>
                    <strong> </strong>
                    [A02] Select pending approval menu.
                </p>
            </td>
        </tr>
        <tr>
            <td width="656" valign="top">
                <p>
                    <strong> </strong>
                    [A03] Confirm company’s approval.
                </p>
            </td>
        </tr>
        <tr>
            <td width="656" valign="top">
                <p>
                    [V01] Observe that approve to company for internship.
                </p>
            </td>
        </tr>
        <tr>
            <td width="178" valign="top">
                <p>
                    <strong>Cleanup</strong>
                </p>
            </td>
            <td width="656" valign="top">
                <p>
                    -
                </p>
            </td>
        </tr>
    </tbody>
</table>
<p>
    <strong> </strong>
</p>

<p align="center"><strong>57</strong></p>

***

<p>
    <strong>6.5.7.2. UI.CNF.02</strong>
</p>
<p>
    <strong> </strong>
</p>
<table border="1" cellspacing="0" cellpadding="0">
    <tbody>
        <tr>
            <td width="178" valign="top">
                <p>
                    <strong>TC_ID</strong>
                </p>
            </td>
            <td width="656" valign="top">
                <p>
                    UI.CNF.02
                </p>
            </td>
        </tr>
        <tr>
            <td width="178" valign="top">
                <p>
                    <strong>Purpose</strong>
                </p>
            </td>
            <td width="656">
                <p>
                    Reject after company administrator’s internship
                    confirmation for company.
                </p>
            </td>
        </tr>
        <tr>
            <td width="178" valign="top">
                <p>
                    <strong>Requirements</strong>
                </p>
            </td>
            <td width="656" valign="top">
                <p>
                    3.2
                </p>
            </td>
        </tr>
        <tr>
            <td width="178" valign="top">
                <p>
                    <strong>Priority</strong>
                </p>
            </td>
            <td width="656" valign="top">
                <p>
                    High.
                </p>
            </td>
        </tr>
        <tr>
            <td width="178" valign="top">
                <p>
                    <strong>Estimated Time Needed</strong>
                </p>
            </td>
            <td width="656" valign="top">
                <p>
                    5 Minutes
                </p>
            </td>
        </tr>
        <tr>
            <td width="178" valign="top">
                <p>
                    <strong>Dependency</strong>
                </p>
            </td>
            <td width="656" valign="top">
                <p>
                    Check Interview test cases should pass
                </p>
            </td>
        </tr>
        <tr>
            <td width="178" valign="top">
                <p>
                    <strong>Setup</strong>
                </p>
            </td>
            <td width="656" valign="top">
                <p>
                    A company user should be created.
                </p>
            </td>
        </tr>
        <tr>
            <td width="178" rowspan="4" valign="top">
                <p>
                    <strong>Procedure</strong>
                </p>
            </td>
            <td width="656" valign="top">
                <p>
                    [A01] Go to profile interface.
                </p>
            </td>
        </tr>
        <tr>
            <td width="656" valign="top">
                <p>
                    <strong> </strong>
                    [A02] Select pending approval menu.
                </p>
            </td>
        </tr>
        <tr>
            <td width="656" valign="top">
                <p>
                    <strong> </strong>
                    [A03] Reject company’s approval.
                </p>
            </td>
        </tr>
        <tr>
            <td width="656" valign="top">
                <p>
                    [V01] Observe that reject to company for internship.
                </p>
            </td>
        </tr>
        <tr>
            <td width="178" valign="top">
                <p>
                    <strong>Cleanup</strong>
                </p>
            </td>
            <td width="656" valign="top">
                <p>
                    -
                </p>
            </td>
        </tr>
    </tbody>
</table>
<p>
    <strong> </strong>
</p>
<p>
    <strong> </strong>
</p>
<h2>
    6.5.8 CAI.CHCK.01
</h2>
<p>
    <strong>6.5.8.1. CAI.CHCK.01</strong>
</p>
<p>
    <strong> </strong>
</p>
<p>
    <strong> </strong>
</p>
<table border="1" cellspacing="0" cellpadding="0">
    <tbody>
        <tr>
            <td width="178" valign="top">
                <p>
                    <strong>TC_ID</strong>
                </p>
            </td>
            <td width="656" valign="top">
                <p>
                    CAI.CHCK.01
                </p>
            </td>
        </tr>
        <tr>
            <td width="178" valign="top">
                <p>
                    <strong>Purpose</strong>
                </p>
            </td>
            <td width="656">
                <p>
                    Check and evaluate the student’ interview in list.
                </p>
            </td>
        </tr>
        <tr>
            <td width="178" valign="top">
                <p>
                    <strong>Requirements</strong>
                </p>
            </td>
            <td width="656" valign="top">
                <p>
                    3.2
                </p>
            </td>
        </tr>
        <tr>
            <td width="178" valign="top">
                <p>
                    <strong>Priority</strong>
                </p>
            </td>
            <td width="656" valign="top">
                <p>
                    High.
                </p>
            </td>
        </tr>
        <tr>
            <td width="178" valign="top">
                <p>
                    <strong>Estimated Time Needed</strong>
                </p>
            </td>
            <td width="656" valign="top">
                <p>
                    5 Minutes
                </p>
            </td>
        </tr>
        <tr>
            <td width="178" valign="top">
                <p>
                    <strong>Dependency</strong>
                </p>
            </td>
            <td width="656" valign="top">
                <p>
                    Check Interview test cases should pass
                </p>
            </td>
        </tr>
        <tr>
            <td width="178" valign="top">
                <p>
                    <strong>Setup</strong>
                </p>
            </td>
            <td width="656" valign="top">
                <p>
                    A company user should be created.
                </p>
            </td>
        </tr>
        <tr>
            <td width="178" rowspan="4" valign="top">
                <p>
                    <strong>Procedure</strong>
                </p>
            </td>
            <td width="656" valign="top">
                <p>
                    [A01] Go to request list at company administrator
                    interface.
                </p>
            </td>
        </tr>
        <tr>
            <td width="656" valign="top">
                <p>
                    <strong> </strong>
                    [A02] Select a user
                </p>
            </td>
        </tr>
        <tr>
            <td width="656" valign="top">
                <p>
                    <strong> </strong>
                    [A03] Check and evaluate user’s interview reports.
                </p>
            </td>
        </tr>
        <tr>
            <td width="656" valign="top">
                <p>
                    [V01] Observe that the check and evaluate interview is
                    successful.
                </p>
            </td>
        </tr>
        <tr>
            <td width="178" valign="top">
                <p>
                    <strong>Cleanup</strong>
                </p>
            </td>
            <td width="656" valign="top">
                <p>
                    -
                </p>
            </td>
        </tr>
    </tbody>
</table>

<p align="center"><strong>58</strong></p>

***

<h2>
    6.5.9 CAI.FB.01
</h2>
<p>
    <strong> </strong>
</p>
<p>
    <strong>6.5.9.1. CAI.FB.01</strong>
</p>
<p>
    <strong> </strong>
</p>
<table border="1" cellspacing="0" cellpadding="0">
    <tbody>
        <tr>
            <td width="178" valign="top">
                <p>
                    <strong>TC_ID</strong>
                </p>
            </td>
            <td width="656" valign="top">
                <p>
                    CAI.FB.01
                </p>
            </td>
        </tr>
        <tr>
            <td width="178" valign="top">
                <p>
                    <strong>Purpose</strong>
                </p>
            </td>
            <td width="656">
                <p>
                    Send feedback to user when interview evalute is done and
                    approve it.
                </p>
            </td>
        </tr>
        <tr>
            <td width="178" valign="top">
                <p>
                    <strong>Requirements</strong>
                </p>
            </td>
            <td width="656" valign="top">
                <p>
                    3.2
                </p>
            </td>
        </tr>
        <tr>
            <td width="178" valign="top">
                <p>
                    <strong>Priority</strong>
                </p>
            </td>
            <td width="656" valign="top">
                <p>
                    High.
                </p>
            </td>
        </tr>
        <tr>
            <td width="178" valign="top">
                <p>
                    <strong>Estimated Time Needed</strong>
                </p>
            </td>
            <td width="656" valign="top">
                <p>
                    5 Minutes
                </p>
            </td>
        </tr>
        <tr>
            <td width="178" valign="top">
                <p>
                    <strong>Dependency</strong>
                </p>
            </td>
            <td width="656" valign="top">
                <p>
                    Send Feedback test cases should pass
                </p>
            </td>
        </tr>
        <tr>
            <td width="178" valign="top">
                <p>
                    <strong>Setup</strong>
                </p>
            </td>
            <td width="656" valign="top">
                <p>
                    A company user should be created.
                </p>
            </td>
        </tr>
        <tr>
            <td width="178" rowspan="4" valign="top">
                <p>
                    <strong>Procedure</strong>
                </p>
            </td>
            <td width="656" valign="top">
                <p>
                    [A01] Go to request list at company administrator
                    interface.
                </p>
            </td>
        </tr>
        <tr>
            <td width="656" valign="top">
                <p>
                    <strong> </strong>
                    [A02] Select the checked and evaluated user
                </p>
            </td>
        </tr>
        <tr>
            <td width="656" valign="top">
                <p>
                    <strong> </strong>
                    [A03] Send feedback and approval the user.
                </p>
            </td>
        </tr>
        <tr>
            <td width="656" valign="top">
                <p>
                    [V01] Observe that the feedback sent and approved the user.
                </p>
            </td>
        </tr>
        <tr>
            <td width="178" valign="top">
                <p>
                    <strong>Cleanup</strong>
                </p>
            </td>
            <td width="656" valign="top">
                <p>
                    -
                </p>
            </td>
        </tr>
    </tbody>
</table>
<p>
    <strong> </strong>
</p>
<p>
    <strong>6.5.9.2. CAI.FB.01</strong>
</p>
<p>
    <strong> </strong>
</p>
<table border="1" cellspacing="0" cellpadding="0">
    <tbody>
        <tr>
            <td width="178" valign="top">
                <p>
                    <strong>TC_ID</strong>
                </p>
            </td>
            <td width="656" valign="top">
                <p>
                    CAI.FB.02
                </p>
            </td>
        </tr>
        <tr>
            <td width="178" valign="top">
                <p>
                    <strong>Purpose</strong>
                </p>
            </td>
            <td width="656">
                <p>
                    Send feedback to user when interview evalute is done and
                    reject it.
                </p>
            </td>
        </tr>
        <tr>
            <td width="178" valign="top">
                <p>
                    <strong>Requirements</strong>
                </p>
            </td>
            <td width="656" valign="top">
                <p>
                    3.2
                </p>
            </td>
        </tr>
        <tr>
            <td width="178" valign="top">
                <p>
                    <strong>Priority</strong>
                </p>
            </td>
            <td width="656" valign="top">
                <p>
                    High.
                </p>
            </td>
        </tr>
        <tr>
            <td width="178" valign="top">
                <p>
                    <strong>Estimated Time Needed</strong>
                </p>
            </td>
            <td width="656" valign="top">
                <p>
                    5 Minutes
                </p>
            </td>
        </tr>
        <tr>
            <td width="178" valign="top">
                <p>
                    <strong>Dependency</strong>
                </p>
            </td>
            <td width="656" valign="top">
                <p>
                    Send Feedback test cases should pass
                </p>
            </td>
        </tr>
        <tr>
            <td width="178" valign="top">
                <p>
                    <strong>Setup</strong>
                </p>
            </td>
            <td width="656" valign="top">
                <p>
                    A company user should be created.
                </p>
            </td>
        </tr>
        <tr>
            <td width="178" rowspan="4" valign="top">
                <p>
                    <strong>Procedure</strong>
                </p>
            </td>
            <td width="656" valign="top">
                <p>
                    [A01] Go to request list at company administrator
                    interface.
                </p>
            </td>
        </tr>
        <tr>
            <td width="656" valign="top">
                <p>
                    <strong> </strong>
                    [A02] Select the checked and evaluated user
                </p>
            </td>
        </tr>
        <tr>
            <td width="656" valign="top">
                <p>
                    <strong> </strong>
                    [A03] Send feedback and reject the user.
                </p>
            </td>
        </tr>
        <tr>
            <td width="656" valign="top">
                <p>
                    [V01] Observe that the feedback sent and rejected the user.
                </p>
            </td>
        </tr>
        <tr>
            <td width="178" valign="top">
                <p>
                    <strong>Cleanup</strong>
                </p>
            </td>
            <td width="656" valign="top">
                <p>
                    -
                </p>
            </td>
        </tr>
    </tbody>
</table>
<p>
    <strong> </strong>
</p>
<p>
    <strong> </strong>
</p>
<p>
    <strong> </strong>
</p>

<p align="center"><strong>59</strong></p>

***

<h2>
    6.5.10 CAI.CNF.01
</h2>
<p>
    6.5.10.1. CAI.CNF.01
</p>
<table border="1" cellspacing="0" cellpadding="0">
    <tbody>
        <tr>
            <td width="178" valign="top">
                <p>
                    <strong>TC_ID</strong>
                </p>
            </td>
            <td width="656" valign="top">
                <p>
                    CAI.CNF.01
                </p>
            </td>
        </tr>
        <tr>
            <td width="178" valign="top">
                <p>
                    <strong>Purpose</strong>
                </p>
            </td>
            <td width="656">
                <p>
                    Confirm student’s internship.
                </p>
            </td>
        </tr>
        <tr>
            <td width="178" valign="top">
                <p>
                    <strong>Requirements</strong>
                </p>
            </td>
            <td width="656" valign="top">
                <p>
                    3.3
                </p>
            </td>
        </tr>
        <tr>
            <td width="178" valign="top">
                <p>
                    <strong>Priority</strong>
                </p>
            </td>
            <td width="656" valign="top">
                <p>
                    High.
                </p>
            </td>
        </tr>
        <tr>
            <td width="178" valign="top">
                <p>
                    <strong>Estimated Time Needed</strong>
                </p>
            </td>
            <td width="656" valign="top">
                <p>
                    5 Minutes
                </p>
            </td>
        </tr>
        <tr>
            <td width="178" valign="top">
                <p>
                    <strong>Dependency</strong>
                </p>
            </td>
            <td width="656" valign="top">
                <p>
                    Add Company test cases should pass
                </p>
            </td>
        </tr>
        <tr>
            <td width="178" valign="top">
                <p>
                    <strong>Setup</strong>
                </p>
            </td>
            <td width="656" valign="top">
                <p>
                    A admin user should be created.
                </p>
            </td>
        </tr>
        <tr>
            <td width="178" rowspan="4" valign="top">
                <p>
                    <strong>Procedure</strong>
                </p>
            </td>
            <td width="656" valign="top">
                <p>
                    [A01] Go to company administrator interface.
                </p>
            </td>
        </tr>
        <tr>
            <td width="656" valign="top">
                <p>
                    <strong> </strong>
                    [A02] Review the user’s list.
                </p>
            </td>
        </tr>
        <tr>
            <td width="656" valign="top">
                <p>
                    <strong> </strong>
                    [A03] Confirm the student after review and evaluate
                    internship.
                </p>
            </td>
        </tr>
        <tr>
            <td width="656" valign="top">
                <p>
                    [V01] Observe that confirm student’s internship.
                </p>
            </td>
        </tr>
        <tr>
            <td width="178" valign="top">
                <p>
                    <strong>Cleanup</strong>
                </p>
            </td>
            <td width="656" valign="top">
                <p>
                    -
                </p>
            </td>
        </tr>
    </tbody>
</table>
<p>
    <strong> </strong>
</p>
<p>
    6.5.10.2. CAI.CNF.02
</p>
<table border="1" cellspacing="0" cellpadding="0">
    <tbody>
        <tr>
            <td width="178" valign="top">
                <p>
                    <strong>TC_ID</strong>
                </p>
            </td>
            <td width="656" valign="top">
                <p>
                    CAI.CNF.02
                </p>
            </td>
        </tr>
        <tr>
            <td width="178" valign="top">
                <p>
                    <strong>Purpose</strong>
                </p>
            </td>
            <td width="656">
                <p>
                    Reject student’s internship.
                </p>
            </td>
        </tr>
        <tr>
            <td width="178" valign="top">
                <p>
                    <strong>Requirements</strong>
                </p>
            </td>
            <td width="656" valign="top">
                <p>
                    3.3
                </p>
            </td>
        </tr>
        <tr>
            <td width="178" valign="top">
                <p>
                    <strong>Priority</strong>
                </p>
            </td>
            <td width="656" valign="top">
                <p>
                    High.
                </p>
            </td>
        </tr>
        <tr>
            <td width="178" valign="top">
                <p>
                    <strong>Estimated Time Needed</strong>
                </p>
            </td>
            <td width="656" valign="top">
                <p>
                    5 Minutes
                </p>
            </td>
        </tr>
        <tr>
            <td width="178" valign="top">
                <p>
                    <strong>Dependency</strong>
                </p>
            </td>
            <td width="656" valign="top">
                <p>
                    Add Company test cases should pass
                </p>
            </td>
        </tr>
        <tr>
            <td width="178" valign="top">
                <p>
                    <strong>Setup</strong>
                </p>
            </td>
            <td width="656" valign="top">
                <p>
                    A admin user should be created.
                </p>
            </td>
        </tr>
        <tr>
            <td width="178" rowspan="4" valign="top">
                <p>
                    <strong>Procedure</strong>
                </p>
            </td>
            <td width="656" valign="top">
                <p>
                    [A01] Go to company administrator interface.
                </p>
            </td>
        </tr>
        <tr>
            <td width="656" valign="top">
                <p>
                    <strong> </strong>
                    [A02] Review the user’s list.
                </p>
            </td>
        </tr>
        <tr>
            <td width="656" valign="top">
                <p>
                    <strong> </strong>
                    [A03] Reject the student after review and evaluate
                    internship.
                </p>
            </td>
        </tr>
        <tr>
            <td width="656" valign="top">
                <p>
                    [V01] Observe that reject student’s internship.
                </p>
            </td>
        </tr>
        <tr>
            <td width="178" valign="top">
                <p>
                    <strong>Cleanup</strong>
                </p>
            </td>
            <td width="656" valign="top">
                <p>
                    -
                </p>
            </td>
        </tr>
    </tbody>
</table>
<p>
    <strong> </strong>
</p>

<p align="center"><strong>60</strong></p>

***

<h2>
    6.5.11 CAI.ULN.01
</h2>
<p>
    6.5.11.1. CAI.ULN.01
</p>
<table border="1" cellspacing="0" cellpadding="0">
    <tbody>
        <tr>
            <td width="178" valign="top">
                <p>
                    <strong>TC_ID</strong>
                </p>
            </td>
            <td width="656" valign="top">
                <p>
                    CAI.ULN.01
                </p>
            </td>
        </tr>
        <tr>
            <td width="178" valign="top">
                <p>
                    <strong>Purpose</strong>
                </p>
            </td>
            <td width="656">
                <p>
                    See notifications when students apply the interview to own
                    company.
                </p>
            </td>
        </tr>
        <tr>
            <td width="178" valign="top">
                <p>
                    <strong>Requirements</strong>
                </p>
            </td>
            <td width="656" valign="top">
                <p>
                    3.3
                </p>
            </td>
        </tr>
        <tr>
            <td width="178" valign="top">
                <p>
                    <strong>Priority</strong>
                </p>
            </td>
            <td width="656" valign="top">
                <p>
                    High.
                </p>
            </td>
        </tr>
        <tr>
            <td width="178" valign="top">
                <p>
                    <strong>Estimated Time Needed</strong>
                </p>
            </td>
            <td width="656" valign="top">
                <p>
                    5 Minutes
                </p>
            </td>
        </tr>
        <tr>
            <td width="178" valign="top">
                <p>
                    <strong>Dependency</strong>
                </p>
            </td>
            <td width="656" valign="top">
                <p>
                    Add Company test cases should pass
                </p>
            </td>
        </tr>
        <tr>
            <td width="178" valign="top">
                <p>
                    <strong>Setup</strong>
                </p>
            </td>
            <td width="656" valign="top">
                <p>
                    A admin user should be created.
                </p>
            </td>
        </tr>
        <tr>
            <td width="178" rowspan="4" valign="top">
                <p>
                    <strong>Procedure</strong>
                </p>
            </td>
            <td width="656" valign="top">
                <p>
                    [A01] Go to company administrator interface.
                </p>
            </td>
        </tr>
        <tr>
            <td width="656" valign="top">
                <p>
                    <strong> </strong>
                    [A02] Be notified from student’s interview if any apply.
                </p>
            </td>
        </tr>
        <tr>
            <td width="656" valign="top">
                <p>
                    <strong> </strong>
                    [A03] Review the user’s list.
                </p>
            </td>
        </tr>
        <tr>
            <td width="656" valign="top">
                <p>
                    [V01] Observe that get a notification from apply of
                    student.
                </p>
            </td>
        </tr>
        <tr>
            <td width="178" valign="top">
                <p>
                    <strong>Cleanup</strong>
                </p>
            </td>
            <td width="656" valign="top">
                <p>
                    -
                </p>
            </td>
        </tr>
    </tbody>
</table>
<p>
    <strong> </strong>
</p>
<p>
    <strong> </strong>
</p>
<p>
    <strong> </strong>
</p>

<p align="center"><strong>61</strong></p>

***

<h2>
    6.5.12 SAI.ADC.01
</h2>
<p>
    <strong>6.5.12.1. SAI.ADC.01</strong>
</p>
<p>
    <strong> </strong>
</p>
<table border="1" cellspacing="0" cellpadding="0">
    <tbody>
        <tr>
            <td width="178" valign="top">
                <p>
                    <strong>TC_ID</strong>
                </p>
            </td>
            <td width="656" valign="top">
                <p>
                    SAI.ADC.01
                </p>
            </td>
        </tr>
        <tr>
            <td width="178" valign="top">
                <p>
                    <strong>Purpose</strong>
                </p>
            </td>
            <td width="656">
                <p>
                    Add the company if the companies wills to register
                    themselves and validates administrators and create a
                    company account.
                </p>
            </td>
        </tr>
        <tr>
            <td width="178" valign="top">
                <p>
                    <strong>Requirements</strong>
                </p>
            </td>
            <td width="656" valign="top">
                <p>
                    3.3
                </p>
            </td>
        </tr>
        <tr>
            <td width="178" valign="top">
                <p>
                    <strong>Priority</strong>
                </p>
            </td>
            <td width="656" valign="top">
                <p>
                    High.
                </p>
            </td>
        </tr>
        <tr>
            <td width="178" valign="top">
                <p>
                    <strong>Estimated Time Needed</strong>
                </p>
            </td>
            <td width="656" valign="top">
                <p>
                    5 Minutes
                </p>
            </td>
        </tr>
        <tr>
            <td width="178" valign="top">
                <p>
                    <strong>Dependency</strong>
                </p>
            </td>
            <td width="656" valign="top">
                <p>
                    Add Company test cases should pass
                </p>
            </td>
        </tr>
        <tr>
            <td width="178" valign="top">
                <p>
                    <strong>Setup</strong>
                </p>
            </td>
            <td width="656" valign="top">
                <p>
                    A admin user should be created.
                </p>
            </td>
        </tr>
        <tr>
            <td width="178" rowspan="4" valign="top">
                <p>
                    <strong>Procedure</strong>
                </p>
            </td>
            <td width="656" valign="top">
                <p>
                    [A01] Go to system administrator interface.
                </p>
            </td>
        </tr>
        <tr>
            <td width="656" valign="top">
                <p>
                    <strong> </strong>
                    [A02] Click “Add” the button.
                </p>
            </td>
        </tr>
        <tr>
            <td width="656" valign="top">
                <p>
                    <strong> </strong>
                    [A03] Fill the company and super advisor’s name.
                </p>
            </td>
        </tr>
        <tr>
            <td width="656" valign="top">
                <p>
                    [V01] Observe that the a new company and company
                    administrator account created.
                </p>
            </td>
        </tr>
        <tr>
            <td width="178" valign="top">
                <p>
                    <strong>Cleanup</strong>
                </p>
            </td>
            <td width="656" valign="top">
                <p>
                    -
                </p>
            </td>
        </tr>
    </tbody>
</table>
<p>
    <strong> </strong>
</p>
<p>
    <strong>6.5.12.2. SAI.ADC.02</strong>
</p>
<p>
    <strong> </strong>
</p>
<table border="1" cellspacing="0" cellpadding="0">
    <tbody>
        <tr>
            <td width="178" valign="top">
                <p>
                    <strong>TC_ID</strong>
                </p>
            </td>
            <td width="656" valign="top">
                <p>
                    SAI.ADC.02
                </p>
            </td>
        </tr>
        <tr>
            <td width="178" valign="top">
                <p>
                    <strong>Purpose</strong>
                </p>
            </td>
            <td width="656">
                <p>
                    Cannot add the company if company has exits in database.
                </p>
            </td>
        </tr>
        <tr>
            <td width="178" valign="top">
                <p>
                    <strong>Requirements</strong>
                </p>
            </td>
            <td width="656" valign="top">
                <p>
                    3.3
                </p>
            </td>
        </tr>
        <tr>
            <td width="178" valign="top">
                <p>
                    <strong>Priority</strong>
                </p>
            </td>
            <td width="656" valign="top">
                <p>
                    High.
                </p>
            </td>
        </tr>
        <tr>
            <td width="178" valign="top">
                <p>
                    <strong>Estimated Time Needed</strong>
                </p>
            </td>
            <td width="656" valign="top">
                <p>
                    5 Minutes
                </p>
            </td>
        </tr>
        <tr>
            <td width="178" valign="top">
                <p>
                    <strong>Dependency</strong>
                </p>
            </td>
            <td width="656" valign="top">
                <p>
                    Add Company test cases should pass
                </p>
            </td>
        </tr>
        <tr>
            <td width="178" valign="top">
                <p>
                    <strong>Setup</strong>
                </p>
            </td>
            <td width="656" valign="top">
                <p>
                    A admin user should be created.
                </p>
            </td>
        </tr>
        <tr>
            <td width="178" rowspan="4" valign="top">
                <p>
                    <strong>Procedure</strong>
                </p>
            </td>
            <td width="656" valign="top">
                <p>
                    [A01] Go to system administrator interface.
                </p>
            </td>
        </tr>
        <tr>
            <td width="656" valign="top">
                <p>
                    <strong> </strong>
                    [A02] Click “Add” the button.
                </p>
            </td>
        </tr>
        <tr>
            <td width="656" valign="top">
                <p>
                    <strong> </strong>
                    [A03] Fill the company and super advisor’s name.
                </p>
            </td>
        </tr>
        <tr>
            <td width="656" valign="top">
                <p>
                    [V01] Observe that “This company already in database”
                    message and go back to interface.
                </p>
            </td>
        </tr>
        <tr>
            <td width="178" valign="top">
                <p>
                    <strong>Cleanup</strong>
                </p>
            </td>
            <td width="656" valign="top">
                <p>
                    -
                </p>
            </td>
        </tr>
    </tbody>
</table>
<p>
    <strong> </strong>
</p>
<p>
    <strong> </strong>
</p>

<p align="center"><strong>62</strong></p>

***

<h2>
    6.5.13 SAI.RMC.01
</h2>
<p>
    <strong>6.5.13.1 SAI.RMC.01</strong>
</p>
<p>
    <strong> </strong>
</p>
<p>
    <strong> </strong>
</p>
<table border="1" cellspacing="0" cellpadding="0">
    <tbody>
        <tr>
            <td width="178" valign="top">
                <p>
                    <strong>TC_ID</strong>
                </p>
            </td>
            <td width="656" valign="top">
                <p>
                    SAI.RMC.01
                </p>
            </td>
        </tr>
        <tr>
            <td width="178" valign="top">
                <p>
                    <strong>Purpose</strong>
                </p>
            </td>
            <td width="656">
                <p>
                    Remove the company if the company will no longer available
                    for internship and also remove the company administrator
                    account.
                </p>
            </td>
        </tr>
        <tr>
            <td width="178" valign="top">
                <p>
                    <strong>Requirements</strong>
                </p>
            </td>
            <td width="656" valign="top">
                <p>
                    3.3
                </p>
            </td>
        </tr>
        <tr>
            <td width="178" valign="top">
                <p>
                    <strong>Priority</strong>
                </p>
            </td>
            <td width="656" valign="top">
                <p>
                    High.
                </p>
            </td>
        </tr>
        <tr>
            <td width="178" valign="top">
                <p>
                    <strong>Estimated Time Needed</strong>
                </p>
            </td>
            <td width="656" valign="top">
                <p>
                    5 Minutes
                </p>
            </td>
        </tr>
        <tr>
            <td width="178" valign="top">
                <p>
                    <strong>Dependency</strong>
                </p>
            </td>
            <td width="656" valign="top">
                <p>
                    Remove Company test cases should pass
                </p>
            </td>
        </tr>
        <tr>
            <td width="178" valign="top">
                <p>
                    <strong>Setup</strong>
                </p>
            </td>
            <td width="656" valign="top">
                <p>
                    A admin user should be created.
                </p>
            </td>
        </tr>
        <tr>
            <td width="178" rowspan="4" valign="top">
                <p>
                    <strong>Procedure</strong>
                </p>
            </td>
            <td width="656" valign="top">
                <p>
                    [A01] Go to system administrator interface.
                </p>
            </td>
        </tr>
        <tr>
            <td width="656" valign="top">
                <p>
                    <strong> </strong>
                    [A02] Click “Remove” the button.
                </p>
            </td>
        </tr>
        <tr>
            <td width="656" valign="top">
                <p>
                    <strong> </strong>
                    [A03] Apply to “Yes” button for sure.
                </p>
            </td>
        </tr>
        <tr>
            <td width="656" valign="top">
                <p>
                    [V01] Observe that “This company deletes completely”
                    message and go back to interface.
                </p>
            </td>
        </tr>
        <tr>
            <td width="178" valign="top">
                <p>
                    <strong>Cleanup</strong>
                </p>
            </td>
            <td width="656" valign="top">
                <p>
                    -
                </p>
            </td>
        </tr>
    </tbody>
</table>
<p>
    <strong> </strong>
</p>
<p>
    <strong> </strong>
</p>

<p align="center"><strong>63</strong></p>

***

<h2>
    6.5.14 SAI.RUL.01
</h2>
<p>
    <strong>6.5.14.1 SAI.RUL.01</strong>
</p>
<p>
    <strong> </strong>
</p>
<p>
    <strong> </strong>
</p>
<table border="1" cellspacing="0" cellpadding="0">
    <tbody>
        <tr>
            <td width="178" valign="top">
                <p>
                    <strong>TC_ID</strong>
                </p>
            </td>
            <td width="656" valign="top">
                <p>
                    SAI.RUL.01
                </p>
            </td>
        </tr>
        <tr>
            <td width="178" valign="top">
                <p>
                    <strong>Purpose</strong>
                </p>
            </td>
            <td width="656">
                <p>
                    Review user’s list, which mean that user’s information,
                    appeals company, specialty area and when to work and
                    approvals.
                </p>
            </td>
        </tr>
        <tr>
            <td width="178" valign="top">
                <p>
                    <strong>Requirements</strong>
                </p>
            </td>
            <td width="656" valign="top">
                <p>
                    3.3
                </p>
            </td>
        </tr>
        <tr>
            <td width="178" valign="top">
                <p>
                    <strong>Priority</strong>
                </p>
            </td>
            <td width="656" valign="top">
                <p>
                    High.
                </p>
            </td>
        </tr>
        <tr>
            <td width="178" valign="top">
                <p>
                    <strong>Estimated Time Needed</strong>
                </p>
            </td>
            <td width="656" valign="top">
                <p>
                    5 Minutes
                </p>
            </td>
        </tr>
        <tr>
            <td width="178" valign="top">
                <p>
                    <strong>Dependency</strong>
                </p>
            </td>
            <td width="656" valign="top">
                <p>
                    Remove Company test cases should pass
                </p>
            </td>
        </tr>
        <tr>
            <td width="178" valign="top">
                <p>
                    <strong>Setup</strong>
                </p>
            </td>
            <td width="656" valign="top">
                <p>
                    A admin user should be created.
                </p>
            </td>
        </tr>
        <tr>
            <td width="178" rowspan="3" valign="top">
                <p>
                    <strong>Procedure</strong>
                </p>
            </td>
            <td width="656" valign="top">
                <p>
                    [A01] Go to system administrator interface.
                </p>
            </td>
        </tr>
        <tr>
            <td width="656" valign="top">
                <p>
                    <strong> </strong>
                    [A02] Click user’s list
                </p>
            </td>
        </tr>
        <tr>
            <td width="656" valign="top">
                <p>
                    [V01] Observe that show the user’s list for information.
                </p>
            </td>
        </tr>
        <tr>
            <td width="178" valign="top">
                <p>
                    <strong>Cleanup</strong>
                </p>
            </td>
            <td width="656" valign="top">
                <p>
                    -
                </p>
            </td>
        </tr>
    </tbody>
</table>
<p>
    <strong> </strong>
</p>
<p>
    <strong> </strong>
</p>
<p>
    <strong> </strong>
</p>

<p align="center"><strong>64</strong></p>

***

<p>
    <strong>7. </strong>
    <strong>Conclusion</strong>
</p>
<p>
    &nbsp;&nbsp;As a result, this web application will bring improvement to Internship
    Management System and I believe that there is requisition for such a web
    application system. After literature research, I have done about Software
    Requirement Specifications (SRS) as well as the all functional requirements
    specification and Software Design Definition (SSD). I saw the benefits of
    progressing as planned. I wrote Software Design Definition (SSD) report
    using the information that I wrote in Software Requirement Specifications
    (SRS) report and used the information I learned in the literature research
    review. After finishing the project, Computer Engineering students at
    Çankaya University will facilitate the study of students who want to find
    suitable internships to translate their theoretical skills into productive
    internship experiences.
</p>
<p>
    <strong>8. </strong>
    <strong>Acknowledgement</strong>
</p>
<p>
    &nbsp;&nbsp;I would like to than my advisor Yrd. Doç. Dr. Reza ZARE HASSANPOUR for his
    guiding and supporting me over the semester. His discussion, ideas, and
    feedback of computer science have been invaluable and helped us during the
    preparing this statements and his support kept us on the track.
</p>

<p align="center"><strong>65</strong></p>