### User Story:<br>
As an investor, I want to be able to withdraw money from my portfolio so that I can spend my returns from investments.

---------------------------------------------------------------------------------------------------------

### Identifier:<br> 
UC2<br>
### Use Case Name:<br>
Investor Withdraw Money<br>
### Purpose/Goal:<br>
Allow an investor to withdraw money.<br>
### Version:<br>
1.0<br>
### Status:<br>
Pending<br>
### Perspective:<br>
System To-Be<br>
### Level:<br>
Detailed<br>
### Frequency:<br>
Daily<br>
### Duration:<br>
Minutes<br>

---------------------------------------------------------------------------------------------------------

### Description:<br>
The investor has a portfolio with some number of investments in it that are valued at some monetary price. This investor wishes to sell part of their portfolio and withdraw the returns as money. 

---------------------------------------------------------------------------------------------------------
### Pre-Conditions:<br>
1. Portfolio has some value to it.
2. Investor has a valid bank account attached. 
---------------------------------------------------------------------------------------------------------
### Basic Path:<br>
1. Investor A logs onto site.
2. Investor A views portfolio.
3. Investor A selects amount of money to withdraw.<br>
    This amount can be no greater than her total portfolio size and no less than $1000.
4. Investor A's investments are put in a sell queue based on Date since putting up the sell request and how long the contract has left (shorter = more important).
5. Another Investor B is selected to purchase these investments from Investor A.
6. The money from Investor B's purchase are forwarded to Investor A.
7. Investor A sees the money in her bank account in under 7 days time. 
---------------------------------------------------------------------------------------------------------
### Variations:<br>
1. There is no Investor B that is purchasing panels currently, so Investor A cannot sell currently and must wait till another investor is available. Investor A will still earn income from the investments she is trying to sell until another Investor is found to purchase them. 
2. Investor A opts to withdraw an invalid amount of money. Either it's a smaller number than the minimum withdraw amount, it is more than their total fund size, or they leave their portfolio with too small an amount of money. In this case, the investor will be denied and brought back to the selection screen with an error message.
3. The Investors portfolio has less than $1000 in it. In this case, she can only withdraw the whole amount.
---------------------------------------------------------------------------------------------------------
### Post-Conditions:<br>
1. Investor A's portfolio will not include the investments that she sold.
2. Investor A will have the value of the investments she sold in cash.
3. Investor B will now own and be able to manage the investments that Investor A sold. 
---------------------------------------------------------------------------------------------------------
### Open Issue(s):<br>
https://github.com/ryan-bradford/solar-investment/issues/19
---------------------------------------------------------------------------------------------------------
### [Activity Diagram](https://github.com/ryan-bradford/solar-investment/wiki/Activity-Diagram-%232)<br>
### [Wireframe](https://github.com/ryan-bradford/solar-investment/wiki/Wireframes-%232)<br>
### [Additional Information](https://github.com/ryan-bradford/solar-investment/wiki/Additional-Information-%232)