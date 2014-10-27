# 16 October 2014

## Background

Ralf sent an introductory email to the team with information on the Australian Electricity Market ([weblink](http://www.aemo.com.au/About-the-Industry/Energy-Markets/National-Electricity-Market)) as well as a link to the CVS files for the daily data (http://www.nemweb.com.au/REPORTS/CURRENT/Yesterdays_Bids_Reports/). 

Introduction to Energy Markets

•	The energy market is special in the sense that supply has to equate demand. If this is not the case, the hertz in the plug points would increase or decrease, which would burn our home appliances. 
•	Under this condition, the Australian electricity market has set up a System Operator which requests prices (and quantities for those prices) in a bid-type system. All the “Initial Bids” are submitted the previous day, giving supply curves for the next 24 hours in half hour slots. 

Therefore, a graph of the suppliers’ supply curve would be stepped like so:

 

Then the SO pick and mixes all the different supplies, trying to get the demanded quantity for the lowest prices.
And formulates the supply curve for the gird, then for a certain time, the SO predicts the quantity that will be demanded and sets how much it will demand from each supplier. 

 

However, after the first bid, the suppliers are allow to submit rebids, which are designed so that if a electricity supplier has a problem then they can change their quantity for the prices. 

Naturally, the SO will allow for “wiggle room” when deciding what is the quantity that will be demanded at a certain time. Lets say SO says that q* will be demanded. It will also have a set from q- to q+ which are the lower and upper bands of the possible quantity demanded. After q* though, the price rises substantially. 

 

Comments

•	There was a brief discussion on what the findings might entail. The main aim is to see what are the effects of this whole system, analyse the incentives and determine any phenomena from the data. 
•	We will be required to familiarise ourselves with the data. The data does not have explanations currently so we will be expected to do a bit of research on that. 
•	The following phenomena could be studied: 
o	As the amount demanded reached capacity the suppliers of electricity might be able to act as monopolists because, as the demand is inelastic, they will demand if they really need that amount of electricity and they do not have anyone to get it from. 
o	There seemed to be a lot of rebids happening on the area above p* and q* in the graph above. It is unsure what this means. 
o	The amount of rebids increased substantially as the go-live time approached. It could be that there is not incentive for them to fulfill the ‘contract’. 
o	The daily demand for electricity is easily found due to the amount of data available. 

Operations of the project

•	We will be working towards the common goal of analysing anything that the data can give us. We will work as much as we allow ourselves and get out of it as much as we put in. 
•	Python will be the main language that we will be using. It would be beneficial for us to download it along with the “Anaconda” plug in , which allows us to run it as we go. 
•	We will be using GitHub, where we can upload the initial code and work on it simultaneously. This is a smart online platform that will allow us to grab the same code, update it as we please and even tell us when there are conflicts (i.e. When two of us were working on the same part of the code at the same time and try to overwrite the initial code.)
o	Github account username and password to be circulated separately. 
o	We will need to familiarise ourselves with the software.
•	There is a lot of potential from this data, and we would theoretically be able to make a paper out of it. However, we need to make sure that we all input the same amount in order for it to be fair. 

Further Meetings
•	Next meeting to be scheduled wither next week or the week after that one. 
•	The location is not important and it is flexible, as well as timings. We might need to do a doodle to set this. 

Points of Action
•	Familiarise ourselves with the links provided as well as with GitHub.
•	Create a GitHub Account of our own and add this repository to your account.
o	/datasquad/AUSelec_bids
•	Agree on a date and time for our next meeting. 

End of Minutes. 


# 24th of October
* Spent most of the meeting familiarizing ourselves with github (Step by step instructions to be posted by Michael)
* Came up with the further action list: 1. Write code to download and extract CSV files. 2. Figure out how the rebids are classified. 3. Write code to remove the unnecessary rows in the file.