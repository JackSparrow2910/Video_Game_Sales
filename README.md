# Video_Game_Sales
[view_sql](games.sql)<br>
<b>---GENERAL---</b><br>
In this project several queries are done in [table](vgsales.csv), which was downloaded in Kaggles<br>
This table contains such columns as ID, Rank, Name, Platform, Year, Publisher, Developer, Critic_Score, User_Score and NA_Sales
<b>---INFORMATION---</b><br>
<b>First Query:</b><br>
Select games where publisher is Nintendo and score(Critic or User)>8<br>
<img width="1455" height="346" alt="Image" src="https://github.com/user-attachments/assets/2967c9ec-bf6a-405f-aae0-d8bf8dea2efa" /><br>
[Result](Nintendo.csv)<br>
<b>Second Query:</b><br>
Display average score by each year<br>
<img width="494" height="683" alt="Image" src="https://github.com/user-attachments/assets/82217b6b-6208-40d7-9cac-b4b2abe8f6f2" /><br>
[Result](Scores_by_year.csv)<br>
<b>Third Query:</b><br>
Display average score by each publisher<br>
<img width="536" height="347" alt="Image" src="https://github.com/user-attachments/assets/6c9ea3b1-6fb5-4e20-98f7-40db975eb75f" /><br>
[Result](Scores_by_publisher.csv)<br>
<b>---USED---</b><br>
-SQL(SELECT,WHERE,Aggregate functions, GROUP BY, ORDER BY)<br>
-Pandas<br>
