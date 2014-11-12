Hi Karolis,

Thank you for your enquiry.

I sent  your query to one of our subject experts and the response is:

1.The Maxavail column, as correctly pointed out, provides the maximum total availability for generators. This value takes precedence over the Bandavail columns, that is, Bandavail would be capped to the Maxavail. The different Bandavails would be accumulated from the lowest-priced to the highest-priced until the Maxavail was reached.       Some bid validation information is available from (http://www.aemo.com.au/About-the-Industry/Information-   Systems/~/media/Files/Other/energy%20market%20information%20systems/Participant%20Input%20Interface%20EnergyMNSPFCAS%20Bid%20File%20Submission.ashx)
The MMS Data Model provides a brief description of MAXAVAIL, available from (http://www.aemo.com.au/AEMO%20Home/About%20the%20Industry/Information%20Systems/Data%20Interchange#MMSData Model)
 

2. Bid submission information is also available from the same document mentioned above (http://www.aemo.com.au/About-the-Industry/Information-Systems/~/media/Files/Other/energy%20market%20information%20systems/Participant%20Input%20Interface%20EnergyMNSPFCAS%20Bid%20File%20Submission.ashx). Bids can be submitted prior to the trading day, which starts from 0400 hrs each day. Changes to bid prices for the next trading day has to be submitted prior to 12:30 hrs on the day prior before the trading day. Currently, bid prices for a trading day is fixed whereas bid MW availability can be changed throughout the trading day.
 
3.Units with the name starting with RT_ * are reserve trader units. Information about these units are available from (http://www.aemo.com.au/Electricity/Market-Operations/Reserve-Management)
 

4.AEMO publishes the registration and exemption list available from(http://www.aemo.com.au/About-the-Industry/Registration/Current-Registration-and-Exemption-lists).  This list provides information regarding the fuel type, region, DUID and other useful information.

 

5. Please see > http://www.nemweb.com.au/REPORTS/CURRENT/Yesterdays_Bids_Reports/

 

Hope this helps you.

Kind Regards

Olga Murphy

AEMO Information & Support Hub 

 

 

 
Call No: 190554
Logged Date: 10/11/2014 06:15:40
Customer: Karolis Petruskevicius
Telephone:
Organization: General Public
Forwarded At: 12/11/2014 10:38:36
Type: Market Operations & Performan/Electricity/Generation
Description
Sorry for a late e-mail. My group and I just want to come up with all the questions before we sent you the e-mail.
Here is the list of things we weren’t quite sure about:
1. The MAXAVAIL column in yesterday bids file confuse us. Do you know where we could find some more information on that? The short descriptions that you told me to look at before just gave a brief introduction but then when we actually looked at the data it didn’t make much sense. From the notes it said that MAXAVAIL is the maximum total availability for the generator, but then when we added all the ENABLEMENTMAX columns for each generators sometimes the same row MAXAVAIL column was lower than the sum of enablements.
2. Is there any source where we could read a bit more about the submission of the bids? Some of the bids seemed to be submitted quite a bit earlier than a day before the dispatch? Is that possible, when is the exact deadline for the generators to submit their bids for the following day’s dispatch?
3. Some of the energy bids had the generator name as RT_(something) and some of these bids seemed to be submitted in 2006. Is that an error in the data or “RT” identifiers are not actual generators ?
4. Do you publish additional information on generators that are in use. Things like fuel type, region they’re based in together with their DUID? This would make our analysis a lot easier.
5. We were only able to find information on the submitted bids up to and including 13th of November 2013. Is there any way we could access earlier bids or is this the absolute maximum information AEMO provides?
Thank you very much for all the help!!!


Comments: