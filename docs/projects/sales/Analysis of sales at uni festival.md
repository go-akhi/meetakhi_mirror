I and some friends put up a stall to sell okonomiyakis at the uni festival held over the weekend. I made quite a lot of okonomiyakis on the first day and realised that between the cashier, the server, the pantry manager and the chef, a lof of the orders were getting messed up so I made a simple web app to keep us all on the same page.

## The Solution

I made a simple web app with two screens, one an order placing screen, that the cashier would use to place the order, and the other, an open orders screen, that shows the orders that have not been fulfilled yet which can be used by the pantry manager, server and the chef to confirm the orders that were queued and being prepared matched the customers demands. The full flutter app with the built web app and instructions to host it on your own system will be made available free of charge on request, with a CC-BY-SA 4.0 license.

## Analysis

Here is an analysis from the data the app collected. 

### Challenges

1. Incomplete data   
    The app was built after the need was felt on the first day and adoption had to wait till the second half of the second day. All insights are based on what effectively is a quarter of the entire picture and some key data for exptrapolating trends like customers visiting the stall at any time of day is missing for three quarters of the fest. 
2. Inaccurate data because of misinput  
    Though the app was adapted without hesitation because it was made by a friend and received well, there was no user training which led to misinputs at the start, but the app was designed to be as simple as possible so onboarding was not as difficult and everyone got used to it within minutes. 

### Insights

All images are from a presentation I did for stakeholders after the fest. 

#### Customers vs Time
![A Graph showing the number of customers vs time](image.png)
This graph shows the total number of customers that visited the stall vs time, the data is cumulative and clearly shows a relatively off-time at around 5 PM and a sharp spike after 6 PM, which corelates with us dropping the price as we were about to close at 7 PM. The initial flatline was a result of me trying to convince everyone that the app would actually help us manage things more effectively. 

#### Orders vs Time
![A graph showing the number of okonomiyakis ordered vs time](image-1.png)
The graph closely follows the previous one, except for a spike at around after 5 PM, suggesting most of the orders made at that time were single cusomers ordering multiple okonomiyakis. This is in line with our expectations that since most people have dinner at around 6 PM, and people will be tired visiting all the different things to be seen, most people will likely have an early dinner. 

#### Average sales per customer vs time
![A bar graph showing average hourly revenue](image-2.png)
This graph shows our average hourly revenue and is in line with our expectations as multiple okonomiyaki orders per customer were likely to peak at around 5-6 PM. And even though the volume went up drastically after 6 PM, we did not earn much per customer out of the clearance sale.

#### 43% of customers did not add additional toppings
This is not ideal as having a topping yielded very high ROI for us. Perhaps, it was because the base okonomiyaki was priced at ￥300　while one topping was at ￥400, with every additional topping at ￥50 more. The delta from the customer's persective between 0 and 1 topping was much higher than that for going from 1 to 2 topppings. It felt easier to just buy the plain okonomiyaki. 

#### No orders wasted
We went from having, on an average, getting 2 orders wrong every hour and the order being thrown away, to actually having 0 wasted orders after this solution was implemented.

## Learnings

### Discounts only increase volume
The discounts we had for our clearance sale increased our volume drastically but the average sale per customer did not go up. Of course, clearance was a big deal for us, but if we had started the discounts, even a small discount rate, at the expected spike in volume at around 5-6 PM, we could have benefitted from the smaller margins being compensated by the higher volume and bumped up our sales even more, we might not even have needed to hold the clearance sale.

### Proper planning
Having no prior experience in dining, nobody foresaw the confusion that would arise in the stall and the materials that would be wasted. The app should have been made earlier and insights from the first day should have been implemented on the second day. 