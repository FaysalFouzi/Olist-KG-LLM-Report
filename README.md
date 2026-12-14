# What Drives Customer Satisfaction in a Brazilian Marketplace?

A knowledge-graph and LLM analysis of the Olist e-commerce dataset.

**Report:** [`Olist_KG_LLM.pdf`](Olist_KG_LLM.pdf) (53 pages)
**Course:** Generative AI for Intelligent Information Extraction, Prof. Laurent Vuillon, HEC Lausanne (UNIL), Fall 2026
**Team:** Hamza Aalaou, Faysal Fouzi, Mehdi Houssaini, Mattia Maraschio, Vinicius Procopio Cabral Guerra, Mahdere Tesfamichael

## The question

Olist is a Brazilian marketplace: small sellers list products through it, and Olist handles payment and delivery. Its public Kaggle dataset covers about 99,000 orders from 2016 to 2018, each with a review of 1 to 5 stars and an optional comment in Portuguese. A star rating says *that* a customer was unhappy, not *why*. We asked: **what drives customer satisfaction, and why?**

The project walks through the following steps. Each step names the report section where it is explained in full.

---

## Step 1. Profile the raw data (section 2)

We started from the nine raw CSV files (orders, customers, items, payments, reviews, products, sellers, geolocation, category names) and profiled each one in Python before designing anything. Six observations shaped every later choice: the customer id changes with every order, so the real person is `customer_unique_id`; baskets are tiny (1.14 items per order); 97% of orders are delivered; only 41% of reviews have text; there are duplicated review ids and misspelled columns; and the geolocation file has about 53 points per zip code.

## Step 2. Clean and prepare in Python (section 3)

A script turns the nine raw files into twelve clean CSV files, one per node and relationship type. It fixes the problems found in step 1: one customer per real person, unique review keys, English category names, one median coordinate per city. It also computes what the raw data lacks: delivery days, days late or early, a late flag, and the seller-to-customer distance. Undelivered orders are kept, because they are the unhappiest customers.

## Step 3. Explore the data (section 4)

Before building the graph we looked at the data to form hypotheses. Volume peaks at Black Friday 2017; São Paulo holds 42% of buyers and 60% of sellers; Olist promises deliveries cautiously (the median order arrives 12 days early), but 8% arrive late. Ratings are J-shaped: 58% five stars, 11% one star. From this we wrote five hypotheses for the graph to test, for example "late delivery is the main driver, with a threshold" and "some dissatisfaction has nothing to do with delivery".

## Step 4. Build the knowledge graph in Neo4j (section 5)

We loaded the clean files into Neo4j as a labelled property graph: 436,159 nodes (customers, orders, products, categories, sellers, reviews, payments, cities, states) and 697,536 relationships. The model reads like a sentence: a Customer PLACED an Order that CONTAINS a Product IN_CATEGORY furniture; the Order was FULFILLED_BY a Seller LOCATED_IN a City. A teammate rebuilt the graph from scratch on a second machine and got identical counts.

## Step 5. Find the measurable drivers with Cypher (section 6)

We queried the graph to see which factors move the star score.

| Factor | Result |
|---|---|
| Delivery | On time 4.29 stars, late 2.57, never delivered 1.76 |
| How late | Up to 5 days late costs about 0.8 stars; beyond 5 days the score falls below 2 |
| Distance | Matters only because far orders are more often late |
| Payment type | No effect |
| Month by month | Satisfaction and lateness move together (r = -0.86) |

## Step 6. Analyse the network with Graph Data Science (section 7)

We ran graph algorithms on the seller-state and seller-category networks. PageRank showed that the most "central" sellers are simply the biggest, and the most central one scores below average. Louvain found no stable regional communities, because almost all trade runs through São Paulo. Weighted node similarity found real clusters, such as the bed-linen sellers of Ibitinga, and we used it to recommend a similar seller rated at least half a star higher.

## Step 7. Read the reviews with an LLM (section 8)

The stars say *when* customers are unhappy; only the text says *why*. We defined ten complaint themes (late, not received, defective, not as described, wrong item, missing item, seller communication, shipping cost, refund, praise) and had an LLM tag Portuguese reviews with them. The themes were written back into the graph, each with its source, model and date. Result: **52% of negative reviews are about the product and 41% about delivery**; on orders delivered on time, 78% are about the product. The top seller's problem turned out to be defective watches, not logistics.

## Step 8. Check the LLM against a human expert (section 9)

A native Portuguese speaker labelled 200 reviews without seeing the LLM's answers, then reviewed every disagreement. After this review the LLM reached an F1 of 0.90 and 94% agreement on "logistics or product". Its main weakness was missing some defects. We also had a second LLM (Gemini) label and judge the same reviews: each judge mostly accepted the other's answers, so a second LLM does not replace the human check.

## Step 9. Compare the text with the stars (section 10)

A sentiment model scored each review from its text alone. On average, text and stars agree once the model's tendency to stay in the middle is corrected. But about 1,900 five-star reviews are actually complaints, and 290 one-star reviews are actually praise.

## Step 10. Answer business questions with GraphRAG (section 11)

For three questions, a Cypher query retrieved the relevant orders and reviews from the graph, and the LLM had to answer from them only, citing order ids. We asked the same questions to an LLM with no data. The graph-grounded answers found concrete causes the LLM alone could not know: defective watches at the top seller, office-chair orders in Rio arriving incomplete (54% negative for several chairs against 24% for one), and a fire at the post office in Fortaleza.

## Step 11. Forecast negative reviews (section 12)

We trained models to predict a 1-2 star review. At checkout the forecast is weak (AUC 0.65); once delivery is known it becomes useful (AUC 0.76). The strongest predictor is the number of items in the order, which confirms the incomplete-delivery finding of step 10. Graph features added nothing to the forecast.

## Step 12. Audit the graph's quality (section 13)

We measured completeness, consistency and trustworthiness. The main limits are that 59% of reviews have no text and that one delivery date per order cannot show a partial delivery. The LLM revealed that second limit: some reviews say "never arrived" on orders the graph records as on time.

---

## Conclusion and recommendations (section 15)

Satisfaction has two drivers: **delivery against the promise** explains most of the star scores, and **the product itself** explains most of what unhappy customers write. In between sits a hidden one: multi-item orders that arrive incomplete. We recommend that Olist keep delivery promises realistic and plan for peaks, track each parcel rather than each order, monitor product quality seller by seller, and use LLM theme extraction with provenance and human spot checks.
