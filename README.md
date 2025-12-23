<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <title>Hotel Booking Analysis Using Python</title>
</head>
<body>

<h1>🏨 Hotel Booking Analysis Using Python</h1>

<p><em>Analyzing hotel booking data to identify factors influencing reservation cancellations and their impact on revenue.</em></p>

<hr>

<h2>📌 Table of Contents</h2>
<ul>
  <li><a href="#overview">Overview</a></li>
  <li><a href="#business-problem">Business Problem</a></li>
  <li><a href="#assumptions">Assumptions</a></li>
  <li><a href="#research-questions">Research Questions</a></li>
  <li><a href="#hypothesis">Hypothesis</a></li>
  <li><a href="#analysis-and-findings">Analysis and Findings</a></li>
  <li><a href="#suggestions">Suggestions</a></li>
  <li><a href="#tools-technologies">Tools &amp; Technologies</a></li>
  <li><a href="#how-to-run">How to Run the Project</a></li>
  <li><a href="#author">Author</a></li>
</ul>

<hr>

<h2 id="overview">Overview</h2>
<p>
This project analyzes hotel booking data for <strong>City Hotels</strong> and <strong>Resort Hotels</strong> to identify factors influencing <strong>reservation cancellations</strong> and their impact on revenue. Using Python, the analysis explores pricing, seasonality, booking channels, and customer behavior.
</p>
<p>
The dataset spans the years <strong>2015–2017</strong>. The goal is to provide <strong>actionable business insights</strong> to help hotels reduce cancellation rates and improve revenue efficiency.
</p>

<hr>

<h2 id="business-problem">Business Problem</h2>
<p>
City and Resort Hotels have high reservation cancellation rates, leading to reduced revenue and inefficient room utilization. Understanding the causes of cancellations helps improve profitability and operational planning.
</p>

<hr>

<h2 id="assumptions">Assumptions</h2>
<ul>
  <li>No unusual events between 2015 and 2017 significantly affected the dataset</li>
  <li>The data is suitable for analyzing hotel revenue strategies</li>
  <li>Hotels are not currently using the proposed recommendations</li>
  <li>Booking cancellations are the primary driver of revenue loss</li>
</ul>

<hr>

<h2 id="research-questions">Research Questions</h2>
<ul>
  <li>What factors influence hotel booking cancellations?</li>
  <li>How can hotels reduce reservation cancellations?</li>
  <li>How can data-driven insights support pricing decisions?</li>
</ul>

<hr>

<h2 id="hypothesis">Hypothesis</h2>
<ul>
  <li>Higher room prices result in higher cancellation rates</li>
  <li>Longer waiting times increase the likelihood of cancellations</li>
  <li>Most bookings are made through online travel agencies</li>
</ul>

<hr>

<h2 id="analysis-and-findings">Analysis and Findings</h2>

<h3 id="reservation-cancellation-rate">Reservation Cancellation Rate</h3>
<p>Approximately <strong>37%</strong> of reservations are canceled, significantly affecting hotel revenue.</p>

<h3 id="city-hotel-vs-resort-hotel-bookings">City Hotel vs Resort Hotel Bookings</h3>
<p>City Hotels receive more bookings than Resort Hotels, likely due to lower pricing.</p>

<h3 id="average-daily-rate-analysis">Average Daily Rate Analysis</h3>
<p>Resort Hotels generally have higher average daily rates, especially during weekends and holiday seasons.</p>

<h3 id="monthly-reservation-trends">Monthly Reservation Trends</h3>
<ul>
  <li>August shows the highest number of reservations and cancellations</li>
  <li>January has the highest cancellation rate</li>
</ul>

<h3 id="price-vs-cancellation">Price vs Cancellation</h3>
<p>An increase in room prices corresponds to a higher probability of booking cancellations.</p>

<h3 id="country-wise-cancellations">Country-wise Cancellations</h3>
<p>Portugal records the highest number of canceled reservations.</p>

<h3 id="booking-source-analysis">Booking Source Analysis</h3>
<ul>
  <li>46% of bookings originate from online travel agencies</li>
  <li>27% come from group bookings</li>
  <li>Only 4% are direct hotel bookings</li>
</ul>

<hr>

<h2 id="suggestions">Suggestions</h2>
<ul>
  <li>Adopt flexible and dynamic pricing strategies</li>
  <li>Offer promotional discounts during weekends and holidays</li>
  <li>Introduce marketing campaigns in January to reduce cancellations</li>
  <li>Improve service quality in high-cancellation regions</li>
</ul>

<hr>

<h2 id="tools-technologies">Tools &amp; Technologies</h2>
<ul>
  <li>Python</li>
  <li>Pandas</li>
  <li>NumPy</li>
  <li>Matplotlib / Seaborn</li>
  <li>Jupyter Notebook</li>
</ul>

<hr>

<h2 id="how-to-run">How to Run the Project</h2>
<ol>
  <li>Clone the repository:
    <pre>git clone https://github.com/your-username/hotel-booking-analysis-python.git</pre>
  </li>
  <li>Ensure <strong>hotel_bookings_2.xlsx</strong> is present in the root directory</li>
  <li>Open the Jupyter Notebook:
    <pre>jupyter notebook "Data Analysis (hotel booking).ipynb"</pre>
  </li>
</ol>

<hr>

<h2 id="author">Author</h2>
<p>
<strong>Sejal Pande</strong><br>
Master’s in Computer Science
</p>

</body>
</html>
