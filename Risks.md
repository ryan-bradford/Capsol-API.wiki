The API/Marketplace for investments generally has a lot of risk involved:

1. A bug in the code could cost an investor thousands of dollars and risk the company a lawsuit.
2. If the API is too slow, an investor could re-querry causing unexpected results. 
3. If the investor <-> investment pairing algorithm is poorly made, one could imagine investors sitting around waiting for their deposit for a long time or an investor's money going unused. 

To mitigate these risks, instrumentation and backups are very important. We need to record every action a user takes to be able to recreate their portfolio if something goes awry. The backups will also give us consistent places to refer to in the case of failure. 