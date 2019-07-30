User Story: As an investor, I want to get information on the predicted returns on my investment.

---------------------------------------------------------------------------------------------------------

Identifier: UC1<br>
Use Case Name: Investor Gets Information on Estimated Returns<br>
Purpose/Goal: Allow an investor to view the estimated returns of their potential investment.<br>
Version: 1.0<br>
Status: Pending<br>
Perspective: System To-Be<br>
Level: Detailed<br>
Frequency: Daily<br>
Duration: Minutes<br>

---------------------------------------------------------------------------------------------------------

Description: 

A potential investor has capital that they are able to invest in the company. This investor wishes to know what the potential return on their investment is expected to be. 

---------------------------------------------------------------------------------------------------------
Basic Path:
1. Investor goes onto site.
2. Investor goes to investment calculator page.
3. Investor inputs amount of money they are willing to invest. Amount is between 1k-1M USD.
4. Investor sees an estimated return on their investment. The estimate is returned from the Google Sunroof API.
5. Investor sees the potential environmental impact of their investment. This is displayed as a year over year growth chart.
---------------------------------------------------------------------------------------------------------
Variations:

1. There is no data on the estimated return on their investment, the company returns estimate of 4% ROI.
---------------------------------------------------------------------------------------------------------
Post-Conditions:
1. Investor A will know the potential earnings from their investment.
2. Investor A will know the potential environmental impact of their investment.
3. Investor A can contact a sales rep directly from the page. 
---------------------------------------------------------------------------------------------------------
Open Issue(s):
https://github.com/ryan-bradford/solar-investment/issues/7