# RETAIL-SALES-ANALYSIS-PROJECT

-- SQL RETAIL SALES ANALYSIS PROJECT - P1

CREATE DATABASE SQL_PROJECT_P1

use SQL_PROJECT_P1

select *
from dbo.Retail

-- count to check the record
select count(*) as count_rec
from dbo.Retail

-- check null
select *
from dbo.Retail
where transactions_id is null
or sale_date is null or sale_time is null 
or customer_id is null or gender is null
or age is null or category is null
or quantiy is null or price_per_unit is null 
or cogs is null or total_sale is null;

-- delete the row where there is no purchase
delete 
from dbo.Retail
where total_sale is null

-- check again for age 

select *
from dbo.Retail
where transactions_id is null
or sale_date is null or sale_time is null 
or customer_id is null or gender is null
or age is null or category is null
or quantiy is null or price_per_unit is null 
or cogs is null or total_sale is null;

--now for age we will make blank (for checking)
select coalesce(age, ' ') as age_clean
from dbo.Retail

                                                        --- My Analysis & Findings---
select count(coalesce(age, ' '))
from dbo.Retail

select avg(age) as non_filter, avg(coalesce(age, ' ')) as filter_
from dbo.Retail

-- how many sales we have
select count (*)
from dbo.Retail

-- how many customer we have 155 customer
select distinct customer_id
from dbo.Retail
order by customer_id

--how many customer we have 155 customer
select count(distinct customer_id)
from dbo.Retail

-- total sales
select sum(total_sale) as total_sales_fldg
from dbo.Retail

-- category check
select distinct category
from dbo.Retail

-- check total sales done by each category
select category, sum(total_sale) as sales_by_category
from dbo.Retail
group by category

-- Q.1 Write a SQL query to retrieve all columns for sales made on '2022-11-05
select *
from dbo.Retail
where sale_date = '2022-11-05';

-- Q.2 Write a SQL query to retrieve all transactions where the category is 'Clothing' and the quantity sold 
--is more than 4 in the month of Nov-2022
select *
from dbo.Retail
where category= 'clothing' and quantiy>= 4  AND sale_date >= '2022-11-01'
                                            AND sale_date < '2022-12-01';


-- Q.3 Write a SQL query to calculate the total sales (total_sale) for each category.
select category, sum(total_sale) as sales_by_category
from dbo.Retail
group by category

-- Q.4 Write a SQL query to find the average age of customers who purchased items from the 'Beauty' category.
select avg(coalesce(age, ' ')) as avg_age_forbeauty
from dbo.Retail
where category = 'beauty';

-- Q.5 Write a SQL query to find all transactions where the total_sale is greater than 1000.
select *
from dbo.Retail
where total_sale>1000;

-- Q.6 Write a SQL query to find the total number of transactions (transaction_id) made by each gender in each category.
select  gender, category, count(*) as sum_of_count
from dbo.Retail
group by gender, category

-- Q.7 Write a SQL query to calculate the average sale for each month. Find out best selling month in each year
select year(sale_date) as yearwise,MONTH(sale_date) as monthwise,avg(total_sale) as avg_sale, sum(total_sale) as total_sale, rank () over(order by sum(total_sale) desc) as ranking
from dbo.Retail
group by year(sale_date), MONTH(sale_date)


-- Q.8 Write a SQL query to find the top 5 customers based on the highest total sales 
select top 5
         customer_id, sum(total_sale) as total_sales
from dbo.Retail
group by customer_id
order by  sum(total_sale) desc

-- Q.9 Write a SQL query to find the number of unique customers who purchased items from each category.
       Select Category, count(distinct(caustomer_id) as count_unique_cust
       from dbo.Retail
       group by category

-- Q.10 Write a SQL query to create each shift and number of orders (Example Morning <=12, Afternoon Between 12 & 17, Evening >17)
        WITH Shift_count
        AS
        (
        --this we get the details but we dont have count so we will use CTE
        select *,
        case 
             when extract(hour from sale_time)>12 then 'Morning'
             when extract(hour from sale_time) between 12 and 17 then 'Afternoon'
             else 'Evening'  as shift_details
        from dbo.Retails )
        select *
        from Shift_count
        group by Shift_details






