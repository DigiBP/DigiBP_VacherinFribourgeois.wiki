This documentation describes the digitalization of the supplier selection process of the fictional "Sailing Ship Company". Below the as-is supplier selection process can be seen.

![](https://raw.githubusercontent.com/DigiBP/DigiBP_VacherinFribourgeois/79a97cec5bead50bf80db247e18f1ce9683b97e8/documentation/pictures/Supplier%20selection%20as-is_200326.svg)

One can see that nearly all tasks are user tasks, hence a person is involved in each step.

When digitalizing the process our goal was to automate process steps and reduce user and manual tasks to the minimum. When deciding about ways to do this, we focused on using all the required technologies but also on keeping a pragmatic approach while implement things as realistically as possible. This was sometimes challenging. To not blow up the scope, we excluded the proof-of concept phase in the to-be process.

The final to-be process looks as following:

![](https://raw.githubusercontent.com/DigiBP/DigiBP_VacherinFribourgeois/f9fdd23439cee49da05be3f62ebc365375c7e332/documentation/pictures/Supplier%20selection%20to-be_200528.svg)

The process is split into 2 parts because the second process is is executed for each supplier response, while the first part is only executed once per purchasing request. Additionally, this approach represents the microservices approach, which allows processes to be reused in other processes. 

For an overview, the image below shows all Integromat scenarios which we used in the process:

![](https://github.com/DigiBP/DigiBP_VacherinFribourgeois/blob/master/documentation/pictures/Integromat%20Overview.png?raw=true)
