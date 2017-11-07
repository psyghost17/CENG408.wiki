<p>
    <p align="center">
    <img
        width="150"
        height="150"
        src="http://i63.tinypic.com/123ry2b.jpg"
    />
</p>
    <a name="page1"></a>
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
    <strong>Software Requirements Specification</strong>
</p>
<p align="center">
    <strong>v1.2</strong>
</p>
<p align="center">
    <strong> </strong>
</p>
<p align="center">
    <strong> </strong>
</p>
<p align="center">
    <strong>CENG 407</strong>
</p>
<p align="center">
    <strong></strong>
</p>
<p align="center">
    Innovative System Design and Development I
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
Advisor: <em>Asist. </em><em>Yrd. Doç. Dr. Reza ZARE HASSANPOUR</em>    <strong></strong>
</p>
<p>
    <strong></strong>
</p>
<p>
    <strong></strong>
</p>
<p>
    <strong></strong>
</p>
<p>
    <strong></strong>
</p>
<p>
    <strong></strong>
</p>
<p>
    <strong></strong>
</p>
<p>
    <strong></strong>
</p>

***

<strong>
    <br clear="all"/>
</strong>
<p>
    <strong> </strong>
</p>

***

<p>
    <strong>Table of Contents</strong>
</p>
<p>
    <strong>
    1.
    Introduction....................................................................................................................................
    3
    </strong>
</p>
<p>
    &nbsp;&nbsp;1.1
    Purpose.......................................................................................................................................
    3
</p>
<p>
    &nbsp;&nbsp;1.2 Scope of
    Project..........................................................................................................................
    3
</p>
<p>
    &nbsp;&nbsp;1.3
    Definitions..................................................................................................................................
    4
</p>
<p>
    &nbsp;&nbsp;1.4 Overview of
    Document..............................................................................................................
    4
</p>
<p>
    <strong>
    2. Overall
    Description........................................................................................................................
    5
    </strong>
</p>
<p>
    &nbsp;&nbsp;2.1 Product
    Perspective....................................................................................................................
    5
</p>
<p>
    &nbsp;&nbsp;2.2 Functional Requirements
    Specification......................................................................................
    6
</p>
<p>
    &nbsp;&nbsp;&nbsp;&nbsp;2.2.1 User Use
    Case......................................................................................................................
    6
</p>
<p>
    &nbsp;&nbsp;&nbsp;&nbsp;2.2.2 System Admin Use
    Case...................................................................................................
    12
</p>
<p>
    &nbsp;&nbsp;&nbsp;&nbsp;2.2.3 Company Admin Use
    Case................................................................................................
    14
</p>
<p>
    &nbsp;&nbsp;2.3 User
    Characteristics..................................................................................................................
    15
</p>
<p>
    &nbsp;&nbsp;2.4 Non-Functional
    Requirements..................................................................................................
    15
</p>
<p>
    &nbsp;&nbsp;2.5 Requirements
    Specification......................................................................................................
    16
</p>
<p>
    &nbsp;&nbsp;&nbsp;&nbsp;2.5.1 Functional
    Requirements...................................................................................................
    16
</p>
<p>
    &nbsp;&nbsp;&nbsp;&nbsp;2.5.2 Logical Database
    Requirements........................................................................................
    20
</p>
<p><strong>
    3.
    References.....................................................................................................................................
    22
</strong>
</p>
<p>
    <strong>
    List of Figures
</strong>
</p>
<p>
    Figure 1: Common Use
    Case...............................................................................................................
    5
</p>
<p>
    Figure 2: Register to Web
    Application................................................................................................
    6
</p>
<p>
    Figure 3: Login to Web
    Application....................................................................................................
    7
</p>
<p>
    Figure 4: Fill the
    Information...............................................................................................................
    8
</p>
<p>
    Figure 5: Select
    Company....................................................................................................................
    9
</p>
<p>
    Figure 6: Search
    Company.................................................................................................................
    10
</p>
<p>
    Figure 7:
    Interview.............................................................................................................................
    11
</p>
<p>
    Figure 8: Add
    Company.....................................................................................................................
    12
</p>
<p>
    Figure 9: Remove
    Company..............................................................................................................
    13
</p>
<p>
    Figure 10: Check
    Interview................................................................................................................
    14
</p>
<p>
    Figure 11: Send
    Feedback..................................................................................................................
    14
</p>
<p>
    <strong> </strong>
</p>

***

<strong>
    <br clear="all"/>
</strong>
<p>
    <strong>1. </strong>
    <strong>Introduction</strong>
</p>
<p>
    <strong>&nbsp;&nbsp;1.1. </strong>
    <strong>Purpose</strong>
    <strong></strong>
</p>
<p>
    &nbsp;&nbsp;&nbsp;The purpose of this software requirements specification describes the
    requirements and specifications of Internship Management System. This
    document explains specifically how the requirements of the software systems
    were captured. It ensures the functional and non-functional requirements of
    system and database entities are explained.
</p>
<p>
    <strong>&nbsp;&nbsp;1.2. </strong>
    <strong>Scope of Project</strong>
</p>
<p>
    &nbsp;&nbsp;&nbsp;Internship Management System project is a very useful web application [3]
    for education industry. It stores information of all the students and
    internship company record. Based on Wen application system is categorized
    according to various streams. Various internship companies access the
    information of students, also students provide their information and can
    update it. Student profiles including enhanced CV with online test scores.
    Companies post available vacancies and internships, online interview [5]
    with candidates, score candidates. Semi-automatic assignment of candidates
    (students) with the available position with the best match. Students
    chooses the part they want to do for the internship, also the system will
    list the company names for students choose. After students chooses the most
    suitable company. If the company has quotas, it able to choose and apply.
    Otherwise, it will be able to choose another company. Selected company will
    be applied to student (e.g. test case, reports etc.). Annual reports of the
    progress will be generated for the internship committee. Internship report
    may be collected online and digitally signed as well. Feedbacks sent to
    students about the selected company. Student’s accesses information about
    placement. The purpose of this application is find appropriate internship
    workplace to translate their theoretical skills to efficient internship
    experience.
</p>
<p>
    <strong> </strong>
</p>
<p>
    <strong> </strong>
</p>
<p>
    <strong> </strong>
</p>
<p>
    <strong> </strong>
</p>
<p>
    <strong> </strong>
</p>
<p>
    <strong> </strong>
</p>
<p>
    <strong> </strong>
</p>
<p>
    <strong> </strong>
</p>
<p>
    <strong> </strong>
</p>
<p>
    <strong> </strong>
</p>
<p>
    <strong> </strong>
</p>

***

<p>
    <strong>&nbsp;&nbsp;1.3. </strong>
    <strong>Definitions</strong>
</p>
<p align="center">
<table border="1" cellspacing="0" cellpadding="0">
    <tbody>
        <tr>
            <td width="302" valign="top">
                <p align="center">
                    <strong>TERM</strong>
                </p>
            </td>
            <td width="302" valign="top">
                <p align="center">
                    <strong>DEFINITION</strong>
                </p>
            </td>
        </tr>
        <tr>
            <td width="302" valign="top">
                <p align="center">
                    System User
                </p>
            </td>
            <td width="302" valign="top">
                <p>
                    The person who can make only certain checks in the system
                    like choosing student.
                </p>
            </td>
        </tr>
        <tr>
            <td width="302" valign="top">
                <p align="center">
                    System Administrator
                </p>
            </td>
            <td width="302" valign="top">
                <p>
                    The person who maintain order of system like add/drop
                    companies, students, changing user information and company
                    name.
                </p>
            </td>
        </tr>
        <tr>
            <td width="302" valign="top">
                <p align="center">
                    Company Administrator
                </p>
            </td>
            <td width="302" valign="top">
                <p>
                    The person who can make only certain checks the student’s
                    interview reports or test cases.
                </p>
            </td>
        </tr>
        <tr>
            <td width="302" valign="top">
                <p align="center">
                    Database
                </p>
            </td>
            <td width="302" valign="top">
                <p>
                    An organized collection of data [1].
                </p>
            </td>
        </tr>
        <tr>
            <td width="302" valign="top">
                <p align="center">
                    Student
                </p>
            </td>
            <td width="302" valign="top">
                <p>
                    User type.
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
    <strong>&nbsp;&nbsp;1.4. </strong>
    <strong>Overview of the Document</strong>
    <strong></strong>
</p>
<p>
    &nbsp;&nbsp;&nbsp;&nbsp;This document will consist of many sections about what system should do.
    The first section describes the purpose of this document, illustrated below
    are the functional and non-functional requirements of the system. The
    second section of this document, System Administrator, Company
    Administrator and User requirements will be explained with using use case
    diagrams. All of these sections will be in product perspective and product
    functionality parts. The last part of this document is requirement
    specification will be explained.
</p>

<p>
    <strong>2. </strong>
    <strong>Overall Description</strong>
</p>
<p>
    <strong>&nbsp;&nbsp;2.1. </strong>
    <strong>Product Perspective</strong>
    <strong></strong>
</p>
<p>
    <p align="center">
    <img
        width="642"
        height="511"
        src="http://i63.tinypic.com/9uwx9d.jpg"
    />
</p>
</p>
<p align="center">
    <i>Figure 1: Common Use Case</i>
</p>
<p>
    &nbsp;&nbsp;&nbsp;&nbsp;As in figure 1, Internship Management System has three actors and one
    system. First of all, System Administrator which is actor adds company list
    before any student search or select the company, also System Administrator
    can remove companies in the list. After registration and login to Web
    application system, users can also fill the student information, search the
    company, select the company if there is a quota and an interview with
    selected companies. After student interviewed the company, Company
    Administrator checks the interview and send feedbacks to the user. At the
    end of the project, students will be able to perform internship in suitable
    company with desired department.
</p>
<p>
    <strong>2.2. </strong>
    <strong>Functional Requirements Specification</strong>
</p>
<p>
    <strong>&nbsp;&nbsp;2.2.1. </strong>
    <strong>&nbsp;&nbsp;User Use Case</strong>
</p>
<p>
    &nbsp;&nbsp;Use Case: Register to Web Application
</p>
<p>
    <strong>&nbsp;&nbsp;Diagram:</strong>
</p>
<p align="center">
    <strong>
        <img
            width="355"
            height="95"
            src="http://i68.tinypic.com/2ih2csp.jpg"
        />
    </strong>
</p>
<p align="center">
    <i>Figure 2: Register to Web Application</i>
</p>
<p>
    <strong>&nbsp;&nbsp;General Description</strong>
</p>
<p>
    <strong> </strong>
    &nbsp;&nbsp;The user indicates his/her personal information.
</p>
<p>
    <strong>&nbsp;&nbsp;Initial Step-By-Step Description</strong>
</p>
<p>
    &nbsp;&nbsp;1. The user indicates the personal information like as username, password,
    email address, first name, surname, city/town, country.
</p>
<p>
    &nbsp;&nbsp;2. The user clicks request new account button.
</p>
<p>
    &nbsp;&nbsp;3. The system sends an e-mail for validation to user.
</p>
<p>
    &nbsp;&nbsp;4. The user clicks validation link.
</p>
<p>
    &nbsp;&nbsp;5. The user accesses to web system.
</p>
<p>
    <strong>&nbsp;&nbsp;Exception Path</strong>
</p>
<p>
    &nbsp;&nbsp;1. The user indicates the information like as first name, surname, email,
    and password.
</p>
<p>
    &nbsp;&nbsp;2. The system detects invalid mail or used email.
</p>
<p>
    &nbsp;&nbsp;3. A notice message or error message display.
</p>
<p>
    &nbsp;&nbsp;Use Case: Login to Web Application
</p>
<p>
    <strong>&nbsp;&nbsp;Diagram:</strong>
</p>
<p align="center">
    <strong>
        <img
            width="355"
            height="95"
            src="http://i63.tinypic.com/skx955.jpg"
        />
    </strong>
</p>
<p align="center">
    <i>Figure 3:Login to Web Application</i>
</p>
<p>
    <strong>&nbsp;&nbsp;General Description</strong>
</p>
<p>
    <strong> </strong>
    &nbsp;&nbsp;The user types username and password to login the web application system.
</p>
<p>
    <strong>&nbsp;&nbsp;Initial Step-By-Step Description</strong>
</p>
<p>
    <strong> </strong>
    &nbsp;&nbsp;The user must register to login for web application system.
</p>
<p>
    &nbsp;&nbsp;1. The user types username and password.
</p>
<p>
    &nbsp;&nbsp;2. The user clicks the login button.
</p>
<p>
    &nbsp;&nbsp;3. The user login successfully accesses the web application system.
</p>
<p>
    <strong>&nbsp;&nbsp;Exception Path</strong>
</p>
<p>
    &nbsp;&nbsp;1. The user types wrong username or email.
</p>
<p>
    &nbsp;&nbsp;2. The system does not allow login to web application system.
</p>
<p>
    &nbsp;&nbsp;3. A notice message or error message display.
</p>
<p>
    &nbsp;&nbsp;Use Case: Fill the Information
</p>
<p>
    <strong>&nbsp;&nbsp;Diagram:</strong>
</p>
<p align="center">
    <strong>
        <img
            width="356"
            height="95"
            src="http://i65.tinypic.com/o06lhy.jpg"
        />
    </strong>
</p>
<p align="center">
    <i>Figure 4: Fill the Information</i><strong></strong>
</p>
<p>
    <strong>&nbsp;&nbsp;General Description</strong>
</p>
<p>
    <strong> </strong>
    &nbsp;&nbsp;The user fills the necessary student information like department and
    specialty area of computer engineering.
</p>
<p>
    <strong>&nbsp;&nbsp;Initial Step-By-Step Description</strong>
</p>
<p>
    <strong> </strong>
    &nbsp;&nbsp;The user must be logged in to web application system for reach this system.
</p>
<p>
    &nbsp;&nbsp;1. The user types necessary student information
</p>
<p>
    &nbsp;&nbsp;2. The user selects specialty area in the field of computer engineering.
</p>
<p>
    &nbsp;&nbsp;3. The user clicks the update button.
</p>
<p>
    &nbsp;&nbsp;4. System adds student information to database system.
</p>
<p>
    <strong>&nbsp;&nbsp;Exception Path</strong>
</p>
<p>
    &nbsp;&nbsp;1. The user enters profile page.<strong></strong>
</p>
<p>
    &nbsp;&nbsp;2. The user fills the student information.<strong></strong>
</p>
<p>
    &nbsp;&nbsp;3. The system asks to user for confirm.<strong></strong>
</p>
<p>
    &nbsp;&nbsp;4. The system cannot update information from database system.    <strong></strong>
</p>
<p>
    &nbsp;&nbsp;5. The system gets error message to connection from database system.    <strong></strong>
</p>
<p>
    &nbsp;&nbsp;Use Case: Select Company
</p>
<p>
    <strong>&nbsp;&nbsp;Diagram:</strong>
</p>
<p align="center">
    <strong>
        <img
            width="355"
            height="95"
            src="http://i63.tinypic.com/3518v80.jpg"
        />
    </strong>
</p>
<p align="center">
    <i>Figure 5: Select Company</i><strong></strong>
</p>
<p>
    <strong>&nbsp;&nbsp;General Description</strong>
</p>
<p>
    &nbsp;&nbsp;The user after selecting specialty area, browsing through categories,
    searching by keywords, exploring by field of study. etc. the list will come
    up with the appropriate companies and selects a company if the company has
    a quota.
</p>
<p>
    <strong>&nbsp;&nbsp;Initial Step-By-Step Description</strong>
</p>
<p>
    &nbsp;&nbsp;The user must be logged in to web application system for select the company
    in list.
</p>
<p>
    &nbsp;&nbsp;1. The user selects for the company he/she wants to do internship after
    company listed.
</p>
<p>
    &nbsp;&nbsp;2. The user will be able to choose according to his/her preference and
    quota.
</p>
<p>
    &nbsp;&nbsp;3. The user clicks the OK button.
</p>
<p>
    &nbsp;&nbsp;4. System sets an interview for the user.
</p>
<p>
    <strong>&nbsp;&nbsp;Exception Path</strong>
</p>
<p>
    &nbsp;&nbsp;1. The user selects a company from list.
</p>
<p>
    &nbsp;&nbsp;2. The user after selected a company, clicks OK button.
</p>
<p>
    &nbsp;&nbsp;3. System alerts the user that the quota is full.
</p>
<p>
    &nbsp;&nbsp;4. System alerts the user that not suitable company for specialty area.
</p>
<p>
    &nbsp;&nbsp;5. The system gets error message display.<strong></strong>
</p>
<p>
    &nbsp;&nbsp;Use Case: Search Company
</p>
<p>
    <strong>&nbsp;&nbsp;Diagram:</strong>
</p>
<p align="center">
    <strong>
        <img
            width="355"
            height="95"
            src="http://i66.tinypic.com/13ym5qq.jpg"
        />
    </strong>
</p>
<p align="center">
    <i>Figure 6: Search Company</i><strong></strong>
</p>
<p>
    <strong>&nbsp;&nbsp;General Description</strong>
</p>
<p>
    &nbsp;&nbsp;The user after selecting specialty area, searches the company he/she wants
    to do an internship.
</p>
<p>
    <strong>&nbsp;&nbsp;Initial Step-By-Step Description</strong>
</p>
<p>
    &nbsp;&nbsp;The user must be logged in to web application system for search the company
    in list.
</p>
<p>
    &nbsp;&nbsp;1. The user enters a list or name or ID on search bar.
</p>
<p>
    &nbsp;&nbsp;2. The user clicks search button or press Enter on keyboard.
</p>
<p>
    &nbsp;&nbsp;3. If there is or are a match or as with the user searched in, the
    result(s) display on list.
</p>
<p>
    <strong>&nbsp;&nbsp;Exception Path</strong>
</p>
<p>
    &nbsp;&nbsp;1. The user enters a list or name or ID on search bar.<strong></strong>
</p>
<p>
    &nbsp;&nbsp;2. The user clicks search button or press Enter on keyboard.    <strong></strong>
</p>
<p>
    &nbsp;&nbsp;3. If there is no match with the user search in, the system gets error
    message like “No result.” on display.<strong></strong>
</p>
<p>
    <strong></strong>
</p>
<p>
    <strong></strong>
</p>
<p>
    <strong></strong>
</p>
<p>
    <strong></strong>
</p>
<p>
    <strong> </strong>
</p>
<p>
    <strong></strong>
</p>
<p>
    <strong></strong>
</p>
<p>
    <strong></strong>
</p>
<p>
    <strong></strong>
</p>
<p>
    <strong> </strong>
</p>
<p>
    <strong></strong>
</p>

***

<p>
    &nbsp;&nbsp;Use Case: Interview
</p>
<p>
    <strong>&nbsp;&nbsp;Diagram:</strong>
</p>
<p align="center">
    <strong>
        <img
            width="355"
            height="95"
            src="http://i66.tinypic.com/24ez595.jpg"
        />
    </strong>
</p>
<p align="center">
    <i>Figure 7: Interview</i><strong></strong>
</p>
<p>
    <strong> </strong>
    <strong>&nbsp;&nbsp;General Description</strong>
</p>
<p>
    <strong> </strong>
    &nbsp;&nbsp;The user interviews like assignment/quiz, software coding, video conference
    interview, etc. with the selected company for an internship at online.
</p>
<p>
    <strong>&nbsp;&nbsp;Initial Step-By-Step Description</strong>
</p>
<p>
    <strong> </strong>
    &nbsp;&nbsp;The user must be logged in to web application system and interview with
    selected company.
</p>
<p>
    &nbsp;&nbsp;1. The user clicks interview form that are assignment, quiz and coding etc.
    from selected company.
</p>
<p>
    &nbsp;&nbsp;2. The user answers the question about specialty area.
</p>
<p>
    &nbsp;&nbsp;3. The user after answered the forms, clicks Submit button.
</p>
<p>
    &nbsp;&nbsp;4. System sends the form to Company Administrator.
</p>
<p>
    <strong>&nbsp;&nbsp;Exception Path</strong>
</p>
<p>
    &nbsp;&nbsp;1. The user clicks interview form from selected company.
</p>
<p>
    &nbsp;&nbsp;2. The system detects missing fields or choices.
</p>
<p>
    &nbsp;&nbsp;3. The system gets error message like “Fill the field.” or “This option
    cannot empty.” on display.
</p>
<p>
    <strong></strong>
</p>
<p>
    <strong></strong>
</p>
<p>
    <strong></strong>
</p>
<p>
    <strong></strong>
</p>
<p>
    <strong></strong>
</p>
<p>
    <strong></strong>
</p>
<p>
    <strong></strong>
</p>
<p>
    <strong></strong>
</p>
<p>
    <strong></strong>
</p>
<p>
    <strong></strong>
</p>

***

<p>
    <strong>&nbsp;&nbsp;2.2.2 </strong>
    <strong>System Admin Use Case</strong>
</p>
<p>
    &nbsp;&nbsp;Use Case: Add Company
</p>
<p>
    <strong>&nbsp;&nbsp;Diagram:</strong>
</p>
<p align="center">
    <img
        width="388"
        height="113"
        src="http://i64.tinypic.com/2lniomt.jpg"
    />
</p>
<p align="center">
    <i>Figure 8: Add Company</i>
</p>
<p>
    <strong>&nbsp;&nbsp;General Description</strong>
</p>
<p>
    &nbsp;&nbsp;The system admin adds the company from company list if the companies wills
    to register themselves and validates administrators.
</p>
<p>
    <strong>&nbsp;&nbsp;Initial Step-By-Step Description</strong>
</p>
<p>
    &nbsp;&nbsp;The system admin must be logged in administration system.
</p>
<p>
    &nbsp;&nbsp;1. The system admin views the company list.
</p>
<p>
    &nbsp;&nbsp;2. The system admin clicks Edit button.
</p>
<p>
    &nbsp;&nbsp;3. The system admin clicks Add button.
</p>
<p>
    &nbsp;&nbsp;4. The system admin types information about new company.
</p>
<p>
    &nbsp;&nbsp;5. The system admin clicks save button.
</p>
<p>
    &nbsp;&nbsp;6. The system adds company to list on database system.
</p>
<p>
    <strong>&nbsp;&nbsp;Exception Path</strong>
</p>
<p>
    &nbsp;&nbsp;1. The system admin views the company list.
</p>
<p>
    &nbsp;&nbsp;2. The system admin clicks Edit button.
</p>
<p>
    &nbsp;&nbsp;3. The system admin clicks Add button.
</p>
<p>
    &nbsp;&nbsp;4. The system admin types information about new company.
</p>
<p>
    &nbsp;&nbsp;5. The system admin clicks save button.
</p>
<p>
    &nbsp;&nbsp;6. The system detects the company already has been on list.
</p>
<p>
    &nbsp;&nbsp;7. The system gets error message
</p>
<p>
    &nbsp;&nbsp;Use Case: Remove Company
</p>
<p>
    <strong>&nbsp;&nbsp;Diagram:</strong>
</p>
<p align="center">
    <img
        width="388"
        height="113"
        src="http://i66.tinypic.com/2mxo6za.jpg"
    />
</p>
<p align="center">
    <i>Figure 9: Remove Company</i>
</p>
<p>
    <strong>&nbsp;&nbsp;General Description</strong>
</p>
<p>
    &nbsp;&nbsp;The system admin removes company from company list.<strong></strong>
</p>
<p>
    <strong>&nbsp;&nbsp;Initial Step-By-Step Description</strong>
</p>
<p>
    &nbsp;&nbsp;The system admin must be logged in administration system.
</p>
<p>
    &nbsp;&nbsp;1. The system admin views company list.
</p>
<p>
    &nbsp;&nbsp;2. The system admin clicks Edit button.
</p>
<p>
    &nbsp;&nbsp;3. The system admin clicks Remove button on a company in list.
</p>
<p>
    &nbsp;&nbsp;4. The system warns message for sure delete.
</p>
<p>
    &nbsp;&nbsp;5. The system admin clicks Confirm button.
</p>
<p>
    &nbsp;&nbsp;6. The system removes that company from list on database system.
</p>
<p>
    <strong>&nbsp;&nbsp;Exception Path</strong>
</p>
<p>
    &nbsp;&nbsp;1. The system admin views company list.
</p>
<p>
    &nbsp;&nbsp;2. The system admin clicks Edit button.
</p>
<p>
    &nbsp;&nbsp;3. The system admin clicks Remove button on a company in list.
</p>
<p>
    &nbsp;&nbsp;4. The system warns message for sure delete.
</p>
<p>
    &nbsp;&nbsp;5. The system gets error message to connection from database system.
</p>
<p>
    &nbsp;&nbsp;6. The system cannot delete the company from database system.
</p>
<p>
    <strong>&nbsp;&nbsp;2.2.3 Company Admin Use Case</strong>
</p>
<p>
    <strong> </strong>
    &nbsp;&nbsp;Use Case: Check Interview
</p>
<p>
    <strong>&nbsp;&nbsp;Diagram:</strong>
</p>
<p align="center">
    <strong>
        <img
            width="368"
            height="106"
            src="http://i64.tinypic.com/rwqa77.jpg"
        />
    </strong>
</p>
<p align="center">
    <i>Figure 10: Check Interview</i><strong></strong>
</p>
<p>
    <strong>&nbsp;&nbsp;General Description</strong>
</p>
<p>
    <strong> </strong>
    &nbsp;&nbsp;The company admin checks the student’s interview.
</p>
<p>
    <strong>&nbsp;&nbsp;Initial Step-By-Step Description</strong>
</p>
<p>
    &nbsp;&nbsp;1. The admin views interview form list.
</p>
<p>
    &nbsp;&nbsp;2. The admin checks one of student’s interview form.
</p>
<p>
    &nbsp;&nbsp;3. The admin evaluates the interview form.
</p>
<p>
    <strong>&nbsp;&nbsp;&nbsp;&nbsp;Exception Path</strong>
</p>
<p>
    &nbsp;&nbsp;1. The system cannot view the interview form list.
</p>
<p>
    &nbsp;&nbsp;2. The system gets error message to connection from database system.
</p>
<p>
    &nbsp;&nbsp;Use Case: Send Feedback
</p>
<p>
    <strong>&nbsp;&nbsp;Diagram:</strong>
</p>
<p align="center">
    <strong>
        <img
            width="362"
            height="105"
            src="http://i66.tinypic.com/2znvbte.jpg"
        />
    </strong>
</p>
<p align="center">
    <i>Figure 11: Send Feedback</i><strong></strong>
</p>
<p>
    <strong>&nbsp;&nbsp;General Description</strong>
</p>
<p>
    &nbsp;&nbsp;The system sends feedback to user when the student’s interview evaluate is
    done.
</p>
<p>
    <strong>&nbsp;&nbsp;Initial Step-By-Step Description</strong>
</p>
<p>
    &nbsp;&nbsp;1. The admin completes the interview evaluate.
</p>
<p>
    &nbsp;&nbsp;2. The admin sends feedback to user such as “Your interview result
    successful.”.
</p>
<p>
    <strong>&nbsp;&nbsp;Exception Path</strong>
</p>
<p>
    &nbsp;&nbsp;1. The admin completes the interview evaluate.
</p>
<p>
    &nbsp;&nbsp;2. The admin sends feedback to user such as “Sorry, your interview result
    failed.” if interview fail.
</p>
<p>
    <strong> &nbsp;&nbsp;2.3 User Characteristics</strong>
</p>
<ul type="disc">
    <li>
        &nbsp;&nbsp;The user must know the web application system.
    </li>
    <li>
        &nbsp;&nbsp;User as student must know how to add student information and selects a
        specialty area in the field of computer engineering.
    </li>
    <li>
        &nbsp;&nbsp;Company Administrator must be academic personnel.
    </li>
    <li>
        &nbsp;&nbsp;System administrator must be able to dominate all conditions about
        management system.
    </li>
</ul>
<p>
    <strong>&nbsp;&nbsp;2.4 Non-Functional Requirements</strong>
</p>
<p align="center">
<table border="1" cellspacing="0" cellpadding="0">
    <tbody>
        <tr>
            <td width="316" valign="top">
                <p>
                    <strong>Requirements Category</strong>
                </p>
            </td>
            <td width="317" valign="top">
                <p>
                    <strong>Description</strong>
                </p>
            </td>
        </tr>
        <tr>
            <td width="316" valign="top">
                <p>
                    <strong>Performance Requirement</strong>
                </p>
            </td>
            <td width="317" valign="top">
                <p>
                    - The login information shall be confirmed within a second.
                </p>
                <p>
                    - Inquiries return results within a second.
                </p>
                <p>
                    - The load time for user interface screens should not be
                    longer than three seconds.
                </p>
                <p>
                    - Matching algorithm may work offline that means it may
                    take runtime in the order of minutes.
                </p>
            </td>
        </tr>
        <tr>
            <td width="316" valign="top">
                <p>
                    <strong>Design Constraints</strong>
                </p>
            </td>
            <td width="317" valign="top">
                <p>
                    The Internship Management System shall be web application.
                </p>
            </td>
        </tr>
        <tr>
            <td width="316" valign="top">
                <p>
                    <strong>Standard Compliance</strong>
                </p>
            </td>
            <td width="317" valign="top">
                <p>
                    The system will have suitability in variable names. The
                    graphical user interface must gave suitable skin.
                </p>
            </td>
        </tr>
        <tr>
            <td width="316" valign="top">
                <p>
                    <strong>Reliability</strong>
                </p>
            </td>
            <td width="317" valign="top">
                <p>
                    Multiple applications, unintentional company and student’s
                    records cannot deleted if they are assigned.
                </p>
            </td>
        </tr>
        <tr>
            <td width="316" valign="top">
                <p>
                    <strong>Availability</strong>
                </p>
            </td>
            <td width="317" valign="top">
                <p>
                    The Internship Management System will online as a web
                    application [4].
                </p>
            </td>
        </tr>
        <tr>
            <td width="316" valign="top">
                <p>
                    <strong>Security</strong>
                </p>
            </td>
            <td width="317" valign="top">
                <p>
                    Data encryption, user and company based security levels,
                    such that no unauthorized user can access unprivileged
                    pages.
                </p>
            </td>
        </tr>
        <tr>
            <td width="316" valign="top">
                <p>
                    <strong>Maintainability</strong>
                </p>
            </td>
            <td width="317" valign="top">
                <p>
                    The system must be easy to maintain.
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
    <strong>&nbsp;&nbsp;2.5. Requirements Specification</strong>
</p>
<p>
    <strong>&nbsp;&nbsp;2.5.1. Functional Requirements</strong>
</p>
<p>
    <strong>&nbsp;&nbsp;&nbsp;&nbsp;2.5.1.1. User Use Case</strong>
</p>
<p>
    <strong>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;2.5.1.1.1. Register to Web Application</strong>
</p>
<p align="center">
<table border="0" cellspacing="0" cellpadding="0">
    <tbody>
        <tr>
            <td width="130" valign="top">
                <p>
                    <strong>Use case name</strong>
                </p>
            </td>
            <td width="527" valign="top">
                <p>
                    <strong>Register to web application</strong>
                </p>
            </td>
        </tr>
        <tr>
            <td width="130" valign="top">
                <p>
                    <strong>Xref</strong>
                </p>
            </td>
            <td width="527" valign="top">
                <p>
                    Section 2.1. Register to Web Application
                </p>
            </td>
        </tr>
        <tr>
            <td width="130" valign="top">
                <p>
                    <strong>Trigger</strong>
                </p>
            </td>
            <td width="527" valign="top">
                <p>
                    Click on “Register” button.
                </p>
            </td>
        </tr>
        <tr>
            <td width="130" valign="top">
                <p>
                    <strong>Pre-condition</strong>
                </p>
            </td>
            <td width="527" valign="top">
                <p>
                    Registered to the system.
                </p>
            </td>
        </tr>
        <tr>
            <td width="130" valign="top">
                <p>
                    <strong>Basic path</strong>
                </p>
            </td>
            <td width="527" valign="top">
                <p>
                    The guest types the information like name, surname, e-mail
                    etc. into textboxes.
                </p>
            </td>
        </tr>
        <tr>
            <td width="130" valign="top">
                <p>
                    <strong>Alternative path</strong>
                </p>
            </td>
            <td width="527" valign="top">
                <p>
                    None.
                </p>
            </td>
        </tr>
        <tr>
            <td width="130" valign="top">
                <p>
                    <strong>Post-condition</strong>
                </p>
            </td>
            <td width="527" valign="top">
                <p>
                    Valid e-mail and password.
                </p>
            </td>
        </tr>
        <tr>
            <td width="130" valign="top">
                <p>
                    <strong>Exception paths</strong>
                </p>
            </td>
            <td width="527" valign="top">
                <p>
                    Guest enters invalid or used email.
                </p>
            </td>
        </tr>
        <tr>
            <td width="130" valign="top">
                <p>
                    <strong>Other</strong>
                </p>
            </td>
            <td width="527" valign="top">
                <p>
                    None.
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
    <strong>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;2.5.1.1.2. Login to Web Application</strong>
</p>
<p align="center">
<table border="0" cellspacing="0" cellpadding="0">
    <tbody>
        <tr>
            <td width="130" valign="top">
                <p>
                    <strong>Use case name</strong>
                </p>
            </td>
            <td width="527" valign="top">
                <p>
                    <strong>Login to web application</strong>
                </p>
            </td>
        </tr>
        <tr>
            <td width="130" valign="top">
                <p>
                    <strong>Xref</strong>
                </p>
            </td>
            <td width="527" valign="top">
                <p>
                    Section 2.1. Login to Web Application
                </p>
            </td>
        </tr>
        <tr>
            <td width="130" valign="top">
                <p>
                    <strong>Trigger</strong>
                </p>
            </td>
            <td width="527" valign="top">
                <p>
                    Click on “Login” button.
                </p>
            </td>
        </tr>
        <tr>
            <td width="130" valign="top">
                <p>
                    <strong>Pre-condition</strong>
                </p>
            </td>
            <td width="527" valign="top">
                <p>
                    Registered to the system.
                </p>
            </td>
        </tr>
        <tr>
            <td width="130" valign="top">
                <p>
                    <strong>Basic path</strong>
                </p>
            </td>
            <td width="527" valign="top">
                <p>
                    Member enters e-mail and password.
                </p>
            </td>
        </tr>
        <tr>
            <td width="130" valign="top">
                <p>
                    <strong>Alternative path</strong>
                </p>
            </td>
            <td width="527" valign="top">
                <p>
                    None.
                </p>
            </td>
        </tr>
        <tr>
            <td width="130" valign="top">
                <p>
                    <strong>Post condition</strong>
                </p>
            </td>
            <td width="527" valign="top">
                <p>
                    Valid e-mail and password.
                </p>
            </td>
        </tr>
        <tr>
            <td width="130" valign="top">
                <p>
                    <strong>Exception paths</strong>
                </p>
            </td>
            <td width="527" valign="top">
                <p>
                    Member enters invalid or used mail or wrong password.
                </p>
            </td>
        </tr>
        <tr>
            <td width="130" valign="top">
                <p>
                    <strong>Other</strong>
                </p>
            </td>
            <td width="527" valign="top">
                <p>
                    None.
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
    <strong> </strong>
</p>
<p>
    <strong> </strong>
</p>
<p>
    <strong> </strong>
</p>
<p>
    <strong> </strong>
</p>
<p>
    <strong> </strong>
</p>
<p>
    <strong> </strong>
</p>
<p>
    <strong> </strong>
</p>
<p>
    <strong> </strong>
</p>

***

<p>
    <strong>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;2.5.1.1.3. Fill the Information</strong>
</p>
<p align="center">
<table border="0" cellspacing="0" cellpadding="0">
    <tbody>
        <tr>
            <td width="130" valign="top">
                <p>
                    <strong>Use case name</strong>
                </p>
            </td>
            <td width="527" valign="top">
                <p>
                    <strong>F</strong>
                    <strong>ill the information</strong>
                </p>
            </td>
        </tr>
        <tr>
            <td width="130" valign="top">
                <p>
                    <strong>Xref</strong>
                </p>
            </td>
            <td width="527" valign="top">
                <p>
                    Section 2.1. Fill the information
                </p>
            </td>
        </tr>
        <tr>
            <td width="130" valign="top">
                <p>
                    <strong>Trigger</strong>
                </p>
            </td>
            <td width="527" valign="top">
                <p>
                    Click on “Update” button.
                </p>
            </td>
        </tr>
        <tr>
            <td width="130" valign="top">
                <p>
                    <strong>Pre-condition</strong>
                </p>
            </td>
            <td width="527" valign="top">
                <p>
                    Logged into the portal.
                </p>
            </td>
        </tr>
        <tr>
            <td width="130" valign="top">
                <p>
                    <strong>Basic path</strong>
                </p>
            </td>
            <td width="527" valign="top">
                <p>
                    1. User select the profile
                </p>
                <p>
                    2. Fills the personal information like as name, surname and
                    specialty area.
                </p>
                <p>
                    3. Click “Update” button.
                </p>
            </td>
        </tr>
        <tr>
            <td width="130" valign="top">
                <p>
                    <strong>Alternative path</strong>
                </p>
            </td>
            <td width="527" valign="top">
                <p>
                    None.
                </p>
            </td>
        </tr>
        <tr>
            <td width="130" valign="top">
                <p>
                    <strong>Post-condition</strong>
                </p>
            </td>
            <td width="527" valign="top">
                <p>
                    None.
                </p>
            </td>
        </tr>
        <tr>
            <td width="130" valign="top">
                <p>
                    <strong>Exception paths</strong>
                </p>
            </td>
            <td width="527" valign="top">
                <p>
                    User may try adding with missing field.
                </p>
            </td>
        </tr>
        <tr>
            <td width="130" valign="top">
                <p>
                    <strong>Other</strong>
                </p>
            </td>
            <td width="527" valign="top">
                <p>
                    None.
                </p>
            </td>
        </tr>
    </tbody>
</table>
</p>
<p>
    <strong>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;2.5.1.1.4. Search Company</strong>
</p>
<p align="center">
<table border="0" cellspacing="0" cellpadding="0">
    <tbody>
        <tr>
            <td width="130" valign="top">
                <p>
                    <strong>Use case name</strong>
                </p>
            </td>
            <td width="527" valign="top">
                <p>
                    <strong>Search company</strong>
                </p>
            </td>
        </tr>
        <tr>
            <td width="130" valign="top">
                <p>
                    <strong>Xref</strong>
                </p>
            </td>
            <td width="527" valign="top">
                <p>
                    Section 2.1. Search Company
                </p>
            </td>
        </tr>
        <tr>
            <td width="130" valign="top">
                <p>
                    <strong>Trigger</strong>
                </p>
            </td>
            <td width="527" valign="top">
                <p>
                    Enter keyword or select the criteria area.
                </p>
            </td>
        </tr>
        <tr>
            <td width="130" valign="top">
                <p>
                    <strong>Pre-condition</strong>
                </p>
            </td>
            <td width="527" valign="top">
                <p>
                    None.
                </p>
            </td>
        </tr>
        <tr>
            <td width="130" valign="top">
                <p>
                    <strong>Basic path</strong>
                </p>
            </td>
            <td width="527" valign="top">
                <p>
                    1. User select the criteria area or types keyword/s for
                    search.
                </p>
                <p>
                    2. User click search button or enters “Enter” key.
                </p>
            </td>
        </tr>
        <tr>
            <td width="130" valign="top">
                <p>
                    <strong>Alternative path</strong>
                </p>
            </td>
            <td width="527" valign="top">
                <p>
                    None.
                </p>
            </td>
        </tr>
        <tr>
            <td width="130" valign="top">
                <p>
                    <strong>Post-condition</strong>
                </p>
            </td>
            <td width="527" valign="top">
                <p>
                    None.
                </p>
            </td>
        </tr>
        <tr>
            <td width="130" valign="top">
                <p>
                    <strong>Exception paths</strong>
                </p>
            </td>
            <td width="527" valign="top">
                <p>
                    There could not match for search.
                </p>
            </td>
        </tr>
        <tr>
            <td width="130" valign="top">
                <p>
                    <strong>Other</strong>
                </p>
            </td>
            <td width="527" valign="top">
                <p>
                    None.
                </p>
            </td>
        </tr>
    </tbody>
</table>
</p>
<p>
    <strong>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;2.5.1.1.5. Select Company</strong>
</p>
<p align="center">
<table border="0" cellspacing="0" cellpadding="0">
    <tbody>
        <tr>
            <td width="130" valign="top">
                <p>
                    <strong>Use case name</strong>
                </p>
            </td>
            <td width="527" valign="top">
                <p>
                    <strong>Select company</strong>
                </p>
            </td>
        </tr>
        <tr>
            <td width="130" valign="top">
                <p>
                    <strong>Xref</strong>
                </p>
            </td>
            <td width="527" valign="top">
                <p>
                    Section 2.1. Select Company
                </p>
            </td>
        </tr>
        <tr>
            <td width="130" valign="top">
                <p>
                    <strong>Trigger</strong>
                </p>
            </td>
            <td width="527" valign="top">
                <p>
                    Select a company from list.
                </p>
            </td>
        </tr>
        <tr>
            <td width="130" valign="top">
                <p>
                    <strong>Pre-condition</strong>
                </p>
            </td>
            <td width="527" valign="top">
                <p>
                    None.
                </p>
            </td>
        </tr>
        <tr>
            <td width="130" valign="top">
                <p>
                    <strong>Basic path</strong>
                </p>
            </td>
            <td width="527" valign="top">
                <p>
                    1. The user select the company after listed.
                </p>
                <p>
                    2. The user able to choose Apply button for interview.
                </p>
            </td>
        </tr>
        <tr>
            <td width="130" valign="top">
                <p>
                    <strong>Alternative path</strong>
                </p>
            </td>
            <td width="527" valign="top">
                <p>
                    None.
                </p>
            </td>
        </tr>
        <tr>
            <td width="130" valign="top">
                <p>
                    <strong>Post-condition</strong>
                </p>
            </td>
            <td width="527" valign="top">
                <p>
                    None.
                </p>
            </td>
        </tr>
        <tr>
            <td width="130" valign="top">
                <p>
                    <strong>Exception paths</strong>
                </p>
            </td>
            <td width="527" valign="top">
                <p>
                    There could no quota from company.
                </p>
            </td>
        </tr>
        <tr>
            <td width="130" valign="top">
                <p>
                    <strong>Other</strong>
                </p>
            </td>
            <td width="527" valign="top">
                <p>
                    None.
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
    <strong>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;2.5.1.1.6. Interview</strong>
</p>
<p align="center">
<table border="0" cellspacing="0" cellpadding="0">
    <tbody>
        <tr>
            <td width="130" valign="top">
                <p>
                    <strong>Use case name</strong>
                </p>
            </td>
            <td width="527" valign="top">
                <p>
                    <strong>Interview</strong>
                </p>
            </td>
        </tr>
        <tr>
            <td width="130" valign="top">
                <p>
                    <strong>Xref</strong>
                </p>
            </td>
            <td width="527" valign="top">
                <p>
                    Section 2.1. Interview
                </p>
            </td>
        </tr>
        <tr>
            <td width="130" valign="top">
                <p>
                    <strong>Trigger</strong>
                </p>
            </td>
            <td width="527" valign="top">
                <p>
                    Apply interview from company.
                </p>
            </td>
        </tr>
        <tr>
            <td width="130" valign="top">
                <p>
                    <strong>Pre-condition</strong>
                </p>
            </td>
            <td width="527" valign="top">
                <p>
                    Logged into portal.
                </p>
            </td>
        </tr>
        <tr>
            <td width="130" valign="top">
                <p>
                    <strong>Basic path</strong>
                </p>
            </td>
            <td width="527" valign="top">
                <p>
                    1. The user fills the form that quiz, assignment, software
                    coding etc.
                </p>
                <p>
                    2. The user click “Submit” button.
                </p>
            </td>
        </tr>
        <tr>
            <td width="130" valign="top">
                <p>
                    <strong>Alternative path</strong>
                </p>
            </td>
            <td width="527" valign="top">
                <p>
                    None.
                </p>
            </td>
        </tr>
        <tr>
            <td width="130" valign="top">
                <p>
                    <strong>Post-condition</strong>
                </p>
            </td>
            <td width="527" valign="top">
                <p>
                    None.
                </p>
            </td>
        </tr>
        <tr>
            <td width="130" valign="top">
                <p>
                    <strong>Exception paths</strong>
                </p>
            </td>
            <td width="527" valign="top">
                <p>
                    User may try adding with missing field.
                </p>
            </td>
        </tr>
        <tr>
            <td width="130" valign="top">
                <p>
                    <strong>Other</strong>
                </p>
            </td>
            <td width="527" valign="top">
                <p>
                    None.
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
    <strong>&nbsp;&nbsp;&nbsp;&nbsp;2.5.1.2. System Admin Use Case</strong>
</p>
<p>
    <strong>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;2.5.1.2.1. Add Company</strong>
</p>
<p align="center">
<table border="0" cellspacing="0" cellpadding="0">
    <tbody>
        <tr>
            <td width="130" valign="top">
                <p>
                    <strong>Use case name</strong>
                </p>
            </td>
            <td width="527" valign="top">
                <p>
                    <strong>A</strong>
                    <strong>dd company</strong>
                </p>
            </td>
        </tr>
        <tr>
            <td width="130" valign="top">
                <p>
                    <strong>Xref</strong>
                </p>
            </td>
            <td width="527" valign="top">
                <p>
                    Section 2.2. Add Company
                </p>
            </td>
        </tr>
        <tr>
            <td width="130" valign="top">
                <p>
                    <strong>Trigger</strong>
                </p>
            </td>
            <td width="527" valign="top">
                <p>
                    Click “Add” button
                </p>
            </td>
        </tr>
        <tr>
            <td width="130" valign="top">
                <p>
                    <strong>Pre-condition</strong>
                </p>
            </td>
            <td width="527" valign="top">
                <p>
                    Logged into dashboard as Admin.
                </p>
            </td>
        </tr>
        <tr>
            <td width="130" valign="top">
                <p>
                    <strong>Basic path</strong>
                </p>
            </td>
            <td width="527" valign="top">
                <p>
                    1. System admin click “Add” button.
                </p>
                <p>
                    2. System admin enter company name and description.
                </p>
                <p>
                    3. System admin click “Save” button.
                </p>
            </td>
        </tr>
        <tr>
            <td width="130" valign="top">
                <p>
                    <strong>Alternative path</strong>
                </p>
            </td>
            <td width="527" valign="top">
                <p>
                    None.
                </p>
            </td>
        </tr>
        <tr>
            <td width="130" valign="top">
                <p>
                    <strong>Post-condition</strong>
                </p>
            </td>
            <td width="527" valign="top">
                <p>
                    None.
                </p>
            </td>
        </tr>
        <tr>
            <td width="130" valign="top">
                <p>
                    <strong>Exception paths</strong>
                </p>
            </td>
            <td width="527" valign="top">
                <p>
                    Admin may try adding with missing field
                </p>
            </td>
        </tr>
        <tr>
            <td width="130" valign="top">
                <p>
                    <strong>Other</strong>
                </p>
            </td>
            <td width="527" valign="top">
                <p>
                    None.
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
    <strong> </strong>
</p>
<p>
    <strong> </strong>
</p>
<p>
    <strong> </strong>
</p>
<p>
    <strong> </strong>
</p>
<p>
    <strong> </strong>
</p>
<p>
    <strong> </strong>
</p>
<p>
    <strong> </strong>
</p>
<p>
    <strong> </strong>
</p>

***

<p>
    <strong>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;2.5.1.2.1. Remove Company</strong>
</p>
<p align="center">
<table border="0" cellspacing="0" cellpadding="0">
    <tbody>
        <tr>
            <td width="130" valign="top">
                <p>
                    <strong>Use case name</strong>
                </p>
            </td>
            <td width="527" valign="top">
                <p>
                    <strong>Remove company</strong>
                </p>
            </td>
        </tr>
        <tr>
            <td width="130" valign="top">
                <p>
                    <strong>Xref</strong>
                </p>
            </td>
            <td width="527" valign="top">
                <p>
                    Section 2.2. Remove Company
                </p>
            </td>
        </tr>
        <tr>
            <td width="130" valign="top">
                <p>
                    <strong>Trigger</strong>
                </p>
            </td>
            <td width="527" valign="top">
                <p>
                    Click “Delete” button.
                </p>
            </td>
        </tr>
        <tr>
            <td width="130" valign="top">
                <p>
                    <strong>Pre-condition</strong>
                </p>
            </td>
            <td width="527" valign="top">
                <p>
                    Logged into dashboard as Admin.
                </p>
            </td>
        </tr>
        <tr>
            <td width="130" valign="top">
                <p>
                    <strong>Basic path</strong>
                </p>
            </td>
            <td width="527" valign="top">
                <p>
                    1. System admin click “Edit” button.
                </p>
                <p>
                    2. System admin click “Remove” button.
                </p>
                <p>
                    3. System admin confirm for remove action.
                </p>
            </td>
        </tr>
        <tr>
            <td width="130" valign="top">
                <p>
                    <strong>Alternative path</strong>
                </p>
            </td>
            <td width="527" valign="top">
                <p>
                    None.
                </p>
            </td>
        </tr>
        <tr>
            <td width="130" valign="top">
                <p>
                    <strong>Post-condition</strong>
                </p>
            </td>
            <td width="527" valign="top">
                <p>
                    None.
                </p>
            </td>
        </tr>
        <tr>
            <td width="130" valign="top">
                <p>
                    <strong>Exception paths</strong>
                </p>
            </td>
            <td width="527" valign="top">
                <p>
                    There could not connect to database system.
                </p>
            </td>
        </tr>
        <tr>
            <td width="130" valign="top">
                <p>
                    <strong>Other</strong>
                </p>
            </td>
            <td width="527" valign="top">
                <p>
                    None.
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
    <strong>&nbsp;&nbsp;&nbsp;&nbsp;2.5.1.3. Company Admin Use Case</strong>
</p>
<p>
    <strong>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;2.5.1.3.1. Check Interview</strong>
</p>
<p align="center">
<table border="0" cellspacing="0" cellpadding="0">
    <tbody>
        <tr>
            <td width="130" valign="top">
                <p>
                    <strong>Use case name</strong>
                </p>
            </td>
            <td width="527" valign="top">
                <p>
                    <strong>Check interview</strong>
                </p>
            </td>
        </tr>
        <tr>
            <td width="130" valign="top">
                <p>
                    <strong>Xref</strong>
                </p>
            </td>
            <td width="527" valign="top">
                <p>
                    Section 2.3. Check Interview
                </p>
            </td>
        </tr>
        <tr>
            <td width="130" valign="top">
                <p>
                    <strong>Trigger</strong>
                </p>
            </td>
            <td width="527" valign="top">
                <p>
                    ***
                </p>
            </td>
        </tr>
        <tr>
            <td width="130" valign="top">
                <p>
                    <strong>Pre-condition</strong>
                </p>
            </td>
            <td width="527" valign="top">
                <p>
                    There must be interview report form in report list.
                </p>
            </td>
        </tr>
        <tr>
            <td width="130" valign="top">
                <p>
                    <strong>Basic path</strong>
                </p>
            </td>
            <td width="527" valign="top">
                <p>
                    1. The company admin view interview report from list.
                </p>
                <p>
                    2. The company admin check interview report.
                </p>
                <p>
                    3. The company admin review and evaluate the interview
                    report.
                </p>
            </td>
        </tr>
        <tr>
            <td width="130" valign="top">
                <p>
                    <strong>Alternative path</strong>
                </p>
            </td>
            <td width="527" valign="top">
                <p>
                    None.
                </p>
            </td>
        </tr>
        <tr>
            <td width="130" valign="top">
                <p>
                    <strong>Post-condition</strong>
                </p>
            </td>
            <td width="527" valign="top">
                <p>
                    None.
                </p>
            </td>
        </tr>
        <tr>
            <td width="130" valign="top">
                <p>
                    <strong>Exception paths</strong>
                </p>
            </td>
            <td width="527" valign="top">
                <p>
                    There could not download report from database system.
                </p>
            </td>
        </tr>
        <tr>
            <td width="130" valign="top">
                <p>
                    <strong>Other</strong>
                </p>
            </td>
            <td width="527" valign="top">
                <p>
                    None.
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
    <strong> </strong>
</p>
<p>
    <strong> </strong>
</p>
<p>
    <strong> </strong>
</p>
<p>
    <strong> </strong>
</p>
<p>
    <strong> </strong>
</p>
<p>
    <strong> </strong>
</p>

***

<p>
    <strong>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;2.5.1.3.2. Send Feedback</strong>
</p>
<p align="center">
<table border="0" cellspacing="0" cellpadding="0">
    <tbody>
        <tr>
            <td width="130" valign="top">
                <p>
                    <strong>Use case name</strong>
                </p>
            </td>
            <td width="527" valign="top">
                <p>
                    <strong>Send feedback</strong>
                </p>
            </td>
        </tr>
        <tr>
            <td width="130" valign="top">
                <p>
                    <strong>Xref</strong>
                </p>
            </td>
            <td width="527" valign="top">
                <p>
                    Section 2.3. Send Feedback
                </p>
            </td>
        </tr>
        <tr>
            <td width="130" valign="top">
                <p>
                    <strong>Trigger</strong>
                </p>
            </td>
            <td width="527" valign="top">
                <p>
                    Click “Approval” button.
                </p>
            </td>
        </tr>
        <tr>
            <td width="130" valign="top">
                <p>
                    <strong>Pre-condition</strong>
                </p>
            </td>
            <td width="527" valign="top">
                <p>
                    There must be interview report form from user.
                </p>
            </td>
        </tr>
        <tr>
            <td width="130" valign="top">
                <p>
                    <strong>Basic path</strong>
                </p>
            </td>
            <td width="527" valign="top">
                <p>
                    1. The company admin types feedback message.
                </p>
                <p>
                    2. The company admin click “Approval” button.
                </p>
                <p>
                    3. The company admin send feedback to user.
                </p>
            </td>
        </tr>
        <tr>
            <td width="130" valign="top">
                <p>
                    <strong>Alternative path</strong>
                </p>
            </td>
            <td width="527" valign="top">
                <p>
                    None.
                </p>
            </td>
        </tr>
        <tr>
            <td width="130" valign="top">
                <p>
                    <strong>Post-condition</strong>
                </p>
            </td>
            <td width="527" valign="top">
                <p>
                    None.
                </p>
            </td>
        </tr>
        <tr>
            <td width="130" valign="top">
                <p>
                    <strong>Exception paths</strong>
                </p>
            </td>
            <td width="527" valign="top">
                <p>
                    There could not connect to database system.
                </p>
            </td>
        </tr>
        <tr>
            <td width="130" valign="top">
                <p>
                    <strong>Other</strong>
                </p>
            </td>
            <td width="527" valign="top">
                <p>
                    None.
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
    <strong>&nbsp;&nbsp;&nbsp;&nbsp;2.5.2. Logical Database Requirements</strong>
</p>
<p>
    <strong>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;2.5.2.1. Admin Database Entity</strong>
</p>
<p align="center">
<table border="1" cellspacing="0" cellpadding="0">
    <tbody>
        <tr>
            <td width="187" valign="top">
                <p align="center">
                    <strong>Data Item</strong>
                </p>
            </td>
            <td width="113" valign="top">
                <p align="center">
                    <strong>Type</strong>
                </p>
            </td>
            <td width="352" valign="top">
                <p align="center">
                    <strong>Description</strong>
                </p>
            </td>
        </tr>
        <tr>
            <td width="187" valign="top">
                <p>
                    Admin e-mail
                </p>
            </td>
            <td width="113" valign="top">
                <p>
                    text
                </p>
            </td>
            <td width="352" valign="top">
                <p>
                    System Admin’s email.
                </p>
            </td>
        </tr>
        <tr>
            <td width="187" valign="top">
                <p>
                    Password
                </p>
            </td>
            <td width="113" valign="top">
                <p>
                    integer
                </p>
            </td>
            <td width="352" valign="top">
                <p>
                    System Admin’s password for login to dashboard.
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
    <strong>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;2.5.2.2. User Database Entity</strong>
</p>
<p align="center">
<table border="1" cellspacing="0" cellpadding="0">
    <tbody>
        <tr>
            <td width="187" valign="top">
                <p align="center">
                    <strong>Data Item</strong>
                </p>
            </td>
            <td width="113" valign="top">
                <p align="center">
                    <strong>Type</strong>
                </p>
            </td>
            <td width="352" valign="top">
                <p align="center">
                    <strong>Description</strong>
                </p>
            </td>
        </tr>
        <tr>
            <td width="187" valign="top">
                <p>
                    <strong>User ID</strong>
                </p>
            </td>
            <td width="113" valign="top">
                <p>
                    integer
                </p>
            </td>
            <td width="352" valign="top">
                <p>
                    User’s ID number.
                </p>
            </td>
        </tr>
        <tr>
            <td width="187" valign="top">
                <p>
                    <strong>Name</strong>
                </p>
            </td>
            <td width="113" valign="top">
                <p>
                    text
                </p>
            </td>
            <td width="352" valign="top">
                <p>
                    User’s name.
                </p>
            </td>
        </tr>
        <tr>
            <td width="187" valign="top">
                <p>
                    <strong>Surname</strong>
                </p>
            </td>
            <td width="113" valign="top">
                <p>
                    text
                </p>
            </td>
            <td width="352" valign="top">
                <p>
                    User’s surname.
                </p>
            </td>
        </tr>
        <tr>
            <td width="187" valign="top">
                <p>
                    <strong>Email</strong>
                </p>
            </td>
            <td width="113" valign="top">
                <p>
                    text
                </p>
            </td>
            <td width="352" valign="top">
                <p>
                    User’s email.
                </p>
            </td>
        </tr>
        <tr>
            <td width="187" valign="top">
                <p>
                    <strong>Password</strong>
                </p>
            </td>
            <td width="113" valign="top">
                <p>
                    text
                </p>
            </td>
            <td width="352" valign="top">
                <p>
                    User’s password.
                </p>
            </td>
        </tr>
        <tr>
            <td width="187" valign="top">
                <p>
                    <strong>Location</strong>
                </p>
            </td>
            <td width="113" valign="top">
                <p>
                    text
                </p>
            </td>
            <td width="352" valign="top">
                <p>
                    User’s location.
                </p>
            </td>
        </tr>
        <tr>
            <td width="187" valign="top">
                <p>
                    <strong>Phone number</strong>
                </p>
            </td>
            <td width="113" valign="top">
                <p>
                    text
                </p>
            </td>
            <td width="352" valign="top">
                <p>
                    User’s phone number.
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
    <strong> </strong>
</p>
<p>
    <strong> </strong>
</p>
<p>
    <strong> </strong>
</p>

***

<p>
    <strong>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;2.5.2.3. Company Database Entity</strong>
</p>
<p align="center">
<table border="1" cellspacing="0" cellpadding="0">
    <tbody>
        <tr>
            <td width="187" valign="top">
                <p align="center">
                    <strong>Data Item</strong>
                </p>
            </td>
            <td width="113" valign="top">
                <p align="center">
                    <strong>Type</strong>
                </p>
            </td>
            <td width="352" valign="top">
                <p align="center">
                    <strong>Description</strong>
                </p>
            </td>
        </tr>
        <tr>
            <td width="187" valign="top">
                <p>
                    <strong>Company ID</strong>
                </p>
            </td>
            <td width="113" valign="top">
                <p>
                    integer
                </p>
            </td>
            <td width="352" valign="top">
                <p>
                    Company’s ID number.
                </p>
            </td>
        </tr>
        <tr>
            <td width="187" valign="top">
                <p>
                    <strong>Company name</strong>
                </p>
            </td>
            <td width="113" valign="top">
                <p>
                    text
                </p>
            </td>
            <td width="352" valign="top">
                <p>
                    Company’s name.
                </p>
            </td>
        </tr>
        <tr>
            <td width="187" valign="top">
                <p>
                    <strong>Description</strong>
                </p>
            </td>
            <td width="113" valign="top">
                <p>
                    text
                </p>
            </td>
            <td width="352" valign="top">
                <p>
                    Company’s description.
                </p>
            </td>
        </tr>
        <tr>
            <td width="187" valign="top">
                <p>
                    <strong>Logo</strong>
                </p>
            </td>
            <td width="113" valign="top">
                <p>
                    file
                </p>
            </td>
            <td width="352" valign="top">
                <p>
                    Company’s logo.
                </p>
            </td>
        </tr>
        <tr>
            <td width="187" valign="top">
                <p>
                    <strong>Location</strong>
                </p>
            </td>
            <td width="113" valign="top">
                <p>
                    text
                </p>
            </td>
            <td width="352" valign="top">
                <p>
                    Company’s location.
                </p>
            </td>
        </tr>
        <tr>
            <td width="187" valign="top">
                <p>
                    <strong>Category ID</strong>
                </p>
            </td>
            <td width="113" valign="top">
                <p>
                    integer
                </p>
            </td>
            <td width="352" valign="top">
                <p>
                    Company’s specialty area.
                </p>
            </td>
        </tr>
        <tr>
            <td width="187" valign="top">
                <p>
                    <strong>Phone number</strong>
                </p>
            </td>
            <td width="113" valign="top">
                <p>
                    text
                </p>
            </td>
            <td width="352" valign="top">
                <p>
                    Company’s phone number.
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
    <strong>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;2.5.2.4. Company Admin Database Entity</strong>
</p>
<p align="center">
<table border="1" cellspacing="0" cellpadding="0">
    <tbody>
        <tr>
            <td width="187" valign="top">
                <p align="center">
                    <strong>Data Item</strong>
                </p>
            </td>
            <td width="113" valign="top">
                <p align="center">
                    <strong>Type</strong>
                </p>
            </td>
            <td width="352" valign="top">
                <p align="center">
                    <strong>Description</strong>
                </p>
            </td>
        </tr>
        <tr>
            <td width="187" valign="top">
                <p>
                    <strong>Company Admin email</strong>
                </p>
            </td>
            <td width="113" valign="top">
                <p>
                    text
                </p>
            </td>
            <td width="352" valign="top">
                <p>
                    Company’s ID number.
                </p>
            </td>
        </tr>
        <tr>
            <td width="187" valign="top">
                <p>
                    <strong>Password</strong>
                </p>
            </td>
            <td width="113" valign="top">
                <p>
                    text
                </p>
            </td>
            <td width="352" valign="top">
                <p>
                    Company Admin’s password for login to dashboard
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
    <strong>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;2.5.2.5. Category Database Entity</strong>
</p>
<p align="center">
<table border="1" cellspacing="0" cellpadding="0">
    <tbody>
        <tr>
            <td width="187" valign="top">
                <p align="center">
                    <strong>Data Item</strong>
                </p>
            </td>
            <td width="113" valign="top">
                <p align="center">
                    <strong>Type</strong>
                </p>
            </td>
            <td width="352" valign="top">
                <p align="center">
                    <strong>Description</strong>
                </p>
            </td>
        </tr>
        <tr>
            <td width="187" valign="top">
                <p>
                    <strong>Category ID</strong>
                </p>
            </td>
            <td width="113" valign="top">
                <p>
                    integer
                </p>
            </td>
            <td width="352" valign="top">
                <p>
                    Category’s ID number.
                </p>
            </td>
        </tr>
        <tr>
            <td width="187" valign="top">
                <p>
                    <strong>Name</strong>
                </p>
            </td>
            <td width="113" valign="top">
                <p>
                    text
                </p>
            </td>
            <td width="352" valign="top">
                <p>
                    Specialty area name.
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
    <strong> </strong>
</p>
<p>
    <strong> </strong>
</p>
<p>
    <strong> </strong>
</p>
<p>
    <strong> </strong>
</p>
<p>
    <strong> </strong>
</p>
<p>
    <strong> </strong>
</p>
<p>
    <strong> </strong>
</p>
<p>
    <strong> </strong>
</p>
<p>
    <strong> </strong>
</p>
<p>
    <strong> </strong>
</p>
<p>
    <strong> </strong>
</p>
<p>
    <strong> </strong>
</p>

***

<p>
    <strong>&nbsp;&nbsp;3. References</strong>
</p>
<p>
[1] Silberschatz, A., Korth, H. F., &amp; Sudarshan, S. (2011).    <em>Database system concepts</em>. New York: McGraw-Hill.
</p>
<p>
    [2]. Fairclot, J. (2017). Penetration Tester’s Open Soruce Toolkit (Fourth
    Edition). <em>Chapter 5 - Web applications and services. </em>pp. 179-214.
</p>
<p>
    [3]. Sturm, R., Pollard, C., Craig, J. (2017). Application Performence
Management (APM) in the Digital Enterprise.    <em> Chapter 7 – Managing Web-Based Applications. </em>pp. 83-93.
</p>
<p>
    [4]. Salmons, J. (2012). <em>Cases in online interview research</em>.
    Thousand Oaks, CA: SAGE.
</p>
