# Online Shopping System Ontology

<p align="center">
  <strong>A Protégé knowledge base for an online marketplace</strong><br>
  Classes, relationships, example data, and semantic queries for a small e-commerce domain.
</p>

<p align="center">
  <img src="class_hierarchy.png" alt="Class hierarchy for the Online Shopping System ontology" width="820">
</p>

## About

This project models the main parts of an online shopping system: customers, sellers, products, categories, orders, payments, and shipments. It is built as an OWL ontology in RDF/XML and can be opened in Protégé.

The example marketplace data is fictional. Prices and order totals use EGP.

## What’s included

| File | Description |
| --- | --- |
| [OnlineShoppingSystem.owl](OnlineShoppingSystem.owl) | Main OWL ontology |
| [Report Final.pdf](Report%20Final.pdf) | Project report |
| [OnlineShoppingQueries.rq](OnlineShoppingQueries.rq) | SPARQL query examples |
| [DLQueries.txt](DLQueries.txt) | DL Query examples and expected individuals |
| [OnlineShopping_OntoGraf.graph](OnlineShopping_OntoGraf.graph) | Saved OntoGraf layout |
| [class_hierarchy.png](class_hierarchy.png) | Class hierarchy illustration |
| [START_HERE_AR.txt](START_HERE_AR.txt) | Setup and usage guide in Arabic |

## Open and explore

1. Install [Protégé Desktop](https://protege.stanford.edu/).
2. Open `OnlineShoppingSystem.owl`.
3. Start the **HermiT** reasoner and check that the ontology is consistent.
4. Open **DL Query** and try the examples in [DLQueries.txt](DLQueries.txt).
5. Run the queries in [OnlineShoppingQueries.rq](OnlineShoppingQueries.rq) in a SPARQL tab. The available tab depends on your Protégé setup.

## Example queries

The DL Query file includes:

- `LargeOrder` — finds orders with totals above 1,000 EGP.
- `PremiumCustomer` — finds customers with at least three distinct orders.

The SPARQL file includes a query for orders above 1,000 EGP and another for products assigned to the electronics category. Expected results are documented in [START_HERE_AR.txt](START_HERE_AR.txt).

## Built with

- OWL 2
- RDF/XML
- Protégé Desktop
- HermiT reasoner
- SPARQL

---

For the detailed walkthrough and expected query results, see the [Arabic project guide](START_HERE_AR.txt).
