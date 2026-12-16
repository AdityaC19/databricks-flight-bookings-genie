# Flight Booking Analytics with Databricks SQL & Genie

![Databricks SQL, SQL Warehouse, Genie, Star Schema](assets/stack.svg)

How does booking value vary by airport, and how does the picture change when grouped by passenger nationality? A **flight booking star schema** supports both scheduled SQL reports and natural-language questions in Databricks Genie.

## Highlights

| Feature | What it does |
| --- | --- |
| ✈️ **Booking model** | Each row in `fact_bookings` represents one booking. Passenger and airport keys connect it to descriptive attributes. |
| 📅 **Reusable queries** | Date and airport parameters let the same SQL report cover different periods and locations. |
| ⏱️ **Query profiling** | The query profile shows where a statement spends time scanning data, joining tables, and aggregating results. |
| 💬 **Genie** | A Genie space uses the booking model to answer questions in plain language. The generated SQL makes the joins and filters visible. |

## Inside the warehouse

![Passenger and airport dimensions join to a booking fact table, which supports SQL reports and Genie through the SQL warehouse.](assets/architecture.svg)

## Measures and geography

**Booking volume** counts booking IDs, **total booking value** sums `amount`, and **average booking value** divides that total by the number of bookings.

Airport country and passenger nationality describe different things. The airport dimension locates the booking by airport, while the passenger dimension groups bookings by traveler nationality. The model keeps these filters separate in both SQL and Genie.

## References

[▶ Databricks SQL Warehouse with AI Chatbot](https://youtu.be/BHfzkuBEiwI) · Ansh Lamba &nbsp;·&nbsp; [Booking model CSVs](https://github.com/anshlambagit/AnshLambaYoutube/tree/main/DatabricksSQLWarehouse)  
[Parameters · 44:21](https://youtu.be/BHfzkuBEiwI?t=2661) &nbsp;·&nbsp; [Dimensional model · 1:16:19](https://youtu.be/BHfzkuBEiwI?t=4579) &nbsp;·&nbsp; [AI chatbot · 2:55:48](https://youtu.be/BHfzkuBEiwI?t=10548)
