# Welcome to the AUSelec_bids wiki!

Here are the data:

http://www.nemweb.com.au/REPORTS/CURRENT/Yesterdays_Bids_Reports/
here are the monthly archives
http://www.nemweb.com.au/REPORTS/ARCHIVE/Yesterdays_Bids_Reports/

Notes to AEMO files with Generator bids

Col 1<br>
C - indicates new Table Section (1st section price bands, 2nd section quantities)<br>
D - data<br>
I - End of File<br>
<br>
COLUMN notes for Section 1 - Price Bands<br>
<br>
Col 4 - AEMO<br>
Col 5 - SETTLEMENTDATE - date for which energy is offered<br>
Col 6 - Generator Names, DUID code<br>
Col 7 - Bid types (Energy, Raise..., Lower...)<br>
Col 8 - BIDSETTLEMENTDATE - Market date for which the bid was submitted.<br> 
Col 9 - BIDOFFERDATE - day and time at which the bid was published. Same as LASTCHANGED!<br>
Col 10 - FIRSTDISPATCH - day and time from which the new bid is valid. This is 2nd 5 min period to start after BIDOFFERDATE or 4:05am if bid is for next day<br>
Col 11 - FIRSTPREDISPATCH - this is the first time the new bid is included in predispatch<br>
col 12 - DAILYENERGYCONSTRAIT - Maximum energy available from Energy Constrained Plant. (Energy Bids Only)
COL 13 - REBIDEXPLANATION<br>
Col 14-23 - PRICEBAND1-10<br>
col 24 - MINIMUMLOAD - Minimum MW load fast start plant<br>
col 25 - T1 - Time to synchronise in minutes (Energy Bids Only)<br>
col 26 - T2 - Time to minimum load in minutes (Energy Bids Only)<br>
col 27 - T3 - Time at minimum load in minutes (Energy Bids Only)<br>
col 28 - T4 - Time to shutdown in minutes (Energy Bids Only)<br>
col 29 - NORMALSTATUS - ON/OFF for loads<br>
Col 30 - LASTCHANGED - Last date and time record changed. Same as BIDOFFERDATE<br>
Col 31 - BIDVERSION<br>
col 32 - MR_FACTOR - Mandatory Restriction Price Scaling Factor<br>
Col 33 - ENTRYTYPE (REBID, DAILY) - Daily if processed before BidCutOff of previous day, otherwise REBID<br>
<br>
COLUMN notes for Section 2 - Quantity Bands<br>
<br>
Col 1 to 9 - as above<br>
Col 10 - TRADINGPERIOD 4:30 to 4:00<br>
Col 19-28 BANDAVAIL1-10<br>
Col 30 - PERIODID<br>
Col 31 - LASTCHANGED<br>
Col 32 - BIDVERSION<br>
<br>
From our discussion one day in Ralf's office we realised that we also need:<br>
Col 11 - MAXAVAIL, this would normally be the sum of all committed quantities but can be set to 0 when the generator is offline (despite the band quantities still showing positive entries)

# Previous extraction approach

1. Reduce the big csv files and extract "ENERGY" entries only (see reduce_csv_size_dot_m.pdf)
2. Loop through all available csv files and save in generator specific text files (see extract_data_dot_m.pdf)