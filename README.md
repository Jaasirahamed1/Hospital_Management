# MYsql code for Hospital Managment Analysis
# impoer csv file into Mysql
create database hospital;

use hospital;

select * from hospital_management_10k_records;

create table employee (id int, name varchar(100));
drop table employee;

RENAME TABLE hospital TO hospital_data;

-- 1️ Total Patients
SELECT COUNT(Patient_ID) AS Total_Patients
FROM hospital_data;

-- 2️ Total Revenue
SELECT SUM(Total_Bill) AS Total_Revenue
FROM hospital_data;

-- 3️ Average Stay Duration
SELECT AVG(DATEDIFF(Discharge_Date, Admission_Date)) AS Avg_Stay_Days
FROM hospital_data;

-- 4️ Patients by Gender
SELECT Gender, COUNT(*) AS Patient_Count
FROM hospital_data
GROUP BY Gender;

-- 5️ Top 5 Departments by Revenue
SELECT Department, SUM(Total_Bill) AS Revenue
FROM hospital_data
GROUP BY Department
ORDER BY Revenue DESC
LIMIT 5;

-- 6️ Monthly Revenue Trend
SELECT 
    DATE_FORMAT(Admission_Date, '%Y-%m') AS Month,
    SUM(Total_Bill) AS Monthly_Revenue
FROM hospital_data
GROUP BY Month
ORDER BY Month;

-- 7️ Most Common Diseases
SELECT Diagnosis, COUNT(*) AS Case_Count
FROM hospital_data
GROUP BY Diagnosis
ORDER BY Case_Count DESC
LIMIT 5;

-- 8️ Average Bill by Department
SELECT Department, ROUND(AVG(Total_Bill), 2) AS Avg_Bill
FROM hospital_data
GROUP BY Department
ORDER BY Avg_Bill DESC;

-- 9️ Patient Count by Doctor
SELECT Doctor_Name, COUNT(*) AS Total_Patients
FROM hospital_data
GROUP BY Doctor_Name
ORDER BY Total_Patients DESC;

