# 2-minute Loom script

**0:00 Problem (README)**
"Hi, this is my Building Committee demo. In a vaad bayit, someone has to know who paid and where the money went. My question: are we collecting enough, on time, to cover expenses?"

**0:15 Data (generation cells)**
"I generated a year of data for 8 apartments with NumPy and pandas. The fee depends on size and whether there's a mirpeset. I made it messy on purpose."

**0:35 Cleaning**
"I removed duplicates, converted text to numbers, recovered a missing apartment size from the fee, and flagged blank payments instead of guessing. A standard outlier rule would have flagged the real roof bill, so I compared values within each category."

**0:55 Database (reports and test cell)**
"Everything goes into SQLite. The committee can see who owes, see spending by category, and record payments and expenses. Double payments are blocked."

**1:15 Charts**
"The balance dips for most of the year and drops with the roof leak. The heatmap shows apartments 3 and 7 paying late. I built that in, so the statistical test checks my method. Apartment size showed no meaningful link."

**1:40 Conclusion**
"We end about 10,200 shekels short. I'd verify the blank payments, collect debts, levy the rest once, then start a reserve fund. Next step would be real data. Thank you."
