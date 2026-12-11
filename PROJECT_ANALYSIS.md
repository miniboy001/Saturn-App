# Saturn App Reference Analysis

Date of analysis: December 11, 2026

Reference: `https://app.saturn.credit/`

This document records only functionality and interface details that were publicly observable during analysis. Saturn's marketing website, app, documentation, and external institutional form were also inspected where linked from the app.

## 1. Page structure

### 1.1 Global app shell

The app uses a consistent application shell across the primary sections:

- Skip-to-main-content link for keyboard/accessibility navigation.
- Saturn home link/logo in the upper-left area.
- `/ BUILT ON DIGITAL CREDIT` brand label.
- Header status area showing:
  - Gravity/Season points balance.
  - `CONNECT WALLET` action.
  - TVL.
  - Estimated APY.
  - Fair value.
- Current season indicator in the page heading area, for example `/01·DEPOSIT·SEASON 3`.
- Main left or global navigation with numbered destinations:
  - `01 Deposit`
  - `02 Strategies`
  - `03 Insights`
  - `04 Portfolio`
  - `05 Saturn Institutional` with `NEW`, opening an external Tally form.
- Bottom/site footer with:
  - `/ SITE`
  - `/ DOCS`
  - `/ TERMS`
  - Regulatory disclaimer text.
  - Guidance that access is available to eligible participants outside the United States.

The app footer and disclaimer appear consistently across Deposit, Strategies, Insights, and Portfolio.

### 1.2 Deposit `/`

Purpose: mint, swap, stake, or bridge supported tokens.

Observed structure:

1. Header metrics and navigation shell.
2. Page eyebrow/current-section marker: `/01·DEPOSIT·SEASON 3`.
3. Page title: `Deposit`.
4. Main deposit card/panel.
5. Action tabs:
   - Mint
   - Swap
   - Stake
   - Bridge
6. From-token section:
   - Token label.
   - Network label.
   - Numeric amount input.
   - Current balance display (`--` before a wallet is connected).
   - Token/logo and network/dropdown affordance.
7. Swap direction/action control between source and destination sections.
8. To-token section:
   - Token label.
   - Network label.
   - Read-only or estimated output value.
   - Balance display.
   - Token/logo and network affordance.
9. Route summary:
   - Estimated route cost.
   - Provider.
   - ETA.
   - Estimated received amount.
10. Wallet-required primary action: `CONNECT WALLET`.
11. Informational estimate notice: “estimate only. Final route and quote are determined after connection. Gas is additional.”
12. Supporting educational/product panel:
    - `USDat`
    - `No lock-up period`
    - `Accrue points on deposits`
    - `Backed by PYUSDx`
13. Global footer and legal disclaimer.

### 1.3 Strategies `/strategies`

Purpose: compare routes across networks and protocols.

Observed structure:

1. Header metrics and navigation shell.
2. Page marker: `/02·STRATEGIES·SEASON 3`.
3. Page title: `Strategies`.
4. Introductory explanatory paragraph covering USDat, sUSDat, PT-USDat, networks, and strategy types.
5. Summary statistics:
   - `ROUTES 41`
   - `PROTOCOLS 07`
   - `MAX POINTS 45×`
6. Filter toolbar:
   - Network
   - Token
   - Rewards
   - Search/filter control described as `SHOWING 41 OF 41`
7. Empty/error state/status text:
   - “Reward data needs updating.”
   - `Retry`
8. Strategy table/cards containing:
   - Strategy name.
   - Reward description.
   - Network.
   - Token.
   - Protocol/provider.
   - Action label such as `BUY`, `STAKE`, `LP`, `LEND`, `BORROW`, or `HOLD`.
   - Accessible route description.
9. A note that token rewards are separate from Saturn points and vary by eligibility and provider.
10. Footer and disclaimer.

The strategy list is divided by route/provider types rather than using a separate page for each protocol.

### 1.4 Insights `/insights/saturn-protocol`

Purpose: protocol metrics and reserve adoption information.

Observed structure:

1. Header metrics and navigation shell.
2. Page marker: `/03·INSIGHTS·SEASON 3`.
3. Page title: `Saturn Insights`.
4. Secondary tab navigation:
   - `Saturn Protocol`
   - `Strategy`
5. Section: `Overview`
   - Current USDat TVL.
   - Current sUSDat TVL.
   - Lending Vault TVL.
   - Partner/provider logos for Morpho, Lista, and Zama in the Lending Vault context.
6. Section: `Adoption`
   - Current USDat Reserve Ratio.
   - Backing in sUSDat.
   - Total Value Locked chart.
   - Staking APY chart.
   - USDat collateral table.
   - sUSDat collateral table.
7. Time-range controls on charts:
   - `1W`
   - `1M`
   - `3M`
   - `1Y`
   - `ALL`
8. Last-updated labels for minute/hour-level freshness.
9. Footer and disclaimer.

### 1.5 Strategy Insights `/insights/strategy`

Purpose: expose credit metrics associated with Strategy.

Observed structure:

1. Header metrics and navigation shell.
2. Saturn Insights title and secondary tabs.
3. `Overview`:
   - BTC price.
   - MSTR BTC holdings.
   - MSTR net asset value chart.
   - Strategy logo.
4. `Annual Interest Obligations` table.
5. `Cash Reserve`:
   - Cash reserve amount.
   - Months of dividend coverage.
6. `Credit Metrics`:
   - MSTR Dividend Credit Spread.
   - STRC LTV.
7. `Coverage Analysis`:
   - Coverage duration.
   - Good coverage explanation.
   - Stress test result.
   - ATM equity coverage capacity.
8. Footer and disclaimer.

### 1.6 Portfolio `/portfolio`

Purpose: show wallet holdings, points, ranks, orders, and leaderboard access.

Observed structure:

1. Header metrics and navigation shell.
2. Page marker: `/04·PORTFOLIO·SEASON 3`.
3. Page title: `Portfolio`.
4. Introductory sentence: “Your positions, points, and rank across the Saturn reserve.”
5. Summary metrics:
   - Points distributed.
   - Rank.
6. Secondary portfolio tabs:
   - Holdings
   - Orders
   - Leaderboard
7. Wallet-required state:
   - `WALLET REQUIRED`
   - “Connect your wallet to view your portfolio.”
   - Explanation that balances, points, and rank are derived from on-chain positions.
   - `CONNECT WALLET` action.
8. Footer and disclaimer.

### 1.7 Portfolio Orders `/portfolio/orders`

Observed structure:

- Uses the same Portfolio shell and wallet-required state as `/portfolio`.
- No order records were publicly visible without a connected wallet.

### 1.8 Portfolio Leaderboard `/portfolio/leaderboard`

Observed structure:

- Portfolio shell and summary metrics.
- Secondary navigation for Holdings, Orders, and Leaderboard.
- Season navigation:
  - Season 3 (Current)
  - Season 1
  - Season 2
- Leaderboard heading with participant count (`5,424 PARTICIPANTS`).
- Ranked table with:
  - Rank.
  - Abbreviated wallet address.
  - Points amount.
- Public top-100 rows were visible.

### 1.9 Marketing website `saturn.credit`

A separate publicly linked website—not the app—is organized into:

- Hero: `Structured Finance on Digital Credit`, with a powered-by-Bitcoin label.
- Narrative process section.
- `How it works`.
- Institutional-yield content.
- USDat and sUSDat product sections.
- 24/7 onchain access metric.
- Strategy/market metrics.
- Digital credit market opportunity section.
- Learn/education/article links.
- Frequently asked questions with expandable content.
- Get Started/footer links.
- Brandkit, privacy, terms, points terms, and social links.

### 1.10 Documentation `saturncredit.gitbook.io/saturn-docs`

GitBook documentation uses a separate documentation layout:

- Saturn documentation sidebar/navigation.
- Search command/control.
- Copy-page actions.
- Main article content.
- Next/previous article navigation.
- Cookie consent banner.
- `llms.txt` and Markdown page-link affordances.

### 1.11 Terms page

The app links to a separate terms page with:

- Long-form legal header and last-updated date.
- Numbered and nested legal sections.
- Table-like section navigation links.
- Get Started CTA.
- Brand and legal footer links.
- Social links.

## 2. Component inventory

### Reusable application components

- Top-level app navigation/sidebar.
- Brand/logo link.
- Header status bar.
- Metric summary cards/blocks.
- Page eyebrow/section marker.
- Primary page heading.
- Primary and secondary tab bars.
- Wallet connection button.
- Token selector/input card.
- Network selector/card.
- Direction/swap control.
- Route-summary panel.
- Token/logo badge.
- Network badge/icon.
- Strategy table.
- Strategy route row/card.
- Filter toolbar.
- Stat strip.
- Chart panel.
- Chart legend.
- Chart time-range segmented controls.
- Collateral table.
- Ranking table.
- Wallet-required empty state.
- Info notice/banner.
- Educational information panel.
- Footer/legal strip.
- External-link affordance.
- Last-updated label.
- Retry/status state.

### Marketing components

- Hero block.
- Large metric blocks.
- Product-card sections.
- Editorial/article cards.
- FAQ accordion/expandable rows.
- CTA buttons/links.
- Social-link row.
- Marketing footer.

### Overlay or modal indicators

- A wallet connection flow is exposed as a primary action, but the exact provider/modal UI could not be verified because no wallet was connected and no provider popup was triggered.
- A cookie consent banner is observable on GitBook documentation.

## 3. Design system

### 3.1 Color

The interface is predominantly light and neutral, with a warm orange accent.

Observed major palette values:

- Near-white and white surfaces: `#fff`, `#fafafa`, `#fcfcfc`, `#f7f9fb`.
- Light borders: approximately `#e3e9ef`, `#eaeaea`, `#d9d9d9`.
- Neutral text: from near-black `#181818`/`#1a1a1a` to mid-gray `#686868`, `#9b9b9b`.
- Primary accent: orange `#ff5100`.
- Accent derivatives: soft orange `#fff7ed`, `#ffedd5`, `#fdd4c1`, and darker `#c53c00`/`#b54700`.
- Positive/green: `#00c758`, `#008138`.
- Informational blue: `#54a2ff`, `#3080ff`, `#3767d6`.
- Purple/violet accents: `#625fff`, `#9810fa`, `#8200da`.
- Chart/text dark navy: around `#092134`.

The exact semantic mapping and full design-token inventory cannot be established from the public HTML/CSS alone.

### 3.2 Typography

Custom fonts discovered in the app CSS:

- Primary: `Suisse Intl`, weights 400 and 500.
- Accent: `Aeonik Fono Pro Trial`, weights 400 and 500.
- System fallbacks: Arial/system sans-serif and monospace fallbacks.

Likely hierarchy:

- Large display/marketing headings use the accent or primary/sans stack with an editorial, letter-spaced treatment.
- App page titles are prominent but compact, set in the primary/accent stack.
- Body copy is regular weight with medium emphasis for labels and controls.
- Numeric tables, addresses, and data are frequently spaced or monospaced, and appear visually aligned for scanning.
- Uppercase microcopy and route labels are used for sections, tabs, and navigation.

Exact font sizes, line heights, and letter-spacing values require browser/CSS inspection beyond the publicly extracted CSS.

### 3.3 Spacing and layout

- The app uses a structured, modular layout with clear separation between navigation, metrics, content, and footer areas.
- Cards and panels use internally grouped data rather than dense unlabelled containers.
- Tables use horizontal rows with columnar alignment and light dividers.
- Marketing sections use large editorial spacing and full-width visual sections.
- Tailwind-style responsive utility breakpoints are present, including `640px`, `768px`, `1024px`, `1280px`, and `1536px`; additional app-specific breakpoints appear at `360px`, `380px`, `400px`, `420px`, and `640px`.
- The exact desktop gutter, card padding, and vertical spacing scales are not fully inferred from server HTML alone.

### 3.4 Borders, radius, shadows, and backgrounds

- Light 1px-style borders and separators are used between table rows and card regions.
- Borders are predominantly pale gray or low-opacity white/dark borders.
- Panels appear on white or very light neutral backgrounds.
- Orange is reserved for primary emphasis and selected/accent states.
- Shadows are not a dominant visual feature; the interface is more flat/editorial than deeply elevated.
- Some components use low-opacity overlays and translucent dark/light fills.
- Rounded shapes are present on inputs, buttons, badges, logos, and status elements, but the exact radius scale varies and could not be measured reliably without viewport screenshots.

## 4. Interaction inventory

### Verified or strongly observable interactions

- Navigate to Saturn app sections using numbered primary navigation links.
- Open the Saturn Institutional form in a new tab.
- Navigate to `/SITE`, `/DOCS`, and `/TERMS` links.
- Change the action mode on Deposit: Mint, Swap, Stake, Bridge.
- Enter or edit the source-token amount.
- Open token/network selector affordances.
- Reverse or switch source/destination in the deposit form.
- Initiate the wallet connection flow using `CONNECT WALLET`.
- Switch chart time ranges: `1W`, `1M`, `3M`, `1Y`, `ALL`.
- Switch between Saturn Protocol and Strategy insight views.
- Switch between Portfolio Holdings, Orders, and Leaderboard.
- Switch leaderboard seasons.
- Retry reward data from the Strategies status state.
- Open external protocol/provider or route links represented by strategy action buttons.
- Open external article links from the marketing website.
- Expand/collapse FAQ entries on the marketing website.
- Search or copy documentation content on GitBook.
- Accept or reject the documentation cookie banner.
- Navigate using documentation next/previous/article links.

### Conditional interactions

- Wallet-connected deposit data and route quotes are not observable until connection.
- Wallet-connected portfolio balances, positions, ranks, and orders are unavailable to a public visitor.
- Strategy filtering behavior is present as a toolbar concept, but exact filter options and mutation behavior require manual browser interaction.
- Strategy reward `Retry` behavior is visible as a status/action, but the underlying refresh mechanism could not be verified.
- Wallet/provider selection and transaction confirmation could not be safely or fully verified without a compatible wallet and actual funds.

### Passive/automatic behavior

- Protocol TVL values are presented as updated every minute.
- Larger chart and protocol values are presented as updated every hour.
- Leaderboard ranks and points are displayed publicly from observed data.
- The app surfaces estimates and prominently notes that values are estimates until wallet connection.

## 5. Asset inventory

### Logos and brand assets

Observed app asset paths and names:

- Saturn black logo: `/assets/logos/saturn-blk-logo.svg`
- Saturn general logo: `/assets/logos/saturn-logo.svg`
- Saturn RGB logo: `/assets/logos/saturn-rgb-logo.svg`
- Ethereum logo: `/assets/logos/ethereum-logo.svg`
- USDC logo: `/assets/logos/usdc-logo.svg`
- Zama logo: `/assets/logos/zama.svg`
- Strategy logo: `/assets/logos/strategy-logo.svg`
- MSTR/Strategy-associated visual assets.
- Morpho and Lista provider logos delivered through Cloudinary URLs on Insights.
- Saturn social preview image: `/assets/social/saturn-social-preview.png`
- App favicon: `/icon.svg?icon.11_n0z4pmgl08.svg`

### Protocol/provider logos

Observed provider names/logos or textual identities:

- Saturn
- Curve
- Pendle
- Morpho
- Euler
- Lista
- Zama
- Strata
- Strategy
- Ethereum
- USDC
- PYUSDx
- USDat
- sUSDat
- PT-USDat
- srUSDat
- jrUSDat
- YT-USDat
- AUSD
- USDT

### Iconography

- Navigation uses small numeric labels and text arrows rather than visually prominent icon-only controls.
- Token logos and network logos are used in deposit and strategies views.
- Chart panels use line and area graphics.
- Direction controls, external links, status states, and provider actions use small SVG/icon affordances or typographic symbols.
- A dedicated icon asset set was not fully identifiable from public HTML/CSS.

### Fonts

- Primary: Suisse Intl Regular and Medium.
- Accent: Aeonik Fono Pro Trial Regular and Medium.
- Arial fallback.
- System sans-serif fallbacks.
- SF Mono/Consolas/Monaco/Liberation Mono-style monospace fallbacks.

### Images and charts

- Public app HTML explicitly exposes SVG logos and a social preview PNG.
- The Insights page renders live chart graphics and collateral visualizations; exact SVG/Canvas implementation could not be confirmed without a browser runtime.
- Marketing imagery/photography was not sufficiently visible in text extraction to inventory individual files safely.
- No decorative image should be assumed to be royalty-free or reusable without reviewing Saturn's brand/licensing terms.

## 6. Responsive behavior

### Confirmed structural breakpoints

The public CSS contains Tailwind or Tailwind-like breakpoints at:

- 640px.
- 768px.
- 1024px.
- 1280px.
- 1536px.

Additional app-specific width rules appear at:

- 360px.
- 380px.
- 400px.
- 420px.

A mobile viewport meta tag is present, indicating a responsive layout.

### Desktop

From the public structure and wide-layout breakpoints:

- The global navigation and header status information can be shown across the top/side of the application.
- Tables and metric panels are expected to have enough width for columns and chart legends.
- Deposit From/To panels can be composed horizontally or within a large central exchange card.
- Insights chart and collateral panels can span or split across columns.
- Marketing sections can use full-width editorial layouts and multiple columns.

Exact sidebar width and desktop column counts require rendered viewport inspection.

### Tablet

- CSS breakpoints at 768px and 1024px indicate layout transitions for navigation, grids, and table density.
- Likely changes include narrower metric/status areas, reduced columns, and more stacked content.
- This behavior is inferred from declared breakpoints and should be confirmed by screenshot testing.

### Mobile

- App-specific breakpoints at 360px–420px indicate deliberate small-screen treatment.
- Primary navigation is likely collapsed or rearranged below desktop widths, because multiple numbered destinations and metrics would not fit comfortably in a narrow viewport.
- Deposit and strategy data should stack into a vertical flow to preserve usable touch targets and readable amounts.
- Tables may convert to cards/stacked rows or require horizontal scrolling depending on implementation.
- Chart controls use compact segmented buttons and should remain legible at narrow widths.
- Exact mobile navigation pattern (drawer, menu, bottom nav, or condensed list) could not be verified from HTML/CSS extraction alone.

### Unknown responsive details

- Whether the primary left nav becomes a menu drawer or a condensed top menu.
- Exact mobile table behavior.
- Exact card column counts at 640px, 768px, 1024px, 1280px, and 1536px.
- Sticky header/sidebar behavior.
- Mobile wallet-modal layout.
- Mobile chart hover/tap behavior.
- Horizontal overflow or scroll patterns.

## 7. Unknown functionality requiring further investigation

- Wallet providers, wallet-modal composition, network switching, and signing states.
- Whether the Deposit tabs perform real on-chain routes or route to external provider flows.
- Exact quote loading, approval, confirmation, success, and error states.
- Source/destination token lists and their selectable network constraints.
- Slippage settings, recipient address controls, gas controls, and refresh controls if present.
- Exact strategy filter fields and filter combination behavior.
- Whether strategy rows open internal detail panels or external protocol pages.
- Reward-data refresh implementation and failure/retry behavior.
- The exact chart implementation and data sources.
- Exact chart hover, tooltip, zoom, and time-range behavior.
- Portfolio holdings and order states after wallet connection.
- Portfolio rank calculation and rank refresh timing.
- Leaderboard pagination or infinite scrolling beyond the public top-100 list.
- Season 1/Season 2 leaderboard contents and season-switch behavior.
- Institutional Tally form fields and submission behavior.
- The separate marketing site's full navigation and mobile layout.
- The exact visual implementation of shadows and border-radius values.
- The exact desktop/tablet/mobile breakpoint implementation and navigation rearrangement.
- Complete icon asset inventory and all decorative SVG sources.
- Accessibility behavior beyond visible skip-link and semantic headings.
- Authentication, geolocation restrictions, sanctions screening, and wallet eligibility enforcement behavior.
