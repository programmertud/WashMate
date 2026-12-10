# Service Blueprint: WashMate

This service blueprint maps the end-to-end WashMate laundry pickup and delivery experience across six core process stages and all three required blueprint separation lines.

## Process Stages Covered
1. **Booking**
2. **Pickup**
3. **Washing**
4. **Quality Inspection**
5. **Delivery**
6. **Feedback**

---

## Complete Service Blueprint Matrix

| Blueprint Layer | 1. Booking | 2. Pickup | 3. Washing | 4. Quality Inspection | 5. Delivery | 6. Feedback |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **Customer Actions** | Explores packages, fills out booking form, and selects pickup slot. | Prepares laundry bag and hands it to WashMate rider. | Views simulated order progress on the Track Order page. | Awaits completion and delivery notification. | Receives clean, sealed laundry at doorstep or lobby. | Submits star rating and service comments. |
| **══ Line of Interaction ══** | *Digital reservation form submission* | *Doorstep handoff & bag weighing* | *Order status visibility* | *Pre-delivery readiness notice* | *Doorstep return handoff* | *Post-service feedback form* |
| **Frontstage (Visible Staff / UI)** | Website displays packages, pricing, and confirmation banner. | Rider greets customer, weighs bag, attaches order tag, and confirms delicate notes. | Tracking interface highlights current stage (*Washing and Drying*). | Staff prepares sealed, branded laundry bundle. | Rider delivers sealed bundle within chosen time window. | Customer support acknowledges feedback. |
| **══ Line of Visibility ══** | *Internal reservation log* | *Transit to laundry hub* | *Hub washing & folding floor* | *Internal QC checklist* | *Dispatch staging* | *Internal review log* |
| **Backstage (Invisible Operations)** | Coordinator logs booking and assigns pickup slot to route. | Rider transports tagged bags safely to the processing hub. | Staff sorts by color/fabric, washes, dries, and folds garments. | Supervisor audits cleanliness, dryness, item count, and fold neatness. | Dispatch team assigns return route and delivery sequence. | Management reviews ratings to spot bottlenecks or training needs. |
| **══ Line of Internal Interaction ══** | *Schedule & route coordination* | *Fleet & tagging supplies* | *Equipment & detergent inventory* | *QC standards & packaging stock* | *Delivery manifest* | *Service quality database* |
| **Support Processes** | Static HTML5/CSS3 web platform & schedule board. | Route planning sheets, digital scales, and waterproof order tags. | High-efficiency washers, dryers, and eco-friendly detergents. | Quality inspection checklist and moisture-safe packaging materials. | Delivery dispatch checklist and rider communication protocol. | Customer satisfaction log and staff coaching program. |

---

## Key Blueprint Lines Explained
1. **Line of Interaction:** Separates customer actions from direct frontstage interactions with the WashMate website or delivery staff.
2. **Line of Visibility:** Separates everything the customer can see (website UI, rider handoff, sealed package) from backstage hub operations (sorting, washing, QC auditing).
3. **Line of Internal Interaction:** Separates backstage laundry and delivery staff from the internal support systems, equipment maintenance, and inventory processes that enable smooth operations.
