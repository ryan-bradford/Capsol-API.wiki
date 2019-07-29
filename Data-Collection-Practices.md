# Data Collection Practices

In order to improve our platform we collect anonymous data in a few parts of our system.  This article lays out where we collect this data and why we do so.

## Frontend Website

Our frontend utilizes Google Analytics to track which of our pages may be underperforming, so that we can tailor a better experience for our users. This data includes region, page speed, dropoff rate, and the other built in collection metrics from GA. 

## Backend Services

In our backend, we use custom metric collection tools like Datadog to monitor the reliability and performance of our system. Beyond those metrics, we store data in a data warehouse to generate better estimates for savings for our users. The data collected, also anonymized, contains investor money in, investor money returned, homeowner money in, solar panels purchased, and environmental impact. This data is utilized in dashboards and reports that are generated in Mode Analytics.

## Business Analytics

We are also going to be tracking installation times, delivery times, and overall happiness from homeowners to understand how we can improve our business. <br>
For example in UC3, employee checklists will be used to monitor their effectiveness as well as customer check boxes to validate solar panel partner effectiveness.

## A/B Testing

Using the data we have collected above, we will be able to fine tune the website to certain user segments. We will be able to change things like layout, color scheme, font size, images, and other such things and send different versions to different users to monitor performance and choose which version preformed best. 

## Future improvements

In the future, we are planning to use the data stored in our data warehouse to generate a machine learning model that can give more accurate estimates for returns for our investors.