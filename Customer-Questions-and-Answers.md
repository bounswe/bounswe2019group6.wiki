* **Q1:** What are the main differences between guest/basic user and trader? Is there any possibility for basic user to become trader? 

  **A1:** Basic user cannot become a trader. This choice is made once and then cannot be changed.

* **Q2:**	What is a semantic search exactly ? User portfolios are given as an example for search, but what will we compare in this context? 

  **A2:** This is a design choice.

* **Q3:** Is this application real or fantasy?

  **A3:** It is fantasy, not real.

* **Q4:** What do you mean with similar portfolios? How do we decide whether 2 portfolios are similar? 

  **A4:** Similarity comes with by choosing same parities in two portfolios.

* **Q5:** How can user have more than one portfolio? What does portfolio exactly include? 

  **A5:** Portfolio includes parities which user selects for its desire to check the difference in a selected time.

* **Q6:** Can user delete specific investment in profit/loss section? 

  **A6:** Basic user deletes specific investment whereas trader do not.

* **Q7:** Should all changes in profit/loss section be logged by the system? 

  **A7:** Yes, it should.

* **Q8:** When adding a new investment in profit/loss section manually, should user enter both buying and selling quantity? 

  **A8:** Yes, the parity of that exact transaction should be calculated via those informations.

* **Q9:** How will we reach events? Who decides an event’s significance level? 

  **A9:** Events are sent to our program by a third party application that provides economic events to our application. Third party application decides the significance level of events.

* **Q10:** What do you mean with ‘user can chase economic events’?

  **A10:** In this context, "chasing" is used to explain the request that one user should set an alarm to a specific event, thus at the desired time, user should get a notification via e-mail or screen notification.

* **Q11:** In event section, can user search for multiple key words?

  **A11:** Yes, user can select time or country filters to get more accurate results regarding to its wish. Unlike keywords, user may select countries to see their economic events at that time.

* **Q12:** Can an event affect a country?

  **A12:** No, a country cannot be affected by an event.

* **Q13:** How do we decide which event belongs to which country? 

  **A13:** Events should include which country they come from.

* **Q14:** Is order of results important when showing the results of a search? 

  **A14:** Yes, the order depends on time by standard, unless user prioritizes another option such as country or significance level.

* **Q15:** What should be the search results? Based on users or portfolios? 

  **A15:** Will be decided as design choice.

* **Q16:** Is the search bar of event section same as primary search bar?

  **A16:** This is a design choice.

* **Q17:** What’s the regulation in these instructions? “make a buy order at a specific rate” “set stop/loss limits” Is it an automated script that prevents a trader to lose more than their specific rate of loss? 

  **A17:** Trader user may create an automated request that buys or sells a medium when the parity ratio is higher or lower a specific parity ratio that user decides. At that time, system makes a transaction and the income of that transaction should be deposit on user's bank account.

* **Q18:** What’s the dynamic behind following system? 

  **A18:** Following system includes that one user should send a follow request to another and will be able to see other person's profile if and only if other user accepts that request. Vice versa is the same.

* **Q19:** How do we determine prediction success rate? 

  **A19:** Prediction success rate will be determined as the ratio of true predictions over all predictions. But there will be a limit to make a prediction to avoid a situation that includes higher prediction rate but a few predictions.

* **Q20:** Are users allowed to see their transaction results? 

  **A20:** Trader users may see their transaction results by only themselves. It is private, none is allowed to see it.

* **Q21:** Can users clear theit transaction history? 

  **A21:** No, they can't clear transaction history.

* **Q22:** What is the necessary information for creating a user?

  **A22:** TC NO and IBAN is required.

* **Q22:** Should the system support Turkish characters?

  **A22:** Yes, it should support Turkish characters.

* **Q22:** Can a user annotate text and image?

  **A22:** Yes, a user can annotate text and image.