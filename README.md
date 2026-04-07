ORACLE APEX :
1.
Ive created small HR schema with emloyees, dept and salgrade1
2.
DEPT is the master table with primary key deptno and a unique dept name
3.
Emp stores employees and references to dept using dept no, via a foreign key, and also has self-referencing manager relation using MNR_EMPLOYEE
4.
Salgrade stores the salary bands for analytics
5.
Then I integrated simple data constraints for data integrity, and created sequences and triggers to auto generate primary keys when values are not provided.
6.
My web app name is Corporate Employee Management System.
7.
This app includes a home page, login page, and a dashboard page, with a report page.
8.
For home page, ive used HTML to maintain clean UI, using static content region with analytics focused messaging, and universal buttons for secure page navigation.
9.
For my dashboard page,
-
First ive created tables by running the scripts, and inserted data required for the tables, and ive queried the tables using groupby, left join and JOIN, etc
-
Second in app builder ive filtered and queried data, and ive chose what sort of dashboards to be included. Ive used region type being chart, and attributes type being area, line graph, bar graph and pie chart, where ive plotted:
i.
Bar graph – To see employee by department
ii.
Pie chart – To see what are the job roles
iii.
Bar graph(Vertical View) – To see avg salary by dept
iv.
Line graph – To monitor the hiring trends over years
10.
For my reports page , ive used an interactive grid layout, and the queries ive used is a left join, join and order by.
