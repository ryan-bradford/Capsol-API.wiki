User Story: As an investor, I want to be able to withdraw money from my portfolio so that I can spend my returns from investments. 

Narratives: 

---------------------------------------------------------------------------------------------------------

Identifier: UC2<br>
Use Case Name: Investor Withdraw Money<br>
Purpose/Goal: Allow an investor to withdraw money.<br>
Version: 1.0<br>
Status: Pending<br>
Perspective: System To-Be<br>
Level: Detailed<br>
Frequency: Daily<br>
Duration: Minutes<br>

---------------------------------------------------------------------------------------------------------

Description: The investor has a portfolio with some number of investments in it that are valued at some monetary price. This investor wishes to sell part of portfolio and withdraw the returns as money. 

---------------------------------------------------------------------------------------------------------
Pre-Conditions:
1. Portfolio has some value to it.
2. Investor has a valid bank account attached. 
---------------------------------------------------------------------------------------------------------
Basic Path:
1. Investor A logs onto site.
2. Investor A views portfolio.
3. Investor A selects amount of money to withdraw.
4. Another Investor B is selected to purchase these investments from Investor A.
5. The money from Investor B's purchase are forwarded to Investor A.
6. Investor A sees the money in her bank account in under 7 days time. 
---------------------------------------------------------------------------------------------------------
Variations:

1. There is no Investor B that is purchasing panels currently, so Investor A cannot sell currently and must wait till another investor is available. Investor A will still earn income from the investments she is trying to sell until another Investor is found to purchase them. 
2. Investor A opts to withdraw an invalid amount of money. Either it's a smaller number than the minimum withdraw amount, it is more than their total fund size, or they leave their portfolio with too small an amount of money. In this case, the investor will be denied and brought back to the selection screen with an error message.
---------------------------------------------------------------------------------------------------------
Post-Conditions:
1. Investor A's portfolio will not include the investments that she sold.
2. Investor A will have the value of the investments she sold in cash.
3. Investor B will now own and be able to manage the investments that Investor A sold. 
---------------------------------------------------------------------------------------------------------
Activity Diagram:
---------------------------------------------------------------------------------------------------------
Class Diagram:
---------------------------------------------------------------------------------------------------------
State Diagram:
---------------------------------------------------------------------------------------------------------
Wireframes:
---------------------------------------------------------------------------------------------------------
Open Issue(s):
https://github.com/ryan-bradford/solar-investment/issues/19