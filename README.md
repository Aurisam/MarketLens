# MarketLens

MarketLens is a web-based stock, ETF, and cryptocurrency monitoring system. It provides historical price data, technical indicators, and market direction assessments based on these indicators.

## Features

- A list of stock, ETF, and cryptocurrency instruments.
- Search by name or symbol, with asset type and favorite instrument filters.
- A browser-stored list of favorite instruments.
- Real-time Binance and Hyperliquid price streams and Yahoo Finance price checks every 45 seconds.
- The last stored price remains visible until new data is received; connection issues are indicated on the instrument card.
- Color-coded price changes and price retrieval timestamps displayed in local time.
- Candlestick price charts and RSI charts with 1h, 4h, and 1d timeframes.
- Live updates of Binance and Hyperliquid OHLC candlesticks, SMA, and RSI charts.
- Automatic data refresh every minute while the page is open, preserving the selected timeframe.
- Time display based on the user's browser time zone.
- SMA 20 and SMA 50 moving averages.
- RSI 14 indicator and its status assessment.
- Price direction, individual timeframe signals, and an overall technical signal.
- Expandable signal explanations showing individual indicator scores and timeframe weights.
- Stock P/E, forward P/E, quarterly revenue growth, and earnings growth, including their source and reporting period.
- Display of data storage, price check, and connection status.
- Three-decimal precision in candlestick hover tooltips.
- Combined price and RSI charts with a single visible time axis.
- Compact instrument cards featuring signals and stock fundamentals on the left, with candlestick and RSI charts on the right.
- Synchronized chart zooming, panning, and reset functionality.
- Dark and light themes with browser-stored preferences.
- Instrument management through the Django administration interface.
- Adding and removing personal instruments directly on the website without registration.

## Data Sources

| Source | Data |
| --- | --- |
| Binance | Cryptocurrency prices and candlesticks |
| Hyperliquid | Cryptocurrency prices and candlesticks |
| Yahoo Finance | Stock and ETF prices and historical price data |

Yahoo Finance 4h candlesticks are constructed from hourly candlesticks while keeping trading sessions separate. The final candlestick of a trading session may cover a shorter period.

The initial stored price of stocks and ETFs is obtained from the hourly candlestick. While the page is open, the latest Yahoo `regularMarketPrice` value is checked separately, along with its `regularMarketTime` timestamp.

More frequent checks do not guarantee real-time exchange data. Outside trading hours, the price timestamp may remain unchanged from the previous trading session.

## How It Works

A scheduled task executes the Django management command `update_market_data`. The command retrieves market data from external sources and stores it in the database.

```text
Scheduled task → Market APIs → Database
Browser → Django → Database → Indicator calculation → Web page
Binance / Hyperliquid WebSocket → Browser price fields
Browser → Django /prices/ → Yahoo API and short-term cache → Price fields
```

For each instrument, the page retrieves the latest 100 candlesticks for each timeframe. The same dataset is used to generate charts and calculate price direction, SMA, and RSI. Initial page requests and chart refresh requests are processed using database-stored data.

The combination of an instrument, timeframe, and candlestick opening timestamp is unique. Repeated updates modify existing candlesticks and insert new ones while preserving historical data. If new data cannot be retrieved, the latest stored records remain visible.

Binance and Hyperliquid also stream 1h, 4h, and 1d candlesticks directly to the browser. The chart merges these candlesticks with database history based on their opening timestamps, retaining the latest 100 data points.

Open, high, and low prices are obtained from the exchange's OHLC stream. When a candlestick changes, the chart's SMA and Wilder RSI values are recalculated while preserving the selected zoom level.

Live browser candlesticks are not written to the database. Historical data storage continues through the scheduled server-side command. If a stream is interrupted, subscriptions are restored while existing historical data remains visible.

The chart's X-axis displays candlestick opening times in the user's browser time zone. Data check timestamps are also displayed in local time. The time zone is automatically detected using the browser's Intl API. Price retrieval and full data refresh timestamps are stored separately.

While the page is open, updated instrument cards are retrieved every minute through the Django `/data/` endpoint. Price charts, RSI, and signals are updated without reloading the entire page.

The selected timeframe and chart zoom range are preserved for each instrument based on its ID. If a request fails, the previous charts remain visible, and another attempt is made the following minute. Periodic requests are paused while the browser tab is hidden.

Page refreshes and market data collection are separate processes. The page checks the database every minute, while GitHub Actions is scheduled to update market data every 15 minutes.

Price and candlestick streams are managed by a separate `prices.js` module. A single shared Binance connection subscribes to instrument `miniTicker` and `kline` streams, while Hyperliquid `allMids` provides mid-market prices and `candle` provides OHLC candlesticks.

Binance prices are denominated in USDT. Interrupted connections are automatically restored using an increasing retry delay of up to 30 seconds. Price connections and requests are paused when the browser tab is hidden and resumed when the user returns.

The Yahoo price JSON endpoint `/prices/` is checked every 45 seconds. Successful responses are cached within the Django process for 30 seconds.

If a request fails, the previous price remains visible with an error indicator. The price timestamp and request check timestamp are displayed separately. New instrument card prices are not written to the database.

Yahoo charts and signals are updated using database-stored data. The minute-based HTML refresh of instrument cards preserves the latest streamed prices, candlesticks, selected filters, and expanded explanations.

## Signal Calculation

The score for each timeframe is calculated using the direction between the first and last candlesticks, the price position relative to SMA20 and SMA50, and the RSI value.

- An upward direction adds 1 point.
- A downward direction subtracts 1 point.
- A sideways direction does not affect the score.
- A price above each SMA adds 1 point.
- A price equal to or below each SMA subtracts 1 point.
- RSI ≥ 55 adds 1 point.
- RSI ≤ 45 subtracts 1 point.
- Intermediate RSI values do not affect the score.

These rules are defined specifically for this project. At least two indicator groups are required, with both SMA values treated as a single group.

A score of ≥ 2 indicates a Bullish signal, while a score of ≤ -2 indicates a Bearish signal. All other scores indicate a Neutral signal.

The overall score is calculated using a weighted average of valid timeframes:

| Timeframe | Weight |
| --- | --- |
| 1h | 1 |
| 4h | 2 |
| 1d | 3 |

The overall signal thresholds are ±1.5.

The expandable explanation displays each contributing factor, the number of timeframes, the total weight, and the level of agreement between timeframes.

The signal table on instrument cards is based on database-stored historical data, while cryptocurrency chart indicators are recalculated using live candlesticks. The expandable signal explanation describes this distinction.

## Stock Fundamental Data

`StockFundamentals` stores the trailing twelve-month P/E ratio, forward P/E based on forecast earnings, and year-over-year (YoY) revenue and earnings growth for the latest available quarter.

Growth values are stored as decimal fractions in the database and displayed as percentages on the website.

These fields apply to company stocks. The company fundamentals section is not displayed on ETF or cryptocurrency cards.

Data is retrieved from Yahoo Finance using a temporary server-side session. A paid API key is not required.

The market data update command also checks stock fundamentals. Following a successful update, another retrieval is permitted after 24 hours. Following a failed update, another attempt is permitted after one hour.

During source outages, previously retrieved values are preserved with a failed-check indicator.

The table displays the source link, quarter-end date, data storage timestamp, and data check timestamp.

Missing and non-positive P/E values are displayed as "No data", while zero and negative growth values remain visible as numeric values.

## Watchlist Management

On desktop screens, each instrument card is divided into two sections.

The left section immediately displays the timeframe signal and RSI table, along with stock fundamental indicators. Signal explanations, indicator reporting periods, and data sources can be expanded separately.

The right section displays a compact candlestick chart with an RSI chart underneath and a shared time axis.

The overall page width is limited. On narrower screens, the analysis section is positioned above the charts.

The `dashboard.js` module applies search, asset type, and favorite instrument filters simultaneously.

Favorite instrument IDs are stored in localStorage. If browser storage is unavailable, the selection remains functional while the page is open.

HTML updates to instrument cards do not modify the controls and restore expanded signal and fundamental data sections. When a filter changes, charts that become visible again recalculate their dimensions.

The website's instrument addition form accepts Yahoo Finance stock and ETF symbols, Binance USDT trading pairs, and symbols from Hyperliquid's main perpetual futures market.

Each symbol is validated against the selected platform, while Yahoo Finance stock or ETF asset types are detected automatically.

Initial 1h, 4h, and 1d historical data is retrieved when an instrument is added. If the primary 1h historical data cannot be retrieved, an empty instrument record is not created.

If only some timeframes fail, successfully retrieved data is stored, and the remaining timeframes are checked later by the scheduled task.

Stock fundamentals are initially retrieved during the scheduled update process.

Shared instruments configured by the administrator are visible to all visitors.

Additional personal selections are stored in a signed HttpOnly cookie associated with an individual browser. This keeps personal selections separate both on the website and in responses from the `/data/` and `/prices/` endpoints.

Registration is not required. Clearing cookies or switching browsers does not transfer the personal watchlist.

Removing an instrument from a personal list does not affect another visitor's selection or the shared historical data associated with the symbol.

The same combination of symbol and data source is reused on the server.

The website form allows up to 10 personal instrument selections per browser and prevents the creation of new instrument records once the overall limit of 30 instruments has been reached.

For private instruments, the latest 100 candlesticks are stored for each timeframe, resulting in up to 300 records per instrument.

Price and fundamental data updates for private instruments are suspended if an instrument has not been accessed through browser watchlists for seven days.

When a visitor returns, scheduled updates are reactivated.

These limits are defined in `watchlist.py`. The existing historical data retention policy for shared administrator-managed instruments remains unchanged.

Chart zooming and panning are managed by the Chart.js zoom plugin. Zoom controls modify the time axis of both price and RSI charts.

Theme preferences are stored in the browser's localStorage. On the first visit, the theme is selected based on the browser's system color preferences. When the theme changes, chart colors are updated accordingly.

## Data Models

**Instrument**

Stores the instrument name, symbol, asset type, data source, latest price, check timestamps, shared visibility flag, and last private usage timestamp.

**Candle**

Stores the relationship to an instrument, timeframe, opening timestamp, and open, high, low, and close prices.

A uniqueness constraint prevents duplicate candlestick records.

**StockFundamentals**

Maintains a one-to-one relationship with an instrument and stores a snapshot of stock fundamental indicators and their update status.

## Technologies

| Component | Technologies |
| --- | --- |
| Backend | Python, Django |
| Database | PostgreSQL, SQLite for local development |
| Frontend | Django Templates, Bootstrap, JavaScript |
| Charts | Chart.js, chartjs-chart-financial, Luxon date adapter |
| API Requests | Requests |
| Application Server and Static Files | Gunicorn, WhiteNoise |
| Deployment Configuration | Render and Neon |
| Scheduled Data Updates | GitHub Actions, every 15 minutes |

Django ORM is used to read and write database records. Database schema changes are defined through migrations.

Server environment variables configure database connectivity and production settings. The domain provided by Render is included automatically.

## Code Structure

| File | Purpose |
| --- | --- |
| `models.py` | Database models for instruments, candlesticks, and fundamental indicators |
| `services.py` | Market API requests and price and candlestick validation |
| `indicators.py` | Calculation of SMA, Wilder RSI, and explainable technical signals |
| `fundamentals.py` | Retrieval and infrequent updates of stock P/E and growth indicators |
| `watchlist.py` | Browser-specific watchlists, instrument limits, and candlestick retention |
| `forms.py` | Instrument addition form field validation |
| `views.py` and `urls.py` | Web page and data request handling |
| `management/commands/` | Scheduled market data and fundamental indicator updates |
| `templates/dashboard/` | HTML templates for the dashboard and refreshable instrument cards |
| `charts.js` | Candlestick, SMA, and RSI charts, zoom functionality, local time, and instrument card updates |
| `prices.js` | Live cryptocurrency prices and candlesticks, Yahoo price checks, and connection recovery |
| `dashboard.js` | Search, filters, favorite instruments, and expanded section state management |
| `theme.js` and `layout.css` | Theme selection and compact responsive layout |

The code uses straightforward functions and clearly structured data lists. Function descriptions and comments explain their purpose and important rules.

The RSI formula is defined in a single location within the Python code and is used to calculate both the latest indicator value and the complete chart series.

Equivalent calculations are performed separately in the browser, allowing cryptocurrency charts to update in response to exchange messages.

## Technical Checks

The GitHub Actions `Project checks` workflow validates:

- Django configuration.
- Consistency between database models and migrations.
- JavaScript syntax.
- Static file collection.

These checks use a local SQLite configuration and do not require production database secrets.

The project does not currently include a dedicated automated behavioral test suite. Syntax and configuration checks do not verify all user interactions or the functionality of external APIs.
