# Acumatica PO Inbound Monitoring

## 1. Project Background & Problem Analysis

The Procurement Team creates Purchase Orders (POs) in Acumatica ERP to purchase inventory from external vendors. Once the POs are created, the Warehouse Team needs visibility into the incoming deliveries to prepare for receiving activities.

However, the information needed by the Warehouse Team is stored in Acumatica. They need an easier way to track:

- Which POs are still being fulfilled by vendors.
- What inventory items are expected to arrive.
- How many items were ordered and how many have been received.
- How much quantity is still outstanding.
- When the items are expected to arrive at the warehouse.

Based on these requirements, I identified three main needs:

1. **Inbound Delivery Visibility:** Provide the Warehouse Team with information about incoming POs, including inventory details, quantities, and expected delivery dates.
2. **PO Fulfillment Tracking:** Keep track of received and outstanding quantities while separating completed POs from active ones.
3. **Delivery Schedule Monitoring:** Organize incoming POs based on their expected delivery dates so the Warehouse and Procurement Teams can easily identify upcoming deliveries.

To address these needs, I designed an integration between Acumatica ERP and Smartsheet using middleware for daily data synchronization. Smartsheet was then used to manage PO records, track fulfillment progress, and provide delivery-based reports through a central dashboard.

## 2. Solution Overview

The solution consists of three main components:

- **Acumatica ERP:** Source of Purchase Order and inbound delivery information, accessed through a Generic Inquiry (GI) and Web Service Endpoint.
- **Middleware:** Retrieves and synchronizes PO data from Acumatica to Smartsheet through a daily scheduled process.
- **Smartsheet:** Stores and manages PO records, separates completed POs, and provides delivery reports and a centralized monitoring dashboard.

## 3. System Process Flow

The following diagram illustrates the end-to-end process, from PO data retrieval in Acumatica to automated data synchronization, PO monitoring, and delivery reporting in Smartsheet.

![System Process Flow](diagram/system-process-flow.png)

## 4. Data Flow & Implementation

### 4.1 Acumatica Data Configuration

- Created a Generic Inquiry to retrieve Purchase Order fulfillment data.
- Applied a Branch Code filter to retrieve POs associated with the designated warehouse.
- Configured the Result Grid to include PO Number, PO Status, Inventory ID, Order Quantity, Received Quantity, Open Quantity, and Delivery Dates.
- Set up a Web Service Endpoint to expose the GI data for external access.

### 4.2 Middleware Integration

- Developed middleware to retrieve PO data from the Acumatica Web Service Endpoint.
- Configured a daily scheduled job to fetch the latest PO data.
- Used a combination of OrderNbr and LineNbr to identify individual PO records.
- Checked whether each record already existed in Smartsheet:
  - New records were inserted into Smartsheet.
  - Existing records were checked for changes in Open Quantity and Received Quantity.
  - Existing records were updated only when either quantity changed.
  - Records without quantity changes were skipped.

### 4.3 Smartsheet Data Management

- Created a main sheet named **PO Status Monitoring** to store incoming PO data.
- Configured Smartsheet automation to check PO completion whenever new data was added or existing data changed.
- Used Open Quantity as the completion indicator:
  - Open Quantity > 0: The PO remains in active monitoring.
  - Open Quantity = 0: The completed PO is moved to **PO Status Closed**.

### 4.4 Reports & Dashboard

Used **PO Status Monitoring** as the main data source for several delivery-based reports:

- **Delivery Today:** POs expected to arrive today.
- **Delivery Tomorrow:** POs expected to arrive tomorrow.
- **Delivery in Two Days:** POs expected to arrive in two days.
- **Upcoming Deliveries:** POs scheduled for upcoming dates.

Combined these reports into a central Smartsheet dashboard, allowing the Warehouse and Procurement Teams to monitor inbound deliveries from one place.

## 5. Data Fields

| Field | Description |
|---|---|
| PO Number | Purchase Order reference number |
| PO Status | Current Purchase Order status |
| Inventory ID | Inventory item or SKU ordered |
| Order Quantity | Total quantity ordered from the vendor |
| Received Quantity | Quantity already received through Goods Receipt (GR) |
| Open Quantity | Remaining quantity expected from the vendor |
| Delivery Dates | Expected delivery dates |

## 6. Outcome

- Automated daily synchronization of PO data from Acumatica to Smartsheet.
- Better visibility of incoming inventory and vendor delivery schedules.
- Centralized tracking of ordered, received, and outstanding quantities.
- Clear separation between active and completed POs.
- Delivery-based reports to help the Warehouse Team prepare for incoming goods.
- A centralized dashboard supporting daily inbound delivery monitoring for Warehouse and Procurement.

## 7. My Contribution

- Analyzed Warehouse and Procurement requirements for inbound PO monitoring.
- Designed the Acumatica Generic Inquiry and Web Service Endpoint for PO data retrieval.
- Developed middleware for scheduled data synchronization between Acumatica and Smartsheet.
- Implemented record identification and conditional update logic using OrderNbr and LineNbr.
- Designed Smartsheet data management and PO completion automation.
- Created delivery-based reports and a centralized monitoring dashboard.
