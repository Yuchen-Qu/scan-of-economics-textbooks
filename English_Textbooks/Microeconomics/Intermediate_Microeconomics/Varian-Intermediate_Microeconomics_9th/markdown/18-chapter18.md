# Auctions

Auctions are one of the oldest form of markets, dating back to at least 500 BC. Today, all sorts of commodities, from used computers to fresh flowers, are sold using auctions.

Economists became interested in auctions in the early 1970s when the OPEC oil cartel raised the price of oil. The U.S. Department of the Interior decided to hold auctions to sell the right to drill in coastal areas that were expected to contain vast amounts of oil. The government asked economists how to design these auctions, and private firms hired economists as consultants to help them design a bidding strategy. This effort prompted considerable research in auction design and strategy.

More recently, the Federal Communications Commission (FCC) decided to auction off parts of the radio spectrum for use by cellular phones, personal digital assistants, and other communication devices. Again, economists played a major role in the design of both the auctions and the strategies used by the bidders. These auctions were hailed as very successful public policy, resulting in revenues to the U.S. government of over twenty-three billion dollars to date.

Other countries have also used auctions for privatization projects. For example, Australia sold off several government-owned electricity plants, and New Zealand auctioned off parts of its state-owned telephone system.

Consumer-oriented auctions have also experienced something of a renaissance on the Internet. There are hundreds of auctions on the Internet, selling collectibles, computer equipment, travel services, and other items. OnSale claims to be the largest, reporting over forty-one million dollars worth of merchandise sold in 1997.

## 18.1 Classification of Auctions

The economic classification of auctions involves two considerations: first, what is the nature of the good that is being auctioned, and second, what are the rules of bidding? With respect to the nature of the good, economists distinguish between **private-value auctions** and **common-value auctions**.

In a private-value auction, each participant has a potentially different value for the good in question. A particular piece of art may be worth $500 to one collector, $200 to another, and $50 to yet another, depending on their taste. In a common-value auction, the good in question is worth essentially the same amount to every bidder, although the bidders may have different estimates of that common value. The auction for off-shore drilling rights described above had this characteristic: a given tract either had a certain amount of oil or not. Different oil companies may have had different estimates about how much oil was there, based on the outcomes of their geological surveys, but the oil had the same market value regardless of who won the auction.

We will spend most of the time in this chapter discussing private-value auctions, since they are the most familiar case. At the end of the chapter, we will describe some of the features of common-value auctions.

### Bidding Rules

The most prevalent form of bidding structure for an auction is the **English auction**. The auctioneer starts with a **reserve price**, which is the lowest price at which the seller of the good will part with it.[1] Bidders successively offer higher prices; generally each bid must exceed the previous bid by some minimal **bid increment**. When no participant is willing to increase the bid further, the item is awarded to the highest bidder.

> **[Note 1]**　See the footnote about “reservation price” in Chapter 6, which is essentially the same concept.

Another form of auction is known as a **Dutch auction**, due to its use in the Netherlands for selling cheese and fresh flowers. In this case the auctioneer starts with a high price and gradually lowers it by steps until someone is willing to buy the item. In practice, the “auctioneer” is often a mechanical device like a dial with a pointer which rotates to lower and lower values as the auction progresses. Dutch auctions can proceed very rapidly, which is one of their chief virtues.

Yet a third form of auctions is a **sealed-bid auction**. In this type of auction, each bidder writes down a bid on a slip of paper and seals it in an envelope. The envelopes are collected and opened, and the good is awarded to the person with the highest bid who then pays the auctioneer the amount that he or she bid. If there is a reserve price, and all bids are lower than the reserve price, then no one may receive the item.

Sealed-bid auctions are commonly used for construction work. The person who wants the construction work done requests bids from several contractors with the understanding that the job will be awarded to the contractor with the lowest bid.

Finally, we consider a variant on the sealed bid-auction that is known as the **philatelist auction** or **Vickrey auction**. The first name is due to the fact that this auction form was originally used by stamp collectors; the second name is in honor of William Vickrey, who received the 1996 Nobel prize for his pioneering work in analyzing auctions. The Vickrey auction is like the sealed-bid auction, with one critical difference: the good is awarded to the highest bidder, but at the **second-highest** price. In other words, the person who bids the most gets the good, but he or she only has to pay the bid made by the second-highest bidder. Though at first this sounds like a rather strange auction form, we will see below that it has some very nice properties.

## 18.2 Auction Design

Let us suppose that we have a single item to auction off and that there are $n$ bidders with (private) values $v_1,\ldots,v_n$. For simplicity, we assume that the values are all positive and that the seller has a zero value. Our goal is to choose an auction form to sell this item.

This is a special case of an **economic mechanism design** problem. In the case of the auction there are two natural goals that we might have in mind:

- **Pareto efficiency.** Design an auction that results in a Pareto efficient outcome.
- **Profit maximization.** Design an auction that yields the highest expected profit to the seller.

Profit maximization seems pretty straightforward, but what does Pareto efficiency mean in this context? It is not hard to see that Pareto efficiency requires that the good be assigned to the person with the highest value.

To see this, suppose that person 1 has the highest value and person 2 has some lower value for the good. If person 2 receives the good, then there is an easy way to make both 1 and 2 better off: transfer the good from person 2 to person 1 and have person 1 pay person 2 some price $p$ that lies between $v_1$ and $v_2$. This shows that assigning the good to anyone but the person who has the highest value cannot be Pareto efficient.

If the seller knows the values $v_1,\ldots,v_n$ the auction design problem is pretty trivial. In the case of profit maximization, the seller should just award the item to the person with the highest value and charge him or her that value. If the desired goal is Pareto efficiency, the person with the highest value should still get the good, but the price paid could be any amount between that person's value and zero, since the distribution of the surplus does not matter for Pareto efficiency.

The more interesting case is when the seller does not know the buyers' values. How can one achieve efficiency or profit maximization in this case?

First consider Pareto efficiency. It is not hard to see that an English auction achieves the desired outcome: the person with the highest value will end up with the good. It requires only a little more thought to determine the price that this person will pay: it will be the value of the second-highest bidder plus, perhaps, the minimal bid increment.

Think of a specific case where the highest value is, say $100, the second-highest value is $80, and the bid increment is, say, $5. Then the person with the $100 valuation would be willing to bid $85, while the person with the $80 value would not. Just as we claimed, the person with the highest valuation gets the good, at the second highest price (plus, perhaps, the bid increment). (We keep saying “perhaps” since if both players bid $80 there would be a tie and the exact outcome would depend on the rule used for tie-breaking.)

What about profit maximization? This case turns out to be more difficult to analyze since it depends on the **beliefs** that the seller has about the buyers' valuations. To see how this works, suppose that there are just two bidders either of whom could have a value of $10 or $100 for the item in question. Assume these two cases are equally likely, so that there are four equally probable arrangements for the values of bidders 1 and 2: (10,10), (10,100), (100,10), (100,100). Finally, suppose that the minimal bid increment is $1 and that ties are resolved by flipping a coin.

In this example, the winning bids in the four cases described above will be (10,11,11,100) and the bidder with the highest value will always get the good. The expected revenue to the seller is $33 = \frac{1}{4}(10+11+11+100)$.

Can the seller do better than this? Yes, if he sets an appropriate reservation price. In this case, the profit-maximizing reservation price is $100. Three-quarters of the time, the seller will sell the item for this price, and one-quarter of the time there will be no winning bid. This yields an expected revenue of $75, much higher than the expected revenue yielded by the English auction with no reservation price.

Note that this policy is **not** Pareto efficient, since one-quarter of the time no one gets the good. This is analogous to the deadweight loss of monopoly and arises for exactly the same reason.

The addition of the reservation price is very important if you are interested in profit maximization. In 1990, the New Zealand government auctioned off some of the spectrum for use by radio, television, and cellular telephones, using a Vickrey auction. In one case, the winning bid was NZ$100,000, but the second-highest bid was only NZ$6! This auction may have led to a Pareto efficient outcome, but it was certainly not revenue maximizing!

We have seen that the English auction with a zero reservation price guarantees Pareto efficiency. What about the Dutch auction? The answer here is not necessarily. To see this, consider a case with two bidders who have values of $100 and $80. If the high-value person believes (erroneously!) that the second-highest value is $70, he or she would plan to wait until the auctioneer reached, say, $75 before bidding. But, by then, it would be too late—the person with the second-highest value would have already bought the good at $80. In general, there is no guarantee that the good will be awarded to the person with the highest valuation.

The same holds for the case of a sealed-bid auction. The optimal bid for each of the agents depends on their **beliefs** about the values of the other agents. If those beliefs are inaccurate, the good may easily end up being awarded to someone who does not have the highest valuation.[2]

> **[Note 2]**　On the other hand, if all players' beliefs are accurate, on average, and all bidders play optimally, the various auction forms described above turn out to yield the same allocation and the same expected price in equilibrium. For a detailed analysis, see P. Milgrom, “Auctions and Bidding: a Primer,” *Journal of Economic Perspectives*, 3(3), 1989, 3–22, and P. Klemperer, “Auction Theory: A Guide to the Literature,” *Economic Surveys*, 13(3), 1999, 227–286.

Finally, we consider the Vickrey auction—the variant on the sealed-bid auction where the highest bidder gets the item, but only has to pay the second-highest price.

First we observe that **if** everyone bids their true value for the good in question, the item will end up being awarded to the person with the highest value, who will pay a price equal to that of the person with the second-highest value. This is essentially the same as the outcome of the English auction (up to the bid increment, which can be arbitrarily small).

But is it optimal to state your true value in a Vickrey auction? We saw that for the standard sealed-bid auction, this is not generally the case. But the Vickrey auction is different: the surprising answer is that it is always in each player's interest to write down his or her true value.

To see why, let us look at the special case of two bidders, who have values $v_1$ and $v_2$ and write down bids of $b_1$ and $b_2$. The expected payoff to bidder 1 is:

$$\operatorname{Prob}(b_1 \ge b_2)[v_1 - b_2],$$

where “Prob” stands for “probability.”

The first term in this expression is the probability that bidder 1 has the highest bid; the second term is the consumer surplus that bidder 1 enjoys if he wins. (If $b_1 < b_2$, then bidder 1 gets a surplus of 0, so there is no need to consider the term containing $\operatorname{Prob}(b_1 \le b_2)$.)

Suppose that $v_1 > b_2$. Then bidder 1 wants to make the probability of winning as large as possible, which he can do by setting $b_1 = v_1$. Suppose, on the other hand, that $v_1 < b_2$. Then bidder 1 wants to make the probability of winning as small as possible, which he can do by setting $b_1 = v_1$. In either case, an optimal strategy for bidder 1 is to set his bid equal to his true value! Honesty is the best policy … at least in a Vickrey auction!

The interesting feature of the Vickrey auction is that it achieves essentially the same outcome as an English auction, but without the iteration. This is apparently why it was used by stamp collectors. They sold stamps at their conventions using English auctions and via their newsletters using sealed-bid auctions. Someone noticed that the sealed-bid auction would mimic the outcome of the English auctions if they used the second-highest bid rule. But it was left to Vickrey to conduct the full-fledged analysis of the philatelist auction and show that truth-telling was the optimal strategy and that the philatelist auction was equivalent to the English auction.

### EXAMPLE: Goethe's auction

In 1797 the German poet Johann Wolfgang von Goethe completed a poem that he wanted to offer to a publisher. He sent one of the possible publishers a letter that contained this passage:

> I am inclined to offer Mr. Vieweg from Berlin an epic poem, *Hermann and Dorothea*, which will have approximately 2000 hexameters … Concerning the royalty we will proceed as follows: I will hand over to Mr. Counsel Böttiger a sealed note which contains my demand, and I wait for what Mr. Vieweg will suggest to offer for my work. If his offer is lower than my demand, then I take my note back, unopened, and the negotiation is broken. If, however, his offer is higher, then I will not ask for more than what is written in the note to be opened by Mr. Böttiger.

In essence this is a Vickrey auction. The publisher's dominant strategy is to name his true value, which will allow him to acquire the book only if Goethe's reserve price is less than his true value.

It was a great plan, but Goethe's lawyer, Böttiger, leaked the price in the sealed envelope, which was 1,000 thalers.[3] The publisher therefore bid the minimal amount and ended up making an estimated profit of 2,600 thalers.

> **[Note 3]**　This refers to currency used at the time in Germany and is the ancestor of the term “dollars.”

Goethe was apparently suspicious that something was amiss, so the next time he wanted to sell a work, he set up a competitive auction involving 36 publishers and ended up doing much better.[4]

> **[Note 4]**　See the entire story in Benny Moldovanu and Manfred Tietzel, “Goethe’s Second-Price Auction,” *The Journal of Political Economy*, Vol. 106, No. 4 (Aug.1998), pp. 854–859.

## 18.3 Other Auction Forms

The Vickrey auction was thought to be only of limited interest until online auctions became popular. The world's largest online auction house, eBay, claims to have almost 30 million registered users who, in 2000, traded $5 billion worth of merchandise.

Auctions run by eBay last for several days, or even weeks, and it is inconvenient for users to monitor the auction process continually. In order to avoid constant monitoring, eBay introduced an automated **bidding agent**, which they call a **proxy bidder**. Users tell their bidding agent the most they are willing to pay for an item and an initial bid. As the bidding progresses, the agent automatically increases a participant's bid by the minimal bid increment when necessary, as long as this doesn't raise the participant's bid over his or her maximum.

Essentially this is a Vickrey auction: each user reveals to their bidding agent the maximum price he or she is willing to pay. In theory, the participant who enters the highest bid will win the item but will only have to pay the second-highest bid (plus a minimal bid increment to break the tie.) According to the analysis in the text, each bidder has an incentive to reveal his or her true value for the item being sold.

In practice, bidder behavior is a bit different than that predicted by the Vickrey model. Often bidders wait until close to the end of the auction to enter their bids. This behavior appears to be for two distinct reasons: a reluctance to reveal interest too early in the game, and the hope to snatch up a bargain in an auction with few participants. Nevertheless, the bidding agent model seems to serve users very well. The Vickrey auction, which was once thought to be only of theoretical interest, is now the preferred method of bidding for the world's largest online auction house!

There are even more exotic auction designs in use. One peculiar example is the **escalation auction**. In this type of auction, the highest bidder wins the item, but the highest and the second-highest bidders **both** have to pay the amount they bid.

Suppose, for example, that you auction off 1 dollar to a number of bidders under the escalation auction rules. Typically a few people bid 10 or 15 cents, but eventually most of the bidders drop out. When the highest bid approaches 1 dollar, the remaining bidders begin to catch on to the problem they face. If one has bid 90 cents, and the other 85 cents, the low bidder realizes that if he stays put, he will pay 85 cents and get nothing but, if he escalates to 95 cents, he will walk away with a nickel.

But once he has done this, the bidder who was at 90 cents can reason the same way. In fact, it is in her interest to bid **over** a dollar. If, for example, she bids $1.05 (and wins), she will lose only 5 cents rather than 90 cents! It's not uncommon to see the winning bid end up at $5 or $6.

A somewhat related auction is the **everyone pays auction**. Think of a crooked politician who announces that he will sell his vote under the following conditions: all the lobbyists contribute to his campaign, but he will vote for the appropriations favored by the highest contributor. This is essentially an auction where everyone pays but only the high bidder gets what she wants!

### EXAMPLE: Late Bidding on eBay

According to standard auction theory eBay's proxy bidder should induce people to bid their true value for an item. The highest bidder wins at (essentially) the second highest bid, just as in a Vickrey auction. But it doesn't work quite like that in practice. In many auctions, participants wait until virtually the last minute to place their bids. In one study, 37 percent of the auctions had bids in the last minute and 12 percent had bids in the last 10 seconds. Why do we see so many “late bids”?

There are at least two theories to explain this phenomenon. Patrick Bajari and Ali Hortaçsu, two auction experts, argue that for certain sorts of auctions, people don't want to bid early to avoid driving up the selling price. eBay typically displays the bidder identification and actual bids (not the maximum bids) for items being sold. If you are an expert on rare stamps, with a well-known eBay member name, you may want to hold back placing your bid so as not to reveal that you are interested in a particular stamp.

This explanation makes a lot of sense for collectibles such as stamps and coins, but late bidding also occurs in auctions for generic items, such as computer parts. Al Roth and Axel Ockenfels suggest that late bidding is a way to avoiding bidding wars.

Suppose that you and someone else are bidding for a Pez dispenser with a seller's reserve price of $2. It happens that you each value the dispenser at $10. If you both bid early, stating your true maximum value of $10, then even if the tie is resolved in your favor you end up paying $10—since that is also the other bidder's maximum value. You may “win” but you don't get any consumer surplus!

Alternatively, suppose that each of you waits until the auction is almost over and then bids $10 in the last possible seconds of the auction. (At eBay, this is called “sniping.”) In this case, there's a good chance that one of the bids won't get through, so the winner ends up paying only the seller's reserve price of $2.

Bidding high at the last minute introduces some randomness into the outcome. One of the players gets a great deal and the other gets nothing. But that's not necessarily so bad: if they both bid early, one of the players ends up paying his full value and the other gets nothing.

In this analysis, the late bidding is a form of “implicit collusion.” By waiting to bid, and allowing chance to play a role, bidders can end up doing substantially better on average than they do by bidding early.

## 18.4 Position Auctions

A **position auction** is a way to auction off positions, such as a position in a line or a position on a web page. The defining characteristic is that all players rank the positions in the same way, but they may value the positions differently. Everybody would agree that it is better to be in the front of the line than further back, but they could be willing to pay different amounts to be first in line.

One prominent example of a position auction is the auction used by search engine providers such as Google, Microsoft, and Yahoo to sell ads. In this case all advertisers agree that being in the top position is best, the second from the top position is second best, and so on. However, the advertisers are often selling different things, so the expected profit that they will get from a visitor to their web page will differ.

Here we describe a simplified version of these online ad auctions. Details differ across search engines, but the model below captures the general behavior.

We suppose that there are $s = 1,\ldots,S$ slots where ads can be displayed. Let $x_s$ denote the number of clicks that an ad can expect to receive in slot $s$. We assume that slots are ordered with respect to the number of clicks they are likely to receive, so $x_1 > x_2 > \cdots > x_S$.

Each of the advertisers has a value per click, which is related to the expected profit it can get from a visitor to its web site. Let $v_s$ be the value per click of the advertiser whose ad is shown in slot $s$.

Each advertiser states a bid, $b_s$, which is interpreted as the amount it is willing to pay for slot $s$. The best slot (slot 1) is awarded to the advertiser with the highest bid, the second-best slot (slot 2) is awarded to the advertiser with the second highest bid, and so on.

The price that an advertiser pays for a bid is determined by the bid of the advertiser below him. This is a variation on the Vickrey auction model described earlier and is sometimes known as a **generalized second price auction** or **GSP**.

In the GSP, advertiser 1 pays $b_2$ per click, advertiser 2 pays $b_3$ per click, and so on. The rationale for this arrangement is that if an advertiser paid the price it bid, it would have an incentive to cut its bid until it just beat the advertiser below it. By setting the payment of the advertiser in slot $s$ to be the bid of the advertiser in slot $s+1$, each advertiser ends up paying the minimum bid necessary to retain its position.

Putting these pieces together, we see that the profit of the advertiser in slot $s$ is $(v_s-b_{s+1})x_s$. This is just the value of the clicks minus the cost of the clicks that an advertiser receives.

What is the equilibrium of this auction? Extrapolating from the Vickrey auction, one might speculate that each advertiser should bid its true value. This is true if there is only one slot being auctioned, but is false in general.

### Two Bidders

Let us look at the case of 2 slots and 2 bidders. We assume that the high bidder gets $x_1$ clicks and pays the bid of the second highest bidder $b_2$. The second highest bidder gets slot 2 and pays a reserve price $r$.

Suppose your value is $v$ and you bid $b$. If $b > b_2$ you get a payoff of $(v-b_2)x_1$ and if $b \le b_2$ you get a payoff of $(v-r)x_2$. Your expected payoff is then

$$\operatorname{Prob}(b > b_2)(v-b_2)x_1 + [1-\operatorname{Prob}(b>b_2)](v-r)x_2.$$

We can rearrange your expected payoff to be

$$(v-r)x_2 + \operatorname{Prob}(b>b_2)[v(x_1-x_2)+rx_2-b_2x_1] \tag{18.1}$$

Note that when the term in the brackets is positive (i.e., you make a profit), you want the probability that $b > b_2$ to be as large as possible, and when the term is negative (you make a loss) you want the probability that $b > b_2$ to be as small as possible.

However, this can easily be arranged. Simply choose a bid according to this formula:

$$b x_1 = v(x_1-x_2)+r x_2.$$

Now it is easy to check that when $b > b_2$, the bracketed term in expression (18.1) is positive and when $b \le b_2$ the bracketed term in (18.1) is negative or zero. Hence this bid will win the auction exactly when you want to win and lose it exactly when you want to lose.

Note that this bidding rule is a dominant strategy: each bidder wants to bid according to this formula, regardless of what the other player bids. This means, of course, that the auction ends up putting the bidder with the highest value in first place.

It is also easy to interpret the bid. If there are two bidders and two slots, the second highest bidder will always get the second slot and end up paying $r x_2$. The contest is about the **extra** clicks that the highest bidder gets. The bidder who has the highest value will win those clicks, but that bidder only has to pay the minimum amount necessary to beat the second highest bidder.

We see that in this auction, you don't want to bid your true value per click, but you do want to bid an amount that reflects your true value of the **incremental** clicks you are getting.

### More Than Two Bidders

What happens if there are more than two bidders? In this case, there will typically not be a dominant strategy equilibrium, but there will be a equilibrium in prices. Let us look at a situation with 3 slots and 3 bidders.

The bidder in slot 3 pays a reservation price $r$. In equilibrium, the bidder won't want to move up to slot 2, so

$$(v_3-r)x_3 \ge (v_3-p_2)x_2$$

or

$$v_3(x_2-x_3) \le p_2 x_2 - r x_3.$$

This inequality says that if the bidder prefers position 3 to position 2, the value of the extra clicks it gets in position 2 must be less than the cost of those extra clicks.

This inequality gives us a bound on the cost of clicks in position 2:

$$p_2 x_2 \le r x_3 + v_3(x_2-x_3) \tag{18.2}$$

Applying the same argument to the bidder in position 2, we have

$$p_1 x_1 \le p_2 x_2 + v_2(x_1-x_2) \tag{18.3}$$

Substituting inequality (18.2) into inequality (18.3) we have

$$p_1 x_1 \le r x_3 + v_3(x_2-x_3)+v_2(x_1-x_2) \tag{18.4}$$

The total revenue in the auction is $p_1x_1+p_2x_2+p_3x_3$. Adding together inequality (18.2), inequality (18.3), and the revenue for slot 3 we have a lower bound on the total revenue in the auction

$$R_L \le v_2(x_1-x_2)+2v_3(x_2-x_3)+3r x_3.$$

So far, we have looked at 3 bidders for 3 slots. What happens if there are 4 bidders for the 3 slots? In this case the reserve price is replaced by the value of the fourth bidder. The logic is that the fourth bidder is willing to buy any clicks that exceed its value, just as with the standard Vickrey auction. This gives us a revenue expression of

$$R_L \le v_2(x_1-x_2)+2v_3(x_2-x_3)+3v_4x_3.$$

We note a few things about this expression. First, the competition in the search engine auction is about incremental clicks: how many clicks you get if you bid for a higher position. Second, the bigger the gap between clicks the larger the revenue. Third, when $v_4 > r$ the revenue will be larger. This simply says that competition tends to increase revenue.

### Quality Scores

In practice, the bids are multiplied by a **quality score** to get an auction ranking score. The ad with the highest bid times quality gets first position, the second-highest ranking ad gets the second position, and so on. Each ad pays the minimum price per click necessary to retain its position. If we let $q_s$ be the quality of the ad in slot $s$, the ads are ordered by $b_1q_1 > b_2q_s > b_3q_3$ and so on.

The price that the ad in slot 1 pays is just enough to retain its position, so $p_1q_1 = b_2q_2$, or $p_1 = b_2q_2/q_1$. (There may be some rounding to break ties.)

There are several components of ad quality. However, the major component is typically the historical clickthrough rate that an ad gets. This means that ad rank is basically determined by

$$\frac{\mathrm{cost}}{\mathrm{clicks}} \times \frac{\mathrm{clicks}}{\mathrm{impressions}} = \frac{\mathrm{cost}}{\mathrm{impressions}}$$

Hence the ad that gets first place will be the one that is willing to pay the most per impression (i.e., ad view) rather than price per click.

When you think about it, this makes a lot of sense. Suppose one advertiser is willing to pay $10 per click but is likely to get only 1 click in a day. Another advertiser is willing to pay $1 per click will get 100 clicks in a day. Which ad should be shown in the most prominent position?

Ranking ads in this way also helps the users. If two ads have the same bid, then the one that users tend to click on more will get a higher position. Users can “vote with their clicks” for the ads that they find the most useful.

## 18.5 Should you advertise on your brand?

One question that sometimes arises in online ad auctions is whether advertisers should advertise on their own brand? This is particularly important for advertisers who have strong, well-known brands since they tend to be shown high up in the organic search results. Why should a well-known brand pay for ad clicks when it would get organic clicks anyway?

Let us examine this question using a little algebra. As above, we let $v$ be the value of a click (a visit to the website), which we will assume is the same for an organic click and an ad click. Let $x_a$ be the number of ad clicks, $x_{oa}$ be the number of organic clicks when an ad is present, and $x_{on}$ be the number of organic clicks when the ad is not present. Finally, let $c(x_a)$ be the cost of $x_a$ ad clicks.

If the website owner chooses to advertise, it has a profit of $v x_a + v x_{oa} - c(x_a)$. Note that advertiser gets both ad clicks and search results clicks, but only pays for the ad clicks. If the website owner chooses not to advertise, it gets $v x_{on}$. Putting these two expressions together, we see that the website owner will find it profitable to advertise when:

$$v x_a + v x_{oa} - c(x_a) > v x_{on},$$

where we have assumed the numerator is positive. Collecting terms, we see that the website owner will want to advertise when

$$v > \frac{c(x_a)}{x_a-(x_{on}-x_{oa})}.$$

The important piece of this expression is $x_{on}-x_{oa}$, which measures how the ad “cannibalizes” the organic clicks. If there is no cannibalization, so that $x_{on}=x_{oa}$, then the expression just reduces to “value greater than average cost.” On the other hand, if there is a large amount of cannibalization, the value of a visitor would have to be high to overcome the reduction in organic clicks.

## 18.6 Auction revenue and number of bidders

It is interesting to see how the auction revenue changes as the number of bidders increases. Suppose that there is some distribution of values by the buyers, and we end up with a random draw of $n$ bidders for the auction, who have values $(v_1,\ldots,v_n)$. To keep things simple, suppose the reserve price is 0. If we have only one bidder, his value is $v_1$ and he gets the item for free. If we draw another bidder from the population, he has probability $1/2$ of having a larger bid than $v_1$ and the expected revenue is $\min(v_1,v_2)$. If we draw a third bidder, there is a $1/3$ probability that he has the maximum bid, and so it goes.

The general principle is that the expected revenue will keep increasing as the number of bidders increases, but it will do so at a slower rate. The expected revenue will be the expected value of the second-largest valuation in a sample of size $n$, a number known as the **second order statistic**. If we specify a particular distribution of values, we can see how this evolves as we add more participants to the auction.

Figure 18.1 depicts an example of what the expected revenue looks like if the values are distributed uniformly on the interval $[0,1]$. As you can see, by the time there are 10 or so bidders, the expected value is pretty close to 1, illustrating that auctions are a pretty good way to generate revenue.

![Figure 18.1](../images/chapter18/fig18-1-auction-revenue.png)

*Figure 18.1 Auction revenue. This shows how auction revenue changes as the number of bidders changes.*

## 18.7 Problems with Auctions

We've seen above that English auctions (or Vickrey auctions) have the desirable property of achieving Pareto efficient outcomes. This makes them attractive candidates for resource allocation mechanisms. In fact, most of the airwave auctions used by the FCC were variants on the English auction.

But English auctions are not perfect. They are still susceptible to collusion. The example of pooling in auction markets, described in Chapter 25, shows how antique dealers in Philadelphia colluded on their bidding strategies in auctions.

There are also various ways to manipulate the outcome of auctions. In the analysis described earlier, we assumed that a bid committed the bidder to pay. However, some auction designs allow bidders to drop out once the winning bids are revealed. Such an option allows for manipulation. For example, in 1993 the Australian government auctioned off licenses for satellite-television services using a standard sealed-bid auction. The winning bid for one of the licenses, A$212 million, was made by a company called Ucom. Once the government announced Ucom had won, they proceeded to default on their bid, leaving the government to award the license to the second-highest bidder—which was also Ucom! They defaulted on this bid as well; four months later, after several more defaults, they paid A$117 million for the license, which was A$95 million less than their initial winning bid! The license ended up being awarded to the highest bidder at the second-highest price—but the poorly designed auction caused at least a year delay in bringing pay-TV to Australia.[5]

> **[Note 5]**　See John McMillan, “Selling Spectrum Rights,” *Journal of Economic Perspectives*, 8(3), 145–152, for details of this story and how its lessons were incorporated into the design of the U.S. spectrum auction. This article also describes the New Zealand example mentioned earlier.

### EXAMPLE: Taking Bids Off the Wall

One common method for manipulating auctions is for the seller to take fictitious bids, a practice known as “taking bids off the wall.” Such manipulation has found its way to online auctions as well, even where no walls are involved.

According to a recent news story,[6] a New York jeweler sold large quantities of diamonds, gold, and platinum jewelry online. Though the items were offered on eBay with no reserve price, the seller distributed spreadsheets to his employees which instructed them to place bids in order to increase the final sales price. According to the lawsuit, the employees placed over 232,000 bids in a one-year period, inflating the selling prices by 20% on average.

When confronted with the evidence, the jeweler agreed to pay a $400,000 fine to settle the civil fraud complaint.

> **[Note 6]**　Barnaby J. Feder, “Jeweler to Pay $400,000 in Online Auction Fraud Settlement,” *New York Times*, June 9, 2007.

## 18.8 The Winner's Curse

We turn now to the examination of **common-value auctions**, where the good that is being awarded has the **same** value to all bidders. However, each of the bidders may have different estimates of that value. To emphasize this, let us write the (estimated) value of bidder $i$ as $v + \epsilon_i$ where $v$ is the true, common value and $\epsilon_i$ is the “error term” associated with bidder $i$'s estimate.

Let's examine a sealed-bid auction in this framework. What bid should bidder $i$ place? To develop some intuition, let's see what happens if each bidder bids their estimated value. In this case, the person with the highest value of $\epsilon_i$, $\epsilon_{max}$, gets the good. But as long as $\epsilon_{max} > 0$, this person is paying more than $v$, the true value of the good. This is the so-called **Winner's Curse**. If you win the auction, it is because you have overestimated the value of the good being sold. In other words, you have won only because you were too optimistic!

The **optimal** strategy in a common-value auction like this is to bid less than your estimated value—and the more bidders there are, the lower you want your own bid to be. Think about it: if you are the highest bidder out of five bidders you may be overly optimistic, but if you are the highest bidder out of twenty bidders you must be *super* optimistic. The more bidders there are, the more humble you should be about your own estimates of the “true value” of the good in question.

The Winner's Curse seemed to be operating in the FCC's May 1996 spectrum auction for personal communications services. The largest bidder in that auction, NextWave Personal Communications Inc., bid $4.2 billion for sixty-three licenses, winning them all. However, in January 1998 the company filed for Chapter Eleven bankruptcy protection, after finding itself unable to pay its bills.

## 18.9 Stable Marriage Problem

There are many examples of **two-sided matching models** where consumers are matched up with each other. Men may be matched with women by a dating service or matchmaker, students may be matched with colleges, pledges may be matched with sororities, interns matched with hospitals, and so on.

What are good algorithms for making such matches? Do “stable” outcomes always exist? Here we examine a simple mechanism for making matches that are stable in a precisely defined sense.

Let us suppose that there are $n$ men and an equal number of women and we need to match them up as dancing partners. Each woman can rank the men according to her preferences and the same goes for the men. For simplicity, let us suppose that there are no ties in these rankings and that everyone would prefer to dance than to sit on the sidelines.

What is a good way to arrange for dancing partners? One attractive criterion is to find a way to produce a “stable” matching. The definition of stable, in this context, is that there is no couple that would prefer each other to their current partner. Said another way, if a man prefers another woman to his current partner, that woman wouldn't want him—she would prefer the partner she currently had.

Does a stable matching always exist? If so, how can one be found? The answer is that, contrary to the impression one would get from soap operas and romance novels, there always are stable matchings and they are relatively easy to construct.

The most famous algorithm, known as the **deferred acceptance algorithm**, goes like this.[7]

Step 1. Each man proposes to his most preferred woman.

Step 2. Each woman records the list of proposals she receives on her dance card.

Step 3. After all men have proposed to their most-preferred choice, each woman (gently) rejects all of the suitors except for her most preferred.

Step 4. The rejected suitors propose to the next woman on their lists.

Step 5. Continue to step 2 or terminate the algorithm when every woman has received an offer.

This algorithm always produce a stable matching. Suppose, to the contrary, that there is some man that prefers another woman to his present partner. Then he would have invited her to dance before his current partner. If she preferred him to her current partner, she would have rejected her current partner earlier in the process.

It turns out that this algorithm yields the best possible stable matching for the men in the sense that each man prefers the outcome of this matching process to any other stable matching. Of course, if we flipped the roles of men and women, we would find the woman-optimal stable matching.

Though the example described is slightly frivolous, processes like the deferred acceptance algorithm are used to match students to schools in Boston and New York, residents to hospitals nationwide, and even organ donors to recipients.

> **[Note 7]**　Gale, David, and Lloyd Shapley [1962], “College Admissions and the Stability of Marriage,” *American Mathematical Monthly*, 69, 9-15.

## 18.10 Mechanism Design

Auctions and the two-sided matching model that we have discussed in this chapter are examples of **economic mechanisms**. The idea of an economic mechanism is to define a “game” or “market” that will yield some desired outcome.

For example, one might want to design a mechanism to sell a painting. A natural mechanism here would be an auction. But even with an auction, there are many design choices. Should it be designed to maximize efficiency (i.e., to ensure that the painting goes to the person who values it most highly) or should it be designed to maximize expected revenue for the seller, even if there is a risk that the painting may not be sold?

We've seen earlier that there are several different types of auctions, each with advantages and disadvantages. Which one is best in a particular circumstance?

Mechanism design is essentially the inverse of **game theory**. With game theory, we are given a description of the rules of the game and want to determine what the outcome will be. With mechanism design, we are given a description of the outcome that we want to reach and try to design a game that will reach it.[8]

> **[Note 8]**　The 2007 Nobel Prize in Economics was awarded to Leo Hurwicz, Roger Myerson, and Eric Maskin for their contributions to economic mechanism design.

Mechanism design is not limited to auctions or matching problems. It also includes **voting mechanisms** and **public goods mechanisms**, such as those described in Chapter 37, or **externality** mechanisms, such as those described in Chapter 35.

In a general mechanism, we think of a number of agents (i.e., consumers or firms) who each have some private information. In the case of an auction, this private information might be their value for the item being auctioned. In a problem involving firms, the private information might be their cost functions.

The agents report some message about their private information to the “center,” which we might think of as an auctioneer. The center examines the messages and reports some outcome: who receives the item in question, what output firms should produce, how much various parties have to pay or be paid, and so on.

The major design decisions are 1) what sort of messages should be sent to the center and 2) what rule the center should use to determine the outcome. The constraints on the problem are the usual sort of resource constraints (i.e., there is only one item to be sold) and the constraints that the individuals will act in their own self-interest. This latter constraint is known as the **incentive compatibility constraint**.

There may be other constraints as well. For example, we may want the agents to participate voluntarily in the mechanism, which would require that they get at least as high a payoff from participating as not participating. We will ignore this constraint for simplicity.

To get a flavor of what mechanism design looks like, let us consider a simple problem of awarding an indivisible good to one of two different agents. Let $(x_1,x_2)=(1,0)$ if agent 1 gets the good and $(x_1,x_2)=(0,1)$ if agent 2 gets the good. Let $p$ be the price paid for the good.

We suppose that the message that each agent sends to the center is just a reported value for the good. This is known as a **direct revelation mechanism**. The center will then award the good to the agent with the highest reported value and charge that agent some price $p$.

What are the constraints on $p$? Suppose agent 1 has the highest value. Then his message to the center should be such that the payoff he gets in response to that message is at least as large as the payoff he would get if he sent the same message as agent 2 (who gets a zero payoff). This says

$$v_1 - p \ge 0.$$

By the same token, agent 2 must get at least as large a payoff from his message as he would get if he sent the message sent by agent 1 (which resulted in agent 1 getting the good). This says

$$0 \ge v_2 - p.$$

Putting these two conditions together, we have $v_1 \ge p \ge v_2$, which says that the price charged by the center must lie between the highest and second-highest value.

In order to determine which price the center must charge, we need to consider its objects and its information. If the center believes that the $v_1$ can be arbitrarily close to $v_2$ and it always wants to award the item to the highest bidder, then it has to set a price of $v_2$.

This is just the **Vickrey auction** described earlier, in which each party submits a bid and the item is awarded to the highest bidder at the second-highest bid. This is clearly an attractive mechanism for this particular problem.

## Summary

1\. Auctions have been used for thousands of years to sell things.

2\. If each bidder's value is independent of the other bidders, the auction is said to be a private-value auction. If the value of the item being sold is essentially the same for everyone, the auction is said to be a common-value auction.

3\. Common auction forms are the English auction, the Dutch auction, the sealed-bid auction, and the Vickrey auction.

4\. English auctions and Vickrey auctions have the desirable property that their outcomes are Pareto efficient.

5\. Profit-maximizing auctions typically require a strategic choice of the reservation price.

6\. Despite their advantages as market mechanisms, auctions are vulnerable to collusion and other forms of strategic behavior.

## Review Questions

1\. Consider an auction of antique quilts to collectors. Is this a private-value or a common-value auction?

2\. Suppose that there are only two bidders with values of $8 and $10 for an item with a bid increment of $1. What should the reservation price be in a profit-maximizing English auction?

3\. Suppose that we have two copies of *Intermediate Microeconomics* to sell to three (enthusiastic) students. How can we use a sealed-bid auction that will guarantee that the bidders with the two highest values get the books?

4\. Consider the Ucom example in the text. Was the auction design efficient? Did it maximize profits?

5\. A game theorist fills a jar with pennies and auctions it off on the first day of class using an English auction. Is this a private-value or a common-value auction? Do you think the winning bidder usually makes a profit?
