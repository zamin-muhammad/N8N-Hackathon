Here are the three distinct samples with professional filenames and descriptions. These cover three common real-world scenarios: **Legacy Data Migration**, **CRM Sales Data**, and **User-Generated Content**.

---

### **Sample 1: Legacy Vendor Export**
**Filename:** `legacy_vendor_master_export.csv`

**Description:**
This represents a **"Legacy Vendor Master Data Export"** from an old ERP system (like SAP or Oracle) being prepared for cloud migration. It simulates a database where different procurement officers have entered company names over the last decade without a standardized style guide.

**What it tests:**
*   **Subsidiary Mapping:** Heavily tests if the system re-maps famous brands to legal parent entities (e.g., *Google* $\to$ *Alphabet Inc.*).
*   **Brand vs. Legal Entity:** Tests converting consumer brands (*Coca Cola*) into formal corporate structures (*The Coca-Cola Company*).
*   **Clerical Errors:** Targets common mistakes like using "and" instead of "&" and inconsistent periods.

**CSV Content:**
```csv
ID,Company Name,Industry,Country
1,google,Technology,United States
2,Amazon.com Inc,E-Commerce,United States
3,MICROSOFT CORPORATION,Technology,United States
4,Apple Inc.,Technology,United States
5,meta platforms,Social Media,United States
6,Tesla motors,Automotive,United States
7,netflix inc,Entertainment,United States
8,Alphabet Inc.,Technology,United States
9,NVIDIA corp,Technology,United States
10,JPMorgan Chase & Co.,Finance,United States
11,johnson and johnson,Healthcare,United States
12,Procter and Gamble Co,Consumer Goods,United States
13,Coca cola company,Beverages,United States
14,Walmart Inc.,Retail,United States
15,walt disney company,Entertainment,United States
```

---

### **Sample 2: M&A Target List**
**Filename:** `target_acquisition_list_Q3.csv`

**Description:**
This represents a **"Target Acquisition List"** exported from a CRM (like Salesforce or HubSpot). This data was manually typed by sales representatives who were rushing to enter deals. It contains notes and financial data, requiring the workflow to correctly identify the "Name" column among other text fields.

**What it tests:**
*   **CRM Messiness:** Handles "lazy" typing like all-caps (*ORACLE*) or all-lowercase (*salesforce*).
*   **Domain Names:** Tests if the workflow handles URLs entered as names (*airbnb.com*).
*   **Punctuation & Quotes:** Specifically tests how the workflow handles commas and quotes inside text fields (e.g., `'And' instead of '&'`).

**CSV Content:**
```csv
Target_Entity,Industry,Deal_Stage,Est_Valuation_M,Notes
salesforce.com inc,SaaS,Due Diligence,250000,Lowercase input
ORACLE CORPORATION,SaaS,Initial Contact,300000,All Caps + Unabbreviated Suffix
instagram,Social Media,Closed,0,Informal Name (Subsidiary check)
Uber Technologies,Logistics,Negotiation,85000,Missing Suffix (Inc.)
The Goldman Sachs Group,Finance,On Hold,120000,Perfectly Formatted
airbnb.com,Hospitality,Discovery,75000,Domain Name as Company Name
aws,Cloud Computing,Closed,0,Acronym (Should be Amazon)
Procter and Gamble,Consumer Goods,Outreach,350000,'And' instead of '&'
NVIDIA corp,Hardware,Due Diligence,2000000,Missing period in suffix
Snowflake Inc  ,Data,Negotiation,45000,Trailing whitespace issue
accenture plc,Consulting,Initial Contact,180000,Lowercase + Legal Suffix check
General Electric Company,Conglomerate,Discovery,110000,Verbose Suffix (Company -> Co.)
zoom video communications,Telecom,Outreach,20000,Lowercase + Missing Suffix
stripe,Fintech,On Hold,55000,Lowercase + No Suffix
Costco Wholesale,Retail,Negotiation,250000,Missing Suffix (Corp.)
```

---

### **Sample 3: Conference Attendees**
**Filename:** `conference_attendee_export_2024.csv`

**Description:**
This represents a **"Tech Conference Attendee Export"** from a ticketing platform (like Eventbrite). This is **User-Generated Content (UGC)**. Unlike employee data, this is typed by the public. It features "lazy lowercase," product names used as company names, and tricky punctuation usage.

**What it tests:**
*   **Lazy Lowercase:** Users often type their company name entirely in lowercase (*ibm, dell*).
*   **Product vs. Company:** Attendees often list the app they work on (*WhatsApp, YouTube*) rather than the parent company (*Meta, Alphabet*).
*   **Commas in Names:** Tests if the CSV parser correctly handles names wrapped in quotes, like `"Cisco Systems, Inc."`, without breaking the columns.

**CSV Content:**
```csv
Registrant_ID,Organization_Name,Job_Title,Ticket_Type,Source
CONF-001,whatsapp,Product Manager,VIP,Mobile App
CONF-002,Adobe Systems Incorporated,Designer,Standard,Web Form
CONF-003,IBM,CTO,Speaker,Direct Invite
CONF-004,ibm,Developer,Student,Web Form
CONF-005,Spotify AB,Audio Engineer,Standard,Partner Link
CONF-006,Palantir Technologies,Data Scientist,VIP,Referral
CONF-007,mckinsey & company,Consultant,Standard,Web Form
CONF-008,Shopify,E-commerce Lead,Standard,Newsletter
CONF-009,"Cisco Systems, Inc.",Network Eng,Standard,Corporate
CONF-010,intel corporation,Chip Designer,Speaker,Direct Invite
CONF-011,YouTube,Content Creator,Influencer,Social Media
CONF-012,Red Hat,DevOps Lead,Standard,Web Form
CONF-013,Sony Group,Executive,VIP,Corporate
CONF-014,dell technologies,SysAdmin,Standard,Web Form
CONF-015,SAP SE,Solution Architect,Standard,Partner Link
```