Because selling investments is a very complicated process, we want to display it as simple as possible for the user. 

## Layout

* The page will show the users total portfolio value
* The page will also have a selector for how much the investor wishes to cash out
* The page should also give some information about potential returns lost because of cashing out

## Functional

* Whether or not investors are holding onto their investments is a very important statistic for us to keep track of. For this reason, the process of selling will be heavily instrumented. Every API endpoint related to investment exchange will record the query information to a log. 
* Furthermore, because we want to discourage selling, we are going to implement an A/B Test system on our frontend website. This means that we will show different iterations of the website to different users and test which preforms the best.