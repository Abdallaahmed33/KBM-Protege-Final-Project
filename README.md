<div align="center">

# 🛍️ Online Shopping System Ontology

### A semantic model for an Egyptian online marketplace

**Explore the domain. Connect the entities. Query the knowledge.**

<br>

<img src="https://img.shields.io/badge/OWL-2-7B2FF7?style=for-the-badge" alt="OWL 2" />
<img src="https://img.shields.io/badge/Built%20with-Prot%C3%A9g%C3%A9-2669B3?style=for-the-badge" alt="Built with Protégé" />
<img src="https://img.shields.io/badge/Queries-SPARQL-E97627?style=for-the-badge" alt="SPARQL" />
<img src="https://img.shields.io/badge/Format-RDF%2FXML-4B5563?style=for-the-badge" alt="RDF/XML" />

<br>

<a href="#-explore-the-project">Explore</a> ·
<a href="#-the-domain">The domain</a> ·
<a href="#-run-it-in-protégé">Run it</a> ·
<a href="#-project-files">Project files</a>

</div>

---

## ✨ Explore the project

The **Online Shopping System Ontology** represents the knowledge behind an online marketplace: who sells, what is listed, how products are grouped, and how orders move through payment and shipment.

Open the OWL file in Protégé to browse the model, run a reasoner, and try the included DL Query and SPARQL examples.

<div align="center">
  <img src="class_hierarchy.png" alt="Illustrated class hierarchy for the Online Shopping System ontology" width="900">
  <br>
  <sub>Class hierarchy illustration · <a href="OnlineShopping_OntoGraf.graph">Open the saved OntoGraf layout</a></sub>
</div>

## 🧭 The domain

The ontology brings together the main marketplace concepts and their connections:

```mermaid
classDiagram
    MarketplaceActor <|-- Customer
    MarketplaceActor <|-- Seller

    Product <|-- ElectronicProduct
    Product <|-- ClothingProduct
    Product <|-- GroceryProduct

    Customer "1" --> "*" Order : places
    Seller "1" --> "*" Product : sells
    Product "*" --> "1" Category : belongs to
    Category "1" --> "*" Category : subcategory of
    Order "1" --> "*" OrderItem : contains
    OrderItem "*" --> "1" Product : references
    Order "1" --> "0..1" Payment : has
    Order "1" --> "0..1" Shipment : has
```

The model also includes product and order details such as names, prices in EGP, order dates, quantities, payment methods, shipment status, and tracking numbers.

## 🔎 Query the knowledge base

### DL Query

Try these class expressions in Protégé’s **DL Query** tab:

| Expression | Finds |
| --- | --- |
| `LargeOrder` | Orders over 1,000 EGP |
| `PremiumCustomer` | Customers with at least three distinct orders |

Expected individuals are listed in [DLQueries.txt](DLQueries.txt) and the Arabic guide.

### SPARQL

Run the examples in [OnlineShoppingQueries.rq](OnlineShoppingQueries.rq):

- Orders with a total above 1,000 EGP, sorted from highest to lowest.
- Products assigned to the electronics category.

## 🚀 Run it in Protégé

1. Install [Protégé Desktop](https://protege.stanford.edu/).
2. Open [OnlineShoppingSystem.owl](OnlineShoppingSystem.owl).
3. Select **Reasoner → HermiT → Start reasoner** and check the ontology for consistency.
4. Open **DL Query** and try the expressions above.
5. Run the SPARQL examples in a SPARQL tab available in your Protégé setup.

> **Project data is fictional.** The ontology uses example marketplace data and EGP amounts.

## 📦 Project files

| File | What it’s for |
| --- | --- |
| [OnlineShoppingSystem.owl](OnlineShoppingSystem.owl) | Main ontology in RDF/XML |
| [Report Final.pdf](Report%20Final.pdf) | Project report |
| [OnlineShoppingQueries.rq](OnlineShoppingQueries.rq) | SPARQL examples |
| [DLQueries.txt](DLQueries.txt) | DL Query expressions and expected results |
| [OnlineShopping_OntoGraf.graph](OnlineShopping_OntoGraf.graph) | Saved graph layout for OntoGraf |
| [class_hierarchy.png](class_hierarchy.png) | Class hierarchy illustration |
| [START_HERE_AR.txt](START_HERE_AR.txt) | Arabic setup guide |

## 🧰 Technology

**OWL 2** · **RDF/XML** · **Protégé Desktop** · **HermiT** · **SPARQL**

---

<div align="center">
  <sub>Built as a Knowledgebase Management course project.</sub>
</div>

