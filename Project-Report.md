<br><p align="center"><img src="http://i63.tinypic.com/123ry2b.jpg" border="0" alt="Çankaya University Logo" width="150" weight="150"></a></p>
<p align="center"> 
<b>ÇANKAYA UNIVERSITY<br>
FACULTY OF ENGINEERING<br>
COMPUTER ENGINEERING DEPARTMENT<br>
<br>Project Report<br>
v.1.3
<br><br>
CENG407<br>
</b>
<br>
Innovative System Design and Development II<br>
<br>
<b>Internship Management System</b><br><br>
P210623
<br><br>
<i>Akın Taşkın<br><i>201111047</i><br><br>
Advisor:<i>Assoc. Prof. Reza ZARE HASSANPOUR</i>
</p><br><br<br>

***

<p>
    <strong>Table of Content</strong>
</p>

<p>
    <strong>
        List of
        Figures.......................................................................................................................................
        4
    </strong>
</p>
<p>
    <strong>
        Abstract.................................................................................................................................................
        5
    </strong>
</p>
<p>
    <strong>
        1.
        Introduction......................................................................................................................................
        6
    </strong>
</p>
<p>
    1.1. Problem
    Statement.......................................................................................................................
    6
</p>
<p>
    1.2. Solution
    Statement.......................................................................................................................
    6
</p>
<p>
    <strong>
        2. Literature
        Review.............................................................................................................................
        7
    </strong>
</p>
<p>
    2.1. Assignment
    Problem....................................................................................................................
    7
</p>
<p>
    2.2. Moodle base Learning Management
    System...............................................................................
    7
</p>
<p>
    2.3. Maximal Matching
    Problem........................................................................................................
    7
</p>
<p>
    2.4. Stable Marriage
    Problem.............................................................................................................
    8
</p>
<p>
    <strong>
        3.
        Solution..............................................................................................................................................
        9
    </strong>
</p>
<p>
    3.1. Conceptive
    Solution.....................................................................................................................
    9
</p>
<p>
    3.2. Platforms to be
    Used...................................................................................................................
    10
</p>
<p>
    <strong>
        4. Software Requirements
        Specification............................................................................................
        11
    </strong>
</p>
<p>
    4.1.
    Introduction................................................................................................................................
    11
</p>
<p>
    4.1.1.
    Purpose................................................................................................................................
    11
</p>
<p>
    4.1.2. Scope of
    Project...................................................................................................................11
</p>
<p>
    4.1.3.
    Definitions............................................................................................................................12
</p>
<p>
    4.1.4. Overview of
    Document........................................................................................................12
</p>
<p>
    4.2. Overall
    Description.....................................................................................................................13
</p>
<p>
    4.2.1. Product
    Perspective..............................................................................................................13
</p>
<p>
    4.2.2. Functional Requirements
    Specification...............................................................................14
</p>
<p>
    4.2.3 User
    Characteristics..............................................................................................................24
</p>
<p>
    4.2.4 Non-Functional
    Requirements..............................................................................................24
</p>
<p>
    4.2.5 Requirements
    Specification..................................................................................................25
</p>
<p>
    <strong>
        5. Software Design
        Description..........................................................................................................31
    </strong>
</p>
<p>
    5.1.
    Introduction................................................................................................................................31
</p>
<p>
    5.1.1.
    Purpose................................................................................................................................31
</p>
<p>
    5.1.2. Scope of
    Project...................................................................................................................31
</p>
<p>
    5.1.3.
    Definitions...........................................................................................................................31
</p>
<p>
    5.1.4. Overview of
    Document.......................................................................................................32
</p>
<p>
    5.2. Architectural
    Design..................................................................................................................32
</p>
<p>
    5.2.1. Web System
    Architectural...................................................................................................32
</p>
<p>
    5.3. Database
    Design.........................................................................................................................38
</p>
<p>
    5.3.1. Database
    Tables...................................................................................................................38
</p>
<p>
    5.3.2. Database
    Diagram...............................................................................................................40
</p>

<p align="center"><strong>2</strong></p>

***

<p>
    5.4. Sequence
    Diagrams....................................................................................................................41
</p>
<p>
    5.4.1. Login to Web
    Application....................................................................................................41
</p>
<p>
    5.4.2. Add
    Company......................................................................................................................42
</p>
<p>
    5.4.3. Remove
    Company................................................................................................................43
</p>
<p>
    5.4.4. Register to Web
    Application................................................................................................44
</p>
<p>
    5.4.5. Login to Web
    Application....................................................................................................45
</p>
<p>
    5.4.6. Fill the
    Information..............................................................................................................46
</p>
<p>
    5.4.7. Search
    Company..................................................................................................................47
</p>
<p>
    5.4.8. Select
    Company...................................................................................................................48
</p>
<p>
    5.4.9.
    Interview..............................................................................................................................49
</p>
<p>
    5.4.10. Check
    Interview.................................................................................................................50
</p>
<p>
    5.4.11. Send
    Feedback....................................................................................................................51
</p>
<p>
    5.5. User Interface
    Design................................................................................................................52
</p>
<p>
    5.5.1. Overview of User
    Interface..................................................................................................52
</p>
<p>
    5.5.2. Web Interface Objects and
    Actions......................................................................................52
</p>
<p>
    6. Test Plan, Test Design Specifications and Test Cases
    <strong>
        ...................................................................65
    </strong>
</p>
<p>
    <strong>
        7.
        Conclusion........................................................................................................................................90
    </strong>
    <strong>
        <br/>
    </strong>
</p>
<p>
    <strong>
        8.
        Acknowledgement............................................................................................................................90
    </strong>
</p>
<p>
    <strong>
        9.
        References.........................................................................................................................................91
    </strong>
</p>    

<p>
    <strong>List of Figures</strong>
</p>
<p>
    Figures 1: Conceptive
    Solution.......................................................................................................................
    7
</p>

<p align="center"><strong>3</strong></p>

***

**Abstract**

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Computer engineering students need to have internship experience that is as important as theoretical part of education to be graduated. However, finding an appropriate workplace can take too much time in education semester and it is possible that a student can miss intern requests of most wanted companies. Moreover, each student has different skills and variety of interest on computer science. In our “Internship Management System”, project attempts to provide a solution to these problems. Student skills will be transcripts of computer engineering students and the project was determined based on Çankaya University Engineering Faculty’s internship regulations. With this project, we aim to facilitate the work of computer engineering students of Çankaya University who want to find appropriate internship workplace to translate their theoretical skills to efficient internship experience.

**Keywords**

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Internship, maximal matching, assignment, online interview.

**Özet**

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Bilgisayar mühendisliği öğrencileri mezun olabilmeleri için eğitimin teorik kısmı kadar önemli olan staj tecrübesine sahip olması gerekmektedir. Fakat, uygun bir iş alanı bulmak eğitim dönemi içerisinde çok fazla vakit almaktadır ve bir öğrencinin en çok istenen şirketlerin stajyer isteklerini kaçırabilmesi muhtemeldir. Ayrıca, her öğrencinin farklı yetenekler ve bilgisayar bilimlerine çeşitli ilgileri bulunmaktadır. Bizim “Staj Yönetim Sistemi” projemiz bu sorunlara bir çözüm sağlamaktadır. Öğrenci yetenekleri transkriptleri olacak ve proje Çankaya Üniversitesi Mühendislik Fakultesi staj yönetmelikleri esas alınarak belirlenmiştir. Bu proje ile, teorik yeteneklerini etkili staj deneyimine çevirmek için uygun staj yeri arayan Çankaya Üniversitesi bilgisayar mühendisliği öğrencilerinin çalışmalarını kolaylaştırmayı amaçlıyoruz.

<p align="center"><strong>5</strong></p>

***

**1. Introduction**

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Internship of university students is quite important as theoretical part of their education life. Students have opportunity to understand working areas and translate their theoretical skills to practical. However, there is no automation system that search internship opportunities. Students have responsibility to find organization to work for it. Opportunities to find an internship workplace on the Internet are increasing with the developing technology. Students can fill application forms of companies and wait for the answer like an acceptance mail. However, time is the most important problem for students like for other people. In their intensive education life, students may not have time to search for appropriate workplace.

&nbsp;&nbsp;**1.1 Problem Statement**

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Many companies accept interns of computer engineering students. However, there is not quite fast way to find a suitable organization for theoretical skills of students. Moreover, Computer Engineering Department of Çankaya University has not automated system for recording and managing internship of their students. Searching convenience workplace takes to much time. If a student cannot find an appropriate organization, he/she can work on unwanted sector. As a result, this issue leads to ineffective and depressive internship process. 

&nbsp;&nbsp;**1.2 Solution Statement**

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;To eliminate these problems which we mentioned, our project’s aim is to developed a user-friendly web-based system to pair students with companies according to theoretical skills of students and requests of organizations. To make this possible, we will design and develop a novel maximal matching algorithm with using multiple criteria. The companies can arrange online interviews to test students that the system matches. The system will collect feedbacks from both students and companies for maintenance.

<p align="center"><strong>6</strong></p>

***

**2. Literature Reviews**

&nbsp;&nbsp;**2.1 Assignment Problem**

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;The aim of the assignment models is to assign the most suitable workers to task and to set the lowest cost placement. The goals are the minimum cost and maximum profit. In most generally, the problem case has a set of workers and tasks. Any worker may be appointed to perform any task that leads to some expense that may vary depending on the worker task assignment. For each task, it is necessary to perform all duties by assigning exactly one worker and exactly one task assignment for each worker with the lowest total cost being deducted. [1]

&nbsp;&nbsp;**2.2 Moodle base Learning Management System**

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Learning Management Systems has been widely used in web-based education, which educate students or bring together educational material with students. Developments in the field of e-learning have led to the development of Learning Management Systems. Many software companies have turned to a sector which one of these companies is Moodle. Moodle based Learning Management System is written software in open source and accessible to everyone.<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Moodle based Learning Management System is installed on the server in blank state. There is the possibility to create educational materials, homework, exams, forums, chat rooms, links etc. Moodle management covers all teaching arrangements from the beginning of the semester to end of the semester. For more efficient course, it is necessary to identify possible problems that can be encountered at any time and to find solutions immediately. This study covers possible problems that may arise during the period of Moodle Management and accordingly suggested solutions. [2]

&nbsp;&nbsp;**2.3 Maximal Matching Problem**

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Recently, the maximum matching problem has received great attention in the self-confident stable community.  In the previous work, self-stabilizing maximal matching algorithms has given few solve the issues algorithms, such as opposing and equitable class daemon, the successive opposing daemon, as well as the simultaneous daemon. For this problem, self-stabilizing maximal matching algorithm combines all of these algorithms in the same time complexity as the previous best algorithms for opposing, equitable class, successive opposing daemon and simultaneous daemon. Also, this algorithm improves the previous best time complexity for a distributed opposing daemon. [3]

<p align="center"><strong>7</strong></p>

***

&nbsp;&nbsp;**2.4 Stable Marriage Problem**

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Stable Marriage Problem is problem of finding a stable set of pairs between two sets of elements. It is created by looking at the element’s preference lists. These pairs can be defined as pairs of women and men. In 1962, David Gale and Lloyd Shapley proved that problem was absolutely at least one solution and offered an algorithm for the solution. When the sets are thought of as two groups of N women and N men, and the right to propose to couple is given to men, this algorithm finds the best results for men. [4]<br>
The best solution concept is that for set that has right to propose, the elements in that set are matched to best possible preferences, and N is a stable set of pairs. The best solution for men is the worst solution for women. The best solution for women is the worst solution for men. 
In the case of stable marriage problem exponential number can be solution. Using Gale-Shapley algorithm in O(n2) complexity, O(n2logn) provides method that finds some of these solutions in complexity and algorithm that has been prepared by that method. [5]

<p align="center"><strong>8</strong></p>
***

<p>
    <strong>3. </strong>
    <strong>Solution</strong>
</p>
<p>
    <strong>&nbsp;&nbsp;3.1. </strong>
    <strong>Conceptive Solution</strong>
</p>
<p>
    <strong>
            <p align="center"><img src="http://i64.tinypic.com/r77vyr.jpg" border="0" alt="Figure 1"></a></p>
    </strong>
</p>
<p align="center">
    <i>Figure 1: Conceptive Solution</i>
</p>
<p>
    &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;As in figure 1, Internship Management System has three parts that are user,
    system administrator and company administrator. The system administrator is
    responsible for add and remove company. Company administrator is
    responsible for check interview and send feedback to user. Users have some
    features that are, search company, select company and interview which is
    defined in the Software Requirement Specifications (SRS) as well as the all
    functional requirements.
</p>

<p align="center"><strong>9</strong></p>

***

<p>
    <strong>&nbsp;&nbsp;3.2. </strong>
    <strong>Platforms Will Be Used</strong>
</p>
<p>
    <strong> </strong>
    &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;I used one platform for Internship Management System project. Web
    application platform for users and admins. For this reason, several
    platforms will used in the development process.
</p>
<p>
    For the web application system, I will use platforms such as:
</p>
<ul type="disc">
    <li>
        <strong>HTML5 (Hyper Text Markup Language): </strong>
        Fifth version of the HTML markup standard from the Internet’s core
        technologies.
    </li>
</ul>
<ul type="disc">
    <li>
        <strong>JavaScript: </strong>
        A dynamic programming language that is commonly used in the web
        browsers.
    </li>
</ul>
<ul type="disc">
    <li>
        <strong>PHP (Hypertext Preprocessor): </strong>
        Web-based, server-side, widely used, general purpose scripting and
        programming language embedded in HTML.
    </li>
</ul>
<ul type="disc">
    <li>
        <strong>phpMyAdmin: </strong>
        An open source tool written in PHP. Its primary use is to manage MySQL
        database over the internet.
    </li>
</ul>
<ul type="disc">
    <li>
        <strong>MySQL: </strong>
        A multi-threaded, multi-user, fast and robust database management
        system that is installed on more than six million systems.
    </li>
</ul>
<ul type="disc">
    <li>
        <strong>SQL (Structured Query Language): </strong>
        A database management system used to manage and design data.
    </li>
</ul>
<ul type="disc">
    <li>
        <strong>Database Management System: </strong>
        A system and software designed to define, create, use, and modify
        databases and to meet all operational requirements related to database
        systems.
    </li>
</ul>
<ul type="disc">
    <li>
        <strong>CSS (Cascading Style Sheets): </strong>
        In addition to HTML, a web technology that offers extra possibilities
        in the field of text and formatting.
    </li>
</ul>
<ul type="disc">
    <li>
        <strong>JQuery: </strong>
        A cross-platform JavaScript library or a different JavaScript web
        development framework.
    </li>
</ul>
<ul type="disc">
    <li>
        <strong>Adobe Dreamweaver CC: </strong>
        A web page development tool. Especially with the coloring of codes, the
        user is very helpful in terms of self-development.
    </li>
</ul>
<ul type="disc">
    <li>
        <strong>Notepad++: </strong>
        An open-source code editor distributed with C++ with pure Win32 API and
        GPL developed with STL.
    </li>
</ul>
<ul type="disc">
    <li>
        <strong>Web Services: </strong>
        The client computer interprets the request sent by computer and
        optionally transmits the information that the client has in the
        structure.
    </li>
</ul>
<ul type="disc">
    <li>
        <strong>Wamp Server: </strong>
        An integrated system software that combines MySQL, PHP installation and
        Apache HTTP Server.
    </li>
</ul>
<ul type="disc">
    <li>
        <strong>Apache HTTP Server: </strong>
        An open source and free web server program.
    </li>
</ul>

<p align="center"><strong>10</strong></p>

***

<strong>
    <br clear="all"/>
</strong>
<p><strong>4. Software Requirements Specification</strong>
<p>
    <strong>4.1. </strong>
    <strong>Introduction</strong>
</p>
<p>
    <strong>&nbsp;&nbsp;4.1.1. </strong>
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
    <strong>&nbsp;&nbsp;4.1.2. </strong>
    <strong>Scope of Project</strong>
</p>
<p>
    &nbsp;&nbsp;&nbsp;Internship Management System project is a very useful web application [8]
    for education industry. It stores information of all the students and
    internship company record. Based on Wen application system is categorized
    according to various streams. Various internship companies access the
    information of students, also students provide their information and can
    update it. Student profiles including enhanced CV with online test scores.
    Companies post available vacancies and internships, online interview [9]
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

<p align="center"><strong>11</strong></p>

***

<p>
    <strong>&nbsp;&nbsp;4.1.3. </strong>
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
                    An organized collection of data [6].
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
    <strong>&nbsp;&nbsp;4.1.4. </strong>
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

<p align="center"><strong>12</strong></p>

***

<p>
    <strong>4.2. </strong>
    <strong>Overall Description</strong>
</p>
<p>
    <strong>&nbsp;&nbsp;4.2.1. </strong>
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
    <i>Figure 2: Common Use Case</i>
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

<p align="center"><strong>13</strong></p>

***

<p>
    <strong>4.2.2. </strong>
    <strong>Functional Requirements Specification</strong>
</p>
<p>
    <strong>&nbsp;&nbsp;4.2.2.1. </strong>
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
    <i>Figure 3: Register to Web Application</i>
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

<p align="center"><strong>14</strong></p>

***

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
    <i>Figure 4:Login to Web Application</i>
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

<p align="center"><strong>15</strong></p>

***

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
    <i>Figure 5: Fill the Information</i><strong></strong>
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

<p align="center"><strong>16</strong></p>

***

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
    <i>Figure 6: Select Company</i><strong></strong>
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

<p align="center"><strong>17</strong></p>

***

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
    <i>Figure 7: Search Company</i><strong></strong>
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

<p align="center"><strong>18</strong></p>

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
    <i>Figure 8: Interview</i><strong></strong>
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

<p align="center"><strong>19</strong></p>

***

<p>
    <strong></strong>
</p>
<p>
    <strong></strong>
</p>

***

<p>
    <strong>&nbsp;&nbsp;4.2.2.2 </strong>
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
    <i>Figure 9: Add Company</i>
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

<p align="center"><strong>20</strong></p>

***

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
    <i>Figure 10: Remove Company</i>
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

<p align="center"><strong>21</strong></p>

***

<p>
    <strong>&nbsp;&nbsp;4.2.2.3 Company Admin Use Case</strong>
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
    <i>Figure 11: Check Interview</i><strong></strong>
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
<p align="center"><strong>22</strong></p>

***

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
    <i>Figure 12: Send Feedback</i><strong></strong>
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

<p align="center"><strong>23</strong></p>

***

<p>
    <strong> &nbsp;&nbsp;4.2.3 User Characteristics</strong>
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
    <strong>&nbsp;&nbsp;4.2.4 Non-Functional Requirements</strong>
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
                    application [7].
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

<p align="center"><strong>24</strong></p>

***

<p>
    <strong>&nbsp;&nbsp;4.2.5. Requirements Specification</strong>
</p>
<p>
    <strong>&nbsp;&nbsp;4.2.5.1. Functional Requirements</strong>
</p>
<p>
    <strong>&nbsp;&nbsp;&nbsp;&nbsp;4.2.5.1.1. User Use Case</strong>
</p>
<p>
    <strong>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;4.2.5.1.1.1. Register to Web Application</strong>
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
    <strong>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;4.2.5.1.1.2. Login to Web Application</strong>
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

<p align="center"><strong>25</strong></p>

***


<p>
    <strong>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;4.2.5.1.1.3. Fill the Information</strong>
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
    <strong>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;4.2.5.1.1.4. Search Company</strong>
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
    <strong>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;4.2.5.1.1.5. Select Company</strong>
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

<p align="center"><strong>26</strong></p>

***

<p>
    <strong> </strong>
</p>
<p>
    <strong>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;4.2.5.1.1.6. Interview</strong>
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
    <strong>&nbsp;&nbsp;&nbsp;&nbsp;4.2.5.1.2. System Admin Use Case</strong>
</p>
<p>
    <strong>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;4.2.5.1.2.1. Add Company</strong>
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

<p align="center"><strong>27</strong></p>

***


<p>
    <strong>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;4.2.5.1.2.1. Remove Company</strong>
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
    <strong>&nbsp;&nbsp;&nbsp;&nbsp;4.2.5.1.3. Company Admin Use Case</strong>
</p>
<p>
    <strong>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;4.2.5.1.3.1. Check Interview</strong>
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
<p align="center"><strong>28</strong></p>

***

<p>
    <strong>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;4.2.5.1.3.2. Send Feedback</strong>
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
    <strong>&nbsp;&nbsp;&nbsp;&nbsp;4.2.5.2. Logical Database Requirements</strong>
</p>
<p>
    <strong>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;4.2.5.2.1. Admin Database Entity</strong>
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
    <strong>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;4.2.5.2.2. User Database Entity</strong>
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

<p align="center"><strong>29</strong></p>

***

<p>
    <strong>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;4.2.5.2.3. Company Database Entity</strong>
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
    <strong>&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;4.2.5.2.5. Category Database Entity</strong>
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

<p><strong>5. Software Design Description</strong>
<p>
    <strong>5.1. </strong>
    <strong>Introduction</strong>
</p>
<p>
    <strong> </strong>
</p>
<p>
    <strong>&nbsp;5.1.1. </strong>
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
    <strong>&nbsp;5.1.2. </strong>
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

<p align="center"><strong>30</strong></p>

***

<p>
    <strong>&nbsp;5.1.3. </strong>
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

<p>
    <strong>&nbsp;5.1.4. </strong>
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
<p align="center"><strong>31</strong></p>

***

<p>
    <strong>5.2. </strong>
    <strong>Architectural Design</strong>
</p>
<p>
    <strong>&nbsp;5.2.1. </strong>
    <strong>Web System Architecture</strong>
</p>
<p>
    <strong> </strong>
</p>
<p>
    <strong>&nbsp;&nbsp;&nbsp;5.2.1.1 Login Page</strong>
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

<p align="center"><strong>32</strong></p>

***

<p>
    <strong>&nbsp;&nbsp;&nbsp;5.2.1.2 Dashboard Page</strong>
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

<p align="center"><strong>33</strong></p>

***

<p>
    <strong>&nbsp;&nbsp;&nbsp;5.2.1.3 Register Page</strong>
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
    <strong>&nbsp;&nbsp;5.2.1.4 Login Page</strong>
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

<p align="center"><strong>34</strong></p>

***

<p>
    <strong>&nbsp;&nbsp;5.2.1.5 Main Page</strong>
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
    <strong>&nbsp;&nbsp;5.2.1.6 Company Page</strong>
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

<p align="center"><strong>35</strong></p>

***

<p>
    <strong>&nbsp;&nbsp;5.2.1.7 Profile Page</strong>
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
    <strong>&nbsp;&nbsp;5.2.1.8 Interview</strong>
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

<p align="center"><strong>36</strong></p>

***

<p>
    <strong>&nbsp;&nbsp;5.2.1.9 Check Interview</strong>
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

<p align="center"><strong>37</strong></p>

***

<p>
    <strong>5.3. </strong>
    <strong>Database Design</strong>
</p>
<p>
    <strong> </strong>
</p>
<p>
    <strong>&nbsp;&nbsp;5.3.1. </strong>
    <strong>Database Tables</strong>
</p>
<p>
    <strong> </strong>
</p>
<p>
    <strong>&nbsp;&nbsp;&nbsp;5.3.1.1. Roles Table</strong>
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
    <strong>&nbsp;&nbsp;&nbsp;5.3.1.2. Role Users Table</strong>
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
    <strong>&nbsp;&nbsp;&nbsp;5.3.1.3. User Type Table</strong>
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
    <strong>&nbsp;&nbsp;&nbsp;5.3.1.4. Users Table</strong>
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
    <strong>&nbsp;&nbsp;&nbsp;5.3.1.5. Categories Table</strong>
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

<p align="center"><strong>38</strong></p>

***

<p>
    <strong>&nbsp;&nbsp;&nbsp;5.3.1.6. Companies Table</strong>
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
    <strong>&nbsp;&nbsp;&nbsp;5.3.1.7. Interview Table</strong>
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

<p align="center"><strong>39</strong></p>

***
<p>
    <strong>5.3.2. </strong>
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
    <i>Figure 13: Database Diagram</i>
    </p>
</p>

<p align="center"><strong>40</strong></p>

***

<p>
    <strong> </strong>
</p>

<p>
    <strong>5.4. </strong>
    <strong>Sequence Diagrams</strong>
</p>
<p>
    <strong> </strong>
</p>
<p>
    <strong>&nbsp;5.4.1. </strong>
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
    <i>Figure 14: Login to Web Application Interface for Admin</i>
</p>
<p>
    &nbsp;&nbsp;As in figure 2, system admin enters ID information in the Web application
    interface, than Web Application Interface sends information to the database
    system. If information confirms in database system, returns to the Web
    application interface. Than system admin logins to the platform.
</p>

<p align="center"><strong>41</strong></p>

***

<p>
    <strong>&nbsp;5.4.2. </strong>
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
    <i>Figure 15: Add Company</i>
</p>
<p>
    &nbsp;&nbsp;As in figure 3, system administrator clicks the “Add” button. Than types
    information about new company and clicks to the “Save” button. New company
    information request to send to database system and processes it.
    Information added by database system. New company created and added in
    company list.
</p>

<p align="center"><strong>42</strong></p>

***

<p>
    <strong>&nbsp;5.4.3. </strong>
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
    <i>Figure 16: Remove Company</i>
</p>
<p>
    &nbsp;&nbsp;As in figure 4, system admin clicks the company list for see all company
    list. Company list request sent to database system and it returns to Web
    interface with company list. Admin selects the company Remove request sent
    to database system and removes the company. Than records modified by
    database system. Selected company marks as removed and removed from list.
</p>

<p align="center"><strong>43</strong></p>

***

<p>
    <strong>&nbsp;5.4.4. </strong>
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
    <i>Figure 17: Register to Web Application Interface</i>
</p>
<p>
    &nbsp;&nbsp;As in figure 5, user indicates the personal information like as username,
    password and email address. After submits the system sends information to
    database system. Database verifies the information. If there is matched
    information, database system confirms the verification and returns to
    platform.
</p>

<p align="center"><strong>44</strong></p>

***

<p>
    <strong>&nbsp;5.4.5. </strong>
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
    <i>Figure 18: Login to Web Application</i>
</p>
<p>
    &nbsp;&nbsp;As in figure 6, user enters information in web application interface, than
    system sends this information to database system. If there are matches with
    information in database system, returns to web application. Than the user
    login to web application.
</p>

<p align="center"><strong>45</strong></p>

***

<p>
    <strong>&nbsp;5.4.6. </strong>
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
    <i>Figure 19: Fill the Information</i>
</p>
</p>
<p>
    &nbsp;&nbsp;As in figure 7, user enters student information in web application
    interface and updates it, than system sends this information to database
    system. The system updates user’s information and returns to user interface
    with confirmed verification.
</p>
</p>

<p align="center"><strong>46</strong></p>

***

<p>
    <strong>&nbsp;5.4.7. </strong>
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
    <i>Figure 20: Search Company</i>
</p>
<p>
    &nbsp;&nbsp;As in figure 8, user types keywords or selects criteria on search bar.
    Keywords arrived to database system and information queried. If there are
    matched information on database system, returns queried information to web
    application. Than system, shows matched company on page.
</p>

<p align="center"><strong>47</strong></p>

***

<p>
    <strong>&nbsp;5.4.8. </strong>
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
    <i>Figure 21: Select Company</i>
</p>
<p>
    &nbsp;&nbsp;As in figure 9, user select a company on shown list. Than the system,
    request company’s information from database and information queried. After
    then, database company information returns to user interface. Finally,
    shows company information on user interface.
</p>

<p align="center"><strong>48</strong></p>

***

<p>
    <strong>&nbsp;5.4.9. </strong>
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
    <i>Figure 22: Interview</i>
</p>
<p>
    &nbsp;&nbsp;As in figure 10, user clicks interview from the selected company. System
    requests company’s interview from database system and returns to user
    interface with company’s interview. The user fills in form according to
    interview type and submits. Than the system adds user’s interview report to
    database system. After all this time, shows success message to user
    interface.
</p>

<p align="center"><strong>49</strong></p>

***

<p>
    <strong>&nbsp;5.4.10. </strong>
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
    <i>Figure 23: Check Interview</i>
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

<p align="center"><strong>50</strong></p>

***

<p>
    <strong>&nbsp;5.4.11. </strong>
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
    <i>Figure 24: Send Feedback</i>
</p>
<p>
    &nbsp;&nbsp;As in figure 12, company administrator completes the interview evaluate and
    approves interview evaluate. Than system, saves evaluate records and
    modified to database system. After then, system sends evaluate feedback to
    user interface. Finally, shows success message to company administrator
    interface.
</p>

<p align="center"><strong>51</strong></p>

***

<p>
    <strong>5.5 </strong>
    <strong>User Interface Design</strong>
</p>
<p>
    <strong> </strong>
</p>
<p>
    <strong>&nbsp;5.5.1. </strong>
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
    <strong>&nbsp;5.5.2. </strong>
    <strong>Web Interface Objects and Actions</strong>
</p>
<p>
    <strong> </strong>
</p>
<p>
    <strong>&nbsp;&nbsp;5.5.2.1. </strong>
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
    <i>Figure 25: Admin Login Interface</i>
</p>
<p>
    &nbsp;&nbsp;As in figure 25, Administrator Login interface for “Internship Management
    System” includes two type input for email and password, checkbox for
    remember, and Login button. Admin types email and password and clicks Login
    button than the system checks on database system and if there is match
    credential than redirects to Admin Dashboard Interface.
</p>

<p align="center"><strong>52</strong></p>

***

<p>
    <strong>&nbsp;&nbsp;5.5.2.2. </strong>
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
    <i>Figure 26: Admin Dashboard Interface</i>
</p>
<p>
    &nbsp;&nbsp;As in figure 26, Administrator can manage whole web application that manage
    complete company section like add, remove, edit Company’s information.
    Administrator can view the user’s applications for each company.
</p>

<p align="center"><strong>53</strong></p>

***

<p>
    <strong>&nbsp;&nbsp;5.5.2.3. </strong>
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
    <i>Figure 27: Admin Add Company Interface</i>
</p>
<p>
    &nbsp;&nbsp;As in figure 27, administrator clicks the “Add” button. Than in new page,
    types about company name, company description, company website, location,
    city, phone number, uploads company’s logo, and clicks to the “Submit”
    button. After submits the system sends information to database system.
</p>

<p align="center"><strong>54</strong></p>

***

<p>
    <strong>&nbsp;&nbsp;5.5.2.4. </strong>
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
    <i>Figure 28: Admin Remove Company Interface</i>
</p>
<p>
    &nbsp;&nbsp;As in figure 28, system admin clicks the company list for see all company
    list. Than returns to dashboard interface with company list. Admin selects
    the company and actions Delete button, than system ask to approve. After
    approves the system removes the company. Selected company marks as removed
    and removed from list.
</p>

<p align="center"><strong>55</strong></p>

***

<p>
    <strong>&nbsp;&nbsp;5.5.2.5. </strong>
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
    <i>Figure 29: User Register Interface</i>
</p>
<p>
    &nbsp;&nbsp;As in figure 29, there are necessary four input area that name, phone,
    email and password and there is one “Register” button. After guest fill in
    information and clicks “Register” button, becomes User and redirect to
    Login interface.
</p>

<p align="center"><strong>56</strong></p>

***

<p>
    <strong>&nbsp;&nbsp;5.5.2.6. </strong>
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
    <i>Figure 30: User Login Interface</i>
</p>
<p>
    &nbsp;&nbsp;As in figure 30, user enters email address and password and clicks Login.
    After redirects to User Profile interface. If user do not have an account,
    can click “Sign Up” button and redirects Register interface.
</p>

<p align="center"><strong>57</strong></p>

***

<p>
    <strong>&nbsp;&nbsp;5.5.2.7. </strong>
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
    <i>Figure 31: User Profile Interface</i>
</p>
<p>
    &nbsp;&nbsp;As in figure 31, there are details that gender type, name, email, interview
    for resume, phone number and about. In addition, there is a hide option to
    hide number. User fills the information and clicks Update button. In left
    section, user can see the companies he/she searched before and favorite
    companies. In addition, the user will receive approval that applied for the
    company before.
</p>

<p align="center"><strong>58</strong></p>

***

<p>
    <strong>&nbsp;&nbsp;5.5.2.8. </strong>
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
    <i>Figure 32: User Main Page Interface</i>
</p>
<p>
    &nbsp;&nbsp;As in figure 32, after login user can perform following actions that,
    search with keywords for company or select category for company, view
    company information.
</p>

<p align="center"><strong>59</strong></p>

***

<p>
    <strong>&nbsp;&nbsp;5.5.2.9. </strong>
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
    <i>Figure 33: User Search/Select Company Interface</i>
</p>
<p>
    &nbsp;&nbsp;As in figure 33, the user fills the criteria area or types keyword/s for
    search. Than clicks search button or press “Enter” key. The system checks
    on database for checklist or keyword/s that entered than shows best match
    company list if there are matches. The user selects the company and he/she
    will be able to choose according to his/her preference. Finally, redirects
    to company information.
</p>

<p align="center"><strong>60</strong></p>

***

<p>
    <strong>&nbsp;&nbsp;5.5.2.10. </strong>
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
    <i>Figure 34: Company Information Interface</i>
</p>
<p>
    &nbsp;&nbsp;As in figure 34, user selects a company on shown list. Than the system,
    request company’s information from database and then company information
    returns to interface than shows company information on user interface. User
    clicks the Apply button for interview than redirects to sets interview for
    the user.
</p>

<p align="center"><strong>61</strong></p>

***

<p>
    <strong>&nbsp;&nbsp;5.5.2.11. </strong>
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
    <i>Figure 35: User Interview Interface</i>
</p>
<p>
    &nbsp;&nbsp;As in figure 35, the user clicks Apply for according to interview type that
    are assignment, quiz, coding etc. from selected company. The user fills the
    form about specialty area and upload resumes than user clicks Send message
    button. Finally, system sends the interview form to company administrator
    dashboard.
</p>

<p align="center"><strong>62</strong></p>

***

<p>
    <strong>&nbsp;&nbsp;5.5.2.12. </strong>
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
    <i>Figure 36: Company Administrator Dashboard Interface</i>
</p>
<p>
    &nbsp;&nbsp;As in figure 36, Company administrator can manage whole company application
    that view the user’s applications for each company, can see and download
    the user’s interview report, can review and evaluate the interview reports
    and can approve the user’s report and send message to any user.
</p>

<p align="center"><strong>63</strong></p>

***

<p>
    <strong>&nbsp;&nbsp;5.5.2.13.</strong>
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
    <i>Figure 37: Company Administrator Check/Feedback Interface</i>
</p>
<p>
    &nbsp;&nbsp;As in figure 37, the company administrator views interview reports from
    user list and downloads one of the student’s report. After than when
    company administrator completed review and evaluate, can approval or reject
    the interview reports. After all this time, the company administrator sends
    feedback to user and the system sends a notification about pending approval
    to user profile interface.
</p>

<p align="center"><strong>64</strong></p>

***

<div>
    <h1>
        6. Test Plan, Test Design Specifications and Test Cases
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

<p align="center"><strong>65</strong></p>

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
        <a name="">6.2.3 System Administrator Interface (SAI)</a>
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
</p>

<p align="center"><strong>66</strong></p>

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

<p align="center"><strong>67</strong></p>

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

<p align="center"><strong>68</strong></p>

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

<p align="center"><strong>69</strong></p>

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

<p align="center"><strong>70</strong></p>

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

<p align="center"><strong>71</strong></p>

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

<p align="center"><strong>72</strong></p>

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

<p align="center"><strong>73</strong></p>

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

<p align="center"><strong>74</strong></p>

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

<p align="center"><strong>75</strong></p>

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

<p align="center"><strong>76</strong></p>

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

<p align="center"><strong>77</strong></p>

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

<p align="center"><strong>78</strong></p>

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

<p align="center"><strong>79</strong></p>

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

<p align="center"><strong>80</strong></p>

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

<p align="center"><strong>81</strong></p>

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

<p align="center"><strong>82</strong></p>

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

<p align="center"><strong>83</strong></p>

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

<p align="center"><strong>84</strong></p>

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

<p align="center"><strong>85</strong></p>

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

<p align="center"><strong>86</strong></p>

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

<p align="center"><strong>87</strong></p>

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

<p align="center"><strong>88</strong></p>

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

<p align="center"><strong>89</strong></p>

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

<p align="center"><strong>90</strong></p>

<p>
	<strong>9.</strong>
	<strong>References</strong>

</p>
<p>
[1] Burkard, R. E., &amp; Çela, E. (1998). <em>Linear assignment problems and extensions</em>. Graz: Universität
    Graz/Technische Universität Graz. SFB F003 - Optimierung und Kontrolle.
</p>
<p>
    [2] Kakasevski, G., Mihajlov, M., Arsenovski, S., Chungurski, S., (2008).
Evaluating usability in learning management system moodle.  <em>Information Technology Interfaces.</em>
</p>
<p>
    [3] Manne, F., Mjelde, M., Pilard, L. and Tixeuil, S. (2009). A new
self-stabilizing maximal matching algorithm.    <em>Theoretical Computer Science</em>, 410(14), pp.1336-1345.
</p>
<p>
[4] Scott, S. (2005).   <em>A study of stable marriage problems with ties</em>.<em></em>
</p>
<p>
[5] Irving, W, R., (1990). Stable marriage and indifference.    <em>Discrete Applied Mathematics, </em>pp.261-272.
</p>
<p>
[6] Silberschatz, A., Korth, H. F., &amp; Sudarshan, S. (2011).    <em>Database system concepts</em>. New York: McGraw-Hill.
</p>
<p>
 [2]. Fairclot, J. (2017). Penetration Tester’s Open Soruce Toolkit (Fourth Edition). <em>Chapter 5 - Web applications and services. </em>pp. 179-214.
</p>
<p>
    [8]. Sturm, R., Pollard, C., Craig, J. (2017). Application Performence
Management (APM) in the Digital Enterprise.    <em> Chapter 7 – Managing Web-Based Applications. </em>pp. 83-93.
</p>
<p>
    [9]. Salmons, J. (2012). <em>Cases in online interview research</em>.
    Thousand Oaks, CA: SAGE.
</p>

<p align="center"><strong>91</strong></p>