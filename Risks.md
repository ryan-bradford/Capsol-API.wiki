# Technical Risks

The API/Marketplace for investments generally has a lot of risk involved:

1. A bug in the code could cost an investor thousands of dollars and risk the company a lawsuit.
2. If the API is too slow, an investor could re-query causing unexpected results. 
3. If the investor <-> investment pairing algorithm is poorly made, one could imagine investors sitting around waiting for their deposit for a long time or an investor's money going unused. 
4. Due to the transactional nature of this, ensuring order of operations with the finances is of the utmost importance

To mitigate these risks, instrumentation and backups are very important. We need to record every action a user takes to be able to recreate their portfolio if something goes awry. The backups will also give us consistent places to refer to in the case of failure. We are going to utilize DynamoDB which is going to help manage concurrent transactions for us. 

# Business Risks

Getting critical mass for both investors and homeowners is going to be difficult, and we take on a lot of risk until we have capital flowing through our system. This can be mitigated in one of two ways; funding or bootstrapping. If we wanted to lower the risk of the system we could approach venture capital funds to get seed funding which will give us enough runway to reach critical mass, raising more rounds as we begin to have revenue but before we are cash flow positive. Bootstrapping is a more difficult option, however, it allows us to focus more on a revenue model earlier on in the business. Bootstrapping involves us putting our own money in to the company to fund it. This allows us to not have to deal with the potential issues that come with taking money from investors, however, it also means that almost all of the initial risk is on us.

The benefits of being backed by venture capital funds vastly outweighs the cost, as it opens us up to wider network of investors for the business itself. The VCs backing our company will be able to provide us with resources to build out the business, and connections to ensure its longevity.