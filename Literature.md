<br><p align="center"><img src="http://i63.tinypic.com/123ry2b.jpg" border="0" alt="Çankaya University Logo" width="150" weight="150"></a></p>
<p align="center"> 
<b>ÇANKAYA UNIVERSITY<br>
FACULTY OF ENGINEERING<br>
COMPUTER ENGINEERING DEPARTMENT<br>
<br>Literature Review<br>
v.1.4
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
        Abstract..................................................................................................................................................
        3
    </strong>
</p>
<p>
    <strong>
        1.
        Introduction.......................................................................................................................................
        4
    </strong>
</p>
<p>
    &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1.1. Problem
    Statement..............................................................................................................................
    4
</p>
<p>
    &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1.2. Solution
    Statement..............................................................................................................................
    4
</p>
<p>
    <strong>
        2. Literature
        Review..............................................................................................................................
        5
    </strong>
</p>
<p>
    &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;2.1. Assignment
    Problem............................................................................................................................
    5
</p>
<p>
    &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;2.2. Moodle base Learning Management
    System............................................................................
    5
</p>
<p>
    &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;2.3. Maximal Matching
    Problem.............................................................................................................
    5
</p>
<p>
    &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;2.4. Stable Marriage
    Problem..................................................................................................................
    6
</p>
<p>
    <strong>
        3.
        Solution..............................................................................................................................................
        7
    </strong>
</p>
<p>
    &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;3.1. Conceptive
    Solution............................................................................................................................
    7
</p>
<p>
    &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;3.2. Platforms to be
    Used..........................................................................................................................
    8
</p>
<p>
    <strong>
        4.
        References..........................................................................................................................................
        9
    </strong>
</p>
<p>
    <strong></strong>
</p>
<p>
    <strong></strong>
</p>
<p>
    <strong>List of Figures</strong>
</p>
<p>
    Figures 1: Conceptive
    Solution.......................................................................................................................
    7
</p>

<p align="center"><strong>2</strong></p>

***

**Abstract**

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Computer engineering students need to have internship experience that is as important as theoretical part of education to be graduated. However, finding an appropriate workplace can take too much time in education semester and it is possible that a student can miss intern requests of most wanted companies. Moreover, each student has different skills and variety of interest on computer science. In our “Internship Management System”, project attempts to provide a solution to these problems. Student skills will be transcripts of computer engineering students and the project was determined based on Çankaya University Engineering Faculty’s internship regulations. With this project, we aim to facilitate the work of computer engineering students of Çankaya University who want to find appropriate internship workplace to translate their theoretical skills to efficient internship experience.

**Keywords**

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Internship, maximal matching, assignment, online interview.

**Özet**

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Bilgisayar mühendisliği öğrencileri mezun olabilmeleri için eğitimin teorik kısmı kadar önemli olan staj tecrübesine sahip olması gerekmektedir. Fakat, uygun bir iş alanı bulmak eğitim dönemi içerisinde çok fazla vakit almaktadır ve bir öğrencinin en çok istenen şirketlerin stajyer isteklerini kaçırabilmesi muhtemeldir. Ayrıca, her öğrencinin farklı yetenekler ve bilgisayar bilimlerine çeşitli ilgileri bulunmaktadır. Bizim “Staj Yönetim Sistemi” projemiz bu sorunlara bir çözüm sağlamaktadır. Öğrenci yetenekleri transkriptleri olacak ve proje Çankaya Üniversitesi Mühendislik Fakultesi staj yönetmelikleri esas alınarak belirlenmiştir. Bu proje ile, teorik yeteneklerini etkili staj deneyimine çevirmek için uygun staj yeri arayan Çankaya Üniversitesi bilgisayar mühendisliği öğrencilerinin çalışmalarını kolaylaştırmayı amaçlıyoruz.

<p align="center"><strong>3</strong></p>

***

**1. Introduction**

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Internship of university students is quite important as theoretical part of their education life. Students have opportunity to understand working areas and translate their theoretical skills to practical. However, there is no automation system that search internship opportunities. Students have responsibility to find organization to work for it. Opportunities to find an internship workplace on the Internet are increasing with the developing technology. Students can fill application forms of companies and wait for the answer like an acceptance mail. However, time is the most important problem for students like for other people. In their intensive education life, students may not have time to search for appropriate workplace.

&nbsp;&nbsp;**1.1 Problem Statement**

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Many companies accept interns of computer engineering students. However, there is not quite fast way to find a suitable organization for theoretical skills of students. Moreover, Computer Engineering Department of Çankaya University has not automated system for recording and managing internship of their students. Searching convenience workplace takes to much time. If a student cannot find an appropriate organization, he/she can work on unwanted sector. As a result, this issue leads to ineffective and depressive internship process. 

&nbsp;&nbsp;**1.2 Solution Statement**

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;To eliminate these problems which we mentioned, our project’s aim is to developed a user-friendly web-based system to pair students with companies according to theoretical skills of students and requests of organizations. To make this possible, we will design and develop a novel maximal matching algorithm with using multiple criteria. The companies can arrange online interviews to test students that the system matches. The system will collect feedbacks from both students and companies for maintenance.

<p align="center"><strong>4</strong></p>

***

**2. Literature Reviews**

&nbsp;&nbsp;**2.1 Assignment Problem**

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;The aim of the assignment models is to assign the most suitable workers to task and to set the lowest cost placement. The goals are the minimum cost and maximum profit. In most generally, the problem case has a set of workers and tasks. Any worker may be appointed to perform any task that leads to some expense that may vary depending on the worker task assignment. For each task, it is necessary to perform all duties by assigning exactly one worker and exactly one task assignment for each worker with the lowest total cost being deducted. [1]

&nbsp;&nbsp;**2.2 Moodle base Learning Management System**

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Learning Management Systems has been widely used in web-based education, which educate students or bring together educational material with students. Developments in the field of e-learning have led to the development of Learning Management Systems. Many software companies have turned to a sector which one of these companies is Moodle. Moodle based Learning Management System is written software in open source and accessible to everyone.<br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Moodle based Learning Management System is installed on the server in blank state. There is the possibility to create educational materials, homework, exams, forums, chat rooms, links etc. Moodle management covers all teaching arrangements from the beginning of the semester to end of the semester. For more efficient course, it is necessary to identify possible problems that can be encountered at any time and to find solutions immediately. This study covers possible problems that may arise during the period of Moodle Management and accordingly suggested solutions. [2]

&nbsp;&nbsp;**2.3 Maximal Matching Problem**

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Recently, the maximum matching problem has received great attention in the self-confident stable community.  In the previous work, self-stabilizing maximal matching algorithms has given few solve the issues algorithms, such as opposing and equitable class daemon, the successive opposing daemon, as well as the simultaneous daemon. For this problem, self-stabilizing maximal matching algorithm combines all of these algorithms in the same time complexity as the previous best algorithms for opposing, equitable class, successive opposing daemon and simultaneous daemon. Also, this algorithm improves the previous best time complexity for a distributed opposing daemon. [3]

<p align="center"><strong>5</strong></p>

***

&nbsp;&nbsp;**2.4 Stable Marriage Problem**

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;Stable Marriage Problem is problem of finding a stable set of pairs between two sets of elements. It is created by looking at the element’s preference lists. These pairs can be defined as pairs of women and men. In 1962, David Gale and Lloyd Shapley proved that problem was absolutely at least one solution and offered an algorithm for the solution. When the sets are thought of as two groups of N women and N men, and the right to propose to couple is given to men, this algorithm finds the best results for men. [4]<br>
The best solution concept is that for set that has right to propose, the elements in that set are matched to best possible preferences, and N is a stable set of pairs. The best solution for men is the worst solution for women. The best solution for women is the worst solution for men. 
In the case of stable marriage problem exponential number can be solution. Using Gale-Shapley algorithm in O(n2) complexity, O(n2logn) provides method that finds some of these solutions in complexity and algorithm that has been prepared by that method. [5]

<p align="center"><strong>6</strong></p>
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

<p align="center"><strong>7</strong></p>

***

<p>
    <strong>&nbsp;&nbsp;3.2. </strong>
    <strong>Platforms Will be Used</strong>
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

<p align="center"><strong>8</strong></p>

***

<p>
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

<p align="center"><strong>9</strong></p>