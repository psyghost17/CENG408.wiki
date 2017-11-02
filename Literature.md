






















ÇANKAYA UNIVERSITY
FACULTY OF ENGINEERING
COMPUTER ENGINEERING DEPARTMENT


Literature Review
v1.2


CENG 407

Innovative System Design and Development I



Internship Management System

P201623

Akın Taşkın
201111047


Advisor: Yrd. Doç. Dr. Reza ZARE HASSANPOUR







 

Table of Content
Abstract	3
1. Introduction	4
1.1. Problem Statement	4
1.2. Solution Statement	4
2. Literature Review	5
2.1. Assignment Problem	5
2.2. Moodle base Learning Management System	5
2.3. Maximal Matching Problem	5
2.4. Stable Marriage Problem	6
3. Solution	7
3.1. Conceptive Solution	7
3.2. Platforms to be Used	8
4. References	9


List of Figures
Figures 1: Conceptive Solution	7





















Abstract

	Computer engineering students need to have internship experience that is as important as theoretical part of education to be graduated. However, finding an appropriate workplace can take too much time in education semester and it is possible that a student can miss intern requests of most wanted companies. Moreover, each student has different skills and variety of interest on computer science. In our “Internship Management System”, project attempts to provide a solution to these problems. Student skills will be transcripts of computer engineering students and the project was determined based on Çankaya University Engineering Faculty’s internship regulations. With this project, we aim to facilitate the work of computer engineering students of Çankaya University who want to find appropriate internship workplace to translate their theoretical skills to efficient internship experience. 

Keywords
	Internship, maximal matching, assignment, online interview. 

Özet

	Bilgisayar mühendisliği öğrencileri mezun olabilmeleri için eğitimin teorik kısmı kadar önemli olan staj tecrübesine sahip olması gerekmektedir. Fakat, uygun bir iş alanı bulmak eğitim dönemi içerisinde çok fazla vakit almaktadır ve bir öğrencinin en çok istenen şirketlerin stajyer isteklerini kaçırabilmesi muhtemeldir. Ayrıca, her öğrencinin farklı yetenekler ve bilgisayar bilimlerine çeşitli ilgileri bulunmaktadır. Bizim “Staj Yönetim Sistemi” projemiz bu sorunlara bir çözüm sağlamaktadır. Öğrenci yetenekleri transkriptleri olacak ve proje Çankaya Üniversitesi Mühendislik Fakultesi staj yönetmelikleri esas alınarak belirlenmiştir. Bu proje ile, teorik yeteneklerini etkili staj deneyimine çevirmek için uygun staj yeri arayan Çankaya Üniversitesi bilgisayar mühendisliği öğrencilerinin çalışmalarını kolaylaştırmayı amaçlıyoruz.








1.	Introduction 

	Internship of university students is quite important as theoretical part of their education life. Students have opportunity to understand working areas and translate their theoretical skills to practical. However, there is no automation system that search internship opportunities. Students have responsibility to find organization to work for it. Opportunities to find an internship workplace on the Internet are increasing with the developing technology. Students can fill application forms of companies and wait for the answer like an acceptance mail. However, time is the most important problem for students like for other people. In their intensive education life, students may not have time to search for appropriate workplace. 

1.1.	Problem statement
	Many companies accept interns of computer engineering students. However, there is not quite fast way to find a suitable organization for theoretical skills of students. Moreover, Computer Engineering Department of Çankaya University has not automated system for recording and managing internship of their students. Searching convenience workplace takes to much time. If a student cannot find an appropriate organization, he/she can work on unwanted sector. As a result, this issue leads to ineffective and depressive internship process. 

1.2.	Solution Statement
	To eliminate these problems which we mentioned, our project’s aim is to developed a user-friendly web-based system to pair students with companies according to theoretical skills of students and requests of organizations. To make this possible, we will design and develop a novel maximal matching algorithm with using multiple criteria. The companies can arrange online interviews to test students that the system matches. The system will collect feedbacks from both students and companies for maintenance. 









2.	Literature Review

2.1.	Assignment Problem
	The aim of the assignment models is to assign the most suitable workers to task and to set the lowest cost placement. The goals are the minimum cost and maximum profit. In most generally, the problem case has a set of workers and tasks. Any worker may be appointed to perform any task that leads to some expense that may vary depending on the worker task assignment. For each task, it is necessary to perform all duties by assigning exactly one worker and exactly one task assignment for each worker with the lowest total cost being deducted. [1]

2.2.	Moodle base Learning Management System
	Learning Management Systems has been widely used in web-based education, which educate students or bring together educational material with students. Developments in the field of e-learning have led to the development of Learning Management Systems. Many software companies have turned to a sector which one of these companies is Moodle. Moodle based Learning Management System is written software in open source and accessible to everyone.

	Moodle based Learning Management System is installed on the server in blank state. There is the possibility to create educational materials, homework, exams, forums, chat rooms, links etc. Moodle management covers all teaching arrangements from the beginning of the semester to end of the semester. For more efficient course, it is necessary to identify possible problems that can be encountered at any time and to find solutions immediately. This study covers possible problems that may arise during the period of Moodle Management and accordingly suggested solutions. [2]

2.3.	Maximal Matching Problem
	Recently, the maximum matching problem has received great attention in the self-confident stable community.  In the previous work, self-stabilizing maximal matching algorithms has given few solve the issues algorithms, such as opposing and equitable class daemon, the successive opposing daemon, as well as the simultaneous daemon. For this problem, self-stabilizing maximal matching algorithm combines all of these algorithms in the same time complexity as the previous best algorithms for opposing, equitable class, successive opposing daemon and simultaneous daemon. Also, this algorithm improves the previous best time complexity for a distributed opposing daemon. [3]


2.4.	Stable Marriage Problem
	Stable Marriage Problem is problem of finding a stable set of pairs between two sets of elements. It is created by looking at the element’s preference lists. These pairs can be defined as pairs of women and men. In 1962, David Gale and Lloyd Shapley proved that problem was absolutely at least one solution and offered an algorithm for the solution. When the sets are thought of as two groups of N women and N men, and the right to propose to couple is given to men, this algorithm finds the best results for men. [4]
The best solution concept is that for set that has right to propose, the elements in that set are matched to best possible preferences, and N is a stable set of pairs. The best solution for men is the worst solution for women. The best solution for women is the worst solution for men. 
In the case of stable marriage problem exponential number can be solution. Using Gale-Shapley algorithm in O(n2) complexity, O(n2logn) provides method that finds some of these solutions in complexity and algorithm that has been prepared by that method. [5] 






















3.	Solution
3.1.	Conceptive Solution
 
Figure 1: Conceptive Solution
	As in figure 1, Internship Management System has three parts that are user, system administrator and company administrator. The system administrator is responsible for add and remove company. Company administrator is responsible for check interview and send feedback to user. Users have some features that are, search company, select company and interview which is defined in the Software Requirement Specifications (SRS) as well as the all functional requirements.






























3.2.	Platforms Will be Used

	I used one platform for Internship Management System project. Web application platform for users and admins. For this reason, several platforms will used in the development process.

	For the web application system, I will use platforms such as:

•	HTML5 (Hyper Text Markup Language): Fifth version of the HTML markup standard from the Internet’s core technologies.

•	JavaScript: A dynamic programming language that is commonly used in the web browsers.

•	PHP (Hypertext Preprocessor): Web-based, server-side, widely used, general purpose scripting and programming language embedded in HTML.

•	phpMyAdmin: An open source tool written in PHP. Its primary use is to manage MySQL database over the internet.

•	MySQL: A multi-threaded, multi-user, fast and robust database management system that is installed on more than six million systems.

•	SQL (Structured Query Language): A database management system used to manage and design data.

•	Database Management System: A system and software designed to define, create, use, and modify databases and to meet all operational requirements related to database systems.

•	CSS (Cascading Style Sheets): In addition to HTML, a web technology that offers extra possibilities in the field of text and formatting.

•	JQuery: A cross-platform JavaScript library or a different JavaScript web development framework.

•	Adobe Dreamweaver CC: A web page development tool. Especially with the coloring of codes, the user is very helpful in terms of self-development.

•	Notepad++: An open-source code editor distributed with C++ with pure Win32 API and GPL developed with STL.

•	Web Services: The client computer interprets the request sent by computer and optionally transmits the information that the client has in the structure.

•	Wamp Server: An integrated system software that combines MySQL, PHP installation and Apache HTTP Server.

•	Apache HTTP Server: An open source and free web server program.


References
[1] Burkard, R. E., & Çela, E. (1998). Linear assignment problems and extensions. Graz: Universität Graz/Technische Universität Graz. SFB F003 - Optimierung und Kontrolle.
[2] Kakasevski, G., Mihajlov, M., Arsenovski, S., Chungurski, S., (2008). Evaluating usability in learning management system moodle. Information Technology Interfaces.
[3] Manne, F., Mjelde, M., Pilard, L. and Tixeuil, S. (2009). A new self-stabilizing maximal matching algorithm. Theoretical Computer Science, 410(14), pp.1336-1345.
[4] Scott, S. (2005). A study of stable marriage problems with ties.
[5] Irving, W, R., (1990). Stable marriage and indifference. Discrete Applied Mathematics, pp.261-272.

