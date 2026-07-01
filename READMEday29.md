# Day29
Build Operation Lifeline: Supply Chain Crisis Lab
[Operation_Lifeline_Supply_Chain_Crisis_Lab.html](https://github.com/user-attachments/files/29553064/Operation_Lifeline_Supply_Chain_Crisis_Lab.html)<img width="2318" height="1420" alt="Image 01-07-26 at 6 53 PM" src="https://github.com/user-attachments/assets/281a946f-ed39-48c8-8d87-41752809a67b" />
<img width="2368" height="1550" alt="Image 01-07-26 at 6 53 PM" src="https://github.com/user-attachments/assets/80be3796-46e5-4998-b585-a3d35993d9af" />
<img width="2376" height="1444" alt="Image 01-07-26 at 6 54 PM" src="https://github.com/user-attachments/assets/c9666049-377f-4d8c-9304-2dd6ad12be41" />
<img width="2296" height="1390" alt="Image 01-07-26 at 6 54 PM" src="https://github.com/user-attachments/assets/077ce204-ae27-4299-94dc-81326af4cb5a" />
<img width="2242" height="836" alt="Image 01-07-26 at 6 54 PM" src="https://github.com/user-attachments/assets/ebd0b3f7-a55a-47e8-8862-a1de58f80126" />
<img width="2302" height="1510" alt="Image 01-07-26 at 6 55 PM" src="https://github.com/user-attachments/assets/20816392-5547-4589-86e7-6743f3b40ce6" />
<img width="2346" height="1536" alt="Image 01-07-26 at 6 55 PM" src="https://github.com/user-attachments/assets/efbba427-f7df-4d3e-9d7f-e286032ddc16" />
<img width="2334" height="1146" alt="Image 01-07-26 at 6 55 PM (1)" src="https://github.com/user-attachments/assets/5aa7c550-f180-4dae-bc0e-aaf7b26696f5" />
<img width="2300" height="1148" alt="Image 01-07-26 at 7 05 PM" src="https://github.com/user-attachments/assets/780deecf-070f-42f2-afd1-a3c9c9d510df" />
<img width="2260" height="1510" alt="Image 01-07-26 at 7 06 PM" src="https://github.com/user-attachments/assets/e0482b03-1a10-4d01-b361-1b536cc2fd31" />
<img width="2318" height="1420" alt="Image 01-07-26 at 6 53 PM" src="https://github.com/user-attachments/assets/7efcee03-8317-41bf-a42a-d646b7d3d4fe" />
<img width="2368" height="1550" alt="Image 01-07-26 at 6 53 PM" src="https://github.com/user-attachments/assets/2d6e886b-40e5-4dbb-bd25-1b1d95bcf287" />
<img width="2376" height="1444" alt="Image 01-07-26 at 6 54 PM" src="https://github.com/user-attachments/assets/489f82c4-e8c1-4790-b4cd-496eb9cd9b61" />
<img width="2296" height="1390" alt="Image 01-07-26 at 6 54 PM" src="https://github.com/user-attachments/assets/69401161-0ab9-46d5-9626-6253833ad39b" />
<img width="2242" height="836" alt="Image 01-07-26 at 6 54 PM" src="https://github.com/user-attachments/assets/08bdfbea-00ba-4e3d-b9ab-00f15595bb1f" />
<img width="2302" height="1510" alt="Image 01-07-26 at 6 55 PM" src="https://github.com/user-attachments/assets/93096685-d553-4756-a358-baeda72819ed" />
<img width="2346" height="1536" alt="Image 01-07-26 at 6 55 PM" src="https://github.com/user-attachments/assets/0b2e72dd-beb7-4419-ae79-e8d1ae6afdf6" />
<img width="2334" height="1146" alt="Image 01-07-26 at 6 55 PM (1)" src="https://github.com/user-attachments/assets/0483e2b2-e150-4bd8-a321-898e12981c73" />
<img width="2300" height="1148" alt="Image 01-07-26 at 7 05 PM" src="https://github.com/user-attachments/assets/6768d640-4064-4e2f-8558-ac7be4e93bbf" />
<img width="2260" height="1510" alt="Image 01-07-26 at 7 06 PM" src="https://github.com/user-attachments/assets/e951aba4-1807-4fa2-bcf3-596863d8b4bb" />

<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8" />
<meta name="viewport" content="width=device-width, initial-scale=1.0" />
<title>Operation Lifeline: Supply Chain Crisis Lab</title>
<script crossorigin src="https://unpkg.com/react@18/umd/react.development.js"></script>
<script crossorigin src="https://unpkg.com/react-dom@18/umd/react-dom.development.js"></script>
<script src="https://unpkg.com/@babel/standalone/babel.min.js"></script>
<style>
  :root{
    --bg-0:#0a0e17;
    --bg-1:#0f1522;
    --bg-2:#141b2b;
    --card:#161e30;
    --card-hover:#1c2538;
    --border:#232d42;
    --accent:#4f7cff;
    --accent-2:#22d3ee;
    --good:#22c55e;
    --warn:#f59e0b;
    --bad:#ef4444;
    --text:#e7ecf7;
    --text-dim:#9aa7c2;
    --text-dimmer:#6b7690;
    --radius:16px;
    --shadow: 0 10px 30px rgba(0,0,0,0.45);
  }
  * { box-sizing: border-box; }
  html,body{ height:100%; }
  body{
    margin:0;
    background: radial-gradient(1200px 600px at 10% -10%, #16213a 0%, transparent 60%),
                radial-gradient(1200px 600px at 110% 10%, #1a2540 0%, transparent 55%),
                var(--bg-0);
    color: var(--text);
    font-family: 'Segoe UI', -apple-system, BlinkMacSystemFont, Roboto, Helvetica, Arial, sans-serif;
    min-height:100vh;
  }
  #root{ min-height:100vh; }
  .app-shell{
    max-width: 1100px;
    margin: 0 auto;
    padding: 28px 20px 80px;
  }
  .topbar{
    display:flex;
    align-items:center;
    justify-content:space-between;
    margin-bottom: 24px;
    flex-wrap: wrap;
    gap:10px;
  }
  .brand{
    display:flex;
    align-items:center;
    gap:10px;
    font-weight:700;
    letter-spacing:0.3px;
    color:var(--text);
  }
  .brand .dot{
    width:10px;height:10px;border-radius:50%;
    background: linear-gradient(135deg, var(--accent), var(--accent-2));
    box-shadow: 0 0 12px var(--accent);
  }
  .stage-pill{
    font-size:12px;
    color: var(--text-dim);
    background: var(--bg-2);
    border:1px solid var(--border);
    padding:6px 12px;
    border-radius:999px;
  }
  .progress-track{
    display:flex;
    gap:6px;
    margin-bottom: 30px;
  }
  .progress-seg{
    flex:1;
    height:6px;
    border-radius:4px;
    background: var(--border);
    overflow:hidden;
  }
  .progress-seg .fill{
    height:100%;
    background: linear-gradient(90deg, var(--accent), var(--accent-2));
    transition: width 0.6s ease;
  }
  h1,h2,h3,h4{ margin:0 0 8px 0; font-weight:700; }
  h1{ font-size: 34px; letter-spacing: -0.5px; }
  h2{ font-size: 24px; letter-spacing: -0.3px; }
  h3{ font-size: 18px; }
  p{ line-height:1.55; color: var(--text-dim); margin: 0 0 14px 0; }
  .card{
    background: linear-gradient(180deg, var(--card), var(--bg-2));
    border: 1px solid var(--border);
    border-radius: var(--radius);
    padding: 22px;
    box-shadow: var(--shadow);
    transition: transform 0.25s ease, border-color 0.25s ease, box-shadow 0.25s ease;
  }
  .card:hover{
    transform: translateY(-3px);
    border-color: #2c3a5c;
  }
  .grid{
    display:grid;
    gap: 16px;
  }
  .grid-2{ grid-template-columns: repeat(2, 1fr); }
  .grid-3{ grid-template-columns: repeat(3, 1fr); }
  .grid-4{ grid-template-columns: repeat(4, 1fr); }
  @media (max-width: 900px){
    .grid-2, .grid-3, .grid-4{ grid-template-columns: repeat(2, 1fr); }
  }
  @media (max-width: 600px){
    .grid-2, .grid-3, .grid-4{ grid-template-columns: 1fr; }
  }
  .stat-card{
    display:flex;
    flex-direction:column;
    gap:6px;
  }
  .stat-label{
    font-size: 12px;
    text-transform: uppercase;
    letter-spacing: 0.6px;
    color: var(--text-dimmer);
    font-weight:600;
  }
  .stat-value{
    font-size: 22px;
    font-weight: 700;
    color: var(--text);
  }
  .stat-sub{
    font-size: 12px;
    color: var(--text-dim);
  }
  button{
    font-family: inherit;
    cursor:pointer;
  }
  .btn{
    background: linear-gradient(135deg, var(--accent), #3a5fd9);
    color: white;
    border: none;
    padding: 14px 26px;
    border-radius: 12px;
    font-size: 15px;
    font-weight: 600;
    letter-spacing: 0.2px;
    transition: transform 0.15s ease, box-shadow 0.15s ease, opacity 0.15s ease;
    box-shadow: 0 6px 18px rgba(79,124,255,0.35);
  }
  .btn:hover{ transform: translateY(-2px); box-shadow: 0 10px 24px rgba(79,124,255,0.45); }
  .btn:active{ transform: translateY(0px) scale(0.98); }
  .btn:disabled{ opacity:0.4; cursor:not-allowed; transform:none; box-shadow:none; }
  .btn-secondary{
    background: var(--bg-2);
    color: var(--text);
    border: 1px solid var(--border);
    box-shadow:none;
  }
  .btn-secondary:hover{ border-color: var(--accent); box-shadow: 0 6px 16px rgba(79,124,255,0.15); }
  .btn-block{ width:100%; }
  .choice-card{
    background: var(--bg-2);
    border: 1px solid var(--border);
    border-radius: 14px;
    padding: 18px;
    text-align:left;
    color: var(--text);
    transition: all 0.2s ease;
    display:flex;
    flex-direction:column;
    gap:8px;
  }
  .choice-card:hover{
    border-color: var(--accent);
    background: #182036;
    transform: translateY(-2px);
  }
  .choice-card.selected{
    border-color: var(--accent-2);
    background: linear-gradient(135deg, rgba(79,124,255,0.15), rgba(34,211,238,0.08));
    box-shadow: 0 0 0 1px var(--accent-2) inset;
  }
  .choice-card.disabled{
    opacity: 0.4;
    cursor:not-allowed;
  }
  .choice-title{ font-weight:700; font-size:15px; }
  .choice-desc{ font-size: 13px; color: var(--text-dim); line-height:1.5; }
  .tag{
    display:inline-block;
    font-size:11px;
    font-weight:700;
    text-transform:uppercase;
    letter-spacing:0.5px;
    padding: 4px 10px;
    border-radius: 999px;
    background: rgba(79,124,255,0.15);
    color: var(--accent-2);
    border: 1px solid rgba(79,124,255,0.3);
    width: fit-content;
  }
  .tag.bad{ background: rgba(239,68,68,0.15); color:#f87171; border-color: rgba(239,68,68,0.3); }
  .tag.warn{ background: rgba(245,158,11,0.15); color:#fbbf24; border-color: rgba(245,158,11,0.3); }
  .tag.good{ background: rgba(34,197,94,0.15); color:#4ade80; border-color: rgba(34,197,94,0.3); }
  .bar-row{ margin-bottom: 16px; }
  .bar-row-top{
    display:flex;
    justify-content:space-between;
    font-size:13px;
    margin-bottom:6px;
  }
  .bar-row-top .name{ color: var(--text-dim); font-weight:600; }
  .bar-row-top .val{ color: var(--text); font-weight:700; }
  .bar-outer{
    height:10px;
    border-radius:6px;
    background: var(--bg-2);
    border: 1px solid var(--border);
    overflow:hidden;
  }
  .bar-inner{
    height:100%;
    border-radius:6px;
    transition: width 1s cubic-bezier(.22,.9,.34,1);
  }
  .why-box{
    background: rgba(79,124,255,0.07);
    border: 1px solid rgba(79,124,255,0.25);
    border-radius: 12px;
    padding: 14px 16px;
    font-size: 13px;
    color: #c9d5f5;
    margin-bottom: 16px;
    line-height:1.6;
  }
  .why-box b{ color: var(--accent-2); }
  .divider{
    height:1px;
    background: var(--border);
    margin: 22px 0;
  }
  .flex{ display:flex; }
  .flex-between{ display:flex; justify-content:space-between; align-items:center; }
  .flex-gap{ gap:12px; }
  .center{ text-align:center; }
  .footer-nav{
    display:flex;
    justify-content:flex-end;
    gap: 12px;
    margin-top: 24px;
  }
  .badge-round{
    width:36px; height:36px;
    border-radius:50%;
    background: var(--bg-2);
    border:1px solid var(--border);
    display:flex; align-items:center; justify-content:center;
    font-weight:700;
    font-size:14px;
    color: var(--accent-2);
    flex-shrink:0;
  }
  .fade-in{
    animation: fadeIn 0.5s ease;
  }
  @keyframes fadeIn{
    from{ opacity:0; transform: translateY(8px); }
    to{ opacity:1; transform: translateY(0); }
  }
  .score-ring-wrap{
    display:flex;
    align-items:center;
    justify-content:center;
    flex-direction:column;
    padding: 20px 0;
  }
  .score-big{
    font-size: 56px;
    font-weight:800;
    letter-spacing:-1px;
    background: linear-gradient(135deg, var(--accent-2), var(--accent));
    -webkit-background-clip: text;
    -webkit-text-fill-color: transparent;
    background-clip: text;
  }
  .score-label{
    color: var(--text-dim);
    font-size: 13px;
    text-transform: uppercase;
    letter-spacing: 1px;
    font-weight:700;
    margin-top: 4px;
  }
  .list-clean{
    margin:0; padding:0; list-style:none;
  }
  .list-clean li{
    padding: 10px 0;
    border-bottom: 1px solid var(--border);
    font-size: 14px;
    color: var(--text-dim);
    display:flex;
    gap:10px;
  }
  .list-clean li:last-child{ border-bottom:none; }
  .feedback-block{
    border-radius: 14px;
    padding: 16px 18px;
    margin-bottom:14px;
    border: 1px solid var(--border);
    background: var(--bg-2);
  }
  .feedback-block h4{ margin-bottom:6px; color: var(--accent-2); font-size:14px; text-transform:uppercase; letter-spacing:0.5px; }
  .feedback-block p{ margin:0; color: var(--text); font-size:14px; }
  .replay-wrap{
    display:flex;
    justify-content:center;
    margin-top: 30px;
  }
  .small-note{
    font-size:12px;
    color: var(--text-dimmer);
    margin-top: 4px;
  }
  .round-indicator{
    display:flex;
    gap:8px;
    margin-bottom: 18px;
  }
  .round-dot{
    width: 30px; height:6px; border-radius:4px;
    background: var(--border);
  }
  .round-dot.active{ background: var(--accent); }
  .round-dot.done{ background: var(--accent-2); }
  .metric-mini{
    display:flex;
    gap:16px;
    flex-wrap:wrap;
    margin-bottom:18px;
  }
  .metric-mini .item{
    background: var(--bg-2);
    border:1px solid var(--border);
    border-radius:10px;
    padding:8px 14px;
    font-size:13px;
    color: var(--text-dim);
  }
  .metric-mini .item b{ color:var(--text); }
</style>
</head>
<body>
<div id="root"></div>

<script type="text/babel">
const { useState, useEffect, useRef, useMemo } = React;

/* ============================= DATA POOLS ============================= */

const INDUSTRIES = [
  "Consumer Electronics", "Automotive Parts", "Pharmaceuticals", "Apparel & Footwear",
  "Home Appliances", "Food & Beverage", "Industrial Machinery", "Furniture Manufacturing",
  "Toys & Games", "Medical Devices"
];

const COMPANY_PREFIXES = ["Nova", "Vertex", "Orion", "Atlas", "Crescent", "Summit", "Pioneer", "Meridian", "Zenith", "Falcon", "Harbor", "Anchor", "Blue Ridge", "Silverline", "Ironwood", "Bright Path"];
const COMPANY_SUFFIXES = ["Industries", "Manufacturing Co.", "Global", "Holdings", "Group", "Corp.", "Dynamics", "Works", "Enterprises", "Logistics"];

const COUNTRIES_POOL = [
  "Vietnam", "China", "India", "Mexico", "Germany", "Poland", "Bangladesh", "Thailand",
  "Indonesia", "Turkey", "Brazil", "South Korea", "Malaysia", "Czech Republic"
];

function pick(arr){ return arr[Math.floor(Math.random()*arr.length)]; }
function pickMany(arr, n){
  const copy = [...arr];
  const out = [];
  for(let i=0;i<n && copy.length>0;i++){
    const idx = Math.floor(Math.random()*copy.length);
    out.push(copy.splice(idx,1)[0]);
  }
  return out;
}
function randInt(min,max){ return Math.floor(Math.random()*(max-min+1))+min; }
function clamp(n, min, max){ return Math.max(min, Math.min(max, n)); }

function generateCompany(){
  const industry = pick(INDUSTRIES);
  const name = `${pick(COMPANY_PREFIXES)} ${pick(COMPANY_SUFFIXES)}`;
  const revenue = randInt(80, 950); // in millions
  const factories = randInt(2, 9);
  const warehouses = randInt(3, 14);
  const suppliers = randInt(15, 120);
  const inventoryDays = randInt(18, 65);
  const leadTime = randInt(12, 60);
  const countries = pickMany(COUNTRIES_POOL, randInt(3,5));
  return { name, industry, revenue, factories, warehouses, suppliers, inventoryDays, leadTime, countries };
}

const CRISES = [
  {
    id: "fire",
    title: "Factory Fire",
    icon: "🔥",
    urgency: "Critical",
    desc: "A fire broke out overnight at one of your primary production facilities, halting output and damaging equipment.",
    impact: "Production capacity drops sharply and customer orders are at immediate risk of delay."
  },
  {
    id: "bankruptcy",
    title: "Supplier Bankruptcy",
    icon: "📉",
    urgency: "High",
    desc: "A key raw-material supplier has unexpectedly filed for bankruptcy, freezing shipments already in progress.",
    impact: "Input material flow is disrupted, threatening production schedules within days."
  },
  {
    id: "port_strike",
    title: "Port Strike",
    icon: "🚢",
    urgency: "High",
    desc: "Dockworkers at a major shipping hub used by your company have gone on strike indefinitely.",
    impact: "Inbound and outbound shipments are stuck, inflating lead times across your network."
  },
  {
    id: "cyberattack",
    title: "Cyberattack",
    icon: "🖥️",
    urgency: "Critical",
    desc: "Your logistics and inventory management systems were hit by ransomware, locking core operational data.",
    impact: "Visibility into inventory and orders is lost, increasing the risk of costly manual errors."
  },
  {
    id: "flood",
    title: "Regional Flood",
    icon: "🌊",
    urgency: "High",
    desc: "Severe flooding has damaged roads and a regional distribution center in one of your key markets.",
    impact: "Local distribution is paralyzed and inventory in the affected warehouse may be unusable."
  },
  {
    id: "shortage",
    title: "Raw Material Shortage",
    icon: "⚠️",
    urgency: "Medium",
    desc: "A sudden global shortage of a critical raw material is driving prices up and squeezing availability.",
    impact: "Production costs rise while your ability to source enough material shrinks."
  },
  {
    id: "conflict",
    title: "Political Conflict",
    icon: "🏛️",
    urgency: "Critical",
    desc: "Escalating political tension in a country hosting several of your suppliers has triggered new export restrictions.",
    impact: "Cross-border shipments face delays, tariffs, and increasing uncertainty."
  },
  {
    id: "shipping_delay",
    title: "Global Shipping Delay",
    icon: "🛳️",
    urgency: "Medium",
    desc: "Congestion and vessel shortages across major ocean freight routes are stretching transit times.",
    impact: "Delivery timelines slip company-wide, threatening customer commitments."
  }
];

function generateCrisis(){
  return pick(CRISES);
}

/* War Room Actions (6 total, pick 3) */
const WAR_ROOM_ACTIONS = [
  {
    id: "expedite_shipping",
    title: "Expedite Shipping via Air Freight",
    desc: "Switch affected shipments to air freight to save time, at a much higher cost per unit.",
    why: "Air freight moves goods roughly 5-10x faster than ocean freight, but can cost 4-6x more. It's a classic 'speed vs cost' trade-off used to protect customer deliveries during emergencies.",
    effects: { cost: -14, inventory: 4, profit: -10, delivery: 18, satisfaction: 12 }
  },
  {
    id: "activate_backup_supplier",
    title: "Activate Backup Supplier",
    desc: "Bring a pre-vetted secondary supplier online to fill the gap left by the crisis.",
    why: "Companies with diversified supplier networks recover from disruptions faster. Backup suppliers usually cost a bit more initially but restore stability quickly.",
    effects: { cost: -8, inventory: 12, profit: -4, delivery: 10, satisfaction: 8 }
  },
  {
    id: "draw_down_safety_stock",
    title: "Draw Down Safety Stock",
    desc: "Use reserved buffer inventory to cover short-term demand while the situation stabilizes.",
    why: "Safety stock exists exactly for moments like this — but using it now means you're more exposed if a second disruption hits before you restock.",
    effects: { cost: 2, inventory: -18, profit: 3, delivery: 6, satisfaction: 6 }
  },
  {
    id: "renegotiate_customer_terms",
    title: "Renegotiate Customer Delivery Windows",
    desc: "Proactively contact major customers to reset delivery expectations and offer partial compensation.",
    why: "Transparency during a crisis tends to preserve trust better than silence, even if it means short-term dissatisfaction. It's a reputation-protecting move.",
    effects: { cost: -5, inventory: 0, profit: -2, delivery: -4, satisfaction: 4 }
  },
  {
    id: "reroute_logistics",
    title: "Reroute Through Alternate Logistics Hub",
    desc: "Redirect shipments through a secondary port or distribution route to bypass the disruption.",
    why: "Rerouting avoids the bottleneck directly but usually adds distance, complexity, and coordination cost across your network.",
    effects: { cost: -9, inventory: 3, profit: -6, delivery: 12, satisfaction: 5 }
  },
  {
    id: "freeze_nonessential_spend",
    title: "Freeze Non-Essential Spending",
    desc: "Pause discretionary budgets (marketing, non-urgent capex) to preserve cash for crisis response.",
    why: "Protecting liquidity during a crisis is a defensive financial move — it doesn't fix operations, but it buys the company room to maneuver without risking cash flow.",
    effects: { cost: 10, inventory: 0, profit: 6, delivery: 0, satisfaction: -3 }
  }
];

/* Negotiation tree: 4 rounds, each with 3 options affecting trust/price/leadtime */
const NEGOTIATION_ROUNDS = [
  {
    id: 1,
    prompt: "Round 1: Your backup supplier opens with a price increase of 22% citing 'market conditions.' How do you respond?",
    options: [
      { id: "accept", label: "Accept the increase to secure supply fast", desc: "Lock in the deal immediately, no pushback.", trust: 8, price: -18, leadtime: 6 },
      { id: "counter", label: "Counter with data on historical pricing", desc: "Push back using your purchase history as leverage.", trust: 2, price: 8, leadtime: -2 },
      { id: "walk", label: "Threaten to walk and seek another supplier", desc: "Apply pressure by signaling you have other options.", trust: -6, price: 12, leadtime: -6 }
    ]
  },
  {
    id: 2,
    prompt: "Round 2: The supplier offers a shorter lead time if you commit to a 12-month exclusive contract. Do you take it?",
    options: [
      { id: "commit", label: "Commit to the exclusive contract", desc: "Guarantees priority production slots.", trust: 10, price: -6, leadtime: 14 },
      { id: "partial", label: "Propose a shorter 3-month trial period", desc: "Test the relationship before committing long-term.", trust: 4, price: -2, leadtime: 6 },
      { id: "decline", label: "Decline and keep sourcing flexible", desc: "Preserve flexibility to switch suppliers later.", trust: -4, price: 0, leadtime: -4 }
    ]
  },
  {
    id: 3,
    prompt: "Round 3: A quality inspection reveals minor defects in the first batch. How do you handle it?",
    options: [
      { id: "collaborative", label: "Work jointly on a corrective action plan", desc: "Partner with them to fix the root cause together.", trust: 9, price: -3, leadtime: 4 },
      { id: "penalty", label: "Invoke contract penalties for the defects", desc: "Enforce the agreement strictly to protect quality standards.", trust: -5, price: 6, leadtime: -3 },
      { id: "ignore", label: "Accept the batch to avoid further delay", desc: "Let it slide since you urgently need the inventory.", trust: 3, price: 0, leadtime: 8 }
    ]
  },
  {
    id: 4,
    prompt: "Round 4: With the crisis stabilizing, the supplier proposes locking in a long-term strategic partnership. Final move?",
    options: [
      { id: "partner", label: "Sign a long-term strategic partnership", desc: "Deepen the relationship for future resilience.", trust: 12, price: -4, leadtime: 8 },
      { id: "shortterm", label: "Sign a short-term renewable agreement", desc: "Balance commitment with future flexibility.", trust: 5, price: 2, leadtime: 2 },
      { id: "nogo", label: "Decline further commitment, stay opportunistic", desc: "Keep every future option fully open.", trust: -8, price: 4, leadtime: -6 }
    ]
  }
];

/* CEO Boardroom: 5 MCQ leadership questions */
const BOARDROOM_QUESTIONS = [
  {
    id: 1,
    prompt: "The board asks how you'll communicate the crisis to investors. What's your approach?",
    why: "How leaders frame a crisis publicly shapes stakeholder trust and stock/reputation stability far more than the crisis itself.",
    options: [
      { id: "a", label: "Full transparency with a clear recovery timeline", score: 20, note: "Builds long-term credibility, even if it invites short-term scrutiny." },
      { id: "b", label: "Downplay the severity to avoid panic", score: -10, note: "Risks a bigger trust collapse if the truth surfaces later." },
      { id: "c", label: "Delay communication until things stabilize", score: 0, note: "Neutral, but silence often gets interpreted as bad news." }
    ]
  },
  {
    id: 2,
    prompt: "A department head wants to reassign staff from Quality Control to Operations to speed up recovery. Your call?",
    why: "Trading quality oversight for speed is a common crisis temptation — but cutting quality controls during instability often causes bigger failures later.",
    options: [
      { id: "a", label: "Approve fully — speed is the priority now", score: -8, note: "Speed without quality safeguards often creates new problems." },
      { id: "b", label: "Approve partially, keep a minimal QC team", score: 15, note: "A balanced call that protects both speed and standards." },
      { id: "c", label: "Reject — quality control stays fully staffed", score: 5, note: "Safe, but may slow recovery more than necessary." }
    ]
  },
  {
    id: 3,
    prompt: "Customer complaints are rising fast on social media. How do you direct the response team?",
    why: "In a crisis, response tone matters as much as the fix itself — customers remember how they were treated, not just what broke.",
    options: [
      { id: "a", label: "Respond empathetically and offer concrete next steps", score: 18, note: "Empathy paired with action rebuilds trust fastest." },
      { id: "b", label: "Issue a generic statement and move on", score: -5, note: "Feels dismissive and can amplify frustration." },
      { id: "c", label: "Stay quiet until the crisis fully resolves", score: -12, note: "Silence during visible failures usually backfires." }
    ]
  },
  {
    id: 4,
    prompt: "Finance flags that emergency spending is eating into the quarterly budget. What's your leadership move?",
    why: "Balancing crisis response spend against financial discipline is a core CEO skill — overspending and underspending both carry real risk.",
    options: [
      { id: "a", label: "Reallocate budget from lower-priority projects", score: 16, note: "A disciplined trade-off that funds the crisis without panic spending." },
      { id: "b", label: "Approve unlimited emergency spending", score: -6, note: "Solves the immediate problem but risks financial strain later." },
      { id: "c", label: "Freeze all spending, including crisis response", score: -10, note: "Protects cash but can worsen the operational crisis." }
    ]
  },
  {
    id: 5,
    prompt: "After the dust settles, the board wants a post-crisis review. What do you commit to?",
    why: "Organizations that formally learn from a crisis are measurably more resilient the next time disruption hits — this is the resilience-building step most companies skip.",
    options: [
      { id: "a", label: "A full post-mortem with documented process changes", score: 20, note: "Turns a painful event into lasting organizational resilience." },
      { id: "b", label: "A brief verbal debrief with the leadership team", score: 6, note: "Better than nothing, but insights may not stick." },
      { id: "c", label: "Move on quickly — no formal review", score: -10, note: "Repeats the same vulnerabilities in the next crisis." }
    ]
  }
];

/* AI Strategy investments: choose 2 of 5 */
const AI_INVESTMENTS = [
  {
    id: "demand_forecasting",
    title: "Demand Forecasting",
    icon: "📊",
    desc: "Machine learning models that predict future customer demand from historical and market signals.",
    impact: "Reduces stockouts and overstock by improving forecast accuracy, directly stabilizing inventory levels.",
    effects: { inventory: 10, satisfaction: 6, resilience: 8 }
  },
  {
    id: "inventory_optimization",
    title: "Inventory Optimization",
    icon: "📦",
    desc: "Algorithms that continuously recalculate optimal stock levels across warehouses.",
    impact: "Frees up working capital by cutting excess inventory while avoiding shortages.",
    effects: { cost: 8, inventory: 8, resilience: 6 }
  },
  {
    id: "supplier_risk_monitoring",
    title: "Supplier Risk Monitoring",
    icon: "🛰️",
    desc: "AI systems that scan news, financial signals, and shipping data to flag at-risk suppliers early.",
    impact: "Gives early warning of disruptions like the one you just faced, reducing future crisis severity.",
    effects: { resilience: 14, risk: 12 }
  },
  {
    id: "warehouse_vision",
    title: "Warehouse Vision (Computer Vision QA)",
    icon: "👁️",
    desc: "Camera-based AI that automatically inspects goods and flags defects on the line.",
    impact: "Cuts defect rates and manual inspection costs, improving product quality consistently.",
    effects: { satisfaction: 8, cost: 5, resilience: 4 }
  },
  {
    id: "procurement_copilot",
    title: "Procurement Copilot",
    icon: "🤝",
    desc: "An AI assistant that helps negotiate contracts and benchmark supplier pricing in real time.",
    impact: "Improves negotiation outcomes and shortens sourcing cycles across the supplier base.",
    effects: { cost: 6, resilience: 6, risk: 6 }
  }
];

/* ============================= SMALL COMPONENTS ============================= */

function Brand(){
  return (
    <div className="brand">
      <span className="dot"></span>
      <span>Operation Lifeline</span>
    </div>
  );
}

function StageProgress({ stageIndex, total }){
  return (
    <div className="progress-track">
      {Array.from({length: total}).map((_, i) => (
        <div className="progress-seg" key={i}>
          <div className="fill" style={{ width: i <= stageIndex ? '100%' : '0%' }}></div>
        </div>
      ))}
    </div>
  );
}

function Bar({ label, value, max=100, color, suffix="" }){
  const [width, setWidth] = useState(0);
  useEffect(() => {
    const t = setTimeout(() => setWidth(clamp((value/max)*100, 0, 100)), 80);
    return () => clearTimeout(t);
  }, [value, max]);
  return (
    <div className="bar-row">
      <div className="bar-row-top">
        <span className="name">{label}</span>
        <span className="val">{Math.round(value)}{suffix}</span>
      </div>
      <div className="bar-outer">
        <div className="bar-inner" style={{ width: width + '%', background: color }}></div>
      </div>
    </div>
  );
}

function WhyBox({ children }){
  return (
    <div className="why-box"><b>Why this matters:</b> {children}</div>
  );
}

/* ============================= STAGE 1: WELCOME ============================= */

function Welcome({ onStart }){
  return (
    <div className="card fade-in center" style={{ padding: '60px 30px' }}>
      <div style={{ fontSize: 46, marginBottom: 10 }}>🧭</div>
      <h1>Operation Lifeline</h1>
      <h3 style={{ color: 'var(--accent-2)', fontWeight:600, marginBottom: 18 }}>Supply Chain Crisis Lab</h3>
      <p style={{ maxWidth: 560, margin: '0 auto 26px' }}>
        Step into the shoes of a Chief Supply Chain Officer. A random company, a real-world-style crisis,
        and a series of high-stakes decisions await. No experience required — every screen explains what's
        happening and why it matters before you choose. Your choices will shape cost, inventory, profit,
        delivery speed, and customer satisfaction in real time.
      </p>
      <button className="btn" onClick={onStart}>Start Simulation</button>
      <p className="small-note" style={{ marginTop: 18 }}>Every playthrough generates a new company and a new crisis.</p>
    </div>
  );
}

/* ============================= STAGE 2: COMPANY PROFILE ============================= */

function CompanyProfile({ company, onContinue }){
  return (
    <div className="fade-in">
      <div className="card" style={{ marginBottom: 20 }}>
        <span className="tag">Your Company</span>
        <h2 style={{ marginTop: 10 }}>{company.name}</h2>
        <p>Industry: <b style={{ color: 'var(--text)' }}>{company.industry}</b> — Annual Revenue: <b style={{ color: 'var(--text)' }}>${company.revenue}M</b></p>
      </div>
      <div className="grid grid-4" style={{ marginBottom: 16 }}>
        <div className="card stat-card">
          <span className="stat-label">Factories</span>
          <span className="stat-value">{company.factories}</span>
          <span className="stat-sub">Active production sites</span>
        </div>
        <div className="card stat-card">
          <span className="stat-label">Warehouses</span>
          <span className="stat-value">{company.warehouses}</span>
          <span className="stat-sub">Distribution nodes</span>
        </div>
        <div className="card stat-card">
          <span className="stat-label">Suppliers</span>
          <span className="stat-value">{company.suppliers}</span>
          <span className="stat-sub">Active vendor relationships</span>
        </div>
        <div className="card stat-card">
          <span className="stat-label">Inventory Days</span>
          <span className="stat-value">{company.inventoryDays}</span>
          <span className="stat-sub">Days of stock on hand</span>
        </div>
      </div>
      <div className="grid grid-2" style={{ marginBottom: 16 }}>
        <div className="card stat-card">
          <span className="stat-label">Average Lead Time</span>
          <span className="stat-value">{company.leadTime} days</span>
          <span className="stat-sub">Order to delivery, end to end</span>
        </div>
        <div className="card stat-card">
          <span className="stat-label">Sourcing Countries</span>
          <span className="stat-value" style={{ fontSize: 15, lineHeight:1.5 }}>{company.countries.join(", ")}</span>
          <span className="stat-sub">Geographic supplier footprint</span>
        </div>
      </div>
      <WhyBox>
        A company's inventory days, lead time, and geographic spread determine how vulnerable it is to
        disruption. Fewer inventory days and longer lead times mean less room to absorb shocks — keep this in
        mind as the crisis unfolds.
      </WhyBox>
      <div className="footer-nav">
        <button className="btn" onClick={onContinue}>Reveal the Crisis →</button>
      </div>
    </div>
  );
}

/* ============================= STAGE 3: CRISIS ============================= */

function CrisisScreen({ crisis, onContinue }){
  const urgencyClass = crisis.urgency === "Critical" ? "bad" : crisis.urgency === "High" ? "warn" : "good";
  return (
    <div className="fade-in">
      <div className="card" style={{ textAlign: 'center', padding: '40px 24px' }}>
        <div style={{ fontSize: 50, marginBottom: 8 }}>{crisis.icon}</div>
        <span className={"tag " + urgencyClass} style={{ margin: '0 auto 12px' }}>{crisis.urgency} Urgency</span>
        <h2>{crisis.title}</h2>
        <p style={{ maxWidth: 600, margin: '0 auto' }}>{crisis.desc}</p>
      </div>
      <div className="card" style={{ marginTop: 16 }}>
        <h4 style={{ color: 'var(--accent-2)' }}>Business Impact</h4>
        <p style={{ marginBottom: 0 }}>{crisis.impact}</p>
      </div>
      <WhyBox>
        Every crisis type stresses a different part of the supply chain — production, sourcing, logistics,
        or data systems. Identifying where the pressure is coming from is the first step to responding well.
      </WhyBox>
      <div className="footer-nav">
        <button className="btn" onClick={onContinue}>Enter the War Room →</button>
      </div>
    </div>
  );
}

/* ============================= STAGE 4: WAR ROOM ============================= */

function WarRoom({ onComplete }){
  const [selected, setSelected] = useState([]);
  const [simulated, setSimulated] = useState(false);
  const [metrics, setMetrics] = useState({ cost: 50, inventory: 50, profit: 50, delivery: 50, satisfaction: 50 });

  function toggle(id){
    if(simulated) return;
    setSelected(prev => {
      if(prev.includes(id)) return prev.filter(x => x !== id);
      if(prev.length >= 3) return prev;
      return [...prev, id];
    });
  }

  function runSimulation(){
    if(selected.length !== 3) return;
    let m = { cost: 50, inventory: 50, profit: 50, delivery: 50, satisfaction: 50 };
    selected.forEach(id => {
      const action = WAR_ROOM_ACTIONS.find(a => a.id === id);
      m.cost = clamp(m.cost + action.effects.cost, 0, 100);
      m.inventory = clamp(m.inventory + action.effects.inventory, 0, 100);
      m.profit = clamp(m.profit + action.effects.profit, 0, 100);
      m.delivery = clamp(m.delivery + action.effects.delivery, 0, 100);
      m.satisfaction = clamp(m.satisfaction + action.effects.satisfaction, 0, 100);
    });
    setMetrics(m);
    setSimulated(true);
  }

  return (
    <div className="fade-in">
      <span className="tag">War Room</span>
      <h2 style={{ marginTop: 10 }}>Choose Your Response Strategy</h2>
      <p>Select exactly <b style={{ color: 'var(--text)' }}>three</b> actions from the six below. Each one trades off
      differently across cost, inventory, profit, delivery speed, and customer satisfaction — there's no single
      correct combination, only trade-offs.</p>

      <div className="grid grid-2" style={{ marginBottom: 20 }}>
        {WAR_ROOM_ACTIONS.map(action => {
          const isSelected = selected.includes(action.id);
          const isDisabled = !isSelected && selected.length >= 3;
          return (
            <button
              key={action.id}
              className={"choice-card" + (isSelected ? " selected" : "") + (isDisabled || simulated ? " disabled" : "")}
              onClick={() => toggle(action.id)}
              disabled={simulated}
            >
              <span className="choice-title">{action.title}</span>
              <span className="choice-desc">{action.desc}</span>
              <span className="choice-desc" style={{ color: 'var(--accent-2)', fontStyle:'italic' }}>{action.why}</span>
            </button>
          );
        })}
      </div>

      <div className="flex-between" style={{ marginBottom: 16 }}>
        <span style={{ fontSize: 13, color: 'var(--text-dim)' }}>{selected.length} / 3 actions selected</span>
        {!simulated && (
          <button className="btn" disabled={selected.length !== 3} onClick={runSimulation}>
            Simulate Response
          </button>
        )}
      </div>

      {simulated && (
        <div className="card fade-in">
          <h3 style={{ marginBottom: 16 }}>Simulation Results</h3>
          <Bar label="Cost Efficiency" value={metrics.cost} color="linear-gradient(90deg,#f59e0b,#f97316)" />
          <Bar label="Inventory Health" value={metrics.inventory} color="linear-gradient(90deg,#22d3ee,#4f7cff)" />
          <Bar label="Profit Margin" value={metrics.profit} color="linear-gradient(90deg,#22c55e,#16a34a)" />
          <Bar label="Delivery Speed" value={metrics.delivery} color="linear-gradient(90deg,#a78bfa,#6366f1)" />
          <Bar label="Customer Satisfaction" value={metrics.satisfaction} color="linear-gradient(90deg,#f472b6,#ec4899)" />
          <div className="footer-nav">
            <button className="btn" onClick={() => onComplete({ selected, metrics })}>Proceed to Negotiation →</button>
          </div>
        </div>
      )}
    </div>
  );
}

/* ============================= STAGE 5: NEGOTIATION ============================= */

function Negotiation({ onComplete }){
  const [roundIndex, setRoundIndex] = useState(0);
  const [state, setState] = useState({ trust: 50, price: 50, leadtime: 50 });
  const [history, setHistory] = useState([]);
  const [choiceMade, setChoiceMade] = useState(null);

  const round = NEGOTIATION_ROUNDS[roundIndex];
  const isLast = roundIndex === NEGOTIATION_ROUNDS.length - 1;

  function choose(opt){
    if(choiceMade) return;
    setChoiceMade(opt.id);
    const newState = {
      trust: clamp(state.trust + opt.trust, 0, 100),
      price: clamp(state.price + opt.price, 0, 100),
      leadtime: clamp(state.leadtime + opt.leadtime, 0, 100)
    };
    setState(newState);
    setHistory(h => [...h, { round: round.id, choice: opt.label }]);
  }

  function next(){
    if(isLast){
      const negotiationScore = Math.round((state.trust + state.price + state.leadtime) / 3);
      onComplete({ negotiationScore, finalState: state, history });
    } else {
      setRoundIndex(roundIndex + 1);
      setChoiceMade(null);
    }
  }

  return (
    <div className="fade-in">
      <span className="tag">Supplier Negotiation</span>
      <h2 style={{ marginTop: 10 }}>Round {round.id} of {NEGOTIATION_ROUNDS.length}</h2>

      <div className="round-indicator">
        {NEGOTIATION_ROUNDS.map((r, i) => (
          <div key={r.id} className={"round-dot" + (i < roundIndex ? " done" : i === roundIndex ? " active" : "")}></div>
        ))}
      </div>

      <div className="metric-mini">
        <div className="item">Trust: <b>{Math.round(state.trust)}</b></div>
        <div className="item">Price Favorability: <b>{Math.round(state.price)}</b></div>
        <div className="item">Lead Time Favorability: <b>{Math.round(state.leadtime)}</b></div>
      </div>

      <div className="card" style={{ marginBottom: 18 }}>
        <p style={{ color: 'var(--text)', fontWeight: 600, marginBottom: 16 }}>{round.prompt}</p>
        <div className="grid" style={{ gap: 12 }}>
          {round.options.map(opt => (
            <button
              key={opt.id}
              className={"choice-card" + (choiceMade === opt.id ? " selected" : "") + (choiceMade && choiceMade !== opt.id ? " disabled" : "")}
              onClick={() => choose(opt)}
              disabled={!!choiceMade}
            >
              <span className="choice-title">{opt.label}</span>
              <span className="choice-desc">{opt.desc}</span>
            </button>
          ))}
        </div>
      </div>

      <WhyBox>
        Negotiation trust and price aren't independent — pushing too hard on price can quietly erode trust,
        which often costs more in future flexibility than it saves today.
      </WhyBox>

      {choiceMade && (
        <div className="footer-nav">
          <button className="btn" onClick={next}>{isLast ? "See Negotiation Score →" : "Next Round →"}</button>
        </div>
      )}
    </div>
  );
}

/* ============================= STAGE 6: CEO BOARDROOM ============================= */

function Boardroom({ onComplete }){
  const [qIndex, setQIndex] = useState(0);
  const [score, setScore] = useState(0);
  const [answered, setAnswered] = useState(null);
  const [log, setLog] = useState([]);

  const q = BOARDROOM_QUESTIONS[qIndex];
  const isLast = qIndex === BOARDROOM_QUESTIONS.length - 1;

  function choose(opt){
    if(answered) return;
    setAnswered(opt.id);
    setScore(s => s + opt.score);
    setLog(l => [...l, { question: q.prompt, choice: opt.label, score: opt.score, note: opt.note }]);
  }

  function next(){
    if(isLast){
      const normalized = clamp(Math.round(((score + 40) / 120) * 100), 0, 100);
      onComplete({ leadershipScore: normalized, rawScore: score, log });
    } else {
      setQIndex(qIndex + 1);
      setAnswered(null);
    }
  }

  const chosenOption = answered ? q.options.find(o => o.id === answered) : null;

  return (
    <div className="fade-in">
      <span className="tag">CEO Boardroom</span>
      <h2 style={{ marginTop: 10 }}>Question {qIndex + 1} of {BOARDROOM_QUESTIONS.length}</h2>
      <div className="round-indicator">
        {BOARDROOM_QUESTIONS.map((r, i) => (
          <div key={r.id} className={"round-dot" + (i < qIndex ? " done" : i === qIndex ? " active" : "")}></div>
        ))}
      </div>
      <div className="card" style={{ marginBottom: 16 }}>
        <p style={{ color: 'var(--text)', fontWeight: 600 }}>{q.prompt}</p>
        <WhyBox>{q.why}</WhyBox>
        <div className="grid" style={{ gap: 12 }}>
          {q.options.map(opt => (
            <button
              key={opt.id}
              className={"choice-card" + (answered === opt.id ? " selected" : "") + (answered && answered !== opt.id ? " disabled" : "")}
              onClick={() => choose(opt)}
              disabled={!!answered}
            >
              <span className="choice-title">{opt.label}</span>
            </button>
          ))}
        </div>
        {chosenOption && (
          <div className="why-box fade-in" style={{ marginTop: 16, marginBottom: 0 }}>
            <b>Outcome:</b> {chosenOption.note}
          </div>
        )}
      </div>
      {answered && (
        <div className="footer-nav">
          <button className="btn" onClick={next}>{isLast ? "See Leadership Score →" : "Next Question →"}</button>
        </div>
      )}
    </div>
  );
}

/* ============================= STAGE 7: AI STRATEGY ============================= */

function AIStrategy({ onComplete }){
  const [selected, setSelected] = useState([]);
  const [confirmed, setConfirmed] = useState(false);

  function toggle(id){
    if(confirmed) return;
    setSelected(prev => {
      if(prev.includes(id)) return prev.filter(x => x !== id);
      if(prev.length >= 2) return prev;
      return [...prev, id];
    });
  }

  function confirm(){
    if(selected.length !== 2) return;
    setConfirmed(true);
  }

  function proceed(){
    let bonus = { cost: 0, inventory: 0, satisfaction: 0, resilience: 0, risk: 0 };
    selected.forEach(id => {
      const inv = AI_INVESTMENTS.find(a => a.id === id);
      Object.keys(inv.effects).forEach(k => { bonus[k] = (bonus[k]||0) + inv.effects[k]; });
    });
    onComplete({ selected, bonus });
  }

  return (
    <div className="fade-in">
      <span className="tag">AI Strategy</span>
      <h2 style={{ marginTop: 10 }}>Invest in Future Resilience</h2>
      <p>Choose <b style={{ color: 'var(--text)' }}>two</b> AI capabilities to invest in. These won't change what
      already happened, but they'll strengthen how resilient your company is going forward — reflected in your
      final Resilience score.</p>

      <div className="grid grid-2" style={{ marginBottom: 20 }}>
        {AI_INVESTMENTS.map(inv => {
          const isSelected = selected.includes(inv.id);
          const isDisabled = !isSelected && selected.length >= 2;
          return (
            <button
              key={inv.id}
              className={"choice-card" + (isSelected ? " selected" : "") + (isDisabled || confirmed ? " disabled" : "")}
              onClick={() => toggle(inv.id)}
              disabled={confirmed}
            >
              <span className="choice-title">{inv.icon} {inv.title}</span>
              <span className="choice-desc">{inv.desc}</span>
              <span className="choice-desc" style={{ color: 'var(--accent-2)', fontStyle: 'italic' }}>{inv.impact}</span>
            </button>
          );
        })}
      </div>

      <div className="flex-between">
        <span style={{ fontSize: 13, color: 'var(--text-dim)' }}>{selected.length} / 2 investments selected</span>
        {!confirmed && (
          <button className="btn" disabled={selected.length !== 2} onClick={confirm}>Confirm Investments</button>
        )}
      </div>

      {confirmed && (
        <div className="card fade-in" style={{ marginTop: 18 }}>
          <h3>Expected Business Impact</h3>
          {selected.map(id => {
            const inv = AI_INVESTMENTS.find(a => a.id === id);
            return (
              <div key={id} style={{ marginBottom: 12 }}>
                <b>{inv.icon} {inv.title}:</b> <span style={{ color: 'var(--text-dim)' }}>{inv.impact}</span>
              </div>
            );
          })}
          <div className="footer-nav">
            <button className="btn" onClick={proceed}>See Final Dashboard →</button>
          </div>
        </div>
      )}
    </div>
  );
}

/* ============================= STAGE 8: FINAL DASHBOARD ============================= */

function FinalDashboard({ result, onReplay }){
  const {
    company, crisis, warRoom, negotiation, boardroom, aiStrategy
  } = result;

  const resilience = clamp(
    Math.round(
      (warRoom.metrics.inventory * 0.3) +
      (warRoom.metrics.delivery * 0.3) +
      (negotiation.finalState.leadtime * 0.2) +
      ((aiStrategy.bonus.resilience || 0) * 2) + 10
    ), 0, 100
  );

  const costControl = clamp(
    Math.round((warRoom.metrics.cost * 0.6) + (warRoom.metrics.profit * 0.3) + ((aiStrategy.bonus.cost || 0) * 1.5)),
    0, 100
  );

  const riskManagement = clamp(
    Math.round((negotiation.finalState.trust * 0.4) + (boardroom.leadershipScore * 0.3) + ((aiStrategy.bonus.risk || 0) * 2) + 10),
    0, 100
  );

  const customerSatisfaction = clamp(
    Math.round((warRoom.metrics.satisfaction * 0.7) + ((aiStrategy.bonus.satisfaction || 0) * 1.5)),
    0, 100
  );

  const leadership = boardroom.leadershipScore;
  const negotiationScore = negotiation.negotiationScore;

  const overall = clamp(Math.round(
    (leadership * 0.2) + (negotiationScore * 0.2) + (resilience * 0.2) +
    (costControl * 0.15) + (riskManagement * 0.15) + (customerSatisfaction * 0.1)
  ), 0, 100);

  const boardroomWorst = [...boardroom.log].sort((a,b) => a.score - b.score)[0];
  const boardroomBest = [...boardroom.log].sort((a,b) => b.score - a.score)[0];

  let tier, tierColor;
  if(overall >= 80){ tier = "Elite Crisis Commander"; tierColor = "var(--good)"; }
  else if(overall >= 60){ tier = "Solid Operator"; tierColor = "var(--accent-2)"; }
  else if(overall >= 40){ tier = "Reactive Manager"; tierColor = "var(--warn)"; }
  else { tier = "Crisis-Prone Leader"; tierColor = "var(--bad)"; }

  const lessons = [
    "Diversifying suppliers ahead of a crisis reduces how much emergency spending is needed when disruption hits.",
    "Trust built during negotiations tends to pay off more than short-term price wins.",
    "Transparent communication during a crisis, even with bad news, protects reputation better than silence.",
    "AI investments don't fix a live crisis, but they materially shrink the odds and severity of the next one.",
    "Balancing speed and cost — rather than maximizing either alone — is usually what separates good outcomes from great ones."
  ];
  const lessonPick = pickMany(lessons, 3);

  return (
    <div className="fade-in">
      <span className="tag">Final Debrief</span>
      <h2 style={{ marginTop: 10 }}>Crisis Response Complete: {company.name}</h2>

      <div className="card score-ring-wrap" style={{ marginBottom: 20 }}>
        <div className="score-big">{overall}</div>
        <div className="score-label">Overall Crisis Score / 100</div>
        <div className="tag" style={{ marginTop: 14, color: tierColor, borderColor: tierColor, background: 'transparent' }}>{tier}</div>
      </div>

      <div className="grid grid-3" style={{ marginBottom: 20 }}>
        <div className="card">
          <Bar label="Leadership" value={leadership} color="linear-gradient(90deg,#22c55e,#16a34a)" />
        </div>
        <div className="card">
          <Bar label="Negotiation" value={negotiationScore} color="linear-gradient(90deg,#22d3ee,#4f7cff)" />
        </div>
        <div className="card">
          <Bar label="Resilience" value={resilience} color="linear-gradient(90deg,#a78bfa,#6366f1)" />
        </div>
        <div className="card">
          <Bar label="Cost Control" value={costControl} color="linear-gradient(90deg,#f59e0b,#f97316)" />
        </div>
        <div className="card">
          <Bar label="Risk Management" value={riskManagement} color="linear-gradient(90deg,#f43f5e,#ef4444)" />
        </div>
        <div className="card">
          <Bar label="Customer Satisfaction" value={customerSatisfaction} color="linear-gradient(90deg,#f472b6,#ec4899)" />
        </div>
      </div>

      <div className="feedback-block">
        <h4>Personalized Feedback</h4>
        <p>
          Facing a {crisis.title.toLowerCase()} at {company.name}, you leaned toward
          {" "}{negotiationScore >= 60 ? "relationship-preserving" : "transactional"} negotiation tactics and
          {" "}{leadership >= 60 ? "confident, transparent" : "cautious, reactive"} leadership calls. Your response
          balanced the crisis with an overall score of {overall}/100, landing you in the "{tier}" tier.
        </p>
      </div>

      <div className="feedback-block">
        <h4>Biggest Mistake</h4>
        <p>
          {boardroomWorst && boardroomWorst.score < 0
            ? `In the boardroom, choosing to "${boardroomWorst.choice}" backfired: ${boardroomWorst.note}`
            : `Your weakest lever was ${customerSatisfaction < 50 ? "customer satisfaction" : costControl < 50 ? "cost control" : "risk management"} — it stayed lower than the rest of your metrics and is worth targeting next time.`}
        </p>
      </div>

      <div className="feedback-block">
        <h4>Best Decision</h4>
        <p>
          {boardroomBest
            ? `Choosing to "${boardroomBest.choice}" paid off: ${boardroomBest.note}`
            : "Your balanced use of resources across the War Room kept multiple metrics stable simultaneously."}
        </p>
      </div>

      <div className="feedback-block">
        <h4>Expert Recommendation</h4>
        <p>
          Given {company.name}'s {company.inventoryDays}-day inventory buffer and {company.leadTime}-day lead time,
          prioritizing {aiStrategy.selected.length ? AI_INVESTMENTS.find(a=>a.id===aiStrategy.selected[0]).title : "supplier diversification"}
          {" "}alongside continued investment in supplier trust would meaningfully reduce exposure to the next disruption.
        </p>
      </div>

      <div className="card">
        <h4 style={{ color: 'var(--accent-2)' }}>Lessons Learned</h4>
        <ul className="list-clean">
          {lessonPick.map((l, i) => (
            <li key={i}><span className="badge-round" style={{ width:24, height:24, fontSize:12 }}>{i+1}</span> {l}</li>
          ))}
        </ul>
      </div>

      <div className="replay-wrap">
        <button className="btn" onClick={onReplay}>🔄 Replay with a New Crisis</button>
      </div>
    </div>
  );
}

/* ============================= APP ROOT ============================= */

const STAGES = ["welcome", "company", "crisis", "warroom", "negotiation", "boardroom", "aistrategy", "final"];

function App(){
  const [stage, setStage] = useState("welcome");
  const [company, setCompany] = useState(null);
  const [crisis, setCrisis] = useState(null);
  const [warRoomResult, setWarRoomResult] = useState(null);
  const [negotiationResult, setNegotiationResult] = useState(null);
  const [boardroomResult, setBoardroomResult] = useState(null);
  const [aiStrategyResult, setAiStrategyResult] = useState(null);

  function startSimulation(){
    setCompany(generateCompany());
    setCrisis(generateCrisis());
    setStage("company");
  }

  function reset(){
    setStage("welcome");
    setCompany(null);
    setCrisis(null);
    setWarRoomResult(null);
    setNegotiationResult(null);
    setBoardroomResult(null);
    setAiStrategyResult(null);
  }

  const stageIndex = STAGES.indexOf(stage);
  const showProgress = stage !== "welcome";

  return (
    <div className="app-shell">
      <div className="topbar">
        <Brand />
        {stage !== "welcome" && <span className="stage-pill">{company ? company.name : ""}</span>}
      </div>
      {showProgress && <StageProgress stageIndex={stageIndex} total={STAGES.length} />}

      {stage === "welcome" && <Welcome onStart={startSimulation} />}

      {stage === "company" && company && (
        <CompanyProfile company={company} onContinue={() => setStage("crisis")} />
      )}

      {stage === "crisis" && crisis && (
        <CrisisScreen crisis={crisis} onContinue={() => setStage("warroom")} />
      )}

      {stage === "warroom" && (
        <WarRoom onComplete={(res) => { setWarRoomResult(res); setStage("negotiation"); }} />
      )}

      {stage === "negotiation" && (
        <Negotiation onComplete={(res) => { setNegotiationResult(res); setStage("boardroom"); }} />
      )}

      {stage === "boardroom" && (
        <Boardroom onComplete={(res) => { setBoardroomResult(res); setStage("aistrategy"); }} />
      )}

      {stage === "aistrategy" && (
        <AIStrategy onComplete={(res) => { setAiStrategyResult(res); setStage("final"); }} />
      )}

      {stage === "final" && company && crisis && warRoomResult && negotiationResult && boardroomResult && aiStrategyResult && (
        <FinalDashboard
          result={{
            company, crisis,
            warRoom: warRoomResult,
            negotiation: negotiationResult,
            boardroom: boardroomResult,
            aiStrategy: aiStrategyResult
          }}
          onReplay={reset}
        />
      )}
    </div>
  );
}

const root = ReactDOM.createRoot(document.getElementById('root'));
root.render(<App />);
</script>
</body>
</html>
