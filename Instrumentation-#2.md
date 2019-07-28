Whether or not investors are holding onto their investments is a very important statistic for us to keep track of. For this reason, the process of selling will be heavily instrumented. Every API endpoint related to investment exchange will record the following information to a log:
1. User ID
2. Endpoint
3. JSON Body

Furthermore, because we want to discourage selling, we are going to implement an A/B Test system on our frontend website. This means that we will show different iterations of the website to different users and test which preforms the best. To determine which records the best, on the selling investment page we are going to need to record:
1. Time spent
2. Buttons clicked
3. Navigation from (if available)
4. Navigation to (if available)
