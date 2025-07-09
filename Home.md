Welcome to the tag-api wiki!

Here's a to be better edited feature list for the backend: 

Business Tools
	· Accept online payments, in-person swipe and tap payments, and record cash or other sales platform transactions into a unified accounting system. 
			o 6.5% credit card transaction processing fee, no listing fee ever
					§ Configurable, we intend to lower the fee over time.  Maximum of 10% enforced by the software, and requires Board approval to update this setting. 
			o Multiple payment vendors in the ecosystem and intend to process with the lowest percentage vendor, but failover to others.  Stripe is an early contender
					§ Offer tabletop POS with cash drawer and handheld POS devices
			o Our focus is on smart form design that makes this easy for the ADHD kids, but gets them into a proper double entry journal system.  
					§ Very much an external vendor needed for their accounting API, I do not want to reinvent that wheel. 
	· Cost and margin calculator for art listings
			o Cost of materials should be detailed by line items
			o Cost of labor should be included
					§ Solo artists should consider this as their base pay
					§ Partnerships and artistic corporations would need multiple hourly rates - imagine a community art sculpture project that requires multiple people to build and/or install it. 
			o Packaging details and Shipping Estimate
					§ Enable in-person pickup discounts that refund most of the shipping and packaging costs built into the price
							· 'Most' meaning we should also account for in-person vending costs instead of simply looking at the cost savings of not having to ship. It may still require a similar level of packaging, too. 
			o Desired profit range (either min/max numbers or percentages)
			o Artist Suggested Retail Price (ASRP)
			o We set the final price, so we can attempt to earn the artist more money in response to viral trends, additional shipping costs (international customer browsing, where a domestic shipping estimate was considered)
			o A percentage of the final profit can be transferred to a holding account to make quarterly stock purchases through the Artists Member Stock Purchase Plan (AMSPP.) 
					§ Artists may withdraw from that holding account and be paid out on it, before the quarterly processing period starts. 
	· Mileage and Business Expense tracking
			o GPS, OCR on photos to harvest receipt info, automate everything we can but always have the end user confirm. 
	· Budgeting function for individuals and multi-employee corporations
	· Inventory Management
	· Timesheets and Payroll 
	· Invoices, Deposits, Payments, Receipts
	· Contracts for commissions and events
			o Query the artist and end user to determine the terms of the contract and agree to the schedule.  
	· Double entry accounting system (likely a vendor with a great API) 
			o Ability to import from other e-sales platforms and record cash transactions, to unify the artists' business accounting across all their endeavors.  A singular user could have multiple artist accounts that also have multiple external services that need to be imported. 
	· Project Management tools - comms tool for team and end customer, milestones, completion tracking, performance metrics, automated contract management, wrapped up in a generalized workflow 
	· Event Management tools - specialized project workflow 
			o Live map that shows the event venue – has overlays showing vendor area, bar, restrooms, stage area, etc.
					§ Allow for location specific messages to pop up on a pin to show an announcement of whatever we want, like this band is going on 5 minutes late, kinda thing. Could be for general public, or staff view only. 
	· Customer Relationship Management tools (CRM) 
			o Thinking we might want a vendor who gives us this functionality, to tie in multiple social media accounts to the same artist member, as a dashboard and enable easy follow-up, unified across all accounts.  
					§ Constraint: We would eventually like to build an LLM that response to our member’s social media DMs on their behalf.  This is not scoped into this RFP, but should be considered as a design constraint. 
	· Advertising and marketing campaigns support 
			o Push posts and videos to FB, IG, TT, X, G.Ads, etc. 
			o Artist selects demographics to target
			o Assign advertising budget to the campaigns and set the duration. 
			o Eventually to include AI tools to help write advertising copy 
			o Artists mostly launch their own campaigns, and the guild can add funds or  sponsor independent campaigns.
	· Board and Stockholder Relations
			o A voting system where stockholders can propose a petition to the board and gather signatures for a period of time. 
					§ Needs to tie into an external stock tracking vendor’s API to determine voting strength. Only the artist members are able to vote as stockholders, so it should be tied to their accounts directly. 
			o The board can propose various questions and initiatives to the stockholders for approval. 
	· Dashboard showing hits and conversions, other useful metrics for guild's use, but also for each artist's portal  
	· Blog will help artists to incorporate and maintain their legal status and advise of best practices derived from well established artists
	· News reporting service to talk about art and feature our artist members 
A slightly different version of the blog.  Publishes articles, easily editable, 
