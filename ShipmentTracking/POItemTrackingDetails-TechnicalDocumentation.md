# POItemTrackingDetails — Enterprise Technical Documentation

## 1) Overview

### Purpose
`POItemTrackingDetails` is a WebForms popup module used to manage Purchase Order tracking records for fulfillment operations.

It supports three functional modes:
- `SHIPMENT`
- `INVOICE`
- `DELIVERY RECEIPT`

### Scope
This documentation covers:
- UI behavior in `POItemTrackingDetails.aspx`
- Server-side orchestration in `POItemTrackingDetails.aspx.cs`
- Integration with business-tier/data-tier APIs
- Validation, workflow, and maintenance concerns

### Usage Context
The page is typically opened as a popup with query parameters (`vcid`, `poid`, `poitemid`, `Behaviour`, etc.).
Common actions:
- View existing tracking rows
- Add or edit a tracking record
- Delete selected tracking rows
- Upload tracking or delivery receipt artifacts

---

## 2) High-Level Design (HLD)

### 2.1 Architecture
The module follows classic WebForms architecture:
- **Presentation**: ASPX + JavaScript/jQuery
- **Application orchestration**: Code-behind event handlers
- **Business access**: `VSPOItemTracking`, `VSBizCommon`, list metadata services
- **Persistence**: business-tier abstractions over database
- **File handling**: `usrGeneralUpload` + configured upload/view paths

```mermaid
flowchart LR
    U[User] --> UI[ASPX + JavaScript]
    UI --> CB[POItemTrackingDetails.aspx.cs]
    CB --> BO[Business Tier\nVSPOItemTracking / VSBizCommon]
    BO --> DAL[Data Access Layer]
    DAL --> DB[(Database)]
    UI --> UP[usrGeneralUpload]
    UP --> FS[(File Storage)]
    UI --> WM[Static WebMethods]
    WM --> CB
```

### 2.2 Major Components
- **Tracking Form Panel**
  - Shipment/Invoice/Delivery mode switching
  - Input capture and client validation
- **Tracking Grid (`gvList`)**
  - Dynamic columns from list metadata
  - Select/edit/delete interactions
- **Upload Integration**
  - Delivery image handling
  - Upload wizard launch for tracking uploads
- **Packing Slip Mode**
  - Query-string-driven UI restrictions
  - AJAX prefill using WebMethods

### 2.3 Key Dependencies
- `VSPOItemTracking`
- `VSBizCommon`
- `VSListDefinition`, `VSListColumn`
- `VSGridView`
- `usrGeneralUpload`
- `Newtonsoft.Json`

### 2.4 Configuration Dependencies
- `ShowOemProjectDeliveryDateFor`
- `DeliveryReceiptFor`
- `BOFileViewPath`
- `BOFileUploadPath`
- `UploadWizardUrl`

---

## 3) Low-Level Design (LLD)

## 3.1 Page and State Model
### Query Inputs
- `vcid`, `poid`, `poitemid`, `Behaviour`, `userid`
- `IsPackingSlip`, `POITEMTRACKID`, `lname`, `ltype`

### State Containers
- Hidden fields: `hdUpdateFlag`, `PackingSlipFlag`, `PSupdateSuccessfully`, `PSupdateSaveandNew`, `hdOldQty`
- `ViewState`: `POITEMTRACKID`, `IMGNAME`, old values

## 3.2 Core Class
### `POItemTrackingDetails : System.Web.UI.Page`
Primary responsibilities:
- Page lifecycle coordination (`Page_Load`)
- Bind and manage grid/list controls
- Create/update/delete tracking via business layer
- Handle packing-slip WebMethods and upload events

## 3.3 Method-Level Breakdown

### Initialization
- `Page_Load(...)`
  - Binds validation scripts
  - Initializes dropdowns/grid on first load
  - Wires upload events
  - Applies reseller-based field visibility
- `SetVisibilityOfExtraFields()`
  - Shows/hides OEM/Project/DeliveryDate rows

### Data Binding
- `GenerateGrid()`
  - Builds `gvList` columns dynamically from list metadata
- `FillGridData()`
  - Reads tracking rows via `VSPOItemTracking.GetListDataSet()`
- `FillSkuCombo()`, `FillSkuCombo2()`
  - Binds SKU list controls
- `FillCarrierCombo()`
  - Binds carrier dropdown
- `loadTimes()`
  - Creates 15-minute delivery-time slots

### Save/Update
- `btnSave_Click(...)`
- `btnSaveNew_Click(...)`
  - Resolve add/update mode
  - Map UI fields to `VSPOItemTracking`
  - Determine tracking type (`getTrackingType()`)
  - Handle delivery receipt multi-SKU logic
  - Prevent duplicates via `CheckIfPOItemTrackRecordExists()`
  - Execute `Create()`/`Update()`
  - Rebind controls

### Edit/Delete
- `GridRowCommand(...)` -> `ShowSelectedRow(int rowIdx)`
  - Prefills controls for selected record
  - Sets update mode
- `btnDelete_Click(...)`
  - Deletes checked rows by `POITEMTRACKID`

### Upload/Image
- `SetValuesForImage(...)`
- `OnUploadLogoBtnClick(...)`
- `RemoveImage(...)`

### Packing Slip WebMethods
- `ShowSelectedRowRBO(...)`
- `CarrierDDLPackingSlip(...)`

---

## 4) Detailed Workflow (Step-by-Step)

1. Popup opens with query context.
2. `Page_Load` initializes form controls and grid.
3. User chooses operation:
   - Add new
   - Edit existing grid row
   - Delete selected rows
   - Upload
4. JavaScript validation executes before save.
5. Save handler maps UI input to business object.
6. For create:
   - Duplicate check runs.
   - Record is created if unique.
7. For update:
   - Existing record is updated.
8. Delivery receipt mode iterates selected SKUs and handles image/date-time data.
9. Grid and dropdowns refresh.
10. In packing-slip scenarios, popup close/reload behavior is controlled via hidden flags.

---

## 5) Diagrams (Mermaid)

### 5.1 Sequence Diagram
```mermaid
sequenceDiagram
    participant User
    participant UI as ASPX/JS
    participant CB as CodeBehind
    participant BO as VSPOItemTracking
    participant DB as Database

    User->>UI: Open popup + enter data
    UI->>CB: Postback (Save)
    CB->>CB: Resolve tracking type and mode
    alt Create
        CB->>BO: CheckIfPOItemTrackRecordExists()
        BO->>DB: Read for duplicate
        alt Not Exists
            CB->>BO: Create()
            BO->>DB: Insert
        else Exists
            CB-->>UI: Duplicate alert
        end
    else Update
        CB->>BO: Update()
        BO->>DB: Update
    end
    CB->>BO: GetListDataSet()
    BO->>DB: Select latest list
    CB-->>UI: Rebind grid + controls
```

### 5.2 End-to-End Flowchart
```mermaid
flowchart TD
    A[Open POItemTrackingDetails] --> B[Page_Load]
    B --> C{IsPostBack?}
    C -->|No| D[Bind SKU, Carrier, Time, Grid]
    C -->|Yes| E[Handle event]
    D --> F[User action]
    E --> F
    F --> G{Action}
    G -->|Add/Edit| H[Validate input]
    G -->|Delete| I[Delete selected rows]
    G -->|Upload| J[Open upload wizard]
    H --> K{Valid?}
    K -->|No| L[Show error]
    K -->|Yes| M[Save handler]
    M --> N{Create or Update}
    N -->|Create| O[Duplicate check + Create]
    N -->|Update| P[Update]
    O --> Q[Rebind grid]
    P --> Q
    I --> Q
    Q --> R[Done]
```

---

## 6) Database Interactions and Queries

> Note: SQL text is not present in this page; database calls are abstracted behind business/data layers.

### 6.1 Read Operations
- `VSPOItemTracking.GetListDataSet()`
  - Used by grid binding and row edit prefill
- `VSBizCommon.GetPOItemSkus(...)`
  - Fetch SKU and quantity context
- `VSPOItemTracking.ReadCarrierMethods(...)`
  - Fetch carrier list
- `VSListDefinition.Load(...)` and `VSListColumn.GetList(...)`
  - Fetch list/grid metadata

### 6.2 Write Operations
- `VSPOItemTracking.Create()`
- `VSPOItemTracking.Update()`
- `VSPOItemTracking.Delete()`
- `VSPOItemTracking.AddtoShipmentCarrier(...)`

### 6.3 Data Integrity Guards
- Duplicate prevention: `CheckIfPOItemTrackRecordExists()`
- Quantity threshold checks in client logic
- Required field checks by tracking type

---

## 7) Error Handling and Logging Strategy

### Server-Side
- Try/catch in key handlers (`Page_Load`, save/delete/grid events).
- Logging via:
  - `VSException.LogException(...)`
  - `VSCommon.LogException(...)`

### Client-Side
- Validation errors surfaced using `alert(...)`.
- Submit is blocked on validation failure.
- AJAX errors in packing slip mode show fallback alert.

### Observed Gaps
- Mixed logging API usage.
- Error messages are mostly UI alerts without unified error model.

---

## 8) Edge Cases and Validations

### Functional Edge Cases
- Tracking type not selected.
- Shipment entered without required carrier/tracking context.
- Shipped quantity exceeds line-item availability.
- `Select All SKUs` with invalid shipped quantity mode.
- Delivery receipt saved without image/date/time/sku selection.
- Non-standard carrier handling (`Other`) and duplicate carrier names.
- Packing slip mode with hidden grid and restricted controls.

### Validation Coverage
- Client-side JS validates:
  - required fields by mode
  - quantity consistency
  - URL format
  - OEM/Project character restrictions
- Server-side mapping guards null/empty fields and convert operations.

---

## 9) Performance Considerations

### Current Behavior
- Grid and dropdowns are rebound frequently after operations.
- Save handlers contain repeated logic (save and save-new).
- RowDataBound builds tracking links per row with string operations.

### Potential Impacts
- Extra server processing for repeated full rebinds.
- Increased maintenance cost due to duplication.
- Higher latency in large grids or high-frequency popup usage.

### Practical Optimizations
- Consolidate shared save logic into a single private method.
- Reduce redundant control rebinds where state is unchanged.
- Cache static lookup data where safe (e.g., carriers/time slots).
- Consider efficient string building in row link generation.

---

## 10) Suggestions for Improvement

### Short-Term (Low Risk)
1. Extract common code from `btnSave_Click` and `btnSaveNew_Click`.
2. Standardize exception logging API and message format.
3. Centralize repeated date parsing and field mapping helpers.
4. Add server-side guard clauses for critical required-field checks.

### Medium-Term
1. Introduce a request DTO and validation service for save operations.
2. Isolate tracking-type-specific behavior using strategy/helper classes.
3. Encapsulate packing-slip logic into dedicated methods.
4. Improve user feedback with structured validation summaries.

### Long-Term (Modernization)
1. Gradually reduce heavy ViewState/hidden-field coupling.
2. Move toward service-based APIs for CRUD operations.
3. Evaluate migration path from WebForms module to modern UI stack.

---

## 11) Developer Onboarding Notes

### Where to Start
1. Read `Page_Load` and initialization helpers.
2. Trace `btnSave_Click` and `btnSaveNew_Click`.
3. Understand `ShowSelectedRow` for edit flow.
4. Review JavaScript `Validation()` and packing-slip block.
5. Confirm grid metadata flow in `GenerateGrid()`.

### Must-Test Scenarios
- Shipment create/update/delete
- Invoice create/update/delete
- Delivery receipt with multi-SKU + image
- Packing slip modes (`IsPackingSlip=Y` and `IsPackingSlip=N`)
- Reseller feature toggles for extra fields and delivery option

### Maintenance Rule of Thumb
When changing business rules, update **both**:
- client-side validation JavaScript, and
- server-side save/update mapping logic.

---

## 12) Quick Reference

### Main Files
- `VARStreet.XC.BO/Enterprise/POItemTrackingDetails.aspx`
- `VARStreet.XC.BO/Enterprise/POItemTrackingDetails.aspx.cs`

### Main Entities/Services
- `VSPOItemTracking`
- `VSBizCommon`
- `VSListDefinition` / `VSListColumn`
- `usrGeneralUpload`

### Main Tracking Types
- `SHIPMENT`
- `INVOICE`
- `DELIVERY RECEIPT`
