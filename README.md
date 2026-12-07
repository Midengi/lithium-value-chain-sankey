# Global Lithium Value Chain Trade Flows

This public repository hosts an interactive 2024 lithium value-chain dashboard and its plot-ready full value-chain data through GitHub Pages.

Open the dashboard at [https://midengi.github.io/lithium-value-chain-sankey/](https://midengi.github.io/lithium-value-chain-sankey/).

Download the [full value-chain plot-ready CSV](plot_data/lithium_value_chain_multistage_plot_links_2024.csv). The four columns are extraction, refining, country stock after direct trade, and country stock after re-trade. Filter by `supply_view` (`supported` or `all`), `threshold_t` (minimum trade route), and `node_threshold_t` (minimum country stock); draw each row from `source` to `destination` with width `lce_t`. Smaller countries are combined into separate Other nodes in the last two columns, while a country touching a route above the flow threshold remains named. Small links between named countries are faded but retained for mass balance. Stage positions, labels, colors, and grouping flags are included. This CSV is the direct plotted data, with no raw tariff-line declarations or intermediate calculations.

The original source CSVs, intermediate tables, and Python builders are retained in a separate private repository. Other chart data remain embedded in `index.html` and are publicly inspectable.
