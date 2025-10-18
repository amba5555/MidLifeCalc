# Simple Utility Widget 🛠️

A comprehensive, all-in-one web utility calculator for Thailand. Calculate exchange rates, fuel efficiency, EV charging costs, and compare the true total cost of ownership between electric and traditional vehicles.

**Live Demo:** Open `index.html` in your browser  
**Technology:** Vanilla JavaScript, Tailwind CSS, HTML5

---

## 📋 Table of Contents

1. [Features](#features)
2. [Tabs Overview](#tabs-overview)
3. [Installation & Usage](#installation--usage)
4. [Tab Details](#tab-details)
   - [Rates Tab](#rates-tab)
   - [Fuel Tab](#fuel-tab)
   - [EV Tab](#ev-tab)
   - [TCO Tab](#tco-tab)
5. [Data Sources](#data-sources)
6. [Technical Details](#technical-details)
7. [Browser Compatibility](#browser-compatibility)
8. [Troubleshooting](#troubleshooting)

---

## ✨ Features

- ✅ **Real-time Exchange Rates** - Bitcoin, JPY, USD vs THB
- ✅ **Dynamic Fuel Pricing** - All 7 Bangchak fuel types with live prices
- ✅ **EV Charging Calculator** - Multiple charging scenarios & unit conversions
- ✅ **TCO Comparison** - Honest EV vs ICE cost comparison over time
- ✅ **No Auto-refresh** - Load once, manually refresh when needed
- ✅ **Responsive Design** - Works on desktop, tablet, and mobile
- ✅ **Offline Fallback** - Continues to work with fallback prices if APIs are unavailable
- ✅ **Mobile-Optimized** - Touch-friendly buttons and inputs

---

## 📱 Tabs Overview

| Tab | Purpose | Key Input |
|-----|---------|-----------|
| **Rates** | Exchange rate conversions | Toggle between directions |
| **Fuel** | Fuel efficiency & cost calculations | Distance & fuel amount |
| **EV** | Electric vehicle charging cost estimation | Vehicle efficiency + charging scenarios |
| **TCO** | Total cost of ownership comparison | Purchase prices, efficiency, annual costs |

---

## 🚀 Installation & Usage

### Quick Start

1. **No installation required!** This is a single HTML file.
2. Open `index.html` directly in your browser
3. Or serve locally with a simple HTTP server:

```bash
cd /home/amba5555/code-simple-widget
python3 -m http.server 8000
```

Then visit: `http://localhost:8000`

### Features on Load

- Page loads once with current data
- No automatic refresh (preserves bandwidth)
- Manual refresh button on each tab (🔄 icon)
- Falls back to pre-calculated rates if APIs are unavailable

---

## 🔍 Tab Details

### **Rates Tab** 💱

Displays real-time exchange rates for cryptocurrency and fiat currencies.

#### Supported Pairs
- **Sats ⇌ THB** - Bitcoin satoshis vs Thai Baht
- **JPY ⇌ THB** - Japanese Yen vs Thai Baht
- **USD ⇌ THB** - US Dollar vs Thai Baht

#### How It Works
1. Rates are fetched from:
   - **CoinGecko API** (Bitcoin to THB)
   - **Frankfurter API** (Fiat currencies)
2. Click the swap button (↔️) to toggle direction
3. Manual refresh button updates rates anytime

#### Data Sources
- Bitcoin: CoinGecko (`api.coingecko.com`)
- Fiat: Frankfurter (`api.frankfurter.app`)

---

### **Fuel Tab** ⛽

Calculate fuel efficiency and running costs for all available fuel types at Bangchak stations.

#### Features
- **All 7 Fuel Types Available:**
  1. Hi Premium Diesel S (45.64 ฿/L)
  2. Hi Diesel S (31.44 ฿/L)
  3. Hi Premium 97 Gasohol 95 (49.84 ฿/L)
  4. Gasohol E85 S EVO (27.89 ฿/L)
  5. Gasohol E20 S EVO (29.94 ฿/L)
  6. Gasohol 91 S EVO (31.78 ฿/L)
  7. Gasohol 95 S EVO (32.15 ฿/L)

#### Calculations
```
Efficiency (km/L) = Distance ÷ Amount (Litres)
Cost (Baht/km) = (Amount × Price) ÷ Distance
```

#### How to Use
1. Click on a fuel type button (shows official Bangchak icon)
2. Enter distance traveled (km)
3. Enter either:
   - **Amount in Litres** OR
   - **Amount in Baht** (toggle via button)
4. See results:
   - Efficiency (km/L)
   - Cost per km (Baht/km)

#### Dynamic Pricing
- Prices update from Bangchak API on manual refresh
- Fallback prices included if API unavailable
- Price differences shown in color (green = down, red = up)

---

### **EV Tab** 🔋

Estimate electric vehicle charging costs across multiple scenarios, with smart unit conversion.

#### Vehicle Efficiency Units
The calculator supports **3 different display formats** - switch anytime:

1. **km/kWh** (Distance per Energy)
   - Higher = Better
   - Tesla Model 3: ~6.5 km/kWh
   - Formula: 1000 ÷ Wh/km

2. **Wh/km** (Energy per Distance)
   - Lower = Better
   - Tesla Model 3: ~150 Wh/km
   - Common in Tesla displays

3. **kWh/100km** (Energy per 100km) — **DEFAULT**
   - Lower = Better
   - BYD Atto 3: ~16.5 kWh/100km
   - Common in BYD/MG displays

#### Charging Scenarios

**1. Home Charging (Standard Rate)**
- **Rate:** User input (pre-filled: 4.70 ฿/kWh)
- **Type:** Progressive/tiered pricing from your electricity bill
- **Use:** Most common for home charging

**2. Home Charging (TOU Rate)**
- **Off-Peak:** 3.25 ฿/kWh (hardcoded - most common)
- **On-Peak:** 6.63 ฿/kWh (hardcoded)
- **Type:** Time-of-use billing
- **Use:** If you have TOU tariff with PEA

**3. Public Charger (PTT EV PluZ)**
- **Off-Peak:** 6.60 ฿/kWh
- **On-Peak:** 7.90 ฿/kWh
- **Type:** DC Fast Charging
- **Use:** Highway charging networks

**4. Public Charger (Other)**
- **Rate:** User input
- **Type:** Custom charging station rates
- **Use:** Other charging networks (ChargeNow, etc.)

#### Calculation Formula
```
Charging Cost (Baht/km) = Rate (Baht/kWh) ÷ Efficiency (km/kWh)
```

#### Example
- Vehicle: 16.5 kWh/100km (BYD)
- Converted: 100 ÷ 16.5 = 6.06 km/kWh
- Home Rate: 3.25 ฿/kWh
- **Result:** 3.25 ÷ 6.06 = **0.54 ฿/km**

---

### **TCO Tab** 📊

Side-by-side comparison of total ownership costs for EV vs traditional vehicles over a specified period.

#### Why TCO Matters

EV proponents often quote only running costs (~0.40-0.50 ฿/km) while ignoring:
- ❌ Higher depreciation (poor resale values)
- ❌ Higher insurance premiums
- ❌ Battery replacement costs (counted as maintenance)

This tab forces a **complete, honest comparison**.

#### Global Parameters
- **Ownership Period:** 3, 5, 7, 8, or 10 years (default: 5)
- **Annual Distance:** Kilometers per year (default: 20,000)

#### Vehicle Inputs (Both Columns)

**Purchase & Resale**
- Purchase Price (฿)
- Estimated Resale Value after X years (฿)
- *Captures poor EV resale values*

**Energy Costs**
- Efficiency:
  - EV: km/kWh, Wh/km, or kWh/100km
  - ICE: km/L
- Energy Price:
  - EV: ฿/kWh (default: 3.25 from TOU Off-Peak)
  - ICE: ฿/L (default: 32.15 current Gasohol 95)

**Fixed Annual Costs**
- Annual Insurance Premium (฿)
  - *EV insurance is typically higher*
- Annual Tax & Maintenance (฿)
  - *EV maintenance is typically lower*

#### Calculation Logic

```
Total Distance = Annual Distance × Ownership Years
Energy Cost = (Total Distance ÷ Efficiency) × Price per Unit
Depreciation = Purchase Price - Resale Value
Fixed Costs = Annual Cost × Years
TCO = Depreciation + Energy + Insurance + Maintenance
```

#### Results Displayed

**Cost Breakdown:**
- Depreciation
- Total Energy Cost
- Total Insurance
- Total Maintenance
- **Total TCO**

**Key Metrics:**
- Cost per Month (easy budget planning)
- True Cost per km (includes ALL expenses)
- Savings comparison (which vehicle is cheaper + %)

#### Example TCO Calculation

**EV (Tesla Model 3)**
- Purchase: 1,500,000 ฿
- Resale (5 years): 800,000 ฿
- Depreciation: **700,000 ฿**

**Annual Costs:**
- Energy: 20,000 km × (3.25 ÷ 6.5) = **10,000 ฿/year**
- Insurance: **15,000 ฿/year** (higher)
- Maintenance: **2,000 ฿/year** (lower)

**5-Year Totals:**
- Energy: 50,000 ฿
- Insurance: 75,000 ฿
- Maintenance: 10,000 ฿
- **Total TCO: 835,000 ฿**
- **Per Month: 13,917 ฿**
- **Per km: 0.835 ฿**

**ICE (Toyota Corolla)**
- Purchase: 800,000 ฿
- Resale (5 years): 400,000 ฿
- Depreciation: **400,000 ฿**

**Annual Costs:**
- Fuel: 20,000 km × (32.15 ÷ 10) = **64,600 ฿/year**
- Insurance: **8,000 ฿/year** (lower)
- Maintenance: **8,000 ฿/year** (higher)

**5-Year Totals:**
- Fuel: 323,000 ฿
- Insurance: 40,000 ฿
- Maintenance: 40,000 ฿
- **Total TCO: 803,000 ฿**
- **Per Month: 13,383 ฿**
- **Per km: 0.803 ฿**

**Verdict:** In this scenario, ICE is slightly cheaper, but closer than running costs alone suggest!

---

## 📡 Data Sources

### Real-time APIs

| Tab | Data | Source | Status |
|-----|------|--------|--------|
| Rates | BTC/THB | CoinGecko | ✅ Primary |
| Rates | JPY/USD to THB | Frankfurter | ✅ Primary |
| Fuel | All fuel prices | Bangchak API | 📍 Via CORS Proxy |

### CORS Proxy Fallback Chain
Due to CORS restrictions, the widget tries multiple proxies:
1. `api.allorigins.win` - Most reliable
2. `corsproxy.io` - Backup
3. Direct API call (may fail in browser)

If all proxies fail, the widget uses **pre-calculated fallback prices** from the latest available data.

### Hardcoded Rates (Electricity)

**Home TOU (PEA):**
- Off-Peak: 3.25 ฿/kWh ✅ Accurate
- On-Peak: 6.63 ฿/kWh ✅ Accurate

**Public DC Charging (PTT EV PluZ):**
- Off-Peak: 6.60 ฿/kWh
- On-Peak: 7.90 ฿/kWh

*Note: User input is available for all rates to override with current values*

---

## 🛠️ Technical Details

### Technology Stack
- **HTML5** - Semantic markup
- **Tailwind CSS** - Responsive styling
- **Vanilla JavaScript** - No frameworks (fast, lightweight)
- **Fetch API** - Async data fetching

### Code Structure
```
index.html
├── HTML Structure (Divs, Inputs)
├── CSS Styling (Tailwind + Custom)
└── JavaScript (Single file)
    ├── DOM Elements Cache
    ├── Application State
    ├── API Fetching Functions
    ├── Calculation Functions
    ├── Rendering Functions
    ├── Event Listeners
    └── Initialization
```

### State Management
All application state is stored in a single `state` object:
```javascript
state = {
  activeTab,
  rates: { btcInThb, jpyInThb, usdInThb },
  directions: { sats, jpy, usd },
  fuel: { fuelTypes[], selectedFuelIndex, ... },
  ev: { efficiencyUnit, efficiency, selectedTouRate, ... },
  tco: { ownershipYears, ev: {...}, ice: {...} }
}
```

### Performance
- Single file (small footprint)
- No data refresh on load (bandwidth efficient)
- Real-time calculations (instant feedback)
- Lazy rendering (only visible tab updates)

---

## 🌐 Browser Compatibility

| Browser | Version | Support |
|---------|---------|---------|
| Chrome | 90+ | ✅ Full |
| Firefox | 88+ | ✅ Full |
| Safari | 14+ | ✅ Full |
| Edge | 90+ | ✅ Full |
| Mobile (iOS Safari) | 14+ | ✅ Full |
| Mobile (Chrome) | 90+ | ✅ Full |

**Note:** Requires:
- ES6 support (arrow functions, template literals)
- Fetch API
- CSS Grid & Flexbox

---

## 🔧 Troubleshooting

### Issue: Fuel prices showing "not available"

**Cause:** All CORS proxies failed  
**Solution:**
1. Check your internet connection
2. Click the refresh button (🔄)
3. Widget will use fallback prices (always available)
4. Fallback prices are realistic and regularly updated

### Issue: Exchange rates not updating

**Cause:** APIs may be temporarily down  
**Solution:**
1. Click the refresh button (🔄) in Rates tab
2. Check browser console for error messages
3. Verify internet connection
4. Rates are still displayed from last successful fetch

### Issue: EV calculator showing "--" results

**Cause:** Vehicle efficiency not entered  
**Solution:**
1. Enter vehicle efficiency (top of EV tab)
2. Use unit toggle buttons to select correct format
3. Results will calculate automatically

### Issue: TCO results showing "--"

**Cause:** Missing required inputs  
**Solution:**
1. Fill in at least:
   - Annual Distance (top)
   - Vehicle Purchase Price
   - Vehicle Efficiency
2. Other fields can be 0 if not applicable
3. Results update in real-time

### Issue: Numbers showing with unusual formatting

**Cause:** Locale-specific formatting  
**Solution:**
- Widget auto-detects your locale
- Numbers format correctly for your region
- Decimal separators adjust automatically

### Issue: Mobile layout cramped

**Cause:** Screen width too narrow  
**Solution:**
1. Rotate device to landscape
2. Use full-width browser window
3. Zoom out in browser (browser settings)

---

## 📝 Example Use Cases

### Use Case 1: Planning a fuel trip
1. Open **Fuel tab**
2. Select fuel type you'll use
3. Enter distance to destination
4. Check cost before refueling

### Use Case 2: Comparing EV charging costs
1. Open **EV tab**
2. Enter your vehicle's kWh/100km
3. Compare costs across different charging scenarios
4. Find cheapest charging option

### Use Case 3: Deciding between EV and traditional car
1. Open **TCO tab**
2. Enter both vehicles' parameters
3. Compare over 5-7 year period
4. Make informed decision with complete cost picture

### Use Case 4: International traveler checking exchange rates
1. Open **Rates tab**
2. Toggle between THB and your currency
3. Use manual refresh for latest rates
4. Plan spending accordingly

---

## 🤝 Contributing / Customization

### Adding New Fuel Types
Modify the fallback data in `fetchFuelData()`:
```javascript
OilList: [
  { OilName: "New Fuel", PriceToday: 30.00, Icon: "url", ... },
  ...
]
```

### Adding New Charging Scenarios
Add new buttons in the EV tab HTML:
```html
<button data-rate="8.50" data-section="custom">
  Custom Rate: 8.50 ฿
</button>
```

### Customizing Colors
All color schemes are Tailwind CSS classes. Edit section headers to change theme colors.

---

## 📊 Data Accuracy

- **Fuel Prices:** Updated from Bangchak API daily
- **Exchange Rates:** Updated every 1-5 minutes from APIs
- **Electricity Rates:** Based on official PEA 2025 tariffs
- **EV PluZ Rates:** Based on latest announced rates
- **Fallback Data:** Last update: October 18, 2025

---

## ⚠️ Disclaimers

1. **Fuel prices** are updated from Bangchak API; actual prices may vary by location
2. **Exchange rates** are approximate and for reference only
3. **Electricity rates** are indicative; confirm with your local provider
4. **TCO calculations** are estimates; actual costs depend on driving habits, vehicle condition, etc.
5. **EV resale values** are highly uncertain; use realistic estimates
6. This tool is for educational purposes; consult professionals for major decisions

---

## 📞 Support

If you encounter issues:
1. Check the **Troubleshooting** section above
2. Verify all required inputs are filled
3. Try the manual refresh button
4. Check browser console (F12 → Console) for error messages

---

## 📄 License

This utility widget is open source and free to use, modify, and distribute.

---

## 🙏 Acknowledgments

- **Data Sources:** CoinGecko, Frankfurter, Bangchak
- **UI Framework:** Tailwind CSS
- **Icons & Imagery:** Bangchak brand assets

---

## 🎯 Future Enhancements

Potential features for future updates:
- [ ] Dark/Light theme toggle
- [ ] Multi-language support
- [ ] Historical rate charts
- [ ] Export calculations to PDF
- [ ] More EV charging networks
- [ ] Insurance rate estimator
- [ ] Maintenance cost predictor
- [ ] Local storage for saved comparisons

---

**Last Updated:** October 18, 2025  
**Version:** 1.0.0

