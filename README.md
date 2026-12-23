# SQL-case-study-ipl
IPL Player Salaries: SQL Case Study

Analysis of how 10 IPL teams spent their player budgets, using PostgreSQL. The dataset covers 228 players with their price, role, team, player type and acquisition method.

Tools: PostgreSQL, pgAdmin

Questions answered
How much did each team spend in total?
Who are the highest-paid players in each team, and in each role?
What share of the team's spending does each player take?
How many high, medium and low priced players does each team have?
How do Indian and overseas player prices compare?
Which players earn more than their team's average?

Key findings
Spending is close across most teams. Nine of the ten teams spent between ₹116 crore and ₹120 crore. Kolkata Knight Riders spent the least, at ₹107.95 crore.
Rishabh Pant is the most expensive player at ₹27 crore (Lucknow Super Giants), just ahead of Shreyas Iyer at ₹26.75 crore (Punjab Kings).
Ravindra Jadeja is the highest-paid all-rounder at ₹18 crore, followed by Hardik Pandya (₹16.35 crore) and Abhishek Sharma (₹14 crore).
Money is concentrated in a few players. Only 21 of 228 players cost more than ₹15 crore, while 151 cost less than ₹5 crore.

SQL skills used
Window functions: DENSE_RANK, ROW_NUMBER, SUM() OVER
Common table expressions (CTEs)
Correlated subqueries
Pivoting rows to columns with CASE and MAX
Aggregation, UNION and pattern matching
