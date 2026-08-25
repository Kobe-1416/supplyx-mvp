# supplyx-mvp
Collective procurement platform prototype — lets independent local retailers pool stock orders to unlock bulk-buying power with suppliers, without losing their independence. One-day hackathon MVP.

# SupplyX

**Collective procurement for independent retailers.**

> What if independent local retailers could combine their buying power like a
> much larger chain — without giving up their independence?

SupplyX is a one-day hackathon MVP that proves a single idea: when
independent shops pool their stock procurement requests, they can unlock
supplier pricing that none of them could get alone.

---

## 🎯 North Star

Prove that independent local retailers can combine their procurement demand
into collective orders and connect those orders to suppliers.

Everything that doesn't directly serve that goal is out of scope for this
prototype (see [What this is not](#-what-this-is-not) below).

## ✨ The golden flow

1. **Shop A** logs in and submits a stock request (e.g. 20 × 10kg Rice)
2. **Shop B** logs in and submits a stock request for the same product (e.g. 30 × 10kg Rice)
3. SupplyX **aggregates** the demand across participating shops
4. SupplyX surfaces this as a single **collective procurement opportunity** (50 × Rice)
5. A **supplier** sees the aggregated request and confirms it
6. Each shop sees **its own** order status update to "Confirmed"
7. The **admin view** shows overall network activity — shops, suppliers, value, savings

**The magic moment:** multiple independent shops → one collective procurement
opportunity → real supplier engagement.

## 🖥️ Screens

| Screen | Role | Purpose |
|---|---|---|
| Login / Registration | Shop | Basic name, owner, location, login — no heavy auth |
| Shop Dashboard | Shop | Current/pending orders, available opportunities, order status, potential savings |
| Procurement Request | Shop | Pick a product + quantity, submit a request |
| Collective Order | Shop | Shop's own request, aggregate progress, estimated price/savings — **never** shows other shops' exact quantities |
| Supplier Dashboard | Supplier | Aggregated collective request, participating retailer count, accept/confirm |
| Order Tracking | Shop | Simple status trail: aggregated → confirmed → preparing → dispatched → delivered |
| Admin Dashboard | Admin | Network-level totals: shops, suppliers, active orders, procurement value, estimated savings, top products |

## 🗃️ Data model

```
SHOP                    PRODUCT                 SUPPLIER
- shop_id                - product_id             - supplier_id
- name                   - name                   - name
- location                - category

PROCUREMENT_REQUEST      COLLECTIVE_ORDER          ORDER_ITEM
- request_id              - order_id                - order_id
- shop_id                 - product_id              - shop_id
- product_id               - total_quantity          - quantity
- quantity                 - supplier_id
                            - status
```

Core relationship: **many shops → many requests → one collective order.**

## 🧪 Demo data

**Shops:** Mosh's Mini Market · Tyler's Corner Store · Kobe Mart · Bistro Convenience
**Products:** 10kg Rice · Cooking Oil · Maize Meal · Sugar · Soap

> ⚠️ All figures (procurement value, savings, order counts) shown in this
> prototype are fictional demo data for presentation purposes only — not
> validated real-world results.

## 🚫 What this is not

Deliberately out of scope for this build:

- Real payment processing or bank integrations
- GPS / live delivery tracking
- AI recommendations or chatbots
- Complex supplier bidding algorithms
- A mobile app
- Advanced notifications
- Blockchain
- A large product catalogue
- Enterprise-grade authentication
- Production-grade deployment infrastructure

If a proposed feature doesn't help prove collective procurement, it's v2.

## 🛠️ Built with

Prototyped with [Base44](https://base44.com) (AI-generated full-stack app —
frontend, backend, database, and hosting from a single prompt).

## 👥 Team

| Name | Focus |
|---|---|
| Kobe | Backend — API, architecture, auth, DB integration, collective-order logic, GitHub |
| Tyler | Frontend — shop login, shop dashboard, procurement screens |
| Mosh | Frontend — collective order screen, supplier dashboard, order tracking |
| Dikabelo | Product/Data/QA — requirements, business logic, DB design, testing, UX, docs, presentation |

## ✅ Definition of done

- [ ] Shop A submits a request (20 × Rice)
- [ ] Shop B submits a request (30 × Rice)
- [ ] SupplyX recognizes a collective procurement opportunity
- [ ] Supplier sees the aggregated 50 × Rice order
- [ ] Supplier confirms
- [ ] Shop A sees "Your order: 20 × Rice — Confirmed"
- [ ] Shop B sees "Your order: 30 × Rice — Confirmed"
- [ ] Admin sees "2 participating shops, 50 units collectively procured"

---

*SupplyX — proving that independent retailers can buy together without giving up their independence.*
