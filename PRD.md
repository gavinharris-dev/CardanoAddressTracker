# PRD: Cardano Address Tracker

## Problem Statement

Cardano blockchain users have no simple way to visually explore how a given wallet address is connected to the rest of the network. Existing block explorers show raw transaction lists but don't surface the relationship graph between addresses, making it hard to understand fund flows, identify counterparties, or see what tokens an address holds. Users want to start from a single address and progressively explore how it interacts with other addresses — following the money across multiple hops — without needing to manually cross-reference transactions.

## Solution

A stateless web application where a user enters a Cardano mainnet address and is presented with an interactive force-directed graph showing that address's transfer relationships with other addresses. The graph auto-expands two hops on load, and users can drill further by clicking any non-script leaf node. Script addresses (smart contracts, DEX pools) are terminal leaf nodes, labelled with a known protocol name where available. Current token holdings are shown per node. API results are cached in IndexedDB to minimise Koios API usage, with a manual refresh option per node.

## User Stories

1. As a user, I want to enter a Cardano mainnet address into a search bar, so that I can begin exploring its transaction graph.
2. As a user, I want the app to validate the address format before querying, so that I don't waste API calls on invalid input.
3. As a user, I want the root address to appear as a central node in a force-directed graph, so that I can see it as the starting point of my exploration.
4. As a user, I want the graph to automatically expand two hops from the root address on load, so that I can immediately see direct counterparties and their counterparties without any clicks.
5. As a user, I want each node to display a shortened version of the address (e.g. first 8 … last 8 chars), so that the graph remains readable.
6. As a user, I want to click a wallet address node to expand it one additional hop, so that I can drill into any branch of the graph on demand.
7. As a user, I want script address nodes to be non-expandable leaf nodes, so that the graph terminates at smart contracts rather than walking into protocol internals.
8. As a user, I want known script addresses to display a human-readable protocol label (e.g. "Minswap", "SundaeSwap"), so that I can understand what protocol an address belongs to at a glance.
9. As a user, I want edges between nodes to display the number of transactions between those two addresses, so that I can gauge the strength of a relationship.
10. As a user, I want edges to represent both ADA and native token transfers, so that I get a complete picture of value flow.
11. As a user, I want to click a node to open a detail panel, so that I can inspect that address without leaving the graph.
12. As a user, I want the detail panel to show the current ADA balance of the selected address, so that I know how much ADA it holds.
13. As a user, I want the detail panel to show all current native token holdings of the selected address, so that I know what tokens it owns.
14. As a user, I want the detail panel to show a paginated list of value-transfer transactions for the selected address (50 per page), so that I can review its transaction history without being overwhelmed.
15. As a user, I want each transaction in the detail panel to show a summary (counterparty address, direction, ADA amount, tokens involved), so that I can quickly scan activity.
16. As a user, I want previously loaded node data to be served from a local IndexedDB cache, so that revisiting an address is instant and does not consume Koios API quota.
17. As a user, I want a "Refresh" button per node in the detail panel, so that I can force a fresh fetch from Koios when I need up-to-date data.
18. As a user, I want the graph to visually distinguish between wallet nodes, script nodes, and the root node, so that I can orient myself at a glance.
19. As a user, I want already-visited nodes to be visually marked, so that I don't re-expand branches I've already explored.
20. As a user, I want the graph to be pannable and zoomable, so that I can navigate large graphs comfortably.
21. As a user, I want a loading indicator when an address is being fetched, so that I know the app is working.
22. As a user, I want an error state shown on a node if its data fails to load, so that I can identify and retry failed fetches.
23. As a user, I want the search bar to persist my last searched address in the browser session, so that a page refresh doesn't lose my starting point.
24. As a user, I want to be able to search for a new root address at any time, so that I can start a fresh exploration without reloading the page.

## Implementation Decisions

### Modules

**KoiosClient**
- Typed wrapper around the Koios mainnet REST API.
- Handles all pagination internally, fetching 50 transactions per page until the desired page is loaded.
- Exposes methods: `getAddressInfo(address)`, `getAddressTransactions(address, page)`, `getTransactionDetails(txHashes[])`, `getAddressAssets(address)`.
- Returns normalised, typed domain objects (not raw API shapes).

**AddressGraph**
- Pure state manager (no UI) holding the full graph: nodes, edges, expansion status, and a visited-address set.
- Tracks depth from root per node.
- On initial load: auto-expands root to depth 2.
- On node click: expands that node by 1 hop, updates edges and visited set.
- Deduplicates edges — multiple transactions between the same pair collapse into a single edge with an aggregated transaction count.
- Script address nodes are flagged as non-expandable at insertion time.

**GraphCache**
- IndexedDB-backed cache keyed by Cardano address.
- Stores: address info, asset holdings, and paginated transaction results.
- Cache entries have no automatic TTL — invalidated only via explicit "Refresh" action.
- Exposes: `get(address)`, `set(address, data)`, `invalidate(address)`.

**ScriptRegistry**
- Hardcoded lookup table mapping well-known payment credentials to human-readable protocol names.
- Covers major Cardano DeFi protocols (Minswap, SundaeSwap, WingRiders, MuesliSwap, jpg.store, etc.).
- Returns `null` for unknown script addresses (displayed as generic "Script").
- No external dependency — purely in-memory lookup.

**D3ForceGraph**
- React component that owns the D3 force simulation.
- Renders nodes and edges as SVG.
- Node types rendered differently: root (highlighted), wallet (default), script (distinct colour/shape), visited (muted).
- Edges labelled with transaction count.
- Emits `onNodeClick(address)` and `onNodeExpand(address)` events to the parent.
- Zoom and pan via D3 zoom behaviour.
- Animates new nodes entering the simulation.

**AddressDetail**
- Side panel component, shown when a node is selected.
- Displays: shortened address, ADA balance, native token holdings, paginated transaction list.
- Each transaction row: direction (in/out), counterparty (shortened), ADA delta, token list.
- "Refresh" button calls `GraphCache.invalidate(address)` then re-fetches via `KoiosClient`.
- Pagination controls for the transaction list (50 per page).

**SearchBar**
- Single address input.
- Validates bech32 format (addr1… prefix) client-side before submitting.
- Persists last searched address in `sessionStorage`.
- Triggers a new root search, resetting the graph state.

### Architecture
- Vite + React + TypeScript.
- D3 v7 for force simulation and SVG rendering.
- No backend — all API calls go directly to Koios from the browser.
- State managed with React context or Zustand (lightweight — no Redux needed).
- IndexedDB access via `idb` library for a clean Promise-based API.

### API Strategy
- Only value-transfer transactions (ADA or token movement) are fetched; pure metadata/governance transactions are filtered out.
- Koios batch endpoints used where available (e.g. bulk transaction details) to minimise round trips.
- Counterparty addresses are extracted from transaction inputs/outputs, excluding the address itself and change outputs.

## Testing Decisions

**What makes a good test**
Tests should verify observable, external behaviour — what data comes out given specific inputs — not internal implementation details like which Koios endpoint was called or how the cache is structured internally.

**Modules to test**

- **KoiosClient**: Mock HTTP layer (MSW or similar); test that the client correctly paginates, returns normalised types, and handles API errors gracefully.
- **AddressGraph**: Pure logic — unit test expansion, deduplication of edges, visited-set tracking, and script-leaf flagging with no UI involved.
- **GraphCache**: Integration test against a real (in-memory) IndexedDB instance; test get/set/invalidate semantics.
- **ScriptRegistry**: Simple unit tests — known credential returns label, unknown returns null.
- **AddressDetail**: Component test (React Testing Library); given a mocked address payload, assert correct ADA balance, token list, and transaction rows are rendered.

**Out of scope for testing**
- D3ForceGraph visual/animation behaviour (hard to assert meaningfully in jsdom).
- SearchBar (trivial validation logic; covered by e2e if needed).

## Out of Scope

- Testnets (Preprod, Preview) — mainnet only.
- Historical token balance over time.
- Automatic cache TTL / background refresh.
- User accounts, authentication, or server-side persistence.
- Transaction metadata or smart contract datum inspection.
- Staking / delegation relationships.
- NFT image rendering.
- Export (CSV, JSON, image) of the graph.
- Mobile-optimised layout (desktop web first).

## Further Notes

- Koios is a free, open community API. Rate limits apply — the IndexedDB cache is critical to keeping usage sustainable.
- The 5-hop depth concept is naturally handled by the lazy drill model: users can keep clicking to go as deep as they want, but there is no hard cap in the UI. A configurable depth-limit control could be added in a future iteration.
- The force-directed graph approach (D3 Observable style) naturally handles cycles in the address graph since the visited-set prevents re-expanding already-loaded nodes.
- Known script address payment credentials should be maintained as a versioned constant file so the list can be updated independently of application logic.
