# MySQL-Assessment
Data Cleaning / Data Transformation/ Data Exploration and Analysis 
# Data Cleaning    

*Handling Missing Values and Outliers:**

➢ Impute mean for the following columns, and round off to the nearest integer if required: WarehouseToHome, HourSpendOnApp, OrderAmountHikeFromlastYear, DaySinceLastOrder.

**update customer_churn
set WarehouseToHome = (select mean_value from (select round(avg(WarehouseToHome)) as mean_value from customer_churn ) as temp)
where WarehouseToHome is null;**

**update customer_churn 
set HourSpendOnApp = (select mean_value from ( select round(avg(HourSpendOnApp)) as mean_value from customer_churn ) as temp )
where HourSpendOnApp is null;**

**update customer_churn
set OrderAmountHikeFromlastYear = (select mean_value from ( select round(avg(OrderAmountHikeFromlastYear)) as mean_value 
from customer_churn ) as temp )
where OrderAmountHikeFromlastYear is null;**

**update customer_churn
set DaySinceLastOrder = (select mean_value from ( select round(avg(DaySinceLastOrder)) as mean_value from customer_churn ) as temp)
where DaySinceLastOrder is null;**

➢ Impute mode for the following columns: Tenure, CouponUsed, OrderCount.

**update customer_churn
set Tenure = ( select mode_value from (select Tenure as mode_value from customer_churn where Tenure is not null 
group by Tenure order by count(*) desc, Tenure asc  limit 1 ) as temp)
where Tenure is null;**

**update customer_churn
set CouponUsed = ( select mode_value from (select CouponUsed as mode_value from customer_churn where CouponUsed is not null 
group by CouponUsed order by count(*) desc, CouponUsed asc  limit 1 ) as temp)
where CouponUsed is null;**

**update customer_churn
set OrderCount = ( select mode_value from (select OrderCount as mode_value from customer_churn where OrderCount is not null 
group by OrderCount order by count(*) desc, OrderCount asc  limit 1 ) as temp)
where OrderCount is null;**

➢ Handle outliers in the 'WarehouseToHome' column by deleting rows where the values are greater than 100.

**delete from customer_churn
where WarehouseToHome > 100;**

*Dealing with Inconsistencies**

➢ Replace occurrences of “Phone” in the 'PreferredLoginDevice' column and “Mobile” in the 'PreferedOrderCat' column with “Mobile Phone” to ensure uniformity.

**update customer_churn
set PreferredLoginDevice = 'Mobile Phone'
where PreferredLoginDevice = 'Phone';**

**update customer_churn
set PreferedOrderCat = 'Mobile Phone'
where PreferedOrderCat = 'Mobile';**
➢ Standardize payment mode values: Replace "COD" with "Cash on Delivery" and "CC" with "Credit Card" in the PreferredPaymentMode column.

**update customer_churn
set PreferredPaymentMode = 'Cash on Delivery'
where PreferredPaymentMode = 'COD';**

**update customer_churn
set PreferredPaymentMode = 'Credit Card'
where PreferredPaymentMode = 'CC';**

# Data Transformation

*Column Renaming:**

➢ Rename the column "PreferedOrderCat" to "PreferredOrderCat".

**alter table customer_churn
change column PreferedOrderCat 
PreferredOrderCat VARCHAR(50);**

➢ Rename the column "HourSpendOnApp" to "HoursSpentOnApp".

**alter table customer_churn
change column HourSpendOnApp HoursSpentOnApp int;**

*Creating New Columns**

➢ Create a new column named ‘ComplaintReceived’ with values "Yes" if the corresponding value in the ‘Complain’ is 1, and "No" otherwise.

**alter table customer_churn
add column ComplaintReceived VARCHAR(3);**

**update customer_churn set ComplaintReceived = case when Complain = 1 then 'Yes' else 'No' 
end;**

➢ Create a new column named 'ChurnStatus'. Set its value to “Churned” if the corresponding value in the 'Churn' column is 1, else assign “Active”.

**alter table customer_churn
add column ChurnStatus VARCHAR(10);**

**update customer_churn
set ChurnStatus = case when Churn = 1 then 'Churned' else 'Active'
end;**

*Column Dropping**

➢ Drop the columns "Churn" and "Complain" from the table.

**alter table customer_churn
drop column Churn,
drop column Complain;**

# Data Exploration and Analysis:

➢ Retrieve the count of churned and active customers from the dataset.

**select ChurnStatus, COUNT(*) as CustomerCount
from customer_churn
group by ChurnStatus;**

➢ Display the average tenure and total cashback amount of customers who churned.

**select avg(Tenure) as AverageTenure, sum(CashbackAmount) as TotalCashback
from customer_churn where ChurnStatus = 'Churned';**

➢ Determine the percentage of churned customers who complained.

**select (count(case when ComplaintReceived = 'Yes' then 1 end) * 100.0
    / count(*)) as ComplaintPercentage
from customer_churn where ChurnStatus = 'Churned';**

➢ Identify the city tier with the highest number of churned customers whose preferred order category is Laptop & Accessory.

**select CityTier, count(*) as CustomerCount
from customer_churn
where ChurnStatus = 'Churned'
and PreferredOrderCat = 'Laptop & Accessory'
group by CityTier
order by CustomerCount desc
limit 1;**

➢ Identify the most preferred payment mode among active customers.

**select PreferredPaymentMode, count(*) as CustomerCount
from customer_churn
where ChurnStatus = 'Active'
group by PreferredPaymentMode
order by CustomerCount desc
limit 1;**

➢ Calculate the total order amount hike from last year for customers who are single and prefer mobile phones for ordering.

**select sum(OrderAmountHikeFromlastYear) as TotalOrderAmountHike
from customer_churn
where MaritalStatus = 'Single'
and PreferredOrderCat = 'Mobile Phone';**

➢ Find the average number of devices registered among customers who used UPI as their preferred payment mode.

**select avg(NumberOfDeviceRegistered) as AvgDevices
from customer_churn
where PreferredPaymentMode = 'UPI';**

➢ Determine the city tier with the highest number of customers.

**select citytier, count(*) as customercount
from customer_churn
group by CityTier
order by CustomerCount desc
limit 1;**

➢ Identify the gender that utilized the highest number of coupons.

**select gender, sum(couponused) as totalcoupons
from customer_churn
group by gender
order by totalcoupons desc
limit 1;**

➢ List the number of customers and the maximum hours spent on the app in each preferred order category.

**select PreferredOrderCat, count(*) AS CustomerCount,
    max(HoursSpentOnApp) as MaximumAppHours
from customer_churn
group by PreferredOrderCat;**

➢ Calculate the total order count for customers who prefer using credit cards and have the maximum satisfaction score.

**select sum(OrderCount) as TotalOrderCount
from customer_churn
where PreferredPaymentMode = 'Credit Card'
and SatisfactionScore = (select max(SatisfactionScore) from customer_churn);**

➢ What is the average satisfaction score of customers who have complained?

**select avg(SatisfactionScore) as AverageSatisfaction
from customer_churn
where ComplaintReceived = 'Yes';**

➢ List the preferred order category among customers who used more than 5 coupons.

**select distinct PreferredOrderCat
from customer_churn
where CouponUsed > 5;**
➢ List the top 3 preferred order categories with the highest average cashback amount.

**select PreferredOrderCat, avg(CashbackAmount) as AverageCashback 
from customer_churn
group by PreferredOrderCat
order by AverageCashback desc
limit 3;**

➢ Find the preferred payment modes of customers whose average tenure is 10 months and have placed more than 500 orders.

**select PreferredPaymentMode
from customer_churn
group by PreferredPaymentMode
having round(avg(Tenure)) = 10
and sum(OrderCount) > 500;**

➢ Categorize customers based on their distance from the warehouse to home such as 'Very Close Distance' for distances <=5km, 'Close Distance' for <=10km, 'Moderate Distance' for <=15km, and 'Far Distance' for >15km. Then, display the churn status breakdown for each distance category.

**select case
when WarehouseToHome <= 5 then 'Very Close Distance'
when WarehouseToHome <= 10 then 'Close Distance'
when WarehouseToHome <= 15 then 'Moderate Distance'
else 'Far Distance'
end as DistanceCategory, ChurnStatus, count(*) as CustomerCount
from customer_churn
group by DistanceCategory, ChurnStatus
order by DistanceCategory, ChurnStatus;**


➢ List the customer’s order details who are married, live in City Tier-1, and their order counts are more than the average number of orders placed by all customers.

**select * from customer_churn
where MaritalStatus = 'Married'
and CityTier = 1
and OrderCount > (select avg(OrderCount) from customer_churn);**

➢ a) Create a ‘customer_returns’ table in the ‘ecomm’ database and insert the following data:

**create table customer_returns (ReturnID int primary key,
CustomerID int,
ReturnDate date,
RefundAmount int);**

**insert into customer_returns
(ReturnID, CustomerID, ReturnDate, RefundAmount)
values
(1001, 50022, '2023-01-01', 2130),
(1002, 50316, '2023-01-23', 2000),
(1003, 51099, '2023-02-14', 2290),
(1004, 52321, '2023-03-08', 2510),
(1005, 52928, '2023-03-20', 3000),
(1006, 53749, '2023-04-17', 1740),
(1007, 54206, '2023-04-21', 3250),
(1008, 54838, '2023-04-30', 1990);**

b) Display the return details along with the customer details of those who have churned and have made complaints.

**select * from customer_returns
inner join customer_churn on customer_returns.CustomerID = customer_churn.CustomerID
where customer_churn.ChurnStatus = 'Churned'
and customer_churn.ComplaintReceived = 'Yes';**



