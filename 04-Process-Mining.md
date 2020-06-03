## Disco

To process the log data in the process mining application Disco, it needs to be extracted from the API and transformed into the right format. This is done in the following Integromat scenario.

![](https://github.com/DigiBP/DigiBP_VacherinFribourgeois/blob/master/documentation/pictures/5%20getlogfile.PNG?raw=true)

Through process mining with Disco, it is easy to spot where the process has further improvement potential. Below we list a few interesting points which became clear.

<img src="https://github.com/DigiBP/DigiBP_VacherinFribourgeois/blob/master/documentation/pictures/ProcessMining_Disco1.png?raw=true" style="zoom: 80%;" />

In 7 out of total 11 cases, a new supplier had to be identified. The company would therefore be well advised to define additional “preferred suppliers” for component categories which currently lack a preferred supplier.

![](https://github.com/DigiBP/DigiBP_VacherinFribourgeois/blob/master/documentation/pictures/ProcessMining_Disco2.png?raw=true)

User tasks take obviously longer to be processed than automated tasks, the user task which takes the longest, should be a candidate for further automation. Wang Lihong claimed 10 user tasks whereas Laurin Schmid claimed 8 user tasks. It can be said that Laurin Schmid is considerably faster to finish the user tasks than Wang Lihong.

## Power BI

Power BI accesses the process log via API from Camunda.

With power BI, the strategic purchaser can gain insight into the microservice process which handles the supplier responses received.

![](https://github.com/DigiBP/DigiBP_VacherinFribourgeois/blob/master/documentation/pictures/Power%20BI%20microservice.PNG?raw=true)

On the left side, he sees the flow of the process and how many instances went which way. As the process is fully automated and goes through immediately, we do not bother about the duration of the individual tasks, although they could be seen as well.

On the right side, he can check how many offers he receives each day and below how many of them, in percentage,
the system automatically rejects due to a lack of industry experience.